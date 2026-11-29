# Технический аудит MAX Mod 26.42.0 RS V7 (v26.42.0.7)

- **Дата:** 29.11.2026
- **База:** MAX 26.42.0 RS (сборка 6936, 5-DEX)
- **Статус:** `GO (AVD Smoke PASS + Carbon Critic GO)`

## 1. Изменения V6 → V7 (техническая сводка)
1. **Настройки мода в стандартных «Настройках» (`34_settings_mod_entry_6936`):**
   - `Lone/me/settings/SettingsListScreen;` добавлен в `C3_STOCK_TARGETS`, подключён `settings_mod_entry_c3` (`v5_features/settings_mod_entry/smali/c3`) после `32_privacy_plus_6936`.
   - `showModFab` по умолчанию `false` (тумблер возврата плавающей шестерёнки сохранён).
2. **Кнопка «✓ Прочитать» в меню сообщения:**
   - Действие прочтения перенесено во всплывающее меню сообщения; `hideMarkAllReadButton` по умолчанию `true`.
3. **Истории (`✓ Просмотрено`):**
   - Персистентное хранение метки просмотра для каждого элемента истории после нажатия «Прочитать» (сохраняется при перезапуске; непрочитанные истории того же автора остаются фиолетовыми).
4. **Автообновление (`UpdateChecker`):**
   - Отображение живого прогресса скачивания (`0%–100%`) и объёма в МБ.
5. **Топ-10 улучшений UI:**
   - Подсказки к настройкам по умолчанию, счётчики изменённых опций на вкладках, панель быстрого сворачивания/сброса раздела, увеличенные кнопки и Ripple-отклик, стилизованные диалоги выбора (Light/Dark/AMOLED), визуальное дерево подпунктов «Невидимки» и «Антиспама», фон чипов фильтров в тёмной теме, пузырьковый предпросмотр чата (`Chat Peek`), обновлённые экраны удалённых/избранных сообщений, истории правок, PIN «Двойного дна» (с кнопкой `👁`) и архива историй 24ч.

## 2. 5-DEX статистика (`assemble_release_candidate_v1.py --version-tag V7`)
- `classes.dex`: 5695 classes, 43505 method_ids (headroom 22029)
- `classes2.dex`: 10943 classes, 56890 method_ids (headroom 8644) — `C2 = 0` новых helpers
- `classes3.dex`: 10288 classes, 61079 method_ids (headroom 4455)
- `classes4.dex`: 860 classes, 5497 method_ids (headroom 60037)
- `classes5.dex`: 338 classes, 3022 method_ids (headroom 62512)
- Merge errors: `0`, failed steps: `0`, register bumps: `22`, missing owners/members: `0`.

## 3. Статические гейты (`run_all_static_gates_v1.py --version-tag V7 --apk-dir "26.42.0 RS/RELEASE/26.42.0_V7"`)
- `status`: **PASS**
- `dex_5_slot_limits_pass`: `true`
- `c2_zero_new_helpers`: `true` (`c2_count: 0`)
- `native_so_allowlist`: `true`
- `failed_patch_steps`: `0`, `missing_project_owners`: `0`, `missing_project_members`: `0`
- `register_bumps_pass`: `true` (`22`)
- `detach_viewgroup_safety_pass`: `true`
- `pms_numeric_cast_safety_pass`: `true`
- `f128_watchdog_and_icce_pass`: `true`
- `sms_policy_and_tumbler_sync_pass`: `true`
- `zero_dead_visible_toggles_pass`: `true` (`0`)
- `apk_variants_4x_pass`: `true`
- `apk_compression_policy_pass`: `true`

## 4. Подписанные APK (`26.42.0 RS/RELEASE/26.42.0_V7/`)
| Файл | Размер (байт) | SHA-256 |
|---|---|---|
| `MAX_26.42.0_arm64_V7.apk` | 35170037 | `cbd60d58dae9b6a74fdb02ee9de3e95255373732333de45e3d18fc4c66f0edd2` |
| `MAX_26.42.0_arm64_V7_clone.apk` | 35174133 | `9832689e46cf85ea2c2adf69ab034f7bf62054bd06d51199f876300831f7cb01` |
| `MAX_26.42.0_arm7_V7.apk` | 34121489 | `1d27e9085f194ed23daf9308cee970f282e9a650886672a5437f9e8873d18a60` |
| `MAX_26.42.0_arm7_V7_clone.apk` | 34121489 | `2b89b2e335b56d0e038a6d2ae87c9a0d828c1b83d776bb96f270faca31eb5a1e` |

## 5. Приёмка
- **AVD Smoke PASS:** 0 крашей и `VerifyError`, проверены все функции V7, Топ-10 улучшений UI и регрессии V1–V6.
- **Carbon Critic:** `GO` (`FINAL_CARBON_AUDIT_V7.json`).
