# K116s handoff

Working notes passed between the MacBook and the desktop. **Not for Aurora: leave this file and `K116S-GUIDE.md` out of every pull request.**

Updated 29 December 2026, evening, from the MacBook.

## Now: restart into the test kernel

The MacBook is ready and has not been restarted yet. The person does this while talking to the session on the desktop.

1. Save open work. Plug in the charger, and a USB keyboard if there is one.
2. Restart normally. The Mac starts the test kernel once, by itself. There is no menu to catch.
3. At the login, try the **built-in keyboard and trackpad** before anything else.
4. Run `uname -r`. It should say `7.4.0-aurora-ci`.
5. Open Claude Code on the MacBook again. It runs the checks below.

**If something goes wrong**

| What happens | What to do |
|---|---|
| Doesn't start, or the screen stays black | Hold the power button until it turns off, then turn it on. It should start the normal kernel |
| Built-in keyboard and trackpad are frozen | Use a USB keyboard, or SSH if it is set up. Run the undo step below, then restart |
| `uname -r` says `7.4.0-aurora27` | It started the normal kernel. Don't try again yet, tell the MacBook session |
| Restarts by itself after about 12 minutes | The boot loader's safety timer: it did not accept the test version. Not a crash |

**Undo** (then restart):

```sh
sudo pacman -R linux-aurora-test-k116s
sudo update-aura
```

After one good test start, the normal kernel also uses the test hardware description until this undo is done.

## What the test kernel is for

One kernel with three fixes, from [release test-k116s-1](https://github.com/aurora-silicon/linux/releases/tag/test-k116s-1), commit `1e438e3950f1`.

| Issue | Fix | To check | Result |
|---|---|---|---|
| [linux#9105](https://github.com/aurora-silicon/linux/issues/9105) touchscreen | [#9116](https://github.com/aurora-silicon/linux/pull/9116), `c1bd48067d24` | Keyboard and trackpad first. Taps in the centre and all corners, dragging, pinching, then again after sleep | not tested |
| [linux#9106](https://github.com/aurora-silicon/linux/issues/9106) performance counters | [#9117](https://github.com/aurora-silicon/linux/pull/9117), `84990a9a2750` | `perf stat` on CPU 0, 6 and 12, before and after sleep. `aurora-diag suite` passes `cpu.pmu` | not tested |
| [linux#9107](https://github.com/aurora-silicon/linux/issues/9107) `TNSz` reads 1024 C | [#9118](https://github.com/aurora-silicon/linux/pull/9118), `9012413a39c7` | `TNSz` gives "No data available", other sensors normal. Suite passes `sensors.hwmon` | not tested |

The pull requests wait for a line with their commit, the Mac and the result.

**To tell the maintainers**

- This install boots with Limine, not GRUB, so "press Esc and pick the entry" does not apply. `aurora-limine-oneshot` starts the test entry once.
- The package did not fit on the 511 MB boot partition (about 5 MB short), so it got no menu entry, and `pacman` only showed a hook error. Rebuilding its initramfs with `xz -9` made it fit.
- `tpkiwifw-k116s.bin` is not in `/lib/firmware/apple/`, where the instructions look. It is in the runtime firmware folder, `/run/aurora-firmware/vendorfw/apple/`, which the kernel searches.

## Done

- First results: merged in [hardware-validation#374](https://github.com/aurora-silicon/hardware-validation/pull/374).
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

- (none yet)
