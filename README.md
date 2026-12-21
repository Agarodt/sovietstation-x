<img src="icon.png" width="120" align="right" alt="Эмблема SovietStation 6">

# SovietStation 6.1.2

Бесплатный дистанционный контроллер цифровых пультов. Микшер для Android, приложение для Mac и Windows с Wi-Fi-плеером, MIDI Learn и шлюзом для iPhone и iPad.

**[Сайт, загрузки и инструкция](https://agarodt.github.io/sovietstation-x/)** · [Что нового](CHANGELOG.md) · [Поддержать проект](https://pay.cloudtips.ru/p/7edfaa87)

## Что нового в 6.1.2

**Подключение к Soundcraft Ui12, Ui16 и Ui24R**

- На Android приложение запоминает, через какую сеть откликнулся пульт, и использует её при подключении. Это помогает при включённых мобильных данных.
- Если соединение установлено, но пульт не прислал параметры, SovietStation пробует другой доступный маршрут. На macOS и Windows при повторном подключении приложение заново проверяет сетевые адаптеры.
- На Android диагностика Ui проверяет соединение WebSocket и показывает, на каком этапе перестали приходить ответы.

## Ранее в 6.1.1

- **Настройка фейдерной полосы в Android.** Откройте «Раскладка» → «Полоса». Удерживайте кнопку и перетащите её над фейдером или под него. Например, поставьте Mute и EQ сверху, а соло оставьте снизу. Ненужные функции уберите в «Запас». Мьют всегда остаётся на полосе.
- **Быстрый доступ.** Одно нажатие открывает EQ, компрессор, гейт, посылы или антифидбэк именно выбранного канала. Доступные действия зависят от канала и модели пульта.
- **Порядок каналов.** В «Раскладке» откройте «Фейдеры», перетащите каналы и нажмите «Сохранить». Изменится порядок на текущем слое. Патч и уровни на пульте сохранятся.
- **Стерео на AUX.** Метка ST обозначает стереополосу. ST L и ST R показывают левый и правый каналы связанной пары, когда известна конфигурация входа.

В 6.1 также появились [перенос кнопок панели и TAP на слое](https://github.com/Agarodt/sovietstation-x/releases/tag/6.1).

## Скачать 6.1.2

| Устройство | Скачать |
| --- | --- |
| Android 6.0 и новее, полная версия | [Android.apk](https://github.com/Agarodt/sovietstation-x/releases/download/6.1.2/SovietStation-6.1.2-Android.apk) |
| Android 5.0 и 5.1, полная версия | [Android5.apk](https://github.com/Agarodt/sovietstation-x/releases/download/6.1.2/SovietStation-6.1.2-Android5.apk) |
| macOS 11 и новее, Intel и Apple Silicon | [macOS.zip](https://github.com/Agarodt/sovietstation-x/releases/download/6.1.2/SovietStation-6.1.2-macOS.zip) |
| macOS 10.14.4–10.15 на Intel | [macOS-Legacy.zip](https://github.com/Agarodt/sovietstation-x/releases/download/6.1.2/SovietStation-6.1.2-macOS-Legacy.zip) |
| Windows 10 и 11, также 7 SP1, 8 и 8.1 для проверки | [Windows-x64.zip](https://github.com/Agarodt/sovietstation-x/releases/download/6.1.2/SovietStation-6.1.2-Windows-x64.zip) для 64 бит, [Windows-x86.zip](https://github.com/Agarodt/sovietstation-x/releases/download/6.1.2/SovietStation-6.1.2-Windows-x86.zip) для 32 бит |
| Отдельный Wi-Fi-плеер 6.1.1 на Android 5.0+ | [Player-Android.apk](https://github.com/Agarodt/sovietstation-x/releases/download/6.1.1/SovietStation-6.1.1-Player-Android.apk) |
| Обновление плеера 1.11 с сайта и его версии 6.0.5 с прежней подписью | [Player-Upgrade-1.11.apk](https://github.com/Agarodt/sovietstation-x/releases/download/6.1.1/SovietStation-6.1.1-Player-Upgrade-1.11.apk) |


На Android 5–7.1 запуск и перетаскивание проверены в Robolectric. На старых устройствах, в том числе Mac и Windows, перед выступлением проверьте запуск и подключение к пульту.

[SHA-256 сборок 6.1.2](https://github.com/Agarodt/sovietstation-x/releases/download/6.1.2/SHA256SUMS.txt) · [Все версии](https://github.com/Agarodt/sovietstation-x/releases) · [Что ещё требует доработки](https://agarodt.github.io/sovietstation-x/#limitations)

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
