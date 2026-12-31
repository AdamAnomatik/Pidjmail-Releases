# Конфиденциальность / Privacy

## Обновления и локальные файлы в 0.7.15 / Updates and local files in 0.7.15

Проверка обновлений обращается к публичному репозиторию Pidjmail-Releases на GitHub по вашему запросу. Вы сами выбираете папку для резервной копии и подтверждаете установку. Для доступа к копии потребуется та же учётная запись Windows. Храните её в защищённом месте. Сеансы сайтов в неё не входят.

Напоминания об ответах хранятся локально. Сравнение вложений может потребовать их загрузки с почтового сервера. Для перетаскивания Pidjmail по подтверждению создаёт обычный файл во временной папке и удаляет его через 15 минут или при нормальном выходе. После сбоя или блокировки файла системой копия может остаться на диске. Проверяйте получателя в чате.

В локальном отчёте о скачке памяти можно отдельно разрешить названия Telegram и VK WorkSpace. Содержимое сообщений и адреса в этот отчёт не включаются.

The update checker contacts the public Pidjmail-Releases repository on GitHub on request. You select the backup folder and confirm installation. Keep your backup secure. It requires the same Windows account and excludes website sessions.

Reply reminders stay local. Comparing files may download attachments from the mail server. When you confirm preparation for dragging, Pidjmail writes a regular temporary file for up to 15 minutes or until normal exit. A crash or a file lock may leave a copy on disk. Check the recipient in the chat.

You may allow local memory spike reports to name Telegram and VK WorkSpace separately. The reports exclude addresses and message contents.

## Память и возврат из трея в 0.7.14 / Memory and tray restore in 0.7.14

В режиме быстрого возврата пустое окно заранее загружает файлы интерфейса с компьютера. Оно получает почту после открытия. Настройка экономии для Telegram и VK WorkSpace меняет поведение изображений и автоматических роликов внутри открытого чата. Сведения о содержимом переписки в отчёт о памяти не попадают.

For a faster restore, an empty window preloads local interface files. It receives mail when you reopen the window. The Telegram and VK WorkSpace memory setting changes image loading and autoplay behavior inside the chat. Memory reports omit conversation content.

## Подтверждения и диагностика в 0.7.13 / Receipts and diagnostics in 0.7.13

Pidjmail распознаёт служебные подтверждения Mail.ru на этом компьютере. Скрытие отчёта в Pidjmail сохраняет оригинал на почтовом сервере. Получатели могут отказаться от подтверждения. Запросы для новых писем можно отключить в разделе **Настройки → Письма**.

Подробные объёмы памяти JavaScript, объектов страницы и кеша запрашиваются локально, когда открыт анализатор. Эти показатели доступны в текущем замере и не записываются в историю. Для их получения содержимое писем и чатов не требуется.

Pidjmail identifies Mail.ru read reports on this computer. Hiding a report in Pidjmail leaves the original on the mail server. Recipients can decline a receipt. To stop requesting receipts for new messages, turn off **Request read receipts** in Settings.

Detailed memory counts for JavaScript, page objects and caches are requested locally while the analyzer is open. They appear in the live view and are omitted from history. Measuring them requires no mail or chat content.

## Анализатор памяти в 0.7.12 / Memory analyzer in 0.7.12

График последних 30 минут и разбивка по процессам Pidjmail отображаются локально. Порог отчёта по умолчанию составляет 1 536 МиБ. При превышении порога в открытом окне Pidjmail сохраняет в папке профиля один файл `memory-limit.json` со временем и объёмами памяти по группам. В отчёте и скопированной сводке чаты объединены. Адреса, тексты писем и чатов, названия сайтов, пути и номера процессов туда не входят. Для отключения записи задайте порог 0. Существующий файл можно удалить вручную. Журналы, открытые в анализаторе, читаются на этом ПК. Отчёт и журналы никуда не отправляются автоматически.

The last 30 minutes of measurements and the breakdown of Pidjmail processes are displayed locally. The default report threshold is 1,536 MiB. If the active window exceeds the threshold, one `memory-limit.json` file in the profile folder records time and memory use by group. The report and copied summary combine all chats and omit addresses, mail and chat content, website names, paths and process IDs. Set the threshold to 0 to stop recording. You can delete the existing file manually. The analyzer reads imported logs locally. Reports and logs are never sent automatically.

## Поиск писем в 0.7.11 / Mail search in 0.7.11

Индекс загруженных писем создаётся заново при каждом запуске. Часть индекса может временно храниться на диске в зашифрованном виде. Файл освобождается при завершении процесса. Для писем без индекса сохраняется прямой поиск. История пополняется при нажатии Enter и открытии найденного письма. Она хранится только в памяти до выхода из программы или ручной очистки.

The search index for downloaded messages is rebuilt on launch. Parts of it may use temporary encrypted storage on disk. The operating system releases this file when the process exits. Messages outside the index are searched directly. Pressing Enter or opening a result adds a query to the session history, kept only in memory until you clear it or quit the app.

## Ключ профиля / Profile key

Ключ в `encryption-key.json` уже защищён Windows DPAPI; это не открытый пароль или ключ AES. Резервная копия должна включать его и `Browser/Local State`. При недоступном ключе прежние enc сохраняются; новый профиль создаётся отдельно только по выбору пользователя.

The key in `encryption-key.json` is already wrapped by Windows DPAPI, not a plaintext password or AES key. Include it and `Browser/Local State` in backups. Original encrypted files are preserved when a key is unavailable; a separate fresh profile requires the user's explicit choice.

18 November 2026 · Pidjmail 0.5.0

## Русский

Название, картинка и цвет ящика хранятся в зашифрованном профиле. Они используются в интерфейсе и уведомлениях, но не отправляются с письмами. Вход в YouTube открывает обычный браузер; его сеанс не переносится во встроенную панель.

MCP выключен по умолчанию. При включении подключённый adamanomatik может искать/читать письма и локальные контакты, события, задачи, создавать черновики/события/задачи. Отправка и корзина требуют подтверждения в Pidjmail. Пароли, API-ключи и исходные файлы вложений через инструменты не выдаются. Сервер доступен только на loopback с отдельным ключом; экспорт конфигурации содержит этот ключ обычным текстом и предназначен для закрытого хранения. Отключение отзывает ключ. Внешний сервер/туннель автоматически не настраивается; неподтверждённые действия не сохраняются и не повторяются после перезапуска.

Почта соединяется напрямую с выбранным IMAP/SMTP-провайдером по TLS или обязательному STARTTLS. У Pidjmail нет собственного сервера почты, рекламного SDK или сбора аналитики. Чтение писем безопасным текстом не загружает внешние изображения и пиксели.

После проверки подключения пользователь выбирает папку писем и загрузку вложений для работы без интернета. Кэш до 100 писем на папку и скачанные вложения шифруются Electron safeStorage с защитой учётной записи Windows. Профиль, пароли, API-ключи, черновики, очередь, контакты, события, задачи, подписи, аватар и настройки также зашифрованы. Путь виден в настройках хранения. По умолчанию профиль находится в соседней с установкой папке Pidjmail Data, на том же диске. Выбор другого диска для первого ящика переносит туда профиль. В %APPDATA%/Pidjmail-location.json хранится только указатель пути. При недоступном диске нет переключения на C:. При миграции прежний зашифрованный профиль сохраняется.

По умолчанию входящие вложения просматриваются в памяти. «Сохранить как…» записывает файл по выбранному пути. Включённое пользователем автоматическое сохранение записывает обычные, незашифрованные файлы в выбранную папку. Зашифрованный кэш для работы без интернета — отдельная настройка. Исходящие вложения входят в зашифрованную очередь/черновик.

Помощник выключен по умолчанию. «Найти модели на ПК» запрашивает названия моделей на 127.0.0.1 (порты 11434, 1234 и 8080) и проверяет заголовки GGUF в типовых папках. Путь выбранного файла или имя сервера и модели хранятся в зашифрованном профиле. Доверяйте только известным вам серверам и файлам. Локальный сервер получает содержимое запросов и доступные модели результаты работы с письмами. Настройки и сетевое поведение этого сервера контролирует его владелец. Поиск не загружает модель. Загрузка Qwen или движка llama.cpp выполняется только по отдельной команде.

Свой ключ OpenRouter проверяется у OpenRouter и сохраняется в зашифрованном профиле. Можно также войти через браузер. Облачный помощник отправляет запрос выбранному сервису. Перед первым запросом с доступом к почте требуется подтверждение. Тарифы и лимиты определяет провайдер.

Почта проверяется автоматически, в том числе через IMAP IDLE. Уведомления могут показывать тему письма или название задачи; текст и звук почты, календаря и досок настраиваются отдельно. Сворачивание сохраняет работу в трее, полный выход её прекращает. Подтверждения прочтения зависят от решения получателя. Внешние ссылки открываются по действию пользователя. Выпуски обслуживает GitHub.

Обычное удаление приложения сохраняет профиль и папки писем. Отключение ящика не удаляет серверную почту и локальную папку. Для окончательного удаления закройте приложение и удалите профиль, выбранные папки и собственные резервные копии; сохранённые обычные файлы удаляются отдельно. Не переносите зашифрованный профиль между пользователями Windows.

Не публикуйте пароли, ключи, профили и переписку в [обращениях](https://github.com/AdamAnomatik/Pidjmail-Releases/issues). Уязвимости: [SECURITY.md](SECURITY.md).

Ограниченный локальный журнал renderer-health.jsonl в текущей папке профиля содержит только время и системные коды состояния интерфейса. В нём нет адресов, переписки, паролей и URL; автоматической отправки журнала нет.

С версии 0.7.10 для длинных текстов из архива приложение создаёт временный зашифрованный файл. Его имя удаляется до записи данных, а место освобождается при закрытии процесса. При невозможности создать такой файл используется память. Краткие фрагменты писем запрашиваются при прокрутке.

В папке профиля `runtime-active.json` содержит последние замеры текущего сеанса и удаляется при штатном выходе. После сбоя, зависания или прерванного сеанса в `last-failure.json` может сохраняться последний отчёт. В нём есть время, версия, код события, виды активных операций и до 60 замеров памяти. Эти локальные файлы не отправляются разработчику автоматически.

В локальный файл `Pidjmail.log` записываются технические события работы приложения. С версии 0.7.9 запись `process-memory` содержит только время, версию, идентификатор сеанса, признак фонового режима, число процессов и суммарный расход памяти по категориям. В ней нет названий чатов, адресов и содержимого переписок. Журнал автоматически никуда не отправляется.

Вкладка «Чат» загружает официальные веб-приложения VK WorkSpace, Google Chat, Telegram, WhatsApp и MAX в раздельных сессиях. Почта и нативные функции Pidjmail недоступны этим страницам. При подключении сервис получает обычные запросы браузера по своим условиям. Cookies и ограниченный localStorage хранятся в зашифрованном профиле; IndexedDB и остальное веб-хранилище остаются в памяти, поэтому возможен повторный вход. Микрофон/камера запрещены, уведомления включаются по выбору. Загрузка файла открывает Save As. Отключение очищает активную сессию и её запись в текущем профиле; серверные сообщения и обычные зашифрованные резервные копии сохраняются.

## English

Mailbox names, images and colors are saved in the encrypted profile. They are used in the interface and notifications and are excluded from outgoing email. YouTube sign-in opens your regular browser; its session stays separate from the embedded panel.

MCP is off by default. When enabled, the connected adamanomatik can search/read mail and local contacts, events and tasks, and create drafts/events/tasks. Sending and moving mail to Trash require approval inside Pidjmail. Tools do not return mail passwords, API keys or original attachment files. The server uses loopback and a separate key. Configuration exports contain that key in plaintext and must be kept private; disabling access revokes it. No public server/tunnel is configured automatically. Unapproved actions are memory-only and are not replayed after restart.

Mail connects directly to the selected provider through TLS or mandatory STARTTLS. Pidjmail has no mail relay, advertising SDK or usage analytics. Text-only mail display does not load remote images or tracking pixels.

After verification, choose a mail folder and whether to cache attachments offline. The bounded cache (100 messages per folder), offline attachments and application profile are encrypted using Electron safeStorage and Windows user protection. The profile includes credentials, optional API keys, drafts, queue, contacts, events, tasks, signatures, avatar and settings. Paths are shown in Data storage. The default profile is in Pidjmail Data beside the installation directory, on the same drive. Choosing a different drive for the first mailbox moves the profile too. %APPDATA%/Pidjmail-location.json holds only its path. There is no fallback to C: if a drive is unavailable. Legacy encrypted profiles are preserved during migration.

Incoming attachments are previewed in memory by default. Save As writes a file to the selected path. User-enabled automatic saving exports ordinary, unencrypted files to the chosen folder. Encrypted offline caching is a separate option. Outgoing attachments are included in encrypted drafts and queue.

The assistant is off by default. Local discovery queries model names on 127.0.0.1 (ports 11434, 1234 and 8080) and checks GGUF headers in common folders. The selected file path or server and model names are stored in the encrypted profile. Only use trusted files and services. A local server receives prompts and any mail results shared with the model. Its operator controls how it handles data and network access. Downloads of Qwen or llama.cpp require a separate action.

OpenRouter checks your API key before Pidjmail stores it in the encrypted profile. Browser sign-in is also available. Cloud requests go to your chosen service. Pidjmail asks for confirmation before the first cloud request with mail access. Provider pricing and limits apply.

Mail updates automatically, including through IMAP IDLE. Notifications may show mail subjects or task titles. Mail, Calendar and Boards have separate text/sound settings. Minimize keeps the app running in the tray; Quit stops it. Read receipts depend on recipients. External links open on user action. GitHub hosts release downloads.

Normal uninstall preserves the profile and mail folders. Disconnecting a mailbox preserves its local folder and server mail. For permanent deletion, quit and remove the profile, chosen folders and backup copies; exported files are separate. Do not transfer encrypted profiles between Windows users.

Never publish credentials, profiles or private mail in [issues](https://github.com/AdamAnomatik/Pidjmail-Releases/issues). See [SECURITY.md](SECURITY.md).

A bounded local renderer-health.jsonl in the current profile folder records timestamps and interface status codes only, without addresses, mail content, credentials or URLs. It is not uploaded automatically.

Since 0.7.10, Pidjmail uses an encrypted temporary file for long message bodies restored from the archive. Its name is removed before writing any data. The operating system releases the space when the process exits. If this file cannot be created, Pidjmail uses memory. The list requests short excerpts as you scroll.

In the profile directory, `runtime-active.json` holds recent counters and is removed on normal exit. After a crash, freeze or interrupted session, `last-failure.json` can hold the latest report. It contains the time, version, event code, operation categories and up to 60 memory samples. Pidjmail does not automatically send these files to the developer.

The local `Pidjmail.log` file records technical events. Starting with version 0.7.9, the `process-memory` entry contains a timestamp, version, session identifier, background status, process count and aggregate memory usage by category. It excludes chat names, addresses and message content. This log stays on the device unless you choose to share it.

Chat loads official VK WorkSpace, Google Chat, Telegram, WhatsApp and MAX web apps in separate sessions without mail/native bridge access. These services receive normal browser requests under their terms. Cookies and bounded localStorage are encrypted in the profile; IndexedDB and other web storage are memory-only, so sign-in may be required again. Microphone/camera permissions are denied, notifications are optional, file downloads use Save As. Disconnect clears the active session and its current profile entry; server messages and normal encrypted backups remain.

В 0.2.9 веб-чат имеет только узкий мост уведомлений: разрешение, ограниченные текстовые поля и обратный click. Доступа к почте, MCP, файлам и ключам нет. Заголовок страницы может использоваться для локального счётчика; текст уведомления попадает в локальный центр уведомлений и баннер Windows. Подсказки получателей строятся локально из контактов и загруженных исходящих.

In 0.2.9 chat pages have a narrow notification bridge only: permission, bounded text fields and click callbacks. They cannot access mail, MCP, files or keys. A page title may supply the local badge count; notification text can appear in the local notification history and Windows banners. Recipient suggestions use local contacts and cached sent mail.

С версии 0.7.8 Pidjmail не подключает облачные диски и Google Таблицы. Резервные копии могут содержать прежние данные подключений. При необходимости отзовите доступ в настройках аккаунта у провайдера.

Cloud drives and Google Sheets connections were removed in 0.7.8. Backups can retain previous connection data. Revoke any existing permissions in the provider’s account settings. Mail history fetches older headers as you browse. Opened texts remain cached.

Pidjmail desktop popups can show notification text outside the main window, including while the app is in the tray. Common appearance settings are local, with separate category text/sound permissions. These are application windows, not Windows notification-center banners; a standard Windows style is also available. Popup contents use bounded plain text in an isolated local window with no mail or file bridge. External chat services still need to emit notifications; appearance settings do not create a new server subscription.

При включённом «Доступ к почте и вложениям» облачный помощник передаёт выбранному сервису нужные для запроса результаты поиска, тексты писем и вложений и данные контактов/календаря/досок. Доступ можно выключить; скрытой фоновой отправки всего ящика нет. Инструментов отправки/удаления писем у помощника нет. Реестры сохраняются только по вашей кнопке. Выбор монитора и прозрачность уведомлений хранятся локально.

With mail and attachment access enabled, the cloud assistant may send the selected service the search results, email and attachment text and relevant contacts/calendar/board data needed for your request. Disable this access for text-only help. It does not secretly upload the whole mailbox in the background and has no send/delete tools. Registers are saved only when you click Save. Notification display and opacity preferences stay local.


В 0.4.0 новые адресаты исходящих писем автоматически добавляются в локальные зашифрованные контакты. YouTube открывает официальный сайт в отдельной сессии без доступа к почте и нативным функциям Pidjmail. Google/YouTube получают обычные браузерные запросы по своим условиям. Отделение окна не меняет сессию; разрешённые cookies и ограниченный localStorage сохраняются в зашифрованном профиле.

In 0.4.0, new outgoing recipients are automatically added to local encrypted contacts. YouTube opens its official website in a separate session without access to mail or Pidjmail native functions. Google/YouTube receive normal browser requests under their terms. Detaching the window keeps the same session; allowed cookies and bounded localStorage are saved in the encrypted profile.
