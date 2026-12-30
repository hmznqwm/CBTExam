<p align="center">
  <img src="assets/logo.png" alt="CBTExam Logo" width="128" />
</p>

<h1 align="center">CBTExam</h1>

<p align="center">
  <strong>Secure Digital Exam Platform for Android, Windows &amp; Web</strong>
</p>

<p align="center">
  <a href="https://cbtexampro.vercel.app/"><img src="https://img.shields.io/badge/Live%20Portal-cbtexampro.vercel.app-006458?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Portal" /></a>
  <a href="https://github.com/hmznqwm/CBTExam/raw/main/releases/SecureCBT-Android.apk"><img src="https://img.shields.io/badge/Android%20APK-SecureCBT--Android.apk-047857?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK" /></a>
  <a href="https://cbtexampro.vercel.app/#unduh"><img src="https://img.shields.io/badge/Windows%20Setup-SecureCBT--Setup.exe-1555CC?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows Setup" /></a>
</p>

<p align="center">
  <a href="https://cbtexampro.vercel.app/">Visit Web Portal</a>
  &middot;
  <a href="https://github.com/hmznqwm/CBTExam/raw/main/releases/SecureCBT-Android.apk">Download Android APK (3.87 MB)</a>
  &middot;
  <a href="https://cbtexampro.vercel.app/#unduh">Download Windows Installer</a>
  &middot;
  <a href="https://cbtexampro.vercel.app/#video">Watch Full Demo Video</a>
</p>

---

## Motion Showcase

<p align="center">
  <a href="https://cbtexampro.vercel.app/#video">
    <img src="assets/cbt-preview.webp" alt="CBTExam Motion Preview" width="680" />
  </a>
</p>

> Watch the full 1:26 walkthrough video on the official portal: **[cbtexampro.vercel.app/#video](https://cbtexampro.vercel.app/#video)**

---

## About CBTExam

**CBTExam** is a cross-platform digital examination ecosystem built for schools and institutions across **Android**, **Windows**, and the **Web**. Teachers generate an encrypted exam QR code, and students simply scan and enter their exam in a locked, distraction-free environment.

Visit the official portal at **[cbtexampro.vercel.app](https://cbtexampro.vercel.app/)**.

---

## Ecosystem Components (3 Platforms)

### 1. CBTExam Web Portal ([cbtexampro.vercel.app](https://cbtexampro.vercel.app/))
- **Teacher Mode & Link Verification**: Check exam form links and access permissions before distributing QR codes to students.
- **AES-GCM Encrypted QR Codes**: Encrypts the exam URL, schedule window, and duration inside the QR payload so standard QR scanners cannot expose the exam link.
- **Dual Password Protection**: Separate **Entry Password** for students to start and **Exit Password** for proctors to conclude a session cleanly.
- **Direct Installer Distribution**: Central download hub for both Android and Windows builds.

### 2. CBTExam Mobile (Android 8+)
- **Download**: [`releases/SecureCBT-Android.apk`](https://github.com/hmznqwm/CBTExam/raw/main/releases/SecureCBT-Android.apk) (`3.87 MB`)
- **Screen Pinning / Kiosk Focus**: Hides exam content if pinning is exited and logs focus/navigation events.
- **Isolated Exam WebView**: Separates exam rendering from the app shell and blocks unauthorized external navigation.
- **In-Exam Wi-Fi Switcher**: Switch to a more stable Wi-Fi network from the top bar when signal drops without reloading the exam page.
- **Server-Synchronized Countdown & Offline Queue**: Tracks remaining time using server time + monotonic `elapsedRealtime` and queues pending events locally when offline.

### 3. CBTExam Desktop (Windows)
- **Download**: [`SecureCBT-Setup.exe`](https://cbtexampro.vercel.app/#unduh) (via [cbtexampro.vercel.app/#unduh](https://cbtexampro.vercel.app/#unduh))
- **Dedicated Exam Shell**: Runs digital exams in a controlled Windows desktop environment for computer labs and laptops.

---

## Repository Scope

This public repository showcases **CBTExam**'s cross-platform architecture (Android, Windows, and Web Portal), motion preview, and Android APK release. Private API servers, database schemas, and encryption keys are kept in a separate private repository.
