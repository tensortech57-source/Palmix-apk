# Palmix-apk
Control video camera with systems android , mac , windows , linux , ipad , iphone 
<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android%2010%2B-00E676?style=for-the-badge&logo=android&logoColor=050914" alt="Android 10+" />
  <img src="https://img.shields.io/badge/Connection-Bluetooth%20HID-00E5FF?style=for-the-badge&logo=bluetooth&logoColor=050914" alt="Bluetooth HID" />
  <img src="https://img.shields.io/badge/Desktop%20Driver-None%20Required-1C3D5A?style=for-the-badge" alt="Zero Install" />
  <img src="https://img.shields.io/badge/Tracking-Hand--Only%20AI-0B1F33?style=for-the-badge" alt="Hand-Only Tracking" />
</p>

**Palmix** turns your Android phone into a fast, zero-install wireless **Bluetooth HID mouse, keyboard shortcut deck, presenter, and Smart TV remote**. Pair directly over Bluetooth — no desktop software, no `.exe`/`.dmg`, and no Wi-Fi required.

---

## Key Features

- **100% Driverless Bluetooth HID** — Works natively as a hardware mouse, keyboard, and media remote.
- **Hand-Only Fast Tracking** — Built-in optical engine actively rejects faces and locks onto your hand; optional **21-Point MediaPipe Hand Landmarker** (~7.5 MB) unlocks full finger-skeleton gestures.
- **Full Mouse Control Deck** — Left, Right, Middle, Double-Click, Drag-Lock, Scroll, Zoom (`-` / `100%` / `+`), Back/Forward, Copy/Paste/Undo, Slides, and Media controls.
- **Precision Touch Pad Mode** — Smooth multi-touch trackpad with one-Euro anti-jitter filtering, tap-to-click, double-tap, two-finger right-click, and vertical scroll strip.
- **Smart TV Support** — Auto-detects **LG (webOS)**, **Samsung (Tizen)**, **Panasonic (Viera)**, **Sony (Bravia)**, and **Android/Google TV** profiles.

---

## Supported Devices

| Platform | Install Required | Notes |
| --- | :---: | --- |
| **Windows 10 / 11** | No | Native Bluetooth HID + Ctrl shortcuts |
| **macOS** | No | Native Bluetooth HID + Cmd shortcuts & natural scroll |
| **Linux (BlueZ)** | No | Native mouse & media remote support |
| **iPadOS / Android** | No | Plug & Play Bluetooth pointer |
| **Smart TV** | No | Enable **Classic Mouse Mode** if an older TV skips composite reports |

---

## 21-Point Finger Gestures

| Gesture | Action |
| --- | --- |
| Index finger point | Move cursor |
| Thumb + Index pinch | Left click / hold to drag |
| Thumb + Middle pinch | Right click |
| Thumb + Ring / Pinky pinch | Double click / Middle click |
| L-shape spread angle | Zoom In / Out |
| Closed fist vertical move | Pan / scroll page |
| Two fingers (Peace sign) | Precision scroll |
| Three fingers up | Volume control |
| Open palm (all 5) | Safe hover pause |

---

## Quick Start

1. Download the latest `app-release.apk` from **Releases** and install it on Android 10+ (API 29+).
2. Open **Palmix → Connect**, grant Camera & Bluetooth permissions, and tap **Start Driver → Pair New**.
3. Pair and connect **from your PC, Mac, tablet, or Smart TV** Bluetooth settings.
4. *(Optional)* Download the 21-point hand model pack in the **Guide** tab for full finger gestures.

> **Tip:** If a host stays disconnected or is an older Smart TV, enable **Classic Mouse Mode**, forget the phone on both devices, and re-pair.

---

## Build From Source

```bash
chmod +x gradlew

export KEYSTORE_PATH="$(pwd)/my-upload-key.jks"
export STORE_PASSWORD="YOUR_KEYSTORE_PASSWORD"
export KEY_PASSWORD="$STORE_PASSWORD"

# Release APK (GitHub Releases / direct install)
./gradlew assembleRelease --no-configuration-cache

# Release App Bundle (Google Play)
./gradlew bundleRelease --no-configuration-cache
```

Outputs:
- APK: `app/build/outputs/apk/release/app-release.apk`
- AAB: `app/build/outputs/bundle/release/app-release.aab`

---

## Creator & Support

- **Brand:** SmartSpace
- **Author:** Amir Panahi
- **Email:** [tensortech57@gmail.com](mailto:tensortech57@gmail.com)
