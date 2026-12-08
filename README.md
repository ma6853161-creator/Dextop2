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

In: H.264 video at the size the tablet asks for (capped at 1920 on the long side), a desktop that is re-sized and re-laid out for the tablet, direct touch with several fingers (taps, drags, long presses where the desktop allows them), right click and wheel scrolling from the receiver, keyboard with modifiers, ASCII text input, Back and Home.

Not in, on purpose:

- **Audio.** Capturing app sound on Android needs either a MediaProjection consent dialog (Dextop deliberately avoids MediaProjection) or a privileged audio capture path that I could not test. Rather than ship sound that may be silent or broken, this build sends no sound. The tablet plays nothing.
- **Clipboard and file transfer.** The receiver can send both; this build ignores the clipboard and does not accept files.
- **Landscape/portrait switching mid-stream** works through the receiver's SIZE message: the desktop is re-sized to the new picture, so the tablet gets a re-laid-out desktop, not the same one scaled.

## Safety: what this cannot do to your phone

Short version: it cannot wipe anything, reset the phone, change your lock screen or security settings, or resize the phone's own screen. The only thing it can change is the virtual Dextop desktop display, and only while Dextop is running.

**What the patch adds.** Kotlin source under `android/app/src/main/kotlin/moe/n4tsu/dextop/wireless/`, one launcher activity and one foreground service in the manifest, and three ordinary permissions: `FOREGROUND_SERVICE_CONNECTED_DEVICE`, `WAKE_LOCK`, `CHANGE_WIFI_MULTICAST_STATE`. It adds no device-admin receiver, no `WRITE_SECURE_SETTINGS`, no `MANAGE_USERS`, no factory-reset or account permission. There is no `Runtime.exec`, no `ProcessBuilder` and no shell command anywhere in the patch, so nothing runs a `pm`, `settings` or `locksettings` command. The app only ever calls Dextop's own functions through the Shizuku channel Dextop already uses.

**Every display change is aimed at the desktop display.** Four entry points refuse to run unless the desktop display is real and is not the phone's screen:

```kotlin
if (!active || targetDisplayId < 0 || targetDisplayId == Display.DEFAULT_DISPLAY) return ...
```

in `openTabletStreamSource()` (returns null, so no sender at all), `releasePhoneWindowForTablet()`, `restorePhoneWindowForTablet()` and `matchTabletDisplay()`. The SIZE path from the receiver calls `prepare()`, which calls `matchTabletDisplay()`; the restore path calls `matchTabletDisplay(originalMetrics)` and then `restorePhoneWindowForTablet()`. Both are behind the same guard.

`matchTabletDisplay()` never passes a display id of its own: it calls Dextop's `resizeActiveDisplay()`, which starts with `if (targetDisplayId < 0) return` and passes `targetDisplayId` as the display argument to every `setForcedDisplaySize` and `setForcedDisplayDensityForUser` call. `targetDisplayId` is only ever assigned a display Dextop itself created (`owned.displayId`, or the overlay display it asked the system for), never `Display.DEFAULT_DISPLAY`. Dextop's teardown sets it to `-1` early, so a late call from the sender does nothing.

**Worst realistic failure.** The desktop ends up at the wrong size or density: blank, or laid out like a phone, or the picture stops updating. Your phone's own screen keeps working, because nothing in the sender addresses display 0.

**Getting back, on the phone, no computer:**

1. Press Stop in Dextop's notification (or open Dextop and stop the desktop). That is Dextop's own teardown: it removes the host window, releases the desktop display, restores navigation and rotation, and sets the desktop display id back to -1.
2. If Dextop itself is stuck, reboot the phone. A virtual display and any forced size or density on it do not survive a reboot, and nothing is lost by rebooting.
3. If you want it gone entirely, uninstall "Dextop Tablet" from the app list. Your existing Dextop install is a separate app and is not modified by installing this one.

The Shizuku grant itself is broad, as it always is (ADB-level power). This patch does not use that power for anything except the display calls above.

## Known limits and risks

This build was written from the two projects' sources and has **not been run on a device**. It compiles, and the wire protocol is covered by checks against a fake receiver, but the parts that touch Dextop's own display session cannot be tested without the phone.

- **Phone model matters most.** Dextop needs Android 13+ and, for its DeX path, One UI 8 or later. On older Samsung firmware Dextop's own desktop may not start at all, and then there is nothing to send. If Dextop alone does not give you a working desktop on the phone, this build cannot either.
- **The first thing to check** after connecting: does the tablet show the desktop, and does the phone still behave like a phone? If the picture is black while the phone also shows the desktop, the second display mirror was refused on that firmware; the phone-side teardown in `openTabletStreamSource()` is the part to look at.
- **Touch mapping** is the other likely rough edge: coordinates and keyboard layout. Build 2 changes how input is sent (see below), so this is the part to check first.
- **The phone screen sleeping** can freeze the picture, because the desktop is a virtual display that Android stops composing when the device sleeps. Keep the phone awake while you use the tablet.
- **The pairing token is not encrypted** on the wire, by the receiver's design. Use it on your own Wi-Fi only.
- **Do not open the same receiver from two phones**; the second one gets BUSY.

## Updating to a newer Dextop

The workflow builds a pinned commit (`DEXTOP_COMMIT` at the top of `build-apk.yml`). To move it, set a repository **variable** `DEXTOP_UPSTREAM_COMMIT` to the commit you want, and run the build. If the patch no longer applies, the build fails with a clear message instead of producing a half-patched APK; the patch then needs a refresh against the new upstream.

## Licence

Dextop is GPL-3.0-or-later; the XDesk receiver and its protocol are GPL-3.0, and this sender implements that published protocol. The new files carry `SPDX-License-Identifier: GPL-3.0-only`, and the build is a GPL-3.0 work: if you give the APK to anyone else, give them the source too. The XDesk Receiver app is not bundled here; it is downloaded from its own releases.

## Build 2: what the first build got wrong, and what changed

Build 1 connected, paired and streamed, but the tablet showed the sender's own panel instead of the desktop, everything was oversized, and the tablet's touch did nothing. Four causes, all in the sender.

1. **The sender panel was inside the picture.** Dextop's desktop runs on a display of its own, and the phone screen is only a mirror of it. When the desktop is running, the phone screen is covered by Dextop's window, so "Dextop Tablet" was opened from the desktop's own launcher and its activity lived on the streamed display. `removeWindow()` only removed Dextop's own phone window; it could not remove the sender's activity, because that is a separate window on the display being sent. The sender now closes its screen (and the code dialog) as soon as the session is up and gives the desktop a moment to redraw, before the first frame goes out.

2. **The desktop was phone-shaped.** Dextop creates the desktop at the phone's metrics (2340x1080 at 203 dpi on this phone), so every app laid itself out for a phone and the tablet showed that layout. The density the sender passed to the mirror could not change it: a mirror scales its source, it does not re-lay it out. The sender now re-sizes the desktop display itself to the size the receiver asked for, at a desktop density (1920 across is 160 dpi, the rule XDesk uses), through the same live resize Dextop uses when the phone folds. The desktop keeps its tasks; it is a re-layout, not a new session. The picture is then one pixel of the desktop to one pixel of the tablet, so it is also sharper.

3. **No cursor.** The first build told the receiver it was in touch mode, and in that mode the receiver hides its own pointer and expects the picture to contain one. A desktop driven by injected touches never draws a pointer, so there was none at all. The sender now says it is a desktop (input mode 1): the receiver keeps its own pointer on screen and sends positions and buttons.

4. **Touch did nothing.** Two reasons. Positions from the receiver were mapped into the picture's pixels (say 1280 wide) and injected into the desktop's own pixels (2340 wide), so every tap landed in the top-left corner of the desktop, usually on the wallpaper. And a click was sent as a mouse button event with no pointer device behind it. Input is now mapped in the display's own pixels, and a click is a real touch where the pointer is, which is the route Dextop's own phone touchpad uses.

Files changed for this build: `MirrorService.kt` (adds the desktop resize and reports its metrics), `WirelessDisplaySource.kt`, `XdeskStreamer.kt`, `XdeskInput.kt`, `XdeskWire.kt`, `WirelessDisplayRuntime.kt`, `WirelessDisplayService.kt`, `WirelessDisplayActivity.kt`. `v2-changes.patch` in this zip is that difference on its own, for reading.

### Rebuilding

The build does not change: the workflow fetches Dextop, applies `dextop-tablet-sender.patch`, and builds. Only the patch file changes.

1. In your fork on GitHub, open `dextop-tablet-sender.patch` and replace its whole contents with the one in this zip (the file is 2330 lines; the web editor handles it). Commit to `main`.
2. The push starts the build by itself. If it does not, open **Actions**, pick **Build Dextop Tablet APK**, and run the workflow.
3. When it finishes, download the `dextop-tablet-<run>` artifact and install the APK over the old one. The signing key is the same, so it installs as an update and the pairing with the tablet is kept.

### What to look at on the next run

- The tablet should show the desktop with a wallpaper and no Dextop Tablet panel. If a panel is still in the picture, the close-before-first-frame step is not working and the log line `TabletStream desktop sized for the tablet` tells you what the display became.
- The status line in the app says the picture size, and in brackets the desktop size when the two differ. If it reads `1918x886 (desktop 2340x1080)`, the resize was refused by the firmware and the desktop is still phone-shaped: that line is the thing to send back.
- Pointer: the tablet should show its own arrow, it should move as you drag on the screen, and a tap should click.

## Build 3: the review pass

An external review of build 2 raised eleven blocking points and a list of things to check. Everything that held is fixed here. Two points are answered rather than changed, with the reason given.

Fixed:

1. **A failed connection destroyed the desktop.** The phone window was torn down in `openTabletStreamSource()`, before connecting, so a typed-wrong address, a busy receiver, a cancelled pairing or a timeout all reached the stop path and ended his Dextop session with the window already gone. The hand-over now happens in `onStreamStarting()`, once a session is up, and a stop that never reached a picture never ends the desktop.
2. **Involuntary finishes.** A session that did reach the picture now puts the desktop back on the phone when it ends without the user asking, by rebuilding the host window through Dextop's own `addWindow()`, and ends the session only if that fails. The Stop button still ends the session, as the screen says it does.
3. **The retry counter never reset**, so three brief Wi-Fi drops at any distance in time ended everything. It resets as soon as a picture is flowing.
4. **mDNS errors were reported from the NsdManager thread** and wrote to a text view from there, which throws on the main thread check. All discovery callbacks now go through the main handler.
5. **Mouse button events passed the button number in the flags argument.** The flags are 0 now, and the button state is where it belongs.
6. **Power, sleep and volume keys from the tablet were forwarded to the phone.** They are dropped, so the tablet cannot lock the phone.
7. **BYE reconnected.** It stops the sender now, as the protocol says: the user closed the receiver.
8. **Retries could spend the receiver's pairing lockout** (three aborted pairings lock the address out, ten pause pairing for ten minutes). There is no retry once a pairing has started.
9. **The pairing listener was cleared when the activity was merely stopped**, so backgrounding the app during pairing silently cancelled the code. It lives until the activity is destroyed.
10. **The nullable intent and surface are explicit now**, so nothing depends on a smart cast holding.
11. **The pairing code timeout is 90 seconds**, inside the receiver's own two minute pairing window.

Checked, and changed where needed:

- The desktop metrics are read back from the display after every resize instead of being assumed, and a short settle covers a resize that lands late.
- A resize is announced with a PING first, so a four second main thread round trip cannot look like a dead connection to the receiver, which gives up after six seconds of silence.
- Dextop keeps its resolution preset in its own settings; the live resize touches only the running display, which is destroyed when the session ends. His next normal session therefore starts at the phone's metrics again.
- The encoder now repeats the last frame every two seconds, so a still desktop keeps the tablet's decoder fed, and the key frame interval is one second instead of a quarter of a second.
- Text characters a key event cannot type (Arabic, for one) are counted and logged rather than dropped in silence. Typing non-ASCII still does not work: that needs an input method, not key events.
- The cancel event carries the original down time instead of a fresh one.
- The wake lock has no timeout, so a long session cannot freeze the picture. It is released when the service stops, and the system drops it if the process dies.

Answered, not changed:

- **The receiver's own density is not used for the desktop.** The protocol says the phone chooses the display's density itself, and XDesk's rule is 1920 across at 160 dpi. That is what this build does, and it suits a 1920 wide panel far better than the panel's own 224 dpi would.
- **Direct touch, as he chose.** The sender advertises touch and touch mode again, the receiver sends fingers, and they are injected where they land, mapped from the picture into the desktop display's own pixels. No pointer is drawn, and the receiver hides its own, which is what he asked for.

Rebuilding is the same as build 2: replace `dextop-tablet-sender.patch` in the repository with the one in this zip and let the workflow run.

## Build 4: the second review pass

Five changes, all from the second review.

1. **`FEATURE_TOUCH_MODE` is answered now.** Build 3 advertised bit 6 but never handled message 35, so a receiver that asked "can you switch touch mode?" got silence. `XdeskStreamer` now reads the byte and answers with a single `0` (`XdeskWire.TOUCH_MODE_CANNOT_SWITCH`), which the protocol defines as "no, I cannot switch", and the receiver then switches only itself.
2. **Frame repeat moved to where MediaCodec reads it.** It was a `setParameters` call after `start()`. There is no parameter key for it: `MediaCodec.PARAMETER_KEY_REPEAT_PREVIOUS_FRAME_AFTER` does not exist (the compiler says so), it is `MediaFormat.KEY_REPEAT_PREVIOUS_FRAME_AFTER`, set in the format before `configure()`. Now 2 seconds, so a still desktop still reaches a receiver that joined late or recovered from a gap.
3. **The restore path puts the phone metrics back.** `WirelessDisplaySource` captures `mirror.desktopMetrics()` at construction, before any resize, and `restorePhone()` calls `matchTabletDisplay(original…)` before `restorePhoneWindowForTablet()`. The phone window is no longer rebuilt around a desktop still sized for the tablet.
4. **`prepare()` reads the real display metrics.** It used to trust Dextop's cached `targetWidth`/`targetHeight`/`density`. It now asks `DisplayManager` for `targetDisplayId`'s real size and metrics (`desktopDisplayMetrics()`), polls every 50 ms until they match what the receiver asked for or 1.2 s pass, and falls back to the cached fields. The cached fields are `@Volatile` now, because the sender thread reads them while the service thread writes them.
5. **Smaller ones.** `streamReached` is `@Volatile` (it is written on one thread and read on another). `takeOverPhone()` runs once per session instead of on every reconnect. `WirelessDisplayActivity` finishes immediately with a short message if a stream is already running, so tapping the notification mid-stream no longer reopens the sender panel on top of the desktop.

Everything from Build 3 still stands: direct touch (`INPUT_MODE_ANDROID_TOUCH`, `FEATURE_TOUCH | FEATURE_TOUCH_MODE | FEATURE_SCROLL_FINE`), the mouse path kept for right click and scroll, the tablet's own density, and the teardown at `onStreamStarting` so the phone window is gone before the first frame.

### Rebuilding

Same as Build 3: commit the new patch file over the old one in your fork, then Actions, `Build APK`, `Run workflow`. Nothing else changed.

