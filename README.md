# Scrcpy GUI for macOS

A native, lightweight, and modern graphical user interface (GUI) built with SwiftUI for **[Genymobile/scrcpy](https://github.com)** on macOS. Mirror and control your Android device effortlessly without typing Terminal commands.

![Static Badge](https://img.shields.io/badge/macOS-Apple_Silicon_%26_Intel-REQUIRED) 
![Static Badge](https://img.shields.io/badge/scrcpy-v5.2-brightgreen?logo=Android) ![Static Badge](https://img.shields.io/badge/Tahoe-26.x.x-blue?logo=apple) 
![Static Badge](https://img.shields.io/badge/GitHub-Scrcpy--GUI--MacApps-blue?logo=github)
![Static Badge](https://img.shields.io/badge/Swift-6.3.3-orange?logo=Swift)
![Static Badge](https://img.shields.io/badge/License-Apache%202.0-orange?logo=apache)

---

## ✨ Features
* **Native macOS Experience:** Built with SwiftUI featuring a clean, translucent glass interface.
* **Universal Binary:** Runs natively on both **Apple Silicon (M1/M2/M3/M4)** and **Intel** Macs.
* **All-in-One Bundle:** Comes pre-packaged with **scrcpy v5.2** core and **ADB** — no Homebrew or manual command-line setup required.
* **High Performance:** Inherits scrcpy's low latency (35~70ms), high frame rate (30~120fps), and audio forwarding (Android 11+).

<details open>
  <summary><b> 📸 Preview </b></summary>
  <br />
  <div align="center">
    <table>
      <tr>
        <td align="center">
          <img src="https://github.com/user-attachments/assets/07e16e4f-ca9f-444f-a0bf-db0e1b5b25cf" width="450" alt="Screenshot 1" /><br />
          <sub><b>1. Main Interface</b></sub>
        </td>
        <td align="center">
          <img src="https://github.com/user-attachments/assets/9f4f7c23-69d7-4e68-813f-2a1907e5c6b4" width="450" alt="Screenshot 2" /><br />
          <sub><b>2. Connection Options</b></sub>
        </td>
        <td align="center">
          <img src="https://github.com/user-attachments/assets/980f5971-3385-40d3-af02-56ab00aafc70" width="450" alt="Screenshot 3" /><br />
          <sub><b>3. Live Mirroring</b></sub>
        </td>
      </tr>
    </table>
  </div>
</details>

---

## 📥 Installation

1. Go to the **[Releases](https://github.com)** page and download **`Scrcpy-v5.2-Universal.dmg`**.
2. Double-click the `.dmg` file and drag **Scrcpy** into your **Applications** folder.
3. **First-time Launch:** Because the app is not notarized with an Apple Developer ID, macOS Gatekeeper may block it on first open. To allow it, open **Terminal** and run:
   ```bash
   xattr -cr /Applications/Scrcpy.app

## 📱 Prerequisites (Android Setup)

Your Android device requires Android 5.0 (API 21) or higher (Android 11+ for audio forwarding).
1. Open Settings on your Android phone and go to About phone.
2. Tap Build number (or MIUI / HyperOS version on Xiaomi) 7 times until you see "You are now a developer!".
3. Go back to Settings > System (or Additional settings) > Developer options.
4. Enable USB debugging.
5. Connect your phone to your Mac via USB cable and tap Allow on the "Allow USB debugging?" prompt on your phone screen.
Note for Xiaomi / Redmi / POCO users:
To control your device using your Mac's mouse and keyboard, you must also enable USB debugging (Security settings) inside Developer options, then reboot your phone.

🙏 Credits & License

* This project is a macOS GUI wrapper powered by Genymobile/scrcpy, created and maintained by Romain Vimont (@rom1v) and Genymobile.
* Licensed under the Apache License 2.0.
