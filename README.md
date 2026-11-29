# MAX Mod by JohNick

[![Latest Release](https://img.shields.io/github/v/release/JohNick-Mods/max-mod-johnick?label=Последняя%20версия&color=blue)](https://github.com/JohNick-Mods/max-mod-johnick/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/JohNick-Mods/max-mod-johnick/total?label=Скачиваний&color=green)](https://github.com/JohNick-Mods/max-mod-johnick/releases)
[![Issues](https://img.shields.io/github/issues/JohNick-Mods/max-mod-johnick?label=Issues)](https://github.com/JohNick-Mods/max-mod-johnick/issues)
[![Discussions](https://img.shields.io/github/discussions/JohNick-Mods/max-mod-johnick?label=Обсуждения)](https://github.com/JohNick-Mods/max-mod-johnick/discussions)

Модифицированная сборка мессенджера **MAX** (`ru.oneme.app`) с набором пользовательских настроек приватности, локальных функций и точечных изменений поведения.

> Проект создан для учебных и исследовательских целей в области информационной безопасности. APK статически перепатчены и подписаны ключом разработчика. Описанные ниже меры относятся только к проверенным локальным точкам текущей базы MAX; они не означают полного отключения сбора данных или защиты от всех угроз.

📦 [**Скачать последнюю сборку →**](../../releases/latest)

---

## Описание версии **26.42.0 RS V5**

![MAX Mod 26.42.0 RS](./docs/promo/poster.png)

🎬 [**Промо-видео 26.42.0 RS (MP4)**](https://github.com/JohNick-Mods/max-mod-johnick/releases/download/v26.42.0.1/MAX_26.42.0_RS_V1_Promo.mp4) · 📄 [**Полный PDF-каталог**](https://github.com/JohNick-Mods/max-mod-johnick/releases/download/v26.42.0.1/MAX_26.42.0_RS_V1_Promo.pdf) · 🖼️ [**17 карточек**](./docs/promo/CARDS.md) · 📱 [**Мобильный PDF**](./docs/promo/Mod_by_JohNick_26.42.0_V1_mobile.pdf)

Дата выпуска: **29 ноября 2026**.

Обновление **MAX 26.42.0 RS V5** (сборка `6936`, 5-DEX архитектура) включает **все изменения V4** и три критических исправления:
- **Автоустановщик APK (обновление и откат):** сохранение загруженного APK в `cache/upload`, прямой `FileProvider` URI `content://<pkg>.provider/upload/<encoded>` без вызова R8-сжатого `FileProvider.getUriForFile`, а также проверка `canRequestPackageInstalls()` с переходом в системные настройки.
- **Скрытие «MAX для бизнеса» в Настройках:** добавлена фильтрация строки `0x7f110819` (`ModJunkFilter.java`) при включении «Скрыть "MAX для бизнеса"» (`hideBusinessPromo`) или «Скрыть мусорные папки» (`hideJunkFolders`).
- **Локальный архив (F37):** устранены `"(?)"` во вкладках папок (`ArchiveServerKey.fromModel` для «Избранного» с `serverId != 0`, `ArchiveServerNative.resolve` и `v98.smali` без `null` continuation), восстановлена кнопка «Архив» в тулбаре даже при включённом `hideArchive`, устранён пустой список чатов с вечным спиннером (`ArchiveBoundaryNative`/`ArchiveLoaderNative` не роняют канал `AsyncChatsListLoader`, корректный `AccountSwitchGuard` owner binding и `candidateMode`).
- **Все изменения V4:** отправка и расшифровка E2E-медиа и работа прежних вложений в смешанных чатах, исправление `WebRTC` видеозвонков и E2E-звонков, счётчик непрочитанных (`ModReadLedgerGate`) и свайп-действия, собственное удаление чата при `antiDelete`, множественный выбор и удаление чатов (F37), скрытие клавиатуры на Android 13–15 и панели медиа при скролле, `MicLeveler` AGC для записи звонков, удаление чата в долгом тапе (`chatPeekEnabled=false`) и всплывающие уведомления (heads-up).

Полный перечень изменений — в [CHANGELOG](./CHANGELOG.md) и [примечаниях к выпуску](./RELEASE_NOTES_v26.42.0.5.md). Обзорные материалы: [промо-видео (MP4)](https://github.com/JohNick-Mods/max-mod-johnick/releases/download/v26.42.0.1/MAX_26.42.0_RS_V1_Promo.mp4), [полный PDF-каталог](https://github.com/JohNick-Mods/max-mod-johnick/releases/download/v26.42.0.1/MAX_26.42.0_RS_V1_Promo.pdf), [постер](./docs/promo/poster.png), [17 карточек инфографики](./docs/promo/CARDS.md) и [мобильный PDF](./docs/promo/Mod_by_JohNick_26.42.0_V1_mobile.pdf).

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

- **26.42.0 RS V5** — фикс автоустановщика APK (обновление/откат), скрытие «MAX для бизнеса» в Настройках, полная починка «Локального архива» (F37) и все исправления V4.

Полная история — в [CHANGELOG](./CHANGELOG.md).
