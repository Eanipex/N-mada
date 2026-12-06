# Arquitectura de Base de Datos — Nómada (V4.2)

> **Estado del documento:** Diseño arquitectónico **V4.2** aprobado como diseño general y **preparado para convertirse en migraciones SQL**.
> **Aviso importante:** Esta arquitectura **todavía no ha sido ejecutada ni validada en una instancia real de Supabase**. Su validez operativa en producción requiere ejecutar las migraciones M01–M13, comprobar las políticas de Storage, verificar la conectividad `SUPABASE_DB_URL` desde Edge Functions y pasar en verde toda la suite `pgTAP`.

---

## 1. Decisiones estructurales clave

1. **Aislamiento de esquema `private` sin exposición en PostgREST:**
   - El esquema `private` no forma parte de los esquemas expuestos por PostgREST (`pgrst.db_schemas`).
   - Las Edge Functions (Deno) acceden a `private.oauth_tokens` y `private.prepare_member_deletion(uuid)` mediante **conexión directa PostgreSQL sobre TLS usando `SUPABASE_DB_URL`** (con consultas parametrizadas) y un rol de servidor autorizado, nunca a través de HTTP `/rest/v1/`.
   - Las funciones auxiliares evaluadas dentro de políticas RLS (`private.is_active_club_member()`, `private.is_admin_or_owner()`, `private.is_owner()`, `private.can_view_*()`) viven en `private`, con `GRANT USAGE ON SCHEMA private TO authenticated` y `GRANT EXECUTE` exclusivo para evaluación RLS, sin ser invocables como endpoints RPC públicos.
2. **Privacidad biométrica y de perfil:**
   - `birth_date`, `gender`, `height_cm` y `weight_kg` residen en `public.profile_private_details` (RLS estricta `user_id = auth.uid()` únicamente).
   - `public.profiles` conserva únicamente datos sociales y limita `UPDATE` de clientes por columna (`username, full_name, avatar_path, banner_path, bio, preferred_unit, timezone`).
3. **Protección del propietario único (`owner`):**
   - Solo puede existir un `'owner'` (`UNIQUE INDEX ... WHERE role = 'owner'`).
   - `ON DELETE RESTRICT` en `user_roles` y `club_memberships` + triggers impiden borrar, desactivar o degradar al `'owner'`.
   - La inicialización del propietario inicial (`private.bootstrap_initial_owner(uuid)`) no contiene correos personales en el código SQL versionado, tiene `EXECUTE` revocado a clientes y exige `auth.uid() IS NULL` + `email_confirmed_at IS NOT NULL`.
4. **Privacidad de salud, IA y rutas GPS:**
   - Salud (`health_daily_metrics`, `health_heart_rate_samples`) e IA (`ai_insights`) son 100% privadas del usuario en el MVP.
   - Rutas GPS separadas en `workout_raw_routes` (privada) y `workout_routes` (solo lectura para clientes; generada y recortada únicamente en servidor por `public.sync_workout_route_privacy()` aplicando zonas de `user_privacy_zones`).

---

## 2. Inventario completo de tablas

### Núcleo MVP: 33 tablas en `public` + 1 tabla en `private` (34 tablas en total)

1. `public.profiles`
2. `public.club_config`
3. `public.profile_private_details`
4. `public.user_privacy_settings`
5. `public.club_memberships`
6. `public.user_roles`
7. `public.role_audit_logs`
8. `public.social_runs`
9. `public.social_run_rsvps`
10. `public.exercise_catalog`
11. `public.workouts`
12. `public.workout_exercises`
13. `public.workout_sets`
14. `public.workout_participants`
15. `public.user_privacy_zones`
16. `public.workout_routes`
17. `public.workout_raw_routes`
18. `public.attendance_records`
19. `public.attendance_streaks`
20. `public.streak_history`
21. `public.posts`
22. `public.post_media`
23. `public.post_comments`
24. `public.post_reactions`
25. `public.personal_records`
26. `public.external_connections`
27. `public.health_sync_logs`
28. `public.health_daily_metrics`
29. `public.health_heart_rate_samples`
30. `public.ai_insights`
31. `public.announcements`
32. `public.notifications`
33. `public.push_tokens`
34. `private.oauth_tokens`

### Módulos Post-MVP (13 tablas futuras)
- **Salud granular compartida:** `public.health_metric_entries`, `public.health_data_grants`.
- **Mensajes privados:** `public.conversations`, `public.conversation_participants`, `public.direct_messages`, `public.user_blocks`.
- **Comunidad y premios:** `public.monthly_runner_awards`, `public.challenges`, `public.challenge_participants`, `public.badges`, `public.user_badges`.
- **Moderación:** `public.content_reports`, `public.moderation_actions`.

---

## 3. Detalle de tablas MVP (columnas, claves, restricciones e índices)

### 3.1 Identidad, configuración, membresía y roles

#### 1. `public.profiles`
- **PK:** `id` (`uuid`, FK → `auth.users(id)` ON DELETE CASCADE)
- **Columnas:** `username` (`text` NOT NULL, 3–30 chars `^[a-zA-Z0-9_.-]+$`), `full_name` (`text` NOT NULL, `btrim` >= 2 chars y <= 100 chars), `avatar_path` (`text`, 38–512 chars, prefijo `<id>/`, sin `//`, sin segmentos `.` ni `..` y caracteres seguros `^[0-9a-fA-F-]+/[a-zA-Z0-9._/-]+$`), `banner_path` (`text`, mismas restricciones de longitud, prefijo y ruta segura que `avatar_path`), `bio` (`text`, <= 300 chars), `preferred_unit` (`text` NOT NULL DEFAULT `'km'`, `'km'|'mi'`), `timezone` (`text` NOT NULL DEFAULT `'America/Mexico_City'`, validada contra `pg_catalog.pg_timezone_names` por trigger `BEFORE INSERT OR UPDATE`), `is_active` (`boolean` NOT NULL DEFAULT `true`, mutación protegida por trigger `private.guard_profile_is_active_mutations()`), `created_at` (`timestamptz`), `updated_at` (`timestamptz`).
- **Índices:** `UNIQUE (lower(username))`, `INDEX (is_active)`.
- **Permisos por columna y RLS:** `GRANT UPDATE (username, full_name, avatar_path, banner_path, bio, preferred_unit, timezone) TO authenticated`. La política `profiles_update_self` exige `id = auth.uid()`, `is_active = true` y membresía con `status IN ('pending', 'approved')` tanto en `USING` como en `WITH CHECK` (permitiendo edición únicamente a `pending` y `approved` activos, y bloqueando perfiles desactivados o en estado `suspended`, `left` o `rejected`).

#### 2. `public.club_config` *(creada después de `profiles`; semilla inicial obligatoria `id = 1`)*
- **PK:** `id` (`smallint` DEFAULT `1`, `CHECK (id = 1)`)
- **Columnas:** `club_name` (`text` NOT NULL DEFAULT `'Nómada'`), `club_timezone` (`text` NOT NULL DEFAULT `'America/Mexico_City'`, validada contra `pg_catalog.pg_timezone_names` por trigger `BEFORE INSERT OR UPDATE`), `require_membership_approval` (`boolean` NOT NULL DEFAULT `true`), `min_workout_seconds_for_streak` (`integer` NOT NULL DEFAULT `600`, `CHECK >= 60`), `updated_by` (`uuid` FK → `public.profiles(id)` ON DELETE SET NULL, asignada automáticamente por trigger `private.set_club_config_updated_by()`), `updated_at` (`timestamptz`, actualizada automáticamente por `private.set_updated_at()`).
- **Permisos por columna y RLS:** `GRANT UPDATE (club_name, club_timezone, require_membership_approval, min_workout_seconds_for_streak) TO authenticated` (sin permitir modificar manualmente `updated_by`), restringido por RLS exclusivamente a `(SELECT private.is_owner())`.

#### 3. `public.profile_private_details`
- **PK/FK:** `user_id` (`uuid` → `public.profiles(id)` ON DELETE CASCADE)
- **Columnas:** `birth_date` (`date`, `CHECK <= CURRENT_DATE`), `gender` (`text`, `'male'|'female'|'non_binary'|'prefer_not_to_say'`), `height_cm` (`numeric(5,2)`, 80–260), `weight_kg` (`numeric(5,2)`, 25–350), `created_at`, `updated_at`.

#### 4. `public.user_privacy_settings`
- **PK/FK:** `user_id` (`uuid` → `public.profiles(id)` ON DELETE CASCADE)
- **Columnas:** `profile_visibility` (`'club'|'private'`), `default_workout_visibility` (`'club'|'participants'|'private'`), `default_route_visibility` (`'private'|'participants'|'club'`), `hide_route_start_end_default` (`boolean` DEFAULT `true`), `default_trim_meters` (`integer` DEFAULT `200`, 0–2000), `personal_records_visibility` (`'club'|'private'`), `show_on_leaderboards` (`boolean` DEFAULT `true`), `allow_direct_messages` (`'club'|'none'`), `updated_at`.

#### 5. `public.club_memberships`
- **PK/FK:** `user_id` (`uuid` → `public.profiles(id)` ON DELETE RESTRICT)
- **Columnas:** `status` (`'pending'|'approved'|'rejected'|'left'|'suspended'`), `request_message` (`text`, <= 500), `requested_at`, `reviewed_by` (`uuid` FK → `public.profiles(id)` ON DELETE SET NULL), `reviewed_at`, `rejection_reason`, `joined_at`, `left_at`, `updated_at`.
- **Índices:** `INDEX (status, requested_at DESC)`.
- **Transiciones:** protegidas por `private.guard_membership_transitions()`: sin salto directo `left → approved` (el reingreso exige `public.reapply_membership()` con `profiles.is_active = true` → `pending` → `approved`), `suspended` solo puede ser aprobado por `owner`/`admin` autorizado (y solo por `owner` si el objetivo es `admin`), sin auto-revisión y con `owner` protegido.

#### 6. `public.user_roles`
- **PK/FK:** `user_id` (`uuid` → `public.profiles(id)` ON DELETE RESTRICT)
- **Columnas:** `role` (`'owner'|'admin'|'member'`), `assigned_by` (`uuid` FK → `public.profiles(id)` ON DELETE SET NULL), `assigned_at`, `updated_at`.
- **Índices:** `UNIQUE INDEX uq_user_roles_single_owner ON public.user_roles (role) WHERE role = 'owner'`, `INDEX (role)`.

#### 7. `public.role_audit_logs`
- **PK:** `id` (`uuid`)
- **Columnas:** `target_user_id` (`uuid` FK → `public.profiles(id)` ON DELETE SET NULL), `target_user_uid_snapshot` (`uuid` NOT NULL), `previous_role`, `new_role`, `changed_by` (`uuid` FK → `public.profiles(id)` ON DELETE SET NULL), `changed_by_uid_snapshot` (`uuid`), `reason`, `created_at`.
- **Índices:** `INDEX (target_user_uid_snapshot, created_at DESC)`.

### 3.2 Social Runs, entrenamientos, gimnasio y GPS

#### 8. `public.social_runs` y 9. `public.social_run_rsvps`
- **`social_runs`:** `id` (`uuid` PK), `created_by` (FK → `profiles`), `title`, `description`, `activity_type`, `difficulty_level`, `starts_at`, `ends_at`, `meeting_point_name`, `meeting_point_address`, `latitude`, `longitude`, `target_distance_km`, `target_pace_label`, `max_participants`, `cover_image_path`, `status` (`'scheduled'|'in_progress'|'completed'|'cancelled'`), `cancelled_reason`, `completed_at`, `created_at`, `updated_at`.
- **`social_run_rsvps`:** `id` (`uuid` PK), `social_run_id` (FK → `social_runs` CASCADE), `user_id` (FK → `profiles` CASCADE), `status` (`'going'|'interested'|'cancelled'`), `pace_group`, `created_at`, `updated_at`. `UNIQUE (social_run_id, user_id)`. Control de cupo por `SELECT ... FOR UPDATE` en `public.rsvp_social_run()`.

#### 10. `public.exercise_catalog`, 11. `public.workouts`, 12. `public.workout_exercises`, 13. `public.workout_sets`, 14. `public.workout_participants`
- **`exercise_catalog`:** `id` (`uuid` PK), `canonical_slug` (UNIQUE), `canonical_name`, `aliases` (`text[]`, índice GIN), `primary_muscle_group`, `secondary_muscle_groups`, `default_equipment`, `movement_pattern`, `is_system`, `created_by`, `created_at`.
- **`workouts`:** `id` (`uuid` PK), `user_id` (FK → `profiles` CASCADE), `social_run_id` (FK → `social_runs` SET NULL), `activity_type`, `title`, `notes`, `started_at`, `ended_at`, `duration_seconds`, `distance_meters`, `elevation_gain_meters`, `avg_pace_sec_per_km`, `avg_heart_rate`, `max_heart_rate`, `calories_kcal`, `perceived_exertion`, `source`, `external_record_id`, `external_origin_package`, `canonical_workout_id` (FK simple → `workouts` SET NULL + trigger de mismo dueño), `is_duplicate`, `visibility` (`'private'|'participants'|'club'`), `metadata` (`jsonb`), `created_at`, `updated_at`. `UNIQUE (id, user_id)`, `UNIQUE (user_id, source, external_record_id)`.
- **`workout_exercises`:** `id` (`uuid` PK), `workout_id` (FK → `workouts` CASCADE), `catalog_exercise_id` (FK → `exercise_catalog` SET NULL), `exercise_name`, `primary_muscle_group`, `secondary_muscle_groups`, `equipment`, `order_index`, `notes`, `created_at`, `updated_at`.
- **`workout_sets`:** `id` (`uuid` PK), `workout_exercise_id` (FK → `workout_exercises` CASCADE), `set_number` (`>= 1`), `set_type` (`'warmup'|'working'|'dropset'|'failure'|'amrap'|'rest_pause'|'backoff'`), `reps`, `weight_kg`, `duration_seconds`, `rpe` (1.0–10.0), `rir` (0–10), `rest_seconds`, `is_completed`, `volume_kg` (calculada para no-calentamiento completado), `is_working_set` (`is_completed AND set_type <> 'warmup'`), `is_high_effort_set` (`is_working_set AND (set_type IN ('failure','amrap','dropset','rest_pause') OR rpe >= 7.0 OR rir <= 3)`), `notes`, `created_at`, `updated_at`. `UNIQUE (workout_exercise_id, set_number)`.
- **`workout_participants`:** `id` (`uuid` PK), `workout_id` (FK → `workouts` CASCADE), `user_id` (FK → `profiles` CASCADE), `invited_by` (FK → `profiles` SET NULL), `participant_role`, `status` (`'invited'|'accepted'|'declined'`), `joined_at`, `created_at`, `updated_at`. `UNIQUE (workout_id, user_id)`.

#### 15. `public.user_privacy_zones`, 16. `public.workout_routes`, 17. `public.workout_raw_routes`
- **`user_privacy_zones`:** `id`, `user_id`, `label`, `center_latitude`, `center_longitude`, `radius_meters` (50–2000), `is_active`, `created_at`.
- **`workout_routes`:** `workout_id` (`uuid` PK), `user_id`, `route_visibility` (`'private'|'participants'|'club'`), `hide_start_end`, `trim_start_meters`, `trim_end_meters`, `masked_polyline`, `general_area_label`, `bbox_*`, `sanitized_at`, `created_at`, `updated_at`. FK compuesta `(workout_id, user_id)` → `workouts(id, user_id)` CASCADE. Solo lectura para clientes; generada exclusivamente en servidor.
- **`workout_raw_routes`:** `workout_id` (`uuid` PK), `user_id`, `raw_polyline`, `start_*`, `end_*`, `created_at`, `updated_at`. FK compuesta `(workout_id, user_id)` → `workouts(id, user_id)` CASCADE. Estrictamente privada del dueño.

### 3.3 Asistencia, rachas, feed, marcas, salud, IA y comunicación

- **18. `public.attendance_records`:** `id`, `social_run_id`, `user_id`, `status` (`'present'|'late'|'absent'|'excused'`), `check_in_method`, `checked_in_at`, `recorded_by`, `notes`, `created_at`, `updated_at`. `UNIQUE (social_run_id, user_id)`.
- **19. `public.attendance_streaks`:** `id`, `user_id`, `streak_type` (`'workout_weekly'|'social_run_weekly'`), `current_streak`, `longest_streak`, `total_completed_weeks`, `total_qualified_events`, `last_counted_week`, `current_streak_start_week`, `longest_streak_start_week`, `longest_streak_end_week`, `longest_streak_achieved_at`, `updated_at`. `UNIQUE (user_id, streak_type)`.
- **20. `public.streak_history`:** `id`, `user_id`, `streak_type`, `streak_length`, `started_week`, `ended_week`, `ended_reason`, `created_at`.
- **21. `public.posts`:** `id`, `author_id`, `workout_id` (FK simple + trigger mismo dueño), `social_run_id`, `content`, `visibility` (`'club'|'private'`), `is_pinned`, `comments_count`, `reactions_count`, `created_at`, `updated_at`, `deleted_at`.
- **22. `public.post_media`:** `id`, `post_id`, `storage_bucket`, `storage_path` (UNIQUE), `media_type`, `width`, `height`, `order_index`, `created_at`.
- **23. `public.post_comments`:** `id`, `post_id`, `author_id`, `parent_comment_id`, `content`, `created_at`, `updated_at`. `UNIQUE (id, post_id)` y FK compuesta `(parent_comment_id, post_id)` → `post_comments(id, post_id)` CASCADE.
- **24. `public.post_reactions`:** `id`, `post_id`, `user_id`, `reaction_type`, `created_at`. `UNIQUE (post_id, user_id)`.
- **25. `public.personal_records`:** `id`, `user_id`, `workout_id` (FK simple + trigger mismo dueño), `catalog_exercise_id`, `activity_type`, `metric_category`, `exercise_name`, `value_numeric`, `unit`, `achieved_at`, `is_current_best`, `created_at`.
- **26. `public.external_connections`:** `id`, `user_id`, `provider` (`'health_connect'|'samsung_health'|'huawei_health'|'garmin'|'strava'`), `connection_type`, `external_user_id`, `device_identifier`, `status`, `granted_scopes`, `sync_enabled`, `last_sync_cursor`, `last_synced_at`, `disconnected_at`, `created_at`, `updated_at`. `UNIQUE (user_id, provider)`. *(Xiaomi compatible vía Health Connect registrado con `external_origin_package`).*
- **27. `public.health_sync_logs`:** `id`, `user_id`, `connection_id`, `provider`, `sync_status`, `records_inserted`, `records_deduplicated`, `error_message`, `started_at`, `finished_at`.
- **28. `public.health_daily_metrics`:** `id`, `user_id`, `metric_date`, `source`, `external_record_id`, `external_origin_package`, `resting_hr_bpm`, `hrv_ms`, `sleep_duration_minutes`, `sleep_deep_minutes`, `sleep_rem_minutes`, `sleep_score`, `steps_count`, `active_calories_kcal`, `recovery_estimate_score`, `readiness_level`, `soreness_level`, `fatigue_level`, `raw_summary`, `created_at`, `updated_at`. `UNIQUE (user_id, metric_date, source)`.
- **29. `public.health_heart_rate_samples`:** `id`, `user_id`, `workout_id` (FK simple + trigger mismo dueño), `recorded_at`, `bpm`, `source`, `external_record_id`. `UNIQUE (user_id, recorded_at, source)`.
- **30. `public.ai_insights`:** `id`, `user_id`, `insight_type`, `period_start`, `period_end`, `related_workout_id` (FK simple + trigger mismo dueño), `title`, `summary_markdown`, `recommendations`, `is_medical_diagnosis` (`CHECK = false`), `model_provider`, `model_name`, `prompt_version`, `input_snapshot`, `status`, `is_read`, `created_at`.
- **31. `public.announcements`:** `id`, `author_id`, `social_run_id`, `title`, `body`, `priority`, `is_pinned`, `published_at`, `expires_at`, `created_at`, `updated_at`.
- **32. `public.notifications`:** `id`, `recipient_id`, `actor_id`, `notification_type`, `title`, `body`, `reference_type`, `reference_id`, `data`, `is_read`, `read_at`, `created_at`.
- **33. `public.push_tokens`:** `id`, `user_id`, `platform` (`'android'`), `fcm_token` (UNIQUE), `device_name`, `is_active`, `updated_at`.
- **34. `private.oauth_tokens`:** `connection_id` (PK/FK → `external_connections`), `user_id`, `provider`, `access_token_ciphertext`, `refresh_token_ciphertext`, `iv_nonce`, `auth_tag`, `key_version`, `expires_at`, `updated_at`.

---

## 4. Funciones y las 12 RPCs públicas

### Funciones en `private` (no expuestas por PostgREST)
- **Helpers RLS (`GRANT EXECUTE TO authenticated` + `GRANT USAGE ON SCHEMA private TO authenticated`):** `private.is_active_club_member()`, `private.is_admin_or_owner()`, `private.is_owner()`, `private.can_view_profile(uuid)` *(permite al propio usuario, a `admin`/`owner` para moderación y a integrantes activos aprobados cuando el perfil destino tiene `is_active = true` y `profile_visibility = 'club'`)*, `private.can_view_personal_records(uuid)`, `private.can_view_user_streak(uuid)`.
- **Internas (`REVOKE ALL FROM PUBLIC, anon, authenticated`):** `private.set_updated_at()`, `private.validate_timezone_columns()`, `private.set_club_config_updated_by()`, `private.handle_new_auth_user()`, `private.guard_user_roles_mutations()`, `private.audit_user_roles_changes()`, `private.guard_owner_inalienability()`, `private.guard_profile_is_active_mutations()`, `private.guard_membership_transitions()`, `private.enforce_same_workout_owner()`, `private.guard_protected_columns()`, `private.sync_post_counters()`, `private.bootstrap_initial_owner(uuid)`, `private.prepare_member_deletion(uuid)`, `private.recalculate_user_streaks(uuid, text)`, `private.sanitize_workout_route_internal(...)`.

### Las 12 RPCs públicas en `public` (`GRANT EXECUTE TO authenticated`)
1. `public.get_club_public_info()`
2. `public.set_user_role(p_target_user_id uuid, p_new_role text, p_reason text)`
3. `public.admin_review_membership(p_target_user_id uuid, p_new_status text, p_reason text)` *(sin auto-modificación; `owner` protegido; solo `owner` puede modificar la membresía de un `admin`; sin transición directa `left → approved`)*
4. `public.admin_set_profile_active(p_target_user_id uuid, p_is_active boolean)` *(parámetro `p_reason` retirado en el MVP al no existir aún tabla de auditoría específica para activación/desactivación de perfiles; sin auto-modificación; `owner` protegido; solo `owner` puede actuar sobre un `admin`)*
5. `public.admin_pin_post(p_post_id uuid, p_is_pinned boolean)`
6. `public.leave_club()`
7. `public.reapply_membership(p_message text)` *(exige `profiles.is_active = true`; las cuentas desactivadas deben ser reactivadas previamente por un administrador autorizado; mantiene bloqueado el reingreso para `suspended`)*
8. `public.rsvp_social_run(p_social_run_id uuid, p_status text, p_pace_group text)`
9. `public.sync_workout_route_privacy(p_workout_id uuid, p_route_visibility text, p_hide_start_end boolean, p_trim_start_meters integer, p_trim_end_meters integer)`
10. `public.upsert_health_connect_connection(p_device_identifier text, p_granted_scopes text[], p_sync_enabled boolean)`
11. `public.disconnect_provider(p_provider text)`
12. `public.record_health_connect_sync(p_connection_id uuid, p_sync_status text, p_records_inserted integer, p_records_deduplicated integer, p_last_sync_cursor text, p_error_message text)`

---

## 5. RLS, Storage privado, migraciones y pruebas `pgTAP`

- **Storage privado (`public = false`):** `avatars`, `banners`, `post-media`, `event-media`, con políticas independientes sobre `storage.objects` usando `private.can_view_profile(...)`, `private.is_active_club_member()`, `private.is_admin_or_owner()` y relación con `public.post_media` + `public.posts`.
- **Orden de migraciones:** M01 (esquema `private` y utilidades) → M02 (`profiles` → `club_config` + seed → tablas de identidad/membresía/roles) → M03 (helpers `private.*`, triggers de protección, `handle_new_auth_user()`, RPCs iniciales) → M04 (Social Runs + `rsvp_social_run`) → M05 (entrenamientos/gimnasio/participantes) → M06 (GPS + sanitización servidor) → M07 (asistencia y rachas) → M08 (feed y marcas) → M09 (integraciones/salud/IA) → M10 (comunicación) → M11 (RLS completo M04–M10) → M12 (Storage) → M13 (bootstrap único de propietario por UUID).
- **Suite `pgTAP`:** verificará `anon`, `pending_member`, `approved_member`, `admin` y `owner` sobre manipulación GUC, aislamiento de `profile_private_details`, bloqueo de escritura directa en `workout_routes` y `user_roles`, concurrencia en `rsvp_social_run()`, colisiones de registro en `auth.users`, referencias cruzadas en comentarios/entrenamientos, eliminación segura de cuentas (`prepare_member_deletion`) y descarga privada en Storage.
