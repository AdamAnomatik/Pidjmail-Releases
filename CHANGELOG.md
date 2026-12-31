# История изменений / Changelog

## [0.7.15](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.15) · Почта и чаты, вложения, быстрые команды / Mail and chats, attachments, quick commands

- Фильтры, группировка по отправителю и ответы на письма в большом ящике работают с частью списка вокруг открытого письма. «Отправленные» и архив также загружаются по мере прокрутки.
- В **Настройки → Память** добавлен режим «Облегчённые чаты» для Telegram и VK WorkSpace. Он выгружает крупные фотографии с заданными размерами, когда они далеко за пределами экрана. При прокрутке они могут загрузиться повторно.
- **Ctrl+Shift+M** показывает расход по процессам. Можно включить автоочистку кеша при превышении порога и отдельно сохранять данные Telegram и VK WorkSpace в локальном отчёте о скачке.
- **Ctrl+K** открывает команды, поиск писем и вложений, контакты, создание задачи и проверку обновлений. Перед установкой Pidjmail проверяет SHA-256 по данным GitHub и делает резервную копию. Поддерживается возврат к предыдущему выпуску.
- В «Центре вложений» доступны фильтры, история версий по имени, сравнение содержимого и сохранение в ZIP. Файл из письма можно подготовить для переноса в чат. Отправку нужно подтвердить в самом чате.
- Отметьте «Жду ответа» и выберите срок. Напоминание остаётся у вас. Перед отправкой Pidjmail предупреждает о пропущенном вложении, пустой теме, возможном повторе и новых внешних адресатах в смешанной рассылке.

- In large mailboxes, filters, grouping by sender and replies now use a window of rows near the open message. Sent and Archive also load as you scroll.
- Turn on **Lightweight chats** under **Settings → Memory** for Telegram and VK WorkSpace. Large photos with fixed dimensions can be unloaded far from the viewport. Scrolling back may download them again.
- Press **Ctrl+Shift+M** to see memory by process. Enable automatic cache cleanup at the threshold and optionally list Telegram and VK WorkSpace separately in local spike reports.
- Press **Ctrl+K** for commands, mail and attachment search, contacts, new tasks and update checks. Before installation Pidjmail verifies the SHA-256 digest from GitHub and makes a backup. You can return to the previous release.
- The attachment center has filters, version history by filename, content comparison and ZIP export. Prepare a file for dragging from a message into a chat, then confirm sending in the chat.
- Set a private reply deadline when composing. Pidjmail also checks for missing attachments, blank subjects, potential duplicates and unfamiliar external addresses on mixed recipient lists.

## [0.7.14](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.14) · Память почты и чатов, возврат из трея / Mail and chat memory, tray restore

- **Почта рядом с чатом.** В больших «Входящих» окно получает строки по мере прокрутки. Открытое письмо остаётся доступным, даже если прокрутить список до самого конца. Счётчики относятся ко всей папке. В очень больших папках исправлен скачок списка при нажатии на флажок в конце.
- **Telegram и VK WorkSpace.** В разделе **Настройки → Память** можно управлять экономией медиа. Она включена по умолчанию. Изображения загружаются по мере прокрутки, беззвучные автоматические ролики можно запустить нажатием.
- **Переключение чатов.** Если выгрузка скрытого чата завершилась с опозданием, повторно открытая панель возвращает страницу сервиса. Раньше она могла остаться пустой.
- **Возврат из трея.** После глубокого сна Pidjmail заранее подготавливает пустое окно. При возврате первой появляется почта, чат подключается отдельно. В режиме экономии окно загружается при открытии.
- **Анализатор памяти.** Нажмите **Ctrl+Shift+M**, чтобы посмотреть время возврата из трея и сравнить число писем в архиве с числом строк в окне. При превышении заданного порога видно, где сильнее вырос расход и сколько памяти осталось занято при повторном замере.

- **Mail alongside chat.** In large inboxes, Pidjmail loads rows as you scroll. The selected message stays available even at the opposite end of the list. Counters cover the whole folder. Selecting a checkbox at the end of a very large folder now keeps the list in place.
- **Telegram and VK WorkSpace.** The new option in **Settings → Memory** is on by default. It defers loading images and pauses muted autoplay clips. Click a clip to play it.
- **Switching chats.** If a hidden chat finishes unloading after you reopen it, Pidjmail restores the page. Previously the panel could stay blank.
- **Returning from the tray.** Pidjmail prepares an empty window during deep sleep. Mail appears first while chat reconnects separately. In economy mode the window loads when you reopen the app.
- **Memory analyzer.** Press **Ctrl+Shift+M** to see how long it took to restore the window and compare the number of loaded rows with the size of your archive. When memory crosses the chosen threshold, check which group grew the most and how much memory was in use at the next reading.

## [0.7.13](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.13) · Почта после сворачивания и галочки прочтения / Tray restore and read receipts

- **Галочки в «Отправленных».** Pidjmail скрывает распознанные отчёты Mail.ru о прочтении во входящих, поиске, счётчиках и уведомлениях. Если письмо и адресат определены однозначно, у отправленного письма появляется галочка. Оригинал подтверждения остаётся на сервере.
- **Возврат из трея.** Сохраняются тема оформления, выбранное письмо и позиция в списке. Письмо можно читать, пока загружается остальной архив.
- **Большие ящики.** Хранение текстов и повторный поиск требуют меньше памяти. При изменении меток и применении правил программа обновляет затронутые строки. Редко используемые панели загружаются при открытии.
- **Память чатов.** Нажмите **Ctrl+Shift+M** и раскройте строку почты, Telegram или VK WorkSpace. В режиме **Сейчас** видны данные JavaScript, объекты страницы и кеш изображений. Можно сравнить нагрузку на процессор и диск.
- **Групповые действия.** Поздний ответ о восстановлении из корзины больше не снимает галочки с новой группы писем. Если один ящик отклонил перемещение, для повтора остаются выделенными только необработанные письма.

- **Read receipts in Sent.** Pidjmail hides recognized Mail.ru read reports from the inbox, search results, unread counts and notifications. When it can identify the original message and recipient, it shows a checkmark in Sent. The report stays on the mail server.
- **Returning from the tray.** Pidjmail keeps your theme, selected message and scroll position. You can read the message while the rest of the mailbox loads.
- **Large mailboxes.** Storing message text and repeating searches now take less memory. Label and rule changes update the affected rows. Less frequently used panels load when you open them.
- **Chat memory.** Press **Ctrl+Shift+M** and expand the mail, Telegram or VK WorkSpace row. The **Live** view shows JavaScript data, page objects and the image cache. You can also compare CPU and disk activity.
- **Bulk actions.** A delayed restore from Trash no longer clears your new selection. If one mailbox rejects a move, only the remaining messages stay selected for retry.

## [0.7.12](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.12) · Анализатор памяти и возврат из трея / Memory analyzer and tray restore

- Нажмите **Ctrl+Shift+M**, чтобы увидеть, сколько памяти занимают почта, Telegram, VK WorkSpace, YouTube, графика и фоновые процессы. Анализатор открывается рядом с рабочими панелями. Можно выбрать момент на графике и нажать **Сравнить отсюда**.
- В больших ящиках список запрашивает темы и адресатов входящих писем по мере прокрутки. После закрытия письма Pidjmail раньше освобождает память, занятую вложениями.
- Поиск по большим архивам расходует меньше памяти при серии запросов. Программа очищает временные списки и использует их снова, в том числе после отмены поиска.
- Когда выключена настройка **Держать чаты загруженными**, после переключения сервисов Pidjmail быстрее выгружает скрытый чат. Активный чат, незавершённое сообщение, скачивание и воспроизведение защищены от выгрузки. Уведомления выгруженного чата могут задерживаться.
- После глубокого сна сначала появляются выбранное письмо и видимые строки. Остальная почта подгружается в фоне. Выделить весь список можно после завершения загрузки.
- Если Google отклоняет вход на сайт YouTube после подтверждения, из панели можно вернуться к подключённым подпискам или открыть вход в браузере. Вход на сайт в браузере действует только там.

- Press **Ctrl+Shift+M** to see how much memory mail, Telegram, VK WorkSpace, YouTube, graphics and background processes use. The analyzer opens beside your work. Pick a point on the chart and click **Compare from here**.
- Large inboxes fetch subjects and recipients as you scroll. Pidjmail releases cached attachments sooner after you close a message.
- Repeated searches in large mailboxes use less memory. Pidjmail clears temporary result lists and reuses their storage, including after a cancelled search.
- When the option to keep chats loaded is off, switching services unloads the previous chat sooner. The active chat, unsent drafts, downloads and media playback stay open. Notifications from unloaded chats may arrive later.
- After deep sleep, the selected message and visible rows return first. The rest of the mailbox loads in the background. Select all becomes available when the full list is ready.
- If Google declines a YouTube website sign-in after confirmation, you can reopen connected subscriptions in Pidjmail or sign in to the site in the browser. The browser session stays in the browser.

## [0.7.11](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.11) · Поиск и память / Search and memory

- В открытом окне Pidjmail экономит память на повторяющихся адресах и фрагментах писем. Для больших ящиков список запрашивает подробности вложений при открытии письма.
- Поиск по загруженной почте использует локальный индекс. Можно искать по тексту, номеру договора, имени файла и отправителю. При изменении запроса Pidjmail отменяет предыдущий поиск. Письма доступны для поиска и во время индексации.
- Совпадения подсвечиваются в теме и тексте, в том числе в HTML-письмах. Нажмите **Ctrl+F**, чтобы открыть поиск. В пустом поле нажмите **↓** или значок часов, чтобы увидеть до шести последних запросов и кнопку **Очистить историю**.
- В **Настройках → Память** можно выбрать экономичный режим, сбалансированный режим или максимальную скорость. По умолчанию выбран сбалансированный. Когда свободной памяти мало, приложение уменьшает кеши и раньше выгружает скрытые чаты. Уведомления выгруженных чатов могут задерживаться.
- В том же разделе видны ход индексации, пик частной памяти и резкие скачки расхода по группам процессов. Данные остаются на компьютере.

- The open window uses less memory for repeated addresses and message snippets. Large mailboxes load attachment details when you open a message.
- Search uses a local index for downloaded mail. You can look up message text, invoice numbers, filenames and senders. Changing a query cancels the previous search. Messages remain searchable while indexing runs.
- Matches are highlighted in subjects and message bodies, including HTML mail. Press **Ctrl+F** to search. With the field empty, press **↓** or click the clock to see up to six searches from this session and a **Clear history** button.
- **Settings → Memory** offers Memory saver, Balanced and Maximum speed. Balanced is the default. When available memory runs low, Pidjmail shrinks caches and unloads hidden chats sooner. Notifications from unloaded chats may arrive later.
- The same panel shows indexing progress, peak private memory and rapid growth by process group. These details stay on your computer.

## [0.7.10](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.10) · Глубокий сон и архив почты / Deep sleep and mail archive

- Окно открывается, пока Pidjmail читает почтовый архив. Список запрашивает фрагменты длинных писем для видимых строк. Поиск, чтение, ответ и пересылка используют полный текст.
- Длинные тексты из архива хранятся во временном зашифрованном файле. Если диск недоступен для такой записи, приложение использует сжатие в памяти. Формат почтового архива сохранён.
- При возврате в Telegram и VK WorkSpace повторно используются небольшие кеши. Неактивные страницы освобождают память, если нет незавершённого ввода, загрузок или воспроизведения. Уведомления выгруженных чатов могут задерживаться.
- В **Настройках → Память** появился глубокий сон, включённый по умолчанию. Через 30 секунд после сворачивания окно почты и чатов выгружается, если в нём нет незавершённой работы. Проверка входящих, очередь отправки и напоминания продолжают работать. При возврате восстанавливается выбранное письмо.
- Просмотр больших PDF в Windows расходует меньше графической памяти при увеличении и повороте страниц.
- В разделе **Память** видны последние замеры и отчёт о последнем сбое или прерванном сеансе. Отчёт остаётся на компьютере. В нём нет адресов, текста писем, переписок или ключей.

- The window opens while Pidjmail reads the mailbox. Only visible rows request snippets of long messages. Reading, search, replies and forwarding still use the full text.
- Long archived messages use temporary encrypted storage with a compressed memory fallback. The mailbox format is unchanged.
- Telegram and VK WorkSpace reuse small caches when you return. Inactive pages can unload when there is no unfinished input, transfer or playback. Notifications from unloaded chats may arrive later.
- **Deep sleep** is on by default in **Settings → Memory**. After 30 seconds minimized, an idle mail and chat window unloads. Inbox checks, scheduled sending and reminders continue. The selected message reopens when you return.
- Zooming and rotating large PDFs uses less graphics memory on Windows.
- **Memory** also shows recent samples and a local report for the latest failure or interrupted session. The report stays on the device and excludes addresses, messages, chats and keys.

## [0.7.9](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.9) · Память и чаты / Memory and chats

- Обновлены светлая и тёмная темы, список писем, панель чтения и значок приложения в Windows. Шрифты Onest и Unbounded входят в установщик и работают без интернета.
- В открытом окне Pidjmail хранит подходящие тексты писем в сжатом виде и передаёт большие списки частями. Формат почтового архива на диске не изменился. Полный текст остаётся доступен для чтения, поиска и ответа.
- Если «Держать чаты загруженными» выключено, после переключения прежний чат выгружается через 12 секунд. После сворачивания действует прежняя задержка в 5 секунд. Вход сохраняется. Воспроизведение, незавершённый ввод, загрузки и отдельные окна могут удерживать страницу. Уведомления выгруженного чата могут задерживаться.
- Длинные списки черновиков и переписка с одним отправителем теперь показывают только строки рядом с видимой областью. Прокрутка больше не требует пересчитывать высоту всего списка при каждом уточнении размера строки.
- В разделе **Настройки → Память** видны расходы отдельных процессов и чатов, частная память и объём сжатых текстов. Общие страницы памяти могут учитываться в нескольких процессах. Складывать два итоговых показателя не нужно.

- Both themes, the message list, the reading pane and the Windows app icon have a new look. The installer includes Onest and Unbounded fonts for offline use.
- Pidjmail compresses eligible message text in memory while the window is open and sends large lists to the window in batches. The archive on disk keeps its existing format. Full messages remain available for reading, search and replies.
- With **Keep chats loaded** off, the previous chat unloads 12 seconds after a switch. Minimizing still uses a five-second delay. Sessions stay signed in. Playback, unfinished input, downloads and separate windows can keep a page active. Notifications from unloaded chats may be delayed.
- Long draft lists and conversations with a single sender now render only rows near the viewport. Measuring one row no longer requires recalculating the entire list.
- **Settings → Memory** shows individual processes and chats, private memory and compressed message sizes. Shared pages can be counted in several processes. The two totals should be read separately.

## [0.7.8](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.8) · Почта, память и помощник / Mail, memory and AI

- При чтении в узком окне скрытый список писем больше не разворачивается целиком. В тёмной теме текст входящих HTML-писем с чёрным шрифтом остаётся читаемым.
- После пяти секунд в свёрнутом состоянии Pidjmail освобождает неактивные веб-панели, кэш просмотра писем и простаивающий встроенный сервер модели. Воспроизведение, загрузки и незавершённый ввод могут удерживать страницу. Пока чат выгружен, его уведомления могут приходить с задержкой.
- **YouTube → Войти на сайт** открывает форму Google в панели. Это отдельный вход от подключения подписок через API. Google может ограничить вход во встроенном окне.
- В **Настройки → Pidjmail AI** можно вставить свой ключ OpenRouter и оставить `openrouter/free` для бесплатных моделей. Действуют лимиты провайдера.
- **Найти модели на ПК** проверяет локальные серверы Ollama, LM Studio и llama.cpp и типовые папки с GGUF. Можно выбрать файл или папку самостоятельно. Поиск ничего не скачивает.
- Обратный отсчёт отмены отправки виден слева внизу. Убраны подключения облачных дисков и Google Таблиц. Просмотр вложений Excel сохранён.

- The hidden message list stays small when you read in a narrow window. Dark mode adjusts black text in incoming HTML mail.
- After five seconds minimized, Pidjmail releases idle web panels, cached message previews and the idle bundled model server. Active media, downloads or unfinished input may keep a page loaded. Notifications from unloaded chats can be delayed.
- **YouTube → Sign in to the site** opens Google sign-in in the panel. This is separate from the subscriptions API. Google may restrict embedded sign-in.
- Under **Settings → Pidjmail AI**, enter an OpenRouter key and keep `openrouter/free` for free models, subject to provider limits.
- **Find models on this PC** checks local Ollama, LM Studio and llama.cpp services and common GGUF folders. You can pick a file or folder. Discovery does not download models.
- Undo send now counts down at the lower left. Cloud drive and Google Sheets connections have been removed. Excel attachment previews remain available.

## [0.7.7](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.7) · Память, почта и YouTube / Memory, mail and YouTube

- При быстром просмотре почты Pidjmail пропускает лишние запросы к серверу. Если соединение медленное, можно читать ранее сохранённый текст письма. Обновлены библиотеки обработки HTML-писем.
- После удаления вложений из редактора освобождается память. Снижен расход памяти при чтении писем с картинками и просмотре больших PDF. Для смены меток реже требуется перезаписывать весь архив.
- YouTube остаётся видимым в узкой панели и в режиме «По датам». Кнопка включается в разделе «Настройки → Внешний вид» в режиме «Комбайн». Для подписок нужен отдельный вход Google.

Перед обновлением сохраните полную резервную копию папки профиля вместе с ключом, данными браузера и всеми отдельными папками почты. Версия 0.7.5 и более ранние выпуски не читают новый журнал изменений меток и новый кэш крупных вложений. Для отката восстановите копию, сделанную до обновления. Обычное удаление программы сохраняет профиль.

- Skipping through messages now sends fewer requests to the mail server. On a slow connection you can read the previously saved text while the formatted message loads. We updated the libraries that process HTML email.
- Removing attachments from the editor frees memory. Messages with images and large PDF previews use less memory. Changing labels requires fewer full mailbox writes.
- YouTube stays visible in a narrow pane and in the By date view. Under Settings → Appearance, choose All tools and enable the YouTube button. Subscriptions require a separate Google sign-in.

Before updating, back up your complete profile, including its key, browser data and all separate mail folders. Version 0.7.5 and earlier cannot read the new label change journal or the new cache for large attachments. To roll back, restore the backup you made before updating. A normal uninstall keeps the profile.

## [0.7.5](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.5) · Чтение почты и YouTube / Mail reading and YouTube

- Письмо с одной автоподписью больше не попадает в черновики. Непрочитанное письмо открывается в области чтения и остаётся на экране после прочтения.
- «Входящие» и «Отправленные» закреплены над списком папок. В свёрнутой панели видны папки и счётчики. Действия с письмом доступны при наведении и с клавиатуры.
- Сокращены повторные загрузки оформленных писем. При открытии YouTube и сохранении входа приложение выполняет меньше фоновой работы с почтой.

- A new message containing only your automatic signature no longer creates a draft. Selecting an unread message opens it in the reader and keeps it there after it is marked as read.
- Inbox and Sent stay in view when you scroll. The collapsed sidebar shows folders and their counts. Hover over the message toolbar or focus it with the keyboard to reveal its actions.
- Formatted messages need fewer repeat downloads. Opening YouTube and saving its sign-in now trigger less background mail processing.

## [0.7.4](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.4) · Запуск и проверка входящих / Startup and inbox checks

- При запуске Pidjmail проверяет входящие. Полное сканирование папок выполняется только при необходимости.
- Фоновые проверки входящих используют индекс папок каждого ящика. Если изменений нет, Pidjmail пропускает повторную запись профиля.

- Pidjmail checks the inbox at startup and scans all folders only when needed.
- Background inbox checks reuse each account’s folder index and skip writing the profile again when nothing has changed.

## [0.7.3](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.3) · Черновики и работа с почтой / Drafts and mail

- Черновики синхронизируются с папкой ящика. Добавлены поиск по папке, перестановка папок, форматирование и исправление орфографии в письме.
- Drafts sync with the mailbox Drafts folder. You can search within a folder, reorder folders, format messages and apply spelling suggestions.

## [0.7.2](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.2) · Память, скорость и скачивание / Memory, speed and downloads

- Чаты, которые сейчас не открыты, через минуту выгружаются из памяти. Вход сохраняется, чат загрузится заново при открытии. Чтобы уведомления чатов приходили постоянно, включите «Настройки → Память → Держать чаты загруженными».
- YouTube и облачные диски в фоне тоже освобождают память через минуту. Данные писем занимают меньше памяти.
- Письма и вложения, открытые одно за другим, открываются быстрее: соединение с почтовым сервером переиспользуется.
- Сканы чертежей в PDF больше не рябят при уменьшении, а изображения не обрезаются снизу при увеличении.
- При скачивании вложения или архива в углу окна видны ход загрузки и кнопка «Показать в папке».
- В разделе «Память» видно, что занимает основной процесс, и каждый процесс подписан по содержимому.

- Chats you are not viewing are unloaded from memory after a minute. You stay signed in, and a chat loads again when you open it. For live chat notifications, turn on Settings → Memory → Keep chats loaded.
- YouTube and cloud drives in the background also free memory after a minute. Mail data takes less memory.
- Messages and attachments opened one after another open faster: the mail server connection is reused.
- Scanned drawings in PDFs no longer shimmer when reduced, and images are no longer cut off at the bottom when zoomed.
- Saving an attachment or an archive shows progress in the corner and a Show in folder button.
- The Memory section shows what the main process holds and names every process by what it shows.

## [0.7.1](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.1) · Пересылка, чертежи, Word и YouTube / Forwarding, drawings, Word and YouTube

- Окно нового письма можно закрыть, пока загружаются вложения пересылаемого письма: черновик сохранится, а файлы добавятся в него сами. Пересылка загружает файлы быстрее.
- Логотипы и картинки подписи из текста пересылаемого письма больше не становятся вложениями.
- Чертежи и широкие листы PDF занимают всю ширину окна и остаются чёткими при увеличении до 600 %.
- В документах Word отображаются логотипы в форматах EMF и WMF, текст в таблицах не наезжает на рамки.
- Исправлен вход в YouTube: панель больше не получает ответ «браузер не поддерживается».
- Новый раздел «Настройки → Память» показывает, сколько памяти занимают окно почты, каждый чат, YouTube и облачные диски.

- You can close the composer while a forwarded message's attachments are loading: the draft is saved and the files are added to it when ready. Forwarding loads files faster.
- Logos and signature pictures in the forwarded text are no longer added as attachments.
- Drawings and wide PDF sheets fill the window width and stay sharp when zoomed up to 600%.
- Word documents show EMF and WMF logos, and table text no longer overlaps cell borders.
- Fixed YouTube sign-in: the panel no longer gets a “browser not supported” message.
- The new Settings → Memory section shows how much memory the mail window, each chat, YouTube and cloud drives use.

## [0.7.0](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.0) · Исправления, просмотр вложений и оформление / Fixes, attachment viewer and design

- Пересылка письма с вложениями открывает окно сразу, файлы догружаются в фоне. Кнопка «Отправить» всегда видна внизу окна, отправка также по Ctrl+Enter.
- Ссылки из чатов и YouTube открываются в браузере. Вход в аккаунт YouTube выполняется прямо в панели Pidjmail.
- Свёрнутый Pidjmail остаётся в панели задач со счётчиком непрочитанных. Скрыть программу только в трей можно в настройках кнопки «Закрыть».
- Уведомления запоминают точное место, куда их перетащили, и находят свой монитор после перезапуска.
- Картинка из подписи больше не считается вложением. Ссылки-картинки в письмах, например кнопки Яндекс Диска, остаются видимыми.
- Новое окно просмотра вложений: PDF по ширине, чёткие страницы с выделением текста, удобные масштаб и перелистывание.
- Меньше расход памяти при работе с вложениями и черновиками. Новый шрифт Inter и более плотная вёрстка.

- Forwarding a message with attachments opens the composer at once while the files load in the background. The Send button always stays visible, and Ctrl+Enter sends.
- Links from chats and YouTube open in your browser. You can sign in to YouTube directly in the Pidjmail panel.
- A minimized Pidjmail stays in the taskbar with the unread count. Hiding it only in the tray is available in the Close button settings.
- Notifications remember the exact place where you dragged them and find their monitor after a restart.
- A signature picture no longer counts as an attachment. Picture links in messages, such as Yandex Disk buttons, stay visible.
- A new attachment viewer: PDFs fit the width, pages are sharp with selectable text, and zoom and paging are easier.
- Attachments and drafts use less memory. The new Inter font and a denser layout.

## [0.6.2](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.6.2) · Производительность / Performance

- Быстрее работают фоновые проверки больших ящиков и массовые действия с письмами.
- Список писем по датам расходует меньше памяти. Исправлено открытие ящиков с очень большими архивами.
- Просмотр PDF и DOCX требует меньше памяти при открытии. Скрытые чаты и веб-панели освобождают память после завершения загрузок.

- Background checks and bulk actions are faster in large mailboxes.
- Browsing mail by date uses less memory. Fixed an issue that prevented very large mailboxes from opening.
- Opening PDF and DOCX previews uses less memory. Hidden chats and web panels release memory after downloads finish.

## [0.6.1](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.6.1) · Видео и получатели / Video and recipients

- При переходе в «Подписки» или на другую вкладку YouTube ролик остаётся видимым рядом со списком. Кнопка «К видео» возвращает проигрыватель на всю панель без перезагрузки.
- В «Отправленных» один адрес отображается под одним именем. Сначала используется имя из контактов, затем последнее известное имя из отправленной почты. Если имени нет, показывается адрес.

- The video stays visible beside the list when you switch to Subscriptions or another YouTube tab. Back to video restores the full player without reloading.
- Sent mail uses a consistent name for each address. Pidjmail uses the contact name first, then the latest known name from sent mail, and shows the email address when no name is available.

## [0.6.0](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.6.0) · Память и работа с архивом / Memory and large mailboxes

- Поиск по большому архиву освобождает память после запроса и сразу учитывает изменения имени отправителя, адресата и названия вложения.
- При открытии длинной переписки содержимое свёрнутой цитаты загружается в окно при раскрытии. Сравнение файлов при переносе ящика расходует до 128 КиБ на буферы чтения независимо от размера архива.
- При отключении Google приложение отменяет текущие запросы. Импорт календаря использует часовые пояса из выбранного файла. При повторной команде выхода Pidjmail дожидается записи профиля.

- Searching a large archive releases search memory when the query finishes. Results reflect edits to sender names, recipient addresses and attachment names.
- Opening a message with a long thread creates the quoted view when you expand it. Verifying files during a mailbox move uses up to 128 KiB of read buffers regardless of archive size.
- Disconnecting Google cancels pending requests. Calendar imports use time zones from the selected file. A second quit request lets pending profile writes finish.

## [0.5.7](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.5.7) · Установка, выбор ящика и YouTube / Installer, account picker and YouTube

- Во «Входящих» и «Отправленных» можно показать все ящики или выбрать один прямо под заголовком.
- Панель действий и шапка письма стали компактнее. Счётчики показывают только непрочитанные письма.
- Кнопка «Перейти на сайт» открывает сайт EmDiSoftware с экрана установки. Исправлено зависание при переходе к финальному экрану.
- YouTube в «Комбайне» выключен по умолчанию. В настройках есть переключатель и инструкция. После подключения доступны свежие видео из подписок, список каналов и поиск.
- Исправлены масштабирование чатов с помощью Ctrl + колеса и перекрытие меню встроенными панелями.

- Switch between all accounts and a single account directly under the Inbox or Sent heading.
- The message header and action bar take up less space. Mail counters show unread messages.
- The installer opens the EmDiSoftware website from the progress page and finishes even after the button is used.
- YouTube is off by default in the workspace. Settings include a toggle and connection instructions. Connect to see new subscription videos, browse channels and search.
- Fixed Ctrl + mouse wheel zoom in chats and workspace panels covering menus.

## [0.5.0](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.5.0) · Почтовые ящики и чаты / Mailboxes and chats

**Русский**

- «Мои ящики» переехали в выпадающее меню справа с общим и отдельными счётчиками непрочитанных, входящими и отправленными для каждого адреса.
- В настройках ящика можно задать собственный цвет, название или картинку. Уведомление о новом письме показывает, в какой ящик оно пришло.
- Главные папки получили заливку и суммарный счётчик писем, включая подпапки. Числа выровнены по правому краю.
- В чатах работает Ctrl + колесо. Выпадающие меню остаются доступными поверх встроенного чата; VK WorkSpace позволяет оставить в своей панели только значок чатов.
- Вход в YouTube открывается в обычном браузере. Встроенная панель продолжает показывать общедоступные видео.
- Помощник называется **Pidjmail AI**.

**English**

- Mailboxes are in a dropdown on the right, with unified and per-account unread counts, inboxes and sent folders.
- Set a custom mailbox color, name or image. New mail notifications identify the receiving account.
- Root folder icons use their folder color and show a total including subfolders. Counts align on the right.
- Use Ctrl + mouse wheel to zoom chats. Dropdowns stay accessible over the embedded view; VK WorkSpace offers a chats-only navigation option.
- YouTube sign-in opens in a regular browser. The embedded panel continues to show public videos.
- The assistant is now **Pidjmail AI**.

## [0.4.0](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.4.0) · Почта, доски и YouTube / Mail, boards and YouTube

**Русский**

- Изображения находятся внутри подписи, сохраняют положение и выбранную ширину. Поддерживается Ctrl+V; обычные вложения показываются над текстом с превью картинок.
- Исправлено добавление изменившихся архивов и перенос файлов при пересылке. Вложенные файлы сохраняются в черновике вместе с содержимым.
- Компактнее папки, разделы и нижние кнопки. Поиск раскрывается из лупы и предлагает искать везде, по отправителю или получателю. Панель инструментов сворачивается вправо; подключение почты перенесено в нижний плюс.
- У непрочитанных писем ярко-голубой индикатор; жирным выделена тема. Адрес ящика под письмом можно скрыть в настройках. Баннер отмены закрывается по окончании отсрочки.
- Выборочное наследование цвета вложенными папками, копирование/вставка цвета и редактирование HEX-кода.
- Доски расположены сразу после почты: новые и переименовываемые столбцы, изменение ширины, компактные карточки, шрифт Golos Text, счётчик просроченных задач.
- Напоминания о незавершённых задачах повторяются каждый час с заданного времени. Их можно отключить у задачи или выбрать однократный режим в настройках. При переводе в «Готово» повторы прекращаются.
- В режиме «Комбайн» YouTube открывается над письмом. Панель меняет высоту и выносится в отдельное окно без перезагрузки страницы. Команда «Вернуть в Pidjmail» или закрытие отдельного окна возвращает её над письмом.
- Компактные кнопки чатов, их уведомления в настройках, Ctrl+колесо для масштаба. Дополнительные мягкие звуки.
- Получатели «Кому» и «Копия» показаны отдельными строками; адрес раскрывается нажатием на имя. Новые исходящие адресаты автоматически добавляются в контакты. Нажатие на аватар открывает профиль.
- Разработчик — EmDiSoftware. Сайт: https://adamanomatik.github.io/.

**English**

- Inline signature images retain their position and chosen width. Paste with Ctrl+V; new attachments appear above the message, including image previews.
- Fixed attaching changed archives and keeping files when forwarding. File contents persist in saved drafts.
- Compact navigation, collapsible search and toolbar, sender/recipient search choices, a bottom add-mail button and optional mailbox labels. Bright blue unread indicators and an expiring undo-send banner.
- Selective subfolder color inheritance, copy/paste colors and editable HEX codes.
- Boards follow Mail in navigation: add and rename columns, resize their width, compact cards, Golos Text and an overdue-task badge.
- Task reminders repeat hourly until completed or disabled, with a one-time option in settings.
- In combined mode, YouTube docks above mail and can move into a separate window without reloading. Use Return to Pidjmail or close that window to dock it again.
- Compact chat controls, notification settings and additional gentle sounds. Ctrl+wheel zoom.
- Separate To/Cc rows with clickable names, automatic outgoing contacts and profile settings from the avatar.
- Developed by EmDiSoftware.

## [0.3.3](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.3.3) · Скачивание файлов и стабильность / Downloads and stability

**Русский**

- Исправлено скачивание изображений и документов из VK WorkSpace.
- Картинки можно вставлять в письмо и подпись через Ctrl+V. Если тема пуста, она заполняется именем первого вложения.
- Настройки сохраняются автоматически; исправлена потеря изменений при быстром переключении ящиков.
- Исправлены утечки ресурсов при переподключении чатов и отмене запросов adamanomatik.
- Для новых вложений действует предел 30 файлов и 100 МБ на письмо; изображение подписи — до 5 МБ. Большие входящие файлы по-прежнему можно скачивать.

**English**

- Fixed downloading images and documents from VK WorkSpace.
- Paste images into messages and signatures with Ctrl+V. An empty subject uses the first attachment’s filename.
- Settings save automatically; fixed losing edits when switching accounts quickly.
- Fixed resource leaks when reconnecting chats and cancelling adamanomatik requests.
- New outgoing attachments are limited to 30 files and 100 MB per message; signature images to 5 MB each. Large incoming files can still be downloaded.

## [0.3.0](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.3.0) · Статусы и панели / Read status and panels

**Русский**

- Нажатие на письмо сразу отмечает его прочитанным. Круглый значок переключает статус обратно.
- Панель разделов можно скрыть и вернуть; в отправленных показываются получатели.

**English**

- Clicking a message marks it read immediately. Use the round icon to toggle its status.
- Hide and restore the section toolbar; sent messages show their recipients.

## [0.2.29](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.29) · Без долгого зависания архива / Fix for archive freezes

**Русский**

- Исправлено длительное зависание при обновлении больших почтовых архивов.
- Письма и существующие отметки сохраняются; переподключать ящик не нужно.

**English**

- Fixed a long freeze when refreshing large mail archives.
- Mail and existing marks are retained; there is no need to reconnect the account.

## [0.2.28](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.28) · Меньше памяти / Lower memory use

**Русский**

- Большие архивы требуют меньше памяти; сохранённые письма можно читать и цитировать без связи с сервером.
- Добавлен журнал Pidjmail.log для разбора ошибок. Пароли и тексты писем в него не записываются.
- После обновления старые версии не смогут прочитать обновлённый почтовый кэш. Перед установкой сделайте полную резервную копию.

**English**

- Large archives use less memory; cached messages can be read and quoted while the server is unavailable.
- Added Pidjmail.log to help investigate errors. It does not record passwords or message text.
- Older versions cannot read the updated mail cache. Make a complete backup before installing.

## [0.2.27](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.27) · Меньше нагрузки в фоне / Less background load

**Русский**

- Чаты и фоновое сохранение почты меньше мешают работе с большим архивом.
- При выходе программа дожидается завершения записи данных.

**English**

- Chats and background mail saving cause fewer interruptions with large archives.
- The app waits for data to finish saving before it exits.

## [0.2.26](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.26) · Большие вложения / Large attachments

**Русский**

- Письмо открывается без ожидания загрузки всех вложений; файлы скачиваются по необходимости.
- Большие файлы и ZIP скачиваются с меньшим расходом памяти. Сняты прежние ограничения просмотра письма по его общему размеру.

**English**

- Messages open without waiting for every attachment; files download when needed.
- Large files and ZIPs download with lower memory use. Previous limits based on total message size have been removed.

## [0.2.25](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.25) · Обновление большой истории / Large-history updates

**Русский**

- Исправлена ошибка обновления прочтения и избранного в больших почтовых архивах.
- После обновления ящик не требуется отключать и подключать заново.

**English**

- Fixed updating read and starred status in large mail archives.
- There is no need to remove and reconnect your mail account after updating.

## [0.2.24](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.24) · Проверка подключения / Connection checks

**Русский**

- В настройках ящика появилась кнопка «Проверить подключение» с понятным отчётом.
- Отчёт помогает отличить проблемы сети, пароля и ограничений сервера; его можно скопировать для поддержки.

**English**

- Mail account settings now include Check connection with a readable report.
- The report helps distinguish network, password and server-limit issues, and can be copied for support.

## [0.2.23](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.23) · Надёжнее обновление папок / More reliable folder updates

**Русский**

- Ошибка одной папки больше не останавливает получение почты из остальных.
- Сохраняются загруженные письма, а предупреждение об ошибке остаётся до успешной проверки.

**English**

- An error in one folder no longer stops mail arriving in other folders.
- Downloaded mail is retained, and an error warning stays until a successful check.

## [0.2.22](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.22) · Понятные ошибки помощника / Clearer assistant errors

**Русский**

- adamanomatik объясняет, когда на балансе сервиса нет средств, превышен лимит или сервис перегружен.
- При временном ограничении запрос повторяется автоматически после короткой паузы.

**English**

- adamanomatik explains when a service has insufficient credit, a rate limit or an overload.
- Temporary rate limits are retried automatically after a short pause.

## [0.2.21](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.21) · Вложения и получатели / Attachments and recipients

**Русский**

- У каждого вложения своя кнопка скачивания, а все файлы можно сохранить одним ZIP.
- Папки и получателей можно перемещать перетаскиванием; файлы из Проводника — сразу в письмо.
- Пересланное письмо и предыдущая переписка отделены понятным разделителем.

**English**

- Each attachment has a download button, and all files can be saved as one ZIP.
- Drag folders and recipients to move them, and drop files from Explorer into a message.
- Forwarded messages and previous conversation have a clear separator.

## [0.2.20](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.20) · Удобнее читать и отвечать / Easier reading and replies

**Русский**

- Вернулся вид «Три колонки», а кнопки ответа и пересылки находятся над письмом.
- Выбирайте, закрывает ли крестик программу или сворачивает её в трей.
- Скрытые диски и чаты с выключенными уведомлениями освобождают память.

**English**

- The three-column view is back, with reply and forward buttons above the message.
- Choose whether the close button quits the app or minimises it to the tray.
- Hidden drives and chats with notifications disabled release memory.

## [0.2.19](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.19) · Облачные диски / Cloud drives

**Русский**

- Открывайте Яндекс Диск, Google Диск, Облако Mail, OneDrive и Dropbox внутри Pidjmail.
- Диск можно разместить рядом с почтой или отдельным окном. Чтобы приложить файл к письму, сначала скачайте его.

**English**

- Open Yandex Disk, Google Drive, Mail Cloud, OneDrive and Dropbox inside Pidjmail.
- Place a drive beside mail or in its own window. Download a file before attaching it to a message.

## [0.2.18](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.18) · Подтверждения прочтения / Read receipts

**Русский**

- Галочки в отправленных показывают полученные подтверждения прочтения. При наведении видно, кого ещё ждём.
- Можно выбрать, спрашивать ли перед отправкой подтверждения, отправлять всегда или не отправлять.
- Получатель может отказаться от подтверждения: отсутствие галочки не означает, что письмо не читали.

**English**

- Sent-mail checkmarks show received read receipts. Hover to see which recipients have not confirmed.
- Choose whether to ask before sending read receipts, send them automatically or never send them.
- Recipients may decline receipts: a missing checkmark does not mean the message was unread.

## [0.2.17](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.17) · Плавнее работа с архивом / Smoother mail archives

**Русский**

- Большие почтовые архивы меньше задерживают открытие писем, отметки и массовые действия.
- Улучшены долгие ответы локального помощника и продолжение загрузки модели после обрыва.

**English**

- Large mail archives cause fewer delays when opening messages, changing marks or applying bulk actions.
- Improved long local-assistant replies and resuming model downloads after interruptions.

## [0.2.16](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.16) · Помощник adamanomatik / adamanomatik assistant

**Русский**

- Помощника можно запустить бесплатно на компьютере или подключить через OpenRouter и собственный ключ сервиса.
- Помощник читает поддерживаемые вложения и собирает реестры для сохранения в Excel.
- Для локальной работы нужны разовая загрузка около 2,3 ГБ и примерно 8 ГБ памяти. Облачные запросы оплачиваются отдельно.

**English**

- Run the assistant locally for free, or connect through OpenRouter or your own service key.
- The assistant reads supported attachments and prepares registers you can save as Excel files.
- Local use requires an initial download of about 2.3 GB and around 8 GB of memory. Cloud requests are billed separately.

## [0.2.15](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.15) · Быстрее с большой почтой / Faster with large mailboxes

**Русский**

- Поиск, переключение разделов и работа с длинными списками стали отзывчивее.
- Улучшены читаемость мелкого текста, тёмная тема и заметность кнопок.
- Исправлено обновление списка писем при фоновой синхронизации.

**English**

- Search, navigation and long message lists are more responsive.
- Improved small-text readability, the dark theme and button visibility.
- Fixed message-list updates during background sync.

## [0.2.14](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.14) · Почта и комбайн / Mail and full workspace

**Русский**

- Выбирайте «Классическую почту» или «Комбайн» с дополнительными разделами.
- Просмотр вложений открывается на всё окно; для PDF и изображений доступны масштаб и поворот.
- Помощник adamanomatik умеет искать почту и готовить черновики, события и задачи по запросу.

**English**

- Choose Classic mail or the full workspace with additional sections.
- Attachment previews fill the window, with zoom and rotation for PDFs and images.
- The adamanomatik assistant can find mail and prepare drafts, events and tasks on request.

## [0.2.13](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.13) · Подписи и вложения / Signatures and attachments

**Русский**

- В подписи можно добавить ссылки и логотипы; предыдущая переписка сворачивается отдельно.
- Вложения находятся над письмом. Документы можно посмотреть внутри приложения или скачать одним ZIP.
- Размер всплывающих уведомлений теперь настраивается.

**English**

- Add links and logos to signatures; previous conversation is collapsed separately.
- Attachments appear above the message. Preview documents in the app or download them as a ZIP.
- Popup notification size is now adjustable.

## [0.2.12](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.12) · Панели и уведомления / Panes and notifications

**Русский**

- Для каждой рабочей панели можно независимо выбрать нужный раздел.
- Настраивайте угол экрана, цвет и длительность всплывающих уведомлений и проверяйте результат в предпросмотре.

**English**

- Choose the section shown in each workspace pane independently.
- Choose popup position, colour and duration, and preview the result.

## [0.2.11](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.11) · Архив почты и таблицы / Mail history and sheets

**Русский**

- Старая почта подгружается по мере просмотра без общего предела в 100 писем.
- Добавлен просмотр Google Таблиц. Для подключения потребуется настроить собственный Google OAuth-клиент.

**English**

- Older mail loads as you browse, without an overall 100-message limit.
- Added a Google Sheets viewer. Connecting it requires your own Google OAuth client.

## [0.2.10](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.10) · Две рабочие панели / Two workspace panes

**Русский**

- Откройте почту, календарь, контакты или задачи рядом с чатом в одном окне.
- Панели можно менять местами, располагать рядом или друг под другом и менять их размеры.

**English**

- Use mail, calendar, contacts or tasks alongside chat in one window.
- Swap panes, place them side by side or stack them, and resize them.

## [0.2.9](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.9) · Чат в отдельном окне / Chat in its own window

**Русский**

- Чат можно открыть рядом с почтой отдельным окном; выбранный сервис и масштаб запоминаются.
- При вводе получателей появляются подсказки из контактов и отправленных писем.
- Добавлены счётчики и уведомления подключённых чатов.

**English**

- Open chat in its own window beside mail; the selected service and zoom are remembered.
- Recipient suggestions use your contacts and sent mail.
- Added unread badges and notifications for connected chats.

## [0.2.8](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.8) · Режимы просмотра почты / Mail views

**Русский**

- Выбирайте почту по датам, список писем или чтение справа.
- Сохраняются размеры панелей; боковое меню можно свернуть.
- Добавлено отдельное подключение внешних помощников через MCP.

**English**

- Choose a date-based view, a message list or a reading pane on the right.
- Panel sizes are saved, and the sidebar can be collapsed.
- Added an optional MCP connection for external assistants.

## [0.2.7](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.7) · Отдельный чат VK / Standalone VK chat

**Русский**

- VK WorkSpace открывается сразу в отдельном веб-мессенджере.
- После обновления VK может попросить войти заново; почтовые ящики и настройки сохраняются.

**English**

- VK WorkSpace now opens its standalone web messenger directly.
- VK may ask you to sign in again after updating; mail accounts and settings are retained.

## [0.2.6](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.6) · Чаты рядом с почтой / Chat alongside mail

**Русский**

- В Pidjmail можно открыть VK WorkSpace, Google Chat, Telegram, WhatsApp и MAX.
- Вход выполняется на странице выбранного сервиса. Некоторые функции, включая звонки, могут потребовать браузер.

**English**

- Open VK WorkSpace, Google Chat, Telegram, WhatsApp and MAX inside Pidjmail.
- Sign in on the selected service’s page. Some features, including calls, may require a browser.

## [0.2.5](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.5) · Возврат из трея / Restoring from the tray

**Русский**

- Исправлено пустое окно при возврате из трея или после сна.
- В меню трея появилась команда «Восстановить интерфейс».

**English**

- Fixed a blank window when restoring from the tray or waking from sleep.
- Added Restore interface to the tray menu.

## [0.2.4](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.4) · Письма по отправителям / Mail by sender

**Русский**

- Непрочитанные письма сгруппированы по отправителям; письмо можно открыть отдельным окном.
- Добавлены индивидуальные цвета папок и отправителей, настройки подписей собраны в одном месте.
- Помощник adamanomatik доступен с верхней панели.

**English**

- Unread mail is grouped by sender, and messages can open in separate windows.
- Set individual folder and sender colours, with signature settings in one place.
- Open the adamanomatik assistant from the top toolbar.

## [0.2.3](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.3) · Восстановление профиля / Profile recovery

**Русский**

- Улучшено восстановление доступа к профилю при переносе приложения.
- Для резервной копии сохраняйте всю папку профиля и выбранные папки почты.

**English**

- Improved profile recovery when moving the app.
- For backups, keep the complete profile folder and your selected mail folders.

## [0.2.2](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.2) · Надёжнее перенос профиля / Safer profile moves

**Русский**

- Исправлено открытие зашифрованного профиля после переноса программы.
- Если профиль не открывается, можно выбрать полную резервную копию. Исходные данные сохраняются.

**English**

- Fixed opening an encrypted profile after moving the app.
- If a profile cannot be opened, choose a complete backup. Original data is preserved.

## [0.2.1](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.1) · Удобнее каждый день / Everyday improvements

**Русский**

- Подключение ящика и загрузка почты разделены: можно начать работу, пока письма загружаются в фоне.
- Папки можно переименовывать и переносить; уведомления почты, календаря и задач настраиваются отдельно.
- Добавлен помощник adamanomatik в боковой панели.

**English**

- Start using an account while its mail downloads in the background.
- Rename and move folders, and configure mail, calendar and task notifications separately.
- Added the adamanomatik assistant in the side panel.

## [0.2.0](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.2.0) · Первый выпуск / First release

**Русский**

- Почта, календарь, контакты и доски задач в одном приложении для Windows.
- Несколько ящиков, черновики, отложенная отправка и просмотр вложений.
- Русский и английский интерфейс, светлая и тёмная темы.

**English**

- Mail, calendar, contacts and task boards in one Windows app.
- Multiple accounts, drafts, scheduled sending and attachment previews.
- Russian and English interface, with light and dark themes.
