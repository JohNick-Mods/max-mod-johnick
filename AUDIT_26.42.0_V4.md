# Технический аудит MAX Mod 26.42.0 RS V4

- **Версия мода:** `26.42.0 RS V4` (тег `v26.42.0.4`)
- **Базовый APK:** `MAX 26.42.0 RS` (сборка `6936`, 5-DEX архитектура)
- **Дата:** `2026-11-28`
- **Статус сборки и статики:** `13/13 STATIC GATES PASS + 4/4 APK VARIANT PASS`
- **Итоговый вердикт (`FINAL_CARBON_AUDIT_V4.json`):** `PASS` (живой AVD API 34 smoke `PASS`, Carbon Critic `GO`)

## 1. Назначение и границы отчёта
Данный отчёт фиксирует дельту изменений между `26.42.0 RS V3` (`v26.42.0.3`) и `26.42.0 RS V4` (`v26.42.0.4`), результаты 5-DEX сборки и всех статических/unit-проверок.

В состав `26.42.0 RS V4` входят целевые исправления:
1. **Исходящие и входящие E2E-медиа, токены видео и смешанные чаты (`apply_e2e_1to1_6936.py`, `apply_e2e_5media_stickers_6936.py`, `V6MediaHooks.java`):**
   - Исправлен обратный порядок аргументов `(p0, wireObj)` → `(wireObj, p0)` при вызове `V6MediaHooks.rewriteOutgoingWireAttach` во всех 4 точках `c1/y0n.smali::l(Lke0;)` (`m4_y0n_l_rewrite_file`, `m4_y0n_l_rewrite_audio`, `m4_y0n_l_rewrite_video`, `m4_y0n_l_rewrite_photo`) + добавлена защитная нормализация в `V6MediaHooks` по `Class.forName("sb0")`.
   - Обновлены 6936 reflection-поля токенов видео/медиа: `extractWireTokenString` (`{"q", "k", "h", "token"}`), `extractIncomingAd0Token` (`Lje0;->o`), `synthesizeIncomingNativeAd0` (`Lfe0;->n` → `Lje0;->o`).
   - В `apply_e2e_1to1_6936.py::e2e_onc_v_outgoing_msgpack` (`c1/onc.smali::v(Leub;)Lj8e;`) вызов `V6MediaHooks.prepareOutgoingWireCaption(p0, v4, v0)` размещён строго до `if-eqz v4` и `E2EPendingMessages.processOutgoing` (устранена коллизия якоря с `apply_e2e_5media_stickers_6936.py`, `m4_onc_v_prepare_caption` удалён), благодаря чему исходящие медиа с `M6DESC:` корректно зашифровываются в `E2E:`-конверт и расшифровываются на стороне получателя (`attach.bin` / фото / видео / голосовые / файлы).
   - В `V6MediaHooks.java` добавлены fail-closed проверки `isProtectedAttachEvidence()` / `isProtectedPathOrUriString()`: исторические обычные (plaintext) вложения в смешанных E2E-чатах открываются штатно, а защищённые MXB2/`attach.bin`/синтезированные E2E-вложения без подтверждённого гранта по-прежнему отклоняются с `SecurityException`. Также добавлены 0-bump хуки `m5_sqe_a_hydrate_photo_path` (`c2/sqe.a`) и `m5_c3m_w_prepare_video_playback` (`c3/c3m.w`), исправлена расшифровка при `serverMsgId != localMsgId`, локальный путь отправителя `resolveSenderLocalUiPath` и fallback для R8-обфусцированного `OneTimeWorkRequest$Builder`.
2. **Видеозвонки и E2E-звонки (`build_c4_c5_6936.py`, `CallCapability6.java`, `CallSession6.java`, `e2e_preflight_gate_6936.py`):**
   - Исправлены `WEBRTC_COMPILE_STUBS` и вызовы под базу `6936`: `MediaStreamTrack.f()Z` / `g(Z)V` и `RtpSender.f(MediaStreamTrack)V` (устранён `NoSuchMethodError` в видеозвонках и E2E-звонках); добавлен статический гейт `check_c5_webrtc_refs_against_stock()` (`missing_methods=0`, `missing_fields=0`).
3. **Счётчик непрочитанных, свайп-действия и удаление чата при `antiDelete` (`apply_read_ledger_gate_6936.py`, `ModReadLedgerGate.java`, `ModChatSwipeHandler.java`, `ModChatListFilter.java`, `apply_v6_antidel_6936.py`):**
   - Добавлен C1-хелпер `ModReadLedgerGate` (`c3/zhg.smali` + `c1/i94.smali`, `0` новых классов в C2, `0` `.registers` bump) для обнуления бейджа прочитанных чатов при активной античиталке с сохранением новых входящих сообщений.
   - В `apply_v6_antidel_6936.py::_patch_y3c` пропущен `SELECT COUNT(*)` (`:pswitch_3d8`), чтобы удалённые сообщения не завышали счётчик непрочитанных; обновлены 6936 ID свайп-действий (`markRead=0x7f09047c`, `pin`/`unpin`, `mute`/`unmute`) с взводом `armForceReadOnce`.
   - В `apply_v6_antidel_6936.py` удалены хуки `_patch_j1i` и `_patch_sh3`: собственное удаление чата пользователем работает штатно, а защита от удалённого удаления чатов и сообщений (`di3`/`y5k`/`gn3`, 45 sentinels) полностью сохранена.
4. **Скрытие клавиатуры и панели медиа при скролле (`ModUxMessages.java`):**
   - Удалён `absorbFocusOnNonEditable(...)`: убрана мутация `RecyclerView.setFocusableInTouchMode(true)` / `requestFocus()` перед скрытием IME (`WindowInsetsController.hide` и `hideSoftInputFromWindow` вызываются строго до `clearFocus()`).
   - В `dismissMediaKeyboardFromChatScreen` убран ложный триггер `rdb.a.o()` и `Lrdb.i(rdb, Boolean.TRUE, null, 3)`: закрытие выполняется при `rdb.o == true` и видимом `rdb.b` (`height > 0`, `translationY < height`) через штатный якорь `Ln1c.u1(chatScreen.e2(), true, 2)` (fallback `Lrdb.i(rdb, true, null, 3)`). `maybeHideImeOnScroll` сразу выходит, если ни IME, ни панель медиа не открыты.
5. **Запись звонков — автобаланс микрофона `MicLeveler` (`CallAudioPipeline.java`):**
   - Добавлен zero-alloc lock-free `MicLeveler` (48 кГц) перед микшированием в `mixNext`: DC-блокер `15.3 Гц` (`R=0.998`), парные RMS-детекторы (`20 мс` + `120 мс`), целевой уровень `-11.0 dBFS` с усилением `[0.25x .. 4.0x]`, C1-гладкий шумовой гейт `[-48 .. -42 dBFS]` (`1.0x` в тишине), атака `5 мс` / релиз `150 мс` и мягкий лимитер `softLimit` на микрофон и сумму `mic + play`.
6. **Множественный выбор, удаление чата (F37) и `chatPeekEnabled=false` (`ArchiveSelectionNative.smali`, `apply_f37_archive_wiring_6936.py`, `ArchiveRefreshNative.smali`, `ModChatPeek`, `tumblers.yaml`, `SettingsBackupRules.java`):**
   - Исправлены 3 дефекта байткода/линковки F37 на базе `6936`: `ArchiveSelectionNative.smali::augment` и `bindView` портированы под `Lsi5;`, `Lthk;`/`Luhk;`, ресурсы `0x7f080679` / `0x7f04038e`, `ArchiveSelectionPolicy.insertionIndex` и `View.setId`; в `apply_f37_archive_wiring_6936.py` Rule #10 (`c1/eza.smali`) заменены отсутствующие методы `slotCap`/`splitAt`/`overflowSlot` на `bottomBarLimit()` / `overflowIndex()` с сохранением `v3=0x3`; в `ArchiveRefreshNative.smali` добавлены `context` / `cacheOfOwner` и в `ArchiveScopeNative.smali` добавлена проверка `instance-of Widget` для вызовов из `Ldc4` (`ModChatPeek`).
   - В меню `ModChatPeek` добавлена кнопка «Удалить чат», подключённая к потоку удаления `ChatsListWidget`; значение по умолчанию `chatPeekEnabled` изменено с `true` на `false` (полный 5-way sync: `tumblers.yaml`, `CompactSettingsSchema` + `schema_manifest.json`, `SettingsBackupRules.java`, `ModOfflineHelp.java`, `audit_tumblers_hidden.py`).
7. **Всплывающие уведомления (heads-up) (`apply_notif_headsup_6936.py`, `ModNotifHeadsUp.java`, `apply_main_startup_hooks_6936.py`, `ModCustomSounds.java`):**
   - `c1/b8d.smali::d()`: `La8d.f = 1` (`IMPORTANCE_HIGH`) для канала `ru.oneme.app.inapp.2`.
   - `c1/sbc.smali::j(String)`: вызов `ModNotifHeadsUp.ensureHeadsUpChannel` (перенос заниженных неизменяемых каналов в `.high_v1` с уважением `IMPORTANCE_NONE=0` и `app.notification.important.priority=false`) + `Lo8d.k = 1` (`PRIORITY_HIGH`).
   - `c1/sbc.smali::v()`: снята блокировка `if-nez v27` для показа алерта на невыключенных чатах с новыми сообщениями.
   - `MainActivity` startup hook: однократный запрос `POST_NOTIFICATIONS` на SDK ≥ 33 и ремонт каналов на старте.
   - `ModCustomSounds.java`: добавлены маршрутизация `comment` (`ru.oneme.app.comments`), `setShowBadge(true)`, `setLockscreenVisibility(VISIBILITY_PUBLIC)` и version-bump при занижении важности.

**Границы проверки:**
- Сборка 4 APK и все статические гейты пройдены (`13/13 PASS`, `4/4 check_apk_variant.py PASS`).
- Живой AVD API 34 smoke (`ru.oneme.app` + `ru.oneme.ap2`) пройден (`PASS` для всех 8 исправлений и E2E 5-медиа `PHOTO`/`VIDEO`/`FILE`/`VOICE`/`TEXT`, `0` крашей, `0` `VerifyError` и `NoSuchMethodError`, `AVD_PRERELEASE_GATE_RECEIPT.json` `7/7` применимых гейтов `PASS`, `FINAL_CARBON_AUDIT_V4.json` — `GO`).

## 2. Проверка APK, DEX-бюджета и статических гейтов
- **`run_all_static_gates_v1.py --version-tag V4`:** `13/13 PASS` (`54/54` шагов, `0` ошибок слияния, `0` отсутствующих проектных классов, `c2_count = 0`, `dead_visible_toggles = 0/142`, `register_bumps = 22` с `0` коллизий, `sms_policy_and_tumbler_sync = PASS`, `pms_numeric_cast_safety = PASS`, `detach_viewgroup_safety = PASS`, `f128_watchdog_and_icce_safety = PASS`, `native_so_allowlist = PASS` — `14` `.so`/ABI, включая `libsignal_jni.so` + `libv6call.so`, `0` `libzstd.so`).
- **Лимиты 5-DEX (`<= 65,534` method refs):** `classes.dex = 43,463` (запас `22,071`); `classes2.dex = 56,890` (`8,644`); `classes3.dex = 60,962` (`4,572`); `classes4.dex = 5,496` (`60,038`); `classes5.dex = 3,021` (`62,513`).
- **`qa/check_apk_variant.py`:** `4/4 PASS` (подпись v2+v3 `fcf50789...`, 16 KiB zipalign `PASS`, CRC `PASS`).
- **`e2e_6936/e2e_preflight_gate_6936.py`:** `PASS` (`96` файлов, `281` хуков, `0` пропущенных вызовов C4/C5, `c5_webrtc_stock_check: missing_methods=0, missing_fields=0`).
- **Unit / DSP / Smali тесты:** `22/22` (`test_pipeline_gates_v1.py`, `test_release_tooling.py`, `test_appflags_persistence_v1.py`), `15/15` (read-ledger / `ux_chatlist` / `antidel_viewer`), `10/10` (`test_notif_headsup_6936.py`, `test_custom_sounds_6936.py`), `3/3` (`test_ux_messages_6936.py`), `26/26` (`V6MediaDecryptAndMixedChatTest`), `13/13` (`CallAudioPipelineDspTest`, `0 B` аллокаций), `5/5` (`test_compact_settings_ui.py`), `6/6` (`test_f37_closure_policy.py`) и `test_local_refresh_smali.py`.
- **Аудит тумблеров и релиз-доков:** `audit_tumblers_hidden.py --fail-loud` (`0` подозрительных из `19`), `audit_release_notes_tumblers.py --fail-loud` (`BAD = 0`).

| APK | Пакет | Размер | `apksigner` | Состав 5-DEX |
|---|---|---|---|---|
| `MAX_26.42.0_arm64_V4.apk` | `ru.oneme.app` | `35,153,653` Б | `Verifies` (`v2+v3`) | `classes..classes5.dex` + `libsignal_jni.so` + `libv6call.so` (`arm64-v8a`) |
| `MAX_26.42.0_arm64_V4_clone.apk` | `ru.oneme.ap2` | `35,153,653` Б | `Verifies` (`v2+v3`) | `classes..classes5.dex` + `libsignal_jni.so` + `libv6call.so` (`arm64-v8a`) |
| `MAX_26.42.0_arm7_V4.apk` | `ru.oneme.app` | `34,101,009` Б | `Verifies` (`v2+v3`) | `classes..classes5.dex` + `libsignal_jni.so` + `libv6call.so` (`armeabi-v7a`) |
| `MAX_26.42.0_arm7_V4_clone.apk` | `ru.oneme.ap2` | `34,101,009` Б | `Verifies` (`v2+v3`) | `classes..classes5.dex` + `libsignal_jni.so` + `libv6call.so` (`armeabi-v7a`) |

## 3. SHA256 (`SHA256SUMS`)
```
ef209a010494d5de86a108435f6399f2d669e39e1b2fd535e9b18043635c9fbd  MAX_26.42.0_arm64_V4.apk
0d02c59114097ac15ed38ad7da5753bc12790b705e4fd1a265c96f0a02f3b8b6  MAX_26.42.0_arm64_V4_clone.apk
74290c632f1e8e8673929d11852f2e644adae317d46a54b407ad5e2bfa115f48  MAX_26.42.0_arm7_V4.apk
eb35c44276b0891b98cb11b4b2a302359eb477d7438c7fdb1c1831633f445255  MAX_26.42.0_arm7_V4_clone.apk
```
