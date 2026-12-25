# TBS Launcher: Releases

Android builds of the **TBS Launcher**: Minecraft: Java Edition on an Android device, straight into
[The Block Survival](https://www.curseforge.com/minecraft/modpacks/theblocksurvival)
(`theblocksurvival.com`) or any other server on the same Minecraft version, with **StreamCraft**
(camera, screen share and voice) built in.

> ⚠️ **Unofficial Modified Version** of [ZalithLauncher2](https://github.com/ZalithLauncher/ZalithLauncher2).
> Not affiliated with Mojang, Microsoft, or the ZalithLauncher project. Does **not** include
> Minecraft: the game is downloaded from Mojang and needs an account that owns Minecraft: Java Edition.

## Download

Get the APK from the **[latest release](../../releases/latest)** and follow **[SETUP.md](SETUP.md)**.
The launcher offers later updates by itself.

| Launcher | Minecraft | StreamCraft |
|---|---|---|
| 0.3.1 | 26.3 | 0.47.0 |
| 0.3.0 | 26.3 | 0.47.0 |
| 0.2.0 | 26.2 (can't join The Block Survival any more) | 0.30.0 |

**Needs:** a 64-bit ARM device (`arm64-v8a`), Android 8 or newer, OpenGL ES 3.2. Tested on an XREAL
Beam Pro (Android 14). StreamCraft on 26.3 is new on Android and has had little testing on real devices.

## What's in the APK

The launcher, its Java runtimes, the StreamCraft client mod for Android, and the bridge that gives
StreamCraft the device's camera, screen and microphone. Minecraft, Fabric and Fabric API are
downloaded on first run.

## Source and license

The launcher is **GPL-3.0**, inherited from ZalithLauncher2.

- Source: **https://github.com/slashdaemon/ZalithLauncher2** (branch `main`, one `tbs-v…` tag per release)
- Upstream: https://github.com/ZalithLauncher/ZalithLauncher2

StreamCraft is a separate mod with its own license. Its Android LiveKit library is a build of
[livekit/rust-sdks](https://github.com/livekit/rust-sdks); details are inside the mod jar.
