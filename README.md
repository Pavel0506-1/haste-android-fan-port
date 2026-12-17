# Haste на Android · v17

**[Скачать APK · 1,29 ГиБ](https://github.com/Pavel0506-1/haste-android-fan-port/releases/download/v17/Haste-Android-v17.apk)**　·　[Что нового в v17](https://github.com/Pavel0506-1/haste-android-fan-port/releases/tag/v17)　·　[Скриншоты](#скриншоты)　·　[Сообщить об ошибке](https://github.com/Pavel0506-1/haste-android-fan-port/issues/new)

Я хотел играть в [Haste от Landfall](https://store.steampowered.com/app/1796470/) на телефоне, поэтому взялся за фанатский порт на Android. После множества сборок, проверок и исправлений я дошёл до **17-й версии**. Сборку v17 я запустил и проверил на своём телефоне.

![Главное меню Haste с Зои на фоне синего портала](menu-v17.png)

*Главное меню v17 в Unity.*

## Как я дошёл до v17

**Первые версии уже запускались, но играть в них было невозможно.** После катсцены Зои закрывали огромные шары. Иногда весь экран становился синим. А когда наконец удавалось увидеть мир, виртуальный стик сдвигал героиню буквально на пару пикселей.

Для этого порта мне понадобилась помощь ИИ. С помощью Codex я разбирал логи сборки, искал причины сбоев и вносил правки в код и шейдеры. Я сам запускал игру на телефоне, сравнивал её с ПК-версией и показывал на скриншотах, что ещё нужно исправить.

Много времени ушло на повторные проверки. Бывало, что в меню Зои уже выглядела нормально, а в забеге шары появлялись снова. После очередной правки я возвращался в те же сцены и смотрел, что изменилось.

- **Графика.** Я адаптировал шейдеры под Android, дорабатывал рельеф, траву и освещение. Отдельно возился с очками Зои, потому что за бликами пропадали глаза.
- **Управление.** Настраивал чувствительность стика и одновременные нажатия, чтобы можно было держать направление и нажимать кнопки действий другим пальцем.
- **Интерфейс и забеги.** Разбирался с текстом, который появлялся в настройках только после нажатия. Проверял диалоги, карту с развилками, путь к боссу и витрину магазина.

Сейчас я хочу понять, как порт работает на разных телефонах. Если попробуете, расскажите, как прошёл ваш первый забег.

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

I used Codex, an AI coding assistant, to work through build logs and fix code and shaders. I tested the game on my phone and compared it with the PC version.

This test build has debugging enabled and requires a 64-bit ARM device running Android 8.0 or later with OpenGL ES 3.1. I captured the v17 menu and scene previews in Unity. Please [tell me how your first run went](https://github.com/Pavel0506-1/haste-android-fan-port/issues/new) and include your device model and Android version.
