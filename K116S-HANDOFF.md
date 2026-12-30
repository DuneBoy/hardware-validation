# K116s handoff

Working notes passed between the MacBook and the desktop. **Not for Aurora: leave this file and `K116S-GUIDE.md` out of every pull request.**

Updated 29 December 2026, evening, from the MacBook.

## Now: macOS and back

The person is at the MacBook and follows these steps with the desktop session. It can't see the MacBook, so go one step at a time, ask what is on the screen, and write the answers under "Reports".

**What it tests:** the startup disk (`nvram`), and whether the small USB-C charger also cuts in and out in macOS (`usb-pd`).

**How it is set up:** `aurora-bless --next --set-boot-macos` picks macOS for one start only. Aurora stays the normal choice, so the restart after that should come back by itself. The script keeps a copy of the startup settings on the MacBook and stops if anything looks wrong.

1. Save open work. Connect MagSafe or the power brick.
2. On the MacBook, in the terminal tab "Restart into macOS": use the finger or the password. Check that it says `after: normal:` with Aurora and `after: next:` with macOS (usually "Macintosh HD"). Press Enter. The Mac restarts.
3. **Hands off the keyboard and power button.** Report: did macOS start by itself?
4. Log in. **Don't install macOS updates**, also if a window offers them.
5. Unplug MagSafe and the brick, so that no charger is connected. Open Terminal (Command + Space, type `Terminal`, press Return) and paste:

   ```
   for i in {1..480}; do echo "$(date +%T) $(pmset -g batt | head -1)"; sleep 0.5; done | uniq -f1
   ```

   It prints a line only when the power source changes, and stops after about 4 minutes.
6. Plug the **small charger** in and leave it for 45 seconds, then unplug it for 5 seconds. Do this four times: right, right, left, left.
   - Good: one "AC Power" line per plug-in and one "Battery Power" line per unplug, 8 changes in all.
   - The same fault as in Aurora: the lines keep switching while nobody touches the plug.
   - Report the number of changes, or read the lines out.
7. Reconnect MagSafe or the brick. Choose Apple menu > Restart. Hands off again.
8. Report: did Aurora start by itself, without the startup options?
9. Log in to Aurora, open Claude, and say "I'm back". The desktop session pushes its reports first; the MacBook session pulls.

**If something goes wrong**

- macOS starts again in step 8: hold the power button until startup options appear, pick Aurora, press Return. Report it; it is a useful result.
- A black screen for more than two minutes: hold the power button until the Mac turns off, then hold it again until startup options appear, and pick Aurora.
- "macOS needs to be reinstalled": don't reinstall. See [the guide](K116S-GUIDE.md).

Everything else that this evening's gear allows is done. No SD card. Sound over HDMI needs another display, because the LG has no speakers or headphone jack.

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
