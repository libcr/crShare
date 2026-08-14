<p align="center">
  <img src="./crShare.svg" width="112" height="112" alt="crShare application icon">
</p>

<h1 align="center">crShare</h1>

<p align="center">
  A lightweight desktop application for sharing files across a local network.<br>
  Built with Chromium Views and powered by an isolated HTTP server process.
</p>

<p align="center">
  <img src="./crshare-screenshot.png" width="960" alt="crShare desktop application and browser-based file sharing interface">
</p>

## Overview

crShare turns selected folders on your computer into a clean, browser-based file sharing space. Other devices on the same local network can browse folders, download files, and upload files without installing a client application.

The desktop interface manages shared folders and keeps a detailed transfer history, while the responsive web interface works on desktop and mobile browsers.

Current version: **1.0.0** · Based on **Chromium 150**

## Features

### Multiple shared folders

- Share several folders at the same time.
- Add, rename, reorder, or remove a shared folder while the HTTP service remains active.
- Keep shared folders and their display order across application restarts.
- Enable or disable uploads independently for each shared folder.
- Copy a loopback or local-network sharing address directly from the application.
- Use port `8080` by default.

### Browser-based file access

- Display shared folders as tabs.
- Browse nested directories with breadcrumb navigation.
- Show files and folders in a responsive list with built-in SVG file-type icons.
- Sort entries by name, last access time, or size.
- Download files directly from the browser.
- Localize the web interface from the browser's preferred language.
- Show a reconnecting overlay when the host stops sharing.

### Large uploads and downloads

- Upload files with the file picker or drag and drop.
- Upload multiple files in one operation.
- Show the active file name, size, and upload progress.
- Use chunked, streaming transfers instead of keeping complete files in memory.
- Support individual uploads up to 16 GiB.
- Upload files into the directory currently open in the web interface.
- Apply upload-permission changes to connected pages through live server events.

### Transfer history

- Store transfer records in SQLite and show the newest activity first.
- Record time, direction, remote IP address, file name, transferred size, result, and failure details.
- Search by file name or IP address with highlighted matches.
- Filter the list by all transfers, uploads, or downloads.
- Open detailed information for a transfer.
- Delete one record or clear the complete history.
- Export history to CSV.
- Configure automatic retention from 7 days to 1 year.
- Enable privacy mode to keep new records in memory only until crShare exits.
- Preserve table column widths and the main split-panel position.

### Native desktop experience

- Chromium Views interface with a resizable two-pane layout.
- Custom title bar with service status and sharing controls.
- System, light, and dark themes.
- UI translations for Simplified Chinese, Traditional Chinese, Hong Kong Chinese, Arabic, French, Canadian French, Russian, Spanish, Latin American Spanish, Brazilian Portuguese, and European Portuguese.
- HTTP server isolation through Mojo IPC, keeping network processing separate from the main UI process.
- Linux and Windows release packages.

## Quick start

1. Start crShare.
2. Select **Add shared folder** and choose one or more folders.
3. Use the upload icon beside a folder to control whether remote users may upload to it.
4. Select **Start sharing**.
5. Open one of the displayed `http://<local-address>:8080/` addresses on another device connected to the same network.
6. Browse, download, or upload files from the web interface.

Removing the last shared folder does not stop the HTTP service. The web page remains available and updates when another folder is added.

## Privacy and network safety

crShare is designed for trusted local networks. The current HTTP service does not provide user authentication or transport encryption. Anyone who can reach the sharing address may browse and download shared content, and may upload files where uploads are enabled.

Only share folders you intend to expose, disable uploads when they are not needed, and stop sharing before joining an untrusted network.

## Release packages

Release archive names include the version from the project's `VERSION` file:

- `crShare-linux-x64-v1.0.0.zip`
- `crShare-win10-x64-v1.0.0.zip`

Each release process also generates a SHA-256 checksum for verifying the archive.
