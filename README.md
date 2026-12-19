<img src="icon.png" width="120" align="right" alt="Эмблема SovietStation 6">

# SovietStation 6.1

Бесплатный дистанционный контроллер цифровых пультов. Микшер для Android, приложение для Mac и Windows с Wi-Fi-плеером, MIDI Learn и шлюзом для iPhone и iPad.

**[Сайт, загрузки и инструкция](https://agarodt.github.io/sovietstation-x/)** · [Что нового](CHANGELOG.md) · [Поддержать проект](https://pay.cloudtips.ru/p/7edfaa87)

## Что нового в 6.1 для Android и XQ

- **Раскладка кнопок.** Нажмите «Раскладка», удерживайте кнопку и перетащите её в нужное место в любом из трёх рядов. Сохранённый порядок привязан к модели пульта.
- **TAP для дилея.** В меню «Слои» → «Изменить» → «+ TAP» выберите слот FX с дилеем. Сохраните слой и задавайте темп касаниями на микшере. Для каждого слоя можно выбрать свой слот.

[Совместимые эффекты и инструкция](https://github.com/Agarodt/sovietstation-x/releases/tag/6.1) · [Что ещё требует доработки](https://agarodt.github.io/sovietstation-x/#limitations)

## Скачать

| Платформа | Файл | Назначение |
| --- | --- | --- |
| Android 7.0+ | **[SovietStation 6.1](https://github.com/Agarodt/sovietstation-x/releases/download/6.1/SovietStation-6.1-Android.apk)** | Полная версия для всех шести семейств |
| macOS 12+, Apple Silicon и Intel | [Архив для Mac 6.0.5](https://github.com/Agarodt/sovietstation-x/releases/download/6.0.5/SovietStation-6.0.5-macOS.zip) | Консоль, MIDI и Wi-Fi-плеер |
| Windows 10 / 11, x64 | [Архив для Windows 6.0.5](https://github.com/Agarodt/sovietstation-x/releases/download/6.0.5/SovietStation-6.0.5-Windows.zip) | Консоль, MIDI и Wi-Fi-плеер |
| Android с установленной XQ | [Обновление XQ 6.1](https://github.com/Agarodt/sovietstation-x/releases/download/6.1/SovietStation-6.1-XQ.apk) | Установка поверх XQ. Три семейства — X32 / M32, X Air / MR и Qu Classic |
| Второе Android-устройство | [Плеер SovietStation 6.0.5](https://github.com/Agarodt/sovietstation-x/releases/download/6.0.5/SovietStation-6.0.5-Player-Android.apk) | Отдельный проигрыватель фонограмм. [Обновление для плеера 1.11 с сайта](https://github.com/Agarodt/sovietstation-x/releases/download/6.0.5/SovietStation-6.0.5-Player-Upgrade-1.11.apk) |

**Переход с XQ.** Установите полную версию рядом с XQ, чтобы получить поддержку всех шести семейств. Настройки и локальные сцены останутся в XQ. Автоматического переноса между редакциями нет. Если важно обновить именно прежнюю установку, скачайте XQ 6.1.

[SHA-256 · Android и XQ 6.1](https://github.com/Agarodt/sovietstation-x/releases/download/6.1/SHA256SUMS.txt) · [SHA-256 · ПК и плеер 6.0.5](https://github.com/Agarodt/sovietstation-x/releases/download/6.0.5/SHA256SUMS.txt) · [Все версии](https://github.com/Agarodt/sovietstation-x/releases)

## Поддерживаемые пульты в полной версии Android

| Семейство | Модели |
| --- | --- |
| Soundcraft Ui | Ui12, Ui16, Ui24R |
| Allen & Heath CQ | CQ-12T, CQ-18T, CQ-20B |
| Behringer WING | WING, WING Compact, WING Rack |
| Behringer X32 / Midas M32 | X32, Compact, Producer, Rack, Core, M32, M32R, M32C, M32 LIVE, M32R LIVE |
| Behringer X Air / Midas MR | X18, XR12, XR16, XR18, MR12, MR18 |
| Allen & Heath Qu Classic | Qu-16, Qu-24, Qu-32, Qu-Pac, Qu-SB |

Доступность функций зависит от модели, прошивки и платформы. [Подробности по моделям](https://agarodt.github.io/sovietstation-x/#models).

## Первое подключение

1. На Android откройте загруженный APK и подтвердите установку. На компьютере распакуйте весь архив. На Mac перенесите SovietStation 6.app в «Программы», на Windows запустите SovietStation.exe из распакованной папки.
2. Подключите устройство и пульт к одной локальной сети. Интернет и аккаунт не требуются.
3. Выберите пульт в приложении, запустите поиск или введите IP-адрес. Для знакомства с интерфейсом доступен режим «Без пульта».

### iPhone и iPad

В SovietStation на компьютере откройте **«Консоль» → «Подключение и QR-код»**. Выберите модель и подключитесь к пульту. Отсканируйте QR-код камерой iPhone или iPad и откройте ссылку в Safari. Оставьте приложение на компьютере запущенным. [Инструкция](https://agarodt.github.io/sovietstation-x/#apple).

### Плеер и MIDI

Выберите рабочую папку на устройстве с музыкой. Каждая подпапка доступна как плейлист. Очередь можно редактировать без удаления файлов. Для подготовки следующего трека используйте CUE. Музыка звучит с устройства, на котором находятся треки. Подключите его аудиовыход к пульту. На телефоне откройте «Плеер» и выберите устройство в сети.

На компьютере нажмите **MIDI** на верхней панели консоли или плеера. Выберите входной порт и нажмите «Подключить». Укажите действие и при необходимости канал, нажмите MIDI Learn и отправьте команду с контроллера или из DAW. [Инструкции по плееру и MIDI](https://agarodt.github.io/sovietstation-x/#players).

### Фидбэкскан и антифидбэк

Сканер показывает частоту резонанса и хранит историю. Выберите микрофон устройства или RTA совместимого пульта, затем назначьте защиту на конкретные входы. Доступны автосрез, снижение уровня и мьют сразу или по таймеру. Функция экспериментальная. Проверьте её на саундчеке, прежде чем использовать на выступлении.

## Обратная связь

Если приложение закрылось, при следующем запуске откройте отчёт о сбое. В [Issues](https://github.com/Agarodt/sovietstation-x/issues) укажите устройство, модель пульта, версию и действия перед ошибкой. Для отзывов о Фидбэкскане добавьте источник сигнала и порог.

SovietStation бесплатна. Здесь публикуются сборки и инструкции. Исходный код приложения закрыт.

**[Поддержать разработку через CloudTips](https://pay.cloudtips.ru/p/7edfaa87)**
