# K116s handoff

Working notes passed between the MacBook and the desktop. **Not for Aurora: leave this file and `K116S-GUIDE.md` out of every pull request.**

Updated 29 December 2026, evening, from the MacBook.

## Now: restart into the normal kernel

The results are posted on [linux#9116](https://github.com/aurora-silicon/linux/pull/9116#issuecomment-8206189679), [#9117](https://github.com/aurora-silicon/linux/pull/9117#issuecomment-8206189955), [#9118](https://github.com/aurora-silicon/linux/pull/9118#issuecomment-8206190230) and, with install notes, [#9105](https://github.com/aurora-silicon/linux/issues/9105#issuecomment-8206190486).

The test kernel is removed, and the boot loader from before the test is ready to be tried on the next start.

1. Restart the MacBook normally and log in.
2. `uname -r` should say `7.4.0-aurora27`, and the login text should be normal size again. The touchscreen stops working until Aurora ships the fix; that is expected.
3. Open Claude Code on the MacBook again. It checks that the restored boot loader was kept.

If the Mac does not start, hold the power button until it turns off, then turn it on.

**After the restart, the MacBook session:** repeats the checks below on the normal kernel and records them, then runs a local processor speed test.

- 6 GHz Wi-Fi: 59 channels enabled for passive scanning, but no 6 GHz network in range (11 networks on 2.4 GHz, 14 on 5 GHz), so no connection test.
- Wi-Fi 7: the driver offers no EHT or 320 MHz.
- Thread: no radio interface appears.
- Secure Boot is off and there is no TPM device. The device security check needs the `fwupd` package.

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

## Still to test

With the person, no extra gear:

- Microphone cuts off when the lid closes (`mic-lid-disconnect`)
- Unlocking the screen with Touch ID (`touchid-internal`)
- Center Stage; needs the package `aurora-camera-denoise-framing` (`center-stage`)
- Choosing macOS as the startup disk and coming back (`nvram`)
- Fingerprint reader off with the lid closed, with the external display (`touchid-lid-disable`)
- Sound and adaptive sync on the external display (`display-audio`)
- Charging on the right USB-C port, and powering a phone (`usb-pd`)

Needs gear: HDMI cable, SD card, USB drive, Thunderbolt device, USB keyboard at the boot menu.

Ask first: Geekbench 6, because it publishes its result.

Needs a new issue: the kernel does not offer HDR on the built-in display ("not checked on this Mac and firmware yet").

## How the handoff works

- Branch `k116s-testing` on the fork. Pull before starting, push when stopping. Only one side works at a time.
- The MacBook session pushes before every step that takes the person away from it, with that step at the top of this file.
- The desktop session guides the person and writes what they report under "Reports". It can't see the MacBook, so it records only what the person says.
- The rules in [K116S-GUIDE.md](K116S-GUIDE.md) apply: nothing is posted to Aurora without the person's OK, no sound on the speakers, HDR stays off on the built-in display, and no personal details, because this repository is public.

## Reports

Newest first: time, what was done, what was seen.

- 29 December, 20:28, after 5 minutes asleep with the lid closed: woke up, built-in keyboard and trackpad work, touch test and all checks pass again.
- 29 December, before sleep: guided touch test passes. 9 of 9 taps (centre, corners, edges), both diagonal drags, a pinch and five fingers at once. The graphics and Neural Engine tests give the same results as on the normal kernel.
- 29 December, 20:17, after the restart: test kernel started by itself. Built-in keyboard and trackpad work. The text login was tiny: this test build has no 16x32 console font (`CONFIG_FONT_TER16x32`), so the console falls back to 8x16. The normal kernel has it.
