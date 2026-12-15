# mindful.

**Own your attention.** A free, fully offline Android app that blocks distracting apps, websites, Reels and Shorts, sets daily limits, and protects itself from being uninstalled or switched off in a weak moment.

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-3DDC84)
![Internet permission](https://img.shields.io/badge/internet%20permission-none-32D6A0)
![Language](https://img.shields.io/badge/Kotlin-native-7F52FF)

> mindful. is a self-control tool, not a security product. It makes giving in to a distraction slow and deliberate. It cannot stop someone who is determined to factory-reset the phone.

---

## Download

1. Open the **[Releases](../../releases)** page and download the latest `mindful-*.apk`.
2. Allow "Install unknown apps" for your browser or file manager, then install.
3. Open **mindful.** and tap **Turn on all**. It walks you through the permissions in this order:
   **Restricted settings → Device admin → Accessibility → Usage access → Display over other apps → Battery: unrestricted → Autostart (Xiaomi / Redmi).**

Package name: `com.mindful` · Android 7.0 (API 24) and up · built for Android 14.

---

## What it does

### Blocking
- **Blocklist** (apps and websites) and **Whitelist**. The Blocklist always wins.
- **Website blocking** in browsers, with a locked, always-on list of adult websites that cannot be removed.
- **Blocked words**: close any screen that shows or types a word you chose (whole words, any case, `word*` for prefixes).
- **Reels & Shorts blocker** for Instagram, YouTube and Facebook (including the Lite versions). The rest of the app stays usable.

### Focus
- **Focus Mode**: Quick Focus (30 minutes up to 24 hours, cannot be stopped early) and weekly **schedules**.
- **Bedtime**: pick your sleep time. It works like Focus Mode with its **own separate whitelist**.
- While Focus or Bedtime is on, the home screen shows a calm **mode screen** with the time, the status and the apps you allowed.
- **Free time** windows (for example Asr to Maghrib) when limits do not apply.

### Digital Wellbeing
- **Daily limit** for your whole phone and **per-app daily limits**.
- A 7-day **screen-time graph**, daily average and a plain "% more / less than last week" comparison.

### Protection
- **Uninstall protection** with Device admin plus an accessibility guard on Settings, installers and the Device admin page.
- **Time Delay** (24, 48 or 72 hours): anything that weakens your settings waits, and can be cancelled.
- **Lock Period** (1, 3, 7, 14 or 30 days).
- **Prevent DNS change**, optional **Date & time lock**, **block power off / restart**, and **block battery-saver controls**.
- **Boot protection**: after a reboot, a "Securing your phone" screen with a 30-second timer stays up until protection is running.
- **Emergency unlock**: a long typing challenge, then pick 1, 2, 4 or 6 hours. Protection, blocking, limits and Focus pause, nothing is deleted, and everything returns by itself.

### Your data
- **Settings backup**: export and import as JSON. The Lock Period is never exported.

---

## Permissions and why

| Permission | Why it is needed |
| --- | --- |
| Accessibility service | See which app or page is open so it can be closed. |
| Device admin | Makes Android refuse to uninstall the app, and lets it lock the screen. |
| Usage access | Screen-time graph, daily limits and the boot guard. |
| Display over other apps | The "Securing your phone" screen, the mode screen and the emergency screen. |
| Battery: unrestricted | Stops the phone from killing the blocker in the background. |
| Autostart (Xiaomi / Redmi) | Lets the boot guard start after a restart. |
| Restricted settings (Android 13+) | Sideloaded apps need this allowed before Accessibility can be turned on. |

## Privacy

mindful. works entirely offline and has **no internet permission**. Your data stays on your device and is never transmitted to a remote server through this app. Screen text is read on the phone only, to decide what to close.

---

## Known limits

- A hard restart (power and volume keys held together) cannot be blocked by any app.
- Reels, Shorts and blocked-word detection read what is on screen, so an update to Instagram, YouTube or Facebook can break it. Lite apps show less information and may not be caught.
- Some guards (battery pages, the quick-settings editor) look for English words on screen. A phone set to another language may not be covered.
- Developed and used mainly on a Redmi Note 12 5G (Android 14). Other phones and skins may behave differently, and Xiaomi's Autostart and battery settings matter.
- Switching off Device admin or Accessibility during an emergency unlock means turning them back on afterwards.

---

## Build from source

- Kotlin, single-module Gradle project (`minSdk 24`, `targetSdk 34`).
- Open the project in Android Studio and build the `app` module, or use the included GitHub Actions workflow (`.github/workflows/build.yml`), which builds an APK on every push to `main`.

## Contributing

Bug reports and suggestions are welcome. When something is not blocked, please say which phone and Android version you use and what the screen shows. A screenshot of the screen that was missed helps a lot.

## License

Add a license file before sharing widely (for example MIT or GPL-3.0). Until one is added, all rights are reserved by the author.

---

Made by Rezoan Hossen.
