<p align="center">
  <img src="assets/icon.png" width="112" alt="Gallerya Backup icon" />
</p>

<h1 align="center">Gallerya Backup</h1>

<p align="center">
  <b>Your photos. Safe. Always.</b><br/>
  Automatic phone-to-PC backup for photos and videos — private, local, no cloud.
</p>

<p align="center">
  <a href="https://github.com/nourddinak/gallerya-backup-releases/releases/latest"><b>Download for Windows</b></a>
  &nbsp;·&nbsp; Android app: Google Play (coming soon)
</p>

<p align="center">
  <img src="assets/screenshots/overview.png" width="860" alt="Gallerya Backup for Windows: overview with backup status" />
</p>

---

## What it is

Gallerya Backup keeps a copy of every photo and video from your Android phone on your Windows PC.
Pair them once; after that it just happens. Take a photo, and it is on your PC a few seconds later.
Come home, and anything you took while you were out is backed up as soon as your phone joins your
Wi-Fi.

There is no cloud and no account. Your files go straight from your phone to a folder you choose on
your PC, over your own network.

## Features

- **Automatic.** New photos and videos are backed up within seconds, and everything missed while
  you were away is caught up when you get home.
- **Always running.** Keeps working in the background, even after the app is closed or the phone
  restarts.
- **Private.** Local network only. Nothing is uploaded anywhere, and no account is needed.
- **Encrypted and paired.** Phone and PC pair with a QR code and a 6-digit code you confirm on both
  screens. Every connection is encrypted (TLS 1.3) between those two devices only.
- **Verified.** Every file is checked with SHA-256 before it counts as backed up. Interrupted
  transfers resume where they stopped.
- **Nothing is ever deleted.** Deleting a photo on your phone never deletes its PC copy. Existing
  files are never overwritten.
- **No duplicates.** Files already on your PC are recognized, even after reinstalling the app or
  resetting the phone.
- **Your folder, your layout.** Choose any folder or drive, organized by type and month, by date,
  or mirroring the phone's own folders. Original files and dates are kept as they are.
- **Several phones.** Each phone backs up into its own folder.
- **Starts with Windows.** Runs quietly in the tray and updates itself.

## Screenshots

| Phones | Activity |
| --- | --- |
| <img src="assets/screenshots/phones.png" alt="Paired phones with photo, video and size counts" /> | <img src="assets/screenshots/activity.png" alt="Activity log with an icon for every event" /> |

## How it works

```
 Phone                                   PC (same Wi-Fi)
 ─────                                   ───────────────
 New photo or video  ──►  finds the PC  ──►  receives over TLS 1.3
 (or you came home)       on the network     checks SHA-256, saves it
                                             into your backup folder
                     ◄──  "verified"    ◄──  only then marks it done
```

## Get started

1. **PC:** download and run **Gallerya Backup Setup** from the
   [latest release](https://github.com/nourddinak/gallerya-backup-releases/releases/latest). It starts
   in the tray and with Windows. Open it and choose your backup folder in **Settings**.
2. **Phone:** install Gallerya Backup from Google Play (coming soon) and follow the setup.
   Turn on the three background permissions it asks for (notifications, keep running, run in
   background) so backups keep working when the app is closed.
3. **Pair:** on the PC, open **Phones → Pair a phone**. On the phone, open **Backup → Pair a PC**
   and scan the code. Confirm when both show the same 6 digits. Done.

If Windows Firewall asks, allow Gallerya Backup on **private networks**.

## Requirements

| | |
|---|---|
| PC | Windows 10 or 11 (64-bit). macOS is planned. |
| Phone | Android 7.0 or newer |
| Network | Phone and PC on the same Wi-Fi network |

## Privacy

- Photos and videos only ever travel between your phone and your PC, on your local network.
- No accounts, analytics or advertising.
- The phone app uses Android's notification access only so Android keeps backup running. It never
  reads, stores or sends your notifications.
- Notifications show backup progress, never file names.

## FAQ

**Windows says "Windows protected your PC".** The installer is not code-signed yet. Click
**More info → Run anyway**.

**My phone says the PC is not reachable.** Check that both are on the same Wi-Fi, the PC app is
running (tray icon), and Windows Firewall allows it on private networks.

**Backups stop after I close the app (TECNO, Xiaomi, Huawei, ...).** Turn on **Keep running** in the
app's Backup tab, and allow **Auto-start** in your phone's settings.

**Does deleting photos on my phone delete them on my PC?** No. Backups are never deleted.

## Updates

The PC app checks this repository for new versions and updates itself in the background. Release
notes for every version are on the [Releases](https://github.com/nourddinak/gallerya-backup-releases/releases)
page.

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/nourddinak/gallerya-backup-releases/issues/new/choose).

---

<p align="center">Gallerya Backup is made by <a href="https://github.com/nourddinak">nourddinak</a>. All rights reserved.</p>
