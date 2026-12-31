# Pidjmail

English · [Русский](README.ru.md)

Mail, calendar, contacts, tasks and work chats in one Windows app. Created by **EmDiSoftware**.

[Download the latest Windows x64 version](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/latest) · [Full bilingual changelog](CHANGELOG.md)

![Pidjmail in English with sample mail](pidjmail-modern-en.png)

## New in 0.7.15

- In large mailboxes, filters, grouping by sender and replies now use a window of rows near the open message. Sent and Archive also load as you scroll.
- Turn on **Lightweight chats** under **Settings → Memory** for Telegram and VK WorkSpace. Large photos with fixed dimensions can be unloaded far from the viewport. Scrolling back may download them again.
- Press **Ctrl+Shift+M** to see memory by process. Enable automatic cache cleanup at the threshold and optionally list Telegram and VK WorkSpace separately in local spike reports.
- Press **Ctrl+K** for commands, mail and attachment search, contacts, new tasks and update checks. Before installation Pidjmail verifies the SHA-256 digest from GitHub and makes a backup. You can return to the previous release.
- The attachment center has filters, version history by filename, content comparison and ZIP export. Prepare a file for dragging from a message into a chat, then confirm sending in the chat.
- Set a private reply deadline when composing. Pidjmail also checks for missing attachments, blank subjects, potential duplicates and unfamiliar external addresses on mixed recipient lists.

[Release notes and checksum](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/tag/v0.7.15) · [What stays on your computer](PRIVACY.md)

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
