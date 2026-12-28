# Pidjmail

English · [Русский](README.ru.md)

Mail, calendar, contacts, tasks and work chats in one Windows app. Created by **EmDiSoftware**.

[Download the latest Windows x64 version](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/latest) · [Full bilingual changelog](CHANGELOG.md)

![Pidjmail in English with sample mail](pidjmail-modern-en.png)

## New in 0.7.8

- The hidden message list stays small when you read in a narrow window. Dark mode adjusts black text in incoming HTML mail.
- After five seconds minimized, Pidjmail releases idle web panels, cached message previews and the idle bundled model server. Active media, downloads or unfinished input may keep a page loaded. Notifications from unloaded chats can be delayed.
- **YouTube → Sign in to the site** opens Google sign-in in the panel. This is separate from the subscriptions API. Google may restrict embedded sign-in.
- Under **Settings → Pidjmail AI**, enter an OpenRouter key and keep `openrouter/free` for free models, subject to provider limits.
- **Find models on this PC** checks local Ollama, LM Studio and llama.cpp services and common GGUF folders. You can pick a file or folder. Discovery does not download models.
- Undo send now counts down at the lower left. Cloud drive and Google Sheets connections have been removed. Excel attachment previews remain available.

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
