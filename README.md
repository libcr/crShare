<p align="center">
  <img src="./crShare.svg" width="112" height="112" alt="crShare application icon">
</p>

<h1 align="center">crShare</h1>

<p align="center">
  A lightweight desktop application for sharing files, text, links, and images across a local network.<br>
  Built with Chromium Views and powered by an isolated HTTP server process.
</p>

<p align="center">
  <img src="./crshare-screenshot.png" width="960" alt="crShare desktop application and browser-based sharing interface">
</p>

## Overview

crShare turns selected folders into a clean browser-based sharing space. Other devices on the same local network can browse and transfer files using a modern web browser, without installing a client application.

Quick Share adds topic-based real-time sharing for text, links, pasted images, and dropped files. The desktop application also provides access-code authentication, optional HTTPS, remembered-device management, and a searchable transfer history.

Current version: **1.2.0** · Based on **Chromium 150**

## Features

### Shared folders

- Share multiple folders at the same time.
- Add, rename, reorder, or remove folders while the service is running.
- Enable or disable uploads independently for each shared folder.
- Persist shared folders, display names, upload permissions, and display order.
- Continue running the web service with no shared folder selected; folders can be added later without restarting it.
- Copy a loopback or local-network address directly from the application.
- Show a combined address card with a QR code, access code, and HTTPS certificate fingerprint when applicable.

### Browser-based file access

- Display shared folders as tabs and browse nested directories with breadcrumbs.
- Sort files and folders by name, last-modified time, or size.
- Use responsive layouts and built-in file-type icons on desktop and mobile browsers.
- Download files with HTTP Range support.
- Upload one or more files with the file picker or drag and drop.
- Display the current file, size, progress, and cancellation control during uploads.
- Stream uploads and downloads instead of keeping complete files in memory.
- Support files up to 16 GiB for regular shared-folder transfers.
- Apply folder and upload-permission changes to connected pages in real time.
- Automatically reconnect the page after the sharing service becomes available again.

### Quick Share

- Create or join a topic at `/qs/<topic>` to share content between connected devices.
- Display the five most recently created topics in the Quick Share dialog.
- Share text and links, with copy actions and direct link opening.
- Paste screenshots or copied images directly into the composer.
- Drag files onto the Quick Share page and monitor upload progress or cancel the upload.
- Preview supported images and download shared images or files.
- Deliver new messages to subscribed devices in real time over WebSocket.
- Store topics, messages, and attachment metadata in SQLite with no automatic 24-hour expiry.
- Show the newest messages first.
- Compress text requests and JSON responses with gzip when supported by the browser.
- Keep Quick Share uploads and downloads out of the regular transfer history.

Quick Share currently limits topics to 64 characters, text messages to 64 KiB, and attachments to 256 MiB each. The local store supports up to 128 topics, 1,000 messages per topic, 64 MiB of text, and 1 GiB of attachments.

### Access control

- Disable the access code, generate a random access code, or configure a custom access code.
- Require authentication before file APIs, uploads, downloads, Quick Share, or WebSocket events can be used.
- Limit repeated authentication failures and bind normal authentication sessions to the client address.
- Optionally remember an authenticated device for 30 days.
- View remembered-device details and revoke individual devices from the desktop application.
- Invalidate remembered authentication when the configured access code changes.

### Optional HTTPS

- Serve the sharing interface over HTTPS using a persistent crShare local certificate authority.
- Listen on HTTP separately and automatically redirect normal requests to HTTPS.
- Provide `http://<sharing-address>:<HTTP-port>/ca` for downloading the local CA certificate and viewing platform-specific installation instructions.
- Display the CA SHA-256 fingerprint in the desktop sharing card and certificate page.
- Use port `8080` for HTTP and `8443` for HTTPS by default.
- Fall back to `18080` and `18443` when the default ports are already in use.

Browsers will show a certificate warning until the crShare local CA is trusted on that device. Verify the displayed SHA-256 fingerprint before installing the certificate, and remove the CA when it is no longer needed.

### Transfer history

- Store regular file-transfer records in SQLite and show the newest activity first.
- Record time, direction, remote IP address, file name, transferred size, result, and failure details.
- Search by file name or IP address with highlighted matches.
- Independently enable or disable upload and download filters; enabling both shows all transfers.
- Open transfer details and delete individual records.
- Clear the complete history or export it to CSV.
- Configure automatic retention for 7, 30, 90, or 365 days.
- Enable privacy mode to keep new records in memory only until crShare exits.
- Keep at most 1,000 history records and preserve table column widths and layout state.

### Native desktop experience

- Native Chromium Views interface with a custom title bar and light, dark, and system themes.
- Windows system-tray integration with sharing status and window controls.
- Single-instance behavior on Windows, Linux, and macOS: launching crShare again activates the existing window and exits the new process.
- Run the HTTP service in a separate lightweight process connected through an isolated Mojo channel, so a service failure does not directly terminate the management UI.
- Store application data in Local AppData on Windows and `~/.config/crshare` on Linux and macOS.
- Provide Windows ZIP/MSIX and Linux ZIP packaging workflows.

## Quick start

1. Start crShare.
2. Optionally add one or more shared folders.
3. Use the upload control beside each folder to choose whether remote users may upload files.
4. Open **Settings → General** to select an access-code mode and optionally enable **Secure connection (HTTPS)**.
5. Select **Start sharing**.
6. Open one of the displayed addresses on another device, or scan its QR code.
7. Enter the access code when prompted, then browse shared folders or open **Quick Share**.

The service can be started without adding a shared folder when only Quick Share is needed.

## HTTPS certificate setup

When HTTPS is enabled, first open the HTTP CA page on each client device:

```text
http://<sharing-address>:<HTTP-port>/ca
```

The HTTP port is normally `8080`, or `18080` when the default ports are occupied. Download `crShare-Local-CA.crt`, compare the displayed fingerprint with the desktop application, and follow the instructions for Windows, macOS, Linux, Android, or iOS. After trusting the CA, reopen the HTTPS sharing address.

On systems where Chrome does not use the operating-system trust store, import the certificate in Chrome from **Settings → Privacy and security → Security → Manage certificates → Authorities**, and allow it to identify websites.

## Localization

The native and web interfaces support:

- English (`en-US`)
- Simplified Chinese (`zh-CN`)
- Hong Kong Chinese (`zh-HK`)
- Traditional Chinese (`zh-TW`)
- Arabic (`ar`)
- French (`fr`)
- Canadian French (`fr-CA`)
- Russian (`ru`)
- Spanish (`es`)
- Latin American Spanish (`es-419`)
- Brazilian Portuguese (`pt-BR`)
- European Portuguese (`pt-PT`)

## Security and resource limits

crShare is intended for local-network use. It validates shared-folder paths, prevents path traversal and symbolic-link escape, refuses to overwrite existing uploads, and uses temporary files followed by an atomic commit. Upload sessions are associated with the client address and expire when abandoned.

The server also limits total and per-client connections, concurrent downloads, upload sessions, WebSocket connections, authentication sessions, Quick Share publishing frequency, and reserved upload space. These controls reduce accidental resource exhaustion but do not make the service suitable for direct exposure to the public internet.

The server process currently has process-level crash isolation but no operating-system sandbox because it must access arbitrary folders selected by the user. Only share intended folders, keep uploads disabled when unnecessary, use an access code and HTTPS on untrusted LANs, and stop sharing when finished.

## Building

The Chromium target is `//crShare:crShare`. Add it to `root_extra_deps` when generating the output directory, then build it with `autoninja`:

```bash
autoninja -C out/debian crShare
autoninja -C out/win10 crShare
```

The project is based on Chromium v150 and requires the corresponding Chromium source tree and toolchain.
