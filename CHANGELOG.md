# Changelog

## 2.7 (bug fixes)
- **Safer on shared Wi-Fi:** other websites open in the PC's browser can no longer send commands to the phone, even with the PIN off, and the phone only answers when opened by its IP address.
- **Long Urdu, Arabic, Chinese or emoji file names** no longer fail to save or rename.
- **Gallery and Music stay correct after renaming or moving a folder.**
- **ZIP downloads and folder copies** no longer include hidden leftovers from unfinished uploads.
- **Dropping the same file twice** while it's still uploading no longer starts a second, competing upload.
- The phone limits how many connections it accepts at once, so a misbehaving device on the Wi-Fi can't crash the server.
- Very long clipboard text is cut without breaking an emoji.

## 2.6
- **Update from inside the app.** When a new version is on the download page, the app shows an **Update available** popup with what's new: **Update** downloads it and opens Android's update screen; **Later** or **Skip this version** if you'd rather wait. Settings has **Check for updates** too.
- The download is checked before installing: its checksum, that it really is WiFi Transfer, and that it's signed with the same key.

## 2.5
- **Pause and resume transfers.** Every upload from the PC has a ❚❚ / ▶ button, plus **Pause all / Resume all**. Sending to another phone has **Pause / Resume** too.
- **Continues by itself after a disconnect.** If Wi-Fi drops, the phone goes out of range or the server stops, transfers wait and pick up from where they stopped as soon as the connection is back, instead of failing.
- **Even after closing the page.** Unfinished uploads are remembered: add the same files again and they continue where they stopped.
- **Downloads to the PC resume too:** use the browser's Resume button in its Downloads list after a drop.
- **Resuming works without "All files access"** and for files received from another phone.
- **Try again** on a phone-to-phone send continues without asking the other phone to accept again.

## 2.4
- **Move and copy** files and folders between folders (and to/from the SD card) from the PC page: select, then **Move to…** or **More › Copy to…**, and pick the folder. Nothing is ever overwritten — clashing names get "(1)".
- **Search the whole phone**: type a name and press Enter (or **Whole phone**) to find files and folders anywhere on the phone; click a result to jump to its folder.
- **Photo details**: date taken, camera, resolution, exposure and GPS location with a map link (ⓘ in the viewer, press I, or More › Details). Videos show length and resolution.
- **Settings screen** on the phone: PIN, **connected devices** (see every signed-in PC and phone, sign any out), stop-when-idle, file access and a **battery helper** that stops Android from pausing transfers (with tips for Xiaomi, Samsung, Oppo, vivo and Huawei).
- **Open links on the phone**: a link sent from the PC gets an **Open** button in the notification and in the app.
- **Faster**: thumbnails use the preview stored inside camera photos and decode in parallel; the PC page reuses connections instead of opening a new one per request.
- The PIN now stays the same until you tap New PIN, so the PC stays signed in when the server restarts. Wrong PIN guesses from many devices lock logins for 5 minutes.
- Phones you accept files from can only save into Download/WiFiTransfer, lose access after 15 minutes idle, and can't spam you with requests.

## 2.3
- **Paste to upload**: press Ctrl+V on the PC page to send a copied screenshot or files copied in Explorer to the open folder. Pasted text goes to the Send-to-phone box.
- **Edit text files** (.txt, .csv, .json, .md, .xml, .ini, .srt and more, up to 5 MB) right in the PC page: Ctrl+S saves to the phone, line endings are kept, and you're warned before overwriting changes made on the phone.
- **History: select and remove** entries on the phone (Select, or long-press), optionally deleting the received files too. Files you sent are never deleted from there.

## 2.2
- **Phone to phone**: send files to another phone with WiFi Transfer open (button in the app, or Share → Send to phone). Phones on the same Wi-Fi or hotspot find each other automatically; the other phone taps Accept. Transfers resume after drop-outs.
- **Music player on the PC page**: play songs from the phone in the browser — Play all, next/previous, shuffle, repeat, seek, album art, keyboard media keys. Keeps playing while you browse.
- **App backup**: the PC page's Apps view lists installed apps with icons, versions and sizes; download any app as an APK (split apps as .apks).
- **Stop when idle**: the server turns itself off after 15 min – 2 h with no activity (default 30 min) to save battery, with a one-tap Start in the notification.

## 2.1
- **Share → WiFi Transfer** from Gallery, WhatsApp, Files or any app: files appear at the top of the PC page ("From your phone"); shared text goes to the clipboard.
- **Clipboard sync**: send text or links from the PC page to the phone (notification with a Copy button), and the phone's copied text to the PC.
- **QR code** in the app: another phone, tablet or laptop scans it and connects without typing the PIN.
- **Live PC page**: new photos, shared files and clipboard text show up by themselves.
- **Resumable uploads**: if Wi-Fi drops, uploads retry automatically and continue where they stopped.
- **Free-space check** before uploading; free space shown on the PC page.
- **Progress on the phone**: "Receiving 3 of 12 files" with a progress bar in the notification, and a "Received" notice when done.
- **Notification updates itself** when Wi-Fi or hotspot turns on or off.
- **SD card** browsing, upload and download.
- **Transfer history** in the app (tap a received file to open it).
- Blue colours to match the new icon.
