# WiFi Transfer

Fast file transfer between your PC and your Android phone over Wi-Fi or the phone's hotspot. No cable, no internet, no account, and nothing to install on the PC: it works in any web browser.

<p>
  <img src="screenshots/1-main.png" width="200" alt="Main screen with the address and PIN to open on the PC">
  <img src="screenshots/5-qr.png" width="200" alt="QR code to connect another device">
  <img src="screenshots/13-settings.png" width="200" alt="Settings with connected devices">
  <img src="screenshots/7-dark.png" width="200" alt="Dark mode">
</p>

## Download

### [⬇ Download WiFi Transfer 2.6 (APK, 156 KB)](https://github.com/sabdulbasit787/wifi-transfer/raw/main/WiFiTransfer-2.6.apk)

Open the downloaded file on your phone. The first time, Android asks you to allow installing apps from your browser or file manager.

Works on Android 8 to 15. New versions install as updates over the old one, and from 2.6 on the app tells you when an update is available and installs it for you.

Official APKs are signed with this certificate (SHA-256), so you can check a download is genuine:
`F5:A7:5F:0C:7E:4E:80:64:0C:7B:49:DD:4F:36:5C:A5:58:66:08:87:CF:FD:0E:DA:7E:0F:3F:82:C7:F7:E7:8C`

SHA-256 of `WiFiTransfer-2.6.apk`: `659317f36b556ce55a096f231f69e9404defa544afda2d5f5c61f6232374338e`

## How to use

1. Open WiFi Transfer on the phone. It shows an address like `http://192.168.1.5:8080` and a 6-digit PIN.
2. Connect the PC to the same Wi-Fi, or to the phone's hotspot.
3. Type the address into the PC's browser (Chrome, Edge, Firefox or another modern browser) and enter the PIN.
4. Drag files onto the page to send them to the phone, or browse the phone and download.

To browse the whole phone from the PC, tap **Allow file access** in the app once.

## Features

**PC ↔ phone**
- Drag and drop files or whole folders, paste to upload (Ctrl+V), several uploads at once, with live speed and time left.
- Pause and resume any transfer. If Wi-Fi drops or the phone goes out of range, transfers wait and continue from where they stopped once the connection is back, even after closing the page.
- Browse the phone: folders, SD card, quick links (Camera, Download, WhatsApp…), list or grid with thumbnails for photos, videos and PDFs.
- Search the whole phone, then jump to the file's folder.
- Download single files, a selection or whole folders (as a ZIP).
- Move, copy, rename and delete, with a folder picker; nothing is ever overwritten.
- Full-screen photo and video viewer with photo details (date taken, camera, exposure, GPS with a map link).
- Music player in the browser, edit text files in place, back up installed apps as APKs.
- Clipboard both ways; links sent from the PC get an **Open** button on the phone.

**Phone ↔ phone**
- Send files to another phone running WiFi Transfer. Phones on the same network find each other; the other phone taps Accept.
- **Share → WiFi Transfer** from any app.

**On the phone**
- QR code to connect without typing the PIN, transfer history, light and dark mode.
- Runs with the screen off, stops by itself when idle (your choice of time), and helps you turn off battery limits that pause transfers.

## Privacy and security

- Files go straight between your devices over your own network. Nothing is uploaded to the internet, there are no ads, no analytics and no accounts.
- A PIN keeps other people on the same Wi-Fi out. Wrong guesses are locked out, and **Settings › Connected devices** shows every signed-in PC and phone so you can sign any of them out.
- A phone you accept files from can only send files, only into `Download/WiFiTransfer`, and loses access after 15 minutes idle.
- The connection is plain HTTP on your local network, so use it on networks you trust (home, your own hotspot) rather than open public Wi-Fi.

## Speed

Wi-Fi is usually the limit, not the app. Rough real-world speeds: 2.4 GHz Wi-Fi 2–8 MB/s, 5 GHz router 15–40 MB/s, phone hotspot on 5 GHz 30–70 MB/s. For the best speed, put the hotspot on 5 GHz and connect the PC straight to it, and download many small files as one ZIP.

## Permissions

| Permission | Why |
|---|---|
| All files access | Browse, download, move and delete files on the phone from the PC. Optional: without it the PC can still send files to the phone. |
| Notifications | Shows the running server, transfer progress and text sent from the PC. |
| Foreground service, Wi-Fi lock, wake lock | Keeps transfers going with the screen off. |
| Ignore battery optimisation | Only asked when you tap **Allow background use**. |
| Internet, network and Wi-Fi state, multicast | Runs the local web server, shows the phone's address and finds other phones on the same network. Nothing is sent to the internet. |

## Changes

See [CHANGELOG.md](CHANGELOG.md).

## Feedback

Found a bug or have an idea? Open an [issue](../../issues).

---
© 2026 Abdul Basit Soomro. Free to download and use. The source code is not public.
