# Changelog

Release notes for the FrameOS Home Assistant add-on. Each add-on version ships the matching [FrameOS release](https://github.com/FrameOS/frameos/releases).

## 2026.12.10 (2026-12-28)

### New features

- ESP32 frames using the Waveshare 7.5" B panel now have a **Partial refresh** setting: Auto, Type 1, Type 2, Type 3, or Off. This lets you tune or disable the panel’s quick black-and-white refresh behavior from frame settings and provisioning.

### Bug fixes

- Server-rendered scenes on self-hosted backends now write render errors into the frame log, including virtual frames. If a scene still produces an image but an app throws during render, the frame log should now show why.
- Store scene updates now protect scenes you have edited. Updating from the Scene Store, the frame’s on-screen tools, or backend tools should no longer overwrite a store scene copy that has been changed locally.
- Desktop frames now restore their windows after the FrameOS runtime restarts.
- Android frames no longer treat read-only system images as fillable disks in metrics.
- Self-hosted backends on Windows now include time zone data, fixing time zone lookups on systems without a native zone database.
- ESP32 settings that require a restart are now saved before the restart happens, even if a previous save failed.
- ESP32 firmware now clears the Wi-Fi driver’s old saved copy from NVS before Wi-Fi starts, avoiding stale Wi-Fi configuration being reused.

### Maintenance

- Added tests for ESP32 partial refresh provisioning and contract values.
- Added tests for render-error logging on server-rendered and virtual frames.
- Added tests around preserving edited store scenes, desktop window persistence, Android metrics, and ESP32 settings persistence.
- Updated documentation for scene updates, server rendering, realtime rendering, scene layouts, Android frames, and the cloud frame settings contract.
- Updated backend dependencies for Windows time zone support.

### FrameOS Cloud

- Cloud-rendered frames now log scene render errors from pictures rendered before a scheduled wake, so failures are easier to diagnose from the frame log.

## 2026.12.9 (2026-12-27)

### New features

- **reTerminal Sticky frames can now use their temperature and humidity sensor in scenes**, with new sample scenes for room climate, comfort zone, desk weather station, and a climate clock.
- Added a **PhotoPrism app and sample scene** for showing photos from your own PhotoPrism server.
- The **Mixtape sample scene** can now open sound files from Files and play music from folders other than its original sample folder.
- The **Webcam / RTSP sample** now works on cloud-managed frames.
- The **Scene Store** now puts the latest scenes at the top of each category, and scene tiles more accurately show the permissions a frame will grant.
- Scene previews in the admin UI are more useful: previews can open Home or Scene Settings with a selected layout, list scenes for any layout, and open Table of Contents chapters as one-scene previews.
- Raspberry Pi setup now installs only the system packages needed by FrameOS’s own app catalog, reducing extra packages during setup.

### Bug fixes

- Fixed layout issues with `<yield />` inside blocks: yielded content now uses the space it is given instead of forcing a square, and sibling elements keep their intended height.
- Fixed changing text leaking memory during rendering.
- Scene secret values are now redacted in frame logs, including virtual-frame scene event logs and cases where the frame cannot know the secret value.
- Frames on Wi-Fi networks without internet access now stay connected instead of falling back to the setup hotspot, and boot no longer waits for internet when “wait for network” is off.
- Manually cloud-linked frames keep local network access enabled when expected.
- Network video and sound streams now enforce the “Local network access” permission on every connection, not just the first one.
- Scenes can no longer press buttons on the frame’s own settings page, and tap sounds only play when something was actually pressable.
- Holding arrow buttons now walks through scenes in the same order shown by the scene list.
- The on-frame Scene Store now installs and updates the scene you asked for.
- Raspberry Pi frames no longer bring down the frame web server when handling a chunked request.
- The Pi bootstrap installer now installs `ffmpeg` when the frame’s scenes need video, audio, or camera support.
- ESP32 e-paper clocks that show seconds no longer write to flash every second.
- ESP32 SPI reads now fail cleanly when a DMA buffer cannot be allocated instead of panicking.
- ESP32 RGB LCD driver data is kept in internal RAM for better reliability.
- ESP32 BMP decoding into a target image was fixed, including black Winamp skin images.
- ESP32 LittleFS file opens now use less internal RAM.
- reTerminal Sticky SSD2677 refresh handling is safer: high voltages are limited to 30 seconds at a time, and the final full refresh waits for a quiet second.
- Image decoding is more robust: PNG sizes are checked correctly, interlaced GIFs keep their pixels, and deeply nested SVGs are bounded.
- API tokens on self-hosted backends can no longer read the approval code for linking the backend to a cloud account.
- Voice screen digests are now rate-limited like voice turns, preventing one frame from holding unbounded backend memory.
- Server-side rendering now limits how much a scene can write to saved files and how much it can log during a render.
- Upload relay handling now limits per-address memory use and slow readers.

### Maintenance

- ESP32 firmware received many size and memory reductions across JSON parsing, SVG reading, base64 handling, color profiles, layout, Wi-Fi/newlib linking, LittleFS, and ESP32-S31 builds.
- ESP32 firmware diagnostics and tests were expanded, including clearer failure messages and additional checks for firmware size, JSON handling, SPI allocation failures, and signing/hash code.
- Frame benchmarking was made more reliable, with better handling for board detection, reconnects, lost console bytes, scene-list behavior, and missing benchmark scores.
- Buildroot cleanup was hardened so root cleanup removes runtime trees without following symlinks.
- App catalog metadata was simplified by removing the old `apt` field from app `config.json` files.
- CI and release builds now use the project

## 2026.12.8 (2026-12-24)

### New features

- Added a new color/dither choice: **FrameOS Neutral** or **FrameOS Warm**, with previews and server-rendered frames using the frame’s panel colors more closely.
- Schedules can now run a **loop of scenes** until the next scheduled item, and can schedule the display to turn **off and back on**.
- Voice control is more useful on-device: the voice key can act on the current screen first, then fall back to chat for actions like switching scenes, going home, opening settings, clearing a field, or typing text.
- Added new sample scenes for **Home Assistant issues** and **Homey issues** that list problems found in those systems.
- Added **Table of Contents** and **Text memos** sample layouts, plus broader render-scale support across sample scenes and Voice memos.
- Service keys are easier to reuse: save a key such as `todoist.token` once, grant it to scenes that need it, and reference it from scene fields.
- Scenes can now define **several layouts at once**, including a default layout, and the Scene Store has a **Latest** tab.
- Browser previews of scenes now use the selected frame panel’s colors, so previews better match what the physical frame will show.
- Added support for Waveshare’s round **1080×1080 HDMI LCDs** in 5", 7", and 8.2" sizes.
- ESP32 firmware adds LittleFS support for new boards’ state partitions, better dimmed-screen power saving, and improved night behavior for Watch faces.
- The reTerminal Sticky gains buzzer playback for audio scenes such as Internet radio, Voice memos, and Mixtape.
- The frame settings UI now exposes the frame’s **Local API access key**, and cloud-linked setup points users to where to find it.

### Bug fixes

- ESP32 key presses now trigger one render instead of rendering twice.
- Live video and camera scenes recover better: lagging cameras are reopened at the current time, early camera requests are retried, and live streams play more smoothly.
- “Video from URL” no longer shows pause controls for live streams, and paused files show a clearer large pause mark.
- To-do scenes have more room for text on narrow upright panels.
- NASA Picture of the Day now centers full images correctly above the title bar.
- Upload-to-frame scenes no longer show code while the frame has nowhere to save uploads.
- Kept pictures now reserve preview/render memory correctly and leave room for their own decoding.
- Scrolling lists move at the same apparent speed when a render scale is in use.
- Service keys sent to frames are now limited to the keys a scene was granted, and backend-only service keys are no longer sent to frames.
- Battery forecasts now use the frame’s recent drain rate instead of over-weighting the initial setup period.
- SD card image starter scenes now map next, previous, and refresh keys to the expected actions.

### Maintenance

- Added and updated documentation for schedules, service keys, the Local API, HDMI panels, voice actions, video, scene layouts, and ESP32 behavior.
- Expanded test coverage for ESP32 state storage, partial refresh, dim rendering, audio/buzzer playback, voice actions, service keys, HDMI panels, and server rendering.
- Updated generated contracts and mobile SDK data for services, layouts, battery forecasts, e-paper waveforms, and cloud-frame communication.
- Marked sample scenes with the minimum FrameOS version they require.

### FrameOS Cloud

- The cloud flasher has clearer starter choices, including “Best for Sticky”, “Real Applications”, premium layouts, and improved Wi‑Fi setup hints.
- Cloud-linked frames better preserve their own on-device scenes during pushes and support larger scene sets on the frame.
- Installing from a frame’s own screen works better alongside scenes that are not stored in the cloud.

## 2026.12.7 (2026-12-21)

### New features
- Added frame-wide sound support: volume, mute, audio output selection, microphone enable/disable, and input gain can now be managed from frame settings and are applied live on supported frames.
- Raspberry Pi frames can now play audio, including video soundtracks, scene sounds, and selectable outputs such as HDMI, headphone jack, USB, or Bluetooth/ALSA devices.
- ESP32 audio support was added for boards with codecs, including MP3/WAV playback, internet radio streams, recording, volume control, and microphone routing.
- Browser preview, playground, and Android frame preview now support scene audio; the browser preview can also record from the page microphone for recording-capable scenes.
- Added new audio-focused sample scenes: Mixtape, Internet radio, Voice memos, and an Audio shelf.
- Added 26 Watch faces, with analog and digital designs that fill the panel and respect rounded display corners.
- Added Tin Can Rally, a kart-racing sample with cups, time trials, and challenges.
- Added new integration samples: Philips Hue, Plex, WLED, Home Assistant thermostat, Formula 1, Bluesky, Budget for YNAB, and Electricity prices.
- Plex and Jellyfin samples can now play movies on Raspberry Pi frames.
- Added a Bluesky client sample with sign-in.
- Added an “Upload to frame” scene for sending files from a phone to a frame.
- Scenes now receive the panel corner radius, so apps and layouts can keep content clear of rounded glass corners.
- Scrollable boxes, windows, sprites, and desktop-style layouts have faster incremental rendering paths, so dragging and scrolling should feel smoother on capable frames.
- Raspberry Pi frames can now use Bluetooth keyboards and mice through BlueZ on the frame page.
- Added support for the Waveshare ESP32-S3-Touch-AMOLED-2.06 watch board.
- Added support for the PicPak 4.2" black/white/yellow/red e-paper glass and board preset.
- Added ESP32 support for Samsung EM32DX displays over the network, including display battery and network standby reads over MDC.
- Buildroot SD images for Raspberry Pi now enable onboard audio for the headphone jack and HDMI sound.
- The frame admin UI has a new Sound section for supported frame audio settings.
- The iOS and Android apps now include a battery sheet, and the web UI has an improved battery popover.
- “Update all” now includes each frame’s pending scene updates.
- Scene settings now include a scene picker at the top of the form.
- The Scene switcher now has tile menus and favourites, and the Scene store marks scenes already installed on the frame.

### Bug fixes
- Fixed a drawing issue where an arc stroke could leave a seam at the next corner.
- Fixed scenes placed in layout holes or windows touching a glass corner so they receive the correct corner information.
- Fixed an interrupted render after a press/tap so the canvas is not incorrectly marked clean; the affected hole is redrawn on the next pass.
- Fixed ESP32 animation timing so the next frame is scheduled from the render’s intended timing, including layout intervals.
- Fixed ESP32 schedule scene switches so the scheduled scene appears in the current refresh instead of requiring a second refresh.
- Fixed deep-sleeping battery ESP32 frames so wall-clock schedules fire when the frame wakes.
- Fixed an ESP32 render-task idle wait that could spin while a scroll layer had rows queued ahead.
- Fixed ESP32 no-PSRAM black/white partial updates for GDEW075Z08, reducing dirty boxes and improving DRAM headroom.
- Fixed ESP32 scene removal when `/state` storage is full.
- Fixed multiple ESP32 audio-player issues and reduced its memory footprint.
- Fixed locked ESP32 frames so they sleep on battery and wake correctly to hardware keys on supported boards.
- Fixed the Advance 7.0" scene-list flick and scrolled-list layer movement.
- Fixed USB-disk display reads after a board is gone so the state reads as asleep rather than stale.
- Fixed image decoding support for extended sequential JPEGs and run-length encoded BMPs.
- Fixed picture decoding from already-held frame data so it no longer incorrectly counts against the ESP32 render deadline.
- Fixed the Calculator sample so typed keyboard input works.
- Fixed browser preview rendering of `<img>` pictures inside desktop windows.
- Fixed the frame image loading spinner so it sits on the picture and stops correctly for cloud frames.
- Fixed the Linux Android frame sound build.
- Fixed runtime builds with GCC 14 and corrected ffmpeg argument handling when launching video playback.

### Maintenance
- Reworked the JSX/runtime rendering pipeline with a display list, retained app trees, memo/signal support, context/effects support, scroll layers, and more targeted damage tracking.
- Added extensive tests for sound, recording, browser preview transfers, ESP32 audio, ESP32 logging, display drivers, schedule handling, rounded corners, scroll layers, and sample scenes.
- Added documentation for audio, upload-to-frame, updated JSX/UI behavior, scene settings, scene switcher, USB-disk displays, video, and voice chat.
- Improved ESP32 thin-client logging and kept classic ESP32 Wi-Fi code in IRAM.
- Reduced ESP32 display-list flash usage and measured memory/rendering behavior across supported boards.
- Improved build and release CI coverage for Android, ESP32 memory scenarios, Pixie image decoding, browser preview recording, and visual regression tests.
- Updated backend/API contracts and mobile SDKs for battery forecasts, sound settings, microphone permissions, and reported frame sound capabilities.
- Added a database migration for storing reported frame sound information on self-hosted backends.

### FrameOS Cloud
- Linked cloud frames can use upload.frameos.net to send files from a phone to a frame.
- Public scenes announced in Discord’s `#new-scenes` now include the scene publisher.

## 2026.12.6 (2026-12-18)

### New features
- Experimental e-paper waveform settings are now available for supported e-paper panels, including Fastwave, Spectra 6 fast refresh, Pulse, and custom option text. These settings can be carried through provisioning, live frame settings, the self-hosted admin UI, and the mobile app contracts.
- ESP32 frames can update themselves from the frame’s Updates page, including frames that are not currently managed by a backend “plane”.
- The frame’s built-in screens are now system apps, including the scene switcher, scene settings, and status screen.
- Locking a frame now pauses the scene underneath the lock screen, so the locked screen can sleep instead of continuing to run the hidden scene.
- Code nodes have new JavaScript time helpers for formatting, parsing timestamps, and reading the current time.
- X4 Pro frames now show charging state for the battery, and the light follows brightness drags more directly.

### Bug fixes
- ESP32 frames that lose network connectivity should rejoin the network more reliably, and calendar scenes keep their events through the outage.
- ESP32 frames with an SD card can now render much larger calendar feeds; a 6 MB feed is covered by tests.
- Sideways Seeed reTerminal E1004 frames use less memory and render faster, avoiding restarts seen with large rotated canvases.
- Cached photos that are too large to fit in memory now keep the previous photo instead of changing to a broken or empty image.
- The Pixel art sample no longer allocates an unnecessary canvas on color e-paper, and its grid now grows to the largest size that fits.
- Scene names in the scene list keep their fitted size, fixing repeated re-fitting while scrolling on round panels.
- JavaScript/TypeScript scenes that run out of memory or are too large now fail more cleanly instead of taking down more of the runtime.
- ESP32 scene/state storage is more cautious when space is tight: it frees state room earlier, refuses unsafe writes when an index cannot be read, and avoids rewriting a broken index as the whole set.
- The ESP32 scene store no longer flickers while checking free heap space.
- X4 Pro Home button handling was tightened so Home only goes home.
- The self-hosted backend now preserves e-paper waveform and waveform option settings reported from the frame page, so the next deploy keeps the frame’s chosen setting.

### Maintenance
- ESP32 firmware received several size and memory optimizations, including C implementations for input, event rules, style/UI handling, and system screens.
- The graph/runtime path was simplified: built-in graph apps now run through the JavaScript graph interpreter, and legacy Nim app-loader/compiler code was removed.
- QuickJS/TypeScript support was updated with additional out-of-memory handling.
- Security-related dependency updates were applied for cross-spawn, css-what, glob, minimatch, node-forge, semver, and filelock.
- Release and CI reliability improved with Android build retries, iOS job reruns when GitHub cannot allocate a Mac, and expanded ESP32, waveform, storage, and layout bench tests.

### FrameOS Cloud
- Cloud-linked ESP32 frames can use cloud-hosted release firmware manifests/downloads for OTA update flows.
- Cloud-managed frame settings now include the new experimental e-paper waveform and waveform options.

## 2026.12.5 (2026-12-16)

### New features

- Added the **Mega weather** sample scene: a one-page weather dashboard for a single location.
- The **Fonts** sample now has a **Get** button on each font row, and font downloads are queued.
- The **Android frame app** now supports Android’s own display scaling, selectable layouts, the new Pocket reader layout, edge swipes, and self-updates.
- **XTEINK X4 Pro** support is improved with touch, Home key, light key/frontlight controls, and shared Pocket reader layout support.
- The **Android and iOS phone apps** can now add frames by link code, adopt an existing frame, or create a virtual frame.
- The **Android phone app** now includes frame pages with live updates, FrameOS updates, scenes, layouts, frame settings, schedules, button mappings, files, logs, metrics, photos, AI chat, settings, and Add scene.
- Frame settings now show a layout’s settings directly under the selected layout, and the on-frame number pad fits better.
- AI chat replies can now be reported from the web UI and the phone apps.

### Bug fixes

- The **ePub reader** downloads books from Standard Ebooks and Project Gutenberg again.
- The **ePub reader 2.0.3** keeps the library layout visible around the library, and removes it while a book is open.
- Android frames no longer reopen to a black screen after the app was closed.
- Thirteen picture sample scenes now keep their colors on color e-paper.
- The frame-side Scene store now asks for the newest store scene version that the frame’s current FrameOS can run, instead of trying a too-new version.
- ESP32 frames can reach HTTPS hosts that only speak **TLS 1.3**, including Garmin’s Personal API; the ESP32-S31 path is covered too.
- ESP32 certificate roots were extended so hosts using newer SSL.com chains, including Project Gutenberg, can be reached.
- XTEINK X4 Pro fixes include working touch detection, working Home/light keys, no slow first minute, and avoiding conflicts with the charger status line.

### Maintenance

- Added Android phone app release builds, Play bundle support, release signing checks, and broader emulator UI coverage.
- Added automated Android app screen tours against a test backend.
- Added tests for Mega weather, compatible Scene store installs, ESP32 TLS/session behavior, extra CA roots, XTEINK X4 Pro behavior, frontlight presets, and button-map migrations.
- Updated Android, iOS, scene guide, Scene store, button, mobile app, and Play listing documentation.
- Updated release and Docker publishing automation, benchmark tooling, and UX bench assets.

### FrameOS Cloud

- Cloud-linked frames using the Scene store are offered the newest scene version their installed FrameOS can run.
- The cloud flasher can show the Wi-Fi password and offers a time zone list.
- AI chat replies can be reported from the cloud web UI and phone apps.

## 2026.12.4 (2026-12-15)

### Before you update

**Chromium screenshots are going away.** The Chromium screenshot scene, which shows a picture of a web page, and the app behind it are no longer offered: not in the samples, the scene store, the editor's app list or the scene AI. A later release will remove the app.

- Scenes that already use it keep working in this release, and you can still edit them.
- There is no replacement in FrameOS. If you depend on one of these scenes, take the screenshot on another machine, put it at a web address, and show it with the **Image from URL** scene. How to set that up with a small server on your network, for any frame: https://github.com/FrameOS/frameos/blob/main/docs/web-page-on-a-frame.md

### New features
- ESP32 firmware now supports the Good Display ESP32-133C02 13.3" Spectra 6 board preset, including its dual-chip-select panel, SD card pins, and three hardware buttons.
- Android-based frames have a friendlier first start: they can offer sample scenes and cloud linking during setup.
- Android-based frames now rotate their settings UI with the picture orientation.
- The native Android app has been added, with sign-in support for both self-hosted and cloud accounts and web sign-in return via Android App Links.
- The iOS app now shows frame update information where frame owners can find it.

### Bug fixes
- ESP32 JavaScript scenes now stop runaway execution before exhausting the stack; this fixes layouts such as Agenda hitting “stack overflow” on embedded frames.
- ESP32 restarts are safer around e-paper refreshes: a restart waits for the refresh already running, but does not wait unnecessarily for a queued picture that will be dropped.
- ESP32 restarts no longer wait for a time sync they already have.
- The 13.3" Spectra 6 e-paper driver has a Good Display-specific refresh path, avoiding the wrong refresh sequence for that board.
- High-active buttons on the Good Display ESP32-133C02 are handled correctly for polling, pull resistors, sleep, and wake.
- Linux runtime animation rendering now uses the animation’s stated frame rate instead of guessing it.
- The native iOS app no longer crashes on the “Confirm it is you” re-authentication screen, and confirming in the browser keeps the correct app session.
- Scene/app pickers, scene AI, and MCP app listings no longer offer the retired Chromium Screenshot app for new scenes. Existing scenes that already use it can still load its source and keep working.
- When scene AI edits an existing scene, it is allowed to keep a retired app already present in that scene instead of removing it because it is no longer offered.

### Maintenance
- Sample scenes that were already single-app scenes were rewritten into the newer one-app scene format.
- The Chromium Screenshot sample was removed from the bundled sample catalog; documentation now points users toward showing web pages with a screenshot server and Image from URL.
- Cross builds now strip binaries with the target toolchain’s own `strip`, and release armhf builds are cross-compiled instead of depending on a 32-bit-capable runner.
- Android app CI was added, including shared contract tests, build/lint checks, and emulator tests on supported Android versions.
- Additional ESP32 host tests cover refresh queue behavior and the Good Display 13.3" panel sequence.
- Mobile app shared contracts and fixtures were expanded, including frame update data shared with iOS and Android.
- Release, npm, and pull request workflows received pinned action/tooling updates and reliability fixes.

### FrameOS Cloud
- Android app web sign-in through cloud.frameos.net now returns through a verified Android App Link.
- No other notable user-visible cloud changes in this release.

## 2026.12.3 (2026-12-14)

### New features

- JavaScript apps can now draw more of what built-in apps draw: canvas output, text, split layouts, images, QR codes, video stills, screenshots, and images passed between or kept by apps.
- One-app scenes are supported across the runtime, editor, templates, store downloads, browser previews, and ESP32 scene handling. In the scene editor, these scenes show a simpler settings form and a “Main app” picker.
- JSX apps can opt into a retained component tree with component state, including hooks such as `useState`.
- ESP32 frames get more power controls: the deep-sleep “sleep mark” overlay can be turned off, and supported boards can idle lower by slowing the S3 CPU while waiting, resting the radio on battery, and powering down the microphone chip.
- ESP32 setup and flashing are smoother: the setup page is simpler, starter scenes can be picked while adding a board, and the USB flasher can push a new scene set to a board that already has scenes, with progress shown.
- Store and sample scenes are now packaged with their app files alongside `scenes.json`, making one-app scenes and sample installs easier to preserve and update.
- The scene/store UI can show publisher names and badges, and store scene requirements now include video when a scene declares it.
- Self-hosted backends can deploy adopted Android frames through the frame’s admin API instead of requiring shell/SSH access.

### Bug fixes

- SD card slideshows in random order now show every image once per round, and keep that order across deep sleep.
- ESP32 long-press timing is now consistent whether the press comes from the frame, HTTP, cloud commands, the console, or a Bluetooth mouse.
- ESP32-S3 restarts now wait for data-cache preload work to finish before ESP-IDF disables the cache.
- The scene page’s open preview now follows your edits live instead of continuing to run an older copy.
- Adopted Android frames no longer try to deploy over SSH, and deploys avoid pushing an old rotation back to a frame that has since been turned.
- On Windows-style desktops, opening a built-in scene over another scene keeps it inside the intended window.
- ESP32 scene-store scanning now remembers scenes even when they came from no store listing.
- Scene permission checks now detect apps that request direct frame file access through `storage: "files"`.
- Typed scene settings are saved as JSON numbers and booleans instead of stringifying values that should remain typed.

### Maintenance

- ESP32 firmware size was reduced by moving repeated e-paper driver send sequences into shared tables, refreshing link order, and removing XML parsing from the ESP32 runtime image.
- ESP32 app startup is a little faster because QuickJS garbage collection no longer runs in the middle of app compilation.
- ESP32 settings handling was consolidated into one generated settings table, with broader tests for defaults, console settings, cloud/backend pushes, and device reports.
- The Linux runtime’s local stores are more compact, and metrics now report what those stores contain to make long-running frames easier to diagnose.
- Repository samples, scene-app fixtures, runtime API docs, JSX docs, scene-store docs, and idle-power notes were expanded.
- CI, release, cross-toolchain, benchmark, and end-to-end deploy test infrastructure was refreshed.

### FrameOS Cloud

- Saved scenes now show as saved immediately after saving, without needing a page reload.
- When adding or flashing an ESP32 from the cloud, you can pick starter scenes and see USB scene-push progress.
- Cloud store pages can show publisher pages, names, and badges.

## 2026.12.2 (2026-12-06)

### New features

- ESP32-S3 frames can now act as a USB disk for displays that read images from a USB stick. This adds generic `usb.disk` support plus Samsung EM32DX USB presets, with settings for the folder, filename pattern, replug delay, image size, and display inks.
- Samsung EM32DX can now be used in three FrameOS modes: over the network, as a USB-disk display rendered on the ESP32, or as a USB-disk thin client rendered by the backend.
- Self-hosted virtual frames can now drive Samsung EMDX network e-paper displays. The backend renders the scene, dithers it to the display’s Spectra 6 inks, serves it to the display, retries while the display is asleep, and records battery metrics.
- The Gallery app category list now includes “Claude Monet 5.5” and “Noble Beasts”.
- The frame admin UI adds USB-disk display options for supported ESP32-S3 setups.

### Bug fixes

- reTerminal Sticky auto-rotation is corrected: portrait mode is no longer upside down.
- Samsung EM32DX handling now uses the display’s portrait glass size, with landscape handled by rotation, improving fit and orientation.
- Spectra 6 / EMDX-style renders now pass the display’s ink information through server-side rendering, so color fitting and previews better match the real panel.
- USB-disk image transfer is more robust: large pictures can be sent in chunks, and refused transfers now report a reason.
- USB scene uploads larger than 512 KB are now handled as a single compressed upload instead of failing because of the size limit.
- Samsung EMDX displays without Wake-on-LAN are retried while they wake up, and their battery state is read when available.
- Device enrollment pages now explain when a code is wrong or expired instead of showing only an error code.
- Admin actions that require a fresh sign-in now resume correctly after `/login/reauth`.

### Maintenance

- Added USB-disk firmware components, documentation, and host tests for the ESP32 display stack.
- Added backend tests for USB-disk rendering, virtual Samsung EMDX displays, Samsung MDC communication, and ESP32 cloud/settings contracts.
- Pinned the new ESP32-S3 TinyUSB dependency used by USB-disk mode.
- Updated generated driver bindings so display drivers can report battery state.

### FrameOS Cloud

- Cloud rendering now treats Spectra 6 / EMDX-style displays as Spectra 6 panels, improving cloud-rendered colors.
- Cloud-flashed USB-disk / Samsung EM32DX presets can use the new device-side USB-disk support when the frame firmware is updated.

## 2026.12.1 (2026-12-05)

### New features

- Added ESP32 firmware and admin UI support for the **Waveshare ESP32-S3-RLCD-4.2**:
  - 4.2" 400×300 black-and-white reflective LCD support.
  - On-device rendering on ESP32-S3 with 16 MB flash / 8 MB PSRAM.
  - BOOT and KEY button mapping, including voice chat on BOOT long-press.
  - Battery sensing and microSD asset storage preset wiring.
- Added support for newer **Seeed reTerminal Sticky** boards whose 3.97" e-paper glass uses an **SSD2677** controller. The firmware probes the panel and uses the right driver automatically.
- The frame runtime now treats reflective LCD panels as both **fast** and **paper-like**, so apps see the correct `app.frame.fast`, `paper`, and `color` values on the RLCD board.
- The admin UI device lists now include the RLCD panel and the SSD2677 3.97" panel option for ESP32 setups.

### Bug fixes

- Voice chat controls now appear for more microphone-equipped ESP32 presets, including the **Waveshare ESP32-S3-Touch-AMOLED-1.75**. The web UI and iOS app microphone detection lists are now checked against the backend presets.
- Android frame APK signing is more tolerant of newer Android build tools, avoiding a release failure caused by changed certificate output formatting.

### Maintenance

- Added firmware and backend tests for the new RLCD/ST7305 display support.
- Added firmware and backend tests for the reTerminal Sticky SSD2677 panel path.
- Added tests to keep microphone-capable hardware presets in sync across the backend, web UI, and iOS app.
- Updated ESP32, button, real-time rendering, and voice chat documentation.

### FrameOS Cloud

- The hosted ESP32 browser flasher now includes the Waveshare ESP32-S3-RLCD-4.2 preset.
- Cloud voice chat controls now recognize the same microphone-capable presets as the backend.

## 2026.12.0 (2026-12-04)

### Before you update

**Compiled scenes are gone.** FrameOS 2026.12.0 is the first release without compiled (Nim) scenes and without per-frame source builds: every deploy installs the released binary, and every scene runs in the interpreter. They were deprecated since 2026.9 and every release since has said so.

- A scene that still carries Nim (a Nim code node, an app with only `app.nim`, a `source` node) keeps working as far as the interpreter can take it: the rest of the scene renders, and the Nim parts log that they need converting. Open the frame and press **Convert all** in the Scenes panel (or **Convert scene** on one scene), check the result and save. The converter is FrameOS Cloud's, free to use without an account: https://scenes.frameos.net/nim-converter takes a `scene.json` too.
- Frames set to "Build from source" are deployed with the release binary from now on.
- A frame on an OS no release is built for (Debian / Raspberry Pi OS bullseye) can no longer get a full deploy: upgrade it to bookworm or newer. Scene and settings deploys still reach it.

### New features

- Scenes now run through the interpreted runtime instead of compiled scene binaries. Updating should make deploys simpler and removes the old “compiled scene” path; existing Nim/compiled scenes are flagged for conversion rather than run directly.
- Touch scrolling feels smoother: flicked boxes glide and ease to a stop, and the scene switcher keeps its frames while scrolling.
- The “Archive films” sample now behaves like a film player instead of a next-button slideshow.
- Added a Samsung EMDX display driver that sends each rendered picture to the display over the network.
- Added an Android frame host app, including Android display/touch support and release APK/App Bundle builds.
- Added ESP32 support for classic no-PSRAM boards as thin clients, plus partial refresh support for the GDEW075Z08 black/white panel.
- Added support for the Espressif ESP-Mosaico / ESP32-S31, including accelerometer, microphone, and speaker support.
- Added XTEINK X4 Pro support as a standalone frame, including panel batch detection, touch, battery gauge, frontlight, and TF-card access over a 1-bit SD bus.
- ESP32 frames can now wake from deep sleep by touching the E1003 glass.
- ESP32 frames now gather button/key presses before rendering on slow e-paper panels.
- Self-hosted backends can set an ESP32 frame’s time zone without wiping a time zone configured on the device console.
- Self-hosted backends can use a CA bundle from `FRAMEOS_CA_FILE` for TLS connections.

### Bug fixes

- Fixed a rendering issue where solid-fill edge pixels could be stored differently from kept fills.
- Fixed the panel schedule “Enable schedule” switch being ignored.
- Fixed frame sync so a disabled schedule, and disabled schedule entries, stay disabled when pushed back to a frame.
- Fixed ESP32 font handling so the fonts folder on flash is only requested again after it changes.
- Fixed ESP32 no-PSRAM boards so they still check in between picture pulls.
- Fixed ESP32 panic wake logging so the wake line says where the firmware stopped.
- Fixed an ESP32 time-zone settings case where an unset backend time zone could clear a console-provisioned zone.
- Fixed TLS session handling around resumption after a refused connection.
- SD-card image handling now runs filesystem checks for FAT partitions.

### Maintenance

- Removed the compiled-scene generator, compiled scene fixtures, and related source-build plumbing now that scenes run in the interpreter.
- ESP32 firmware builds now cover more platforms in CI, including classic ESP32, ESP32-C3, ESP32-S3 32 MB layouts, and ESP32-S31.
- ESP32 firmware size and speed work landed, including QuickJS hot-function placement, link-order updates, veneer-call work, and smaller shared tables.
- Release builds now include Android frame artifacts suitable for Google Play distribution.
- Refreshed Raspberry Pi Buildroot base image manifests and cross-toolchain image digests.
- Added scroll benchmarking for fast panels and expanded frame bench coverage for remote USB/network-connected boards.
- Synced updated time-zone data.
- Updated hardware, ESP32 image-size, Android frame, scene, touch, and UI documentation.

### FrameOS Cloud

- The hosted cloud flasher has live support for the new ESP32 targets added in this release.
- Scene store pages now have clearer titles and indexing data, making shared scenes easier to find.

## 2026.11.17 (2026-11-30)

### New features

- ESP32 frames can now hold up to 256 scenes, and the on-frame scene list only builds the entries near the screen so large scene sets stay usable.
- New motion support for ESP32 boards with accelerometers: scenes can react to tilt, flick, shake and orientation, with new samples such as Sand, Marble maze and Spirit level.
- Sticky frames can auto-rotate their picture upright, and holding UP + DOWN together now locks the screen for one-handed use.
- ESP32 frames now support Bluetooth LE keyboards and mice, with pairing available from the frame page.
- Scenes can now play simple tones with `frameos.tone()`. Reminders and To-do due times can wake the frame and make a sound.
- The ePub reader is now a fuller book reader with bookmarks, highlights, notes, reading stats, exports and free-book support. A new Book highlights sample shows ePub highlights as full-screen quotes.
- Added new sample scenes, including Writing, Garmin health/running dashboards, Stocks, Transit departures, NASA picture of the day, On this day, Todoist, Notion, Google Tasks, Strava, Medication reminder, Life counter, daily Nonogram and Emergency card.
- Edge swipes are easier to trigger: they can use the scene’s edge setting or a quick swipe within about one fifth of the screen. Swiping down from the top now opens the frame settings page.
- Frame settings on the frame are now split into section pages, with a “Current scene” row at the top.
- Raspberry Pi OS setup hotspots can now open the setup page automatically on a phone after joining Wi‑Fi.
- A frame with no HTTP access key now creates one itself, so the control QR code link works on fresh installs.
- Linux/Raspberry Pi frames now pick up USB keyboards and mice plugged in after the runtime has already started.
- The Windows 98 layout sample can open Start from the keyboard.
- The store now has a Video shelf, and video scenes have been moved out of Photos and Art & galleries.
- The Terminal app now reports the FrameOS version and frame/about information.
- The admin UI’s frame settings pages now include “Jump to” links at the top for faster navigation.
- The Assets panel now has upload icons on the root folder, uses fill-and-crop by default, and offers “Install as scene” beside asset preview/play controls.
- Split-screen-linked scenes stay visible in the scene list and are marked as linked.
- Firmware update flows now show what version will be installed, and FrameOS can require intermediate upgrade stops when an update must not skip a release.
- Self-hosted backends now track which FrameOS releases have run on the database, so required backend upgrade stops can be enforced safely.

### Bug fixes

- AI-added scenes are now added to the frame’s scene set instead of replacing the frame’s existing scenes.
- ESP32 scene pulls are now repeatable: if a frame asks again from the same base, it receives the same patch instead of a larger unexpected payload.
- ESP32 frames now log a clear message when a scene set is larger than that firmware can hold, including how many scenes to remove or which version adds more capacity.
- Cloud-linked ESP32 frames now preserve the held voice button/key event that woke the frame, so voice input is not lost on wake.
- ESP32 deep-sleep wake is much faster, Wi‑Fi reconnect is faster, and the Sticky’s TF card mounts again after wake.
- E1004 cloud uploads avoid the SD-card command delay, avoid an enrollment boot loop, and wait correctly for slow frames during uploads.
- Mouse movement over scaled UIs now keeps the expected speed.
- Windowed desktop scenes now draw the selection rectangle under windows, and a lost press no longer leaves the UI stuck as pressed.
- Relayed keys and buttons now find the UI even when handled in a fresh process.
- Scene previews sent to an ESP32 now patch into the saved scene list without dropping the other scenes.
- Scenes shown by split layouts are kept in the scene list instead of disappearing.
- Renamed asset uploads no longer create duplicate rows in the Assets panel.
- `frameos.pixels` now preserves the margin for short grids.
- Weather year, Sun and moon, and World clock sample checks no longer require live network data during repository validation.

### Maintenance

- Added tests for ESP32 motion events, Bluetooth HID reports, tones, voice-hold handling, scene-store limits, upgrade stops, screen locking, setup hotspot behavior and server-rendered tones.
- Added documentation for accelerometer events, tones, book highlights, upgrade stops, ESP32 memory/image size and the larger scene store.
- Release publishing now includes the required upgrade-stop table with release assets.
- ESP32 firmware size reporting and documentation were updated for the 256-scene image.
- The renderer/runtime now uses 64-bit cache keys for scene caching.
- Build, CI and visual test snapshots were updated for the new settings pages, assets panel and generated contracts.

### FrameOS Cloud

- The cloud flasher now follows required intermediate upgrade stops and shows what version an update will install.
- Cloud

## 2026.11.16 (2026-11-28)

### New features

- Automatic render scaling now applies consistently across scenes, built-in pages, previews, and server-rendered ESP32/thin-client frames. Dense and large panels should show more readable UIs, and the frame page now accepts render scales from 0.25× to 4×.
- Many bundled sample scenes were updated to fit more panels, including small, round, 1-bit e-paper, Spectra/color e-paper, and wide landscape displays. Games and several apps also gained better button-key navigation and Back behavior.
- Retro desktop layouts, including Windows 98, BeOS, Classic Mac, and OS/2 Warp, now support selecting icons with a rectangle and dragging them.
- Board buttons now follow a shared standard across supported boards: short presses go to the scene, holds perform frame actions, directional roles follow rotation, and boards without a Back key can use a two-key Back shortcut.
- New ESP32 board/panel support:
  - Elecrow CrowPanel 2.01" watch
  - Elecrow CrowPanel 1.46" rotary
  - Elecrow CrowPanel Advance 7.0"
  - Elecrow CrowPanel Advance 2.8"
  - Elecrow CrowPanel 4.2" black-and-white e-paper
  - Improved Elecrow CrowPanel 5.79" black-and-white e-paper support
- Supported ESP32 LCD/AMOLED boards can now report and control display brightness, including idle dimming on supported glass. Brightness is available on the frame page and in Power settings.
- The frame page now includes an About card with host, chip/board/display, memory, storage, uptime, network, and plane details where available.
- Flashing flow improvements include clearer messaging when the embedded-device setup goes through the browser web flasher, and better default layout selection for newly flashed touch boards.

### Bug fixes

- A dark screen now wakes cleanly from a key, touch, or edge swipe without also sending that first input into the scene or opening a panel.
- Text rendering is more reliable: fitted text keeps words whole, oversized words shrink instead of overflowing, centered/right-aligned truncation no longer disappears, and text stays inside round panels.
- Layout and image rendering fixes include better color fitting, correct SVG `viewBox` placement when resized, pixel apps covering scaled panels again, and Gallery showing photos on the reTerminal E1004.
- Scene list and built-in UI pages were tightened up on landscape, round, and reTerminal Sticky layouts, including whole-row opening, centered round-panel columns, better key paging, and landscape Sticky home/list layout fixes.
- Scene settings behaves better on desktop layouts: the code button keeps settings open as a desktop window, while it still leaves the full frame page.
- A scene that fails to build or start now shows its error on the device canvas and no longer steals the frame’s keys or swipes.
- ESP32 scene switching is more robust when memory is tight: if loading the next scene cannot reserve room, the old scene is dropped first.
- ESP32 animations and fast-panel rendering received fixes, including correct requested animation periods, reused recent battery readings, and faster AMOLED updates.
- Drawing on e-paper while moving a finger now keeps all points instead of dropping strokes.
- Raspberry Pi frames avoid a crash after a backend pushes scenes a second time, and requested restarts now wait until the request has been answered.
- The Sudoku sample now draws on ESP32 boards by avoiding recursive solution counting.
- The self-hosted backend avoids a race when returning frame state while a background refresh is starting.
- Cloud-linked frames now end the management session cleanly if they are unlinked during the handshake.

### Maintenance

- ESP32 firmware size was reduced by about 5 KB without dropping features.
- A new UX bench exercises samples across panel sizes, keys, taps, swipes, scroll boxes, and built-in pages; many bundled scenes were adjusted based on those checks.
- Button maps, event contracts, render-scale fixtures, and related docs were regenerated and expanded so firmware, the web admin UI, and Pi/runtime behavior stay in sync.

## 2026.11.15 (2026-11-26)

### New features
- Pi/Linux frames can now play video in scenes, including new video samples and the `frameos.video` JavaScript API. On Raspberry Pi, videos can use the VideoCore decoder and display planes for smoother playback.
- New sample scenes were added across video, weather, clocks, calendars, Spotify remote control, Hacker News, daily story/tarot/word/news/weather, and more.
- Scenes can request a **Full screen** layout, and scene configuration can now expose a background color field.
- Round-screen frames get better support in built-in scenes, samples, and the Scene store.
- The Fonts scene can browse a catalog of 205 font families fetched from the frame itself, without requiring new firmware.
- The Browser scene now has a slimmer text-browser mode, making large pages such as GitHub and Hacker News practical on small ESP32 frames.
- The Files scene adds reload support, clearer TF-card read errors, and a way for scenes to open files from the frame.
- The Code editor can open folders from the frame’s files and edit text files directly.
- Voice chat now shows progress while it is working, including transcription, tool use, and “still working” states.
- New hardware presets were added for Guition ESP32-4848S040, Sunton ESP32-8048S070, and Waveshare ESP32-S3-Touch-AMOLED-1.75 round AMOLED boards.
- ESP32 setup now shows the hotspot QR code in the runtime font, and touch frames no longer have to wait for Wi‑Fi before booting.
- ESP32 sleep/wake behavior is more visible and configurable: sleeping frames show that they are asleep, wake to a tap with a spinner, and the frame page can set how long a tap keeps the frame awake.
- reTerminal Sticky frames gain battery power-latch support, Action/AI key mappings, and triple-press shortcuts.
- Raspberry Pi frames now apply the CPU speed setting through the Linux CPU governor.
- The frame admin UI can update installed scenes one at a time or all at once, shows more useful Scene store previews, and keeps add-scene drawers easier to browse with Latest, Read more, and Starred sections.
- The flasher can install selected scene categories with pictures and real scene names, choose a layout with a preview image, and push large scene sets in batches.
- Frame linking now has a unified Connect flow with a QR code for FrameOS Cloud and self-hosted backends.
- Frames can type service/API keys directly on the frame itself when a scene needs them.

### Bug fixes
- Video playback is smoother: fixes include fewer dropped frames, no once-per-second stutter on display planes, real-time playback for rotated phone videos, and clearer fallback logging.
- ESP32 touch and button response is faster: taps are handled from the touch task, LCD presses show immediately, and e-paper presses start inking sooner.
- ESP32 rendering is less likely to stall during taps, scene switches, deployments, and schedule pushes.
- ESP32 memory use was reduced in several places, fixing low-memory discards on E1004 frames and the E1002 metrics-ring memory issue.
- ESP32 first-run Wi‑Fi scanning from the frame page no longer restarts the board.
- ESP32 Scene store update badges no longer appear falsely when a scene’s version is stored in a different origin field.
- E-paper frames now flash based on actual tile wear, avoid grey pictures after unplug/wake, and log each update kind and wear state.
- reTerminal E1003 glass no longer wakes the frame immediately after it goes to sleep.
- The Sketchbook scene avoids out-of-memory failures from round joins and large strokes.
- The Form showcase scrolls again.
- The Browser scene can open larger pages on 8 MB ESP32 boards.
- JavaScript `fetch` handling is stricter: string bodies are treated correctly, and oversized response bodies reject instead of overrunning memory.
- The palette pack no longer hangs in the two-core test case.
- A tap on the voice chat answer can dismiss it again.
- Pi frames no longer hit a

## 2026.11.14 (2026-11-22)

### New features

- Added a **Browser** sample scene that renders web pages on the frame, starting with Hacker News.
- Added a **PDF viewer** scene for PDFs stored on the frame’s card.
- Added **on-screen keyboard** support on the frame, either under the whole layout or as a desktop window.
- Added new **reTerminal** and **reTerminal Sticky** layout templates, with key actions shown beside the layout.
- Added a **Fonts** sample scene and improved ESP32 font handling so fonts, including colour emoji, can be read directly from the SD card.
- Added emoji support in JSX and SVG text across hosts.
- Improved the **Files** workflow: file upload/download is now available in the browser preview, and the frame workspace’s “Assets” panel is now labelled **Files** / “Upload & download”.
- Photos and file uploads in the admin UI can now resize images in the browser before upload.
- The Scene Store on the frame has a refreshed layout with category sections, consistent tile sizes, back navigation, and remembers where you were.
- Solitaire now has a Windows-style win cascade animation.
- ESP32 colour e-paper panels now render into RGB565 canvases, reducing memory use on colour displays.
- Home Assistant add-on users can use virtual frame and share links through the add-on’s frames port.

### Bug fixes

- Switching to an e-paper scene now uses a partial update instead of a full flash where supported.
- reTerminal Sticky panels respond faster to taps, with startup time reduced by avoiding a battery read before opening the panel.
- On reTerminal E-series boards, SD card reads such as font loading no longer have to wait for an entire long e-paper refresh when the panel and card share the SPI bus.
- ESP32 colour panels only pack the display picture into the canvas where memory requires it, avoiding unnecessary render waits while the display is refreshing.
- Frame buttons and keyboards now behave more consistently: Tab walks through UI controls, Enter presses, and Escape backs out; the reTerminal green key is primary and menu acts as Escape.
- The Code editor no longer scrolls the file while typing.
- Desktop scenes behave more predictably: closing a window no longer opens another one, one-scene mode follows the same rules, and scene lists scroll by category.
- Program/category pickers on desktop layouts stay open after selecting a program, and store covers no longer disappear while scrolling.
- A semibold label no longer turns regular after several taps.
- Text borders and some rasterized edges are more stable and memory-efficient, reducing rendering glitches on small devices.
- ESP32 scene updates are safer: a one-scene change now waits for a backend scene set to finish writing before applying.
- Saving a scene from the frame’s own Code editor now preserves the app’s test files that were omitted from the copy sent to the frame.

### Maintenance

- Reduced ESP32 firmware size by removing unused dependency payload and by reading fonts from SD card instead of bundling more font data into flash.
- Reduced runtime memory use: loaded scenes keep less compiled app source and metadata, text/layout memo storage is smaller, and glyph cache budgets now adapt to the board.
- Improved ESP32 rendering throughput with dual-core colour e-paper dithering/packing and more efficient gradient rendering.
- Updated backend dependencies and frontend tooling, including TypeScript tooling and formatting.
- Added and expanded tests for ESP32 bus sharing, scene storage, file transfer preview, keyboard navigation, PDF viewer, Browser scene, Solitaire, glyph cache budgets, and rendering benchmarks.
- Updated documentation for ESP32 fonts, memory limits, image sizing, JSX UI, scene layouts, scene store, and scene switcher behavior.

### FrameOS Cloud

- No user-visible cloud changes in this release.

## 2026.11.13 (2026-11-20)

### New features
- Text rendering now uses a compact glyph-mask cache and an indexed built-in Ubuntu font, reducing repeated font work during UI renders on frames.
- The sample **Books** scene is now presented as **ePub reader**, making its purpose clearer in the scene store and sample library.
- Button actions can now select a scene together with that scene’s settings, so a button can jump straight to a configured scene variant.
- The scene store and layout lists now describe their shelves more clearly, with layout categories renamed to **Multi app layouts** and **Single app layouts**.

### Bug fixes
- Fixed a JSX rendering lifetime bug that could crash ESP32 frames, especially in desktop layouts with interactive scenes.
- Desktop layouts now avoid unnecessary work for hidden or covered windows: covered windows draw nothing, unchanged pictures leave the surrounding chrome alone, and background windows are throttled when only a few scenes can run at once.
- Frames with very low memory now clean up parked layouts and old windows more reliably when switching layouts or scenes.
- ESP32 frames now check for OTA updates daily as intended, instead of about every 8 minutes.
- Fixed an ESP32 touch LCD update path that could reboot repeatedly instead of running the early updater.
- ESP32 render logs now name the scene being rendered, and releasing an old picture during a push is no longer treated as a failed push.
- Scene preview now stops cleanly and reports the problem when simulated memory runs out.
- The browser playground no longer reuses a cached WASM runtime JavaScript file from another FrameOS release.

### Maintenance
- Added a scored, versioned Frame Bench suite covering base rendering, UI, raster, image, animation, and CPU benchmarks across boards.
- Improved benchmark reliability around scene switching, OTA-triggered reboots, stale ports, frame-rate regressions, renamed scenes, and noisy console output.
- Expanded tests for glyph caching, indexed fonts, scene layouts, single-scene hosting, the scene store, Books/ePub reader, button mappings, and backend behavior.
- Reworked iOS CI so shared-contract tests, app builds, and simulator UI tests run in separate jobs for faster and more reliable checks.
- Updated documentation for JSX UI, events, scene layouts, scene store categories, icons, ESP32 image size, and ESP32 memory behavior.

### FrameOS Cloud
- No user-visible cloud changes in this release.

## 2026.11.12 (2026-11-19)

### New features
- Added many new sample scenes: 13 board/card/puzzle games, 8 retro arcade scenes, 6 tool scenes, plus Home Assistant and Homey remote samples.
- Scene Store browsing is reorganized around **Scenes** and **Layouts**, with clearer topic/needs labels such as keyboard, mouse, buttons, and file access.
- Layouts can now be tried from the frame’s on-screen store panel and, when installed, are applied around the frame’s existing scenes instead of being shown as a standalone scene.
- JavaScript apps can now read HTTP response headers, write text files, use `btoa`/`atob`, `TextEncoder`, and `TextDecoder`, and clean up empty folders when deleting assets.
- JavaScript apps now run in their scene’s context, so apps in the same scene can share runtime state more naturally.
- The scene code editor is now a real scrolling, syntax-colored editor that stays responsive with larger files.
- Live preview uses the backend proxy first for scene HTTP requests, making browser previews behave more like the actual frame for APIs that block browser CORS.
- ESP32 scene storage now has many more slots on 2026.11.12 firmware, allowing larger scene updates to be sent as smaller patches instead of full scene lists.
- ESP32 firmware can store scene updates much faster and supports larger scene sets within the available `/state` partition.
- The admin UI adds frame actions directly in the scenes row and new battery wake/sleep settings.
- The frame-wide background color and refresh interval settings were removed; refresh timing now comes from the scene/render state itself.

### Bug fixes
- Fixed gradients rendering over pages without a mask.
- Fixed an animation/rendering case where a frame could render without the scene list.
- Fixed large map-style scenes drawing on the 13.3" E1004 panel; oversized HTTP bodies now fail cleanly instead of aborting firmware.
- Fixed deep-sleep timing on ESP32 so a one-day interval stays one day, along with related zero-interval/check-in issues.
- Fixed charging on the reTerminal Sticky so its charger is allowed to charge.
- Fixed large ESP32 scene sets sent through cloud/backends by splitting them into parts when they exceed the 512 KiB message cap.
- Fixed scene state writes on ESP32 so scenes without state do not consume flash space, and state is written more efficiently.
- Fixed live preview refusals so blocked LAN/host requests explain what was refused instead of appearing as a generic 403.
- Fixed virtual frames so their web page refreshes based on the scene’s requested next render time, falling back to one minute when the scene does not specify one.
- Fixed the “Webcam RSTP” sample naming/URL typo to “Webcam (RTSP)”.
- Fixed Bird field journal so it renders one plate at a time and works on 8 MB ESP32 boards.
- Fixed store-panel layout previews so trying a layout does not switch away from the currently shown scene.

### Maintenance
- Reduced ESP32 firmware size substantially through image layout, link-order, string folding, and console changes.
- Added ESP32 tests for scene storage, scene metadata extraction, HTTP chunking, SPIFFS garbage collection, animation, and firmware size/layout behavior.
- Added backend tests for ESP32 scene patch slot compatibility across firmware versions.
- Added migrations for self-hosted backends to drop the obsolete frame refresh interval and background color fields.
- Updated documentation for JavaScript apps, live previews, ESP32 memory/image size, scene layouts, the scene store, server rendering, and LAN access.
- Updated visual/e2e snapshots for the revised frame admin, workspace, battery, settings, and store screens.

### FrameOS Cloud
- Linked ESP32 frames can receive larger scene sets in chunks instead of failing at the 512 KiB message limit.
- Cloud-linked frame workspaces now show the same improved battery wake/sleep controls and clearer saved-key prompts.
- Cloud Store browsing uses the new Scenes/Layouts organization and clearer scene capability labels.

## 2026.11.11 (2026-11-17)

### New features

- Added a **Books** sample scene: an EPUB reader for books stored on the frame’s card, including embedded pictures.
- Added a **Code editor** sample scene: edit a scene’s code directly on the frame screen, ask the connected control plane for AI help, and save the result back to the frame without widening scene permissions.
- Added new desktop-style sample layouts: **OS/2 Warp** and **Omarchy**.
- Added JavaScript clock apps to replace the retired native `data/clock` app, including a `std/times`-style port for existing scenes and a chrono-format clock for new ones.
- The **Files** scene and the admin UI **Assets** panel can now show multiple storage locations, including an ESP32’s TF card and internal storage.
- Scene live preview can now reach the same LAN services the real frame would be allowed to reach, while still blocking backend-local and link-local addresses.
- Live preview and playground input behave more like the real frame: the frame clipboard is shared with the computer, keyboard input is captured for the frame, and links open as a QR code on a frame or a browser tab in preview.
- JSX text fields now support selection, handles, and Cut / Copy / Paste by touch, mouse, and keyboard.
- Store scene tiles now show when a scene is already installed on one of your frames.
- The iOS app now offers **Add server** and **Add cloud** from the Frames tab account menu.

### Bug fixes

- Fixed 1-bit dithering/packing after the first byte of a row, which could cause incorrect pixels on monochrome displays.
- Fixed ESP32 asset listings for unmounted TF cards: an unmounted card is no longer cached as “empty”, so files reappear immediately after reinserting the card.
- Fixed OTA downgrade and restart tasks for ESP32 frames.
- Fixed E1004 behavior so it runs one scene at a time.
- Fixed JSX flex sizing so flex items keep their content’s minimum size, matching CSS `min-width/min-height: auto`.
- Fixed terminal text sizing so terminal letters use desktop text size instead of being scaled up with the frame.
- Fixed desktop layouts so windows keep their positions when render scale changes.
- Fixed Pi mouse cursor rendering so the cursor is drawn directly on the framebuffer overlay instead of becoming part of the frame image.
- Improved Omarchy keyboard handling: the Super key can be sent as Super or Ctrl.
- Fixed scene duplication/install behavior for scenes whose app names match scene IDs.

### Maintenance

- Reduced ESP32 firmware size through app/runtime changes, the clock app retirement, JavaScript program apps, and QuickJS size optimizations.
- Moved several small built-in apps to run as JavaScript program apps instead of native firmware registry entries.
- Added migrations and compatibility handling for retired native apps, including the old clock app.
- Expanded tests for the code editor, books scene, storage handling, preview proxying, cursor rendering, JSX input events, layouts, and ESP32 storage behavior.
- Improved CI asset caching so compiled assets are keyed from the git index instead of slower glob hashing.
- Updated documentation for the code editor, JSX UI, LAN access, realtime rendering, scene layouts, scene settings, terminal behavior, and ESP32 image size.

### FrameOS Cloud

- Cloud-managed frames can use the new on-frame Code editor workflow.
- Cloud asset access now supports separate ESP32 storage locations such as TF card and internal storage.
- Cloud live preview follows the same LAN-access behavior as the frame where allowed.

## 2026.11.10 (2026-11-17)

### New features
- Added new desktop/layout options: Classic Mac, NeXTSTEP, Commander, Teletext, and E-reader, with desktop layouts now separated from full-screen layouts in layout pickers and the Frame page.
- Desktop scene lists are easier to use: long lists scroll, scenes are grouped by category, scene icons are shown, and the NeXTSTEP-style Dock tracks scenes that have run.
- Scenes can now define their own icon, category, and desktop window size, so the scene switcher, desktop layouts, store listings, and admin UI can show clearer scene lists.
- JavaScript scenes can now use more browser-like async features on Raspberry Pi and ESP32 runtimes, including `fetch` with `AbortSignal`, timers, `<img src>`, and async `init()`.
- Touch and preview input now support two-finger pinch gestures for scenes, enabling zoom-style interactions on e-paper and board previews.
- Pixel Toys and Color Cycling gained an on-frame footer with Previous/Next controls, the current scene name, frame rate, and a Hide option; they can also advance with a tap or key.
- The Files sample replaces the old Asset browser, adds a desktop-style look, list view, and New folder support.
- The bundled samples now more closely match the Scene Store, with many additional ready-to-run scenes and layout demos included in the repo.
- The scene switcher now has a gear button in its header that opens the Frame page.
- The Frame page and preview UI now show layout settings beside the layout selector, group layouts by category, and open layout-specific fields in a dialog.
- ESP32 firmware can fetch large backend scene sets in smaller pieces and store each scene separately, improving support for large scene sets on 8 MB boards.
- ESP32 color e-paper boards can pack the panel image into the scene canvas instead of keeping a separate panel buffer, freeing memory on boards such as the reTerminal E1004.

### Bug fixes
- Rendering on several e-paper paths is faster and less likely to stall: automatic fit, dithering/packing, gradients, gray canvases, palette packing, and bilinear zoom/pan paths were optimized.
- Slideshow with motion now decodes each photo once at the size it needs, and repeated renders or desktop repaints no longer advance to the next photo unexpectedly.
- Local image error frames on memory-limited devices are now small standalone images instead of large full-canvas allocations that could abort a render or be cached as the photo.
- Windowed scenes render more reliably: dragged windows keep their picture, SVG scenes draw at the window size, new windows try to open where there is room, and memory checks happen before allocating a window image.
- A frame-level layout that no longer applies to the current scene now stands down correctly so the scene’s own layout can be used.
- Server-rendered color e-paper frames are no longer told to refresh sooner than the panel can reasonably refresh.
- ESP32 scene syncing is more robust: large scene sets fit again on 8 MB boards, oversized patches fall back to a full scene list, scene sets are not applied while a store-first write is in progress, and flash-cached scenes are replaced correctly when a new set arrives.
- ESP32 memory handling was hardened to avoid out-of-memory aborts during scene loading, degradation, whole-set loads, and windowed desktop rendering.
- ESP32 backend communication is less disruptive: backend round trips move off the render path where appropriate, only one scene fetch runs at a time, ETags are reused correctly, and short connection timeouts avoid long render stalls.
- ESP32 OTA checks that find no update no longer skip a render.
- ESP32 long renders now yield to the idle task to avoid task watchdog resets.
- ESP32 image pushes that are superseded by a newer picture now report that clearly instead of a generic HTTP 0 failure.
- Pico firmware keeps the USB console alive through panel refreshes and holds panel commands until the refresh pass is ready.
- The self-hosted backend no longer reports a server error when a client disconnects mid-upload.

### Maintenance
- Added hardware benchmarking tools under `tools/frame-bench` for running render and firmware performance checks across attached frames.
- Added and expanded tests for ESP32 scene storage, HTTP body reading, scene-piece parsing, OOM policy, refresh timing floors, async JavaScript, scene icons, desktop layouts, Files, Theme roles, and touch behavior.
- Updated documentation for async JavaScript, scene icons, scene layouts, scene settings, scene store behavior, realtime rendering, ESP32 memory/image size, and server rendering.
- Strengthened CI coverage for ESP32 host tests, browser preview image loading, panel information in preview, and memory-constrained sample playback.
- Updated generated contracts, frontend/iOS layout data, sample fixtures, and visual snapshots for the new layouts, icons, categories, and events.

### FrameOS Cloud
- FrameOS Cloud now includes a browser playground at `playground.frameos.net` for trying FrameOS scenes without flashing a device.
- Cloud scene store listings can show scene icons/covers for easier browsing.
- Cloud-rendered e-paper frames now respect panel refresh floors so they are not asked to refresh too quickly.

## 2026.11.9 (2026-11-15)

### New features

- Scenes now run as compiled JavaScript programs instead of an interpreted graph, improving consistency between frames and browser previews and giving heavier JS/pixel scenes more room to perform.
- Added an on-frame **Scene Store** flow: a frame can install, preview, update, remove, or discard public Store scenes through its backend, with the saved scene list deployed back to the frame.
- Added new sample scenes and layout starters, including **Scene store**, **Asset browser**, **Terminal app**, **Pixel toys**, **Color cycling**, **Tiling layout**, **macOS layout**, and **BeOS layout**.
- Added desktop-style layouts where scenes can run as windows, including macOS- and BeOS-style desktops, plus a Windows-style side-by-side layout for Pi frames and browser preview.
- Added theme support for layouts so system pages on the frame can be dressed by the active layout.
- Added 8-bit palette pixel rendering support, used by Pixel toys, Color cycling, and the Hellfire effect, with fast paths for ESP32.
- The battery card now shows more device state, including deep sleep, charging, and USB power, and its icon is designed to survive long sleeps.

### Bug fixes

- ESP32 touch input is more stable: touch panels are polled regularly, presses settle before being reported, and two-thumb glides keep their original press location.
- The on-screen keyboard handles held keys and two-thumb typing better; the space bar now drags sideways only.
- Edge swipes and pull gestures are more robust, including a 32-bit overflow fix and safer safe-mode gesture counting.
- 8-bit palette scenes now render inside a layout’s assigned area instead of at the panel corner.
- JSX layouts now keep keys correctly on 32-bit builds and handle negative insets correctly.
- Sample scenes now lay out at the size they are drawn at, reducing preview/frame mismatches.
- ESP32 LCD rendering avoids losing frames to heap walks, and slow scene switches show the loading mark after 500 ms.
- ESP32-C3 thin-client firmware builds now include the required timer dependency.
- Color Cycling now runs in the correct direction and is faster on ESP32.
- Scene Store images and covers are handled more predictably on frames, including smaller JPEG covers and clearer handling when firmware is too old for the requested display plane.

### Maintenance

- ESP32 firmware was reduced by about 39.8 KB without intended behavior changes.
- QuickJS on ESP32 now builds key interpreter, allocator, and cycle-collector code with stronger optimization.
- CI was reorganized to run faster, skip unrelated heavy jobs on pull requests, and use warmer runner images and caches.
- Backend tests now support

## 2026.11.8 (2026-11-15)

### New features

- Added new sample scenes and layouts: **Terminal app**, **Scene store**, **Asset browser**, **Pixel toys**, **Color cycling**, **Tiling layout**, **macOS layout**, and **BeOS layout**.
- Added desktop-style layouts that can show multiple scenes as windows, including macOS-, BeOS-, and Windows-style layouts.
- Added **8-bit palette drawing** support for pixel-heavy scenes, used by Pixel toys, Color cycling, and Hellfire-style effects.
- Added a **Terminal app** scene that runs as a JavaScript app through the frame bridge.
- Added an on-frame **Scene store** flow: a frame can install, preview, update, remove, or discard public store scenes through the backend instead of only from the admin UI.
- Added an **Asset browser** sample scene for browsing frame assets.
- Added themed layouts so built-in frame pages can match a layout’s visual style.
- Added battery status improvements in the workspace, including deep sleep, charging, USB state, and a battery icon designed to survive long sleep gaps.
- Added support for JavaScript apps requesting the `frame` permission for frame-page settings and frame control APIs.

### Bug fixes

- Fixed ESP32 touch handling so touch panels are polled regularly, presses settle before being reported, and two-thumb glides report from where they began.
- Fixed on-screen keyboard behavior: held keys restart on the correct row, the space bar only drags sideways, and two-thumb typing can register both keys.
- Fixed pull/swipe edge cases, including a 32-bit overflow on the second top pull and safe-mode swipe counting on another edge.
- Fixed 8-bit palette rendering so it draws inside a layout’s assigned area instead of at the panel corner.
- Fixed ESP32 LCD rendering stalls caused by heap walks, reducing dropped frames; slow responses now show the loading mark after 500 ms.
- Fixed sample scene previews and rendered pictures so they lay out and draw at the intended size.
- Fixed browser scene preview storage so previews work in the browser preview environment.
- Fixed JSX layout edge cases, including stable keys on 32-bit builds and placement of negative insets.
- Fixed scene store handling on frames so small JPEG covers are used, pictures draw at their own size, and unsupported older planes report that they are too old.
- Fixed Pixel toys and Color cycling navigation and direction: paging now works backward and forward, and Color cycling runs the right way on ESP32.
- Fixed event handling for code nodes so context is read from `contextValue`.

### Maintenance

- Scenes now run as compiled JavaScript programs rather than an interpreted graph, with shared scene kits evaluated once per context.
- Improved native-speed handling of whole typed arrays and added pixel operation tests for palette scenes.
- Reduced ESP32 firmware size by about 39.8 KB without intended behavior changes.
- Built parts of the ESP32 QuickJS interpreter loop, allocator, and cycle collector with `-O2`.
- Added tests for scene compilation, scene runtimes, scene store behavior, terminal app behavior, windowed layouts, touch handling, palette rendering, and ESP32 store scanning.
- Improved backend test isolation for parallel test runs.
- Sped up CI by splitting jobs, using warmed self-hosted runners, adding changed-file job selection, and improving build caches.
- Improved release and package publishing automation so queued release runs are accepted correctly.
- Updated generated docs/contracts for events, scene guides, layouts, scene store, terminal usage, and real-time rendering.

### FrameOS Cloud

- Cloud-linked frames can use the on-frame Scene store flow to preview, install, update, and remove public store scenes through cloud.frameos.net.
- Cloud store scene covers are handled for device-facing scene listings.

## 2026.11.7 (2026-11-13)

### New features

- ESP32 frames can now run in a server-rendered mode: the backend/control plane renders the scene and the board pulls the finished panel image. This adds support for pre-rendering before a sleeping frame wakes, ETags/304s to avoid re-sending the same image, and leaner input relay for taps and clicks.
- Server-rendered ESP32 frames now keep the active scene and scene state on the backend instead of on the board, making very small or sleeping boards behave more like virtual frames.
- ESP32 provisioning/settings can now carry a processor speed mode, including a “performance” option where supported.
- Scene previews can now test a scene inside a selected layout, so layout interactions are easier to check before deploying.
- The scene editor workspace with the file tree is now available more broadly, including saved scenes/templates and frame scene editing on both local/self-hosted and cloud-connected planes.
- Deploy planning now shows diffs when updating scenes to their newest versions and can update scenes on both planes.
- A native iOS app project is included, with support for FrameOS Cloud and self-hosted backends, frame lists/details, scenes, layouts, photos/assets, logs, settings, and chat.
- The iOS app now shows a frame’s layouts under Scenes and can create new layouts from starters.

### Bug fixes

- Waveshare PhotoPainter ESP32 boards now power down before each deep sleep, and wait for an in-flight refresh before powering down.
- ESP32 boards no longer show the status screen just because a key was pressed during boot.
- Server-rendered ESP32 frames no longer let stale on-device scene/state reports overwrite the backend’s active scene after a scene switch.
- State-change and scene-switch events for server-rendered boards now update the backend store before asking the board to render, so the next pulled image reflects the change.
- Saving edited saved scenes/templates now applies the same scene normalization as creation and refuses invalid layout scenes instead of saving inconsistent data.
- The iOS app now preserves the catalog cover when installing a scene onto a backend.
- The iOS app layout has been adjusted for iPad-width screens, and its dark-mode logo/icon assets were updated.

### Maintenance

- Added extensive backend tests and documentation for ESP32/server-side rendering, render pulls, pre-rendering, FOSB payloads, and relayed input.
- Added ESP32 unit tests for render pull/relay behavior.
- Added iOS CI that builds the app once, runs FrameOSKit tests against shared fixtures/contracts, and runs simulator UI tests.
- Self-hosted Docker images now include the built scene editor assets and Node.js support needed by backend server-side rendering.
- Refactored shared scene workspace/editor code so the same editor components can be used by the admin UI, embedded editor, and iOS-related contracts.

### FrameOS Cloud

- Apple sign-in is now available for FrameOS Cloud, including native iOS sign-in support.
- Cloud-linked ESP32 frames using server-side rendering can receive cloud-rendered images and relay input through the cloud.
- Store scene embeds now better match light/dark page framing and open scene pages more cleanly.

## 2026.11.6 (2026-11-11)

### New features
- ESP32 frames can update scenes much faster: the backend can send only changed scenes, and firmware stores/scenes switches one scene at a time instead of replacing the whole list.
- ESP32 rendering and scene switching should feel snappier, with less idle time in the render task and a quicker on-device scene switcher.
- Touch e-paper frames respond sooner: taps are handled on the first tap, and supported panels can use partial refresh for faster feedback.
- Seeed reTerminal Sticky now has touch support, partial refresh, immediate tap responses, and edge-swipe events.
- Seeed reTerminal E1003 now has touch support, partial refresh, faster 4-bit grayscale handling, and stays awake after a tap.
- ESP32 grayscale/e-paper rendering can use a 4-bit canvas, reducing memory use on large grayscale panels.
- The scene store now includes layout templates such as Front page, Gallery wall, Polaroid, and Terminal layouts.
- Layout controls in the admin UI were streamlined: Activate is available on every scene, and Settings uses a single layout selector.
- Voice chat can now create or change scenes by default, instead of requiring an opt-in for those scene-editing actions.
- The iCal-to-Events app is now a JavaScript app and reads calendar feeds incrementally, which should help with larger feeds.
- ESP32 frames now report state-partition storage usage back to the backend so the admin UI/backend can track how much scene storage is in use.

### Bug fixes
- Previewing a scene on a frame no longer replaces the frame’s whole scene list. Saved scenes remain available while the preview is active, and discarding the preview returns to the saved list.
- Editor previews now go through the same control path as other frame actions, improving consistency for embedded frames.
- Installing a store scene from a self-hosted backend now reaches the frame correctly.
- Store scene installs that do not immediately activate the scene now finish their progress state instead of leaving the install bar hanging.
- Installing or duplicating a store scene whose app has the same name as the scene no longer rewrites the app keyword to a new scene id.
- Layout rendering is more robust against long captions that previously could run out of memory.
- ESP32 scene intervals are snapped consistently, fixing cases where a near-1-second layout interval could fall back to the frame’s much longer default refresh interval.
- ESP32 picture push behavior for fast animations was tightened so animations do not repeatedly push unnecessary pictures to the backend.
- Frame settings saves no longer overwrite ESP32 device-reported storage information with stale values from an older admin UI form.
- Existing buildroot SD image records and ESP32 last-boot records continue to be preserved when saving frame settings from a stale form.

### Maintenance
- ESP32 firmware was reduced by about 71 KB through logging, loader sharing, printf, float formatting, and compressed setup-page changes.
- ESP32 firmware test coverage was expanded for scene storage, slot caching, partial refresh, refresh queues, backend links, boot scenes, network buffers, SPIFFS garbage collection, and shared canvases.
- The firmware build/CI path now validates more ESP32 image variants and storage behavior before release.
- Timezone data was updated.
- The retired Nim iCal app migration was added so existing scenes move to the JavaScript iCal app path.
- Documentation and generated contracts for ESP32 behavior, scene previews, layouts, events, realtime rendering, voice chat, and device limits were updated.

### FrameOS Cloud
- Cloud uploads that previously failed because object storage required a content length should work again.
- Rendered pictures and scene preview images are saved to cloud storage again.
- No other user-visible cloud changes in this release.

## 2026.11.5 (2026-11-09)

### New features
- Scenes can now be used as layouts: a layout scene can wrap another scene with `<Scene>` and `<yield />`, and nested scenes can run on their own schedules.
- New layout starter/sample scenes are included: top bar, bottom bar, side rail, and Windows 98-style layouts.
- Slow renders now show the loading mark more consistently, so frames give feedback while a scene is taking longer to draw.
- The Map app now supports drag and pinch interactions, with pixelated canvas scaling and touch handling that keeps frames rendering while gestures are queued.
- Frames can show a settings page directly on the screen: tap the gear to manage Wi-Fi, rotation, scale, restart, and reboot on ESP32 and Raspberry Pi frames. This can be disabled from the frame settings.
- ESP32 hardware presets now include Seeed XIAO ePaper EE02, EE03, EE04, EE05 carrier boards, plus the 7.5" XIAO panel preset.
- The on-screen keyboard has been expanded with held-symbol rows, faster page switching, lit pressed keys, repeating backspace, accent positioning fixes, and space-drag caret movement.
- Calendar is now a JavaScript image app in the app repository, replacing the older built-in Nim calendar app.
- Google Photos scenes now have a Fit setting that changes how photos are placed.
- Scene preview for ESP32 more closely matches an awake frame by keeping JavaScript interpreters between renders.
- The frame admin UI now includes layout controls for scenes and templates, plus hardware preset updates for the new Seeed XIAO boards.
- Self-hosted backends now include the on-screen frame settings flag in frame sync, backups, restore, ESP32 settings pulls, and provisioning.

### Bug fixes
- ESP32 scene uploads no longer stop early when a command contains CR/LF, and a refused scene payload no longer replaces the frame’s existing scenes.
- ESP32 frames that change Wi-Fi from the on-screen settings page can report their new address back to the backend, allowing the backend to follow the frame when the request came from that address.
- Scene upload endpoints now reject invalid layout scenes instead of accepting scenes that cannot actually behave as layouts.
- Voice scene selection now leaves layout scenes out of the switchable scene list.
- Scene preview now renders through one canvas in the selected board’s format, and the preview form keeps its values across renders.
- The Store editor now loads the newest app/template version instead of reusing a stale browser-cached copy.
- Scene sync comparisons now include the layout a scene is wearing, so frames are marked out of sync when the installed scene layout differs.
- Updating a scene through backend tools preserves the scene’s event map and layout metadata.

### Maintenance
- ESP32 firmware uses a shared probe loop and patched hash-table implementation, reducing firmware size by about 22 KB.
- CI now includes an ESP32 “kitchen sink” runtime test that exercises a large UI inside an 8 MB memory cap.
- The old built-in Nim calendar app is retired and migrated to the repository JavaScript app.
- Scene layout documentation, fixtures, generated contracts, and tests were added or refreshed.
- Additional tests were added for on-screen frame settings, ESP32 Wi-Fi network handling, layout validation, Google Photos fit behavior, SVG rendering, and ESP32 memory limits.

### FrameOS Cloud
- Cloud-linked frames can use the new scene layout support from the hosted cloud editor.
- The cloud ESP32 flasher includes the new Seeed XIAO ePaper board presets.
- Cloud scene previews and editor checks were updated for the new layout behavior.

## 2026.11.4 (2026-11-07)

### New features
- JSX-based interactive scenes are more responsive, especially on ESP32 and Raspberry Pi frames. Tap handling and event-triggered rerenders wake the runner immediately instead of waiting for polling delays.
- JavaScript/TypeScript scene apps can draw JSX UI directly through the native renderer instead of building SVG strings first, improving reliability and performance for interactive UI apps.
- New built-in sample scenes were added, including analog and typographic clocks, a chess puzzle, DVD logo bounce, day agenda, word clock, and year progress.
- Added support for the Waveshare 9.7" (E) Spectra 6 e-paper panel (`EPD_9in7e`, 1120×784) in the device list, backend panel metadata, Raspberry Pi driver generation, and ESP32 firmware panel matrix.
- ESP32 firmware now uses a log ring for FrameOS logs, so USB serial logs remain visible without making the render task wait on slow serial output.
- The embedded scene editor now shows one file tree for a scene/template, including `template.json`, scene diagrams, and app folders, with whole-row click targets for easier navigation.

### Bug fixes
- Fixed a memory/buffer release issue that could make JSX UIs stop responding after panel buffer copies.
- Fixed JSX preview input handling: textarea up/down keys and scrolling behave better, sliders react on hover, and stuck pointer drags in the preview are cleared.
- Scene loading now annotates source node IDs during parsing instead of reparsing the whole scene JSON, reducing load time and memory pressure on constrained frames.
- Cloud-linked frame updates are guarded so a hosted scene version is not pushed to a frame that cannot run it.
- Store `scenes.json` access limiting is now scoped per signed-in account rather than only by network address, reducing false rate-limit hits for users sharing an IP.

### Maintenance
- Bundled the Pixie renderer source in the FrameOS tree and added its pixel/image test suite to CI for safer rendering changes.
- Added render profiling hooks and documentation for investigating slow or memory-heavy renders.
- Updated JSX/QuickJS build tooling, including prebuilt JSX prelude bytecode support and QuickJS libc selection for host tools.
- Updated scene-writing documentation and AI guidance to prefer JSX drawing where appropriate.
- Improved Docker build exclusions so large renderer test assets are not copied into runtime images.

### FrameOS Cloud
- Cloud-linked frames will no longer receive scene pushes that require a newer FrameOS runtime than the frame can run.
- No other user-visible cloud changes in this release.

## 2026.11.3 (2026-11-07)

### New features
- ESP32 PhotoPainter firmware can now read battery voltage, charge percentage, and charging state from the AXP2101 power chip.
- ESP32 PhotoPainter firmware now supports the PCF85063 real-time clock.

### Bug fixes
- Fixed ESP32 PhotoPainter displays not refreshing again after a power loss by handling the PMIC on its second I2C bus correctly.
- Cloud-managed virtual frames now show a clearer error if their refresh interval is below the plan’s allowed minimum.

### Maintenance
- Updated the default install script release fallback to 2026.11.3 for fresh installs run directly from the repository.
- Updated ESP32 documentation and tests around PhotoPainter board, I2C, battery gauge, and RTC behavior.
- Updated package metadata and lockfile entries for the editor/WASM tooling.
- Cloud billing/provider cleanup and related internal plan-sync work were included, but do not change this downloadable FrameOS runtime directly.

### FrameOS Cloud
- Virtual frames are now available: FrameOS Cloud can render a frame with no hardware and provide a view link plus a direct PNG image link.
- Virtual frame settings include size changes, link replacement, render status, and refresh interval information.
- Account usage and plan pages now show virtual-frame limits and usage where applicable.

## 2026.11.2 (2026-11-04)

### New features

- JSX-based scenes and apps can now use `<select>` controls on the frame. Tapping a select opens an on-frame option list, selecting an option fires `onChange`, and other controls do not receive taps while the list is open.
- The on-screen keyboard now supports press-and-hold accents and symbol variants, including common accented letters and punctuation/currency variants.
- ESP32 LCD frames now show an “Updating” message on the display while scene data is being written to flash, making scene updates visibly in progress instead of looking frozen.
- Home Assistant now exposes separate **Refresh image** and **Re-render** buttons:
  - **Refresh image** fetches what the panel currently shows.
  - **Re-render** runs the scene again.

### Bug fixes

- Home Assistant’s **Refresh image** action no longer triggers a scene render. This avoids advancing random/photo-style scenes when you only wanted Home Assistant’s image entity to update.
- Home Assistant image updates are now resized to fit typical MQTT broker packet limits, helping prevent the frame image entity from going stale when large panel-sized renders are published.

### Maintenance

- Improved release and CI build caching, including GHCR-based image layer caches, Pico toolchain caching, and per-shard Nim cache archives.
- Added CI safeguards so only trusted push-to-main jobs can write shared ESP32 build caches.
- Added a weekly refresh timer for self-hosted GitHub runner images.
- Moved the remaining image build workflows off Depot-backed builds.
- Expanded tests for JSX select boxes, on-screen keyboard behavior, ESP32 LCD splash text, and Home Assistant commands/discovery/sync.
- Updated documentation for JSX UI controls, scene settings, realtime rendering, ESP32 firmware, and the Home Assistant integration.

### FrameOS Cloud

- No user-visible cloud changes in this release.

## 2026.11.1 (2026-11-03)

### New features
- The Home Assistant integration now creates more useful controls for each frame: a scene selector, display on/off switch, refresh button, next/previous scene buttons, and restart/reboot buttons.
- Home Assistant automations can now send commands back to a frame over MQTT, including switching scenes with state values or dispatching supported frame events.
- Scene field values for the currently displayed scene are now published to Home Assistant as attributes on the Scene sensor.
- Self-hosted FrameOS and the Home Assistant add-on can now serve the frames’ backend port over HTTPS using a certificate (`FRAMEOS_SSL_CERTFILE` / add-on SSL option). The admin UI also uses that scheme when pre-filling new frame server addresses.

### Bug fixes
- ESP32 provisioning now keeps the correct backend scheme for HTTPS installs on non-default ports such as `8443`, instead of falling back to plain HTTP.
- Backend server addresses typed with a scheme or port are now split and stored correctly when creating, importing, adopting, or updating frames. This avoids malformed addresses such as duplicated ports.
- IPv6 backend addresses are now formatted correctly for ESP32 provisioning.
- Bootstrap/install URLs now use the same saved backend base URL that frames are provisioned with, improving reliability behind HTTPS and custom ports.
- Home Assistant no longer creates separate entities for every scene field; this avoids entity clutter and keeps field values attached to the active Scene sensor.
- Archived frames now have retained Home Assistant state, image, and scene-field MQTT topics cleared more completely.

### Maintenance
- Added Home Assistant integration documentation.
- Added tests for Home Assistant commands, discovery payloads, scene field attributes, MQTT sync behavior, HTTPS public scheme handling, and server address parsing.
- Updated setup and README documentation, including ESP32 swipe behavior wording.
- Bumped package metadata and release version for 2026.11.1.

### FrameOS Cloud
- No user-visible cloud changes in this release.

## 2026.11.0 (2026-11-02)

### New features

- New OpenAI Text apps, migrated legacy OpenAI Text nodes, and bundled AI sample scenes now default to `gpt-6.1-terra`.
- Self-hosted backend AI features for scene chat, scene generation, and scene review now default to `gpt-6.1-terra`. The admin UI placeholders for AI model settings were updated to match.

### Bug fixes

- Pico e-paper frames now power the panel immediately before refresh and handle suspiciously instant BUSY signals more defensively, improving refresh reliability on supported Pico panels.
- HDMI/framebuffer frames on Raspberry Pi now add `hdmi_blanking=1` during setup when a Pi boot config is present, so “display off” cuts the HDMI signal instead of only painting the screen black.

### Maintenance

- Added coverage for framebuffer setup so the HDMI blanking boot-config change is only applied on hosts that actually have a Pi config file.
- Updated tests and generated app metadata for the new OpenAI Text default model.
- Updated the direct-from-repo install script fallback to install this release.

### FrameOS Cloud

- Cloud AI scene chat and scene generation now use `gpt-6.1-terra` by default.

## 2026.10.23 (2026-10-30)

### New features
- Touch-screen frames now support Back and Forward actions: swipe in from the left edge for Back, and from the right edge for Forward. These act within the current scene or built-in panel instead of switching to the previous/next scene.
- The scene switcher now uses Back/Forward to move between pages of scenes, while top and bottom edge swipes still open scene settings and the scene switcher.
- Frame event maps and button/action settings now allow Back and Forward as actions, so self-hosted operators can bind them to buttons or gestures.

### Bug fixes
- HyperPixel 2.1" Round panels now keep the scene settings screen and on-screen keyboard inside the visible circular glass.
- In scene settings, Back now dismisses the on-screen keyboard first; using Back again closes the settings without saving.
- Cloud-enrolled ESP32 boards connected over USB to a self-hosted backend now report when that backend is holding the frame, and the admin UI can hand the board back to FrameOS Cloud instead of leaving it stuck on the wrong backend.
- Default touch gestures on HyperPixel touch panels and the SenseCAP Indicator no longer change scenes with left/right edge swipes.

### Maintenance
- Updated the event contracts, generated client/server mappings, and documentation for the new Back/Forward actions.
- Updated scene switcher, scene settings, keyboard, and round-panel tests for the new gesture and layout behavior.
- Refreshed frontend visual snapshots and embedded firmware tests around touch-event defaults.
- Updated setup/release packaging for this release.

### FrameOS Cloud
- FrameOS Cloud

## 2026.10.22 (2026-10-29)

### New features

- Added an on-frame scene switcher: swipe up from the bottom to see every scene as a tile and switch scenes directly.
- Added on-frame scene settings: swipe down from the top to edit a scene’s fields without opening the admin UI.
- JSX/TSX scenes can now include interactive form fields, scrollable boxes, and an on-screen keyboard for text entry.
- Added render scale for JSX/TSX scenes: scenes can be laid out for a smaller virtual screen and rendered sharply at the panel’s full resolution. The setting is available through frame settings, sync, embedded provisioning, and cloud backups.
- Scene changes now show a loading mark when switching takes long enough to be visible, including on fast LCD panels.
- The Events to Agenda app has moved to a JavaScript app, keeping agenda scenes available without the old Nim implementation.
- Pi LCD rendering now uses an RGB565 canvas, pushes only changed rows, and applies rotation in the driver.
- Added default edge-swipe mappings for reTerminal E1003.
- HyperPixel panels now support swipe input.
- SenseCAP Indicator now opens the scene switcher when its key is pressed twice; holding the key no longer triggers an action.
- The frame admin UI scene preview stays pinned and resizes while the log and form content scroll underneath it.
- The scene editor and AI chat now include more frame context, render sizes, preview device choices, and a “locate” flow for location-based scene settings.

### Bug fixes

- The on-screen keyboard no longer accidentally triggers edge-swipe gestures.
- Wi-Fi settings are preserved more reliably across frame restarts.
- AI chat source edits now handle an empty find/replace range correctly.
- Frame sync now compares render scale as a numeric setting and treats missing render scale from older runtimes as “automatic,” avoiding false change warnings.
- Embedded frame settings now include render scale for devices that pull live settings from the backend.
- Cross-builds for armhf now compile the Wi-Fi supplicant code again with GCC 14.

### Maintenance

- Added database migrations for frame render scale and retiring the old Nim Events to Agenda app.
- Added tests for render scale, scene switching, scene settings, loading marks, panel canvas handling, JSX scaling/forms, embedded LCD loading, and frame sync comparisons.
- Added build safeguards to reject stale QuickJS build artifacts.
- Reduced generated app capability code size for embedded builds.
- Updated backend dependencies, including Pillow 13.0.0.
- Updated documentation for scene switching, scene settings, JSX UI/forms, realtime rendering, events, and retired apps.

### FrameOS Cloud

- “Use my location” now works on FrameOS Cloud pages that need browser location access.
- Cloud scene previews now support the same render-size and preview-device improvements as the editor.
- Store and AI scene workflows include the retired Events to Agenda migration.

## 2026.10.21 (2026-10-27)

### New features

- JavaScript apps can now build JSX UIs directly, including `<svg>` elements, Tailwind-style layout classes, pointer handlers such as clicks/swipes, and hover/active/group-hover states.
- JSX/SVG scenes repaint only changed nodes, making interactive UI scenes smoother and less wasteful on frames.
- The built-in index scene now shows a Buttons row explaining what each configured button event does on that frame.
- ESP32 LCD frames now show a FrameOS boot splash that indicates what startup is waiting for.
- Added ESP32 support for the Seeed SenseCAP Indicator: 4" 480×480 RGB LCD, FT6336U touch, and the top button. Its default controls include screen toggle, next/previous scene, and left/right edge swipes.
- Added ESP32 support for the Seeed reTerminal E1003 10.3" IT8951 e-paper panel, including the matching preset and touch wiring.
- Added more reTerminal Sticky hardware support, including keys, touch as pointer events, voice input, fuel gauge readings, and Waveshare codec speaker/microphone support.
- Self-hosted backends can now serve RGB565 render buffers for LCD-based ESP32 frames.

### Bug fixes

- ESP32 protected HTTP actions now stop after an unauthorized request is rejected; refused requests no longer continue into the protected handler.
- ESP32 frames no longer busy-spin between renders, and scenes with a one-second interval render once per second as intended.
- ESP32 LCD animation timing was fixed; fast LCD animations such as the DVD logo scene now run at normal frame rates instead of advancing extremely slowly.
- ESP32 LCD startup no longer waits for the clock before continuing boot.
- ESP32 rendering uses a more efficient text-outline raster path and optimized gradient filling.
- ESP32-C3 firmware builds again.
- JSX text preserves spaces correctly after the QuickJS update.
- Photo/image handling in JSX scenes was tightened so kept images remain available across UI updates.

### Maintenance

- Reduced ESP32 firmware size through unused Wi-Fi/TLS configuration removal, smaller timezone aliases and input tables, no PPM support, and a smaller embedded Ubuntu font.
- Updated the embedded JavaScript/TypeScript runtime to quickts `2026-06-04-quickts.2`.
- Synced timezone data.
- Added or expanded ESP32 test coverage for animation timing, HTTP access gating, touch decoding, IT8951 panels, LCD splash rendering, SPIFFS cleanup, I2C devices, and firmware sizing.
- Added documentation for JSX UI, realtime rendering, ESP32 image-size auditing, events, photos, voice chat, and new hardware support.
- Improved CI so ESP32 firmware image builds and size checks run more broadly on pull requests.

### FrameOS Cloud

- The hosted cloud ESP32 flasher now includes the new ESP32 board and panel choices added in this release.

## 2026.10.20 (2026-10-25)

### New features

- ESP32 frames with a configured microphone can now use voice chat: hold the frame’s voice key to talk, then release to send. On Seeed reTerminal E1001/E1002, the REFRESH key is the default voice key.
- Voice chat now keeps a per-frame conversation log and can, when you allow it, switch scenes, update scene state, render now, or build/change scenes from spoken requests.
- New voice permission switches let you choose what voice chat may do on each frame; voice controls are hidden when the frame has no microphone configured.
- Button actions are now configurable. Frames can have their own button map, installed scenes can provide or override event maps, and scene changes can move forward/backward through the frame’s scene list.
- reTerminal E-series ESP32 support now includes the panel-bus SD slot, status LED, RTC clock, and charger status hardware.
- Scene previews are more visible in the workspace: a preview row shows what is staged for a frame, and previewed scenes are kept separate from saved/deployed scenes until discarded or deployed.
- The FrameOS Gallery image app now requests images from `gallery.frameos.net` already scaled for the frame’s panel.
- The frame settings UI adds a Button actions section, including presets for reTerminal hardware buttons.
- Self-hosted backends now include event-map data in frame sync and embedded settings so button bindings survive deploys, sync, and ESP32 scene pulls.

### Bug fixes

- Installing private FrameOS Cloud scenes from a linked self-hosted backend now uses the backend’s link token, so private scene downloads no longer fail anonymously.
- Template download failures now show a clearer error, including a hint for private FrameOS Cloud scenes, instead of surfacing as a generic server error.
- ESP32 frames no longer wait indefinitely when a backend does not answer a log upload.
- ESP32 Wi-Fi now joins networks using 20 MHz channel width, improving compatibility with access points that reject wider channel settings.
- Frame scene previews are no longer lost when a deploy happens; the preview remains available until you explicitly discard it.
- Microphone, status LED, buzzer, and related ESP32 hardware settings are now only sent to firmware when configured, so board presets are not accidentally overwritten.
- Frames without a configured microphone no longer expose voice controls or voice bindings.

### Maintenance

- Release and firmware CI jobs are pinned to Ubuntu 24.04 to avoid newer runner image breakage in signing and Pico firmware builds.
- ESP32 CI now builds and tests additional firmware layouts and host-side checks, including voice bindings, voice key hold behavior, I2C charger/RTC decoding, and log upload backoff.
- End-to-end visual snapshots were updated for the new frame settings, button actions, and scene preview UI.
- Time zone data was refreshed.
- Documentation was added or updated for voice chat, scene previews, events/button maps, supported Seeed/Waveshare/Pimoroni devices, and ESP32 setup.

### FrameOS Cloud

- Linked cloud frames can use the new voice chat flow, including per-frame permission switches.
- Cloud-managed frames can use button action mappings and scene event maps.
- Cloud-managed frames can show and manage scene previews before committing changes.

## 2026.10.19 (2026-10-21)

### New features
- Pico W and Pico 2 W boards are now supported as thin-client frames, including the Pimoroni Inky Frame 7.3" Spectra 6 preset.
- Self-hosted backends now list Pico `.uf2` firmware alongside ESP32 `.bin` and Raspberry Pi SD image assets, so the admin UI can offer the right flashing flow for Pico boards.
- Thin-client frames such as Pico boards and PSRAM-less ESP32 boards now use the backend renderer for scene state and events, so scene switches and control events can work without an on-device scene runtime.
- The workspace AI chat can now turn frames and installed scenes it mentions into clickable links, and the chat drawer URL reflects the active chat.

### Bug fixes
- ESP32 OTA updates are more resilient: a dropped Wi-Fi connection during a firmware download can be resumed instead of starting over.
- ESP32 firmware update failures now report clearer reasons, including Wi-Fi disconnect causes and named OTA download errors.
- Deploy progress now treats an `ota:error` reported after boot as a failed firmware deploy instead of letting the deploy appear to continue.
- Thin-client rendering no longer gets stuck on the diagnostic card when the backend has a stale active-scene id for a scene that no longer exists.
- Scene events sent to queued thin-client frames are now held for the next backend render instead of being sent as events the device firmware cannot execute.
- Pico frames no longer get ESP32 partition-layout details or OTA warnings just because their flash size matches an ESP32 layout.
- The Pimoroni Inky Frame 7.3" Spectra preset now includes the Pico-specific shift-register, busy, and power-latch pin settings needed by that board.
- On self-hosted backends, clicking the rail logo now opens `/home`, matching the cloud UI.

### Maintenance
- Release publishing now signs Pico `.uf2` firmware assets before attaching them to the GitHub release.
- Added host-side tests for Pico firmware parsers, hotspot/status code, flash state handling, and related portable firmware pieces.
- Added host-side tests for ESP32 OTA download resume and error bookkeeping.
- CI now runs the Pico firmware host tests before building Pico W and Pico 2 W firmware.
- Updated the Flox environment and build/test plumbing used by contributors and release automation.

### FrameOS Cloud
- Cloud AI chat can link to frames and installed scenes it names, so you can jump straight from a chat answer to the referenced frame or scene.
- Cloud chat drawer URLs now identify the active chat, making chat links/bookmarks more useful.

## 2026.10.18 (2026-10-20)

### New features

- Added an AI chat box on the Frames home page and on each frame page. It can inspect frames, answer questions from live frame data, and help create or edit scenes directly in the editor.
- The AI scene tools can now render scenes with ESP32 memory limits, so scenes that would run out of memory on an ESP32 are caught earlier with a clearer out-of-memory message.
- The scene drawer now has clearer controls for **Activate**, **Preview**, and **Reset**.
- Scene updates are now pushed more selectively: scene-only changes are pushed as scenes, while settings changes are deployed separately.
- Self-hosted backends now support chats that are not tied to a specific frame, including chat history titles and message counts.

### Bug fixes

- Uploaded and previewed scenes now keep their original scene IDs. After a reboot, the frame is more likely to return to the last active scene instead of losing track of it.
- Imported scenes now keep their own state instead of sharing or overwriting state between scenes.
- Frame image caching now handles current scene IDs more accurately, including frames running older firmware that reported previewed scenes as `uploaded/...`.
- Runtime image requests avoid caching while the display driver still owns the current picture, reducing stale screenshots in the admin UI.
- ESP32 settings pushes no longer include panel configuration in `set_settings`, avoiding accidental panel-setting churn during normal settings updates.
- The setup hotspot now reads the configuration owned by its caller, improving reliability during Wi-Fi/setup portal flows.

### Maintenance

- Added backend tests for the new AI chat flow, scene patching, chat history, and frameless chats.
- Added shared device-limit fixtures and tests so backend, frontend, and WASM rendering agree on ESP32 memory ceilings.
- Added tests for renderer out-of-memory reporting and scene render logs.
- Updated visual end-to-end snapshots for the changed frame overview, scene drawer, workspace, and cloud-store UI.
- Updated deployment wording from “Deploy scenes” to “Push scenes” where only scenes are being sent.

### FrameOS Cloud

- Cloud-linked frames can use the new AI chat from Frames home and individual frame pages.
- The cloud scene drawer now offers clearer Activate / Preview / Reset controls and pushes scene-only changes more directly.
- Cloud-linked frames should keep their reported active scene more accurately after reconnecting.

## 2026.10.17 (2026-10-19)

### New features

- Scenes embedded inside other scenes now keep their own refresh schedule, so split layouts can update a weather, clock, photo, or data panel independently instead of waiting for the parent scene.
- Setup hotspots are easier to join on new Raspberry Pi images: the hotspot can act as a captive portal, so phones and laptops should open the setup page from their “sign in to network” flow.
- New frames created by a self-hosted backend now leave hotspot credentials blank by default, letting the frame generate its own setup network name instead of reusing `FrameOS-Setup`.
- The setup flow can require a code shown on the frame’s panel before accepting changes, reducing the chance that someone nearby configures the frame accidentally.
- ESP32 firmware now uses FrameOS’ own QR encoder, reducing firmware size and leaving more room for future firmware features.
- The frame admin UI now shows an “Asleep” badge on frame images for sleeping frames.
- Fleet “Update all” actions in the admin UI are quieter and no longer produce a toast for every frame.
- The scene store updates more immediately: newly public scenes appear without waiting for a full page reload, and Refresh is included in the store controls.
- Personal API tokens on self-hosted backends now default to the maximum one-year lifetime instead of 90 days.

### Bug fixes

- ESP32 frames can now lazy-load scenes referenced by another scene, fixing failures where a split scene panel was not resident when rendering.
- ESP32 rendering now catches more runtime failures at the firmware boundary, avoiding a poisoned renderer state that could otherwise lead to repeated empty renders after an exception.
- Cloud enrollment no longer treats `localhost` or other loopback server hosts as an active self-hosted backend, so generic SD cards can enroll instead of being rejected as already managed.
- ESP32 OTA updates are more strictly validated: a firmware image must match the release it was signed for, and the device will only process one OTA update at a time.
- ESP32 setup and Wi-Fi handling received validation fixes, including a WPA2 password floor and clearer hotspot handling per interface.
- Buildroot SD images now include captive DNS configuration for the setup hotspot, improving captive-portal detection on freshly flashed cards.
- Admin sessions on self-hosted backends are now HMAC-protected.
- Asset upload handling was tightened so private upload parts are not exposed.
- Image metadata processing now passes filenames more safely.
- Editing a scene in the admin UI no longer remounts the whole page after each edit.
- Object backup comparison now uses file size instead of modification time, avoiding unnecessary or missed backup changes caused by timestamp differences.

### Maintenance

- Self-hosted backends now run daily cleanup for old personalized SD images and cached release images that are no longer referenced, helping keep build artifact storage from growing indefinitely.
- Buildroot image builds now fall back to workspace-local caches when the shared runner cache is read-only.
- ESP32 console-line parsing and related firmware paths gained additional test coverage.
- The QR code implementation was replaced with an in-tree encoder and the external QR dependency was removed.
- Project todo documentation was reorganized, with shipped and stale items separated out.
- Build, CI, runner-cache, firmware-size, and test-suite maintenance were updated across the release.

### FrameOS Cloud

- No user-visible cloud changes in this release.

## 2026.10.16 (2026-10-18)

### New features

- Scene AI can now use a rendered image of the scene as context, so edits and answers can be based on what the frame would actually show.
- JavaScript apps can now participate more directly in scene flows: a JS app can export `run()`, and field-feeding JS can export `get()`.
- Scene permissions are now declared by apps, combined at the scene level, and enforced by the frame/runtime.
- Button handling is split into two layers: low-level `gpio` down/up events and user-level `button` actions such as press, double press, and long press. ESP32 button handling also adds 30 ms debounce, clearer per-event sounds, held-second ticks, and `heldSeconds`.
- Cloud-linked ESP32 frames can enable local network access using a code shown on the panel.
- Photos has new album-scene options, including shape selection, album links, and “Select all” in the Photos workspace.
- Photos now reads and stores image metadata such as dimensions and location where available, and the admin UI can show more photo information.
- Scene preview is easier to use: logs sit under the picture, the preview area is resizable, and preview button holds behave more like a physical frame key.
- The scene drawer now keeps its header/footer fixed so Activate and Reset stay reachable.
- Scene diagrams now show an edit button on JavaScript app nodes and remove the extra “(scene)” suffix after their names.
- App editing now includes a generated `config.json` form and app test reporting in the admin UI.

### Bug fixes

- Photos privacy was tightened: private photo links are kept out of AI scene/app prompts, restored only in returned scenes/files, and scenes with photo album links get clearer cloud-store publish errors.
- Deleting photos now performs real object cleanup, not just UI/library removal.
- Private cloud-drive scene preview images are now proxied through the authenticated backend instead of exposing private CDN links directly to the browser.
- URL fetching used by previews, template installs, repository images, and photo tools now re-checks the actual connection target to reduce DNS-rebinding and local-network bypass risks.
- Raspberry Pi asset paths are now restricted to safe asset roots, preventing frame asset uploads from being pointed at runtime/state directories.
- ESP32 OTA URL handling and settings saves were hardened.
- ESP32 request errors are now plainer and easier to read.
- ESP32 wake-button presses now click like normal presses, and held buttons tick once per second.
- Scene AI now retries with the model when it creates a scene app that no node actually runs.
- Button listener behavior was corrected for the new event model: unfiltered `button` listeners now hear press-style actions instead of relying on the old default action filter.
- Embedded frames now receive scene payloads filtered for the embedded runtime version, improving compatibility when retired apps are replaced.

### Maintenance

- ESP32 firmware size was reduced by about 34.7 KB, bringing it back below the previous release size.
- Added app tests for many bundled repository apps, including photo album, weather, Home Assistant sensor, image, JSON, and text apps.
- Added extensive tests for ESP32 button timing, LAN access, panel drawing, photo metadata, photo share-link redaction, scene access, and network target guarding.
- CI Nim cache handling now uses immutable snapshots so overlapping test runs cannot mix stale compiled objects.
- Added documentation for LAN access, photo metadata, event behavior, ESP32 image size, and updated scene/JS app docs.
- Updated generated event contracts, cloud-frame contracts, visual snapshots, and release metadata.

### FrameOS Cloud

- Cloud-linked frames can now support temporary local-network access using a code shown on the frame panel.
- Cloud scene AI can use a rendered scene image as context when helping edit scenes.
- Cloud Photos handling now keeps album links out of AI prompts and blocks public sharing of scenes that contain private photo album links.

## 2026.10.15 (2026-10-15)

### New features
- ESP32 frames with a button buzzer now play a distinct click on button press and a lower click on release, making button actions easier to confirm by sound.
- Cloud-linked frames now have a local **Ship logs and metrics to the cloud** / **Log shipping** switch. Turning it off keeps the frame linked and managed, but stops telemetry scopes from being used for log and metrics uploads.
- The frame admin UI now exposes log-shipping status in cloud settings for linked frames that have telemetry permission.

### Bug fixes
- Cloud-managed frames with log shipping disabled now show a clear explanation in the Logs panel instead of appearing to have “No logs yet.”
- The admin UI page background was changed to avoid expensive fixed-background repaints, improving scrolling performance especially in dark mode.
- “Open in GitHub” links for repository-based JavaScript apps now point to the correct repository path instead of the built-in Nim app source folder.

### Maintenance
- Updated ESP32 button/buzzer documentation.
- Updated cloud-link and cloud-managed-frame documentation for the log/metrics telemetry switch.
- Added backend behavior tests for the new cloud telemetry switch and updated frontend visual snapshots for the workspace/settings changes.
- Updated frontend dependencies used by the account/settings surfaces.

### FrameOS Cloud
- Account pages now live inside the Frames workspace settings area, so cloud settings, security, usage, backups, and developer pages feel like part of the same app.
- The cloud workspace has a new Home page with quick access to recent frames, scene store items, private cloud scenes, photo albums, and usage.
- The cloud scene store has a public storefront for browsing scenes before opening the full workspace.

## 2026.10.14 (2026-10-15)

### New features

- Photos can now show either a whole album or one selected photo on a frame. The Photo album app has a new “One photo” field for showing a single path from an album share link.
- Photos on self-hosted backends now support resizing photos in place, including fit, output format, quality, upscale, background, and color-profile options.
- Photo previews in the admin UI can be rendered at different panel sizes, making it easier to check how an image will look on a specific frame.
- Photo albums installed on frames now get frame-specific share links, so one frame’s access can be revoked without stopping other frames using the same album.
- Photo sharing now supports custom named links, and share listings show when each link was last used.
- The Photos UI has improved sharing controls, including opening the share dialog from an album’s link icon and keeping the dialog open after stopping a share.
- Scene previews now explain why they are waiting, and “Show on frame” can preview changes before they are saved.
- Automation/MCP photo tools now understand per-frame share links, custom link names, and last-used share metadata.

### Bug fixes

- Large streamed image decodes on ESP32 frames no longer fail just because the normal render deadline expires while the decoder is still making progress. Long decodes now renew the deadline and log decode start/progress messages.
- “Update all” now includes frames that need a FrameOS upgrade even when they also have other pending scene or settings changes.
- The Photos lightbox no longer closes from incidental clicks; use the close button, Esc,

## 2026.10.13 (2026-10-14)

### New features
- Frames can now play a backend-hosted photo album with the new Photo Album scene/app: pick a folder, choose fit/order/timing, and the frame fetches the current album contents through a share link.
- Several bundled apps and samples now run as scene-contained JavaScript apps instead of legacy Nim apps, including Gallery, Unsplash, Wikimedia Commons, Google Photos, Home Assistant sensor, Weather, Recycle, chart rendering, and AI image/text apps. Existing scenes are migrated where needed.
- The self-hosted admin UI now has a Photos workspace for creating folders/albums, uploading photos up to 250 MiB, browsing thumbnails or list view, selecting files, opening a lightbox, and installing album scenes onto frames.
- Self-hosted Photos storage can use the local filesystem or an S3/R2-compatible object store, with content-hash storage, thumbnails, and per-project library rows.
- MCP/API users get photo-library tools for listing, uploading, moving, deleting, sharing, recoloring, previewing photos, and installing photo album scenes.
- Scene-writing help is now available from the backend/MCP, and AI-generated scenes can include bundled JavaScript app source so generated scenes are more portable.
- When running through the Home Assistant add-on, photo album share routes are available on the frame-facing public API so frames can fetch shared album photos without a browser login.

### Bug fixes
- ESP32 frames with 8 MB boards can decode progressive JPEGs more reliably, and JPEG decoding keeps images sharp instead of degrading quality unnecessarily.
- Immich album mode now includes photos

## 2026.10.12 (2026-10-13)

### New features
- Seeed reTerminal ESP32 frames can now chirp on button presses: the buzzer sounds while a recognized press is held, and uses a lower tone when a press is refused.
- Seeed reTerminal presets now include buzzer wiring by default:
  - reTerminal Sticky: GPIO48 at 4000 Hz.
  - reTerminal E1001/E1002/E1004: GPIO45 at 2000 Hz.
- ESP32 frame settings now support configurable `buzzerPin` and `buzzerToneHz`, including `-1` for disabling the buzzer pin.
- “Preview on frame” now works for sleeping ESP32 frames: previews are queued, pulled on the next wake, and kept until a newer scene deploy replaces them.
- The ESP32 firmware/settings contract now includes buzzer pin and tone settings, so self-hosted backends can provision and manage them.

### Bug fixes
- Fixed Seeed reTerminal E1004 button mapping: the right button and refresh button now use the correct GPIO order.
- Fixed a case where ESP32 preview/deploy scene checksums could be compared against the wrong scene set, especially when preview scenes were active.
- Fixed the deploy/settings drawer for ESP32 frames so a frame boot report is not treated as an “Embedded settings” change.
- Fixed saved ESP32 frame updates so the board’s latest boot information is preserved instead of being overwritten by stale admin UI data.
- Fixed stuck log rate limits: if a Redis rate-limit counter lost its expiry, FrameOS now restores the window instead of blocking frame logs forever.
- Fixed Linux/Raspberry Pi compiled display drivers so driver exceptions stay inside the driver library and are logged instead of wedging later renders.
- Added exponential backoff for repeated immediate driver retries, preventing a broken display driver from spinning every few hundred milliseconds and flooding logs.

### Maintenance
- Added tests for queued ESP32 previews, buzzer settings, deploy progress, stale boot metadata, log rate-limit recovery, driver exception handling, and driver retry backoff.
- Updated ESP32 cloud/device contract fixtures and generated contract code for the new buzzer settings.
- Updated ESP32 documentation for the new buzzer configuration.

### FrameOS Cloud
- Linked ESP32 frames can use the new buzzer pin and tone settings from the cloud-managed frame settings.

## 2026.10.11 (2026-10-12)

### New features

- Immich is now a JavaScript app. Existing Immich scenes are stored as the new `immich` app, while older device runtimes are still sent the legacy `data/immich` form they can read until they update.
- JavaScript apps can now fetch and decode images natively on ESP32 frames; the new Immich app uses this to render photos directly into the ESP32 canvas.
- The admin UI now shows deploy progress from the moment you click an action through the first render. This covers full deploys, fast deploys, admin-API deploys, virtual frames, restarts, reboots, and ESP32 firmware updates.
- Virtual frames now support “set next scene”/scene activation directly: state is applied, the virtual frame renders, and the deployed baseline is updated without needing SSH.
- Fresh Raspberry Pi bootstrap installs and Buildroot SD images now write scene data in the format expected by the FrameOS runtime being installed.

### Bug fixes

- ESP32 Immich rendering is more reliable: connection errors are named, refused connections are retried, album filtering is logged for troubleshooting, and rendering resumes once required service keys arrive.
- Older ESP32 firmware no longer breaks when the backend has already migrated an Immich scene to the JavaScript app; the backend sends each board the scene format its reported runtime supports.
- Imported templates and restored backups that still contain the retired Nim Immich app are migrated automatically.
- Frame sync no longer reports spurious changes just because an older frame reports the retired Immich app keyword.
- Virtual frames no longer fall through to the SSH deploy path when activating a scene, avoiding “No SSH private keys available” failures and lost state.
- Deploy progress now records refused, failed, and cancelled actions instead of leaving the progress bar stuck at an earlier stage.

### Maintenance

- Removed the retired Nim Immich app implementation and updated the generated app lists to use the repo JavaScript app.
- Added shared deploy-progress and retired-app migration contracts, fixtures, documentation, and tests.
- Added backend/API tests for deploy progress, retired Immich migration, ESP32 scene compatibility, and virtual-frame scene switching.
- Updated frontend visual snapshots for the frame settings, debug, and app drawer views.

### FrameOS Cloud

- Cloud-linked frames can show the same deploy/update progress flow from queued action to first render.
- Cloud scene import paths understand retired Immich scenes and migrate them to the JavaScript app.

## 2026.10.10 (2026-10-12)

### New features
- No notable new features were found for this category.

### Bug fixes
- ESP32 firmware update status is more reliable after a restart: when a board boots into a new FrameOS version, the admin UI now treats the update as finished instead of leaving the update state unclear.
- ESP32 boards now cache backend-provided service settings in persistent storage too, so those settings survive restarts before the board can fetch settings again.
- The deploy drawer now tells you when a firmware update check ran and found nothing to install, instead of appearing to ignore the click.
- Self-hosted backends now recognize an update that completed without intermediate OTA logs: if a frame boots on a newer version than the backend last knew, the firmware update row is marked as done.

### Maintenance
- Updated the installer’s default release target to FrameOS 2026.10.10 for fresh installs run directly from the repository.
- Added backend tests for firmware update state after reboot, including unseen ESP32 update completions.
- Updated ESP32 documentation and package metadata for this release.

### FrameOS Cloud
- Linked frames get the same improved firmware-update completion handling when they reconnect after booting into a new version.

## 2026.10.9 (2026-10-12)

### New features

- ESP32 firmware updates now wait their turn if a render is already in progress. The frame finishes rendering first, and the admin UI shows that the update is waiting instead of looking idle.
- The frame list, actions menu, and deploy drawer now show clearer firmware-update states: queued, updating with progress when available, rebooting, failed/stalled, and recently updated to a specific FrameOS version.
- The “Update queued” state now uses an hourglass icon, making it clearer that the frame has not picked up the request yet.
- GPIO button mappings are now included in the ESP32 settings sync. Changes made in the Settings panel can reach an already-provisioned ESP32 frame without relying on USB-console provisioning.

### Bug fixes

- ESP32 OTA updates should no longer fail silently. If a frame restarts on its old version during an update, or an update stops reporting progress for too long, the backend/admin UI now marks it as failed or stalled instead of returning to “ready” or offering another upgrade as if nothing happened.
- Successful firmware updates now leave a short-lived “updated to …” outcome for the deploy drawer, instead of disappearing immediately after the reboot.
- Raspberry Pi release upgrades reported through frame logs now keep better state in the self-hosted backend, including failures that survive a same-version reboot and successful boots that close the update as done.
- Seeed reTerminal E1004 button mapping has been corrected: GPIO3 is `RIGHT`, GPIO4 is `LEFT`, and GPIO5 is `REFRESH`.
- ESP32 settings changes no longer incorrectly imply that a full firmware deploy is required. The signed release firmware receives settings through sync, so ordinary settings/scenes changes are treated accordingly.
- The deploy UI wording is clearer: “Fast deploy” is now presented as “Scenes & settings deploy” where that is what will actually happen.

### Maintenance

- Added backend tests for firmware-update state handling, interrupted OTA downloads, completed updates, and GPIO button settings sync.
- Added/updated frontend visual coverage for firmware-update and deploy UI states.
- Updated ESP32 documentation around flashing, OTA behavior, and related setup details.
- Updated FrameOS editor/WASM package metadata and release versioning.

### FrameOS Cloud

- Cloud-linked frames now report firmware-update progress, queued updates, interrupted updates, and completed updates more consistently.
- If a cloud-triggered firmware update stalls or the frame restarts on the old version, the cloud now surfaces that as a failed/stalled update instead of silently returning to idle.

## 2026.10.8 (2026-10-12)

### New features

- No notable new features were found for this release.

### Bug fixes

- ESP32 frames now remember a scene switch even when the scene was already loaded on the device, so the selected scene remains the frame’s last scene instead of being lost.

### Maintenance

- Updated release metadata, installer defaults, and package versioning for the 2026.10.8 release.
- Updated ESP32 documentation alongside the scene persistence fix.

### FrameOS Cloud

- No user-visible cloud changes in this release.

## 2026.10.7 (2026-10-12)

### New features
- Cloud-linked frames running this release now report their GPIO button pin/label map to the control plane. In Settings, cloud frames can show the buttons currently on the device before you push any button settings.
- The GPIO buttons section now lets you copy a reported on-device button map into an editable list with **Edit buttons**, instead of starting from a blank configuration.
- Cloud frame scene details can now show when an installed scene declares service-key access that has not been granted, and can grant those missing groups without reinstalling the scene.

### Bug fixes
- Firmware update status is cleared more reliably after a Pi has already rebooted into the new FrameOS version, avoiding stale “rebooting into …” messages for a version the frame is already running.
- Color correction and asset color previews now use the device-reported panel for cloud frames, including ESP32 panel names, so palettes and previews match the actual display more reliably.
- The default color auto-fit behavior now matches the runtime more closely: it is enabled by default for color e-paper families, not merely because a panel has any palette.
- New Seeed reTerminal E1004 ESP32 frame setups now include the built-in front-panel buttons instead of configuring an empty GPIO button list.

### Maintenance
- Added tests for firmware update status folding, already-applied update cleanup, cloud enrollment hardware payloads, cloud scene service-key grants, and asset color behavior.
- Updated documentation for asset color profiles and cloud frame hardware/settings reporting.
- Refreshed frontend visual snapshots for the frame settings mobile views.
- Updated FrameOS editor and WASM package metadata for this release.

### FrameOS Cloud
- Linked frames can expose their current GPIO button map in cloud frame settings when running 2026.10.7 or newer.
- Scene management can grant missing service-key access to an already-installed scene.
- Cloud-managed scene pushes avoid an unnecessary extra render when preserving the active scene.

## 2026.10.6 (2026-10-12)

### New features

- Self-hosted backends now show firmware update progress for frames in the admin UI, matching the cloud experience: frame lists, status indicators, deploy drawers, and action menus can show states like “updating firmware”, “update queued”, errors, or verified updates.
- Self-hosted backends now record firmware update status reported by devices: ESP32 OTA log lines and Raspberry Pi upgrade log lines are folded into the frame’s current state.
- The frame API now includes queued command types, so the UI can tell when an update or scene command is already waiting for a sleeping frame.

### Bug fixes

- ESP32 sleeping frames now keep queued scene switches and scene events across deep sleep instead of losing them before the next wake.
- Commands for sleeping ESP32 frames now stay valid long enough to survive until the frame’s next announced wake-up, reducing missed update notifications and other queued actions.
- ESP32 JPEG rendering is more stable: the JPEG decoder was moved off the stack to avoid crashes/resets on memory-constrained boards.
- Immich “Memories” mode now works with Immich 3 by sending the date format the newer API accepts, instead of silently falling back to random photos.
- Scene state persistence now avoids saving values that are still at their defaults, so updated scene/app defaults are not accidentally masked by old saved state.
- Seeed reTerminal E1004 button mappings were corrected: GPIO3 is Refresh and GPIO5 is Right, matching the hardware.
- Firmware update telemetry is no longer treated as deployable frame configuration, so update progress should not make a frame look like it needs redeploying.

### Maintenance

- Self-hosted backends include a database migration to store current firmware update progress on each frame.
- Test coverage was expanded for firmware update status handling, queued command reporting, sleeping-frame command behavior, scene state persistence, Immich memories, and Seeed presets.
- Nim test binaries are now built without optimization for more reliable test runs, and several sleeping-frame tests were fixed.
- Chromium Screenshot app tests no longer wait for a fake browser startup delay, speeding up test runs.
- Documentation was updated for ESP32 firmware behavior, cloud-linked frames, JavaScript apps/code nodes, and API notes.

### FrameOS Cloud

- Cloud now shows running firmware updates consistently wherever a frame’s state is shown.
- Cloud-linked frames can report firmware update progress in the same status vocabulary used by self-hosted backends.

## 2026.10.5 (2026-10-11)

### New features
- ESP32 frames now have a backend command queue. Scene switches, events, deploys, restarts, and firmware/update actions can be queued while a battery-powered frame is asleep and applied when it next wakes.
- ESP32 frames report their active scene and scene state back to the backend, so the admin UI can show the last known state without trying to contact a sleeping frame.
- Deploy status for ESP32 frames is now recorded when the frame actually pulls the new scenes/settings, making sleeping-frame deploys more accurate.
- Self-hosted backends now support personal API tokens from **Settings → API tokens and MCP**. Tokens can be full-access or read-only, expire automatically, can be revoked, and the secret is shown only once.
- Self-hosted backends now expose a Model Context Protocol endpoint at `/api/mcp`, letting MCP-capable clients inspect and manage FrameOS through the same permissions as the web UI. Actions that change frames require explicit confirmation.
- API tokens work for normal self-hosted logins, but are not available through Home Assistant ingress because Home Assistant owns authentication there.

### Bug fixes
- ESP32 button presses that wake a frame now reach the scene they are meant for instead of being lost during the wake/deep-sleep transition.
- ESP32 scene switching during wake now skips the scene being left, avoiding an unnecessary render/action on the old scene.
- Seeed reTerminal E1004 button labels have been corrected: GPIO3 is **RIGHT** and GPIO5 is **REFRESH**.
- ESP32 frames now receive all granted service setting groups from the backend, instead of only a fixed built-in set.
- Read-only API tokens are now consistently blocked from mutating API calls, and API tokens cannot be used to mint more tokens or change account email/password.

### Maintenance
- ESP32 firmware now uses a shared backend HTTP client for its pull requests.
- Added backend migrations for personal API tokens and queued frame commands.
- Added test coverage for API tokens, MCP, ESP32 command queues, deploy acknowledgement, and ESP32 scene state across deep sleep.
- Updated MCP/API/cloud-frame documentation and frontend visual snapshots.
- Updated setup and package metadata for FrameOS 2026.10.5.

### FrameOS Cloud
- No user-visible cloud changes in this release.

## 2026.10.4 (2026-10-10)

### New features

- ESP32 frames now honor custom frame palettes for color e-paper panels, including palettes pushed from either a self-hosted backend or FrameOS Cloud. Dithering and automatic color fitting now use that palette on the device.
- The Assets panel has a new **Default slideshow settings** dialog for choosing the default seconds between images when starting a folder slideshow.
- The photo color editor in Assets now has previous/next navigation, an image position indicator, and **Save & next** for working through a folder faster.
- Single-image actions in Assets are clearer: the button is now labeled **Render image**.
- Frame cards now include a re-render button directly in the card header.

### Bug fixes

- ESP32 firmware now reports an unresolved hostname as a DNS failure instead of treating it as a blocked network request.
- Color palette previews/settings for cloud-connected ESP32 Waveshare panels now map the panel name correctly when the device reports the bare panel key.
- Frame settings layout is cleaner: service-key boxes are shorter, section spacing is more even, and firmware action buttons sit in a dedicated row.
- Workspace drawer links now select and scroll to the frame they refer to.
- Dark-theme cloud/workspace views received visual fixes around frame rows, battery UI, and firmware status.

### Maintenance

- Expanded visual regression coverage for the asset color editor and refreshed snapshots for updated frame, workspace, battery, and cloud views.
- Updated user-facing docs and UI copy to consistently use “color”.
- Fixed the ESP32 host test/build path under stricter POSIX settings.
- Improved hosted cloud deployment automation for release-only follow-up commits.

### FrameOS Cloud

- Linked frames in cloud now show firmware update progress in the frames list while an update downloads, verifies, reboots, or fails.
- Cloud frame list views received small dark-theme visual fixes.

## 2026.10.3 (2026-10-10)

### New features

- Photos can now use per-photo colour profiles stored next to the image, and the Local Image app applies those adjustments during rendering. Palette overrides are also passed through to the panel dithering step so e-paper output can better match a specific photo.
- Frame settings now include frame-wide colour controls, synced to embedded ESP32 frames as live settings so supported firmware can apply them without a reflash.
- The Assets panel now loads one folder at a time instead of walking the whole assets tree, making large photo libraries faster to browse.
- Asset thumbnails can now be requested through the frame admin API instead of pulling originals over SSH, reducing SSH load when browsing images.
- ESP32 frames now push the rendered panel image back to the self-hosted backend after rendering, so the backend’s frame image endpoint can show the latest display even when the board later goes to sleep.

### Bug fixes

- Embedded ESP32 frames that still had a default `.local` host name now replace it with the verified boot IP address, fixing backend image/admin access on networks where the ESP32 does not answer mDNS.
- ESP32 USB logs no longer include large image payloads, and previews are not sent over UART bridges, keeping flashing/debug logs readable.
- USB redeploy flashing now uses the serial port selected in the connect card.
- ESP32-C3 thin-client firmware builds now include the missing colour-setting stub, fixing a link failure when building/flashing that target.
- Clearing frame colour or palette settings through backend sync now sends the cleared value instead of leaving the old setting on the device.

### Maintenance

- Added the database migration and API schema support needed to store frame colour settings.
- Added tests for per-photo colour profiles, dithering/palette handling, folder-based asset browsing, admin-API thumbnails, ESP32 image pushes, and ESP32-C3 firmware stubs.
- Added documentation for asset colour profiles.
- Updated visual snapshots for the frame settings/debug UI changes.

### FrameOS Cloud

- Cloud asset browsing now supports folder-at-a-time loading and per-photo colour profile editing for linked frames.
- Cloud USB flashing/relinking now keeps the selected serial port and filters image payloads out of logs.
- Cloud frame pages can show a live scene preview for supported linked frames.

## 2026.10.2 (2026-10-10)

### New features

- Photos can now use per-photo colour profiles. The Assets panel can save colour adjustments and palette overrides next to an image, and the Photos app applies them when that image is shown.
- New frame-wide colour settings let you tune how drawn images are fitted into your panel’s colour range, with support carried through rendering and display drivers.
- ESP32 frames now push the image they just rendered back to the self-hosted backend, so the backend’s frame image/preview can update even when the frame is asleep or cannot be pulled from directly.
- Embedded ESP32 frames that still point at a default `.local` hostname now replace it with the real boot IP address when they check in, making the backend more likely to reach the frame after DHCP changes.
- The Assets panel now browses one folder at a time instead of loading the entire asset tree at once, which should be noticeably faster for large photo libraries.
- Asset thumbnails for Linux frames with the admin API enabled are now fetched from the frame’s admin API instead of over SSH.

### Bug fixes

- ESP32 USB setup/log views no longer dump large image payloads into the log, and image previews are disabled over UART bridge connections to avoid noisy or unusable transfers.
- SSH thumbnail fetching is now limited per frame, reducing dropped SSH connections when many thumbnails are requested.
- Embedded `.local` host replacement is limited to embedded frames and still requires the reported IP to match the actual boot request unless explicit follow-boot-IP behavior is enabled.
- The self-hosted backend now rejects invalid or non-image ESP32 image pushes and rate-limits repeated pushes.

### Maintenance

- Added a self-hosted backend database migration to store frame colour settings.
- Added tests and documentation for asset colour profiles, folder-scoped asset browsing, ESP32 image pushes, USB log filtering, and embedded boot-IP handling.
- Updated generated display-driver bindings so drivers can receive render palette overrides.
- Updated frontend visual snapshots and release/build tooling for this release.

### FrameOS Cloud

- Cloud-linked ESP32 frames can now provide their latest rendered panel image to the cloud for live preview.
- Cloud frame asset browsing now supports folder-at-a-time loading and photo colour profile workflows.

## 2026.10.1 (2026-10-10)

### New features

- No notable new features were found for this release.

### Bug fixes

- ESP32 USB flashing now waits based on the firmware image’s state partition size, so large-flash boards have time to finish first-boot formatting instead of appearing to fail too early.
- ESP32 USB setup and flashing are more reliable when a board is silent, in download mode, running other firmware, or otherwise not accepting serial data. Stuck USB writes now time out with recovery guidance instead of hanging the whole USB flow.
- ESP32 USB reconnect handling now avoids repeated probe/open/close churn that could reset USB-Serial/JTAG boards or leave the port busy.
- The deploy drawer no longer shows dual USB/JTAG port guidance for reTerminal E1004-style boards that use the same 13.3" panel but only have a single USB-UART port.
- Newly added, not-yet-deployed frames no longer get noisy “Error fetching image” log entries just because the backend cannot fetch a screenshot from them yet. Deployed frames still log screenshot fetch failures.

### Maintenance

- The ESP32 deploy and USB setup UI copy was simplified in several places, including Wi-Fi scan wording, flash layout loading, and reboot messages.
- Fresh installs using the repository setup script now default to this release.
- Editor and WebAssembly package metadata were bumped for the 2026.10.1 release.
- Additional automated coverage was added for ESP32 USB probing, command handoff, serial write timeouts, flashing layout handling, and frame image fetch logging.

### FrameOS Cloud

- ESP32 flashing and relinking from FrameOS Cloud is more resilient when a board drops off USB or stops accepting serial writes.
- Cloud ESP32 flashing now waits longer for first boot when the selected image has a large state partition.

## 2026.10.0 (2026-10-08)

### New features

- Scenes can now react to richer input events across hosts: keyboard, pointer/touch, wheel, GPIO/button actions, and gestures such as tap, double-tap, long-press, and swipe.
- Frame previews now forward pointer/touch and keyboard input into the scene, making interactive scenes easier to test before deploying.
- Linux/Raspberry Pi frames now have input settings for keyboard layout and keyboard grabbing. Supported layouts include US, GB, DE, FR, ES, IT, SV, DA, and NB.
- GPIO buttons can now carry logical roles such as `primary`, `secondary`, `next`, `prev`, `up`, `down`, `back`, `menu`, and `refresh`, so scenes can respond to intent instead of only pin labels.
- Added sample “Keyboard test” and “Touch test” scenes for trying the new input event system.
- Self-hosted backends now store, validate, sync, and back up the new frame input settings.

### Bug fixes

- Saving Settings no longer fails with a 422 error when the settings table contains internal or legacy rows.
- Browser scene previews refresh cached service keys/settings after Settings are saved, so previews use the latest configuration.
- Button event nodes without an explicit action filter now fire on button press only, instead of also firing on release, repeat, or long-press events.
- GPIO button roles now survive frame updates and are included in the generated `frame.json`.
- Invalid keyboard layouts and non-boolean keyboard grab values are rejected before they can be saved to a frame.

### Maintenance

- Added database migration support for the new per-frame input settings.
- Updated event contracts, documentation, generated bindings, and fixtures for the new input event model.
- Added automated tests for input settings, button listener behavior, input state handling, event contracts, and cloud/frame sync compatibility.
- Added end-to-end keyboard and touch scenes plus updated visual snapshots for the frame settings and events UI.
- Updated setup, firmware, WASM preview, and image build tooling for this release.

### FrameOS Cloud

- Cloud live previews now support the newer interactive input path for linked frames.
- Cloud-managed frame settings now understand the new input settings for compatible frames.

## 2026.9.23 (2026-09-24)

### New features

- Frame workspace sidebar now has an **Update all** action for active frames whose only pending change is a FrameOS upgrade. It queues updates one frame at a time and skips frames that already have an update, deploy, or OTA in progress.
- Scene editor now supports inserting a new compatible node into an existing data connection, reconnecting the value through the new node where the input/output types match.
- Scene workspace keyboard shortcuts now work in the workspace editor, including undo/redo after actions like realigning nodes.

### Bug fixes

- Fixed a memory leak in spooled downloaded data and image spool metadata. Frames that frequently fetch uncached content, such as `downloadUrl` on a short interval, should be much less likely to run out of memory or hit the watchdog.
- Fixed scene workspace selection mounting so scene/app routes can correctly select the current scene and keep diagram shortcuts active.
- Improved diagram shortcut scoping so copy, paste, undo, and redo act only on the visible scene.

### Maintenance

- Added regression coverage for spool memory cleanup, diagram history, node picker insertion, and fleet update behavior.
- Updated the installer fallback release to 2026.9.23 for direct script runs.
- Updated FrameOS editor/WASM package versions for this release.

### FrameOS Cloud

- No user-visible cloud changes in this release.

## 2026.9.22 (2026-09-22)

### New features
- Pimoroni HyperPixel 4.0 and HyperPixel 4.0 Square now use the Raspberry Pi kernel’s KMS HyperPixel overlays on every Raspberry Pi model. FrameOS writes to the framebuffer while the kernel handles panel init, backlight, and touch.
- Cloud-managed Linux frames can now accept a display-driver change as a managed setting. When the driver changes, FrameOS runs driver setup so boot config and overlays are applied correctly.
- The scene workspace now opens app editing in a modal, so you can edit an app node without leaving the workspace diagram.

### Bug fixes
- HyperPixel 4.0/Square setups created with the old firmware-DPI path are converted away from that configuration, removing conflicting `dpi_*`, GPIO, and old touch-overlay lines. This fixes cases where the panel could show a fixed pattern instead of the framebuffer.
- FrameOS now prunes incomplete and older release directories while keeping the current release and rollback release, helping small SD/data partitions keep enough room for the next upgrade.
- Disk and upgrade health reporting is more useful: bind mounts are not counted twice in disk totals, and recent upgrade failures such as “not enough free disk space” can be surfaced through metrics.
- Cloud-pushed display-driver values are validated as driver keys, and unsafe/path-like values are refused instead of being persisted.

### Maintenance
- Time zone data was refreshed.
- Cloud-frame setting contracts and fixtures were regenerated for Linux and ESP32, including the new Linux display-driver setting.
- Added coverage for release cleanup, upgrade-space planning, disk metrics, HyperPixel boot configuration, and cloud settings behavior.
- Release packaging and setup metadata were updated for this version.

### FrameOS Cloud
- Linked Linux frames running this release can be switched to another display driver from FrameOS Cloud settings.
- The cloud scene workspace now edits apps in a modal instead of navigating away from the workspace.

## 2026.9.21 (2026-09-21)

### New features
- Scene events now use one shared contract across Raspberry Pi/Linux frames, ESP32 firmware, and the browser preview, making custom events more consistent between real frames and previews.
- ESP32 firmware now has the same scene event dispatcher flow as other frames, improving support for schedules, buttons, driver events, and cloud-triggered events.
- In the scene editor, the frame’s live picture now lives in the Preview drawer.
- Browser previews now pass pointer movement over the canvas to the scene, so pointer-aware scenes behave more like they do on a frame.
- The Scene Store now includes a **Real time** category.
- When more than one scene has an update, the update dialog now offers **Update all scenes (N)**.
- AI-generated JavaScript scene/app code is now guided to be more suitable for ESP32 memory limits.

### Bug fixes
- Clicking **Update** on a single scene no longer updates every scene on the frame.
- Custom event origins, such as schedule or cloud triggers, are now preserved in scene sync comparisons so those triggers are not silently lost.
- Compiled scenes now reliably include event payload definitions regardless of where the backend process is started from.
- Fast deploys now remove stale `all_scenes.json` files left by older releases, avoiding old scene metadata being preferred over the current `scenes.json`.
- The frame admin HTTP server received security and concurrency hardening to avoid sharing request state across worker threads.
- Home Assistant sync now uses the generated scene-change event list, improving active-scene and image updates when frames change scenes.
- Self-hosted development installs now append generated `SECRET_KEY` values to `.env` safely, even when the existing file does not end with a newline.

### Maintenance
- Deploys and SD image generation now rely on `scenes.json` only; the retired `all_scenes.json` payload is no longer produced.
- Added generated event contracts, fixtures, and tests covering Linux frames, ESP32 firmware, the browser preview, and the frontend.
- Hardened release/build pipelines with hashed Python dependency installs, stricter workflow checks, pinned Emscripten checkout, and reduced secret exposure during Buildroot image publishing.
- Fixed CI issues around scene compilation and frontend asset caching, and reduced Nim test sharding overhead.
- Cleaned up shipped TODO/history documents and expanded event-system documentation.

### FrameOS Cloud
- When a frame joins FrameOS Cloud, the cloud can import the scenes that were already running on that frame.

## 2026.9.20 (2026-09-19)

### New features

- Added Raspberry Pi support for Pimoroni HyperPixel 4.0 and HyperPixel 4.0 Square panels, including touch and non-touch variants.
- Improved HyperPixel support on Raspberry Pi 5, including the HyperPixel 2.1" Round display path; touch-capable HyperPixel panels now use evdev input where available.
- Every scene now has a refresh interval as part of its state. Scenes can expose it as the built-in `refreshInterval` control, or assign the `refreshInterval` role to their own public field.
- Virtual frames now accept and store scene refresh interval state, so browser/kiosk previews follow the same state model as physical frames.
- The frame admin UI now shows scene updates more prominently: “Update available” appears over the scene image, and “Update to latest” is available from the scene menu.
- Scene install and update actions now show loading feedback while the scene is being fetched or while an update is still landing.

### Bug fixes

- Store scene cover images are copied more reliably: FrameOS now follows the store’s redirect to its CDN instead of leaving newly installed scenes with blank cover tiles.
- Scene cover redirects are checked at each hop, blocking unsafe targets such as local network, loopback, or metadata-service addresses.
- Release, OTA, precompiled runtime, ESP32 firmware, and SD-card image signature checks now verify that the signature was made for the exact asset being installed or flashed. A signed file renamed as a different version or target is refused.
- Bootstrap installs on Raspberry Pi OS now perform the same stricter release-archive signature checks before installing FrameOS.
- ESP32 OTA verification now also checks the signed asset name, preventing a valid signature for one firmware image from being reused for another.

### Maintenance

- Bundled sample and gallery scenes were updated so they pass the scene linter cleanly.
- Added shared refresh-interval validation and tests across the backend, frontend, WASM preview, generated Nim scenes, the runtime, and virtual frames.
- Added driver tests and ABI checks for the new HyperPixel driver.
- Expanded release-signing tests for precompiled FrameOS downloads, Buildroot SD images, bootstrap installs, ESP32 firmware, and signing tools.
- Updated visual snapshots for the scene workspace and scene list after the new update indicators.
- Updated ESP32 build/test coverage for minisign verification.

### FrameOS Cloud

- Linked cloud frames can see when an installed scene has an update available and update it to the latest version from the cloud.
- Scene install and update actions in the cloud UI now show clearer in-progress feedback.

## 2026.9.19 (2026-09-17)

### New features
- The Add scene drawer has been reorganized: Scene Store browsing and saved/private scenes are now separated, with categorized store shelves and clearer search/paste-a-scene-URL behavior.
- Scene Store entries now show quieter, more consistent thumbnails. Missing, broken, or blank covers fall back to a small picture glyph instead of a loud “No snapshot” style placeholder.
- Self-hosted backends and frame admin pages now treat the FrameOS Scene Store as the main repository listing, reducing duplicate bundled sample/gallery entries while still allowing custom repositories on self-hosted installs.

### Bug fixes
- Active scene labels should no longer disappear after a few minutes or after a sleeping frame wakes up. The backend now remembers the last active scene without a short expiry and can recover it from cached frame state.
- Frame image metadata now includes the active scene when available, helping the workspace update the active scene badge without extra device requests.
- Repository refreshes are now persisted correctly. This fixes stale Scene Store/custom repository listings where cards could keep pointing at removed or renamed preview images.
- Opening the scene picker now refreshes stale templates, repositories, and private cloud scenes instead of keeping old data forever in long-lived browser tabs or Home Assistant ingress panels.
- Slow or unavailable repository providers should no longer hang the scene picker; FrameOS returns cached results and finishes the refresh in the background.
- The active scene shown in the workspace can now catch up from a sync response when the frame list did not already know which scene was showing.
- The header’s “Back to Add scene” flow is preserved more reliably when opening related drawers from the scene picker.

### Maintenance
- Added and updated backend/API tests for active scene caching, image metadata headers, repository refresh behavior, and store catalog handling.
- Updated visual snapshots for the redesigned scene drawer, store shelves, placeholders, and mobile layouts.
- Updated package metadata and setup script references for this release.

### FrameOS Cloud
- Cloud-hosted frame pages now serve the WebAssembly preview runtime from the frames app asset path, so browser-based scene previews can load correctly.

## 2026.9.18 (2026-09-16)

### New features
- Waveshare 10.3" IT8951 e-ink panels on Raspberry Pi now send pixel data in 4 KB SPI transfers instead of byte-by-byte writes. Full-frame refreshes should start much faster on these displays.
- Cloud-linked frames can now receive a display power command and translate it into `turnOn` / `turnOff` events for display drivers that support panel power control.
- Automatically saved app assets are now grouped under `saved/<app>` in the assets folder, with named nodes getting their own subfolder. This makes saved images easier to browse and avoids different apps landing in one flat `saved/` directory.
- The frame metrics API now reports how many samples the backend retains, so the Metrics panel can explain its datapoint count correctly on both self-hosted backends and cloud-linked frames.

### Bug fixes
- New Buildroot SD card images now boot Raspberry Pi boards with the `ondemand` CPU governor instead of leaving the kernel in `powersave`, which could keep boards such as the Pi Zero 2 W pinned at their lowest clock speed.
- IT8951 driver logs now separate the wrapper stage from the controller’s last internal stage, making display-driver troubleshooting clearer.
- Saved assets from JavaScript apps and generated scenes now carry the app keyword correctly, so asset saving uses the new app-based folders consistently.
- The Metrics panel no longer has to rely on a hardcoded retained-sample count, avoiding incorrect explanations when the backend and cloud keep different metric depths.

### Maintenance
- Added tests for IT8951 SPI packing, cloud display-power commands, metrics retention reporting, saved-asset folder selection, and Buildroot boot command-line generation.
- Improved CI resilience by making Nim cache restore best-effort when another job is saving the cache at the same time.
- Updated visual/e2e coverage for admin UI changes and refreshed related snapshots.
- Updated documentation for the IT8951 SPI transfer behavior and boot partition details.

### FrameOS Cloud
- Confirming a pending cloud-linked frame no longer requires the frame to authenticate again.

## 2026.9.17 (2026-09-14)

### New features
- No notable new features were found for this release.

### Bug fixes
- Frames now handle corrupt or partially written scene payloads more gracefully: instead of getting stuck in a fast restart loop with a stale image, the frame can show the startup error, retry, and recover after you deploy the frame again.
- Fast deploys now flush updated `frame.json` and scene files to the SD card before asking the frame to reload, reducing the chance of blank/corrupt scene data after a power loss or watchdog reset immediately after deploy.
- Full deploy/release activation now flushes the staged release before switching `/srv/frameos/current`, so a sudden reset is more likely to leave the frame on the old working release instead of a half-written new one.
- Remote FrameOS deployments now also flush the staged remote release before switching the active remote service release, improving reliability for self-hosted remote-managed frames.

### Maintenance
- Added regression tests for corrupt scene payload recovery and deploy disk-flush ordering.
- Updated installer/release metadata so fresh installs from the setup script target this release by default.

### FrameOS Cloud
- No user-visible cloud changes in this release.

## 2026.9.16 (2026-09-13)

### New features
- The frame’s own admin page now offers **Reboot device**, alongside reload/restart controls.
- FrameOS upgrade progress is now written to the normal frame log from the device runtime, so upgrades started outside FrameOS Cloud can be followed from the local admin UI or a self-hosted backend.

### Bug fixes
- The built-in status screen scene (`system/index`) now loads its snapshot/tile correctly in the backend UI instead of returning a missing image.
- Self-hosted backend sync no longer treats the backend connection fields as frame edits, avoiding false merge conflicts like “Server Host: Backend / Frame: Not set” after a frame is detached or adopted elsewhere.
- When a frame is disconnected from a backend, the previous backend is now told with a clear `server:detached` log message instead of silently losing contact.
- Saving frame settings no longer restarts the runtime just because the admin API and stored config use different spellings/defaults for unchanged display driver options.
- On the frame’s status screen, the **Inputs** row is now hidden when no buttons or input devices are configured, instead of showing “GPIO buttons (none configured)” on frames with no buttons.
- Frame images in the admin UI now keep the last good image visible while loading and show a small spinner, instead of pulsing the whole image.
- Upgrade status logging now replays a recent final status after FrameOS restarts and reports a stalled upgrade if the status file stops updating.

### Maintenance
- Self-hosted backend Postgres support has been withdrawn: the backend dependencies and CI matrix no longer include the Postgres driver. Existing FrameOS installs are expected to use SQLite.
- Built-in app metadata was regenerated so the admin UI matches the bundled app sources.
- CI now checks that generated frontend files are committed when source changes affect them.
- Test coverage was expanded for scene image paths, frame API reboot behavior, backend detach handling, settings-change classification, status-screen input rows, and upgrade status watching.
- Release/version metadata and setup script references were updated for FrameOS 2026.9.16.

### FrameOS Cloud
- No user-visible cloud changes in this release.

## 2026.9.15 (2026-09-12)

### New features

- The on-frame status screen is now available as a built-in scene, and its device facts are cached so it is lighter to show repeatedly.
- The status screen now includes an **Inputs** row, making it easier to see configured input sources on the frame.
- Scene activation from the admin UI now waits for the frame to render before finishing, so previews are less likely to show the previous scene.
- On-device scene images are more useful: the frame can serve cached display images, answer `HEAD` requests for `/image`, copy scene cover images locally, and generate thumbnails.
- Adopted Buildroot frames that are managed only through their own admin API now support more day-to-day management from the backend: assets, fonts, service keys, scene activation, and scene snapshots work without SSH or FrameOS Remote.
- Full deploy and fast deploy now both work for admin-API-only adopted frames by pushing scenes and settings through the frame’s admin API instead of trying to use a shell.
- The on-device admin can apply more settings directly: HTTP/HTTPS listener changes are rebound on save, driver-related changes queue a restart, and timezone, mount, and driver setup work can be queued from the settings save.
- The setup portal now defaults to the admin UI flow.
- The frame admin UI now shows whether FrameOS Cloud is actually driving the frame, and cloud login / cloud management are exposed as separate switches.
- The upgrade card for Buildroot frames now shows the host OS label instead of the release slug.
- The deploy drawer has been expanded for shell-less frames and unsaved changes, with a shared flow closer to the cloud deploy experience.
- Long-running task toasts now include a compact log strip so you can see recent task output without opening the full logs.
- The frame workspace now has improved sidebar and settings navigation for on-device use.
- The battery popover now reports the frame’s wake cadence more clearly.

### Bug fixes

- Adopted Buildroot frames are no longer shown as “remote control disabled” when they are intentionally managed through their admin API.
- Opening the install/bootstrap command for an adopted shell-less Buildroot card no longer switches the existing card away from admin-API management before the new device actually connects.
- When a newly installed device’s FrameOS Remote connects for the first time, the backend now switches that frame to Remote-based deploys at that point.
- Bootstrap scripts for moving an adopted Buildroot frame to a Raspberry Pi OS-style host now write the correct runtime mode for the new host.
- Admin-API-only frames no longer fail full deploys by attempting SSH or Remote operations they cannot support.
- Scene snapshots for admin-API-only frames can now be pulled from the device when the backend does not already have a stored copy.
- Cloud unlink/reset now also clears the local cloud-login switch, so the local admin password becomes available again when cloud login is no longer usable.
- Saving listener settings from the on-device admin now applies changed ports and HTTPS state immediately instead of requiring manual recovery.
- Repeated admin image requests are cached by render generation, reducing slow repeated PNG encoding on higher-resolution frames.

### Maintenance

- Added backend tests for admin-API-only adopted frames, including assets, fonts, service keys, deploys, scene activation, and snapshots.
- Added device/server tests for settings apply behavior, TLS/listener changes, cloud link state, status scene behavior, and upgrade labels.
- Added frontend tests for battery forecasts, frame image refresh, task toasts, shell-less deploy dialogs, workspace surfaces, and settings/apply flows.
- Updated visual test snapshots for the changed frame settings and cloud-store UI.
- Updated documentation around cloud linking, native HTTPS, API behavior, and manual testing.
- Reduced the backend mypy baseline by one entry.
- Updated packaged FrameOS component versions for this release.

### FrameOS Cloud

- No user-visible cloud changes in this release.

## 2026.9.14 (2026-09-12)

### New features

- Linux frames now serve HTTPS directly from the FrameOS runtime. New Raspberry Pi OS installs and Buildroot SD images no longer rely on Caddy for the frame’s HTTPS endpoint, and upgrades disable any old `caddy.service` that could still be occupying the HTTPS port.
- HyperPixel 2.1 Round now uses one device entry and one native driver: `pimoroni.hyperpixel2r`. The former separate “native” variant has been folded into the standard HyperPixel 2.1 Round selection.
- Buildroot frames keep their HTTPS configuration instead of having it forced off by Buildroot defaults. In the frame settings UI, the old “HTTPS proxy” wording has been simplified to “HTTPS”, and the Buildroot toggle is no longer presented as an editable Caddy-style proxy switch.
- Self-hosted backends can now accept browser WebSocket connections more reliably when running behind a trusted reverse proxy that rewrites `Host`, while still checking origins for cookie-based sessions.

### Bug fixes

- HyperPixel 2.1 Round panels now stay dark until FrameOS explicitly turns the display on, avoiding unwanted backlight/display activation during startup or setup.
- First-boot setup now hands the generated `frame.json` to the runtime user, fixing permission problems on newly flashed/setup frames that run FrameOS unprivileged.
- The deploy drawer no longer shows stale FrameOS upgrade lines after a frame upgrades itself through the frame admin UI, cloud, or its own update path.
- Older deploy baselines that predate the explicit server scheme setting are now interpreted correctly, so self-hosted backends and the Home Assistant add-on should no longer show a spurious “Server scheme” pending change on every frame.
- Frame version tracking now follows boot reports from both shell-managed and shell-less frames, so the backend’s “last deployed/running version” view better matches what the device actually booted.
- Frame updates broadcast through the admin UI now include non-secret FrameOS Remote status, so Remote version/capability changes can appear without a page reload.
- Deploy-plan UI updates were tightened up to avoid stale version lines, false-positive diffs, hover display issues, and missed live broadcasts.

### Maintenance

- Prepared the 2026.9.14 release.
- Removed the retired HyperPixel legacy framebuffer driver from release builds and added a database migration for the unified HyperPixel device entry.
- Added runtime listener tests for HTTP, hotspot/setup, and native TLS behavior.
- Added backend tests for Buildroot HTTPS preservation, deploy baseline version handling, server scheme baselines, log validation, WebSocket origin checks, and FrameOS Remote broadcasts.
- Local Pixie source overrides for development builds are now opt-in via `FRAMEOS_PIXIE_PATH`; nearby checkouts are no longer picked up accidentally.
- Updated native HTTPS, Buildroot privilege, cloud-link, ESP32, and manual testing documentation.

### FrameOS Cloud

- Cloud-managed device lists now use the single HyperPixel 2.1 Round device entry.
- Managing the same cloud-linked frame from multiple pages/tabs should merge live setting broadcasts more reliably.

## 2026.9.13 (2026-09-12)

### New features

- ESP32 firmware now includes additional safeguards around OTA updates, provider URLs, asset paths, upload sizes, settings parsing, and schedule catch-up behavior.
- ESP32 builds now validate both the standard and 32 MB flash layouts, improving confidence for larger e-paper boards.
- The beRecycle data app now uses the public RecycleCMS API instead of a scraped secret-based endpoint.
- Scene editing has clearer preview/status feedback and more validation around scene JSON, source editing, scene state, and live previews.
- Frame actions in the admin UI now use more consistent wording: install, deploy, update, sync, and activate are separated more clearly across menus and drawers.
- Frame settings were reorganized into clearer sections, including separate device, connectivity, cloud, account, system, and ESP32 hardware settings surfaces.
- Self-hosted backends now issue time-limited frame bootstrap links. Regenerating frame credentials still invalidates old links, and new bootstrap links expire after 24 hours.
- Self-hosted backends can store and serve a frame server scheme setting, improving how frame URLs are generated in mixed HTTP/HTTPS setups.

### Bug fixes

- Embedded frames using server-side rendering now handle a full render queue more gracefully instead of failing the device render request outright.
- Stale active-scene IDs are ignored for embedded rendering, so deleting or replacing a scene no longer leaves thin-client ESP32 frames stuck on a diagnostic card until another scene is activated.
- Source validation in the app editor is less likely to hang the backend: JavaScript/TypeScript validation runs off the request loop, and Nim validation now times out cleanly.
- Asset listings in the self-hosted backend no longer load every asset blob into memory just to show filenames and sizes, which should make large asset libraries faster and less memory-hungry.
- Uploaded asset paths are validated as relative paths, preventing accidental writes outside the intended asset tree.
- Cloud-linked self-hosted installs now prevent unlinking a cloud identity if that would leave the local user with no password-based way back in.
- Local login is now case-insensitive for email addresses, while still avoiding ambiguous matches if old accounts differ only by email casing.
- AI chat history lookup was tightened so browser-created chat IDs resolve to the stored project-scoped chat correctly.
- Private cloud scene preview images proxied through a self-hosted backend are served with safer headers, including protections for SVG previews.
- Remote shell and terminal websocket handling received timeout and secret-handling fixes, reducing the chance of stuck commands or leaked connection secrets.
- The frame setup script’s fallback release version is now updated during releases, so fresh installs from the standalone script point at the current release.

### Maintenance

- Added many regression tests across scene editing, deploy planning, frame settings, ESP32 firmware helpers, remote execution, upload limits, archive extraction, authentication, websockets, and embedded rendering.
- Added type-checking and lint configuration for the backend, with a baseline gate for future cleanup.
- Release, cross-compilation, npm publishing, ESP32 CI, and Buildroot workflows were hardened with better caching, runner sizing, digest handling, permissions, and artifact verification.
- Docker builds now use the pnpm version declared by the repository package manager setting via Corepack instead of a separately pinned version.
- Timezone data was refreshed.
- Legacy Inky HyperPixel helper files were removed from the vendored tree.
- Prebuilt dependency verification and archive extraction code were tightened.
- Home Assistant sync code received test coverage and small hardening changes.

### FrameOS Cloud

- Cloud-linked users can use improved cloud-side frame and firmware flows, including signed release artifact checks for generated images and firmware downloads.
- Cloud scene sharing and private scene actions were refined.
- Cloud account security now includes stronger session-management flows, such as signing out everywhere.

## 2026.9.12 (2026-09-09)

### New features

- Adopted standalone Buildroot/SD-card frames are more useful from the backend even when they do not have SSH or FrameOS Remote: the backend can use the frame admin API for logs, image access, restart, and reboot actions.
- When adopting a running frame, the backend now writes its access credentials back to the device and restarts FrameOS afterward, so the frame starts reporting to the backend immediately.
- The standalone installer now verifies the downloaded FrameOS release archive before extracting it and refuses tampered or incorrectly signed downloads.

### Bug fixes

- Fixed adopted “keyless” generic cards failing to show images or snapshots after adoption by handing them the backend-generated frame access key.
- Fixed frame adoption state so the sync panel starts clean after a successful adoption, instead of showing already-applied settings as pending changes.
- Fixed local login, cloud-login handoff, and frame log IP handling behind proxies: `X-Forwarded-For` is now trusted only from proxies explicitly listed in `FRAMEOS_TRUSTED_PROXIES`, preventing LAN clients from spoofing rate-limit or boot IP decisions.
- Fixed embedded boot IP updates so an ESP32 frame cannot move its backend `frame_host` to a spoofed address unless the request really came from that address or `embedded.followBootIp` is enabled.
- Fixed frame sync/adoption so a device cannot grant itself backend-owned service credential groups; those permissions remain controlled by the backend.
- Fixed frame JSON import to accept only normal frame settings, with validation and a 16 MB limit. Imports can no longer carry hidden deploy state, status, app lists, or pre-pinned SSH host-key state.
- Fixed websocket broadcasts for newly created or cloud-restored frames so sensitive frame credentials are not sent to every open browser tab.
- Virtual frame image/page URLs now use a view-only `device_config.viewToken` instead of the frame’s full server API key. Existing kiosk URLs using the server API key will need to be regenerated.
- ESP32 firmware now guards against overly deep JSON before parsing scene/settings payloads, reducing the chance of crashes from malformed data.

### Maintenance

- Added tests around adopted-frame restart/reboot behavior, frame import validation, trusted proxy handling, frame sync secrets, release signature verification, and ESP32 JSON guarding.
- ESP32 CI now validates the 32 MB flash layout and uses ESP-IDF ccache to speed up repeated firmware builds.
- Hardened release and snapshot automation by pinning write-token GitHub actions to exact commits.
- Updated visual regression snapshots for the admin UI.
- Updated documentation around cloud linking, cloud-managed frames, security assumptions, and manual testing.
- No notable Home Assistant add-on runtime changes were found.

### FrameOS Cloud

- No user-visible cloud changes in this release.

## 2026.9.11 (2026-09-08)

### New features

- Public scene-store scenes now need per-frame permission before they receive service settings such as API keys. Frame Settings → Service settings shows what a store scene is requesting, and live preview can ask for consent before using those keys.
- Browser Screenshot and RTSP Snapshot apps now refuse unsafe targets before starting Chromium or ffmpeg. Unsupported URL schemes such as `file://` are blocked, and store-origin scenes are guarded before launching external helpers.
- The setup portal now includes a time zone field and a live hostname/admin link, with tighter layout on the frame setup page.
- Self-hosted backends can now fast-deploy to adopted Buildroot cards that have no SSH shell access: scenes and settings are pushed through the frame’s admin API and the runtime reloads on the frame.
- The new-frame/adopt flow is more flexible: frame and backend address fields accept `host:port` and full `http://`/`https://` URLs, and the backend address is prefilled from saved settings.
- Embedded editor loading now uses explicit trusted origins, improving how the editor is opened from FrameOS pages.

### Bug fixes

- Fixed blank-screen/backlight behavior for Pimoroni HyperPixel 2.1 Round frames using the legacy framebuffer driver. The driver no longer depends on the old vendored HyperPixel setup code.
- Reloading a frame admin tool URL directly on the device, such as `/frames/1/assets`, now routes back into the admin UI correctly.
- Adopted frames now keep the device’s HTTP/HTTPS state and web port, avoiding failed write-backs to the

## 2026.9.10 (2026-09-06)

### New features

- On-device JavaScript scene rendering is more bounded: runaway scenes now hit wall-clock, heap, and dispatch budgets instead of hanging the frame or exhausting memory.
- The setup portal is easier to use: it hides the frame’s own setup SSID from Wi-Fi choices, adds a show-password option, shows Internet status, and keeps the “Saved!” handoff visible as the frame joins your LAN.
- The on-device “Add scene” flow can now start with the FrameOS Cloud scene store when the backend is tracking that source.
- ESP32 support now includes a 72×40 SSD1306 OLED panel profile, including dimensions and a matching ESP32-C3 0.42" OLED hardware preset.
- The ESP32 USB workflow in the admin UI has been consolidated into a single connect flow, with board/flash identification used to pick the right firmware image.
- Raspberry Pi bootstrap installs now verify the downloaded FrameOS release signature before unpacking it, and the admin UI flags when the generated bootstrap URL uses plain HTTP.

### Bug fixes

- Thin-client embedded frames no longer get stuck showing the diagnostic card after the previously active scene was deleted or replaced; stale active-scene IDs are ignored.
- ESP32-C3 firmware fixes include a watchdog reset improvement and reduced NVS churn so configuration storage should no longer fill up during normal use.
- Saving device settings with a blank password or secret now means “leave unchanged” instead of wiping the stored admin password, Wi-Fi password, API key, or TLS private key.
- Frame sync no longer offers backend-owned settings such as control mode, Remote agent settings, frame admin auth, or TLS certificate material as values to pull from the device.
- Frame admin repository listings that return malformed/non-array data are treated as empty instead of breaking the listing.
- Frame admin authentication caching was made safer under concurrent requests.
- First-run cloud setup on a self-hosted backend is restricted to local hosts/IPs unless explicitly allowlisted, reducing DNS-rebinding risk before the first user exists.
- WebSocket authentication now uses same-origin cookie sessions only, with Origin checks for browsers.
- Home Assistant sync no longer publishes frames from one project to another project’s MQTT broker when multiple projects configure different brokers.

### Maintenance

- Added release-signing verification helpers and tests for Raspberry Pi bootstrap/precompiled installs.
- Added scene execution fixtures and resource-limit tests to catch interpreter regressions.
- Expanded setup portal, auth, frame sync, embedded firmware, WebSocket, and Home Assistant sync test coverage.
- New frames now receive EC HTTPS proxy private keys instead of RSA keys.
- Updated embedded ESP32 version reporting and firmware contract tests.
- Refreshed manual testing and security tracking docs for the C3, setup portal, OTA, and privilege-separation work.

### FrameOS Cloud

- Cloud-linked frames can use the cloud scene store as an Add scene source.
- The hosted ESP32 flasher has the updated USB connect and board-identification flow.
- The hosted cloud watchdog-reset/flashing flow for ESP32 boards was tightened.

## 2026.9.9 (2026-09-05)

### New features
- No notable new features were found for this release.

### Bug fixes
- ESP32 frames no longer try to restore a scene on the next boot if that scene previously aborted because it ran out of memory, helping avoid repeated failures after a bad or too-heavy scene.
- ESP32 frames with a wiped `/state` now report an empty scene store instead of a stale cached scene checksum, so assigned scenes can be sent again correctly.
- Fixed JPEG rendering for 4:4:4 images on ESP32/Pixie-class devices by clamping decoded pixel values correctly.
- Raspberry Pi / Linux frames now keep `/etc/timezone` in sync even when `/etc/localtime` already points at the right zone. This helps apps and scheduling code that read the text timezone file use the configured timezone instead of falling back to the image default.

### Maintenance
- Added tests covering timezone synchronization when the system timezone is already set.
- Updated FrameOS editor/WASM package metadata and lockfiles.
- Updated manual testing and bench documentation.

### FrameOS Cloud
- Linked ESP32 frames that report an empty scene store are now re-sent their assigned scenes automatically.

## 2026.9.8 (2026-09-05)

### New features

- No notable new features were found for this release download.

### Bug fixes

- SVG-based scene panels now keep the full size of the cell they were given, even when the frame’s render memory budget forces a smaller intermediate raster. This fixes cases like charts or SVG app output appearing tiny and centered with large black borders.
- Hand-written SVGs without a `viewBox` now rasterize correctly at the requested size.
- Timezone changes now keep `/etc/timezone` in step with the timezone set by `timedatectl`, fixing frames that showed the correct `/etc/localtime` but still reported the image’s old timezone through fallback readers.
- Cloud-triggered FrameOS upgrades on frames using the privileged “door” path no longer block the cloud session thread for the whole upgrade. The frame should keep acknowledging commands and heartbeats while the upgrade runs in the background.
- In the admin UI, the ESP32 USB firmware update button no longer jumps around as progress changes from one to two or three digits.
- In the firmware deploy drawer, “Resend scenes & settings” is only offered when there are scenes to resend and they are not already in sync, avoiding unnecessary reloads, e-ink refreshes, and log noise during firmware upgrades.
- SSH key lists fit better in narrow settings and SD-card-builder panels.

### Maintenance

- Added regression coverage for full-size SVG panel rendering, degraded SVG rendering, SVGs without a `viewBox`, timezone file syncing, and non-blocking upgrade scheduling.
- Polished SD image builder and deploy drawer layout behavior.
- Updated FrameOS editor/wasm package metadata and release versioning.
- Improved cloud deployment automation so a docs-only commit after a cloud change does not prevent the deploy from shipping the current cloud code.

### FrameOS Cloud

- You can now link an already-running frame from inside the Add frame drawer.
- Frame-bound claim codes now stay valid for the same lifetime as other claim codes.
- Firmware update nudges are delivered once, like reboot requests, reducing repeated update prompts/actions.

## 2026.9.7 (2026-09-04)

### New features

- The built-in status / “no scenes installed” screen now shows more useful setup details on the frame: the card’s real hostname, IP address, and local access link.
- Frames showing a pending FrameOS Cloud link code now include the code and QR as part of the status screen layout, rather than relying only on a generic overlay.

### Bug fixes

- The FrameOS Cloud link code no longer covers the status screen rows. On landscape displays it sits beside the status details; on portrait displays it appears below them.
- Frames linking to FrameOS Cloud now introduce themselves using their configured name, or the card’s hostname when the image still says “FrameOS Setup”, so cloud enrollment uses a recognizable frame name.
- Cloud-managed frames now clear any leftover queued link-code request and will not keep trying to show or restart a stale setup link code after enrollment.
- Fresh Buildroot / cloud-personalized cards can now apply their configured time zone through the privileged helper, fixing cases where the frame stayed on UTC.
- First-boot setup and upgrades are more tolerant of a busy systemd startup: `systemctl daemon-reload` and service enablement are retried before setup fails.
- `frameos --version`, `frameos -v`, and `frameos version` now print the compiled version and exit instead of accidentally starting another FrameOS runtime.

### Maintenance

- Added automated coverage for the status screen link-code layout, cloud enrollment display names, queued link-code cleanup, privileged time-zone changes, and setup command retries.
- Updated bench/manual testing notes for recent OTA, driver-loading, setup, and free-space validation runs.
- Release housekeeping for FrameOS 2026.9.7.

### FrameOS Cloud

- Re-enrolling a frame now uses the time zone from its bound cloud token, so refreshed enrollments keep the intended local time.

## 2026.9.6 (2026-09-04)

### New features
- No notable new features were found for this release.

### Bug fixes
- Fixed Buildroot-based frame upgrades installed through the privileged update path so release code folders (`drivers`, `scenes`, and `vendor`) are made readable by the FrameOS runtime. This prevents upgraded frames from failing to load display drivers or bundled runtime assets after an update.
- Release service files installed on Buildroot images now get an explicit readable file mode, avoiding permission issues caused by the installer’s restrictive default umask.

### Maintenance
- Added tests to prevent regressions in Buildroot release ownership and file permission handling.
- Updated Buildroot privilege documentation and manual testing notes for the USB/update flow.

### FrameOS Cloud
- No user-visible cloud changes in this release.

## 2026.9.5 (2026-09-04)

### New features

- ESP32 USB flashing in the admin UI now uses the selected board’s flash layout when updating firmware, making it safer to update boards with different partition layouts.
- New Raspberry Pi / Buildroot SD images now keep NetworkManager state and system time-sync state on the persistent FrameOS partition, so Wi-Fi, setup hotspot leases, and clock sync survive the read-only root filesystem.

### Bug fixes

- HDMI framebuffer rendering is more efficient and avoids an extra full-buffer clearing pass, which should make boot/status animations and framebuffer-based displays feel smoother, especially at higher resolutions.
- The animated boot/status screen now starts pacing itself immediately after the first render instead of waiting on the initial default interval.
- Slow devices now keep the boot/status animation moving at least once per second instead of appearing stuck for several seconds between frames.
- Image cache spilling now checks available storage before writing. On ESP32 boards with small state partitions this avoids failed writes and logs a clear “not enough space” refusal instead of treating it as a storage failure.
- Scheduled reboots and restarts no longer fire again if the frame comes back up within the same scheduled minute.
- Interrupted upgrades are now reconciled on startup: if an upgrade status file still says an upgrade was in progress, FrameOS marks it failed instead of leaving the frame/admin UI stuck in an in-progress state.
- Setup hotspot reliability is improved on Raspberry Pi / Buildroot images: NetworkManager’s writable runtime state is persisted, fixing hotspots that appeared briefly and then failed because lease files could not be written.
- Clock sync is more reliable on frames without an RTC. FrameOS now waits for `systemd-timesyncd` to finish syncing instead of restarting it repeatedly, which previously could keep HTTPS/TLS from working after boot.
- Existing Buildroot installs can now add persistent NetworkManager and time-sync bind mounts during setup/upgrade, not only on freshly flashed SD cards.
- SSH access on Buildroot images using Dropbear is fixed by storing the host key on the persistent FrameOS partition instead of the read-only root filesystem.
- Generic FrameOS Cloud / standalone Buildroot images with an enabled-but-unusable legacy agent setting now migrate to the unprivileged `frameos` runtime user correctly instead of staying on root.
- The ESP32 setup portal now keeps the hotspot screen visible during setup, handles hotspot portal requests without requiring an admin login, and backs off Wi-Fi station retries.
- The ESP32 setup portal now shows a more honest password placeholder and only exposes render-mode controls where they apply.
- ESP32 USB flashing and firmware updates now wait for the USB command/log queue, reducing races during flashing from the admin UI.
- The self-hosted backend’s SD image builder now includes the persistent NetworkManager and time-sync mounts in generated images.

### Maintenance

- Added regression tests for scheduled reboot replay prevention, clock-sync behavior, persistent setup mounts, upgrade-status recovery, image spool free-space checks, render pacing, and Buildroot image generation.
- Updated manual bench notes for ESP32 USB flashing, hotspot/setup portal behavior, scheduled reboot behavior, hardware settings, sleep-aware image handling, and privilege-separation fixes.
- Improved Buildroot image build/test coverage around partition setup and persistent state directories.
- Updated FrameOS package metadata for this release.

### FrameOS Cloud

- No user-visible cloud changes in this release.

## 2026.9.4 (2026-09-04)

### New features
- ESP32 self-hosted flashing now uses the same signed stock release images as FrameOS Cloud, selected for the board’s chip and flash layout, instead of building per-frame firmware on the backend.
- ESP32 frames can now receive release OTA manifests and app images through a self-hosted backend, with the device verifying the signed release image before installing it.
- ESP32 frames now poll a live settings endpoint for frame name, refresh interval, rotation, power/deep-sleep settings, time zone, schedule, HTTPS/admin credentials, and scene service settings, reducing the need to reflash for configuration changes.
- Buildroot SD images now run the FrameOS runtime as an unprivileged `frameos` user, with root access limited to specific privileged helper actions.
- Composed Raspberry Pi SD cards now include resolver/network drop-ins during image creation, so first boot has the intended network configuration available earlier.

### Bug fixes
- New Buildroot SD cards now run first-boot display driver setup from the installed release directory with the correct `frame.json`, fixing cases where panel overlays were not applied until rerunning setup from the portal.
- Buildroot cloud-enrollment state written on first boot is now readable by the unprivileged FrameOS runtime, fixing enrollment on images that run as the `frameos` user.
- The FrameOS runtime is now always stamped with the release version, fixing frames that installed an update but reported the previous version and kept being offered the same update again.
- ESP32 OTA on self-hosted backends now serves the bare `-app.bin` OTA image for the device’s layout, not the merged flashing image, avoiding invalid OTA payloads.
- ESP32 boot logs now update the admin UI’s last successful deploy snapshot when a frame boots into a newer firmware version, while plain reboots on the same version no longer look like new deploys.
- Composed SD card generation now writes its temporary user-merge files outside the read-only service root, fixing failures in locked-down/self-hosted composer environments.

### Maintenance
- The self-hosted Docker image no longer carries the full ESP-IDF toolchain at runtime; ESP32 firmware is consumed as release assets instead of being built inside the backend container.
- Buildroot base image manifests were refreshed for Raspberry Pi 32-bit, Raspberry Pi 64-bit, and Raspberry Pi 5 images.
- Added test coverage for ESP32 release flashing, OTA manifests, firmware asset selection, Buildroot privilege setup, and SD image composition.
- Documentation and manual bench-test notes were updated for the Buildroot privilege model and recent SD-card behavior.

### FrameOS Cloud
- ESP32 flashing from FrameOS Cloud now selects the image that matches the board’s flash layout.
- Cloud provisioning is more tolerant of boards running older firmware.

## 2026.9.2 (2026-09-03)

### New features
- ESP32 setup is safer: the provisioning Wi‑Fi access point now uses a per-device passphrase instead of a shared/default one.
- ESP32 firmware releases now include one signed image per supported flash layout, and the backend/browser flasher selects the matching image for the frame instead of always using a generic build.
- ESP32 OTA manifests now include signature data so devices can verify update images before installing them.
- The frame admin UI battery indicator now opens a detailed popup with current charge, recent history, and a battery life forecast instead of just linking to metrics.
- Frame secrets are now treated as write-only in more places: secret values such as API keys, passwords, Wi‑Fi passwords, and private key material are masked or stripped from sync/status payloads and admin UI editing flows.

### Bug fixes
- Bootstrap/install scripts now reject unsupported Linux releases with a clearer message instead of downloading a prebuilt binary that may fail at runtime on older distros.
- The backend now skips precompiled FrameOS releases for host distributions outside the supported release matrix, falling back instead of trying an incompatible build.
- Frame control requests, embedded frame bearer tokens, log uploads, and cloud-login handoffs received stricter authentication and validation checks.
- Asset uploads now reject unsafe relative paths such as `..` segments and enforce upload size limits, preventing accidental writes outside the asset tree and oversized uploads.
- Log uploads now validate authorization before reading the body, cap batch size and line size, and rate-limit requests from a frame key.
- Backend network fetches used for frame operations now block unsafe targets more consistently, reducing accidental or malicious requests to private/internal addresses.
- Home Assistant add-on ingress handling was hardened around trusted ingress/proxy paths.
- AI scene/chat failures shown in the UI are now sanitized in normal mode, while detailed exceptions remain in server logs for operators.

### Maintenance
- Release and cross-build jobs now force HTTP/1.1 when talking to GitHub from affected runners, improving reliability of release builds.
- Prebuilt Nim toolchain downloads are now verified against committed SHA-256 hashes before use.
- Fork pull requests no longer run build/test jobs on shared self-hosted runner caches used by release jobs.
- The WebAssembly preview runtime is packaged from the signed release asset so published packages and previews use the exact runtime built for the release.
- ESP32 firmware size reporting now compares each flash-layout image against the matching baseline.
- Visual test infrastructure was updated, including font availability and new battery-popover snapshots.
- Additional backend, device, ESP32, sync, auth, upload-limit, network-target, and OTA-signing tests were added.
- Documentation and security tracking were updated.

### FrameOS Cloud
- Linked frames in FrameOS Cloud now show the richer battery popup with charge history and battery life forecast.
- Cloud live previews now use the released FrameOS runtime, so previews should better match what frames render.
- Cloud accounts gained more visible security/sign-in improvements, including Google account linking and stronger two-factor/session flows.

## 2026.9.0 (2026-09-02)

### New features
- JavaScript/TypeScript/JSX scene apps now run through FrameOS’s QuickJS-based TypeScript support, so more TypeScript syntax is accepted consistently between the editor, preview, and frame runtime.
- Legacy-compiled scene tags now offer a one-click conversion action where supported, making old scenes easier to move to the current scene format.
- The battery indicator in the frame admin UI now links directly to the battery chart.

### Bug fixes
- TypeScript-heavy scenes, including the Weather scene, should be much less likely to run out of memory during parsing/transpilation.
- ESP32 battery readings are filtered more conservatively, reducing false “1% battery” style drops caused by ADC misreads.
- Battery charts and indicators now ignore known-bad battery samples instead of treating obvious misreads as real readings.
- Metrics charts now draw the data the visible plot can actually show, improving responsiveness with long metric histories.
- Raspberry Pi deploys that need to build QuickJS from source now use the correct archive layout and path, fixing a fallback path that could fail when prebuilts were unavailable.

### Maintenance
- ESP32 firmware size was reduced by moving repeated app config handling into shared code and deduplicating CRC code, leaving more room in OTA slots.
- App dispatch in generated firmware now uses a compact registry table instead of repeated keyword branches.
- QuickJS prebuilts, Docker builds, and deploy tooling were updated for the new TypeScript-capable QuickJS build.
- Added and expanded tests for JavaScript validation, ESP32 battery filtering, deploy planning, QuickJS installation

## 2026.8.44 (2026-08-30)

### New features

- Raspberry Pi/Linux frame deploys now default to the precompiled FrameOS runtime when all scenes are JavaScript/interpreted, making full deploys faster and avoiding source builds for most frames.
- Legacy compiled/Nim scenes are now surfaced more clearly in the admin UI: frames report how many compiled scenes they still have, scene lists and previews warn about them, and deploy/bootstrap messages explain that they need a source build or conversion to JavaScript.
- The scene editor no longer creates new Nim-based code paths by default. New code/app nodes are treated as JavaScript/interpreted scenes.
- Self-hosted backends can now ask the hosted FrameOS Cloud converter to convert a legacy Nim scene to JavaScript from the frame editor, including the editor’s unsaved scene copy.
- SD card / first-boot personalization now supports a Wi-Fi country value, and frame sync tracks Wi-Fi country changes so wireless regulatory settings stay aligned.

### Bug fixes

- JavaScript `format()` now uses the frame’s configured timezone instead of the device’s `/etc/localtime`, fixing incorrect rendered dates/times on frames whose configured timezone differs from the OS timezone.
- Buildroot-based Raspberry Pi images now disable DNSSEC validation through systemd-resolved, avoiding first-boot DNS failures on networks/routers that break DNSSEC responses.
- Pi Zero W / Wi-Fi-only Buildroot images no longer show a misleading failed `network.service` for missing `eth0`; Ethernet setup is skipped when the board has no Ethernet interface.
- Post-boot diagnostics on the boot partition now filter noisy Waveshare transfer debug lines, so the useful boot, network, and FrameOS logs remain visible.
- The apps API now accepts select options written as either plain strings or `{value, label}` pairs, preventing an app with labelled dropdown options from breaking the `/api/apps` listing.
- Scene/template imports and updates now treat missing scene execution settings as interpreted, even if older Nim-looking content is present, instead of silently forcing legacy compiled mode.

### Maintenance

- Added shared cloud-frame command contract fixtures and tests across Linux FrameOS, ESP32 firmware, backend checks, and cloud code to reduce device/cloud command drift.
- Added ESP32 firmware CI checks for the generated cloud contract and continued firmware size reporting.
- Moved legacy per-frame source cross-build validation off the pull-request path; it now runs on main or manually, matching the new precompiled-runtime deploy path.
- Added documentation for JavaScript apps/code nodes, legacy source builds, and Nim-to-JavaScript conversion.
- Updated visual/e2e snapshots and tests for the settings and scene-editor changes.

### FrameOS Cloud

- Cloud-linked users can convert legacy Nim scenes to JavaScript using the hosted converter.
- Scene store versions now keep the whole scene version together, including listing details and images.
- Signed-out visitors on scene store pages now get a path to sign in instead of a dead end.

## 2026.8.43 (2026-08-29)

### New features
- JavaScript apps can now split code across their own `.ts`, `.tsx`, `.js`, `.jsx`, and `.json` files and import them with relative imports like `./helper` or `./data.json`.
- The app source editor now understands those local imports and JSON modules, so multi-file JavaScript apps get better editor validation.
- ESP32 frames get improved deep-sleep power handling, including battery-guard hysteresis and more visible power/settings state for battery-powered setups.
- ESP32 image fetching is now streamed, reducing memory pressure while receiving rendered images.
- Scenes installed from the scene store now remember where they came from and which version was installed, so FrameOS can tell when an installed store scene has an update.
- Battery-powered frames now show their charge in the workspace sidebar instead of only a generic status dot.
- The embedded scene editor now shows a Save / Discard row above the app source editor.

### Bug fixes
- AI-generated scenes no longer store the original prompt in scene settings. Existing stored prompts are dropped when scenes are loaded or exported, so they are not shared in exported scene ZIPs.
- Cloud-managed frame scene previews now load the pinned scene version when a cloud assignment is pinned, instead of always previewing the latest store version.
- The frame memory warning now matches the ESP32 firmware’s cloud-link safety floor, making low-memory warnings more consistent with what the device actually needs.
- JavaScript/TypeScript app error locations are more accurate, especially after type-only code is stripped or when multiple imported files have similar names.
- TypeScript inline type-only imports such as `import { value, type Shape } from './file'` are now handled correctly by the frame runtime.

### Maintenance
- ESP32 firmware diagnostics now report internal RAM in the same terms `malloc()` sees it, plus task stack headroom, making low-memory and stack issues easier to debug.
- Added host-side tests for ESP32 battery/deep-sleep power decisions.
- Added tests around template export/import behavior, scene origin preservation, JavaScript app imports, transpilation, and source-map line mapping.
- Updated JavaScript app runtime documentation to describe multi-file module loading and JSON imports.

### FrameOS Cloud
- You can create personal API tokens and use the hosted FrameOS Cloud MCP server from compatible tools to work with your frames and scenes.
- Cloud scene previews avoid queuing snapshot fetches for sleeping and ESP32 frames.
- Shared scene store links now produce nicer link previews.

## 2026.8.42 (2026-08-28)

### New features

- ESP32 frames that use deep sleep can now wake early from configured GPIO buttons. A button press wakes the frame, delivers the button event to the scene, and refreshes the panel.
- ESP32 deep-sleep behavior has been improved with modem sleep, log draining before sleep, and safer OTA handling while an update is in progress.
- Select fields now support separate stored values and display labels across the editor, scene state fields, app config fields, compiled scenes, interpreted scenes, and the frame’s local control page. In the field editor, use `value | Label` when you want users to see a friendly label while saving a different value.
- Embedded scene editor builds now route in memory, so embedding the editor in another page no longer changes the host page’s URL.

### Bug fixes

- Select options written as `{ value, label }` objects no longer break scene parsing, compiled scene generation, show/hide conditions, or select rendering.
- The admin UI select component now safely renders unexpected non-string labels instead of crashing the editor.
- The frame’s local control page now shows select option labels while still submitting the underlying option values.
- ESP32 memory-pressure logs now include the failed allocation size, free heap, and largest free block, making out-of-memory render failures easier to diagnose.
- ESP32 panel dithering and packing hot paths were optimized for large e-paper displays, which should reduce awake/render time on battery-powered ESP32 frames.

### Maintenance

- ESP32 firmware image size was reduced by about 108 KB, from roughly 93.2% to 90.2% of the OTA slot.
- ESP32 firmware size reporting now demangles Nim symbols on both supported toolchains and breaks size down more deeply by subsystem.
- Added tests for ESP32 deep-sleep wake-source selection and select-field option parsing/serialization.
- Updated ESP32 deep-sleep, cloud-frame, JavaScript app, and firmware-size documentation.
- Release version updated to 2026.8.42.

### FrameOS Cloud

- Cloud scene creation has improved AI prompt handling.
- The cloud scene store now puts your private scenes first.
- Cloud scene previews now better match the target panel.

## 2026.8.41 (2026-08-27)

### New features
- Browser live preview now has a **browser-only asset folder** mounted at `/srv/assets`, with upload, drag-and-drop, folders, thumbnails, delete, and reset options. This makes local-image and slideshow scenes easier to test before copying the same files to a real frame.
- Browser live preview can now opt in to **real-time rendering** for scenes that request faster updates, with FPS/render-rate feedback and batched logs so the admin UI stays responsive.
- ESP32 firmware now reports its planned deep-sleep wake time, next render time, and sleep reason before going to sleep. The UI can show statuses such as “asleep · wakes in 5 min” instead of treating the frame as simply offline.
- Battery-powered frames now get clearer battery indicators in the workspace, frame selector, sidebar, and metrics header when battery percentage metrics are available.
- Queued actions for sleeping cloud-managed frames now explain when the frame is expected to wake and apply pending commands.

### Bug fixes
- Browser preview date/time behavior is more accurate: JavaScript `Date` and `frameos.format` now use the frame’s configured timezone, including DST and half-hour offsets, instead of falling back to the browser’s timezone.
- Sleeping ESP32 frames are no longer shown as misleadingly “last seen just now” when the device has announced that it is intentionally asleep.
- Connected cloud frames are handled more consistently in the workspace status display.
- Cloud frame host labels are safer when no host is available, avoiding UI crashes in host/name fallbacks.

### Maintenance
- Updated FrameOS version metadata for 2026.8.41.
- Added timezone offset tests for the browser/wasm preview runtime.
- Updated wasm preview build tooling and documentation for timezone support and browser asset storage.
- Updated ESP32 documentation for the sleep forecast behavior.
- Updated editor/wasm package metadata.

### FrameOS Cloud
- Linked ESP32 frames that report sleep forecasts now show expected wake/overdue status in the cloud UI.
- Cloud live preview includes browser assets and opt-in fast rendering.
- Editing a scene-store template now keeps the listing’s title/name.

## 2026.8.40 (2026-08-27)

### New features
- The built-in index/status display now includes a clock and an animated HDMI marker, making HDMI/web-only frames easier to recognize as running.
- Waveshare e-Paper support was consolidated around one C driver implementation per panel on Pi/Linux and ESP32. This adds/updates support paths for panels including the 13.3" E and 2.9" V3, and improves dual-chip-select handling for the 13.3" E.
- Waveshare driver debug logging is now available through FrameOS driver debug logs, including panel command/data previews and busy-wait progress when enabled.
- ESP32 hardware presets now include battery ADC wiring for more boards, including TRMNL OG/BWRY, XTEINK X4, Seeed XIAO ePaper Driver Board kits, and Seeed reTerminal E10xx devices.
- First-boot SD/cloud personalization can now install root SSH authorized keys, and the admin settings UI includes SSH key management for supported provisioning flows.

### Bug fixes
- Waveshare panel busy waits are bounded and reported as driver errors instead of potentially hanging a render thread forever.
- Waveshare SPI framebuffer writes on Raspberry Pi/Linux are chunked to avoid kernel transfer-size limits, with a bit-banged fallback if SPI cannot be opened.
- Deploys for Waveshare 12.48" panels no longer try to stage the ePaper-only debug helper, fixing build/deploy failures for that panel family.
- The Waveshare 13.3" E setup now keeps both chip-select GPIOs away from the kernel SPI driver, improving reliability for its dual

## 2026.8.39 (2026-08-26)

### New features
- ESP32 frames can now decode remote images directly from the HTTP socket instead of first holding the whole download in memory or spilling it to storage. Large JPEG/PNG-style image scenes should use less RAM and be less likely to show an error frame on memory-constrained boards.
- Seeed reTerminal E1004 presets now include the three front buttons, battery sensing wiring, the battery-divider enable GPIO, and a default battery policy: deep sleep on battery with 15-minute command check-ins.
- Seeed reTerminal E1001/E1002 presets now include their battery sensing wiring and battery-divider enable GPIO, while leaving the sleep policy for the user to choose.
- The frame Power settings now include a “Battery enable GPIO” field for boards that switch the battery divider on only while sampling, such as the Seeed reTerminal E1004.
- USB provisioning for ESP32 frames can now set `battery_enable_pin`, so generic firmware images can be configured with the same battery wiring as a board-specific build.
- The Metrics panel now labels and explains battery percentage and battery voltage readings when a frame reports them.

### Bug fixes
- Fixed refreshes on the Seeed reTerminal E1004 / T133A01 13.3" panel: the refresh should complete instead of timing out with BUSY stuck, and the second half of the display should no longer show garbage.
- Large image rendering on embedded frames is more robust: when FrameOS has to fall back to a lower-resolution decode, it now avoids allocations that are too large for the remaining contiguous heap.
- ESP32 cloud-frame Power settings are now included in the frame form diff, so edits in that section are no longer ignored or reset by the next sync poll.
- The bundled XKCD sample scene is more selective when reading the RSS feed, making it more likely to find the actual comic image instead of a non-image feed item.

### Maintenance
- ESP32 firmware images were bumped so existing ready builds are regenerated with the new socket image decoding and battery-enable-pin support.
- Added coverage for Seeed reTerminal presets, power-setting preservation, USB provisioning keys, streaming image decode, degraded image decode, and cloud-frame settings

## 2026.8.38 (2026-08-26)

### New features

- ESP32 firmware now exposes the FrameOS serial console over both UART0/USB-UART and USB-Serial/JTAG, so boards with both ports have more connection options.
- The frame admin deploy drawer now explains that the 13.3" ESP32 board can be flashed through either serial port: USB-Serial/JTAG is faster for logs, previews, and scene uploads, while USB-UART works at 115200 baud.

### Bug fixes

- No notable downloaded bug fixes were found for this release.

### Maintenance

- ESP32 build defaults and QEMU defaults were updated to match the new dual-console serial setup.
- ESP32 flashing and cloud-frame documentation/manual test notes were refreshed.
- Editor package metadata was updated for this release.

### FrameOS Cloud

- Cloud browser flashing now accepts the ESP32 board’s USB-UART bridge port as well as USB-Serial/JTAG.
- Firmware release lookups are cached, making cloud flashing less likely to fail because of upstream rate limits.

## 2026.8.37 (2026-08-26)

### New features
- SVG rendering on frames has improved for scenes that use radial gradients.
- Scenes without an explicit execution mode now default to interpreted mode. Imported templates, scene zips, chat-created scenes, cloud restores, and device sync pulls are stamped automatically; scenes that include Nim-only apps, Nim code nodes, or source nodes are still marked compiled.
- Scene execution is now an explicit advanced choice in the admin UI: interpreted is the normal path, and compiled is kept for scenes that need it.
- Admin UI menu labels were clarified, and long-running task toasts now label the button that opens logs.

### Bug fixes
- Home Assistant add-on installs no longer try to use Docker just because an old setting saved “docker” when no Docker socket is available. This avoids failed source builds and lets the add-on fall back to precompiled FrameOS or build-host guidance.
- Frame sync no longer reports scenes as changed only because one copy says `interpreted` and an older device copy has no execution field.
- Uploading a scene zip no longer drops the existing cover image.
- Restoring frame or template backups now normalizes scene execution settings, preventing restored scenes from unexpectedly forcing a compiled build.
- When a JavaScript app returns an SVG that cannot be rendered, the frame now logs a clearer error with likely causes such as unsupported SVG tags or unescaped text characters.

### Maintenance
- Existing self-hosted databases are migrated so stored frame scenes and templates receive explicit scene execution settings where missing.
- Added tests for scene execution inference, migration behavior, frame sync comparison, template import, backup restore, and Home Assistant build-environment selection.
- Added documentation for JavaScript apps and code nodes.
- Updated rendering/runtime dependencies and related visual snapshots.

### FrameOS Cloud
- FrameOS Cloud now supports AI-assisted scene creation and editing in the scene store / My Scenes flow.
- The cloud scene editor and live preview have improved preview logs, scene details, image viewing, install, save, and version dialogs.
- The scene store includes a larger set of generated scenes.

## 2026.8.36 (2026-08-24)

### New features
- Frames using the wpa_supplicant Wi-Fi backend, notably Pi Zero W / ARMv6 images, now send the frame hostname in DHCP requests, so routers and DHCP lease lists should identify the frame more clearly.
- Network troubleshooting is more useful on frames that appear connected but cannot reach the internet: boot snapshots, failed network checks, and `frameos-netdebug.sh` now include resolver/DNS state, routes, DHCP lease details, and `systemd-resolved` status.

### Bug fixes
- SVG gradients now render in memory-bounded row strips through Pixie instead of FrameOS re-rendering XML bands. This should reduce out-of-memory render failures and visual banding on memory-tight ESP32 and large e-ink setups, especially scenes/apps with gradient SVG backgrounds such as Weather.
- Pi Zero W / ARMv6 images now feed DHCP DNS servers to `systemd-resolved`. This fixes frames that received an IP address and route but failed lookups with “Temporary failure in name resolution,” then fell back to the setup hotspot.

### Maintenance
- Added render tests for SVG gradient paint strips, including the Weather stacked scene and direct rendering into an existing canvas.
- Expanded network backend tests around resolver diagnostics and DHCP handling.
- Updated ESP32 memory documentation and refreshed build/package metadata.

### FrameOS Cloud
- No user-visible cloud changes in this release.

## 2026.8.35 (2026-08-23)

### New features
- ESP32 frames with enough PSRAM now render with a full RGBX canvas instead of a 16-bit canvas, improving colour fidelity on boards where it fits.
- The FrameOS status screen now shows the three squares in the FrameOS mark in colour on colour-capable displays.
- The live preview UI now has a JSON editor for JSON state fields and a clearer “Download PNG” action.

### Bug fixes
- Gradients on e-paper panels should show less Floyd–Steinberg banding, especially in smooth skies and other subtle colour transitions.
- ESP32 image decoding now respects both total free PSRAM and the largest contiguous free block, reducing out-of-memory failures and unintended low-resolution fallback renders.
- ESP32 frames now log when a render had to be degraded to a lower decode resolution, making “soft” renders easier to diagnose.
- JPEG images using `cover` scaling are decoded closer to the cropped area needed for the panel, reducing memory use for large photos.
- Adding a Raspberry Pi frame over SSH no longer loses the password when the connection string is entered as `user:pass@host`, including passwords containing `:` or `@`.

### Maintenance
- ESP32 firmware builds were bumped so generated firmware and OTA images include the rendering and memory fixes in this release.
- ESP32 memory documentation was expanded with the current canvas, decode-budget, and PSRAM behaviour.
- Rendering and backend tests were updated for the new dithering, ESP32 memory layout, and SSH connection-string handling.
- Bundled rendering dependencies were updated.

### FrameOS Cloud
- After signing in, FrameOS Cloud now lands on `/frames`.
- Cloud live preview now separates “Save to images” from “Download”.
- Store previews can fall back to the first gallery image when the primary preview image is missing.

## 2026.8.34 (2026-08-22)

### New features
- ESP32 frames now receive the frame’s IANA time zone and a compact DST data slice from the backend, both in newly built firmware and during settings polls. Schedules, scene time, and JavaScript `Date` handling can stay aligned with local time through DST changes.
- ESP32 frames without a loaded scene now show a proper FrameOS status screen instead of the old demo screen, including frame name, panel size, network/setup hotspot state, backend or cloud management state, and version.
- Raspberry Pi framebuffer displays can now report their real detected size after startup, including when the framebuffer appears late. FrameOS can fold that detected size back into the frame config so scenes render at the correct resolution on later renders and boots.
- The built-in status/system screens scale fixed-size UI elements for larger HDMI panels, making setup and system information more readable on high-resolution displays.
- SD-card cloud personalization can now include a `time_zone`, and the frame name from the card is also applied as the device hostname. This helps newly flashed cloud-managed cards come up with the right local time and a unique `.local` name on the network.
- The frame admin/workspace UI received routing and mobile layout updates, including direct frame workspace URLs and cleaner small-screen workspace/search layouts.

### Bug fixes
- ESP32 schedule matching no longer relies only on a flat current UTC offset when newer firmware has time zone data available, avoiding incorrect behavior around DST transitions.
- ESP32 fallback/status rendering no longer changes just because a render counter advanced, reducing unnecessary e-ink refreshes when nothing meaningful changed.
- Frames booted from generic cloud SD images are less likely to stay at the default `800×480` configuration on larger framebuffer displays once the actual panel geometry becomes available.
- Cloud enrollment from first-boot personalization now preserves the pending frame name and time zone so they can be applied locally after enrollment.
- First-boot cloud personalization now documents and reports `time_zone` as a recognized key instead of treating it as unknown.

### Maintenance
- Added backend and Nim tests for compact time zone slices, aliases, DST transition slicing, and fixed-offset zones.
- Added tests for first-boot cloud personalization with time zone and hostname handling.
- Added display-detection tests and driver plumbing for drivers to report detected display size back to the host.
- Updated visual regression snapshots and end-to-end coverage for the workspace, frame install flow, cloud frames workspace, and store layouts.
- Updated cloud frame documentation and manual testing notes.

### FrameOS Cloud
- Cloud-managed frames can now be addressed with direct `/frames/<id>` workspace URLs.
- The cloud scene store now has tabbed browsing, and the frames page has been consolidated.
- Mobile cloud pages have improved header/menu behavior and a more compact search layout.

## 2026.8.33 (2026-08-21)

### New features
- Runtime/device: added a `frameos set-display` command to patch display device, dimensions, rotation, VCOM, and upload URL into `frame.json`.
- Backend/API: added a Cloud API route for per-frame telemetry enabled state.
- UI: polished Cloud account pages with clearer activity feed frame names, improved tab order, and updated signup copy.

### Bug fixes
- Runtime/device: Buildroot first-boot cloud personalization can now apply display settings without requiring Python on the image.
- Deployment/device: Buildroot images now disable systemd-resolved DNSSEC validation on frames, avoiding first-boot network checks failing behind consumer routers that break DNSSEC responses.
- UI: fixed duplicate favicon injection on Cloud account pages.

### Maintenance
- Refreshed Buildroot base image manifests for Raspberry Pi 32-bit, Raspberry Pi 64-bit, and Raspberry Pi 5 images.
- Frontend: moved generated Kea logic types inline into logic files and updated `kea-typegen`.
- CI: Nim test shards now run test files in parallel and cache compiled assets/Nim caches to speed up pull request testing.
- Added and updated tests for display patching, Cloud telemetry routing, shared SPA asset paths, SD image builder behavior, and UI snapshots.
- Updated Cloud backup scripts, example environment, and documentation.

## 2026.8.32 (2026-08-20)

### New features
- Cloud accounts can now enable optional two-factor authentication with TOTP, passkeys, and recovery codes; passkeys can also be used during sign-in and re-authentication.
- Cloud now requires recent re-authentication before sensitive device access changes, including granting or revoking linked device access.
- Added a per-frame Activity view and API so operators can review recent frame audit events.
- Adding cloud frames is simpler: frames can show a link code on the panel for claiming, first enrollment can auto-confirm, and approvals can reuse a two-hour approval window.
- Added backend/API support to adopt a running standalone frame into a managed backend by importing its local config and scenes, then writing backend credentials back to the frame.
- Cloud frame actions now use canonical cloud routes for render, restart, reboot, and rename, giving one UI for both local and cloud-managed frames.
- Schedules can now include automatic reboot entries.
- Frame settings now accept JSON-like `frame.json` input, preserve admin payload data more safely, and support cloud hardware setting batches.
- ESP32 rendering now uses a 16-bit canvas and streamed packers, enabling 1200×1600 renders on 8 MB PSRAM devices.
- Added ESP32 support for the Seeed reTerminal E1004 / T133A01 13.3-inch Spectra 6 panel preset.

### Bug fixes
- Cloud revoke actions now resume correctly after `/login/reauth` instead of being dropped.
- ESP32 large-panel rendering uses substantially less memory, reducing out-of-memory failures and unexpected device resets during full-frame renders.
- Frame adoption now validates admin login and reachability before creating a backend frame, and cleans up if credential write-back fails.
- Sensitive link tokens are redacted in more places before being surfaced in logs or UI-facing data.
- Cloud asset write routes now consistently enforce recent-auth behavior for mutating operations.

### Maintenance
- Refreshed Buildroot base image metadata for Raspberry Pi 32-bit, Raspberry Pi 64-bit, and Raspberry Pi 5 targets.
- Moved compute-heavy CI and release jobs onto the self-hosted EPYC runner pool, while keeping rendering-sensitive visual tests on GitHub-hosted runners.
- Buildroot CI now supports top-level parallel package builds while keeping per-package `BR2_JLEVEL` at full CPU capacity.
- Updated cross-build runner selection for amd64, armv6, armhf, and arm64 targets.
- Added database migrations for two-factor authentication, frame audit indexing, and session recent-auth tracking.
- Expanded integration and unit test coverage for two-factor auth, re-authentication, frame activity, frame enrollment, standalone adoption, schedule events, and Buildroot build behavior.
- Updated cloud and device documentation, ESP32 memory notes, and manual testing checklists.

## 2026.8.31 (2026-08-19)

### New features
- AI scene saving can now fork an existing scene instead of creating an orphaned copy, preserving the scene’s relationship to the original when edits are made from chat.

### Bug fixes
- Embedded thin-client rendering now dithers packed panel bitmaps, reducing banding in gradients and photos across 1bpp, grayscale, BWYR, 7-color, and Spectra 6 e-ink formats.
- Spectra 6 bitmap packing now avoids emitting the panel’s unused palette index.
- Cancelling or terminating an embedded firmware build now sweeps the full build process group, preventing leftover compiler processes from consuming CPU or interfering with later builds.

### Maintenance
- Added cleanup tooling for duplicate scene copies left behind by earlier AI save behavior.
- Improved Deploy E2E SSH CI performance by caching the SSH target image more effectively, using a Redis service container, and allowing cross-compile tests to use available CPU cores.
- Added tests covering embedded bitmap dithering, firmware build process cleanup, SSH target image tagging, and AI scene forking behavior.

## 2026.8.30 (2026-08-18)

### New features
- Cloud-managed Pi/Linux frames can now save additional settings from the UI/API, including flip, global error behavior, QR control code, metrics interval, max HTTP response size, asset saving, and timezone updater settings.
- Cloud settings saves now gate newer settings by the frame’s reported FrameOS version and show a clearer “update the frame first” error when firmware is too old.
- Cloud asset uploads now use chunked transfers, improving reliability for larger files and slow links; Linux cloud frames use larger chunks, while ESP32 cloud frames keep smaller device-friendly chunks.
- The runtime now supports offset-addressed cloud asset upload chunks, so retried chunks overwrite the same byte range instead of duplicating data.
- Cloud store and repository reads now use shared cache handling for faster, more edge-cache-friendly browsing and downloads.

### Bug fixes
- ESP32-C3 frames no longer count every failed render as a PSRAM rescue event.
- Setting `metricsInterval` to `0` now correctly keeps metrics disabled instead of falling back to the 60-second default in backend-generated config and runtime config loading.
- Disabled metrics now stay disabled while the runtime keeps checking for future settings changes, instead of only evaluating the interval once at startup.
- Cloud root redirects no longer get stuck in browser caches.
- Cloud-generated public URLs no longer use internal server-only addresses, fixing links in proxied or containerized deployments.
- Cloud scene saves no longer repeatedly fork or republish unchanged store scenes due to sanitized scene JSON differences or stale origin metadata.
- Cloud store scene installs no longer create perpetual “update available” badges caused by cloud-only origin/version bookkeeping.
- Cloud scene persistence now serializes concurrent saves for the same frame to avoid duplicate private scene copies.
- Cloud asset chunk uploads now reject gaps, clean up stale partial uploads, and keep writes scoped to the configured assets directory.

### Maintenance
- Added coverage for cloud public-origin handling, cloud frame settings, cloud scene persistence, cloud asset sync/uploads, store caching, and runtime asset chunk helpers.
- Updated FrameOS Cloud documentation for the new cloud frame settings and asset upload behavior.
- Updated editor and WASM package metadata for this release.

## 2026.8.29 (2026-08-17)

### New features

- FrameOS Cloud now serves the bundled FrameOS font catalogue and font files, so the cloud scene editor can offer the same built-in fonts as self-hosted installs.
- Cloud-connected frames can now use **Assets → Sync fonts**, with streamed progress while fonts are copied to the frame.

### Bug fixes

- ESP32 thin-client firmware now reserves its framebuffer at boot, reducing out-of-memory failures on PSRAM-less boards such as ESP32-C3 devices.
- ESP32 status JSON now reports the actual board target/module instead of hardcoded ESP32-S3 details, making device diagnostics more reliable.
- Failed embedded fast deploys now include the largest available internal heap block in their status context, making memory fragmentation and framebuffer allocation failures easier to diagnose.
- The Assets panel now explains why **Sync fonts** is unavailable instead of silently hiding or disabling the action.

### Maintenance

- Added generated font manifest tooling and tests to keep the cloud font catalogue aligned with the fonts shipped in the repository.
- Added cloud API and frontend tests for font catalogue access and font sync progress streaming.
- Added ESP32 board/framebuffer host tests covering board target reporting and framebuffer reservation policy.
- Updated cloud backup documentation to record the store bucket lock as enabled.

## 2026.8.28 (2026-08-17)

### New features
- No notable changes were found for this category.

### Bug fixes
- Runtime/device: Drivers that request an early retry are now called back with the already-rendered frame instead of forcing a full scene re-render, avoiding repeated app work such as HTTP fetches or image generation while a display driver is waiting for hardware readiness.
- UI/cloud frames: Cloud-managed frame settings now show only the settings the cloud can actually save, preventing edits to unsupported fields that would cause settings pushes to be refused.
- UI/workspace: Cloud frame settings navigation now only includes sections that are actually rendered, avoiding dead settings links.

### Maintenance
- Added runner-loop tests covering driver retry callbacks without scene re-renders.
- Added shared SPA tests for cloud frame settings visibility and workspace surface allow-lists.
- Updated cloud frame documentation and related project notes.
- Updated TypeScript, ESLint, and package metadata for the cloud UI/editor/WASM workspace.

## 2026.8.27 (2026-08-17)

### New features
- Added S3/R2-compatible object storage support for FrameOS Cloud blobs, including scene images, store assets, and frame preview images.
- Added deployment backup and sweep tooling for cloud object storage, including rclone examples and systemd timer/service files.
- Added a browser-based ESP32 release flasher flow for blank boards, with USB provisioning of frame settings after flashing generic release firmware.
- Added backend provisioning plans for ESP32 release firmware so stock generic images can be configured without building a per-frame firmware image.
- Added ESP32 SD-card font sync: embedded frames with mounted storage can now receive bundled and uploaded `.ttf` fonts through the frame asset API.
- Added runtime support for drivers to request an earlier render pass, allowing display drivers to retry soon after hardware becomes available instead of waiting for the normal scene interval.
- Added cloud frame preview notifications from the runtime so FrameOS Cloud can refresh previews after new scene snapshots are saved.

### Bug fixes
- Fixed object-store backfill deadlocking on its own database connection.
- Fixed framebuffer startup on devices where `/dev/fb0` exists before a valid display mode is available; FrameOS now treats zero-sized modes as not ready and retries with backoff.
- Fixed a potential local admin lockout: local password login is restored when cloud login is no longer available or a cloud link is reset.
- Fixed generic Buildroot release images so the remote agent ships disabled until a backend adopts and configures the frame.
- Fixed embedded asset sync behavior: frames without an SD card now report a clear error, and virtual frames no longer attempt unsupported font sync.
- Fixed asset thumbnail generation to use PNG thumbnails that fit within 320×320, preserve aspect ratio, avoid upscaling, and keep transparency.
- Fixed image responses to serve the image’s actual content type instead of forcing the wrong type.
- Fixed retained object conflicts in the cloud object store to return `409 Conflict` instead of `403 Forbidden`.
- Fixed release driver code generation so generated Nim modules import the render-hint symbols they use.

### Maintenance
- Added tests for generated Nim driver imports, shared-driver ABI safety rules, embedded release flashing, object-store behavior, image thumbnailing, frame preview sync, and cloud hub protocol behavior.
- Added database migrations for cloud object storage metadata and watched frame preview tracking.
- Updated cloud deployment, backup, operational runbook, cloud frame, cloud link, and Buildroot privilege documentation for the new storage and provisioning flows.
- Updated Buildroot image tooling and tests for release-image defaults and precompiled artifact handling.
- Refined embedded firmware build locking and release firmware metadata for ESP32 generic images.
- Updated package metadata and lockfile entries for the cloud apps, editor, and WASM packages.

## 2026.8.26 (2026-08-16)

### New features
- Embedded ESP32 firmware builds can now use `FRAMEOS_EMBEDDED_BUILD_ROOT` to keep ESP-IDF build directories on a persistent volume, reducing rebuild time after container or Home Assistant add-on restarts.
- Added Buildroot privilege documentation covering the host/container permissions needed to generate SD images.

### Bug fixes
- Retired the unsafe `shared` and `shared-scenes` compilation modes. Frames that still have those legacy settings now build as `static`, avoiding scene `.so` runtime crashes while preserving compiled scenes and drivers in a single executable.
- Buildroot SD images created with legacy shared compilation settings are now compared after normalization, preventing unnecessary 1–2 GB image rebuilds when the effective mode is still static.
- Precompiled FrameOS deploys no longer expect or copy scene shared libraries; only driver libraries are shipped alongside precompiled binaries.
- Cross-compiled binary ZIP downloads no longer include obsolete scene shared-library artifacts.
- Embedded firmware build logs now survive very long Ninja output lines and unterminated trailing lines, so the real build error remains visible.
- Cancelling or timing out an embedded firmware build now terminates the spawned process group instead of leaving Ninja/compiler processes running in the background.
- Deployment planning now gives clearer fallback messaging when precompiled FrameOS cannot be used and a source build is required.

### Maintenance
- Updated tests for the simplified compilation-mode matrix, precompiled builds, Buildroot image staging, cross-build artifacts, and embedded firmware build handling.
- Removed generated shared-scene fixtures and the shared-scene library build tooling.
- Hardened the Nim driver shared-library ABI by passing log/event payloads across the boundary as serialized text and avoiding cross-runtime reference ownership.
- Updated analytics consent wording in the cloud auth UI.
- Refreshed cloud/Buildroot documentation and internal todo tracking.

## 2026.8.25 (2026-08-16)

### New features
- The Render SVG app now supports SVG `<text>` rendering, using fonts from the frame’s assets folder when `font-family` matches and falling back to the default font when it does not.
- The runtime upgrade command now supports `frameos upgrade --no-reboot` for operators who want to stage an upgrade that requires a reboot without rebooting immediately.

### Bug fixes
- OTA upgrades that require a reboot now schedule one automatically, so frames do not stay on the old running binary after the new release has been staged.
- Backend static asset requests now return real 404 responses instead of the app shell, preventing stale browser tabs from failing with misleading dynamic import errors after an upgrade.
- The web flasher now reports when its browser-loaded flashing code chunk is gone after a deployment, helping users refresh instead of seeing a generic flashing failure.
- Buildroot Raspberry Pi images now enable memory cgroups in the boot command line from first boot, avoiding an extra reboot before FrameOS service memory limits can apply.
- SVG banded rendering now preserves whitespace needed by SVG text, keeping text rendering consistent with full SVG rendering.

### Maintenance
- Refreshed Buildroot base image manifests for Raspberry Pi platforms.
- Updated the Buildroot base image publishing workflow to build all platforms by default, resolve the target version once per run, and commit the manifest after platform builds finish.
- Added tests and snapshots covering SVG text rendering, font-family resolution, upgrade reboot behavior, static asset 404 handling, and Buildroot image boot settings.

## 2026.8.24 (2026-08-16)

### New features
- Added pending command visibility for frames, including a shared workspace panel/API shape for cloud and self-hosted control planes.
- Added cancellation for queued ESP32 OTA update requests before they reach the device.
- Added ESP32 power settings in Frame Settings, including deep sleep behavior, wake check interval, battery sense GPIO, and battery voltage divider.
- Improved cloud frame enrollment/provisioning so scene setup is synchronized during claim/enroll/confirm flows.
- Added UI controls for AI chat model and reasoning-effort overrides in settings.

### Bug fixes
- Fixed Buildroot OTA upgrades failing when `frameos setup` tried to write systemd files on the read-only root filesystem.
- Fixed Buildroot upgrades needlessly rewriting or downgrading service units by preserving the installed service configuration first.
- Fixed FrameOS service exit metadata recording by escaping systemd `%` specifiers correctly, so last-exit fields are written as intended.
- Fixed a native Inky driver crash risk by avoiding ownership of host-allocated images when rendering panel-sized images.
- Fixed hosted cloud deployments after releases so the cloud UI/runtime is updated after release artifacts are published.

### Maintenance
- Added backend tests for pending embedded OTA command visibility and cancellation.
- Added Buildroot image tests to ensure staged and installed service units stay byte-identical.
- Added setup tests for read-only mount handling and service exit metadata formatting.
- Expanded cloud integration and UI tests around frame enrollment, command queues, SD image building, and add-frame flows.
- Updated deployment documentation for the cloud release/deploy workflow.

## 2026.8.23 (2026-08-16)

### New features

- Cloud accounts now include data export and account deletion options from the account security area, backed by new backend/API endpoints.
- FrameOS Cloud now includes legal imprint, privacy, and terms pages with a shared legal footer in the public UI.
- Cloud signup, password reset, Google auth, and related auth flows can now use Turnstile checks to reduce automated abuse.
- The Cloud scene editor chat can work directly with frame scenes, render-check generated edits, and display richer Markdown responses.
- The SD image builder now requires an explicit target board/platform instead of guessing, helping operators choose the right Raspberry Pi image.
- Cloud operations gained production-focused tooling: `/healthz`, blue/green zero-downtime deploy scripts, backup/restore-drill tooling, and uptime monitoring.

### Bug fixes

- Raspberry Pi 5 / CM5 Buildroot images now enable the KMS framebuffer overlay so `/dev/fb0` is available for framebuffer-based displays.
- The framebuffer runtime no longer crashes when framebuffer metadata is missing or not ready during startup; it logs the issue and avoids rendering into an unavailable device.
- Cloud analytics/logging redaction was tightened so credentials and private content are not sent to analytics, including service-setting secrets such as Home Assistant tokens.
- Cloud enrollment now logs boot-time claim-token attempts and skipped enrollment states, making failed or expired enrollments easier to diagnose.
- Cloud deployment handling now treats drained systemd instances as successful shutdowns and clears failed unit state before switching traffic.

### Maintenance

- Removed the legacy ImageMagick runtime path: new deployments and Buildroot images no longer install ImageMagick, and frames now use Pixie as the only image engine.
- Dropped the `image_engine` frame field from the backend model, API schemas, cloud backup restore allowlist, runtime config, and database schema.
- Refreshed Buildroot base image manifests for Raspberry Pi 32-bit, 64-bit, and Pi 5 targets.
- Expanded Cloud CI coverage to include all inputs used by the deployed Cloud bundle, including the Cloud frontend, shared frontend code, and wasm/runtime sources.
- Added and updated tests, visual snapshots, deployment docs, backup docs, restore drills, and operational runbooks for the Cloud service.

## 2026.8.22 (2026-08-15)

### New features
- Cloud-managed frames now show pending FrameOS upgrades in the dashboard/deploy change indicator, including the device version and latest published release.
- Runtime/device upgrade progress is now reported back through cloud logs by watching the device upgrade status file, including terminal outcomes after reconnects.
- Embedded USB firmware updates can also push the current scenes to the device after flashing, so one USB update can bring firmware and content into sync.
- Cloud add-frame/deploy flows now include dedicated SD image and USB relink UI components, including support for re-downloading a generated SD image.

### Bug fixes
- Cloud settings pushes that do not change any frame settings are now acknowledged without rewriting config or reloading the runtime, avoiding unnecessary e-ink flashes and render churn.
- FrameOS upgrade downloads now use the built-in bounded HTTP downloader, avoiding failures on systems where external `wget` lacks TLS support.
- FrameOS favicons now pick icons based on the browser/tab color scheme and local vs hosted context, improving visibility in dark browser chrome.
- Cloud store scene installs now preserve published scene IDs, fixing blank scene tiles and duplicate/private scene saves after adding catalog scenes.
- The unsaved changes drawer now stays open with a saving spinner while cloud saves are in progress, and only closes automatically after a successful save.
- Change indicator tooltips now name the pending change, such as a FrameOS upgrade, instead of only showing a generic “Undeployed changes” label.

### Maintenance
- Added tests for cloud frame change details, cloud deploy dialogs, SD image builder behavior, favicons, no-op settings detection, upgrade status logging, hub verbs, and bounded file downloads.
- Refactored cloud add-frame UI into reusable SD image and USB relink components.
- Updated deployment scripts and deployment documentation for the cloud app.
- Updated editor and WASM package metadata for the release.

## 2026.8.21 (2026-08-14)

### New features
- Cloud chat now streams responses and can use FrameOS app/scene context and tools to help cloud users build or modify scenes more interactively.
- Added a `path` field type across app schemas, the editor UI, and Nim code generation, including a dedicated asset/path input for fields that reference local files.
- Added ESP32 power-management settings for battery/deep-sleep setups, including deep sleep on battery, wake check interval, battery ADC pin, and battery divider support in firmware defaults and live device settings.
- The SD image builder now uses consolidated Raspberry Pi targets: `raspberry-pi-32`, `raspberry-pi-64`, and `raspberry-pi-5`, covering older 32-bit Pi boards, unified 64-bit Pi boards, and Pi 5/CM5.
- Cloud SD image personalization now supports an explicit root-login/root-password choice during image creation.

### Bug fixes
- Live ESP32 settings polling no longer overwrites console-provisioned battery and wake-check settings unless those values are actually configured in the backend.
- Firmware and SD image listings now recognize the new Raspberry Pi SD image asset names, so cloud and self-hosted update flows can show the current consolidated targets.
- Legacy Raspberry Pi platform keys and aliases, such as older Zero W and Zero 2 W selections, now normalize to the new consolidated SD image targets instead of failing as unsupported.
- First-boot cloud personalization now recognizes `root_password` and reports the full supported key list when a cloud config file contains only unknown keys.

### Maintenance
- Refreshed Buildroot base image manifests for the new Raspberry Pi SD image targets.
- Updated the Buildroot base image publishing workflow to build all enabled Raspberry Pi platforms in parallel and use the new platform names.
- Updated Buildroot platform tests, SD image tests, firmware listing tests, cloud UI tests, and ESP32 settings coverage for the new platform and power-management behavior.
- Updated documentation for cloud frames, ESP32 setup, and Buildroot image tooling.

## 2026.8.20 (2026-08-14)

### New features
- Workspace tiles can now offer an explicit “Preview in browser” fallback when a frame or scene has no device image available, rendering the assigned scene locally and caching the result.
- Cloud-managed Linux/Buildroot frames can now receive update notifications from the workspace, alongside ESP32 firmware update nudges.
- Cloud deploy status now shows version information for both ESP32 firmware and FrameOS devices, including whether a newer release is available.
- The cloud ESP32 flasher now follows the flash log as it grows, making long-running flashes easier to monitor.

### Bug fixes
- Cloud-pushed scene changes now resolve public scene IDs to their uploaded runtime IDs, so schedules and cloud commands can activate the intended scene instead of failing with “Scene not found.”
- Cloud frame activity and health indicators now use live hub data such as `connected` and `last_seen_at`, reducing false “stale” or “no logs yet” states for active cloud frames.
- Cloud frame images now refresh when render metrics indicate a new render, helping fleet/workspace views show fresher device snapshots.
- Cloud deploy status now reports queued pushes and applied scene/settings checksums more accurately for online, offline, and not-yet-enrolled frames.
- Upgrade triggers now avoid clobbering an in-progress upgrade while also ignoring stale “starting” or “running” status files from crashed upgrades.

### Maintenance
- Added integration and shared-SPA test coverage for cloud frame images, workspace status grouping, ESP32 controls, deploy dialogs, and browser-rendered scene previews.
- Added runtime tests for cloud hub verbs, scene activation, and upgrade in-flight detection.
- Updated cloud frame and ESP32 memory documentation, including notes around flash layout and reserve measurements.
- Performed cleanup across workspace TODOs, TypeScript configuration, linting, and package metadata.

## 2026.8.19 (2026-08-13)

### New features
- Added a backend firmware release endpoint for the self-hosted “Update over USB” flow, so browser flashing can list and stream stock ESP32 provisioning images through FrameOS.
- Embedded ESP32 frames now receive the frame `scaling_mode` as both a firmware default and a live polled setting, supporting `contain`, `cover`, `stretch`, and `center`.
- Existing scenes and templates using deprecated `legacy/*` apps are automatically migrated to modern render/data/logic nodes during upgrade, import, cloud backup restore, and frame sync, including Home Assistant sensor scenes.

### Bug fixes
- Scene previews, embedded previews, and store thumbnails are now made opaque, preventing transparent preview artifacts in browsers, embeds, and published scene images.
- The cloud and self-hosted ESP32 browser flashers now share more of the same image handling, validation, and reset behavior, improving consistency when flashing over USB.
- Invalid embedded scaling modes now safely fall back to `cover` instead of being sent to devices.

### Maintenance
- Removed the deprecated legacy app implementations from the runtime and app registry after adding the migration path for existing scenes.
- Added database migration coverage and backend tests for legacy app migration, embedded settings, firmware listing/streaming, store behavior, scene previews, and browser flashing.
- Updated documentation for cloud frame behavior and refreshed generated built-in app metadata.

## 2026.8.18 (2026-08-13)

### New features
- Cloud deploys now have separate paths for over-the-air updates and USB updates, with the deploy drawer using real device facts such as firmware platform, flash size, OTA support, and reported FrameOS version.
- Cloud scene deployments now track deploy state per assigned store scene, allowing the UI and backend to distinguish assigned scene versions from scenes the device has actually applied.
- Installing store scenes now copies their cover images into the frame snapshot cache, improving scene tile/cover availability for cloud-managed frames.
- The Waveshare ESP32-S3 13.3" E6 hardware preset now includes default battery sensing configuration for GPIO8 with a 3.0 divider.

### Bug fixes
- Cloud-managed frames are no longer shown as permanently “waiting for first deploy” or “deploy now” after they have already acknowledged the current scene checksum.
- Fleet and sidebar “last seen” labels now fall back to `last_seen_at`, so cloud frames no longer show “no logs yet” when activity has been reported without a backend log timestamp.
- Runtime image decoding now retries memory-budget failures at reduced resolution and upscales the result, avoiding error frames when a lower-resolution decode can still render successfully.
- Cloud-pushed scenes now persist their runtime origin and are re-checked on load, so cloud-origin scene restrictions continue to apply after reboot or demotion from cloud management.
- Cloud deploy status now reports pending sync when the assigned checksum differs from the device-acknowledged checksum instead of prompting for a redundant deploy.

### Maintenance
- Added tests for cloud scene image caching, per-scene deploy state, frame hub protocol behavior, scene persistence, embedded firmware defaults, and degraded image decoding.
- Updated cloud frame and ESP32 documentation for the new deploy, firmware, and large-image behavior.
- Removed the shared re-enrollment panel registry in favor of the updated cloud deploy and USB flows.
- Tightened TypeScript optional typing around cloud re-enrollment choices.

## 2026.8.17 (2026-08-12)

### New features
- Added a value-pipeline planner that lets compatible image-producing apps render or decode directly into the consumer’s requested target when it is safe, reducing intermediate images and memory use on devices, WASM previews, and compiled scenes.
- Added disk-backed byte spooling for large text/URL payloads. `Download URL` can now stream large responses into a spool, and `iCal to Events JSON` can consume spooled calendar data without materializing the whole file in memory.
- Added runtime logging for spooled URL downloads, including byte count, threshold, storage tier, and backing path when a payload spills to storage.
- Added built-in app capability metadata for target-aware image outputs, target forwarding, requested bounds, opaque fills, and byte-iterable fields.
- Added WebP image stream coverage, including lossy WebP and WebP with alpha.

### Bug fixes
- Fixed gallery image downloads so target-aware decoding uses the consumer’s requested placement/fit instead of falling back to the frame default.
- Fixed compiled scene generation for byte-iterable app ports so scenes using apps such as `Download URL` and `iCal to Events JSON` continue to compile and run correctly.
- Fixed target fusion rules to avoid unsafe cases such as dynamic placement, cached consumers, and blend modes that would change rendered output.
- Fixed deployment reliability for precompiled FrameOS and Buildroot artifacts by retrying transient disconnects and 5xx responses while still failing fast on missing releases.
- Fixed release downloads so each retry rewrites the destination from scratch, avoiding truncated partial artifacts after mid-stream disconnects.

### Maintenance
- Regenerated built-in app metadata and frontend type definitions for the new app capability declarations.
- Expanded backend code generation for app capabilities, byte-iterable fields, and compiled-scene target negotiation.
- Added extensive planner, spool, image stream, compiled scene, ESP32, and repository scene differential tests.
- Updated the value pipeline documentation with the new planner, spooling, and disk-tier behavior.
- Improved CI reliability by caching the Nim toolchain and retrying Nim setup in test, cloud, and publish workflows.

## 2026.8.16 (2026-08-11)

### New features
- Added a local-presence flow for enabling private LAN access: admins request a challenge, read a six-digit code shown on the frame, and submit it before `allowLocalNetworkAccess` can be changed.
- Added admin API endpoints for private-network access status, challenge creation, and code verification.
- Added configurable JavaScript runtime limits in `frame.json` via `js.executionTimeoutMs`, `js.memoryLimitMb`, `js.maxStackKb`, and `js.assetSandbox`.
- Added optional per-scene asset sandboxing for JavaScript apps with `js.assetSandbox: "scene"`, isolating scene asset reads/writes into a scene-specific subtree.
- Added an ESP32 private-network egress guard so provider-installed scene JavaScript cannot reach local LAN addresses unless local network access has been explicitly enabled.

### Bug fixes
- Scene JavaScript infinite loops are now interrupted with a clear “time budget” error instead of hanging the render thread.
- JavaScript asset access now rejects symlink escapes from the assets folder while still allowing normal filenames that contain `..`.
- Private LAN access can no longer be changed by bulk settings saves or stale cloud/admin payloads; it is stored as device-local state so unrelated deployments do not silently reset it.
- Embedded frames now cap and evict idle scene JavaScript interpreters under memory pressure, reducing out-of-memory risk in deeply nested JS scenes.
- The embedded web flasher now reports post-flash cloud status more accurately.
- Image decoding now imports PNG support consistently so PNG header probing and file-backed decode paths remain available where expected.

### Maintenance
- Added host-run test coverage for the ESP32 private-network guard.
- Added host-run test coverage for the ESP32 SD-card “provably empty” probe to protect against unsafe auto-format decisions.
- Added tests for JavaScript resource limits, asset sandboxing, symlink handling, runtime cleanup, and local-presence access persistence.
- Optimized the JavaScript transpiler to avoid unnecessary string allocations, improving transpilation performance on constrained devices.
- Updated cloud-frame security documentation and added value-pipeline design notes.
- Updated package metadata and environment lock data for this release.

## 2026.8.15 (2026-08-10)

### New features
- The Logs panel can now load recent ESP32 device log history from the device’s in-memory log ring over USB, preserving the original timestamps and visually distinguishing replayed history from live USB output.
- ESP32 device logs are now written directly to the USB serial console, making on-device diagnostics visible even when cloud log upload is unavailable.
- ESP32 cloud session readiness now logs granted scopes through the normal FrameOS logging path, helping operators diagnose whether `telemetry:logs` was granted.

### Bug fixes
- Fixed ESP32 image rendering paths so cached full-frame image producers still decode into a canvas-sized target instead of native resolution, reducing out-of-memory failures in gallery/photo scenes.
- Fixed full-frame placement handling for downloaded image producers so node placement such as `contain` is respected instead of silently falling back to the frame’s default scaling mode.
- Fixed calendar rendering to use the interpreter’s decode/render target hint, avoiding unnecessary full-frame allocations on embedded devices.
- Fixed scene cleanup to close JavaScript app runtimes when scenes are unloaded or switched, reducing memory loss during scene changes.
- Fixed idle JavaScript interpreters on embedded devices so they are released after renders instead of holding memory between refreshes.
- Fixed a QuickJS cleanup leak in the Nim-side function registry when JavaScript runtimes are closed.

### Maintenance
- Added regression tests for ESP32 serial log visibility and cloud session scope logging.
- Added regression tests for decode-target behavior across cached and uncached image producers.
- Added scene runtime cleanup tests covering JavaScript app runtime teardown and memory growth.
- Updated generated embedded built-in app metadata and package metadata.

## 2026.8.14 (2026-08-10)

### New features
- ESP32 device logs now include GPIO button press events, making physical button activity visible when diagnosing scenes.
- The USB flashing/logs UI now presents flash output in a more readable format for operators.
- Buildroot/Pi upgrades now verify signed release archives before unpacking, improving deployment safety.
- ESP32 firmware now includes additional USB console support for on-device troubleshooting and recovery.

### Bug fixes
- Cloud scene deployment state no longer incorrectly reports every scene as undeployed.
- ESP32 GPIO buttons now dispatch scene-defined events correctly, so button-driven scenes work again.
- ESP32 image-producing apps now respect the consuming node’s placement/scaling mode instead of cropping to the frame default.
- Weather and other large JS-heavy scenes are much more reliable on 8 MB ESP32 devices through lower memory use, faster JS app loading, and tighter runtime cleanup.
- Gradient SVG rendering now falls back to band-by-band rasterization when memory is tight, avoiding render failures on constrained devices.
- The default font is loaded only when first needed, freeing ESP32 PSRAM at boot.
- ESP32 release firmware now reports the correct FrameOS version instead of `0.0.0-unknown`.
- Pi/backend asset routes were tightened so canonical asset paths are served consistently.

### Maintenance
- Cut app transpile time by avoiding unnecessary source maps, JSX transforms, and import rewrites for app sources.
- Added and expanded tests for cloud deploy-state display, SVG banding, JS app source handling, firmware signing/upgrades, and SSH deployment.
- Improved CI performance with ESP-IDF ccache, shared Nim/QuickJS caches, and cached SSH deploy target images.
- Added memory probing and runtime diagnostics used to track ESP32 Weather scene PSRAM usage.
- Updated ESP32 and cloud documentation/todo trackers and removed completed planning items.

## 2026.8.13 (2026-08-09)

### New features
- Added a browser-based “Update over USB” flow for enrolled ESP32 cloud frames, using the published firmware image while preserving Wi‑Fi credentials and cloud enrollment.
- Added cloud frame re-enrollment support so an existing cloud frame can be rebound instead of creating a new frame record.
- Cloud-managed frame settings now show which service credential groups scenes request and allow operators to enable or disable delivery of those service settings, including Home Assistant-related credentials.
- ESP32 frames now expose clearer scene catalog information while loading only the active scene into memory, helping frames with many scenes run within device limits.
- Cloud ESP32 integrations now record reboot markers for better visibility around restarts, firmware updates, and reconnects.

### Bug fixes
- Fixed cloud OTA firmware updates for ESP32-S3 by serving the app image required by the OTA slot instead of the merged USB-flash image.
- Fixed ESP32 firmware version reporting so devices report the real FrameOS app version instead of the ESP-IDF placeholder value.
- Improved handling of ESP32 internal-RAM exhaustion so operators see a memory-specific warning instead of a misleading network-style failure.
- Switched ESP32 embedded runtime allocations toward PSRAM first, reducing internal-RAM pressure that could break cloud TLS connections.
- Clarified factory reset warnings for cloud-managed ESP32 frames so operators know it removes enrollment and does not bring the same frame row back online.
- Service settings on embedded frames are now applied from the firmware settings sync path only, avoiding stale or inconsistent device-side credential fetching.

### Maintenance
- Updated release automation to publish separate ESP32 merged USB images and OTA app images, with signatures for each artifact.
- Added database support for claim-token rebinding during cloud frame re-enrollment.
- Regenerated embedded built-in app metadata after recent app source changes.
- Expanded backend, integration, protocol, deployment dialog, and embedded flash image test coverage.
- Updated cloud frame documentation and internal deployment notes.

## 2026.8.12 (2026-08-08)

### New features
- Added cloud Settings support, including a cloud settings route/page and backend account settings API for FrameOS Cloud operators.
- Added persistent schedules for cloud-managed frames, with new cloud API/database support so frame schedules survive restarts and reloads.
- Added cloud-managed service settings APIs and device sync for third-party credentials, including Home Assistant, GitHub, Immich, and Unsplash settings.
- Added per-frame service settings enablement/scope handling so operators can control whether a managed frame may fetch cloud-owned service credentials.
- ESP32 asset listings now report SD card mount state through the backend/API, allowing the UI to distinguish an empty card from a missing/unmounted card.
- ESP32 firmware/runtime now includes additional SD card probing and request logging to make device-side storage and HTTP issues easier to diagnose.

### Bug fixes
- Fixed ESP32 asset caching so an unmounted SD card no longer replaces a good cached listing with an empty one for the cache lifetime; reinserted cards are checked again immediately.
- Fixed local image and JavaScript asset enumeration to skip common hidden/OS-junk files and folders such as `.DS_Store`, `._*`, `.thumbs`, `.frameos`, `@eaDir`, and partial downloads.
- Fixed interpreted scene caching so results computed from failed/defaulted inputs are not written back into the node cache.
- Improved interpreted JavaScript error reporting when upstream inputs fail, so logs identify which defaulted input caused the downstream error.
- Improved cloud-managed service settings revocation behavior: a provider-side insufficient-scope response clears cloud-owned service credential groups instead of leaving stale keys on the frame.
- Improved cloud frames routing/build handling in auth-web deployments, including fixes for serving the embedded frames app in cloud/dev-cloud environments.

### Maintenance
- Added database migrations for cloud frame schedules, account settings, frame settings, and service setting groups.
- Added test coverage for cloud account settings, frame service settings, schedules, deploy dialog behavior, ESP32 frame controls, hidden-file filtering, SD probing, and interpreter defaulted-input behavior.
- Updated cloud frame documentation to cover schedule persistence, service settings, scopes, and managed-frame behavior.
- Refactored shared path filtering and embedded asset listing code to carry storage state consistently across backend and runtime components.

## 2026.8.11 (2026-08-08)

### New features
- Virtual frames now support the Assets panel: upload, list, download, create folders, rename, and delete assets stored on the backend.
- Virtual frames now persist per-scene state between renders and can apply scene state from events, making interactive/control-style scenes behave more like hardware frames.
- Virtual frame rendering can preload frame assets and write saved assets back to backend storage, subject to a configurable asset quota in frame settings.
- ESP32 asset uploads now use chunked transfers with longer upload timeouts, improving reliability for large files and weak Wi-Fi links.

### Bug fixes
- ESP32 frames can now stream spilled PNG downloads from storage instead of buffering the full image in memory, improving reliability for large rendered images.
- ESP32 runtime cadence handling was fixed so scene refresh intervals and `nextSleepDuration` overrides are applied after renders.
- ESP32 fast deploy scene uploads now use the extended upload timeout, reducing failures when larger scene payloads are sent over slow connections.
- ESP32 firmware builds now use separate build directories per platform and flash profile, avoiding stale build configuration when switching chip or flash-size targets.

### Maintenance
- Added backend tests for virtual frame assets, virtual scene state, embedded asset chunk uploads, embedded rendering markers, and ESP32 firmware build profile handling.
- Updated ESP32 release automation to publish only the generic ESP32-S3 firmware artifact.
- Refreshed ESP32 and WASM runtime glue for scene state, saved assets, and render metadata handling.
- Updated FrameOS package metadata and lockfiles.

## 2026.8.10 (2026-08-07)

### New features
- ESP32 frames can now use signed cloud OTA firmware updates, with firmware manifests, downloads, and device-side signature verification before switching boot slots.
- Embedded ESP32 frames now have full asset management parity: list, upload, download, create folders, delete, rename, and thumbnails are proxied through the device HTTP API.
- The deploy plan for embedded ESP32 frames now includes a full OTA deploy path alongside fast scene upload/reload.
- ESP32 frames now poll live settings for frame name, interval, render mode, deep sleep, wake schedule, rotation, timezone offset, and scene schedule changes without requiring a firmware rebuild.
- ESP32 frames now support on-device scene scheduling using the frame’s configured schedule.
- The UI now includes USB provisioning for embedded frames from the workspace, plus ESP32-specific setup/control surfaces.
- Restart and reboot actions now work for embedded frames through the device HTTP API instead of SSH.
- Home Assistant settings are now included in the live embedded settings payload for frames that need service configuration.

### Bug fixes
- Fixed embedded frame rotation so scenes render at the correct rotated dimensions and are packed directly into panel orientation, reducing memory pressure on ESP32 boards.
- Fixed calendar rendering on embedded frames to reuse the target canvas when possible, avoiding an extra full-frame image allocation.
- Fixed repeated embedded service-settings fetches during renders by caching settings until the firmware detects a backend settings change.
- Fixed unsafe concurrent ESP32 firmware builds by adding a global Redis-backed build lock for the shared ESP-IDF build directory.
- Fixed stale firmware detection when an embedded frame’s chip platform changes.
- Fixed embedded frame deploy controls so SSH/agent-only actions are rejected, while supported restart and reboot actions remain available.
- Fixed ESP32 Play asset handling and metrics display issues.

### Maintenance
- Added extensive backend tests for embedded asset proxying, firmware state, deploy planning, and embedded restart/reboot behavior.
- Added cloud firmware route and integration tests for frame firmware manifests and downloads.
- Added CI coverage for ESP32 32MB firmware builds.
- Added firmware signing tooling and release workflow checks to refuse publishing unsigned ESP32 firmware.
- Updated ESP32 documentation and embedded firmware build notes.

## 2026.8.9 (2026-08-07)

### New features

- Added **Virtual frames**: create a backend-rendered frame with no hardware, then view it as a PNG image or auto-refreshing browser/kiosk page.
- Added UI support for virtual frames, including configurable width/height, copyable view URLs, and color modes such as full color, black & white, grayscale, BWYR, 7-color, and Spectra 6.
- Added backend/API support for virtual frame rendering, scene activation, render-now events, deploy/fast-deploy flows, and cached scene images.
- Added **Raspberry Pi Pico W** and **Pico 2 W** embedded thin-client support, including generic UF2 firmware for Pico-based devices.
- Added runtime/device support for the **Pimoroni Inky Frame** family, with Pico firmware that fetches backend-rendered frames over Wi-Fi.
- Added UI platform choices for Pico W, Pico 2 W, and virtual frames, with thin-client labeling where rendering happens on the backend.
- Thin-client server-side rendering can now perform scene HTTP requests through the same style of fetch bridge used by physical frames, while blocking cloud metadata addresses.

### Bug fixes

- Fixed TLS certificate generation for long frame hostnames by truncating certificate common names to the X.509 limit while keeping the full host in SANs.
- Fixed backend frame HTTP certificate matching so connections can still validate certificates with truncated common names.
- Fixed UI frame links for hostless frames, such as virtual frames, so invalid frame/admin/image URLs are not generated.
- Fixed embedded flash-size validation to allow 2MB profiles needed by Pico W-style devices.

### Maintenance

- Added automated CI and release builds for Pico W and Pico 2 W UF2 firmware artifacts.
- Added backend tests covering virtual frame authentication, image/page serving, deploy behavior, scene activation, and scene image caching.
- Expanded embedded firmware tests for new platform defaults and flash-size behavior.
- Updated the embedded render harness and backend render utility to support rendering unsaved scene previews for thin-client and virtual-frame flows.

## 2026.8.8 (2026-08-06)

### New features
- Added ESP32-C3 embedded firmware support, including a generic ESP32-C3 release image for thin-client boards.
- Added embedded board presets for TRMNL OG/BWRY, XTEINK X4, and Seeed reTerminal Sticky, with matching default panels, pins, flash/PSRAM settings, and render-mode behavior.
- Added new e-paper panel drivers for the TRMNL BWRY 7.5" black/white/yellow/red panel (`EPD_7in5yr`) and the Seeed reTerminal Sticky 3.97" monochrome panel (`EPD_3in97`).
- Added backend thin-client scene rendering for PSRAM-less ESP32 boards: embedded devices can fetch a server-rendered scene bitmap, with a diagnostic fallback if rendering is unavailable or fails.
- Updated the FrameOS UI and cloud flasher device/panel lists so the new ESP32 boards and panels can be selected during setup and configuration.

### Bug fixes
- Fixed setup hotspot startup on supplicant-based images by keeping dnsmasq lease files under `/run/frameos`, avoiding failures on read-only root filesystems.
- Improved hotspot resilience when dnsmasq cannot start, allowing the setup hotspot flow to continue instead of failing outright.
- Fixed cloud frame connection handling with a WebSocket stall watchdog and explicit auth-timeout close behavior.
- Improved cloud frame offline status reporting so the UI more accurately reflects when a frame is offline.

### Maintenance
- Updated Python and JavaScript dependencies, including security-related dependency updates.
- Updated Docker/runtime packaging to include Node.js for backend thin-client rendering support.
- Expanded embedded firmware tests for ESP32-C3 platform handling, firmware defaults, panel formats, and thin-client rendering.
- Added network backend tests for dnsmasq lease-file handling and hotspot fallback behavior.
- Added cloud flasher tests and refreshed generated device metadata.
- Updated ESP32 build scripts, SDK config overlays, and documentation for image sizing and cloud/embedded frame behavior.

## 2026.8.7 (2026-08-06)

### New features
- Buildroot SD images now write a bounded post-boot diagnostics snapshot to `/boot/frameos-postboot-2min.log`, making early boot, service, network, and FrameOS log details readable from the SD card on any computer.
- Cloud account pages now include storage usage meters for installs/assets, including the updated 100 MB private-scene storage quota.
- Added a Debian Trixie ARMv6 release target for Raspberry Pi Zero W / Pi 1 class devices.

### Bug fixes
- Runtime/device: the boot network check and boot hotspot now run before display driver initialization, so a bad or hanging display driver is less likely to leave a frame both blank and unreachable.
- Runtime/device: ARMv6 devices now select ARMv6 release artifacts instead of ARMv7 `armhf` builds, avoiding illegal-instruction crashes on Raspberry Pi Zero W / Pi 1 hardware.
- Runtime/device: setup no longer writes or reloads NetworkManager power-save config on Buildroot images that only have a NetworkManager mount point but no NetworkManager service.
- UI/device: USB image refreshes now tolerate interleaved serial log lines and retry corrupted transfers instead of failing the preview update.
- UI/device: large USB payload reads avoid repeated full-buffer parsing, reducing browser freezes during ESP32 image transfers.
- Cloud frames: stalled management WebSocket connections are detected more reliably, authentication timeouts close with the intended code, and the UI now reports offline frames more honestly.
- Cloud UI: cloud frame save diffs now only consider settings that can actually round-trip through the cloud API, preventing unsaveable “Pending save” states.
- Cloud UI: ESP32 cloud frame settings now hide unsupported sections, avoiding edits to values the device cannot save through the cloud.
- Cloud UI: asset listings are preserved while a refresh is still in progress or after a transient fetch failure, instead of briefly blanking the asset panel.
- Deployment/cloud: production CSP and fleet WebSocket origin configuration no longer inherit development environment values.

### Maintenance
- Refreshed Buildroot base image manifests for Raspberry Pi Zero W and Raspberry Pi Zero 2 W.
- Refreshed cross-toolchain image digests and prebuilt dependency manifests.
- Added tests for post-boot diagnostics staging, ARMv6 target resolution, Buildroot image composition, USB/cloud UI behavior, and cloud frame integration paths.
- Consolidated remaining project TODO tracking into `docs/todo.md` and added boot partition diagnostics documentation.

## 2026.8.6 (2026-08-05)

### New features
- Cloud settings now show synced storage usage and quota headroom for private scenes, backups, and frame logs.
- Cloud workspace scene edits are now saved persistently as private cloud scene versions before being pushed to managed frames.
- Cloud-managed frames now support asset writes from the Assets panel, including upload, folder creation, rename, and delete, through the cloud API and device hub.
- Cloud frame scene images now use real cached thumbnails/previews instead of placeholder-only behavior.
- Browser live preview can route external image/data requests through a same-origin preview proxy, including in cloud workspace mode.
- Buildroot SD image generation can personalize prebuilt images in place with setup JSON, WiFi, hostname, SSH keys, and root password data for first boot.
- The built-in System Info scene now shows network address/interface details and whether the frame is managed by FrameOS Cloud, a self-hosted backend, or standalone.

### Bug fixes
- Cloud scene-only Save & Deploy flows no longer fail just because there are no frame setting changes to push.
- Cloud scene saves now clear cached scene JSON so the workspace reloads the newly saved scene content instead of stale data.
- Cloud live preview no longer calls the self-hosted-only preview settings endpoint when running in cloud mode.
- System Info no longer shows misleading backend/server details for cloud-managed or standalone frames, and avoids showing `0.0.0.0` as the frame URL when a real local IP is available.
- First-boot setup blobs are ignored when still pristine placeholders, and personalized blobs are removed after use so secrets are not left on the boot partition.

### Maintenance
- Added a backend database migration and sync handling for cached cloud usage snapshots.
- Added backend, cloud, frontend, and runtime tests for usage quotas, cloud asset caching/writes, scene images, hub asset verbs, and SD image setup-blob patching.
- Refreshed Buildroot base image manifests for Raspberry Pi Zero W and Raspberry Pi Zero 2 W.
- Updated cloud workspace, cloud frames, and cloud link documentation for the new workspace, asset, quota, and image-personalization behavior.

## 2026.8.5 (2026-08-05)

### New features
- The on-device setup portal now supports choosing how a frame is controlled: FrameOS Cloud, a self-hosted backend, or standalone mode.
- The setup portal can accept a FrameOS Cloud claim token and provider URL, queue the enrollment securely, and preselect Cloud when a pending enrollment already exists.
- Frame admin cloud linking now requests cloud-managed enrollment automatically when the frame is not controlled by a self-hosted backend.
- The local cloud status API now reports whether a self-hosted backend is blocking cloud-managed mode.

### Bug fixes
- Generic release SD images no longer identify `localhost:8989` as a real backend control plane, allowing cloud enrollment to work on first boot.
- The backend now preserves an explicitly empty `serverHost`, so release images can remain unclaimed instead of falling back to `localhost`.
- Runtime cloud enrollment now treats loopback hosts such as `localhost`, `127.0.0.1`, and `::1` as placeholders rather than active backends.
- Portal-submitted cloud claim tokens now nudge the cloud hub to retry enrollment promptly instead of waiting behind an old backoff.
- Buildroot SD image customization now logs more patching steps, making long-running boot partition patch operations easier to diagnose.
- Local build commands now run with stdin closed, preventing image/deployment commands from hanging while waiting for input.

### Maintenance
- Improved Buildroot SD image customization so remote build hosts patch only the needed image portions instead of transferring the full SD image for small edits.
- Added coverage for Buildroot image patching, cloud enrollment, cloud API status behavior, and setup portal control-mode handling.
- Updated FrameOS editor and WASM package metadata for this release.

## 2026.8.4 (2026-08-03)

### New features
- The add-frame flow now lets operators choose the connection direction/method up front, including whether to use FrameOS Remote or SSH, with clearer guidance about what the frame will do after it connects.
- Newly added, duplicated, or imported scenes can show their thumbnail before the frame is saved by copying covers from store, local, system template, or existing scene images.
- Cloud store repositories now use a FrameOS-version-specific store index so users see store scenes intended for their installed FrameOS runtime.

### Bug fixes
- Fixed blank scene/store thumbnails caused by browser image restrictions, stale cached store data, and relative or missing repository image URLs.
- Fixed repository refreshes so updated store/template metadata is actually saved and reflected in the scene picker.
- Fixed cloud provider settings so revoked, expired, or otherwise dead cloud links can be repointed or reconnected without needing a disconnect that cannot succeed.
- Improved cloud provider URL validation with clearer feedback when the URL is missing `http://` or `https://`.
- Fixed cloud sessions being refreshed too aggressively, which could log users out repeatedly during normal use.
- Fixed new Buildroot frames so “Use SSH” survives saving instead of being overwritten by default remote/agent settings.
- Fixed remote deploy/restart “auto” transport so it can fall back to SSH when FrameOS Remote is enabled but not currently connected.
- Fixed Raspberry Pi Zero W Buildroot Wi-Fi provisioning to understand the saved wpa_supplicant format used on the card.

### Maintenance
- Refreshed Buildroot base image manifests for Raspberry Pi Zero W and Raspberry Pi Zero 2 W.
- Reworked release and build workflows to use Depot runners/caching where beneficial.
- Reordered Docker build layers and ignored more local cache directories to make release image builds faster and less cache-sensitive.
- Added and expanded backend/runtime tests for cloud links, repositories, scene image copying, Buildroot image setup, deployment transport, and network provisioning.
- Reduced noisy SQLite journal-mode warnings in CI and command-line tooling.

## 2026.8.3 (2026-08-03)

### New features
- Cloud admin UI now shows how many frames belong to each user in the admin user list.
- Cloud auth can send signup notifications when a new user joins, including Google signups and standard signup flows.
- Runtime/device networking now supports an automatic fallback from NetworkManager to a wpa_supplicant/hostapd backend, allowing Buildroot images without `nmcli` to scan Wi-Fi, join networks, and start the setup hotspot.
- Frame network config now accepts a `networkBackend` setting (`auto`, `networkManager`, or `supplicant`) for operators who need to pin the runtime networking backend.

### Bug fixes
- Raspberry Pi Zero W Buildroot images can now join Wi-Fi and raise the setup hotspot even though NetworkManager is unavailable on that platform.
- Buildroot SD image records are now kept server-authoritative when saving frame settings, preventing stale client-side `sdImage` data from replacing newer backend build output.
- Buildroot SD image metadata is still cleared when configuration changes make an existing image no longer match the frame, avoiding “ready” images that are no longer valid.
- Buildroot image generation now fails clearly when Buildroot silently drops requested package symbols, helping prevent images from shipping without required networking tools.
- Raspberry Pi Zero 2 W Buildroot builds now use a toolchain configuration that satisfies NetworkManager’s requirements instead of risking NetworkManager being silently omitted.
- Buildroot base image setup no longer enables NetworkManager on platforms configured not to use it.
- wpa_supplicant configuration is now persisted through the Buildroot state partition so saved Wi-Fi settings survive reboots and image upgrades.

### Maintenance
- Refreshed Buildroot base image metadata for Raspberry Pi Zero W and Raspberry Pi Zero 2 W.
- Added runtime tests for network backend detection, supplicant Wi-Fi parsing/config generation, and portal behavior without NetworkManager.
- Expanded backend tests around Buildroot SD image metadata preservation and invalidation.
- Updated deployment documentation for the new signup notification configuration.

## 2026.8.2 (2026-08-03)

### New features
- Cloud-managed frames can now expose assets through the cloud workspace, including read-only asset listings, downloads, thumbnails/previews, and image/folder scene shortcuts.
- Cloud frame scenes are now hydrated from cloud scene assignments, so workspace scene tiles and scene deploys work for cloud-managed frames without requiring local frame access.
- Cloud frame APIs now include device events, current image previews, recent metrics, metrics history, and scene image endpoints for richer fleet dashboards.
- ESP32 devices can now spill large HTTP image downloads to local storage and stream JPEG decoding from the spill file, reducing memory pressure for large remote images.

### Bug fixes
- Raspberry Pi Zero W / ARMv6 bootstrap now selects ARMv6 artifacts instead of ARMv7 `armhf` binaries, avoiding illegal-instruction crashes on Pi Zero W-class hardware.
- 32-bit ARM runtime builds now require a fixed gzip dependency, preventing crashes during gzip decompression on ARMv6/ARMv7 devices.
- Cloud frame active-scene badges now restore correctly after reloads by reading the device’s last reported state.
- Cloud “Save & Deploy” now saves supported settings and then deploys scenes, including scene-only changes that previously looked like a failed save.
- Cloud asset refresh now keeps polling while the device-side asset listing is still being fetched, instead of returning a stale or empty list.
- Save failures for pending cloud frames are now surfaced to users with a clear message instead of failing silently.

### Maintenance
- Added database migrations and integration coverage for cloud frame assets, metrics, and scene images.
- Expanded cloud workspace tests for scene hydration, scene deploys, asset controls, ESP32 controls, and workspace surfaces.
- Updated CI to cancel superseded pull request runs and use faster cached Depot runners for Buildroot, cross-compilation, and ESP32 firmware builds.
- Switched more release and cross-build jobs to prebuilt Nim/tooling caches to reduce build time.
- Added documentation for cloud workspace gaps and ESP32 large-image spilling behavior.

## 2026.8.1 (2026-08-02)

### New features
- Cloud workspace: added richer frame management with installable scenes, readable frame logs (including full-log access), and clearer frame confirmation/status surfaces.
- Cloud store: added browse APIs and UI for browsing scene repositories by FrameOS version, with scene title handling and store filters.
- Cloud UI: shared the same theme styling between `/frames` and `/account`, and added a Frames header link for easier navigation.
- ESP32 runtime/device: introduced one generic ESP32-S3 firmware image with all supported Waveshare panel drivers compiled in and runtime panel selection via setup/installer flows.
- Cloud setup tools: expanded the ESP32 browser flasher and SD image builder with device/panel selection, Wi-Fi personalization, and enrollment watching.
- Buildroot SD image setup: cloud personalization can now apply display device settings such as device, width, height, rotation, VCOM, and upload URL during first boot.

### Bug fixes
- Cloud workspace: fixed a crash on the home view when sorting frames that do not have a name or host.
- Runtime/device: fixed managed cloud enrollment on RTC-less devices by ignoring bogus pre-NTP expiration timestamps instead of deleting valid pending enrollments.
- Device web UI: private frames now redirect anonymous browser visits to the admin login page instead of showing a blank 401 response.
- Deployment/install: Buildroot SD image generation now falls back to the remote base-image manifest when the checked-in manifest is missing a newly published platform.
- Cloud deployment: `/frames` bundle filenames are now content-hashed and served with safer caching so browsers and Cloudflare do not keep using an older workspace bundle.
- ESP32 runtime/device: fixed driver link collisions so multiple Waveshare grayscale drivers can coexist in the generic firmware.
- Device connectivity: improved managed-device websocket reconnect behavior with real backoff and quieter console output.

### Maintenance
- Refreshed Buildroot base image manifests for Raspberry Pi Zero 2 W and Raspberry Pi Zero W.
- Updated Buildroot base-image publishing to use faster 16-core runners and a warmer per-run download/compiler cache.
- Added integration, shared-SPA, and visual regression coverage for the cloud workspace, store browsing, theme sync, ESP32 flasher, SD image builder, scene renaming, and frame sorting.
- Updated cloud, deployment, FrameOS integration, and ESP32 documentation for the new cloud and installer flows.
- Refactored device catalog generation so cloud setup UIs can use generated backend-backed device and ESP32 panel lists.

## 2026.8.0 (2026-08-02)

### New features
- Added FrameOS Cloud linking for local backends using device-code approval, with cloud status, provider selection, feature scopes, and cloud sign-in controls in the UI and backend API.
- Added cloud-managed frames: enroll frames with claim tokens, push interpreted scenes, update frame settings, collect logs, and provision devices through cloud APIs.
- Added browser-based provisioning tools for cloud frames, including SD image building and ESP32 flashing/provisioning flows.
- Added encrypted cloud backups for scenes and frame configuration, with local enable switches, restore support, recovery-code import/export, and a plain local tarball export path.
- Added cloud store integration: publish templates/scenes to FrameOS Cloud, browse private cloud scenes, proxy private preview images, and auto-add a connected provider’s store repository.
- Added FrameOS Cloud login and identity linking, including first-run setup from a cloud account and optional local-login fallback controls.
- Unified frame management under `/frames`, consolidating frame workspace and management routes for operators.
- Added Buildroot platform support for the 32-bit Raspberry Pi Zero W and expanded release image building to all enabled platforms with cached base images.

### Bug fixes
- Fixed Buildroot release image platform detection so backend import diagnostics no longer pollute the platform list consumed by the release workflow.
- Fixed Buildroot hotspot behavior as part of the on-device upgrade and Buildroot image work.
- Hardened cloud link and login redirects by validating origins, trusting forwarded headers only from trusted/local proxies, and binding login handoff state to the initiating browser.
- Added revocable user sessions so logout or admin revocation invalidates issued cookies, bearer tokens, and WebSocket authentication.
- Fixed ARMv6 cross-build support by adding prebuilt QuickJS handling for ARMv6/containerless targets.

### Maintenance
- Added a dedicated Cloud CI workflow covering cloud linting, type checks, tests, builds, and Postgres-backed integration tests for backend linking and frame hub.
- Expanded FrameOS test sharding and CI caching for Nim packages, QuickJS, compiled assets, and visual regression runs.
- Added extensive backend, cloud service, frame hub, ESP32, and UI tests for cloud linking, login, backups, store, security, and provisioning flows.
- Refreshed Buildroot base image manifests, cross-toolchain image digests, prebuilt dependency metadata, and timezone data.
- Added cloud deployment and database operation scripts, workspace/turbo configuration, and production bundle deployment support for the cloud monorepo.

## 2026.7.6 (2026-07-18)

### New features
- Waveshare 13.3" E (`EPD_13in3e`) now uses hardware SPI on devices when available, with a software SPI fallback if SPI cannot be opened.
- Deployment planning now treats Waveshare `EPD_13in3e` as a boot-configured SPI device in both backend driver setup and the UI’s deploy driver inference.

### Bug fixes
- Fixed `EPD_13in3e` boot configuration so SPI0 is enabled without kernel chip selects, while GPIO 7 and 8 remain available for the driver’s manual chip-select handling.
- Fixed WebAssembly runtime builds to build QuickJS from source when the `quickjs/` directory contains a prebuilt copy.

### Maintenance
- Moved npm package publishing into a dedicated workflow using trusted publishing, with support for manually rerunning publishes without bumping versions.
- Updated driver setup tests to cover the new Waveshare `EPD_13in3e` SPI boot configuration behavior.

## 2026.7.5 (2026-07-15)

### New features
- Added an embeddable scene editor and live scene preview bundle, so FrameOS editing and WebAssembly previews can be embedded outside the main FrameOS UI.
- Added published WebAssembly/runtime packages for browser-based FrameOS previews and embedded editor integrations.
- Expanded JavaScript app runtime APIs with bounded HTTP requests, text/JSON fetch helpers, scoped settings access, asset file operations, asset image loading, and chunked stream support for larger workflows.

### Bug fixes
- Fixed Home Assistant MQTT sync in Docker deployments by including the required MQTT client dependency in the runtime image.
- Fixed stale embedded firmware and OTA downloads by marking firmware responses as `no-store` and adding checksum-based download URLs.
- Improved embedded/ESP32 runtime stability by avoiding large cached image buffers on-device and rendering error images in-place where needed.
- Fixed several image/data apps so download and service errors render at the correct frame size instead of producing incorrectly sized error images.
- Fixed gallery image downloads to show a FrameOS error image instead of failing the render when the download fails.
- Fixed SVG render failures on embedded devices so errors are drawn safely into the current render buffer.
- Fixed JavaScript/TypeScript transpilation regressions where object keys and values after template literal interpolations or comparisons could be stripped incorrectly.
- Improved ESP32 OTA handling so devices acknowledge OTA requests before the scheduled reboot.

### Maintenance
- Added automated builds for the browser preview/editor packages as part of the release pipeline.
- Updated the Docker build to install and build the new WebAssembly and editor package workspaces.
- Added and expanded tests for embedded firmware APIs, OTA downloads, embedded image URLs, JavaScript runtime HTTP/assets/streams, and transpiler regressions.
- Added generated built-in app metadata and smoke testing for the embedded editor bundle.

## 2026.7.4 (2026-07-08)

### New features
- Home Assistant “Save & sync now” now returns real sync feedback, including how many frames were shared, which MQTT broker was used, warnings, and actionable error messages.
- Home Assistant MQTT host is now optional for standalone setups: when MQTT credentials are provided without a host, FrameOS defaults to the Home Assistant URL hostname, falling back to `homeassistant.local`.
- Home Assistant sync can now warn when frame events are reaching the Home Assistant event bus but no MQTT broker is configured, instead of treating that case as a full failure.

### Bug fixes
- Fixed the in-browser live preview in production builds by serving the `frameos-wasm` bundle from the backend.
- Fixed live preview loading when FrameOS is accessed through Home Assistant ingress by resolving the WASM worker URL through the configured asset/base path.

### Maintenance
- Added backend tests for Home Assistant MQTT host resolution, sync request replies, missing-broker warnings, sync failures, and shared-frame reporting.
- Updated settings UI visual snapshots after the Home Assistant settings changes.
- Improved toast/working-message handling so longer success, warning, and error messages stay visible long enough to read.

## 2026.7.3 (2026-07-08)

### New features
- Added a live browser preview for interpreted scenes, powered by a WebAssembly build of the FrameOS runtime and available from the scene UI.
- Added backend/API support for live previews, including frame-specific preview settings and a guarded server-side fetch proxy for scene data apps that need device-like HTTP access.
- Added Home Assistant sharing: FrameOS can publish non-archived frames via MQTT discovery with image, status, scene, and last-seen entities, plus a summary frame-count sensor.
- Added Home Assistant event forwarding for meaningful frame events to the Home Assistant event bus and per-frame MQTT event topics.
- Added Home Assistant settings support, including a backend endpoint to trigger an immediate sync when sharing is enabled.
- System scene templates now include stable template IDs and versions so installed scenes can track their source and detect template updates.

### Bug fixes
- Home Assistant MQTT credentials and sync-only settings are no longer included in the frame configuration sent to devices; frame apps only receive the Home Assistant URL and access token when required.
- Apps that are unavailable on embedded targets are now also blocked from the WebAssembly live-preview target, with clearer “not available on this build target” errors.
- The live-preview HTTP proxy now rejects loopback, private, link-local, multicast, reserved, and unspecified hosts to reduce the risk of using the backend as an internal network probe.

### Maintenance
- Added a WebAssembly build pipeline for the FrameOS interpreted-scene runtime and includes the generated preview bundle in the frontend build.
- Added an MQTT client dependency for the Home Assistant sync service.
- Added backend tests for Home Assistant discovery payloads, sync behavior, settings notifications, template metadata, and Home Assistant setting filtering.
- Updated visual snapshots for the scene, workspace, and settings UI changes.
- Updated Docker build steps and release/deployment automation to build the new frontend/runtime assets and publish add-on metadata.

## 2026.7.2 (2026-07-06)

### New features
- Added a new Weather sample template with bundled scenes for current conditions, hourly charts, daily forecasts, stacked layouts, and icon sheets.
- Added new JavaScript weather apps: Weather icon set, Weather icon, and Weather panel for building weather-focused scenes from Open-Meteo data.
- Improved the Weather data app with a proper date field, configurable forecast days from 1–16, and automatic use of the frame timezone.
- Added support for JavaScript scene apps in compiled scenes through a new runtime import path.
- Added a two-step system template API: repository listings now include `scenesUrl`, and scene JSON is fetched separately when needed.
- Added date input rendering in the frame runtime control page.

### Bug fixes
- Fixed frame settings comparisons so numeric fields edited in the UI no longer appear as unsaved changes after saving.
- Fixed tooltip positioning so large popovers, including JSON output examples, stay within the viewport.
- Fixed a runtime/device crash risk in JavaScript app support when Nim stack traces are enabled.
- Fixed AI scene features on installs where analytics is not configured.
- Improved JSON viewer loading compatibility in the UI debug panel and node output tooltips.

### Maintenance
- Added backend and frame runtime tests for the new system template `scenes.json` endpoints and access control.
- Added visual and generated-scene coverage for the new weather scenes.
- Added frontend visual tests for tooltip behavior, diagram node width, and responsive workspace layouts.
- Refactored shared JSON viewer loading into a frontend utility.
- Updated visual snapshots for workspace, frame overview, scenes, and apps drawer UI changes.

## 2026.7.1 (2026-07-03)

### New features
- No notable changes were found for this category.

### Bug fixes
- Deployment/backend: Asset folder setup is now best-effort, so deploys no longer fail when an assets partition rejects `chown`/`chmod`, such as `vfat`, `exfat`, or `msdos` filesystems.
- Deployment/backend: FrameOS now attempts to remount a read-only assets partition as read-write before preparing asset folders, and skips font sync with a warning if the assets path is still not writable.
- Deployment/backend: Asset paths with spaces are now safely quoted during remote setup.
- Runtime/device: Images decoded directly into a target now respect the frame scaling mode (`cover`, `contain`, or `stretch`) on embedded builds, preserving the intended aspect behavior.
- Runtime/device: Host-side data-URL image downloads with a target now keep their native size so later placement can crop or fit them correctly.
- Runtime/device: FrameOS Gallery downloads now pass the frame’s scaling mode through to image decoding.

### Maintenance
- Added backend tests for asset folder setup, writable detection, font sync skipping, and path quoting.
- Added runtime tests for image download target behavior, data-URL fitting, scaling-mode mapping, and gallery download parameters.

## 2026.7.0 (2026-07-02)

### New features
- Added new data apps for Google Photos shared albums and Immich photo libraries, including sample scenes.
- Added a new Chart render app, with a sample scene for displaying charts on frames.
- Added a new Zoom/Pan render app for Ken Burns-style image movement, with a sample slideshow scene.
- Added conditional `showIf` field support in scene/app configuration, including a UI editor for defining when fields are shown.
- Downloaded image metadata can now include parsed JPEG EXIF details and a one-line EXIF summary for use in scene state.
- Embedded frames can now receive Immich settings through the embedded settings API.

### Bug fixes
- Embedded boot logs no longer overwrite a configured hostname such as `frame.local` with the device’s current IP address; IP-based frame hosts still update when the IP changes.
- Reduced noisy reboot markers in metrics so routine log activity is less likely to appear as device reboots.
- Improved memory-bounded image decoding for large images and screenshots, helping reduce render failures on memory-constrained devices.
- Fixed the Nim runtime build flag so Linux/Raspberry Pi renders use the intended malloc behavior and can reclaim render memory more reliably.
- Improved ESP32 fast-deploy error reporting by including device status context such as firmware version, storage, memory, and loaded scene counts when uploads fail.
- Improved ESP32 image handling so Wikimedia Commons images preserve aspect ratio before render placement.

### Maintenance
- Updated ESP32 firmware build configuration and compatibility checks, including flash/PSRAM layout reporting and additional SDK configuration defaults.
- Added tests for the new Google Photos, Immich, Chart, and Zoom/Pan apps.
- Added test coverage for EXIF parsing, conditional field visibility, interpreter cache behavior, and ESP32-compatible sample scenes.
- Updated frontend visual snapshots for settings, scene editing, app drawer, and workspace changes.
- Added build tooling support for using a local Pixie checkout during development.

## 2026.6.30 (2026-07-01)

### New features
- Added a selectable **Waveshare 7.3" RPi Zero PhotoPainter** frame profile in the UI and device catalog, using the Waveshare `EPD_7in3e` driver with 800x480 dimensions.
- Backend/API device defaults now include PhotoPainter GPIO pin mappings and known GPIO button defaults for supported devices, reducing manual frame configuration.
- Runtime setup and driver selection now recognize the PhotoPainter device profile and load the matching Waveshare driver.

### Bug fixes
- Corrected the embedded Waveshare ESP32-S3 ePaper 13.3E6 display and SD-card GPIO defaults so firmware builds use the vendor pinout.
- Fixed generated/shared driver context handling so display pin overrides are passed through to device drivers.
- Runtime config now accepts both `sclk` and `sck` pin names for SPI clock overrides.
- Switching away from the PhotoPainter profile now removes profile-only pin defaults while preserving explicit custom overrides.

### Maintenance
- Added and updated tests for PhotoPainter profiles, device defaults, embedded presets, driver generation, frame API behavior, and setup scripts.
- Updated release-driver generation to map custom Waveshare device IDs to their underlying driver variants.
- Updated release metadata for FrameOS 2026.6.30.

## 2026.6.29 (2026-06-30)

### New features
- Scene editor now supports creating and editing custom events, including typed payload fields, directly from the Events panel.
- Custom events are now included in scene sync/deploy comparisons, so backend and frame-side scene differences report changes to custom event definitions.
- Scene code generation now uses custom event schemas when dispatching events, preserving configured payload field types.
- Runtime diagnostics now carry the original diagram node ID for JavaScript errors, helping the UI point operators to the node that caused the failure.
- ESP32 embedded frames using the Waveshare ESP32-S3 PhotoPainter preset now get the correct 7.3" e-paper device, GPIO buttons for BOOT and KEY1, and PhotoPainter-specific display power handling.

### Bug fixes
- Event nodes now filter incoming payloads by their configured fields for interpreted scenes, not only by legacy button labels.
- Compiled scene event listeners now generate payload filters from event node configuration, improving consistency with interpreted scenes.
- Frame sync diffs now account for custom event definitions instead of ignoring them.
- Backend frame request forwarding for JSON requests now uses the bounded frame HTTP path, keeping response handling consistent with other frame API calls.
- Embedded error rendering no longer depends on font rendering on ESP32; devices now show a simple visible error marker instead.
- Waveshare 7.3" e-paper handling now includes safer reset timing, bounded BUSY waits, and faster bulk framebuffer transfer to avoid stuck or slow refreshes.
- Linux framebuffer rendering now reuses its render buffer between frames, reducing allocation pressure during repeated renders.

### Maintenance
- Updated ESP32 firmware build metadata and partition layout handling, including 16MB/32MB OTA layout coverage in tests.
- Added tests for custom event code generation, event payload filtering, runtime error node mapping, frame sync behavior, embedded firmware defaults, and setup script behavior.
- Refactored scene field editing UI into a reusable field definition form.
- Updated ESP32 documentation, SDK defaults, and display component wiring for the new PhotoPainter support.
- The setup/bootstrap scripts now explicitly require `awk` before continuing.

## 2026.6.28 (2026-06-29)

### New features
- Added on-frame upgrade support: FrameOS now includes an `upgrade` command, and the frame settings UI exposes admin upgrade controls with dry-run support.
- Added on-frame admin template/repository support so frame-admin can serve bundled scene templates and repository data directly from the device.
- Added backend/API sync hints on frame list and detail responses, helping the UI show whether a frame has changes that differ from the last deployed revision.
- Added runtime commands for display-driver setup and setup reboots, including `driver-setup` and `--reboot-if-required`.

### Bug fixes
- Fixed Buildroot first-boot setup so the setup hotspot and FrameOS service start reliably on release images without preconfigured Wi-Fi credentials.
- Fixed Buildroot NetworkManager connection handling by using the correct secure permissions and persistent state-backed connection storage.
- Fixed remote frame HTTP responses containing non-ASCII text by decoding remote text as UTF-8.
- Fixed the Waveshare 12.48" B V2 driver binding to compile the correct C source file.
- Fixed snapshot/preview-related UI regressions covered by updated visual snapshots.

### Maintenance
- Expanded Buildroot image tooling and tests for service setup, persistent NetworkManager paths, image composition tools, and release image behavior.
- Updated generated driver registries to expose available driver names for runtime/admin use.
- Improved deployment source packaging to include shared frontend public assets and bundled scene repository files.
- Updated asset preparation to track bundled repository scenes and regenerate embedded asset modules when they change.
- Added and updated backend, runtime, and frontend tests for frame sync hints, remote HTTP handling, upgrades, setup behavior, driver generation, and visual UI coverage.

## 2026.6.27 (2026-06-28)

### New features
- Added standalone frame admin/API support, including authenticated local frame access and backend sync flows for comparing and applying `frame.json` and `scenes.json` changes.
- Added ESP32 flash-size profiles for embedded frames, including 4MB no-OTA builds and larger OTA-capable layouts for 8MB/16MB/32MB devices.
- Added embedded hardware presets for Waveshare ESP32-S3 PhotoPainter and ESP32-S3 ePaper 13.3E6 boards, including matching display, PSRAM, flash, GPIO, and SD-card asset settings.
- Added SD-card asset mounting for ESP32 firmware so compatible embedded frames can serve assets from `/srv/assets`.
- Added USB-focused embedded deployment support in the UI and backend, including USB logs, local deploy actions, and deploy-completion tracking.
- Added default backend host/port settings and frontend helpers to make local/standalone frame setup easier.
- Added template favourites in user settings so preferred scene templates can be saved.
- Added bundled Noto Color Emoji font assets for improved emoji rendering on deployed frames.
- Increased Buildroot SD image asset partition sizing so deployments with more local assets/fonts have more room.

### Bug fixes
- Fixed 13.3" Waveshare rendering timing by increasing the driver timeout for long refresh operations.
- Fixed embedded 4MB firmware builds so OTA manifest/download endpoints are not offered when the firmware layout does not support OTA.
- Fixed generated frame configuration to include the configured refresh interval, ensuring runtimes receive the frame’s intended update cadence.
- Fixed embedded boot handling so successful boots record last-boot metadata and only mark generated firmware as deployed after the matching firmware has actually booted.
- Fixed Buildroot SD image composition so the assets partition is sized from the staged asset contents instead of remaining fixed.
- Fixed frame activity timestamps to use the latest relevant activity log entry more consistently.

### Maintenance
- Expanded backend, embedded firmware, runtime, and frontend tests for standalone admin sync, embedded flash layouts, USB deploy completion, settings, logs, and frame HTTP behavior.
- Updated ESP32 firmware build scripts, partition tables, and SDK defaults for the new flash-size profiles.
- Updated frontend visual snapshots for settings, logs, schedule, and workspace UI changes.
- Added API documentation for the standalone/admin sync work.
- Updated Buildroot image metadata and customization tracking for the new asset partition layout.

## 2026.6.26 (2026-06-27)

### New features
- Added a split-screen scene builder in the workspace UI, with layout presets, drag-and-drop scene assignment, adjustable split ratios, borders, backgrounds, per-scene state fields, and generated preview thumbnails.
- Scene tiles in the workspace can now be dragged into split-screen layouts.
- Split-screen layout metadata is saved with scenes so existing split-screen scenes can be reopened and edited.
- Added a back button from the AI chat drawer to the Add scene drawer when chat is opened from the scene/template flow.

### Bug fixes
- Backend/API: frame preview images reported as `uploaded/<scene-id>` are now stored under the original configured scene ID when appropriate, preventing duplicate or missing scene thumbnails for uploaded previews.
- UI: scene previews now include referenced scenes from scene nodes and `setCurrentScene` dispatch nodes, improving previews for composed or linked scenes.

### Maintenance
- Added backend tests for uploaded scene preview image caching behavior.
- Updated frontend visual snapshots for the scene and workspace UI changes.
- Updated frontend development tooling, including TypeScript and kea-typegen.
- Added a package manager peer dependency extension for kea-forms.

## 2026.6.25 (2026-06-26)

### New features
- No notable changes were found for this category.

### Bug fixes
- Fixed runtime/device memory retention when rendering images by clearing transient image inputs after each render and reclaiming render memory after framebuffer updates.
- Fixed remote deployment reconnect handling so commands already sent to a disconnected Remote websocket fail promptly instead of hanging until timeout.
- Fixed backend frame update broadcasts to refresh from the committed database state before publishing, preserving Remote agent version and capability updates made by concurrent connections.
- Improved deployment handling for read-only root filesystems by adding timeouts and warning logs when remounting back to read-only fails, avoiding stuck deploy cleanup steps.

### Maintenance
- Synced bundled timezone data.
- Added backend and runtime tests for Remote websocket disconnect handling, frame update publishing, and render image memory cleanup.

## 2026.6.24 (2026-06-25)

### New features
- The Metrics view now includes reboot details alongside metric history, backed by runtime reboot-reason tracking on devices.
- Deploy plans can now detect when FrameOS Remote is out of date and include a remote upgrade step in the deployment workflow.
- Frame bootstrap now installs and starts `frameos-remote.service`, including cleanup for legacy FrameOS agent services.

### Bug fixes
- Fixed Buildroot precompiled SD image customization in Home Assistant ingress installs so it does not incorrectly select a configured build host.
- First-boot setup now runs before `frameos-remote.service`, preventing the remote service from starting with stale setup state.
- Remote restart/deploy commands now clean up legacy agent services and paths to avoid duplicate old/new background services.

### Maintenance
- Renamed the device-side “agent” implementation to “FrameOS Remote” across backend tasks, WebSocket routes, runtime service files, Docker builds, and frontend labels.
- Refreshed cross-toolchain image digests and Buildroot release-image metadata.
- Expanded backend, runtime, deployment, Buildroot, WebSocket, and frontend visual test coverage for the remote rename and deployment changes.

## 2026.6.23 (2026-06-24)

### New features
- No notable changes were found for this category.

### Bug fixes
- Home Assistant add-on deployments now default to no local build environment instead of assuming Docker is available.
- Backend/API: Buildroot SD image generation now shows Home Assistant-specific guidance when compilation requires a build host or Modal sandbox.
- Runtime/device: the framebuffer driver now handles invalid framebuffer metadata that can cause division-by-zero errors, falling back to configured screen dimensions instead of failing initialization.

### Maintenance
- Added backend tests for Home Assistant build environment defaults and Buildroot SD image error messaging.
- Updated release metadata for FrameOS 2026.6.23.

## 2026.6.22 (2026-06-24)

### New features
- Added partial refresh support for Waveshare `EPD_7in5_V2` and `EPD_13in3b` displays, including runtime tracking of changed regions and automatic fallbacks to full refreshes.
- Added UI settings for supported Waveshare partial refresh displays, including maximum partial-refresh area and the number of partial refreshes before a full refresh.
- The backend/API now preserves device configuration when creating a new frame, so partial refresh settings can be applied during frame setup.
- Waveshare drivers now advertise display on/off support to FrameOS.

### Bug fixes
- Fixed framebuffer deployments so `getty@tty1` is only restarted after FrameOS has actually stopped, avoiding console/service conflicts during restarts.
- Added a restart delay to generated `frameos.service` units to avoid rapid restart loops.
- Improved Waveshare environment detection on devices running FrameOS/Buildroot and Raspberry Pi systems detected via device tree.
- Improved Waveshare `EPD_7in5_V2` initialization and partial-refresh routines.
- Fixed partial-refresh base restoration for Waveshare `EPD_13in3b` so partial updates can resume correctly after sleep.

### Maintenance
- Added backend and runtime tests for partial refresh device configuration and generated Waveshare driver hooks.
- Updated frontend visual snapshots for the workspace UI.
- Updated generated driver context plumbing so partial refresh settings are available to compiled/shared drivers.
- Updated setup scripts, service templates, and Buildroot image metadata.

## 2026.6.21 (2026-06-21)

### New features

- Framebuffer-based frames now claim `/dev/tty1` for FrameOS, stop the competing `getty@tty1` service, and run the framebuffer in graphics mode for cleaner full-screen output.
- Standalone setup, backend bootstrap scripts, and generated systemd service files now include framebuffer-specific TTY settings automatically when the frame device is `framebuffer`.
- Bundled timezone data was refreshed from the FrameOS timezone distribution.

### Bug fixes

- Framebuffer devices now restore terminal echo and text mode when FrameOS exits or receives termination signals, reducing the chance of leaving the console in a broken state.
- The evdev input driver no longer fails the runtime when no `/dev/input/event*` devices are available; it logs the condition and stops the input driver cleanly.
- Low-memory remote deploys now stop FrameOS with `systemctl stop frameos.service`, improving service handling during on-device builds.
- Timezone update logs now display ETags without surrounding HTTP quote characters.
- Buildroot image installs now preserve the staged FrameOS service configuration, including runtime environment paths, without mirroring service logs to the framebuffer console.

### Maintenance

- Added automation for building and publishing Buildroot base images.
- Docker CI now builds the runtime image and ESP32 firmware/QEMU image in separate jobs, with a dedicated ESP32 CI Docker target.
- Timezone sync automation now imports prebuilt distribution artifacts from the timezone repository and validates them before updating FrameOS assets.
- Added tests for framebuffer TTY service generation, setup user detection, agent-run setup detection, timezone ETag formatting, Buildroot overlays, and deploy workflow behavior.

## 2026.6.20 (2026-06-17)

### New features
- No notable changes were found for this category.

### Bug fixes
- Fixed agent-based deployments so the systemd service install runs outside the current agent sandbox, allowing `/etc/systemd/system/frameos_agent.service` to be copied, owned by root, and permissioned correctly before restart.

### Maintenance
- Added backend deployment tests covering agent-transport service installation through `systemd-run`.

## 2026.6.19 (2026-06-17)

### New features
- No notable changes were found for this category.

### Bug fixes
- Fixed agent deployment on read-only Buildroot hosts by remounting the root filesystem read-write before staging agent files, not only during service installation.
- Ensured old agent build cleanup runs before remounting read-only roots back to read-only, preventing cleanup failures on affected devices.

### Maintenance
- Added deployment flow test coverage for read-only root handling during agent staging, service setup, release verification, and cleanup.

## 2026.6.18 (2026-06-15)

### New features
- Added an `embedded` frame mode for ESP32-S3 devices, including backend/API support for firmware builds, downloads, OTA status, and per-frame embedded configuration.
- Added ESP32 device-facing endpoints for authenticated scene polling, service settings, OTA manifests/downloads, and diagnostic bitmap rendering.
- Added an ESP32 embedded runtime with Wi-Fi, OTA, buttons, battery/status handling, scene loading, QuickJS/Nim execution, and Waveshare e-paper display support.
- Added a web-based embedded flasher UI and updated frame creation/settings flows to support ESP32 embedded frames.
- Added support for serving embedded scene updates with ETags so devices can poll without downloading unchanged scene data.
- Added embedded firmware defaults for HTTPS proxying, device pins, maximum HTTP response size, and supported panel selection.
- Added Waveshare 13.3" Spectra 6 (`EPD_13in3e`) driver support.

### Bug fixes
- Fixed frame image previews fetched as BMPs by converting them to PNG before returning and caching them in the backend/API.
- Fixed embedded frame boot reporting so valid ESP32 boot IPs can update the frame host automatically.
- Fixed embedded boot metadata handling so width and height can be populated from device boot logs when not explicitly configured.
- Fixed HTTPS proxy port normalization to fall back to a valid default when invalid values are stored.
- Fixed Waveshare `EPD_13in3k` color classification from black-only to four-gray.
- Fixed Buildroot image services so FrameOS logs are not mirrored over the framebuffer display console.

### Maintenance
- Added ESP32 firmware build tasks, artifact handling, configuration hashing, OTA request tracking, and extensive backend tests.
- Added Docker image support for the ESP-IDF toolchain and ESP32 firmware build dependencies.
- Added CI coverage for ESP32 firmware builds, QEMU boot checks, and embedded Nim compilation.
- Added embedded app registry guards for apps that require host-only runtime features.
- Updated frontend visual regression snapshots for the new frame/workspace/settings UI.
- Refactored frame workspace/editor logic and removed the older panel container/panel registry components.

## 2026.6.17 (2026-06-11)

### New features
- No notable changes were found for this category.

### Bug fixes
- Backend/API log ingestion now commits each device log before publishing live updates, preventing SQLite write-lock starvation and “database is locked” storms during large batched log uploads.
- Backend log and metrics retention pruning now uses bulk deletes, reducing long write transactions when old per-frame records are trimmed.
- Settings UI now shows the actual FrameOS release version instead of a component version that may not change on every release.

### Maintenance
- Release automation no longer forces agent component version bumps when agent sources have not changed.
- Added a regression test to ensure log writes are committed before live log publishing.

## 2026.6.16 (2026-06-11)

### New features
- No notable changes were found for this category.

### Bug fixes
- Fixed backend database concurrency issues when using SQLite by enabling WAL mode, setting a 30-second busy timeout, and allowing SQLite connections to wait for write locks instead of failing immediately.

### Maintenance
- Updated release metadata for FrameOS 2026.6.16.

## 2026.6.15 (2026-06-11)

### New features
- Added a UI action to cancel an in-progress deploy from frame action menus and the deploy drawer.
- Added a backend/API cancel deploy endpoint that aborts the active deploy job, clears the per-frame deploy lock, and resets a stuck `deploying` status.
- Added a forced deploy option in the backend/API so operators can clear an existing deploy before starting a new one.
- Enabled agent deployment and agent-based deploy controls for Buildroot frames where an agent is configured.

### Bug fixes
- Fixed Buildroot agent updates by temporarily remounting the root filesystem read-write while installing or enabling agent service files, then remounting it read-only again.
- Fixed agent-driven setup runs so disruptive live hardening steps are deferred instead of interrupting the active agent connection.
- Improved deploy job tracking so completed or failed jobs only clear their own active deploy registration, avoiding races with newer deploys.

### Maintenance
- Added backend/API and task tests for cancelling deploys, forced deploys, deploy lock cleanup, and active deploy job tracking.
- Added runtime setup tests for detecting agent-managed setup processes and deferring live hardening changes.
- Added agent deployment test coverage for Buildroot-style read-only root remount handling.

## 2026.6.14 (2026-06-11)

### New features
- Runtime/device services now use systemd watchdog heartbeats and memory limits so FrameOS can restart automatically if the runner stalls or leaks memory.
- Backend/API log fetching now supports incremental log loading, letting the UI request only new log lines after the last seen log ID.
- Deployment now uses a per-frame deploy lock to prevent two deploy jobs from racing against the same device.
- Buildroot frames can resolve to precompiled Debian Bookworm ARM64 artifacts where applicable, reducing the need for a configured build environment.
- Home Assistant ingress can derive the frontend ingress path from the `x-ingress-path` header when available.

### Bug fixes
- Fixed unsafe asset path validation in the frame asset API so paths that merely share a prefix with the assets directory cannot escape it.
- Added a hard decompressed-size limit for gzipped request bodies to protect log ingestion and other APIs from oversized gzip payloads.
- Fixed generated Nim string/comment escaping for scene values containing backslashes, carriage returns, or newlines, avoiding deploy compile failures from malformed generated source.
- Improved frame image placeholder/error rendering so CPU-bound image generation no longer blocks the backend event loop.
- Fixed deploy job failure reporting so failed full and fast deploys are recorded as failed jobs instead of silently completing after logging an error.
- Improved log and metrics retention performance with indexed frame/timestamp queries, batched log commits, and less frequent prune checks.
- Fixed worker database session handling so concurrent background jobs no longer share one SQLAlchemy session.
- Fixed Redis lifecycle handling by reusing a shared Redis client per event loop and closing it cleanly on shutdown.
- Improved cross-compilation/build packaging for Waveshare drivers by copying external C sources and local headers referenced by Nim compile pragmas.
- Improved runtime/device resilience across setup, proxying, HTTP requests, process handling, logging, scheduling, and several display/input drivers.

### Maintenance
- Added database migrations for log and metrics frame/timestamp indexes.
- Added and expanded backend tests for frame logs, deploy workflow planning, cross-compile target resolution, deploy locking support, and driver build source staging.
- Added runtime tests for HTTP client and process helpers, and expanded setup/channel/portal coverage.
- Updated Buildroot image metadata used by deployment tooling.
- Bumped the release to FrameOS 2026.6.14.

## 2026.6.13 (2026-06-10)

### New features

- Backend database support was added for cloud auth identities, backend links, and synced cloud memberships.
- Buildroot images now include cron support via `dcron` and enable time synchronization with `systemd-timesyncd`.

### Bug fixes

- Runtime/device: the framebuffer driver now respects framebuffer row stride padding, improving rendering on devices where `/dev/fb0` line length is larger than the visible pixel width.
- Runtime/device: framebuffer rendering now scales images to the detected screen resolution when the rendered image size does not match the framebuffer size.
- Runtime/device: framebuffer rendering now rejects unsupported bit depths instead of attempting invalid writes.
- Backend/API: frame bootup logs no longer overwrite an explicitly configured frame width or height with autodetected device dimensions.
- Deployment: regenerated Buildroot base image metadata for Raspberry Pi Zero 2 W to match the updated image layout and service set.

### Maintenance

- UI: clarified the cross-compilation option label to say “Always compile on backend (this server)”.
- Added tests covering bootup resolution preservation and Buildroot image configuration changes.
- Bumped the FrameOS release to 2026.6.13.

## 2026.6.12 (2026-06-10)

### New features
- Buildroot frame creation now supports setting a root SSH password and selecting SSH keys during setup.
- Buildroot first-boot setup can apply `/boot` SSH settings, including root password and authorized keys, before Dropbear starts.
- Connected FrameOS agents now report their agent version to the backend, enabling the UI to show agent upgrade information.
- Frame image cards now include a preview shortcut for opening the frame preview view.
- The deploy plan UI now highlights FrameOS version install/upgrade information when planning deployments.

### Bug fixes
- Buildroot frames now respect an intentionally empty SSH key selection instead of falling back to default keys.
- Buildroot SD card image status is refreshed from the backend while preparing images, so stale, missing, failed, or completed jobs are surfaced instead of leaving the UI waiting indefinitely.
- Queued Buildroot SD image jobs now use a separate queue timeout, reducing false failures while a job is waiting to start.
- First-boot setup now writes the updated `frame.json` to the agent release directory as well as the runtime release directory, keeping the agent configuration in sync after setup.
- Dark mode styling was improved for auth/setup screens, including footer and warning panels.

### Maintenance
- Updated Buildroot SD image customization/bootstrap versions and refreshed the Buildroot image manifest.
- Added tests for Buildroot SSH password/key setup, SD image job status handling, agent version reporting, SSH key selection, setup payload syncing, and agent config loading.
- Refreshed frontend visual snapshots for the updated UI.
- Bumped the release to FrameOS 2026.6.12.

## 2026.6.11 (2026-06-09)

### New features
- No notable changes were found for this category.

### Bug fixes
- Fixed Buildroot first-boot startup so FrameOS systemd services are queued with `systemctl --no-block`, avoiding setup hangs while the first-boot oneshot service is still running.

### Maintenance
- Added a regression test to ensure first-boot service startup remains non-blocking.
- Updated release metadata for FrameOS 2026.6.11.

## 2026.6.10 (2026-06-09)

### New features
- HDMI/framebuffer devices can now detect `/dev/fb0` dimensions during setup and update the frame configuration with the detected width and height.
- The framebuffer driver now exposes a setup step, improving precompiled/shared-driver deployments for HDMI-style displays.

### Bug fixes
- Fixed split/grid rendering when all configured width or height ratios are `0`; FrameOS now falls back to equal cell sizing instead of dividing by zero.
- Buildroot SD image customization now accepts precompiled release images whose FrameOS or ASSETS partitions are larger than the default minimum layout.
- Deployments now continue cleanly when stopping `frameos.service` reports that the service is not loaded, while still stopping any matching FrameOS process.
- The framebuffer runtime now handles missing or unreadable `/dev/fb0` more safely by falling back to configured dimensions instead of failing initialization.

### Maintenance
- Buildroot helper image publishing now targets and validates `linux/amd64`, `linux/arm64/v8`, and `linux/arm/v7`.
- Device setup logging now uses a shared flushed logger for more consistent setup output.
- Added test coverage for framebuffer dimension persistence, shared driver setup logging, Buildroot image composition, deployment service stopping, and split/grid ratio handling.

## 2026.6.9 (2026-06-07)

### New features
- Added build environment selection for FrameOS builds, including local builds, SSH build hosts, Modal sandboxes, and an option to disable server-side builds when using precompiled Buildroot SD images.
- Added backend/API probes for build environments: operators can test an SSH build host for Docker/Buildx support and test Modal sandbox credentials/tooling before starting builds.
- Added Docker availability to the system info API and settings UI so operators can see whether the Docker CLI and daemon are available on the FrameOS server.
- Added support for preparing compatible precompiled Buildroot SD card images without requiring Docker or a configured build executor.
- Added a standalone `scripts/frameos-setup.sh` installer for deployment/setup workflows outside the main application container.
- Added a native FrameOS JavaScript transpiler/runtime path for device builds, replacing the previous bundled frontend transpiler asset.

### Bug fixes
- Buildroot SD image jobs now detect stale queued/running work using heartbeats and can recover instead of leaving frames stuck in a stale build state.
- Buildroot SD image status can still report usable precompiled image state when resolving the Buildroot base image metadata fails.
- Buildroot frame binary builds now disable on-device fallback when composing SD images, avoiding invalid fallback behavior during image generation.
- Removed the external `liblgpio` runtime/build dependency for native GPIO-based drivers, reducing deployment failures on systems where `liblgpio-dev` is unavailable.
- Waveshare build archives now include the required GPIO header when needed, fixing native driver compilation packaging.
- Agent cross-compilation now respects the selected build environment and reports clearer failures when a configured executor cannot support the target architecture.

### Maintenance
- Updated QuickJS to the 2026-06-04 source release across Docker builds, deployment helpers, and test targets.
- Refactored build execution into shared local, SSH build host, and Modal sandbox executors.
- Refreshed cross-toolchain image configuration and CI coverage for cross-compilation workflows.
- Added and expanded tests for build environments, Modal sandboxes, Buildroot SD images, deploy planning, the setup script, native JS transpilation, and GPIO bindings.
- Reduced default Buildroot FrameOS/assets partition sizes and added data partition headroom logic for generated SD images.

## 2026.6.8 (2026-06-04)

### New features

- Added per-frame timezone update settings across the UI, backend/API, and device runtime, including enable/disable, update hour, and update URL.
- Buildroot SD image generation can now customize precompiled full SD images, reducing the need for local FrameOS and agent builds when a matching image is available.
- Buildroot images now include first-boot SD card expansion support, so the device can grow its partitions after being written to a larger card.
- Deploy and fast-deploy tasks can now use stable task IDs, with start, completion, and failure markers in frame logs for better UI progress tracking.
- Frame boot reports now include timezone update configuration, and the backend can learn a frame’s timezone from boot logs when no timezone is already stored.

### Bug fixes

- Frame image previews now return a rendered error PNG when a refresh fails and no cached image is available, instead of returning a JSON error response.
- Explicit timezones are now preserved for Raspberry Pi OS frames instead of being omitted from generated frame configuration.
- Stored timezone handling now accepts safe custom timezone names while still rejecting unsafe paths and malformed values.
- The FrameOS agent now closes its internal HTTP client after proxied HTTP commands, preventing connection/resource leaks.
- RTSP snapshot capture now streams ffmpeg output through a managed process with timeout and output-size limits, improving reliability and cleanup.
- Metrics logging now records a metrics error sample instead of letting a metrics collection exception stop the loop.

### Maintenance

- Added database migration support for the new per-frame timezone updater configuration.
- Added backend tests for timezone handling, deploy task IDs, frame image error responses, Buildroot SD image behavior, and local command logging.
- Added runtime process utility tests and updated metrics/timezone updater tests.
- Updated Buildroot image tooling, manifests, and documentation for the newer SD image customization flow.
- Refined frontend visual snapshots for the updated frame settings, metrics, workspace, and global settings screens.

## 2026.6.7 (2026-06-03)

### New features
- UI: workspace frame cards now show metric alert indicators and fetch lightweight recent metrics previews for faster status checks.
- Backend/API: added `GET /frames/{id}/metrics/recent` with `limit` and `since` filters for efficient recent metric loading.
- Runtime/device: metrics now report CPU core count and include a per-boot runtime ID, helping operators distinguish data across device reboots.
- Runtime/device: FrameOS now starts a timezone updater so configured timezone changes can be applied while the device is running.
- Deployment: release automation now builds a Raspberry Pi Zero 2 W Buildroot SD image artifact, including metadata, for easier first-time installation.

### Bug fixes
- Deployment: fixed Buildroot release image Docker mount handling so release image composition can find downloaded prebuilt artifacts correctly.
- Deployment/runtime: Buildroot devices now prefer the active `/boot/config.txt` when applying boot config changes, avoiding writes to the Raspberry Pi OS firmware config path.
- Deployment: cross-compilation now uses safer Docker base image selection, including canonical Ubuntu codenames, fallback defaults for invalid detected releases, and the correct Buildroot toolchain base.
- Backend/API: metrics are now returned as stored without adding synthetic reboot marker annotations, while preserving runtime boot IDs.
- Runtime/device: Buildroot systemd service setup now supports console logging and can install the packaged service file when present.
- Runtime/device: Buildroot image boot config now reserves less GPU memory by default, returning more RAM to Linux/userland.

### Maintenance
- Added tests for recent metrics, metric boot IDs, Buildroot release image generation, boot config detection, timezone updating, cross-compilation image selection, and deployment planning.
- Updated Buildroot image tooling and documentation for release-image generation.
- Updated visual regression snapshots for the frame debug UI.
- Improved release workflow ordering so multi-arch image publishing waits for Buildroot release image generation.

## 2026.6.6 (2026-06-02)

### New features
- Added the first backend/API foundation for multiple projects: frames, settings, assets, fonts, templates, repositories, chats, logs, metrics, scene images, and AI tools are now scoped to a project.
- Added project listing and lookup APIs, with default project creation for existing single-user installs and Home Assistant ingress installs.
- Updated deployment/bootstrap flows to be project-aware, including generated frame bootstrap URLs and project-scoped frame access.
- Updated the frontend to load project context and route API calls through the selected project.
- Added Home Assistant ingress routing support for project-aware frontend navigation.

### Bug fixes
- Fixed frame workspace actions by moving them into a dedicated actions menu so frame operations remain available and correctly wired from the workspace UI.
- Fixed runtime/device HTTP limit handling across FrameOS HTTP downloads/uploads and data apps, improving reliability for larger images and URL-based assets.
- Fixed project isolation for shared resources so assets, fonts, templates, repositories, chats, scene images, settings, and frame lookups no longer leak across projects.
- Fixed frame image, state, and uploaded-scene cache keys to use frame IDs, reducing collisions between frames with similar network settings.
- Improved AI scene/app chat error handling for missing or inaccessible configured models, returning clearer operator-facing guidance.
- Fixed Home Assistant ingress authentication behavior for project-scoped APIs and websocket access.

### Maintenance
- Added database migrations for organizations, projects, memberships, and project IDs on existing FrameOS data.
- Removed legacy stored AI embedding models/endpoints and replaced scene context building with a catalog-based backend utility.
- Added multitenancy migration and API test coverage across frames, repositories, templates, settings, logs, metrics, and websockets.
- Updated frontend visual snapshots and E2E seed data for the project-aware UI.
- Added explicit Monaco editor worker configuration for the frontend build.
- Updated CI workflows for buildroot/cross-toolchain image publishing and to avoid unnecessary test runs on digest-only updates.

## 2026.6.5 (2026-06-01)

### New features
- Added a per-frame “Maximum HTTP response size for JavaScript apps” setting in Frame Settings, used by `frameos.fetchText` and `frameos.fetchJson` for larger feeds or API responses.
- Exposed the HTTP response size limit through the backend API and device runtime configuration, with a default of 64 MiB.
- Added a “Scene settings” action to the workspace scene dropdown for quicker access to scene configuration.

### Bug fixes
- Fixed rotated frame preview placeholders so “no image” placeholders use the correct rotated dimensions.
- Improved frame image loading so the UI detects initial placeholder images and requests a fresh image once instead of leaving stale “no image” previews visible.
- Avoided unnecessary image refresh work for cache-check `HEAD` requests when no cached image exists.
- Fixed shared compiled scene bundle initialization by setting host callbacks directly, improving reliability for shared-scene deployments.

### Maintenance
- Added a database migration and schema coverage for the new frame HTTP response size limit.
- Expanded backend, runtime, and code generation tests around image placeholders, frame config, server API payloads, and shared scene bundles.
- Updated visual regression snapshots for frame debug and settings screens.
- Updated the bundled app metadata after reordering the “Set as state” app fields.

## 2026.6.4 (2026-06-01)

### New features
- Added a frame-level image engine setting, allowing FrameOS operators to choose Pixie/default rendering or ImageMagick where supported.
- Exposed the configured/effective image engine through frame configuration, device startup logs, and the frame API.
- Added ImageMagick support to Buildroot images and included FFmpeg/FFprobe libraries for richer runtime media handling.
- Increased the Buildroot FrameOS partition default size to 1 GB to allow more room for runtime files and deployments.
- Consolidated the FrameOS setup/deploy flow so setup JSON handling uses the runtime `frameos setup --with-setup` path.

### Bug fixes
- Fixed deploy planning so detected device OS can update the frame deployment mode between Raspberry Pi OS and Buildroot, including resetting the SSH user from `root` back to `pi` when appropriate.
- Fixed Buildroot full deploy planning to avoid Raspberry Pi OS package-install assumptions such as remote `apt` handling.
- Fixed deploy plan previews so mode and SSH user changes discovered during planning are persisted back to the frame when needed.
- Fixed precompiled FrameOS deployments to skip unnecessary local source preparation and modification steps.
- Improved SVG rendering by using the new image decoding fallback path instead of requiring ImageMagick-only SVG rendering.
- Scene generation now fails clearly when a referenced child scene is missing instead of silently logging and stopping generation.

### Maintenance
- Added a database migration for the new `image_engine` frame setting.
- Updated frontend frame settings and deploy-plan UI snapshots for the new deployment and image-engine behavior.
- Expanded backend and runtime tests for deploy planning, Buildroot image configuration, setup handling, frame serialization, and image utilities.
- Updated Nim package dependencies used by the FrameOS runtime and app editing context.
- Refreshed Buildroot image tooling, manifest data, and boot logo assets.

## 2026.6.3 (2026-05-31)

### New features

- Added a Buildroot-based installation path for supported Raspberry Pi targets, including Raspberry Pi Zero 2 W, with backend SD-image generation, network/Wi-Fi defaults, boot logo customization, and UI install/deploy flow support.
- Added a new frame bootstrap flow that generates a `curl | sudo sh` command to install FrameOS and the FrameOS agent as systemd services, with token regeneration and Home Assistant ingress/forwarded URL handling.
- Added per-frame timezone support, including a global default timezone setting and bundled runtime timezone data.
- Added a `shared-scenes` compilation mode for deployments that package compiled scenes as shared libraries.
- Frame creation now fills in known display dimensions for many Pimoroni Inky, HyperPixel, and Waveshare devices.

### Bug fixes

- Fixed timezone alias handling so aliases are preserved alongside canonical timezone data and existing timezone selections are not dropped.
- Fixed release driver setup generation so shared/precompiled driver artifacts include the expected setup helpers.
- Fixed release agent setup generation paths used by deployment tooling.
- Buildroot SD-image deploy state is now updated when a frame reports bootup, so successful deploy tracking reflects the booted image.
- Improved frame state/image refresh coordination to reduce duplicate refreshes and back off after failed state refresh attempts.

### Maintenance

- Added E2E installation coverage, including real Buildroot SD-image and FrameOS runtime tests.
- Split visual regression tests into shards and changed snapshot updates to be collected and committed after shard completion.
- Added workflows and tooling for publishing Buildroot and cross-toolchain container images.
- Added automated timezone data sync and validation.
- Updated Docker runtime dependencies needed for image generation and device deployment tooling.

## 2026.6.2 (2026-05-28)

### New features
- Added configurable frame error behavior in the UI, backend/API, and runtime: operators can choose safe mode, show-error-and-retry, or silent retry modes with retry timing settings.
- Added native Nim driver support for many Pimoroni Inky displays, including Inky Impression, Inky pHAT, and Inky wHAT variants, with PNG rendering support where applicable.
- Added a native `pimoroni.hyperpixel2r_native` driver path using `lgpio`, while keeping existing `pimoroni.hyperpixel2r` configs on the legacy framebuffer-based driver.
- Added deployment/prebuilt target support for Ubuntu 26.04 / resolute.
- Added a shared frame connection status dot component in the UI for clearer frame connectivity indicators.

### Bug fixes
- Fixed Waveshare `EPD_5in83_V2` handling to use the four-gray initialization and display path instead of treating it as black-only.
- Improved Raspberry Pi OS sudo failure guidance during deploys with the exact `raspi-config` menu path for disabling the Admin Password requirement.
- Preserved legacy HyperPixel 2r deployments by separating the old Python/vendor-backed framebuffer driver from the new native driver.
- Normalized and migrated frame error behavior settings, including legacy silent retry window fields, to avoid invalid or missing runtime configuration.

### Maintenance
- Expanded tests for device driver selection, frame error behavior normalization, deploy planning, cross-compilation targets, and release driver generation.
- Updated prebuilt dependency tooling and manifests for `lgpio` and Ubuntu 26.04 targets.
- Updated frontend visual snapshots for the changed frame settings, debug, and workspace UI.
- Added release workflow automation for posting published release notifications.
- Updated bundled Inky Python requirements and related vendor setup tests.

## 2026.6.1 (2026-05-27)

### New features
- Added an agent bootstrap flow: the backend/API and UI can generate a tokenized `curl | sudo sh` command that installs a precompiled FrameOS agent and writes the frame’s agent configuration.
- Added selectable agent task transport for deploy and restart operations (`auto`, `agent`, or `ssh`), allowing agent-managed frames to deploy and restart without relying on SSH.
- Added frame mountpoint configuration for Samba/CIFS shares, with backend storage/API support, deployment planning for `cifs-utils`, and runtime/device support for mounting configured shares.
- Added refreshed FrameOS logo assets and related UI updates across the workspace and frame screens.

### Bug fixes
- Agent deploys are more robust: binaries are uploaded compressed, verified with SHA-256 before activation, staged releases are checked, and deploys wait for the restarted agent to come back.
- Restarting the agent through the agent transport now uses a delayed systemd restart command so the restart can complete without killing the active command connection too early.
- Deployments using the agent transport now skip SSH `authorized_keys` installation and use the current remote user for the runtime service instead of assuming the configured SSH user.
- Agent bootstrap URLs now respect forwarded host/protocol information and ingress paths, improving operation behind proxies and Home Assistant ingress.
- Remote command execution now validates the requested transport and gives clearer failures when agent transport is forced but unavailable.

### Maintenance
- Added database migrations for frame mountpoints and scene execution mode defaults.
- Expanded backend tests for frame APIs, agent bootstrap/deploy/restart flows, remote execution, terminal websockets, and deployment planning.
- Expanded runtime/device tests for configuration, setup, runner loop behavior, server APIs, and web routes.
- Sharded frontend visual regression tests in CI and updated visual snapshots for the UI changes.

## 2026.6.0 (2026-05-27)

### New features
- Major UI redesign with a new FrameOS shell, redesigned login/signup screens, frame home, frame dashboard, and dedicated frame, scene, and app workspaces.
- Added new workspace drawers and indicators for deploy plans, unsaved frame changes, live frame status, and frame change status.
- Added long-running task toasts so deploys, uploads, and other background work can surface progress and results in the UI.
- Added local account management for non-Home Assistant installs, including API and settings support for viewing the current user, changing email, and changing password.
- Added persistent terminal session UI support for frame terminals.
- Added cached backend responses for frame assets and frame state, with cache status metadata returned to the UI.
- Added active scene information to frame API responses for easier dashboard and workspace state display.

### Bug fixes
- Fixed frame “last activity” timestamps so backend connection attempts, SSH noise, and image fetch failures no longer make a frame look recently active.
- Improved scene image serving by adding private cache headers and generating thumbnails only when thumbnail images are requested.
- Fixed Home Assistant ingress path handling by normalizing Supervisor-provided paths and honoring the `x-ingress-path` header when serving the frontend.
- Disabled local account-management endpoints when running under Home Assistant modes, where authentication is handled externally.
- Improved agent deployment and restart logging so missing frames and command failures are recorded in frame logs.
- Fixed the runtime `frameos setup` command to exit successfully after setup completes without requiring a reboot.

### Maintenance
- Added frontend end-to-end and visual regression coverage for the redesigned UI across light/dark themes and multiple viewport sizes.
- Expanded backend tests for account management, ingress behavior, frame activity timestamps, frame asset caching, and log handling.
- Expanded CI to run the new frontend visual regression suite and upload reports.
- Updated release automation and cross-build validation for generated release artifacts.
- Refreshed frontend dependencies and shared UI/theme utilities to support the redesign.

## 2026.5.16 (2026-05-24)

### New features
- Agent deployments can now use the precompiled agent binary from FrameOS release archives on supported targets, reducing the need to compile the agent locally during deployment.
- FrameOS release archives now include the `frameos_agent` binary alongside the FrameOS runtime artifacts.
- The agent `version` command now reports the packaged FrameOS agent version instead of always returning `0.0.0`.

### Bug fixes
- Deploy plan previews and full deploy planning no longer require Nim to be available unless a source build is actually needed.
- Agent deployment no longer requires Nim before the deployer starts, allowing precompiled-agent deployments to proceed on systems without a local Nim installation.
- Agent release builds now quote build paths and version flags correctly, fixing failures when source paths contain spaces.
- Precompiled release extraction now supports the new archive layout while retaining compatibility with the older `prebuilt-cross/<target>` layout.

### Maintenance
- Release artifacts are now packaged under a single top-level archive directory named for the FrameOS version and target.
- Cross-compilation tooling was extended to build and cache agent release artifacts in addition to FrameOS runtime artifacts.
- Added tests for precompiled agent downloads, agent deployment fallback behavior, archive layout handling, and cross-build command generation.

## 2026.5.14 (2026-05-21)

### New features
- Frames can now be archived from FrameOS, with backend/API support for the archived state and archived frames shown at the bottom of the frames list in the UI.
- Deployments now default to precompiled FrameOS mode when eligible, falling back to a single executable when precompiled releases cannot be used.

### Bug fixes
- Docker deployments once again include packaged scene templates, restoring built-in system repository templates in container installs.
- The RTSP Snapshot app now runs `ffmpeg` with safer argument handling, improved timeout/cleanup behavior, output size protection, and debug logs for start/completion details.
- Device log files now use the original log event timestamp for dated filenames and line timestamps instead of the time the logger writes the file.
- Shared/precompiled driver setup now keeps driver libraries loaded after setup, improving reliability for runtime/device driver initialization.

### Maintenance
- Added a database migration for the new frame archived flag.
- Expanded backend, deployment, RTSP Snapshot, logger, and driver code generation test coverage.
- Updated Docker build inputs to include scene templates in both build and runtime images.

## 2026.5.13 (2026-05-20)

### New features
- Metrics now retain more history: the backend keeps up to 11,000 metric samples per frame, and the on-device admin server keeps a larger recent metrics buffer.
- The Metrics panel now includes a time range selector, shows the number of metric points, and adds runtime size metrics with pixel-formatted values.
- Runtime diagnostics are now included in regular device metrics even when debug mode is off, making stalled renders and active scene/node state easier to inspect.

### Bug fixes
- Fixed automatic reboot schedules: hourly reboot options now generate valid cron entries for the selected hour, and legacy saved schedules are normalized during API serialization and deployment.
- Fixed remote build host command output handling so line breaks are preserved, avoiding merged file lists in build/deploy workflows.
- Improved metrics trimming so the backend removes exactly the excess samples when a frame exceeds the retention limit.
- Fixed the Metrics brush chart so custom visible time ranges remain selectable even when they extend beyond the loaded metric range.
- Improved Home Assistant sensor runtime diagnostics handling to avoid recomputing scene/event context during deferred logging.
- Improved UI asset loading for shared logo images in the header, login, and signup screens.

### Maintenance
- Added `ping` to the FrameOS container image for easier network diagnostics from deployments.
- Added and updated backend and runtime tests for reboot cron normalization, metrics retention, runtime diagnostics, build host output handling, and deployment planning.
- Cleaned up diagram zoom labels so app, event, and state node names keep their original capitalization.

## 2026.5.12 (2026-05-18)

### New features
- RTSP Snapshot now has a configurable “FFmpeg timeout in seconds” setting, defaulting to 15 seconds.
- The scene diagram now shows large node labels when zoomed far out, making complex scenes easier to navigate.
- The scene diagram now highlights edges connected to the selected node, making data and execution flow easier to trace.
- Imported or older scenes without saved node positions are now automatically arranged with updated scene graph layout handling.

### Bug fixes
- RTSP Snapshot timeout errors now report the configured timeout duration instead of always showing the default.
- Backend metrics storage now keeps recent metrics entries separately from general logs, so the metrics API returns only stored metrics records more reliably.
- Device log forwarding now preserves log JSON payloads without double-encoding them.
- Frame health/status UI can now treat otherwise “ready” frames with logs older than an hour as stale.

### Maintenance
- Updated tests for RTSP Snapshot timeout handling, log serialization, channel logging, metrics logging, and frame API metrics behavior.
- Refactored runtime logging to use a structured serialized log type across channels, file logging, WebSocket broadcast, and backend upload.
- Updated sample scenes, including the Webcam RTSP sample configuration.
- Simplified the Docker release workflow by removing the separate release test job dependency from artifact builds.

## 2026.5.11 (2026-05-17)

### New features
- Runtime/device metrics now include disk usage totals, used space, available space, percentage, and filesystem details.
- The frame UI now shows disk usage in the Metrics panel, header summaries, and expanded metrics log entries.

### Bug fixes
- Fixed `frameos_agent` startup on older systems where `/boot/firmware` is not present.
- Improved RTSP snapshot handling so `ffmpeg` timeouts and oversized outputs are stopped cleanly and reported with clearer error messages.
- Home Assistant sensor apps now use bounded HTTP fetching with response size and time limits, improving behavior when Home Assistant responses hang or are too large.

### Maintenance
- FrameOS runtime and shared driver/scene library builds now compile with Nim’s `-d:malloc` flag for consistent allocator behavior.
- Added tests for disk usage metrics, RTSP snapshot timeout handling, and FrameOS build flag generation.

## 2026.5.10 (2026-05-17)

### New features
- Added a new Wikimedia Commons data app, including tests and a sample scene/template for pulling images from Wikimedia Commons.
- Added shared compiled scene libraries for shared/precompiled compilation modes, so compiled scenes can be built and deployed as separate `.so` libraries.
- Updated frame compilation settings to use a broader `compilationMode`, covering both driver and scene library behavior.
- Added metadata display support in image-related sample scenes/apps, including URL images, SD card images, Unsplash images, AI-generated images, and Wikimedia Commons images.

### Bug fixes
- Fixed the backend frame image endpoint so it no longer crashes when a frame returns an image without a scene ID header and there is no cached active scene.
- Improved shared-library deployment behavior so compiled driver setup hooks can run from driver libraries in shared/precompiled modes.

### Maintenance
- Added an SSH deployment end-to-end CI job using a disposable Debian SSH target to validate real deploy flows.
- Added deployment E2E documentation and test infrastructure for SSH targets.
- Added tooling and tests for installing prebuilt QuickJS dependencies.
- Expanded backend code generation and deployment tests for shared driver libraries, shared scene libraries, precompiled builds, and cross-build metadata.

## 2026.5.9 (2026-05-08)

### New features
- The Logs panel can now expand metrics entries with “show all”, including nested and array-based metrics with clearer formatting for bytes, percentages, temperatures, and status/error fields.

### Bug fixes
- Hardened runtime/device HTTP downloads across data apps, image loading, URL downloads, weather, BeRecycle, and JS app fetches with response size limits, time limits, HTTP URL validation, and safer connection headers.
- Home Assistant sensor reads now reject oversized or stalled responses, avoid compressed responses, close connections explicitly, and cache very recent data sensor fetches to reduce repeated requests.
- RTSP snapshot capture is now safer and more reliable: ffmpeg uses a temporary output file, has a 15-second timeout, enforces a maximum output size, disables stdin, and cleans up temporary files.

### Maintenance
- Added a shared bounded HTTP client helper used by multiple FrameOS runtime and data app download paths.
- Added Home Assistant sensor test coverage for cached responses.
- Prepared the FrameOS 2026.5.9 release.

## 2026.5.8 (2026-05-08)

### New features
- Runtime/device setup has moved onto the frame: deployments can now use device-side setup steps for SPI, I2C, no-SPI, boot config, and supported display drivers.
- Shared/precompiled display drivers can now provide setup hooks, including Waveshare driver variants.
- The frame logs UI/backend now supports downloading the full persisted log history as a `.log` file.
- Frame runtime diagnostics and command discovery were added so deployments can detect supported runtime commands such as setup/check.

### Bug fixes
- Frame log listing now returns the latest 1,000 logs in chronological order without loading the entire log history first.
- Per-frame log retention was increased to 10,000 logs, reducing premature log pruning for busy frames.
- Waveshare setup handling was corrected for IT8951/EPD_10in3 and no-SPI variants so deployments apply the right boot configuration instead of generic SPI setup.
- Raspberry Pi OS Bullseye targets can now resolve prebuilt dependencies for cross-compilation.
- The lgpio dependency checksum was corrected for source-based installs.
- Frame tasks now reload fresh frame data before deploy, restart, reboot, stop, reset, and agent actions, reducing stale-state issues after settings changes.

### Maintenance
- Added tests for device setup, setup command behavior, deployment planning, driver build modes, log downloads, and cross-compile dependency handling.
- Updated build and cross-toolchain tooling for frame runtime and driver builds.
- Updated default models used by AI-assisted app and scene tooling.
- Improved release/deployment automation, including Home Assistant add-on publishing updates.

## 2026.5.7 (2026-05-05)

### New features
- Added an experimental **Precompiled only** driver build mode in RPi OS frame settings.
- Full deploys can now use a published precompiled FrameOS binary with shared driver libraries when all scenes are interpreted.
- Deploy planning now shows whether a precompiled release will be used, or why it was skipped, in the deploy summary.
- Backend deployment now caches downloaded precompiled FrameOS archives and extracts only the required driver libraries and vendor folders for the frame.

### Bug fixes
- Runtime metrics logging no longer emits an extra “enabled” placeholder event before the first metrics sample.

### Maintenance
- Release publishing now waits for prebuilt cross-compilation artifacts before publishing multi-architecture deployment images.
- Cross-build tooling and tests were updated to support the new precompiled driver build mode.
- Added backend tests for precompiled release download, caching, deploy planning, and driver build mode behavior.

## 2026.5.6 (2026-05-04)

_See the [GitHub release](https://github.com/FrameOS/frameos/releases/tag/v2026.5.6)._

## 2026.5.5 (2026-05-04)

Prebuilt cross artifacts are attached as versioned tar.gz archives.
