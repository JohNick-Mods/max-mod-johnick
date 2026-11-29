# Технический аудит MAX Mod 26.42.0 RS V8 (v26.42.0.8)

- **Дата:** 29 ноября 2026
- **База:** MAX 26.42.0 RS (сборка 6936, 5-DEX)
- **Статус:** сборка `PASS` (`BUILD_RECEIPT.json`: `status: PASS`), статические гейты 12/12 `PASS`, автотесты `PASS`; AVD: установка main+clone поверх предыдущей версии, запуск и проверки V8 без крашей и `VerifyError`; финальное независимое ревью — отдельным проходом.

## 1. Изменения V7 → V8 (техническая сводка)

1. **Повторное удаление — окончательное** (`v5_features/antidel_viewer/apply_v6_antidel_6936.py`, `c1/s6h.smali`):
   - в гейт `_patch_s6h` (метод `Y`) добавлена проверка `…->reDeleteKept(JLjava/util/Collection;)Z`: при повторном удалении уже удержанного сообщения ids попадают в снапшот `markDeletedIdsInChat(JLjava/util/Collection;)V`, а метод возвращает `kotlin.Unit.INSTANCE`; для первой пометки ветка `markDeletedIdsInChat` сохранена (`# :v6_6936_s6h_first_keep`);
   - новый гейт `_patch_s6h_q` (сентинел `# :v6_6936_s6h_q_wipe_gate`, метод `Q(JLjava/util/Collection;Ljj5;)Ljava/lang/Object;`) закрывает служебную очистку содержимого при удалении «у всех» (`text = NULL`, `elements = ?`, `attaches = NULL`, `status = 10`, `media_type = 0`): тот же снапшот ids и ранний возврат `Unit`; `.registers 14` не менялись — локальный `v0` свободен на входе метода, первая стоковая запись идёт в `v2`;
   - JVM-тесты на удержание метки удаления: `v5_features/antidel_viewer/tests/test_deletion_marker_persistence_jvm.py`.
2. **Процент загрузки обновления — всегда** (`master_build_v1/compat_helpers/src/one/me/util/UpdateChecker.java`, `…/mods/rollback/UpdateRollback.java`):
   - введён `UpdateChecker.ResolvedAsset` (url + размер ассета из поля `size` ответа релиза); `resolveApkUrl` возвращает его вместо строки;
   - `downloadToFile(url, dest, knownTotal, listener)`: при `getContentLengthLong() <= 0` общий размер берётся из `knownTotal`; прежняя перегрузка сохранена и передаёт `-1L`;
   - `UpdateRollback.resolveAssetUrlFallbackWithSize`, `resolveExact` и `jsonAsset` возвращают `ResolvedAsset`; при разборе HTML-страницы релиза размер неизвестен (`-1L`);
   - `UpdateChecker.CURRENT_VERSION = "26.42.0.8"`, карточки `AboutCards` обновлены под V8.
3. **Конфигурация настроек** (`tumblers.yaml`, `master_build_v1/augment_appflags_v1.py`):
   - видимый список пересобран: 141 видимый тумблер, все 141 потребляются живым кодом (0 мёртвых);
   - один пункт переведён в скрытые и принудительно включён на уровне хранилища настроек (`FORCED_TRUE_FIELDS` + одноразовая миграция ранее сохранённого значения); через UI настроек он больше не отключается, поэтому в видимом списке его нет.
4. **Сохранено из V7:** настройки мода в стандартных «Настройках», «✓ Прочитать» в меню сообщения, персистентная метка «✓ Просмотрено» в историях, Топ-10 улучшений интерфейса. Новых классов в `classes2.dex` не добавлено (`c2_zero_new_helpers: true`, `c2_count: 0`).

## 2. 5-DEX статистика

Источники: `master_build_v1/dry_compose_out/DRY_INTEGRATION_REPORT.json` (`dex`, `link_totals`, `remaining_unresolved`, `patch_steps`) и `STATIC_GATES_REPORT.json` (`checks.dex_5_slot_limits`) — поклассовые счётчики в обоих отчётах совпадают.

| DEX | classes | method_ids | headroom |
|---|---|---|---|
| `classes.dex` | 5695 | 43506 | 22028 |
| `classes2.dex` | 10943 | 56890 | 8644 |
| `classes3.dex` | 10290 | 61085 | 4449 |
| `classes4.dex` | 860 | 5497 | 60037 |
| `classes5.dex` | 338 | 3022 | 62512 |

- `cross_dex_duplicates`: пусто; `status`: `PASS`.
- `merge_errors`: 0; шагов патчей: 55, все `PASS`, проваленных: 0 (`patch_steps.failed: []`).
- Ссылки (`link_totals`): методы 170000 заявленных / 152945 разрешено / 16793 framework-unchecked / 7 framework-member-unchecked / 185 optional-external; поля 132008 / 130739 / 1268 / 1.
- `remaining_unresolved`: project_owner `{}`, project_member `{}` — 0 пропущенных владельцев и членов проекта; 20 необязательных внешних владельцев (`Conscrypt`, `XmlPullParser`, `sun.misc.Unsafe` и др.) остаются непроверенными — это граница проверки, а не ошибка сборки.
- `register_bumps`: 22 (все — контролируемый бамп `.registers` по списку в отчёте: `c1/fzc`, `c1/l84`, `c1/oql`, `c1/pza`, `c2/gh2`, `c2/ls7`, `c2/pxf`×2, `c3/fm5`×3, `c3/zil` и др.).
- Пропущенных владельцев/членов деклараций: 0 (`missing_project_owners: {}`, `missing_project_members: {}`).
- Релокация `C2 → C3`: 709 классов (`moved_to_c1: 0`); хелперы: C1 — 245, C2 — 0, C3 — 623; дубликатов обработано: 19.
- База: stock SHA-256 `38bd7030…c5ac` (26.42.0, сборка 6936).

## 3. Статические гейты (`run_all_static_gates_v1.py --version-tag V8`)

`status`: **PASS**, 12/12 (`STATIC_GATES_REPORT.json`, все записи `pass: true`):

1. `dex_5_slot_limits` — лимиты 5 DEX (см. §2).
2. `c2_zero_new_helpers` — `c2_count: 0`.
3. `native_so_allowlist` — `libsignal_jni.so`, `libv6call.so`; `libzstd.so` отсутствует (arm64-v8a и armeabi-v7a).
4. `patch_steps` — `failed: []`.
5. `declaration_links` — 0 отсутствующих владельцев/членов проекта.
6. `register_bumps` — 22, `issues: []`.
7. `detach_viewgroup_safety` — нарушений нет.
8. `pms_numeric_cast_safety` — замечаний нет.
9. `f128_watchdog_and_icce_safety` — `watchdog_in_c3: true`, `boot_receiver_wired: true`, нарушений ICCE нет.
10. `sms_policy_and_tumbler_sync` — 141 проверенный тумблер, `missing_appflags_tumblers: []`, `missing_clone_isolation: []`.
11. `zero_dead_visible_toggles` — 141 видимых, 141 потребляется, `dead_count: 0`.
12. `apk_variants_4x` — все 4 варианта `PASS`: `signature_v2_v3`, `zip_crc`, `alignment_16k`, 14 нативных библиотек, launcher `one.me.android.IconAliasBlue` (main) / `IconAliasOrange` (clone), `versionName 26.42.0`.

## 4. Подписанные APK (`26.42.0 RS/RELEASE/26.42.0_V8/`)

| Файл | Размер (байт) | SHA-256 |
|---|---|---|
| `MAX_26.42.0_arm64_V8.apk` | `35,174,133` Б (33.54 МБ) | `dfb3f84f5ddbb5d1d7dcb0653950500c741c4789ef4865b33ed5d6706b922ef0` |
| `MAX_26.42.0_arm64_V8_clone.apk` | `35,174,133` Б (33.54 МБ) | `319dda948c1218d437c34e232a7a8bbdca3cd13606f92532ceb72d226bc5d08f` |
| `MAX_26.42.0_arm7_V8.apk` | `34,121,489` Б (32.54 МБ) | `1ad88d22a9ab608b8df85d7c7fb60b1642c112df69a492d56f8d87d96afcc5be` |
| `MAX_26.42.0_arm7_V8_clone.apk` | `34,121,489` Б (32.54 МБ) | `a3195c70540bfbf2aafe1bd4b001f35fda910a3a1c9d9ab711625b57af6f31e9` |

Все варианты: `signed: true`, по 5 DEX (`classes.dex`…`classes5.dex`), пакеты `ru.oneme.app` / `ru.oneme.ap2`. Контрольные суммы повторно посчитаны по файлам и совпадают с `SHA256SUMS`.

## 5. Приёмка

- **Сборка (`BUILD_RECEIPT.json`):** `status: PASS`, `profile: five-dex-four-apk-v1`, 4 подписанных APK; `release_ready: false`, `go: HOLD` — публикация не запускалась.
- **Автотесты (прогон 29.11.2026):** 23 passed — `test_pipeline_gates_v1.py` + `test_release_tooling.py` (21), `test_appflags_persistence_v1.py` (1), `v5_features/antidel_viewer/tests/test_deletion_marker_persistence_jvm.py` (1).
- **Время сборки** (`reports/26.42.0_RS_V8/build_timings.json`, кэш включён): всего 78,8 с; apply+merge 12,8 с, smali assemble 20,2 с, 5-DEX compose 10,0 с, link-check 5,6 с, упаковка 4 APK 6,1 с, статические гейты 5,3 с.
- **AVD (Android 14, `emulator-5554`):** `install -r --no-incremental` main и clone; sha256 установленного `base.apk` = `dfb3f84f5ddbb5d1d7dcb0653950500c741c4789ef4865b33ed5d6706b922ef0` (совпадает с собранным arm64 main), `firstInstallTime` и inode data-dir `328019` сохранены; запуск и навигация — `logcat -b crash` пуст, `FATAL/VerifyError/Rejecting class` не найдены. Проверено: видимый список настроек соответствует гейту (141/141), скрытые пункты в меню не отображаются; диалог загрузки обновления показывает «Скачиваем APK… 0% (0.0 / 33.5 МБ)» — размер берётся из `assets[].size` описания релиза, что подтверждает fallback `knownTotal` без `Content-Length`. Живой рост процента до >0% не зафиксирован: полоса эмулятора скачивает 35 МБ быстрее интервала скриншота, инструментальные throttle применяются нестабильно; формат процента и fallback `knownTotal` подтверждены снятым диалогом и JVM-тестом chunked+knownTotal.
- **AVD, повторное удаление (PASS 7/7, чат `Favorites`, `chat_id=39`):** отправлено тестовое сообщение (`messages.id=4220`); 1-е удаление удержано — пузырь остался с меткой 🗑️, строка в `messages` на месте, в `mod_deleted_shadow_vault.db` появилась тень (`DM, chat=39, msg=4220`), `deleted_kept_ids` 1568→1570; выход/вход — метка на месте; 2-е удаление — пузырь исчез, `COUNT(text='MODTEST1')=0`; после выхода/входа и полного рестарта (`force-stop`+`start`) сообщения нет; `logcat -b crash` пуст, `FATAL/VerifyError/Rejecting class` = 0. Тень в отдельном архиве удалённых остаётся (by design), в `messages` и в чате её нет. Артефакты: `reports/antidel_v8_1..3.png`, `reports/ANTIDEL_V8_AVD_REPORT.md`.
