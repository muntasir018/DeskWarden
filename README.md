<div align="center">

# 🛡️ DeskWarden — Advanced Application Locker for Windows

<img src="https://github.com/user-attachments/assets/db1db07c-080c-440a-acd7-feea60f4e218" alt="DeskWarden Logo" width="380">

<br>

<p>
  <strong>Your PC. Your rules.</strong><br>
  Lock any app or software with a password — just like your phone, but for Windows.
</p>

<p align="center">
  <a href="https://github.com/muntasir018/DeskWarden/releases/latest"><img src="https://img.shields.io/github/v/release/muntasir018/DeskWarden?color=brightgreen&label=Version&logo=github" alt="Latest Version"></a>
  <a href="https://github.com/muntasir018/DeskWarden/releases"><img src="https://img.shields.io/github/downloads/muntasir018/DeskWarden/total?color=blue&label=Total%20Downloads&logo=github" alt="Total Downloads"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Proprietary-blue.svg" alt="License"></a>
  <a href="https://deskwarden.netlify.app/"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Platform"></a>
</p>

<div>
  <a href="https://github.com/muntasir018/DeskWarden/releases/latest" target="_blank">
    <img src="https://github.com/user-attachments/assets/7b38c37e-fd64-4b9a-91a3-0a7756373fe7" alt="Download DeskWarden v1.4.0" width="340">
  </a>
</div>

<div style="margin-top: 10px;">
  <a href="https://sponsor-devmuntasir.netlify.app" target="_blank">
    <img src="https://github.com/user-attachments/assets/26684922-48f6-4b7c-8c2f-9822ca5e269e" alt="Donate / Sponsor" width="165">
  </a>
  &nbsp;&nbsp;
  <a href="https://deskwarden.netlify.app/" target="_blank">
    <img src="https://github.com/user-attachments/assets/4e62d243-613e-4c47-8854-8bb58d3a09d8" alt="Official Website" width="165">
  </a>
</div>

</div>

---

DeskWarden is an advanced Windows application locker that runs silently in the background and enforces access control whenever a protected application is launched, helping prevent unauthorized access before the application can begin normal use.

No subscriptions. No account. No cloud. Just install, configure, and you're protected.

> ℹ️ **Repository Notice**
>
> The source code published in this repository is provided for transparency and security auditing purposes.
>
> Official production releases are distributed through GitHub Releases and contain newer features, improvements, bug fixes, and security enhancements beyond those available in the publicly accessible repository source code.
>
> The repository source code should be considered a reference implementation and may not reflect the latest functionality available in official production releases.

---

## 🎨 UI & Experience

Crafted with a modern, premium interface, every screen and interaction feels deliberate. The Control Panel is clean and structured. The lock screen is bold and immersive.
This is what security software should look like.


---


## 📸 Interface Preview

### Control Panel
![Control Panel](https://github.com/user-attachments/assets/b95e35d0-9a7e-4145-9d93-d6114c8c75fa)

### 1-Click App Picker
![1-Click App Picker](https://github.com/user-attachments/assets/0e655a01-ee7a-4dd8-88cb-9160d22a1409)

### Password Protection
![Lock Screen](https://github.com/user-attachments/assets/01bc5722-cb09-4983-afde-c92c4b550150)

### Access Denied
![Block Notice](https://github.com/user-attachments/assets/1637648d-4125-461b-a36d-5c1648c2a03d)


---

## 💡 Why DeskWarden?

Ever wished you could lock Chrome, a game, or any application on your PC — the same way you lock apps on your phone?

Windows does not provide a built-in per-application password lock for general desktop applications. Most solutions are either paid, require technical setup, or just hide the window instead of truly blocking the software.

**DeskWarden uses advanced pre-launch enforcement and multiple protection layers to prevent unauthorized access.** When a protected application is launched, DeskWarden immediately enforces the lock and presents the secure lock screen until the correct password is entered.

### 🛡️ Multi-Layer Protection

Multiple protection layers designed to resist unauthorized access, process termination, and common bypass attempts.

- ✅ Transparent, source-visible, and forkable on GitHub
- ✅ 100% Standalone — zero external runtimes or Python installation required
- ✅ Works with Windows applications and .exe files — including browsers, games, tools, and more
- ✅ Lightweight — no Electron and no unnecessary background overhead

---

## ✨ What It Can Do

- 🔒 **Lock any app with a password** — access is immediately restricted when a protected app is launched
- 🛡️ **System Guard & Safe Mode** — safely lock File Explorer, Settings, Task Manager, Command Prompt, PowerShell, and more without affecting Windows stability
- 📦 **Categorized 1-Click App Picker** — quickly find and lock software across **Installed**, **System Tools**, and **Running** tabs, or search by name
- 🖥️ **Fullscreen lock screen** — clean, immersive, and designed to keep the protected application inaccessible until authentication.
- 🔁 **Four lock modes** per app — full flexibility:
  - **Ask Always** — password required every single time
  - **Session Once** — requires password once, then remembers until PC restart.
  - **Always Block** — permanently blocked, no password option
  - **None** — tracks the application without applying access restrictions
- ⏸️ **Temporary Protection Pause & Auto-Resume** — pause all application locks for 15m, 30m, 1h, 2h, or until manually resumed with password authentication.
- 🔔 **Auto-Resume Tray Notification** — automatic Windows notification alert when your pause timer finishes and full protection reactivates.
- 🔓 **Dynamic Tray Status Icon** — system tray padlock dynamically shifts from a purple locked padlock (active) to an open orange padlock (paused) for at-a-glance status recognition.
- 🔊 **Cyber Sound FX Engine** — rich audio feedback with bass-accented unlock chimes, access-denied warnings, and block screen notices.
- 🔠 **Real-time Caps Lock Indicator** — live visual warning across all password fields whenever Caps Lock is engaged.
- 🚫 **Wrong password protection** — failed authentication attempts are blocked and the protected application is terminated
- 🔑 **Password Reset** — reset forgotten passwords using an Emergency Recovery Key or Email OTP
- 🔍 **Live App Search Bar** — quickly find and filter through your protected applications
- 🔐 **PBKDF2 Salted Password Hashing** — your master password is never stored in plain text and is protected against brute-force extraction
- ⏱️ **Brute-force protection** — authentication is temporarily locked after repeated failed attempts
- 💾 **Encrypted Backup & Restore** — export and import your entire setup with AES-256-GCM `.deskwarden` containers
- 🔄 **Update Manager** — checks for new versions with in-app release notes, visual update badges, and a direct download option.
- 📋 **Security Log** — full history of every unlock, pause, resume, and failed attempt
- 🚀 **Starts with Windows** — automatically launches with Windows to keep protection active

> ⚡ **...and many more features designed for seamless desktop security.**

---

## 📦 Installation

> **100% Standalone.** No Python installation or technical knowledge required.

1. Download **`DeskWarden-Setup-v1.4.0.exe`** from [Releases](https://github.com/muntasir018/DeskWarden/releases).
2. Double-click the installer and complete the setup wizard.
3. DeskWarden is installed securely to your system with Start Menu shortcuts, automatic startup, and full uninstaller registration in Windows Settings.

---

## 🚀 Getting Started

1. After installation, **DeskWarden starts automatically and appears in your system tray** (bottom-right corner).
2. Double-click the desktop shortcut or right-click the tray icon → **Control Panel**.
3. Set your master password and configure your emergency recovery options in the first-run setup wizard.

---

## 🔒 How to Lock an Application

Locking any software, browser, tool, or game on your PC takes just a few clicks:

1. **Open Control Panel** — Launch DeskWarden from your Desktop shortcut or right-click the system tray icon → **Control Panel**.
2. **Add Your Application** — Click **`＋ Add App`** and choose your preferred method:
   - **1-Click App Picker (Fastest):** Browse categorized tabs (**Installed**, **System Tools**, **Running**, **All**) or search by name, then click **`＋ Lock`** next to any app.
   - **Manual File Selection:** Click **`📁 Browse File Manually...`** at the bottom of the picker to select any custom `.exe` file or Windows shortcut (`.lnk`).
3. **Choose Lock Mode & Settings** — Select your preferred protection level:
   - **Ask Always** *(Recommended)*: Requires your master password every single time the app is opened.
   - **Session Once**: Requires password once per Windows login session.
   - **Always Block**: Keeps the app completely blocked from opening.
   - **Safe Guard (Per-App Toggle):** Can be turned on or off for each app individually. Locks screen access with a password, but lets background tasks (like downloads or rendering) continue running uninterrupted.
4. **Done!** — From now on, whenever that application is launched, DeskWarden immediately enforces the lock and presents the secure lock screen.

---

## 🗑️ Uninstallation

DeskWarden integrates cleanly with Windows uninstallation:

1. Open **Windows Settings** → **Apps** → **Installed Apps** (or Windows Control Panel → **Programs and Features**).
2. Locate **DeskWarden** and click **Uninstall** (or select **Uninstall DeskWarden** from the Start Menu).
3. The uninstaller removes all application files and optionally lets you choose whether to keep or remove your saved settings and security logs.

---

## 🔧 Requirements

- Windows 10 or 11 (64-bit)
- Standalone executable — no Python installation or additional prerequisites needed

---

## 📄 License

DeskWarden is licensed under a **Proprietary License — All Rights Reserved**.  
Copyright © 2026 Tahasinur Rahman Muntasir.

- ✅ **Allowed:** Source code inspection, GitHub forking, and security auditing.
- 🚫 **Restrictions:** Rebranding, unauthorized redistribution, commercial use, derivative works, and reverse engineering are strictly prohibited.

For complete terms, see the [LICENSE](LICENSE) file.

> Built with ❤️ by [Tahasinur Rahman Muntasir](https://github.com/muntasir018)
