# Pidjmail

English · [Русский](README.ru.md)

Mail, calendar, contacts, tasks and work chats in one Windows app. Created by **EmDiSoftware**.

[Download the latest Windows x64 version](https://github.com/AdamAnomatik/Pidjmail-Releases/releases/latest) · [Full bilingual changelog](CHANGELOG.md)

![Pidjmail in English with sample mail](pidjmail-modern-en.png)

## New in 0.7.12

- Press **Ctrl+Shift+M** to see how much memory mail, Telegram, VK WorkSpace, YouTube, graphics and background processes use. The analyzer opens beside your work. Pick a point on the chart and click **Compare from here**.
- Large inboxes fetch subjects and recipients as you scroll. Pidjmail releases cached attachments sooner after you close a message.
- Repeated searches in large mailboxes use less memory. Pidjmail clears temporary result lists and reuses their storage, including after a cancelled search.
- When the option to keep chats loaded is off, switching services unloads the previous chat sooner. The active chat, unsent drafts, downloads and media playback stay open. Notifications from unloaded chats may arrive later.
- After deep sleep, the selected message and visible rows return first. The rest of the mailbox loads in the background. Select all becomes available when the full list is ready.
- If Google declines a YouTube website sign-in after confirmation, you can reopen connected subscriptions in Pidjmail or sign in to the site in the browser. The browser session stays in the browser.

To diagnose memory growth, open mail, choose **Private RAM** and click **Compare from here**. Open a chat and compare readings a minute later. **Copy summary** prepares an anonymous breakdown. [What stays on your computer](PRIVACY.md).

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
