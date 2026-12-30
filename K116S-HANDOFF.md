# K116s handoff

Working notes passed between the MacBook and the desktop. **Not for Aurora: leave this file and `K116S-GUIDE.md` out of every pull request.**

Updated 29 December 2026, evening, from the MacBook.

## Now: tests with the person at the MacBook

The normal kernel (`7.4.0-aurora27`) and its boot loader are back, and the login text is normal size. No restart is pending. The three pull requests have their hardware results and wait for the maintainers.

Done in this round: lid, microphone, Touch ID, HDMI, HDCP, the USB drive and Center Stage.

**USB-C charging is measured.** The MacBook's own power brick holds 20 V within 5 seconds on all three ports, 4 of 4 times. The small 45 W charger often loses 20 V and tries again for up to 80 seconds. See [the evidence](evidence/k116s/20261229-aurora27-usb-c-charging.md). Later, in macOS: plug the small charger in four times and see whether charging also cuts in and out there. If it doesn't, it is worth a report to Aurora (ask the person before posting).

Powering a phone: the Mac was the power source for all 30 seconds. The phone showed that it was charging.

Wired headphones: done, sound moves to the jack and back.

**Now running: one lid close** (raw microphone silence, then deep sleep with a file check). The person closes the lid, waits about a minute, opens it and logs in. The MacBook session records the result when it is back. If it isn't back, the numbers are in the output of `lid_all.py` on the MacBook.

Next: an SD card if there is one, then macOS and back, which needs the desktop. TRIM requests reach the drive, but only 22 MB so far, so TRIM isn't settled. The LG monitor has no speakers or headphone jack, so sound over HDMI needs another display.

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
- Test kernel: touchscreen, CPU counters and `TNSz` pass. See [the evidence](evidence/k116s/20261229-test-k116s-1.md). Not in a pull request yet.
- On this branch, not in a pull request yet: Neural Engine, ray tracing and mesh shaders, power modes (working); cooperative matrix, storage speed, NFC, SME (partial). See [the evidence](evidence/k116s/20261229-aurora27-compute-storage.md).
- On this branch: 6 GHz Wi-Fi (partial, no such network in range), Wi-Fi 7 and Thread (not supported yet), and local processor speed. See [the evidence](evidence/k116s/20261229-aurora27-radios-cpu.md).

- On this branch: video encoder with MCTF, 4K and 10-bit. See [the evidence](evidence/k116s/20261229-aurora27-encoder.md).
- On this branch: HDMI, HDCP and USB drive (working), Center Stage (partial). See [the evidence](evidence/k116s/20261229-aurora27-hdmi-usb-camera.md).

## Still to test

With the person, no extra gear:

- Raw microphone silence with the lid closed, at the next lid close (`mic-lid-disconnect`)
- Center Stage: why the tracking cuts in and out (`center-stage`, partial)
- Choosing macOS as the startup disk and coming back (`nvram`)
- Sound and adaptive sync on the external display (`display-audio`)
- The small USB-C charger in macOS, and more than 60 W over USB-C (`usb-pd`, partial)

Needs gear: a 4K TV, SD card, Thunderbolt device, USB keyboard at the boot menu.

Ask first: Geekbench 6, because it publishes its result.

HDR on the built-in display: no issue needed. [linux#9104](https://github.com/aurora-silicon/linux/pull/9104) already removed the block, after 7.4.0-aurora27 was built. Check the picture once a release has it. Don't force HDR on aurora27, the picture could be far too bright.

Leave alone: Secure Boot (a mistake can stop Linux from starting), boot attestation, external graphics cards (one hung a K114s).

Ready to file, needs the person's OK: H.264 constant-quality encoding leaves SPS and PPS out of some keyframes on noisy video. See [the evidence](evidence/k116s/20261229-aurora27-encoder.md).

## How the handoff works

- Branch `k116s-testing` on the fork. Pull before starting, push when stopping. Only one side works at a time.
- The MacBook session pushes before every step that takes the person away from it, with that step at the top of this file.
- The desktop session guides the person and writes what they report under "Reports". It can't see the MacBook, so it records only what the person says.
- The rules in [K116S-GUIDE.md](K116S-GUIDE.md) apply: nothing is posted to Aurora without the person's OK, no sound on the speakers, HDR stays off on the built-in display, and no personal details, because this repository is public.

## Reports

Newest first: time, what was done, what was seen.

- 29 December, 21:22 to 21:24: wired headphones plugged in and out twice, sound follows each time.
- 29 December, 21:19 to 21:21: the MacBook's own power brick over USB-C holds on all three ports, 4 of 4 times.
- 29 December, 21:08 to 21:17: several plug-ins of the small USB-C charger, right and left. Three held within 5 seconds; the others took 33 seconds or longer, or did not hold while measured. A phone on the other left port got power at the same time.
- 29 December, 20:50 to 21:05: HDMI monitor up to 1080p at 144 Hz with two reconnects, both HDCP types, USB drive on all three ports. Center Stage tracking kept cutting in and out. The right USB-C port did not hold the charger.
- 29 December, 20:43, lid closed for 28 seconds without sleep: microphone and fingerprint reader switch off and come back, and Touch ID unlocks the lock screen. See [the evidence](evidence/k116s/20261229-aurora27-lid-touchid.md).
- 29 December, 20:37, after removing the test kernel and restarting: normal kernel started, login text normal size again.
- 29 December, 20:28, after 5 minutes asleep with the lid closed: woke up, built-in keyboard and trackpad work, touch test and all checks pass again.
- 29 December, before sleep: guided touch test passes. 9 of 9 taps (centre, corners, edges), both diagonal drags, a pinch and five fingers at once. The graphics and Neural Engine tests give the same results as on the normal kernel.
- 29 December, 20:17, after the restart: test kernel started by itself. Built-in keyboard and trackpad work. The text login was tiny: this test build has no 16x32 console font (`CONFIG_FONT_TER16x32`), so the console falls back to 8x16. The normal kernel has it.
