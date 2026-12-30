# Pidjmail

English · [Русский](README.ru.md)

Mail, calendar, contacts, tasks and work chats in one Windows app. Created by **EmDiSoftware**.

[Download the latest Windows x64 version](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/latest) · [Full bilingual changelog](CHANGELOG.md)

![Pidjmail in English with sample mail](pidjmail-modern-en.png)

## New in 0.7.13

- **Read receipts in Sent.** Pidjmail hides recognized Mail.ru read reports from the inbox, search results, unread counts and notifications. When it can identify the original message and recipient, it shows a checkmark in Sent. The report stays on the mail server.
- **Returning from the tray.** Pidjmail keeps your theme, selected message and scroll position. You can read the message while the rest of the mailbox loads.
- **Large mailboxes.** Storing message text and repeating searches now take less memory. Label and rule changes update the affected rows. Less frequently used panels load when you open them.
- **Chat memory.** Press **Ctrl+Shift+M** and expand the mail, Telegram or VK WorkSpace row. The **Live** view shows JavaScript data, page objects and the image cache. You can also compare CPU and disk activity.
- **Bulk actions.** A delayed restore from Trash no longer clears your new selection. If one mailbox rejects a move, only the remaining messages stay selected for retry.

[Release notes and checksum](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.13) · [What stays on your computer](PRIVACY.md)

## Features

- Multiple IMAP/SMTP accounts, a unified inbox, folders, search and read receipts.
- Drafts, replies, forwarding, image signatures and scheduled sending.
- PDF, image, spreadsheet and Word previews; individual downloads or one ZIP.
- Calendar, contacts, task boards and two configurable workspace panes.
- VK WorkSpace, Google Chat, Telegram, WhatsApp and MAX panels.
- Optional Pidjmail AI assistant, running locally or through a service you choose.
- Russian and English interface, with light and dark themes.

## Install and update

Download the `.exe` installer from the [latest release](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/latest). Quit Pidjmail from its tray menu before updating, then install to the same folder. There is no need to remove your mail account.

The installer is unsigned, so Windows may show a warning. Automatic updates are not yet available.

Before updating, back up your complete profile, including its key, browser data and all separate mail folders. Version 0.7.5 and earlier cannot read the new label change journal or the new cache for large attachments. To roll back, restore the backup you made before updating. A normal uninstall keeps the profile.

## Things to know

- Mail uses IMAP/SMTP with an app password; mail OAuth is not supported yet. Calendar and contacts are local.
- Web chats and YouTube depend on provider and network availability; sign-in or calls may require a browser. Task reminders require the app to remain running, including in the tray.
- New outgoing attachments: up to 30 files and 100 MB per message; your mail server also sets its own limit. Signatures allow up to 10 images of 5 MB each, 20 MB combined. Large incoming files can still be downloaded separately.
- The optional Qwen download is about 2.3 GB and needs about 8 GB of RAM. You can instead connect a trusted local server or pick an existing GGUF file. Cloud requests send data to your chosen service and may incur charges.

[Help and bug reports](SUPPORT.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md) · [MCP setup, Russian](MCP.ru.md)
