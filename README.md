# MAX Mod by JohNick

[![Latest Release](https://img.shields.io/github/v/release/JohNick-Mods/max-mod-johnick?label=Последняя%20версия&color=blue)](https://github.com/JohNick-Mods/max-mod-johnick/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/JohNick-Mods/max-mod-johnick/total?label=Скачиваний&color=green)](https://github.com/JohNick-Mods/max-mod-johnick/releases)
[![Issues](https://img.shields.io/github/issues/JohNick-Mods/max-mod-johnick?label=Issues)](https://github.com/JohNick-Mods/max-mod-johnick/issues)
[![Discussions](https://img.shields.io/github/discussions/JohNick-Mods/max-mod-johnick?label=Обсуждения)](https://github.com/JohNick-Mods/max-mod-johnick/discussions)

Модифицированная сборка мессенджера **MAX** (`ru.oneme.app`) с набором пользовательских настроек приватности, локальных функций и точечных изменений поведения.

> Проект создан для учебных и исследовательских целей в области информационной безопасности. APK статически перепатчены и подписаны ключом разработчика. Описанные ниже меры относятся только к проверенным локальным точкам текущей базы MAX; они не означают полного отключения сбора данных или защиты от всех угроз.

📦 [**Скачать последнюю сборку →**](../../releases/latest)

---

## Описание версии **26.42.0 RS V4**

![MAX Mod 26.42.0 RS](./docs/promo/poster.png)

🎬 [**Промо-видео 26.42.0 RS (MP4)**](https://github.com/JohNick-Mods/max-mod-johnick/releases/download/v26.42.0.1/MAX_26.42.0_RS_V1_Promo.mp4) · 📄 [**Полный PDF-каталог**](https://github.com/JohNick-Mods/max-mod-johnick/releases/download/v26.42.0.1/MAX_26.42.0_RS_V1_Promo.pdf) · 🖼️ [**17 карточек**](./docs/promo/CARDS.md) · 📱 [**Мобильный PDF**](./docs/promo/Mod_by_JohNick_26.42.0_V1_mobile.pdf)

Дата выпуска: **28 ноября 2026**.

Обновление **MAX 26.42.0 RS V4** (сборка `6936`, 5-DEX архитектура):
- **Исходящие и входящие E2E-медиа и смешанные чаты:** исправлен порядок аргументов `rewriteOutgoingWireAttach` в `y0n.l` (4 типа вложений), reflection-поля токенов видео, порядок вызова `prepareOutgoingWireCaption` до `E2EPendingMessages.processOutgoing` в `c1/onc.smali::v`, расшифровка при `serverMsgId != localMsgId` и `resolveSenderLocalUiPath`, а также добавлен fallback `isProtectedAttachEvidence` для прежних обычных вложений в смешанных E2E-чатах.
- **Видеозвонки и E2E-звонки (`WebRTC`):** исправлены сигнатуры `MediaStreamTrack.f()Z`/`g(Z)V` и `RtpSender.f(MediaStreamTrack)V` в `classes5.dex` (`CallCapability6`/`CallSession6`), устранявшие `NoSuchMethodError` на базе `6936`.
- **Счётчик непрочитанных, свайп-действия и удаление чата при `antiDelete`:** добавлен журнал прочтения `ModReadLedgerGate` (`zhg` + `i94`), исправлен подсчёт непрочитанных с учётом удалённых в `y3c`, обновлены ID свайп-действий (`markRead`/`pin`/`mute` с `armForceReadOnce`) и разрешено собственное удаление чата пользователем при активном `antiDelete`.
- **Клавиатура и панель медиа при скролле:** исправлено скрытие мягкой клавиатуры на Android 13–15 (`hideSoftInputFromWindow` до `clearFocus`) и закрытие панели стикеров через `Ln1c.u1`.
- **Запись звонков (`MicLeveler` AGC):** выравнивание громкости собственного микрофона до `-11.0 dBFS` (усиление до `+12 дБ`, шумовой гейт, `softLimit`, без аллокаций).
- **Множественный выбор и долгий тап по чату (F37):** исправлены `ArchiveSelectionNative`, `c1/eza.smali` (`bottomBarLimit`/`overflowIndex`) и `ArchiveRefreshNative`/`ArchiveScopeNative` для панели выделения и кнопки «Удалить», добавлена кнопка «Удалить чат» в `ModChatPeek`, а `chatPeekEnabled` по умолчанию выключен (`false`).
- **Всплывающие уведомления (heads-up):** `IMPORTANCE_HIGH` для `inapp.2`, снятие блокировки в `Lsbc.v()`, `ModNotifHeadsUp` (`.high_v1`, запрос `POST_NOTIFICATIONS` на Android 13+) и обновление `ModCustomSounds`.

**Границы проверки:** `4/4` APK собраны и подписаны v2+v3 (`arm64`/`arm7`, основной и клон), `13/13` статических гейтов, `4/4` `check_apk_variant.py`, `e2e_preflight_gate_6936.py` и unit/DSP-тесты пройдены; живой AVD-прогон (API 34, `ru.oneme.app` + `ru.oneme.ap2`) подтвердил все 8 исправлений и E2E 5-медиа (`PHOTO`/`VIDEO`/`FILE`/`VOICE`/`TEXT`), `0` крашей/`VerifyError`/`NoSuchMethodError`, вердикт Carbon Critic — `GO`.

Полный перечень изменений — в [CHANGELOG](./CHANGELOG.md) и [примечаниях к выпуску](./RELEASE_NOTES_v26.42.0.4.md). Обзорные материалы: [промо-видео (MP4)](https://github.com/JohNick-Mods/max-mod-johnick/releases/download/v26.42.0.1/MAX_26.42.0_RS_V1_Promo.mp4), [полный PDF-каталог](https://github.com/JohNick-Mods/max-mod-johnick/releases/download/v26.42.0.1/MAX_26.42.0_RS_V1_Promo.pdf), [постер](./docs/promo/poster.png), [17 карточек инфографики](./docs/promo/CARDS.md) и [мобильный PDF](./docs/promo/Mod_by_JohNick_26.42.0_V1_mobile.pdf).

**Базовый APK:** MAX 26.42.0 RS (сборка `6936`). Варианты `arm64`/`arm7` и основной/`clone` доступны в релизе.
### Какой APK выбрать

- Для большинства современных устройств — `arm64`.
- Для 32-битных устройств — `arm7`.
- Вариант `clone` устанавливается рядом с основным приложением под отдельным package ID (`ru.oneme.ap2`).

## Защиты и границы покрытия

Ниже перечислены подтверждённые категории изменений текущей линии мода. Это перечень охваченных точек, а не гарантия, что MAX вообще не собирает соответствующие данные.

### Точки защиты, внесённые модом

- **Телеметрия и SDK:** заглушены отдельные отправители/инициализаторы AppTracer/Tracer, CallAnalyticsSender, DPS/TraceFlow, DailyAnalyticsWorker, AnrWatcher, а также точки MyTracker и OneLog (их библиотеки остаются в APK).
- **WebApp / мини-приложения:** блокируется передача MSISDN/phone-hash и мост `AndroidPerf`; доступ мини-приложений к DeviceStorage/SecureStorage блокируется отдельным тумблером (по умолчанию OFF); блокируются запросы трекеров внутри WebView.
- **Сеть и медиа:** пресекаются пробы доступности Telegram/WhatsApp (`t.me`, `whatsapp.net`) и аналитика (`apptracer`, `vk-analytics`, `trace-flow.ru`, `stats-dg.rustore.ru`); фильтруется известный публичный `srflx` IP-кандидат в WebRTC; GPS-координаты EXIF обнуляются в проверенном пути.
- **PMS / системная телеметрия:** в известных путях снижены `log-full`, `log-sensitive`, `log-violations`, `log-messages-meta`, `log-chat-meta`, `pmb`/`pmb-log`, `calls-sdk-webrtc-logs` и `mytracker-enabled`; TLS-проверка принудительно включается; DoH, отправка локации и host-reachability выключаются.
- **Локальные пользовательские настройки:** синхронизация адресной книги по умолчанию блокируется; доступны подмена/скрытие номера в профиле, PIN-защита, «Двойное дно», режимы скрытия набора, гранулярная античиталка, скрытие присутствия и просмотра историй, история изменений обычных сообщений и 3-режимный бэкап настроек через системный выбор файлов.
- **E2E:** поддерживаемые личные чаты 1:1 (текстовые сообщения, 1:1 аудио-/видеозвонки и 5 типов вложений) при включённом глобальном E2E и ручном режиме чата; по сети текст зашифрованных push-уведомлений не передаётся открытым (при активной сессии превью расшифровывается локально с «🔒», без сессии шифротекст скрыт). Группы и каналы E2E модом не защищаются.

### Открытые, частичные и непроверенные угрозы

- Физическая приёмка на смартфоне (S25) и нативном 32-битном `arm7`-устройстве выполняется отдельно от эмулятора.
- NFC HCE и placeholder разрешения `REQUEST_INSTALL_PACKAGES` в ForceUpdate.
- Остальные потребители `connection_type`; список сетевых endpoint’ов не исчерпывающий.
- MAX сохраняет прочие SDK, отправители, сетевые пути и серверную обработку данных; аудит локальных патчей не доказывает отсутствие иных сборщиков или обходов.

Полный план и границы описаны в [SECURITY.md](./SECURITY.md), [MOD_GUIDE.md](./MOD_GUIDE.md), [E2E_GUIDE.md](./E2E_GUIDE.md) и примечаниях к конкретному релизу.

## История версий

- **26.42.0 RS V4** — исправление отправки и входящей расшифровки E2E-медиа (включая смешанные чаты), WebRTC-дескрипторов видеозвонков и E2E-звонков, счётчика непрочитанных (`ModReadLedgerGate`) и свайп-действий, собственного удаления чата при `antiDelete`, множественного выбора и удаления чатов (F37), скрытия клавиатуры и панели медиа при скролле, `MicLeveler` AGC для записи звонков, кнопки «Удалить чат» в долгом тапе (`chatPeekEnabled=false` по умолчанию) и всплывающих уведомлений (heads-up).

Полная история — в [CHANGELOG](./CHANGELOG.md).
