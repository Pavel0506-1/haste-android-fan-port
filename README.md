# Haste на Android · v17

**[Скачать APK · 1,29 ГиБ](https://github.com/Pavel0506-1/haste-android-fan-port/releases/download/v17/Haste-Android-v17.apk)**　·　[Что нового в v17](https://github.com/Pavel0506-1/haste-android-fan-port/releases/tag/v17)　·　[Скриншоты](#скриншоты)　·　[Сообщить об ошибке](https://github.com/Pavel0506-1/haste-android-fan-port/issues/new)

Мне хотелось играть в [Haste от Landfall](https://store.steampowered.com/app/1796470/) на телефоне. Так я взялся за этот неофициальный порт для Android. Выкладываю **v17** — сборку, которую я проверил на своём телефоне.

![Главное меню Haste с Зои на фоне синего портала](menu-v17.png)

*Главное меню v17 в Unity.*

## Почему уже v17

**Первые версии запускались, но играть в них было невозможно.** В меню Зои выглядела нормально, а после катсцены её закрывали огромные шары. Виртуальный стик едва работал — Зои сдвигалась всего на пару пикселей.

Так и дошёл до семнадцатой версии. После очередной правки я снова открывал настройки, запускал обучение и добирался до первого забега. Иногда исправление было видно в меню, а в самой игре всё оставалось как прежде.

Над кодом и шейдерами я работал вместе с ИИ-помощником Codex. Я сравнивал одни и те же сцены на ПК и телефоне, подбирал освещение, дорабатывал рельеф и траву. Даже с очками Зои пришлось повозиться, чтобы за бликами было видно глаза.

Отдельно настраивал сенсорное управление. В Haste важно удерживать направление и вовремя уходить в пикирование, поэтому я проверял, как стик и кнопки работают при одновременных нажатиях.

## Установка

Нужны **Android 8.0 или новее**, 64-разрядная система **ARM64** и **OpenGL ES 3.1**.

1. [Скачайте Haste-Android-v17.apk](https://github.com/Pavel0506-1/haste-android-fan-port/releases/download/v17/Haste-Android-v17.apk) и откройте файл на телефоне.
2. Следуйте подсказкам системного установщика. Если вы обновляете игру, заранее сделайте копию сохранений.

Это неофициальная тестовая сборка с включённой отладкой. Работа сетевого режима и прохождение до финала пока не подтверждены. [Подробности и SHA-256](https://github.com/Pavel0506-1/haste-android-fan-port/releases/tag/v17)

## Скриншоты

Ниже — кадры из проекта v17 в Unity. На телефоне освещение и эффекты могут отличаться. Нажмите на изображение, чтобы открыть его в полном размере.

| Выбор маршрута | Путь к боссу |
|:---:|:---:|
| [![Развилки на карте забега](screenshots/unity-route.png)](screenshots/unity-route.png) | [![Значок босса в конце маршрута](screenshots/unity-boss-route.png)](screenshots/unity-boss-route.png) |
| **Магазин улучшений** | **Диалог Зои и Даро** |
| [![Витрина с предметами, ценами и скидками](screenshots/unity-shop.png)](screenshots/unity-shop.png) | [![Зои спрашивает Даро, что случилось](screenshots/unity-dialogue.png)](screenshots/unity-dialogue.png) |

## Обратная связь

[Напишите мне в Issues](https://github.com/Pavel0506-1/haste-android-fan-port/issues/new). Укажите модель телефона, версию Android и локацию. Если проблема в управлении, напишите, какие кнопки нажимали одновременно. Спасибо всем, кто пробует порт и помогает мне находить ошибки!

---

### English

**[Download the Android APK](https://github.com/Pavel0506-1/haste-android-fan-port/releases/download/v17/Haste-Android-v17.apk)** · [Release notes and SHA-256](https://github.com/Pavel0506-1/haste-android-fan-port/releases/tag/v17)

I wanted to play Haste on my phone, so I started working on this unofficial Android port. The first builds launched, but they were unplayable. Spheres obscured Zoe after cutscenes, and the virtual stick barely moved her. It took many rounds of testing and fixes to reach v17, which I’ve tried on my own phone.

I worked on the code and shaders with Codex, an AI coding assistant, and compared the same scenes on my phone and PC.

This test build has debugging enabled and requires a 64-bit ARM device running Android 8.0 or later with OpenGL ES 3.1. I captured the v17 menu and scene previews in Unity. Please [tell me how your first run went](https://github.com/Pavel0506-1/haste-android-fan-port/issues/new) and include your device model and Android version.
