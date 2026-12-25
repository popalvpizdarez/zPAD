# zPAD 1.6.0

Запустите джингл. Музыка станет тише и вернётся к прежней громкости в конце.  
Trigger a jingle and let the music dip until it ends.

![macOS](https://img.shields.io/badge/macOS-14%2B-303747) ![Apple silicon](https://img.shields.io/badge/Apple_silicon-arm64-303747) [![DMG downloads](https://img.shields.io/github/downloads/popalvpizdarez/zPAD/v1.6.0/zPAD-1.6.0-macOS-arm64.dmg?label=DMG&color=19866c)](https://github.com/popalvpizdarez/zPAD/releases/tag/v1.6.0)

[KoSTudio · Установка / Install](https://kostudio.art/downloads/zpad/installation.html) · [Сообщить об ошибке / Report a bug](https://github.com/popalvpizdarez/zPAD/issues/new?template=bug.yml) · [Предложить идею / Suggest a feature](https://github.com/popalvpizdarez/zPAD/issues/new?template=idea.yml)

[Скачать для Mac · Download DMG](https://github.com/popalvpizdarez/zPAD/releases/download/v1.6.0/zPAD-1.6.0-macOS-arm64.dmg)  |  [Руководство · Guide](zPAD-Guide.pdf)

**macOS может заблокировать первый запуск · macOS may block first launch**  
[Установка и предупреждения Apple · Installation and Apple alerts (PDF)](zPAD-Install.pdf)

![zPAD + Apple Music MiniPlayer](setup.png)

*Пример расположения окон · Demo layout · [Apple Music](https://support.apple.com/ru-ru/guide/music/mus71d7dcfce/mac)*

[Разрешения macOS · macOS permissions (PDF)](zPAD-Permissions.pdf)

![Демонстрация / Animated example](demo.gif)

*Иллюстрация работы · Animated example · DMG = GitHub downloads of v1.6.0 for Mac.*

## Пэды для эфира и сцены

Запустите трек в «Музыке», выберите «Только Music» и нажмите пэд 02. На время джингла музыка станет тише.

### Разрешения macOS

Откройте «Системные настройки» → «Конфиденциальность и безопасность». Запустите нужную функцию и подтвердите запрос macOS. Выдавайте доступ только для тех функций, которыми пользуетесь.

- **Автоматизация → Музыка.** Нужна для загрузки выбранного трека из «Музыки» и изменения громкости. При запуске пэда zPAD приглушает музыку, а затем возвращает прежний уровень. Для локальных файлов из Finder без управления «Музыкой» этот доступ не нужен.

- **Запись экрана и системного звука.** Только для режима «Весь звук Mac» на macOS 14.2 и новее. Разрешите запись только системного звука, чтобы приглушать другие приложения. zPAD обрабатывает звук на Mac без сохранения записи. Для режима «Только Music» достаточно автоматизации.

- **Универсальный доступ.** Только для привязки окон. zPAD определяет положение окна «Музыки» и перемещает его вместе с панелью пэдов. Для запуска джинглов этот доступ не нужен.

Если вы уже отказали, откройте соответствующий раздел и включите приложение. В «Автоматизации» раскройте его и отметьте нужный плеер. Если записи ещё нет, повторите действие в приложении. При запросе macOS перезапустите его.

### Установка на Mac

> Приложение zPAD бесплатно и не требует ключа. Эта сборка не подписана сертификатом Developer ID и не прошла нотариальную проверку Apple. При первом запуске macOS может сообщить, что не удалось проверить разработчика или проверить приложение на наличие вредоносного ПО.

1. Скачайте zPAD-1.6.0-macOS-arm64.dmg из раздела Assets этого релиза на GitHub. Закройте предыдущую версию приложения.

2. Если файл в «Загрузках», выполните команду в «Терминале». Сравните все 64 символа результата со значением SHA-256 ниже. Если они различаются, удалите файл. Совпадение подтверждает целостность файла, но не гарантирует его безопасность.

   ~~~sh
   shasum -a 256 ~/Downloads/zPAD-1.6.0-macOS-arm64.dmg
   ~~~
   SHA-256  
   `b134c3f1d746a94b9340714f7b983726bacacc8132e1ac835aec35ad4fe5cf79`

3. Откройте DMG, перетащите zPAD в «Программы» и извлеките образ. Откройте zPAD из «Программ». Если приложение запустилось, установка завершена.

### Если macOS заблокировала запуск

1. Если macOS не смогла проверить разработчика или приложение, закройте предупреждение. Продолжайте только при доверии к источнику. Откройте меню Apple → «Системные настройки» → «Конфиденциальность и безопасность».

2. Прокрутите до раздела «Безопасность». Рядом с zPAD нажмите «Открыть», затем «Всё равно открыть». В некоторых версиях кнопка называется «Подтвердить вход». Подтвердите запуск и при запросе введите пароль своего Mac.

3. Кнопка доступна около часа после попытки запуска. Если её нет, снова откройте приложение и вернитесь в настройки. На рабочем Mac обратитесь к администратору. Исключение действует только для этого приложения. Отключать Gatekeeper не нужно.

> **Если macOS сообщает, что приложение повреждено, навредит компьютеру или содержит вредоносное ПО, не открывайте его и не добавляйте исключение.**

[Инструкция Apple](https://support.apple.com/ru-ru/guide/mac-help/mh40616/mac)

**Первый запуск**  
Перетащите локальный файл из Finder или трек из «Музыки» на пэд. Нажмите цифру на клавиатуре, чтобы запустить джингл. В режиме удержания звук остановится, когда вы отпустите клавишу.

**Возможности**  
Разложите звуки по банкам, настройте цвет, громкость и границы фрагмента. Во время джингла zPAD приглушает «Музыку» или весь звук Mac, затем возвращает громкость. Esc останавливает пэд.

**Требования.** Mac с чипом Apple и macOS 14.0 или новее. Треки из стриминга без локального файла загрузить нельзя.

**Статистика и поддержка**  
С вашего согласия приложение отправит на kostudio.art название и случайный номер первого запуска. Счётчик хранит название и хеш номера. Отказ не влияет на функции. Крестик закрывает Donate до перезапуска. Откройте или скопируйте адрес, чтобы отключить напоминание. Donate останется в меню.

## Sound pads for live shows

Play a track in Music, select Music-only ducking and press pad 02. The music fades down while the jingle plays.

### macOS permissions

Open System Settings → Privacy & Security. Use the feature to trigger its macOS prompt. Allow only the permissions for features you use.

- **Automation → Music.** Lets zPAD load the selected Music track, lower the volume during a jingle and restore it afterwards. You can use local files from Finder without controlling Music.

- **Screen & System Audio Recording.** Only for the all-Mac audio mode on macOS 14.2 or later. Allow system audio only so zPAD can lower other apps’ sound. Audio is processed locally without saving a recording. Music-only ducking uses Automation instead.

- **Accessibility.** Only for linking windows. zPAD reads the Music window position and moves it along with the pads. Playing jingles does not require this permission.

If you previously declined, enable the app in the relevant section. Under Automation, expand the app and enable the player. If it is missing, use the feature again. Relaunch the app if macOS asks.

### Install on Mac

> zPAD is free and requires no activation key. This build has no Apple Developer ID signature or Apple notarization. On first launch, macOS may say it cannot verify the developer or check the app for malicious software.

1. Download zPAD-1.6.0-macOS-arm64.dmg from Assets in this GitHub release. Quit the previous version of the app.

2. If the file is in Downloads, run this command in Terminal. Compare all 64 characters of the result with the SHA-256 value below. Delete the file if they differ. A match confirms file integrity but does not guarantee safety.

   ~~~sh
   shasum -a 256 ~/Downloads/zPAD-1.6.0-macOS-arm64.dmg
   ~~~
   SHA-256  
   `b134c3f1d746a94b9340714f7b983726bacacc8132e1ac835aec35ad4fe5cf79`

3. Open the DMG, drag zPAD into Applications and eject the disk image. Open zPAD from Applications. If it starts, installation is complete.

### If macOS blocks the app

1. If macOS cannot verify the developer or check the app, dismiss the alert. Continue only if you trust the source. Open the Apple menu → System Settings → Privacy & Security.

2. Scroll down to Security. Find zPAD, click Open Anyway and confirm by clicking Open. Enter your Mac login password if prompted.

3. The button is available for about an hour after the launch attempt. If missing, try opening the app again and return to Settings. On a managed Mac, contact your administrator. The exception applies only to this app. Leave Gatekeeper enabled.

> **If macOS says the app is damaged, will harm your computer or contains malware, do not open it or add an exception.**

[Apple Support](https://support.apple.com/en-us/guide/mac-help/mh40616/mac)

**Getting started**  
Drop a local file from Finder or a track from Music onto a pad. Press its number key to play a jingle. In hold mode, release the key to stop.

**Features**  
Organize sounds into banks and set colors, volume and trim points. zPAD lowers Music or system audio while a pad plays and restores the level afterwards. Esc stops playback.

**Requirements.** Apple silicon Mac with macOS 14.0 or later. Streaming tracks without a local file cannot be loaded.

**Statistics and support**  
With consent, the app sends its name and a random first-launch ID to kostudio.art. The counter stores the name and a hash of the ID. Declining has no effect on features. Close Donate until next launch or open or copy a wallet address to stop reminders. Donate stays in the app menu.

[Apple · Безопасность macOS / macOS security](https://support.apple.com/en-us/102445)

© 2026 Kirill Kost aka 40a · KoSTudio.art

## Ещё от KoSTudio · More apps

- [zMIX](https://github.com/popalvpizdarez/zMIX) — Плавно переключайте звук между двумя приложениями, например «Музыкой» и VLC. Crossfade between two Mac apps, such as Apple Music and VLC.
- [zMUZ](https://github.com/popalvpizdarez/zMUZ) — Найдите фрагмент на волне и зациклите его. Нужен локальный файл без DRM. See the waveform and loop a passage in a local track from Apple Music.

[Все приложения / All apps](https://kostudio.art/apps/) · [Поддержать разработку / Support development](https://github.com/popalvpizdarez/popalvpizdarez/blob/main/SUPPORT.md)

## Планы и версии · Roadmap and versions

[История версий / Release history](https://github.com/popalvpizdarez/zPAD/releases) · [Открытые вопросы / Open issues](https://github.com/popalvpizdarez/zPAD/issues)

Сейчас собираем отзывы о работе на разных версиях macOS. В предложении опишите, что вы делаете и на каком шаге возникает трудность.  
We’re collecting compatibility reports across macOS versions. Tell us what you tried and where you got stuck.
