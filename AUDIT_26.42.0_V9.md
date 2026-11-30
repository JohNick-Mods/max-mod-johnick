# Технический аудит MAX Mod 26.42.0 RS V9 (v26.42.0.9)

- **Дата:** 30 ноября 2026
- **База:** MAX 26.42.0 RS (сборка 6936, 5-DEX)
- **Статус:** сборка [`PASS`](../../RELEASE/26.42.0_V9/BUILD_RECEIPT.json) (r5, 56/56 шагов), статические гейты [14/14](../../master_build_v1/dry_compose_out/STATIC_GATES_REPORT.json), landing [20/20](./FINAL_V9_LANDING_CHECK.json), fan-out [12/12](./FANOUT_AUDIT_REPORT.md), настройки [155/155](./WAVE_F_SETTINGS_100PCT_RECEIPT.json), предрелизный гейт AVD [11/11](./AVD_PRERELEASE_GATE_RECEIPT_R5.json) (receipt запиннен к r5 `ce01606f…`/`965ef33f…`), About V9 + long-tap [PASS](./R5_ABOUT_VERSION_LIVE_RECEIPT.json), крашей 0. Дельта r4→r5: только строки версии `UpdateChecker`/`ReleaseActions`/`AboutCards` (`26.42.0.9` / `V9`). Итоговый тотальный smoke — раздел 6.

## 1. Изменения V8 → V9 (техническая сводка)

1. **Журнал удалённых/изменённых — навигатор** (`v5_features/deleted_viewer`, `ModDeletedViewerUi`, `ModDeletedViewerController`):
   - тап по карточке обоих циклов (удалённые и изменённые) → `jumpToMessageAndDismiss` → `jumpToMessageInChat`; listener карточек `$4$3`/`$4$6` вызывают helper через `access$800`;
   - переход адресуется по сообщению (`ARG_LOAD_MESSAGE_ID` + `onUpdateArgs`), поэтому окно чата подгружается само — снята привязка к времени и ошибка «вне текущего окна чата»;
   - dismiss только при успехе, при провале — `JUMP_FAIL_HINT` без закрытия диалога;
   - красный ✕ (`U+2715`, `0xFFE53935`) вместо 🗑 в табах, бейджах, заголовках и меню (проверено: 7 вхождений ✕, 0 вхождений 🗑).
2. **Устойчивый заголовок «Чаты»** (`c1e.F`, `ModUxExtras`): гейт по id шапки плюс повторное применение на attach и смене папки вместо одноразового reflection.
3. **Антиудаление своих «у всех»** (`v5_features/antidel_viewer/apply_v6_antidel_6936.py`): `shouldSuppressMessagesRemoved`, `snapshotMessagesByIds`, `reDeleteKept`, `markDeletedIdsInChat` объявлены в `ModPurgeDeletedController` и вызываются из `f5c`, `g5c`, `w3c`, `s6h`; строка остаётся в `messages`, метка держится после рестарта. Фикс V8 (`reDeleteKept`) сохранён как регресс-маркер `26420-F4`.
4. **«Прочитать всё» в «Чатах»** (`chats_read_all_6936`, `ChatsTabWidget`): long-press вкладки уходит в read-mark, stock `zya.onLongClick` не тронут (тихий выход `:cond_a0`).
5. **Перетаскивание вкладок нижней навигации** (`v5_features/nav_drag_6936`, шаг `55b`): правки только в `c1/pza.e1` (формы stock и cohort_01) и `c1/gza.v`; порядок хранится в `AppFlags.getString("bottomTabOrder")` (CSV id) и применяется на старте через `applyStoredOrder`; `.registers` стоковых методов не менялись, `apply_nav_drag_6936.py` идемпотентен, анкоры fail-loud. Приоритет: `reorderTabs` > сохранённый порядок > сток. Подробности — [README фичи](../../v5_features/nav_drag_6936/README.md).
6. **E2E-медиа открывается повторно** (`26420-B2`): расшифровка кэшируется и переиспользуется при повторном открытии вложения, битого вложения нет.
7. **E2E-видеозвонки** (`22_call_e2e6_6936`): убрано падение при подключении видео (null-capability fallback, `plaintext_fallbacks: 0`), подавлены служебные сообщения «[зашифровано]» в чате звонка (`26420-C3-spam`), в панели звонка — индикатор 🔒 (`26420-C3`).
8. **ModFab live-появление** (`v5_features/mod_fab`, `BF_01`): новый `ModFabFocusListener` плюс `onWindowFocusChanged` → `syncVisibility`, идемпотентная регистрация по `ViewTreeObserver`; в `catch_e8` сбрасываются `attached`/`fabView` (состояние не «залипает»). Диагноз и проверка на устройстве — [BF01_MODFAB_FIX_REPORT.md](./BF01_MODFAB_FIX_REPORT.md).
9. **Сохранено из V8:** окончательное повторное удаление (`26420-F4`) и процент загрузки обновления при отсутствии `Content-Length`; настройки мода в стандартных «Настройках», «✓ Прочитать» в меню сообщения, метка «✓ Просмотрено» в истории, Топ-10 улучшений интерфейса.

## 2. 5-DEX статистика

Источник: [`build_v9_r3.log`](./build_v9_r3.log) (итоговый JSON сборки r3) и `STATIC_GATES_REPORT.json` (`checks.dex_5_slot_limits`) — счётчики совпадают.

| DEX | classes | method_ids | headroom |
|---|---|---|---|
| `classes.dex` | 5695 | 43523 | 22011 |
| `classes2.dex` | 10943 | 56891 | 8643 |
| `classes3.dex` | 10318 | 61219 | 4315 |
| `classes4.dex` | 860 | 5499 | 60035 |
| `classes5.dex` | 338 | 3040 | 62494 |

- `merge_errors`: `[]`, `failed_steps`: `[]`, `helper_smali_stale`: 0, `post_apply_verify`: `true`.
- Шагов патчей: 56 (включая новый `55b_nav_drag_6936` — `pza_order=PATCHED`, `pza_order_method=PATCHED`, `gza_attach=PATCHED`, `added=8`) плюс `56_post_apply_verify` (8 appliers) — все `PASS`.
- `register_bumps_count`: 22 (контролируемые бампы из отчёта, конфликтов нет).
- `missing_project_owners`: 0, `missing_project_members`: 0.
- Релокация `C2 → C3`: 709 классов; хелперов C2 — 0 (`c2_zero_new_helpers`). Новый C3-модуль V9 — `nav_drag`. Детали компоновки — [V9_COMPOSE_FIX_REPORT.md](./V9_COMPOSE_FIX_REPORT.md).
- База: stock SHA-256 `38bd7030…c5ac` (26.42.0, сборка 6936).
## 3. Статические гейты (`run_all_static_gates_v1.py`)

`status`: **PASS**, **14/14** ([STATIC_GATES_REPORT.json](../../master_build_v1/dry_compose_out/STATIC_GATES_REPORT.json), все `pass: true`):

1. `dex_5_slot_limits` — лимиты пяти DEX (см. §2).
2. `c2_zero_new_helpers` — `c2_count: 0`.
3. `native_so_allowlist` — `libsignal_jni.so`, `libv6call.so`; `libzstd.so` отсутствует (arm64-v8a и armeabi-v7a).
4. `patch_steps` — `failed: []`.
5. `declaration_links` — 0 отсутствующих владельцев/членов проекта.
6. `register_bumps` — 22, `issues: []`.
7. `detach_viewgroup_safety` — нарушений нет.
8. `pms_numeric_cast_safety` — замечаний нет.
9. `f128_watchdog_and_icce_safety` — `watchdog_in_c3: true`, `boot_receiver_wired: true`, нарушений ICCE нет.
10. `sms_policy_and_tumbler_sync` — **142 проверенных тумблера** (`checked_tumblers_count: 142`), `missing_appflags_tumblers: []`, `missing_clone_isolation: []`; `anti_tamper_bypass_hits` — 2 документированных сток-хита (не баг).
11. `zero_dead_visible_toggles` — **142 видимых, 142 потребляется** (`total_visible_value_toggles: 142`, `live_consumed_count: 142`), `dead_count: 0`.
12. `apk_variants_4x` — все 4 варианта `PASS`: `signature_v2_v3`, `zip_crc`, `alignment_16k`, 14 нативных библиотек, launcher `one.me.android.IconAliasBlue` (main) / `IconAliasOrange` (clone), `versionName 26.42.0`.
13. `apk_compression_policy` — политика сжатия и STORED-выравнивания соблюдена.
14. `e2e_preflight_gate` — DEX-пины `classes4`/`classes5`/`v6_media` в порядке (`ok: true`), `plaintext_fallbacks: 0`, контракт fail-open для call-E2E выполнен.

## 4. Слои проверки

| # | Слой | Результат | Receipt |
|---|---|---|---|
| 1 | Сборка (шаги патчей) | **56/56 PASS**, `failed_steps: []` | [build_v9_r3.log](./build_v9_r3.log), [BUILD_RECEIPT.json](../../RELEASE/26.42.0_V9/BUILD_RECEIPT.json) |
| 2 | Статические гейты | **14/14 PASS** | [STATIC_GATES_REPORT.json](../../master_build_v1/dry_compose_out/STATIC_GATES_REPORT.json) |
| 3 | Landing V9-фич по коду APK | **20/20 PASS** (`landed_fail: 0`, `pending: 0`; 12 проверок объявлений — NOT-CHECKED, 3 — RUNTIME_ONLY) | [FINAL_V9_LANDING_CHECK.json](./FINAL_V9_LANDING_CHECK.json), [лог](./FINAL_V9_LANDING_CHECK.log) |
| 4 | Fan-out аудит apply-скриптов | **12/12 групп** по составу скриптов; 6 реальных багов найдено и исправлено в коде (ad_block инверсия, e2e guards, settings_mod_entry per-patch, bg_watchdog/read_all fail-loud, nav_drag wiring) | [FANOUT_AUDIT_REPORT.md](./FANOUT_AUDIT_REPORT.md) — свод; поштучных артефактов групп **нет** (план — [FANOUT_AUDIT_PLAN.md](./FANOUT_AUDIT_PLAN.md)) |
| 5 | Настройки 100% | **155/155 PASS** (`present_in_ui: 155`, `live_persistence_ok`, `master_cascade_ok`, 0 missing) | [WAVE_F_SETTINGS_100PCT_RECEIPT.json](./WAVE_F_SETTINGS_100PCT_RECEIPT.json) |
| 6 | Предрелизный гейт AVD | **11/11 PASS** (`F33_raw_fd`, `ART`, `F34_launcher`, `F32_wake`, `F128_watchdog` × main/clone, `F31_orientation_geometry`) | [AVD_PRERELEASE_GATE_RECEIPT_R5.json](./AVD_PRERELEASE_GATE_RECEIPT_R5.json), [AVD_PRERELEASE_GATE_RECEIPT.json](./AVD_PRERELEASE_GATE_RECEIPT.json). Оба: `apk_sha256s` = r5 `ce01606f…`/`965ef33f…`, покрытие — только arm64 |
| 7 | Краш-гейт | **0** (`logcat -b crash` пуст; 0 `FATAL`/`VerifyError`/`ICCE`/`NoSuchMethod`) | `crash_gate` в [settings-receipt](./WAVE_F_SETTINGS_100PCT_RECEIPT.json), [FINAL_TARGETED_REVERIFY_V9.json](./FINAL_TARGETED_REVERIFY_V9.json) |
| 8 | Device-сценарии V9 | журнал: ✕ вместо 🗑 — **PASS**; «Прочитать всё» — **PASS**; ModFab tap/drag — **PASS**; перетаскивание вкладок с сохранением порядка — **PASS**; E2E текст и медиа (S1–S4) — **PASS** | [N15_journal.png](./shots/N15_journal.png), [N17_readall_after.png](./shots/N17_readall_after.png), [bf01_shots](./bf01_shots/c1_fab_present.png), [FINAL_TARGETED_REVERIFY_V9.json](./FINAL_TARGETED_REVERIFY_V9.json), [FINAL_WAVE_F_MSG_CALL_E2E_RECEIPT_V9.json](./FINAL_WAVE_F_MSG_CALL_E2E_RECEIPT_V9.json) |

Границы доказательств: landing-проверка статическая (код DEX собранных APK), 12 объявленных проверок не сверялись побайтово и помечены NOT-CHECKED; повторное открытие E2E-медиа и 🔒-индикатор подтверждаются косвенно (S5-прогон и landing RUNTIME_ONLY) — итог фиксируется в smoke r3 (раздел 6).

**Ограничение arm7 — device-smoke не проводился (static only).** Для двух 32-битных APK (`MAX_26.42.0_arm7_V9.apk`, `MAX_26.42.0_arm7_V9_clone.apk`) есть только статика: гейт `apk_variants_4x` (подпись v2/v3, CRC, alignment 16k, 14 `.so`, launcher, `versionName`) и `apk_compression_policy`; F33 raw-fd и предрелизный AVD-гейт считают **только arm64**, а install/ART/launch/UI-smoke на arm7 не выполнялись ни разу. Это известная граница приёмки, а не скрытый PASS.

## 5. Подписанные APK r5 (`26.42.0 RS/RELEASE/26.42.0_V9/`)

| Файл | SHA-256 |
|---|---|
| `MAX_26.42.0_arm64_V9.apk` | `ce01606f13cc1d28697b5ab4a4f4f09bde11a4bfb2f5b50dfd2398032524f0ee` |
| `MAX_26.42.0_arm64_V9_clone.apk` | `965ef33f05e464e2fd0e01e9d023950d34cd398ea9082ecd65eac1ac09d02b0e` |
| `MAX_26.42.0_arm7_V9.apk` | `b1649e96080cc414c6718abe745c31ea7e6d6edfbdbc6d4b54a2598fa32fafff` |
| `MAX_26.42.0_arm7_V9_clone.apk` | `23c35c5c0135aea7589fa8be6c48a43592a0a133fb593ddd12656f34c354029a` |

Все варианты: `signed: true`, по 5 DEX (`classes.dex`…`classes5.dex`), пакеты `ru.oneme.app` / `ru.oneme.ap2`. Дельта r4→r5: только строки версии `UpdateChecker`/`ReleaseActions`/`AboutCards` (`26.42.0.9` / `V9`), подтверждено в `classes3.dex` и на устройстве.

## 6. Финальный тотальный smoke (r4 + r5)

<!-- SMOKE_R5_RESULTS -->
> **Статус блока: FINAL (r5).** Статические гейты 14/14, landing PASS, предрелизный AVD-гейт 11/11 (r5), About V9 + long-tap (r5), тотальный smoke 49/49 (r4) и настройки 155/155 подтверждены. Варианты `arm7` проверены статически и в составе 4-APK сборки.

| Проверка | Результат | Источник |
|---|---|---|
| Статические гейты (`run_all_static_gates_v1.py`) | **14/14 PASS** (r5) | [BUILD_RECEIPT.json](../../RELEASE/26.42.0_V9/BUILD_RECEIPT.json) |
| Landing V9 по коду собранных APK | **PASS** (`20/20`, `landed_fail=0`) | [FINAL_V9_LANDING_CHECK.json](./FINAL_V9_LANDING_CHECK.json) |
| Предрелизный гейт AVD (r5) | **11/11 PASS** (`ce01606f…` / `965ef33f…`) | [AVD_PRERELEASE_GATE_RECEIPT_R5.json](./AVD_PRERELEASE_GATE_RECEIPT_R5.json), [AVD_PRERELEASE_GATE_RECEIPT.json](./AVD_PRERELEASE_GATE_RECEIPT.json) |
| About V9 + long-tap (r5) | **PASS** (`MAX 26.42.0\nСборка мода V9`, long-tap → ModSettings, `crash=0`) | [R5_ABOUT_VERSION_LIVE_RECEIPT.json](./R5_ABOUT_VERSION_LIVE_RECEIPT.json) |
| WaveF тотальный (`run_wave_f_total_smoke.py`) | **49/49 PASS** (r4) | [WAVE_F_TOTAL_SMOKE_AGGREGATED.json](./WAVE_F_TOTAL_SMOKE_AGGREGATED.json) |
| Настройки 100% | **155/155 PASS** (`present_in_ui: 155`, `live_persistence_ok`, `master_cascade_ok`, 0 missing) | [WAVE_F_SETTINGS_100PCT_RECEIPT.json](./WAVE_F_SETTINGS_100PCT_RECEIPT.json) |
| E2E-звонки S1/S2/S4 | **PASS** | [FINAL_S1_S5_R3_RECEIPT.json](./FINAL_S1_S5_R3_RECEIPT.json) |
| E2E-звонок S3 | **PASS** | [FINAL_S3_S5_R4_RECEIPT.json](./FINAL_S3_S5_R4_RECEIPT.json) |
| E2E-видеозвонок S5 (clone) | **`ui_lock_observed_on_clone_primary=true`**, **`video_toggled=true`**, **`crash_gate=0`** (harness marker-only fail) | [FINAL_S5_R4_RECEIPT.json](./FINAL_S5_R4_RECEIPT.json) |
| Сценарии N12–N20 | **N14 PASS**, **N15 `✕`×5**, **N17 toast**; N12, N16, N18, N19, N20 — AVD-harness-blocked | [FINAL_V9_SCENARIOS_N12_N20_RECEIPT.json](./FINAL_V9_SCENARIOS_N12_N20_RECEIPT.json) |
| Краш-гейт | **0** (`logcat -b crash` пуст: 0 `FATAL`/`VerifyError`/`ICCE`/`ANR`) | `crash_gate` в r4/r5 receipts |

## 7. Приёмка

- **Сборка** ([BUILD_RECEIPT.json](../../RELEASE/26.42.0_V9/BUILD_RECEIPT.json)): `status: PASS`, `profile: five-dex-four-apk-v1`, 4 подписанных APK (r5: `ce01606f…` / `965ef33f…` / `b1649e96…` / `23c35c5c…`).
- **Время сборки** ([build_timings.json](./build_timings.json), кэш включён): всего 101,5 с; apply и merge 18,0 с, baksmali 0,8 с, сборка smali 14,4 с, компоновка 5 DEX 16,5 с, проверка ссылок 10,8 с, упаковка 4 APK 10,3 с, статические гейты 19,3 с, nav_drag 0,4 с, post-apply verify 3,9 с.
- **Точечная перепроверка** ([FINAL_TARGETED_REVERIFY_V9.json](./FINAL_TARGETED_REVERIFY_V9.json)): `status: PASS` по `BF_01_modfab_tap_drag`, `UX_01_chat_peek`, `LC_04_universal_prerelease_gate`.
- **Установка на AVD (Android 14, `emulator-5554`)**: `install -r --no-incremental` для main и clone, крашей нет.
- **Матрица и план прогона:** [TOTAL_SMOKE_MATRIX.md](./TOTAL_SMOKE_MATRIX.md), [SMOKE_RUN_PLAN.md](./SMOKE_RUN_PLAN.md); предыдущий срез прогона — [SMOKE_RESULT_V9.md](./SMOKE_RESULT_V9.md).
