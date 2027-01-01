# K116s handoff

Working notes passed between the MacBook and the desktop. **Not for Aurora: leave this file and `K116S-GUIDE.md` out of every pull request.**

Updated 31 December 2026, before a restart, from the MacBook.

## Now: one clean loud speaker run, then answer the review

[speakerguardd#534](https://github.com/aurora-silicon/speakerguardd/pull/534) adds this model (AID50) to Aurora's approved speaker list. It is open at `b84caff3`, with all checks green. The [first results](https://github.com/aurora-silicon/speakerguardd/issues/214#issuecomment-8262531628) are posted on speakerguardd#214.

DjDeveloperr's review has no objection to the change. It wants cleaner proof:

| Point | Plan |
|---|---|
| The microphone levels came from a separate run, and the Mac was moved | One full 7 minute run with the microphone, Mac left still on a desk |
| The run ended at 419 of 420 s. Dropouts per speaker path and the idle release are missing | The script now finishes the run and records both |
| Tested on `2be6c183`, before #507 | speakerguardd#518 was merged on a run with the same package |
| Sleep, speakerguardd#533 | Probably a kernel bug, linux#8908. Its fix, linux#9176, is on `main` but not in 7.4.0-aurora29 |
| M5 Max model (K116c) | Can't be tested here. Aurora has to decide |

**Next step, on the MacBook only:** charger in, no call, nothing playing, then `sudo ~/code/speaker-test/speakertest.py loud`. An attempt on 31 December at 19:02 was stopped by hand after 16 seconds, with no fault. Then update the row in `gate.json` and the pull request text, and draft the answer to the review. Show both to the person before posting.

**The speakers are locked now, and a restart keeps them locked.** `sudo ~/code/speaker-test/speakertest.py unlock` turns them on with protection until the next restart, and `undo` locks them. Apps that are already open need a restart after either one. Run `undo` or restart before a system update.

The script, its results and the branch `gate/aid50-k116s` are in `~/code/speaker-test` on the MacBook. The branch is also on the speakerguardd fork.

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
