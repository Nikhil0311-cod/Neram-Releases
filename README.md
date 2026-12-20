<div align="center">

<img src="assets/app-icon.png" alt="Neram App Icon" width="120" height="120" />

# Neram

### Depth. Glass. Time.

A refined Flux-inspired clock widget and live wallpaper for Android — with real-time **Liquid Glass** refraction, **photo-backed depth layering**, and fluid, minimalist design.

<p>
  <a href="https://github.com/Nikhil0311-cod/neram-releases/releases/latest">
    <img src="https://img.shields.io/badge/Download-v1.0-0A84FF?style=for-the-badge&logo=android&logoColor=white" alt="Download v1.0" />
  </a>
  <img src="https://img.shields.io/badge/Android-8.0%2B-34C759?style=for-the-badge" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/Signed-Release_APK-1C1C1E?style=for-the-badge" alt="Signed Release APK" />
</p>

<br />

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshot-homescreen.jpg" alt="Neram depth clock live wallpaper on home screen" width="260" /><br />
      <sub><b>Depth Live Wallpaper</b><br />Clock sits behind your subject</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshot-studio.jpg" alt="Neram Studio appearance and Liquid Glass controls" width="260" /><br />
      <sub><b>Liquid Glass &amp; Style</b><br />Classic &amp; Minimal appearances</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshot-wallpaper.jpg" alt="Neram Wallpaper and Depth Effect settings" width="260" /><br />
      <sub><b>Smart Page Visibility</b><br />Page 1, Lock Screen, or All Pages</sub>
    </td>
  </tr>
</table>

</div>

---

## Download for Your Device

> This repository hosts **signed release APKs only** (no source code).

| Device Architecture | Best For | Size | Download |
| :--- | :--- | :---: | :--- |
| **`arm64-v8a`** *(Recommended)* | Modern 64-bit Android phones &amp; tablets | ~13 MB | [Neram-arm64-v8a-release.apk](https://github.com/Nikhil0311-cod/neram-releases/releases/download/v1.0/Neram-arm64-v8a-release.apk) |
| **`armeabi-v7a`** | Older 32-bit Android phones | ~13 MB | [Neram-armeabi-v7a-release.apk](https://github.com/Nikhil0311-cod/neram-releases/releases/download/v1.0/Neram-armeabi-v7a-release.apk) |
| **`x86_64`** | Chromebooks, Googlebooks, x86 tablets &amp; emulators | ~13 MB | [Neram-x86_64-release.apk](https://github.com/Nikhil0311-cod/neram-releases/releases/download/v1.0/Neram-x86_64-release.apk) |
| **`universal`** | Not sure? Works on every supported Android device | ~13 MB | [Neram-universal-release.apk](https://github.com/Nikhil0311-cod/neram-releases/releases/download/v1.0/Neram-universal-release.apk) |

Browse all releases on the [Releases page](https://github.com/Nikhil0311-cod/neram-releases/releases).

---

## Why Neram

- **Real-Time Liquid Glass** — Physically modeled refraction, chromatic dispersion, specular highlights, clarity, thickness, bevel, and opacity calculated from the actual wallpaper behind each digit.
- **Photo-Backed Depth Effect** — Pick any photo and let Neram cleanly layer the clock behind your foreground subject using on-device subject segmentation.
- **Live Wallpaper &amp; Home Screen Widget** — Use Neram as a full-screen depth live wallpaper or pin a resizable transparent clock widget right on your home screen.
- **Freedom to Place &amp; Stretch** — Drag and pinch directly on the live preview to position, scale, and vertically stretch your clock anywhere on the canvas.
- **Expressive Typography** — Includes **Condensed**, **Geometric**, **Editorial**, and **Mono** typefaces, custom `.ttf`/`.otf` font uploads, and a continuous **Font Thickness** slider (`0%–100%`).
- **Battery-Conscious by Design** — Event-driven live wallpaper engine with cached layers: zero background render loop when the screen is off, one clock update per minute while visible, and instant compositing on page swipes.
- **Choose Where It Appears** — Show the clock on **Page 1**, **Lock Screen**, or **All Pages** so it never clutters your app icons.

---

## How to Install

1. Download the matching APK for your device from the table above (if unsure, choose **`Neram-universal-release.apk`**).
2. Open the downloaded `.apk` file on your Android device and allow *Install unknown apps* if prompted.
3. Launch **Neram**, customize your clock, and tap **Set Wallpaper** or **Pin Widget**.

> **Note:** If you previously installed a debug build of Neram, uninstall it first before installing a signed release APK.

---

## Brand Icons

<div align="center">
  <img src="assets/app-icon.png" alt="Neram Icon (Rounded)" width="96" height="96" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/app-icon-round.png" alt="Neram Icon (Round)" width="96" height="96" />
  <br />
  <sub>Adaptive launcher icon — rounded square &amp; circular variants</sub>
</div>

---

## Integrity &amp; Signing Verification

Every APK in `v1.0` is signed with the official Neram RSA-4096 release certificate.

- **Package Name:** `com.neram.fluxclock`
- **Version:** `1.0` (`versionCode 1`)
- **Min Android:** `8.0` (`API 26`) · **Target:** `API 35`
- **Certificate SHA-256:** `d28ac68735013ae6de3562915c5eac2e8cc5028f9bcd593c612610b44204b494`

### APK SHA-256 Checksums (`v1.0`)

```text
488805c8950b9f7f8a1874206a3a4c9e64f114fe3d6d974c490bd8a1fefb1172  Neram-arm64-v8a-release.apk
6617e152039f806df44be546ea6d02f13609e51d4b1a101d243584f39cdba02d  Neram-armeabi-v7a-release.apk
1514b292428f8b15fa4eca5a6e510e4896ad4d9b3ad0a6c930a3151d8cc1ab36  Neram-x86_64-release.apk
f64f3171fc4aafcef4c027b3755fba92ae4b31edcbbb79c32bb53a7d1a3e54ff  Neram-universal-release.apk
```

---

## Feedback &amp; Feature Requests

I'm open to **any suggestions and changes requested**! Found a bug, have a UI tweak in mind, or want a new feature? Open an issue on the [Issues page](https://github.com/Nikhil0311-cod/neram-releases/issues) — **valid feature requests are resolved within 48 hours**.
