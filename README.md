# Neshan Lite patches

Patches for the [Neshan](https://neshan.org) navigation app, for use with
[Morphe](https://morphe.software), that strip Neshan down to core navigation:
map, destination search, routing, GPS, voice guidance, offline maps, account
login / saved places and live traffic — without online radio, ads,
recommendation feeds, telemetry or marketing messages.

This is an unofficial, community patch bundle. It is not affiliated with
Neshan or with the Morphe project.

> خلاصه فارسی: این پچ‌ها نشان را به ناوبری اصلی محدود می‌کنند؛ رادیو آنلاین،
> تبلیغات، پیشنهاد مکان، تله‌متری و پیام‌های تبلیغاتی حذف می‌شوند، اما جستجو،
> مسیریابی، ترافیک زنده، راهنمای صوتی، نقشه آفلاین و ورود به حساب حفظ می‌شوند.

## Supported version

| App | Package | Tested version | versionCode | minSdk |
| --- | --- | --- | --- | --- |
| Neshan | `org.rajman.neshan.traffic.tehran.navigator` | 15.2.0.2 | 70820 | 23 (Android 6+) |

Only the tested version above is declared compatible. Other versions may
work, but are not promised: several patches fingerprint bytecode and will
fail loudly rather than patch the wrong code. See [UPDATING.md](UPDATING.md)
for how support for a new Neshan release is added.

The patches are device, ABI and Android-version neutral: they work the same
on a phone and on a low-RAM car head unit. Aggressive low-RAM tweaks are
separate, default-off patches.

## Patches

| Patch | Default | What it does |
| --- | --- | --- |
| Disable telemetry and crash reporting | On | Stops Sentry, Firebase Analytics/Crashlytics/Performance collection, search-impression logging and the first-party ping. Remote Config stays, because feature/traffic configuration may depend on it. |
| Disable ads and promotions | On | Blocks header-banner and takeover/promotion endpoints, ad-pin reporting and banner log jobs; removes advertising-ID, ad-services and install-referrer permissions. |
| Disable online radio | On | Disables the radio service and media-button receiver, hides the main-screen radio button below the map-layers button, removes the media-playback foreground-service permission. Voice guidance is untouched. |
| Disable explore and recommendations | On | Blocks Explore/Spotlight recommendation feeds and the weather widget, hides home discovery cards, disables leaderboard and panorama, and removes the business (کسب و کار) and experiences (تجربه‌ها) bottom-bar buttons. Destination/POI search is preserved. |
| Disable marketing messages and prompts | On | Stops push/pull marketing messages, head-up messages, inbox screens and satisfaction/login prompts. Turn this patch off if you want Neshan push notifications. |
| Disable social and contribution features | On | Disables add-a-place, reviews/comments/photos, likers, upload centre, badges and photo upload, and removes the contribution (مشارکت) bottom-bar button. Saved places, login and profile are preserved. |
| Disable Android Auto | Off | Disables Android Auto projected navigation. Only enable if you never use Android Auto projection. |
| Remove unused native libraries | Off | Deletes native libraries for ABIs you select to drop (option: ABIs to keep). Saves storage, not RAM. Removing a needed ABI crashes the app. |
| Disable large heap (low-RAM experiment) | Off | Turns off `android:largeHeap`. May reduce memory pressure on 1 GB devices; may also cause out-of-memory crashes. Test thoroughly. |
| Disable search category chips | Off | Blocks the search category-chips feed and hides the chips row. Text search is preserved. |
| Remove legacy permissions | Off | Removes legacy activity-recognition, shortcut, Bluetooth and Wi-Fi-state-change permissions. Wi-Fi state can assist positioning; test location accuracy. |

Known limitations: sponsored results that the server embeds directly in
search responses cannot be filtered by these patches yet; their impression
reporting is blocked, and header/takeover advertising is fully blocked.
Removed bottom-bar buttons (مشارکت / کسب و کار / تجربه‌ها) are filtered
out of the bottom navigation view; a deep link or menu entry that
programmatically selects one of those tabs can still open its screen, it
just has no bottom-bar button. The remaining bottom-bar items are map,
saved places (bookmarks) and other/menu, and the default tab stays map.

## Install

1. Install [Morphe Manager](https://morphe.software) on your phone, or use
   Morphe Desktop on a computer. Morphe Manager itself requires Android
   8.0+ and at least 1 GB of free storage, so it can run on many head units,
   but patching a ~60 MB APK on a 1 GB RAM device may be slow or run out of
   memory; patching on a phone/desktop and transferring the patched APK is
   recommended for low-RAM head units.
2. Add this repository as a patch source in Morphe Manager/Desktop:
   `https://github.com/serene-code/neshan-lite-patches` (proposed future
   repository; it does not exist yet), or download/import a `.mpp` bundle
   file directly.
3. Obtain the official Neshan APK for the supported version (for example
   from <https://neshan.org/Neshan.apk>) and select it in Morphe.
4. Select the patches you want (defaults are the recommended set) and patch.
5. Install the patched APK.

### ⚠️ Signature and data-loss warning

A patched APK is re-signed with a different key, so Android will **not**
install it over the stock Neshan app. You must uninstall stock Neshan first,
which normally deletes its local data, including downloaded offline maps and
local settings. Before uninstalling:

- make sure you know your Neshan account login, and that saved places are
  synced to your account (note/export anything that only exists locally);
- expect to log in again and re-download offline maps after installing;
- keep the original APK so you can roll back;
- test the patched build (launch, login/saved places, search, a route with
  live traffic, voice guidance, offline maps) before relying on it for a
  trip.

No root is required, and no root-only install method is used. Morphe
signs patched APKs with the v2 signature scheme, so a patched build
effectively needs Android 7.0+ even though Neshan itself supports
Android 6; Android 8 head units are fine.

A pre-patched test build (`Neshan-15.2.0.2-lite-patched-1.0.1.apk`,
default patches only) and the bundle (`neshan-lite-patches-1.0.1.mpp`)
were produced and validated locally against the official 15.2.0.2 APK:
all 11 patches apply cleanly in Morphe Desktop `--validate` mode, the
patched manifest/DEX changes were inspected, and the patched APK is
zipaligned and v2-signed. Version 1.0.0 was runtime-tested on a real
device and worked almost perfectly; 1.0.1 only fixes the still-visible
main-screen radio button and removes the مشارکت / کسب و کار / تجربه‌ها
bottom-bar buttons. Still use the checklist in UPDATING.md before
relying on it for a trip.

## Building from source

Requirements: JDK 21 or newer and Gradle 9.9.4 (the wrapper jar is not committed; run `gradle wrapper` once if you prefer `./gradlew`). No GitHub token is needed; dependencies come
from the Gradle Plugin Portal, Maven Central and Google Maven.

```bash
gradle :patches:buildAndroid
# Bundle: patches/build/libs/patches-<version>.mpp
```

To validate the bundle against an official APK without committing the APK:

```bash
scripts/validate-apk.sh /path/to/Neshan.apk
```

See [UPDATING.md](UPDATING.md) for prerequisites and the full workflow for
supporting a new Neshan release.

## License

GPL-3.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). This repository
contains only patch code and fingerprints — no Neshan code, APKs, keys or
proprietary assets.
