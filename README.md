# RyZone Mobile (Android)

**RyZone Mobile** is the Android edition of **RyZone Launcher** (rebranded by **Aarav**), built with **Minecraft: Java Edition** support, ARM64 OpenJDK runtime, OpenGL ES translation, and customizable **on-screen touch controls**.

- **Official Website:** https://aarav704892-svg.github.io/ryzone-launcher/
- **Windows PC Version:** https://github.com/aarav704892-svg/ryzone-launcher
- **Package ID:** `com.aarav.ryzonemobile`
- **Version:** 1.1.1 (versionCode 10000001)

## Local / offline ("cracked") accounts

RyZone Mobile lets you play with a username-only local account, without a Microsoft login (similar to Mojo Launcher):

1. Open the account spinner and tap **Add account**, then **Local account**.
2. Enter a username (3–16 characters, letters / numbers / underscore) and tap **Login**.
3. Create or select a profile and pick the Minecraft version you want (or a loader / modpack). Installing versions, loaders and modpacks downloads from public servers, so it only needs an internet connection — **no Microsoft account is required**.
4. Tap **Play**. Once a version is installed, it also launches fully offline.

Notes:
- Local accounts work in singleplayer and on offline-mode servers. Official online-mode servers still require a real Microsoft account that owns Minecraft.
- The game files are downloaded from Mojang's public CDNs, exactly like the upstream launcher. Please use offline mode only with copies/servers you are entitled to use.

### What was fixed in v1.1.1

- **Local accounts can now install and launch versions.** v1.1.0 unlocked the local login button, but `MinecraftDownloader` still refused to download any version when the selected profile was local, showing *"… is not currently installed. Please try again on your Microsoft Account"*. Downloads are now only blocked when the device is actually offline.
- **Loaders and modpacks are no longer Microsoft-only.** Removed the `hasOnlineProfile()` gate from the profile type picker (Fabric, Forge, NeoForge, Quilt, OptiFine, LWJGL3ify, modpacks) and from the modpack browser/importer.
- **LWJGL3ify check** no longer blocks local accounts when the client jar has to be downloaded.
- **Account spinner robustness:** picks the first saved account directly when no valid profile is saved, recovers after deleting the selected account, sorts accounts, and skips non-`.json` files.
- **Local login polish:** trims the username, restricts the field to valid characters with a 16-character limit and no autocorrect, and removes the orphaned `android:onClick` attribute.
- **Branding:** crash dialog, foreground service, storage warning, notification permission text and modpack installer title now say RyZone instead of Amethyst/PojavLauncher.
- **Version bump:** `versionName "1.1.1"`, `versionCode 10000001`, workflow artifacts renamed to `RyZone-Mobile-1.1.1-android.apk` / `ryzone-mobile-v111-apk`.

## Building

The release APK is built by GitHub Actions (`.github/workflows/android.yml`) on every push to `v3_openjdk` or via manual `workflow_dispatch`:

- JDK 21, Gradle 9.6.1, Android SDK 37, NDK 27.3.13750724.
- JRE 8 is pulled from `AngelAuraMC/angelauramc-openjdk-build` (`jre8-pojav`); Java 17/21 runtimes are downloaded on demand by the app.
- Signing uses `app_pojavlauncher/ryzone_release.jks`, restored from the `RYZONE_KS_B64` secret (falling back to a generated keystore if the secret is missing).
- Output artifact: `ryzone-mobile-v111-apk` → `RyZone-Mobile-1.1.1-android.apk` + `.sha256`.

## Credits & License (LGPL-3.0)

RyZone Mobile is a modified fork of **[Amethyst-Android](https://github.com/AngelAuraMC/Amethyst-Android)** by **AngelAuraMC** (based on **[PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher)** by **PojavLauncherTeam**).
Licensed under the **GNU Lesser General Public License v3.0 (LGPL-3.0)** — see [LICENSE](LICENSE).

Not affiliated with Mojang Studios or Microsoft. "Minecraft" is a trademark of Mojang Synergies AB.
