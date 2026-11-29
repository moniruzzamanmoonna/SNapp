<p align="center"><img src="https://aesthetic-sau.web.app/snapp/snapp.png" width="120" alt="SNapp"/></p>

<h1 align="center">SNapp</h1>
<p align="center"><b>Every Slide. One Place.</b><br/>
Saves every new lecture slide from your screen automatically. Free for Windows 10 &amp; 11.</p>

<p align="center">
  <a href="https://github.com/moniruzzamanmoonna/SNapp/releases/latest/download/SNapp-Setup.exe"><b>⬇ Download SNapp-Setup.exe</b></a> ·
  <a href="https://aesthetic-sau.web.app/snapp.html">Website</a> ·
  <a href="https://aesthetic-sau.web.app/snapp-privacy.html">Privacy</a>
</p>

## Features
- **Automatic capture:** saves each new slide, cropped to the slide. Skips duplicates and pauses while a video plays.
- **Auto Document Capture (new in 1.1.0):** while capturing, SNapp also saves the original PDF or PowerPoint file opened on this PC (PowerPoint, WPS, Acrobat, Chrome, Edge…) when Windows allows it. If it can't, the slides are captured from the screen as usual. Optional (1.1.1): "Original file only" skips screen slides while that saved document is in front.
- **Capture Now:** one click saves the current screen.
- **Class schedule:** set your class times once, and capture starts and stops on its own.
- **Phone remote:** scan a QR code to capture from your seat and see recent slides (local Wi-Fi only).
- **Google Drive backup (optional):** slides go to *My Drive › SNapp › date*. Offline? They upload later.
- **Quiet in the tray:** no pop-ups. Can launch at Windows startup.

## Install
1. Download **SNapp-Setup.exe** from the [latest release](https://github.com/moniruzzamanmoonna/SNapp/releases/latest).
2. Run it. No admin rights needed, and it adds Start Menu and Desktop shortcuts.
3. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**. SNapp isn't code-signed yet.

Prefer no installer? Download **SNapp.exe** (portable) and run it directly.

Slides are saved in `Documents\LectureSnap\<date>\`. Uninstalling keeps your slides.

## Checksums
Each release includes `SHA256SUMS.txt`. To verify a download in PowerShell:
```powershell
Get-FileHash .\SNapp-Setup.exe -Algorithm SHA256
```

## Feedback
Found a problem or have an idea? Message on Telegram: **[t.me/anonbox2026](https://t.me/anonbox2026)**

---
Made by Muhammad Moniruzzaman
