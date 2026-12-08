# Dextop Tablet Sender

Adds the XDesk Receiver feature to [Dextop](https://github.com/NarYuki/Dextop): the Dextop desktop (Samsung DeX on a Samsung phone) is sent over Wi-Fi to the **XDesk Receiver** app on a tablet, and the phone keeps working as a normal phone.

Nothing here needs a computer. GitHub Actions clones Dextop, applies the patch, builds a signed release APK, and gives you the APK as a download.

The receiver is the stock `xdesk-receiver.apk` from [n2ray/xdesk releases](https://github.com/n2ray/xdesk/releases). It is not modified.

## Repository layout

Put these four files in your fork at exactly these paths:

```
.github/workflows/build-apk.yml     builds the APK (the deploy workflow)
.github/workflows/make-keystore.yml one-off helper that makes a signing key
dextop-tablet-sender.patch          the sender, as a patch against Dextop
README.md                           this file
```

Nothing else is needed: the Dextop source itself is fetched during the build at a pinned commit.

## What the patch adds

New package `moe.n4tsu.dextop.wireless` (11 files, about 2,000 lines of Kotlin):

| File | What it does |
| --- | --- |
| `XdeskWire.kt` | Wire format: constants, big-endian reader/writer, message framing, HMAC-SHA256 proofs |
| `XdeskHandshake.kt` | HELLO / CHALLENGE / ANSWER / WELCOME / CODE, token storage |
| `XdeskDiscovery.kt` | mDNS browse for `_xdesk-display._tcp` (plus manual IP in the UI) |
| `XdeskVideoEncoder.kt` | H.264 from a MediaCodec input surface, constant bitrate, no B-frames |
| `XdeskInput.kt`, `XdeskKeyMap.kt` | Receiver input mapped onto Dextop's own input injector: fingers, mouse, keys, text, Back/Home |
| `XdeskStreamer.kt` | The session: connect, pair, send frames, answer SIZE/KEY_FRAME, watchdog, reconnect |
| `WirelessDisplaySource.kt` | Mirrors the running Dextop display onto the encoder surface |
| `WirelessDisplayService.kt` | Foreground service, so the stream survives leaving the app |
| `WirelessDisplayActivity.kt` | The small screen that lists receivers, connects and asks for the code |
| `WirelessDisplayRuntime.kt` | State shared between the two |

Three small changes to existing files:

- `MirrorService.kt`: `activeInstance()` and `openTabletStreamSource()`. The second one hides the phone's own desktop window (the display and its apps stay alive), gives the phone its navigation back, and hands the display to the sender. Nothing else in the service is touched, and the Google Cast path is untouched.
- `AndroidManifest.xml`: three permissions and the new activity and service.
- `android/app/build.gradle.kts`: `applicationId` becomes `moe.n4tsu.dextop.tablet`, so this build installs next to the Play Store version instead of colliding with it.

## One-time setup

### 1. Create the repository

Make a **private** repository in your GitHub account (public also works, but private keeps the build logs and artifacts to yourself). Upload the four files above, keeping the `.github/workflows/` path.

From a phone: github.com → **+** → **New repository** → create it → **Add file** → **Upload files** → pick the files. GitHub's phone upload keeps folder names when you drag a folder on desktop; on a phone, create the files one by one with **Create new file** and type the path, e.g. `.github/workflows/build-apk.yml`, then paste the contents.

### 2. Make a signing key

A release APK has to be signed, and the key must stay the same between builds or Android refuses to update the app.

1. Go to **Actions** → **Make signing keystore** → **Run workflow**.
2. Open the finished run and copy the four values it prints: `DEXTOP_KEYSTORE_BASE64`, `DEXTOP_KEY_ALIAS`, `DEXTOP_STORE_PASSWORD`, `DEXTOP_KEY_PASSWORD`.
3. **Delete that run** (run page → **...** → **Delete run**) once the values are saved, so the key is not left in a log.
4. Go to **Settings** → **Secrets and variables** → **Actions** → **New repository secret** and add those four names with those values.

The key is a fresh app-signing key with no other use. Keep it: every future build needs it to update the app in place.

### 3. Build

**Actions** → **Build Dextop Tablet APK** → **Run workflow** (or just push a commit). The first build takes a long time: it downloads Flutter, the Android NDK and CMake, then compiles Dextop's native parts.

When it finishes, open the run and download the **dextop-tablet-N** artifact, unzip it, and you have `dextop-tablet.apk`.

If the signing secrets are missing the build stops in the first step with an error naming the ones that are missing. Nothing else runs.

## Installing and using it

1. On the tablet: install `xdesk-receiver.apk` from the xdesk releases page (already done, if the receiver works today).
2. On the phone: install `dextop-tablet.apk`. Android will ask to allow installing from this source; the package is `moe.n4tsu.dextop.tablet`, so it does not replace the official Dextop.
3. On the phone: open **Dextop** and start the desktop as usual (this is what creates the DeX session). Then leave it running.
4. On the phone: open **Dextop Tablet** (the second icon).
5. On the tablet: open **XDesk Receiver** and leave it on its idle screen.
6. On the phone: tap **Scan the network**, pick the receiver, or type the address the receiver shows. The first time, the tablet shows a 4-digit code: type it in the dialog on the phone.
7. The desktop appears on the tablet. The phone's own screen goes back to being a normal phone; the desktop keeps running on the phone's virtual display and is only shown on the tablet.

To stop: the notification's **Stop** action, or **Stop sending** in the app. Stopping also ends the Dextop desktop session (it has no window on the phone while it streams), so start Dextop again for the next session.

## What is in and what is not

In: H.264 video at the size the tablet asks for (capped at 1920 on the long side), touch with several fingers, mouse pointer and buttons, wheel scrolling, keyboard with modifiers, text input, Back and Home.

Not in, on purpose:

- **Audio.** Capturing app sound on Android needs either a MediaProjection consent dialog (Dextop deliberately avoids MediaProjection) or a privileged audio capture path that I could not test. Rather than ship sound that may be silent or broken, this build sends no sound. The tablet plays nothing.
- **Clipboard and file transfer.** The receiver can send both; this build ignores the clipboard and does not accept files.
- **Landscape/portrait switching mid-stream** works through the receiver's SIZE message, but the Dextop desktop itself keeps the geometry it started with, so a rotated tablet shows the same desktop scaled, not a re-laid-out one.

## Known limits and risks

This build was written from the two projects' sources and has **not been run on a device**. It compiles, and the wire protocol is covered by checks against a fake receiver, but the parts that touch Dextop's own display session cannot be tested without the phone.

- **Phone model matters most.** Dextop needs Android 13+ and, for its DeX path, One UI 8 or later. On older Samsung firmware Dextop's own desktop may not start at all, and then there is nothing to send. If Dextop alone does not give you a working desktop on the phone, this build cannot either.
- **The first thing to check** after connecting: does the tablet show the desktop, and does the phone still behave like a phone? If the picture is black while the phone also shows the desktop, the second display mirror was refused on that firmware; the phone-side teardown in `openTabletStreamSource()` is the part to look at.
- **Touch mapping** is the other likely rough edge: coordinates, the touch-versus-pointer mode, and keyboard layout.
- **The phone screen sleeping** can freeze the picture, because the desktop is a virtual display that Android stops composing when the device sleeps. Keep the phone awake while you use the tablet.
- **The pairing token is not encrypted** on the wire, by the receiver's design. Use it on your own Wi-Fi only.
- **Do not open the same receiver from two phones**; the second one gets BUSY.

## Updating to a newer Dextop

The workflow builds a pinned commit (`DEXTOP_COMMIT` at the top of `build-apk.yml`). To move it, set a repository **variable** `DEXTOP_UPSTREAM_COMMIT` to the commit you want, and run the build. If the patch no longer applies, the build fails with a clear message instead of producing a half-patched APK; the patch then needs a refresh against the new upstream.

## Licence

Dextop is GPL-3.0-or-later; the XDesk receiver and its protocol are GPL-3.0, and this sender implements that published protocol. The new files carry `SPDX-License-Identifier: GPL-3.0-only`, and the build is a GPL-3.0 work: if you give the APK to anyone else, give them the source too. The XDesk Receiver app is not bundled here; it is downloaded from its own releases.
