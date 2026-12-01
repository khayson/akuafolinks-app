# AkuafoLinks for Android

Download the AkuafoLinks app: **[AkuafoLinks.apk](https://github.com/khayson/akuafolinks-app/releases/latest/download/AkuafoLinks.apk)** (always the latest version).

This repository only holds the released app files. Every release has two files:

- `AkuafoLinks.apk`: the app
- `AkuafoLinks.apk.sha256`: its SHA-256 checksum

## Check the download is genuine

The checksum of the file you downloaded must match `AkuafoLinks.apk.sha256` on the same release.

Windows (PowerShell):

```powershell
Get-FileHash .\AkuafoLinks.apk -Algorithm SHA256
```

macOS / Linux:

```sh
sha256sum AkuafoLinks.apk     # macOS: shasum -a 256 AkuafoLinks.apk
```

Android: apps such as "Hash Checker" show a file's SHA-256.

The app is signed with the AkuafoLinks release key. Its certificate SHA-256 is
`49:EE:1D:B5:52:0F:6A:81:B0:2F:03:44:6E:0B:83:BA:9B:58:6D:24:44:EC:BD:A0:48:74:2B:15:D7:A3:88:34`.
Android refuses an update signed with any other key.

## Install

1. Open the downloaded file on your phone.
2. If asked, allow your browser or Files app to install apps.
3. Open AkuafoLinks.

Only download AkuafoLinks from this page or from akuafolinks.onrender.com. AkuafoLinks never asks for money to join, and never asks for your MoMo PIN.
