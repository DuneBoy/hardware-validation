# K116s handoff

Working notes passed between the MacBook and the desktop. **Not for Aurora: leave this file and `K116S-GUIDE.md` out of every pull request.**

Updated 30 December 2026, 1:00, from the MacBook.

## Now: restart, then test the encoder fix

A fix for [linux#9158](https://github.com/aurora-silicon/linux/issues/9158) is written and built, but not tried on the encoder yet. Everything is on the MacBook only, in `~/code/ave-test` (built driver, scripts, `encoder-fix.patch`) and `~/code/aurora-linux` (branch `ave-h264-sps`). Nothing is posted.

1. Restart normally into Aurora. The encoder driver can only be swapped before the encoder is first used, so no video recording or encoding before step 2.
2. The person runs `sudo ~/code/ave-test/load.sh`. It must end with `OK`. Nothing is installed; the original driver returns on the next restart.
3. `~/code/ave-test/test.sh` as the normal user. It must end with `ALL PASS`.
4. A pull request needs the person's OK, a fork of `linux`, their own `Signed-off-by`, `**Tested:**` and `**Risk:**` lines, and no AI credits anywhere.

## Also open: wait for reviews and a newer kernel

Back in Aurora. The startup disk test is finished: both restarts worked by themselves. Posted with the person's OK:

- [hardware-validation#379](https://github.com/aurora-silicon/hardware-validation/pull/379): all results so far, from the branch `k116s-results-2` (no `TEMP` commits). New results go on this branch first, then into a new pull request or that one while it is open.
- [linux#9157](https://github.com/aurora-silicon/linux/issues/9157): the small charger's loop
- [linux#9158](https://github.com/aurora-silicon/linux/issues/9158): H.264 keyframes without SPS and PPS
- [Question on speakerguardd#214](https://github.com/aurora-silicon/speakerguardd/issues/214#issuecomment-8208413768): is a K116s cleared for the loud speaker test, how to get past the mute for it, and when to stop. **Leave the mute alone until Aurora answers and the person agrees to the risk to their speakers.** Then silent checks first, a quiet left/right test, and the loud run in the daytime.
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
