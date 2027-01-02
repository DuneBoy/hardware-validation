# K116s handoff

Working notes passed between the MacBook and the desktop. **Not for Aurora: leave this file and `K116S-GUIDE.md` out of every pull request.**

Updated 1 January 2027, 20:45, from the MacBook.


## Prepared (2 January, 10:40): re-test of linux#9513 and a macOS power test

- kbd-light#29 is merged. linux#9513 only lacks a hardware row at its new head `0c76ffd8d462`; its author asked for a re-test on the K116s.
- Test kernel built, not installed: `~/code/touch-power/pkg`, package `linux-aurora-touchtest` release 3 (main `44b7f40faf5a` plus #8131, #9494 and #9513 at `0c76ffd8d462`). Test: `~/code/touch-power/run-9513v2.sh`. It also shows the display's own power (`SMC PDBR`).
- Question for macOS: does it use less power for the touchscreen while nobody touches it? `~/code/touch-power/macos/probe.c` reads the same two sensors in macOS and Linux during the same steps. This decides whether recording macOS (see linux#9492) is worth the work.
- All next steps: `~/code/touch-power/next-step-9513v2.txt`.

## Next (1 January, 20:50): follow-ups on our open pull requests

Back on the release kernel since 20:49, test kernel removed, hardware description normal again. Checked what blocks each item:

- aurora-silicon/kbd-light#29: hardware line posted, waiting for a Core review.
- aurora-silicon/linux#9223: sithglan asks for a start without `b4817ea663a3`. The burst is not at every start (2 of 5 on kernels that all contain it). Answer posted, waiting for sithglan.
- aurora-silicon/alarm-aurora#1156: conflict solved, pkgrel 5 tested, hardware line at `18583cdb0336` posted and accepted. Waiting for a maintainer to start CI and for a code owner review.
- aurora-silicon/speakerguardd#534 and #535: sound run done, hardware lines posted and accepted, CI ok. Waiting for a code owner. Installed here: `speakerguardd-v2 1.0.0alpha.2-49.2` with both heads, speakers on. Speakers also play after a normal restart (21:03), no pop when moving the volume. Back to the Aurora packages: `sudo ~/code/k116s-drafts/followups/undo.sh`.
- aurora-silicon/linux#9494: everything there, waiting for Core or a maintainer.

Texts are in `~/code/k116s-drafts/followups`.

## Done (1 January, 19:15): touchscreen test kernel

Built on the Mac in `~/code/touch-power`: Aurora main `44b7f40faf5a` plus #8131, #9494 and our patch that powers the touch sensor off while nothing uses it (branch `hid/kiwi-idle-off`, only on the Mac). Running since 19:34. First result: sensor stays on, because `aurora-kbd-light` holds the touchscreen open; fix in `~/code/kbd-light`, try it with `sudo ~/code/touch-power/kbd.sh`. With both, test.py passes: 5.7 W to 4.2 W with touch off. Both lid tests pass (`hands.py`). The charger test was with a 140 W charger by mistake, then with the 45 W one 7 of 7 held. Now testing aurora-silicon/linux#9513 instead of our patch, steps in `next-step-9513.txt`. Before: `test.py` there, then lid closed with touch on and off, then the 45 W charger. `next-step.txt` has all steps.

## Done (1 January, 18:47): retest posted

All tests of the new video layer version passed (`K116S-STATUS.md`). The result is posted on omacom/omarchy-pkgs#6340. The test kernel is removed. One more restart brings back the normal hardware description.

## Now: video on its own display layer, pull request open

`linux-aurora-videotest` = this morning's test kernel + the driver part of #8863 + `<1 1 1 0>` for K116s, touchscreen left out on purpose. Source: branch `k116s-video-test` in `~/code/aurora-main0101`. Built and packaged, not started yet. Install: `sudo ~/code/video-underlay/kernel/install.sh`; undo: `remove.sh` next to it, then one more restart.

Desktop: patched aquamarine and Hyprland (omacom/omarchy-pkgs#6339 and #6340) built into `~/code/video-underlay/prefix` by `build-desktop.sh`, nothing installed system-wide. `HYPRLAND_NO_UNDERLAY=1` switches the layer off for the comparison.

Installed on 1 January at 14:25 and set to start once. The next login also starts the test desktop once (`~/code/video-underlay/once.sh`, cancel with `once.sh off`; with any other kernel it starts the normal desktop). `once.sh nolayer` does the same with the layer off.

Before the restart, on the normal kernel and desktop, charging: mpv drawn by the graphics chip 433 and 422 wake-ups/s, 18.7 and 19.4 W against 14.3 W empty. mpv cannot hand hardware video to the normal desktop (NV12 refused); the patched one takes it. Test: `python3 ~/code/video-underlay/videotest.py`, on battery.

**Result, 1 January, on battery:** video in a window 9.3 to 9.7 W drawn by the graphics chip, 6.5 to 6.7 W on its own layer, empty 4.6 to 4.7 W. Pointer, three layers, screen off/on and resizing pass. Without touch the idle drain is gone (linux#9492). Pull request commit: branch `dts/k116s-overlay` in `~/code/aurora-k116s-overlay`, drafts in `~/code/k116s-drafts/video-layer/`. Nothing posted. The picture looked right to Sammy, also after sleep.

**Solved, 15:05:** the layer stops being used after locking with hyprlock, also without sleep, until the desktop is started again. A new desktop session on the same kernel, after the same deep sleep, uses it again, so the kernel change is fine and the bug is in the desktop patches (omacom/omarchy-pkgs#6340). Posted on 1 January: aurora-silicon/linux#9494 (kernel), a comment with the lock bug on omacom/omarchy-pkgs#6340, and the touch follow-up on aurora-silicon/linux#9492. 

**Done, 1 January 15:35, on `a76bd8778405`:** PASS. 10.3 to 11.1 W drawn by the graphics chip, 8.1 to 8.3 W on the layer, empty 6.2 W (touch is on). Three layers, screen off/on, resizing and a 2 minute deep sleep without the lock pass. Small jitter and color change 1.1 s after a video starts, when it moves to the layer: fits aurora-silicon/linux#7955 (open, draft). The pull request has this result since 15:36, and the bot accepts the hardware row; a code owner's approval is missing. Camera indicator test at 15:38 (`camera/indicator-on.sh`, `camera/camtest.py`): the mark appears, the video moves to the graphics chip and back, black for about one frame when the camera starts. The camera result is in the pull request too. 

**Next: fix the lock bug and the color change ourselves (Sammy's wish, 1 January).**
- Lock bug: cause found. hyprlock takes one wlr-screencopy frame, Hyprland keeps that session forever, and the overlay check counts it. Fix in `~/code/video-underlay/lockbug/fix.patch`, built into the test desktop. `lockbug/prove.py` shows the bug without locking.
- Color change: aurora-silicon/linux#7955 picked onto the posted commit (branch `k116s-color-test` in `~/code/aurora-main0101`, `eb0e7c07b4ae`), kernel `linux-aurora-colortest`. Install from the running test kernel: `sudo ~/code/video-underlay/color/install.sh`, restart, log in (test desktop armed once).
- Then: `lockbug/prove.py`, one real lock and unlock plus `aftersleep.py`, `bars.py` (watch the color bars about 1 s after each start), `flash.py`.
- **Result, 16:03:** both work. The overlay stays in use after a real hyprlock lock. The brightness jump came from Hyprland's color conversion (`render:cm_enabled`), not from the kernel; second fix in `~/code/video-underlay/colorbug/fix.patch`, drawn values now equal the video. #7955 alone did not remove the jump.
- Once per boot so far: `tas2764 3-003c` logged `bad TDM clock` 10 times at login on the color test kernel, 15:52. Check on the next start.
- Drafts in `~/code/k116s-drafts/lock-and-color/`, all posted on 1 January about 16:10 with Sammy's OK: both fixes on omacom/omarchy-pkgs#6340, the result on aurora-silicon/linux#7955, the corrected text of aurora-silicon/linux#9494. Sammy saw no shift with the fixes. Open: the small jitter at the switch, the black frame when the camera starts, browsers.
- Clean-up done on 1 January 16:10: all test kernels removed, restarted, normal kernel, desktop and hardware description are back (the touchscreen is off again, as expected on release 29). The `bad TDM clock` messages did not come back on the normal kernel.

Earlier plan, kept for the steps: the same test on the exact posted commit. Aurora's bot asks for a result at the head (`needs-hw-row`). `linux-aurora-exacttest` = `a76bd8778405`, built and packaged on 1 January 15:11. Install from the running test kernel: `sudo ~/code/video-underlay/exact/install.sh` (removes `linux-aurora-videotest`, no room for both), restart, log in (test desktop armed once). Then: layers, `edges.py`, `battery.py` on battery, `aftersleep.py` after a lid-closed sleep and a new login, look at the picture. Put the result with the full SHA in the pull request. Touch is on in this kernel, so idle is probably about 1 W higher. Undo: `exact/remove.sh` from the normal kernel, then one more restart.

**To do after the restart:** layers in `modetest -M apple -p`, video in a window with and without the layer (power), cursor on top, screen off and on, deep sleep, camera indicator. Also run `~/code/battery-test/find.py`: this kernel has everything but touch, so it shows whether touch caused the 1.1 W (linux#9492).

## Before that: nothing to run, waiting for reviews. The touchscreen description probably costs about 1.1 W, reported as linux#9492

The Mac is **back on normal aurora29** since 12:57. What was in the test kernel: Aurora's `release/7.4-jan3-20270103` (`578761bcedbb`) plus #9176, #9116, #9117, #8643, #7700, #9015, #7464, #7639, #7638, #7427.

| Check | Result |
|---|---|
| Keyboard, trackpad, Wi-Fi | works |
| Touchscreen | first no touches: the 16-inch sensor fix `f137d3b35bc6` was missing. Fixed driver swapped in until the restart (`~/code/touch-test`). The person confirms taps work with it |
| Volume pop on `8c47614e` | was still there. Cause found and fixed in [speakerguardd#535](https://github.com/aurora-silicon/speakerguardd/pull/535) (`857096c8`); the person heard it is gone |
| Sleep with the speakers on | **passes**: two deep sleeps (862 s silent, 197 s started during sound), one dark wake each, sound clean after both, no faults. Script and results: `~/code/speaker-test/sleep-check` |
| Idle power against aurora29 | **the comparison was not clean.** Both sides (5.98 and 5.87 W, empty desktop, on battery, brightness 386) ran with the test kernel's hardware description: Stage 2 only goes back at the next restart |

Everything outside the 3.8 V rail used 2.7 W at 10:40 (aurora29, its own hardware description) and 4.4 W since the 11:13 restart into the test kernel, also after going back to aurora29. The running description is still the test kernel's. Against aurora29's it adds the touchscreen (`kiwi`, #9116), CLKREQ for Wi-Fi and the SD reader (#8643) and the performance counters (#9117).

| Empty desktop on battery, 13:16, test description | Whole Mac | 3.8 V | Rest |
|---|---|---|---|
| Brightness 386 | 5.8 to 6.1 W | 1.3 to 1.5 W | 4.5 to 4.6 W |
| Brightness 30 | 5.38 W | 1.49 W | 3.89 W |
| Screen off | **1.74 W** | 1.29 W | 0.46 W |

So the extra is only there while the screen is on. Suspect, not proven: the touch sensor. Disabling touch in Hyprland closes the device, but it keeps sending (360 interrupts a second) and the power stays the same.

**Result after the 13:19 restart, aurora29 with its own description (Stage 2 committed), same test:** 4.90 / 4.76 / 4.77 W at brightness 386 and 4.23 W at 30, so about 1.1 W less. The rest fell from about 4.5 to 3.0 W, the 3.8 V rail rose from about 1.4 to 1.85 W. Interrupts at idle fell from 2,700 to 1,200 a second. The screen-off value of that run is not valid (the pointer moved and woke the screen). One of the three additions costs the power; touch fits best because the extra is only there with the screen on, but they were not tested one by one.

**Cleaned up on 1 January at 13:03:** the test kernel is removed, the speakers are locked, and Aurora's own packages are back (`speakerguardd-v2 -49`, `aurora-speaker-upgrade 0.64`). System updates are fine again. The touchscreen needs #9116 and `f137d3b35bc6` in a released kernel. The person wants to stop testing and only look at real problems.

## The speaker review

[speakerguardd#534](https://github.com/aurora-silicon/speakerguardd/pull/534) adds this model (AID50), at `ad8e4eeb`. On 1 January RyanTheTide called the loud run solid and asked for two things before merging: a sleep and wake with the speakers on, on a kernel with linux#9176, and a short check on current speakerguardd. `k116c` in `denied_boards` until an M5 Max owner tests is fine with them. The table above has both checks.

**Posted on 1 January at 12:33:** `696123a3` (`k116c` in `denied_boards`), the new description and the reply to Ryan. #534 and #535 wait for maintainers. #535 was also compared with `main` on 96,000 random shelves, see `~/code/speaker-test/volume-pop/NOTES.md`; not posted.

A restart locks the speakers. `unlock` turns them on with protection until the next restart, `undo` locks them. Apps that are already open need a restart after either one. Run `undo` or restart before a system update.

## aurora29

Checked after its restart: healthy, and the unlock works with `-49`. Sleep on it is not tested. The trackpad's finger-lift fix is installed and confirmed by the person.

## Battery

Measured on aurora27 at 80 %, not charging, screen dim: empty desktop 4.7 W, screen off 2.4 W, scrolling 10.0 W at 120 Hz and 7.4 W at 60 Hz. Scripts: `~/code/battery-test` on the MacBook. Most merged savings are only in `main`. A test kernel from `main` with them and the touchscreen is the next idea, if the person wants it.

## Before that: 16 open linux pull requests tested in one kernel, 12 results posted

`7.4.0-aurora27.batch16`: linux `main` `cbc63452c8` with 16 heads merged unchanged. No fix failed a test. The 11 results that work here, and #9090, are posted as comments on the pull requests, with the person's OK. Texts and links: `~/code/k116s-drafts/batch16` on the MacBook. If a head changes, its result counts for the old one only.

| Result | Pull requests |
|---|---|
| Works here, posted | #8666 sensors, #8643 PCIe power saving, #9166 Wi-Fi, #5704 Neural Engine messages, #9015 CPU idle, #8967 encoder, #8917 still picture, #9109 sleep message, #8654 microphones, #8001 old test files, #8098 charger details (same after a replug) |
| Nothing broke, but the fix itself was not exercised. Only #9090 is posted, as "no regression", because it still needed a second Mac. The other four already have results from other Macs | #9090 (this Mac shows no bad temperature), #7110 (#8967 replaces its case here), #9186 (needs a frame that fails in the driver), #7943 (needs a stuck GPU queue), #7363 (needs a power and frame time comparison) |

Found on the way:

- At startup, one speaker amplifier (`tas2764 3-003c`, Right Woofer 2) logged `bad TDM clock` 10 times in 0.2 s, then never again. None of the 16 touches that driver, so probably `main`. Not on aurora27 (11 boots). The speakers stay locked. Reported in [linux#9223](https://github.com/aurora-silicon/linux/issues/9223).
- `pcieport 0000:00:01.0: Unable to change power state from D3hot to D0` once, before the second of three sleeps.
- Encoder: a bit rate change can't go above twice the starting rate unless a peak is set. Reported on #8967.

**Finished on the MacBook:** the test kernel is removed and both restarts are done (30 December). It runs 7.4.0-aurora27 with that kernel's own hardware description (Stage 2) committed. No kernel errors or failed services. System updates are fine again.

## Also open: wait for reviews and a newer kernel

Back in Aurora. The startup disk test is finished: both restarts worked by themselves. Posted with the person's OK:

- [hardware-validation#379](https://github.com/aurora-silicon/hardware-validation/pull/379): all results so far. **Merged on 30 December.** New results need a new pull request.
- [linux#9157](https://github.com/aurora-silicon/linux/issues/9157): the small charger's loop
- [linux#9158](https://github.com/aurora-silicon/linux/issues/9158): H.264 keyframes without SPS and PPS. Its fix, linux#9168, is merged into `main`.
- Speakers: Aurora answered on speakerguardd#214 and the loud test was run on 31 December. See the top of this file.
- linux#9116, #9117 and #9118 are merged into `main`, but no packaged kernel has them yet. The newest is still 7.4.0-aurora27. The person is in no rush to update.
- When a newer kernel is installed: check touch, `perf stat`, `TNSz` and the built-in display's HDR on it.

## What the test kernel was for

One kernel with three fixes, from [release test-k116s-1](https://github.com/aurora-silicon/linux/releases/tag/test-k116s-1), commit `1e438e3950f1`.

| Issue | Fix | To check | Result |
|---|---|---|---|
| [linux#9105](https://github.com/aurora-silicon/linux/issues/9105) touchscreen | [#9116](https://github.com/aurora-silicon/linux/pull/9116), `c1bd48067d24` | Keyboard and trackpad first. Taps in the centre and all corners, dragging, pinching, then again after sleep | passes, also after sleep |
| [linux#9106](https://github.com/aurora-silicon/linux/issues/9106) performance counters | [#9117](https://github.com/aurora-silicon/linux/pull/9117), `84990a9a2750` | `perf stat` on CPU 0, 6 and 12, before and after sleep. `aurora-diag suite` passes `cpu.pmu` | passes, also after sleep |
| [linux#9107](https://github.com/aurora-silicon/linux/issues/9107) `TNSz` reads 1024 C | [#9118](https://github.com/aurora-silicon/linux/pull/9118), `9012413a39c7` | `TNSz` gives "No data available", other sensors normal. Suite passes `sensors.hwmon` | passes, also after sleep |

**Told to the maintainers**

- This install boots with Limine, not GRUB, so "press Esc and pick the entry" does not apply. `aurora-limine-oneshot` starts the test entry once.
- The package did not fit on the 511 MB boot partition (about 5 MB short), so it got no menu entry, and `pacman` only showed a hook error. Rebuilding its initramfs with `xz -9` made it fit.
- `tpkiwifw-k116s.bin` is not in `/lib/firmware/apple/`, where the instructions look. It is in the runtime firmware folder, `/run/aurora-firmware/vendorfw/apple/`, which the kernel searches.

## Done

- First results: merged in [hardware-validation#374](https://github.com/aurora-silicon/hardware-validation/pull/374).
- Test kernel: touchscreen, CPU counters and `TNSz` pass. See [the evidence](evidence/k116s/20261229-test-k116s-1.md). In #379.
- In #379: Neural Engine, ray tracing and mesh shaders, power modes (working); cooperative matrix, storage speed, NFC, SME (partial). See [the evidence](evidence/k116s/20261229-aurora27-compute-storage.md).
- In #379: 6 GHz Wi-Fi (partial, no such network in range), Wi-Fi 7 and Thread (not supported yet), and local processor speed. See [the evidence](evidence/k116s/20261229-aurora27-radios-cpu.md).

- In #379: video encoder with MCTF, 4K and 10-bit. See [the evidence](evidence/k116s/20261229-aurora27-encoder.md).
- In #379: HDMI, HDCP and USB drive (working), Center Stage (partial). See [the evidence](evidence/k116s/20261229-aurora27-hdmi-usb-camera.md).

## Still to test

With the person, no extra gear:

- Center Stage: why the tracking cuts in and out (`center-stage`, partial)
- Sound and adaptive sync on the external display (`display-audio`)
- More than 60 W over USB-C (`usb-pd`, partial)

Needs gear: a 4K TV, SD card, Thunderbolt device, USB keyboard at the boot menu.

Ask first: Geekbench 6, because it publishes its result.

HDR on the built-in display: no issue needed. [linux#9104](https://github.com/aurora-silicon/linux/pull/9104) already removed the block, after 7.4.0-aurora27 was built. Check the picture once a release has it. Don't force HDR on aurora27, the picture could be far too bright.

Leave alone: Secure Boot (a mistake can stop Linux from starting), boot attestation, external graphics cards (one hung a K114s).

## How the handoff works

- Branch `k116s-testing` on the fork. Pull before starting, push when stopping. Only one side works at a time.
- The MacBook session pushes before every step that takes the person away from it, with that step at the top of this file.
- The desktop session guides the person and writes what they report under "Reports". It can't see the MacBook, so it records only what the person says.
- The rules in [K116S-GUIDE.md](K116S-GUIDE.md) apply: nothing is posted to Aurora without the person's OK, no sound on the speakers, HDR stays off on the built-in display, and no personal details, because this repository is public.

## Reports

Newest first: time, what was done, what was seen.

- 29 December, 21:43, restart from macOS: Aurora started by itself, without the startup options.
- 29 December, 21:36 to 21:40, macOS 27.3.1: small USB-C charger plugged in twice on the right and twice on the left next to MagSafe. 20 V held at once every time, until it was unplugged.
- 29 December, 21:30, restart from Aurora with macOS chosen for one start: macOS started by itself, without the startup options.
- 29 December, 21:25, lid closed for about 70 seconds with a deep sleep: raw microphones silent, files intact, everything back after opening. See [the evidence](evidence/k116s/20261229-aurora27-lid-storage.md).
- 29 December, 21:22 to 21:24: wired headphones plugged in and out twice, sound follows each time.
- 29 December, 21:19 to 21:21: the MacBook's own power brick over USB-C holds on all three ports, 4 of 4 times.
- 29 December, 21:08 to 21:17: several plug-ins of the small USB-C charger, right and left. Three held within 5 seconds; the others took 33 seconds or longer, or did not hold while measured. A phone on the other left port got power at the same time.
- 29 December, 20:50 to 21:05: HDMI monitor up to 1080p at 144 Hz with two reconnects, both HDCP types, USB drive on all three ports. Center Stage tracking kept cutting in and out. The right USB-C port did not hold the charger.
- 29 December, 20:43, lid closed for 28 seconds without sleep: microphone and fingerprint reader switch off and come back, and Touch ID unlocks the lock screen. See [the evidence](evidence/k116s/20261229-aurora27-lid-touchid.md).
- 29 December, 20:37, after removing the test kernel and restarting: normal kernel started, login text normal size again.
- 29 December, 20:28, after 5 minutes asleep with the lid closed: woke up, built-in keyboard and trackpad work, touch test and all checks pass again.
- 29 December, before sleep: guided touch test passes. 9 of 9 taps (centre, corners, edges), both diagonal drags, a pinch and five fingers at once. The graphics and Neural Engine tests give the same results as on the normal kernel.
- 29 December, 20:17, after the restart: test kernel started by itself. Built-in keyboard and trackpad work. The text login was tiny: this test build has no 16x32 console font (`CONFIG_FONT_TER16x32`), so the console falls back to 8x16. The normal kernel has it.
