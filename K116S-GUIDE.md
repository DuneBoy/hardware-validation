# Testing Aurora on the 16-inch M5 Pro (`k116s`)

Temporary working notes for installing Aurora Linux on a `k116s` Mac, testing it, and adding the results to this board. **Delete this file before opening a pull request to `aurora-silicon/hardware-validation`.**

Written 29 December 2026. Release notes and versions may have changed since.

## Where things stand

- The Mac is a MacBook Pro 16-inch M5 Pro with the OLED touchscreen: `Mac17,12`, board `k116s`, 18 CPU and 20 GPU cores. It runs macOS 27.3.1.
- The board shows 0 of 80 features tested for it. The near-identical 14-inch (`k114s`) has 65 working, 9 partial, 2 broken and 4 untested.
- The installer treats this model as experimental. Its notes say nobody on the Aurora team has one, and that the display and touchscreen may not fully work.
- Developers have run Linux on this model with custom builds ([discussion](https://github.com/aurora-silicon/linux/discussions/142)). Nobody has recorded a normal install.
- Plan: Arch Linux ARM, minimal, next to macOS. Hyprland comes later, after testing.

## 1. Install

1. Copy anything you can't lose off the Mac. The installer resizes the disk.
2. Plug in the charger and leave it in.
3. Open [Aurora Installer 0.2.0 Beta 4.1](https://github.com/aurora-silicon/aurora-installer/releases/tag/v0.2.0-beta.4.1). Don't use the builds named "test-installer".
4. Pick **Arch Linux ARM**, **Minimal**. If the app doesn't offer this Mac, stop.
5. Choose the space for Linux. Pick a size that will last, because growing it later is awkward.
6. Read the plan before approving it. It should keep macOS and only make it smaller. If it says anything else, stop.
7. Follow the steps in Recovery until the app's instructions are finished.

### If something looks wrong

- **"macOS needs to be reinstalled":** don't reinstall. The power button was pressed too briefly. Hold it until the Mac turns off, then hold it again until startup options appear, and pick Aurora.
- **Linux doesn't start, or the screen stays black:** hold the power button until the Mac turns off, then hold it again until startup options appear, and pick macOS.
- **macOS doesn't start either:** in startup options, choose Options to open Recovery, which can reinstall macOS over the internet.
- **An error in the installer:** take a photo of the whole message before closing it. The project asks for exactly that.

## 2. First start in Linux

Connect to Wi-Fi, then update and restart:

```sh
sudo pacman -Syu
sudo reboot
```

Install the test tool, note the versions, and run the automatic tests:

```sh
sudo pacman -S aurora-diag
aurora-diag status
sudo aurora-diag suite -o ~/aurora-results
```

- Every result needs the exact kernel and Aura (boot loader) versions. `aurora-diag status` shows both.
- The suite writes `k116s-suite.json` and `k116s-suite.txt` with personal details removed. Read them before sharing anyway.
- The suite often says "partial" when it only saw that a part is detected. Someone has to use the feature before it counts as working.

## 3. Test by hand

Do this **before** setting up Hyprland, changing boot options or installing another kernel. The board wants results from the default install. Not everything needs testing: a few honest results are better than many guesses.

Be careful with these:

- **Speakers:** only partly working on the 14-inch. Check that `aurora-diag` shows speaker protection running, then start at low volume.
- **Sleep:** save your work first.
- **External GPU:** don't unplug it while Linux is running. That hung the 14-inch.

The full list is at the end of this file.

## 4. Record the results

| Result | State | Needs |
|---|---|---|
| Tested and works | `working` | A link to evidence |
| Works with a known gap | `partial` | A link to evidence, and a note on the gap |
| Tested and fails | `broken` | A link to a GitHub issue |
| Not tested | leave it alone | |

```sh
pip install pyyaml      # or: sudo pacman -S python-yaml
tools/hv set k116s wifi working --evidence URL --kernel KERNEL --aura AURA --by GITHUB_NAME --note "What was tested"
tools/hv show k116s
tools/hv check
python3 tools/public_check.py
```

"Stale" is never set by hand. The board adds it when a result came from other versions than its current target.

The evidence is one Markdown file, such as `evidence/k116s/YYYYMMDD-arch-minimal.md`: the versions at the top, then what was done and seen for each feature. Files already in `evidence/j414s/` are good examples.

## 5. Open the pull request

1. Delete this file, and make sure it isn't in the branch's history (see below).
2. Commit only `status/k116s.yml`, the evidence file, and `ledger/` lines if there are any. CI makes `README.md`, `Boards/`, `Series/` and `data/`, so never commit those by hand.
3. Run both checks above again.
4. Open the pull request from this fork to `aurora-silicon/hardware-validation`, branch `main`.

## For the agent helping with this

- Help one step at a time. The person may be on a phone, with the Mac restarting next to them, so keep answers short and ask what's on the screen.
- You can't see the Mac. Don't assume a step worked until they say so.
- Check the [installer release notes](https://github.com/aurora-silicon/aurora-installer/releases) for newer known issues before the install.
- Record only what the person tested and told you, or what the suite's output shows. Never fill in a result from the 14-inch column: it's only what to expect.
- Never add serial numbers, real names, email addresses, network names or addresses, or paths from a home folder. This repository is public.
- Ask before pushing, opening an issue or a pull request, or posting a comment.
- Work on the branch `k116s-results`. This guide is its own commit, titled `TEMP: k116s guide, drop before PR`. Before the pull request, drop that commit with a rebase onto `upstream/main` so neither the file nor the commit reaches Aurora.

## Handoff to Claude Code on the Mac (29 December 2026)

You are running on the `k116s` itself. The session on the other computer did sections 1 and 2 and most of the tests that need no desktop. Read this whole file, then `evidence/k116s/20261229-arch-minimal.md`: it is the draft with every result so far. "You can't see the Mac" above no longer applies: run the commands yourself, but ask the person about anything seen, heard or felt.

**State**
- Arch Linux ARM Minimal, kernel `7.4.0-aurora27`, Aura Stage 2 `1.0.0b23.2-2-gf9939cd4`. Check both again before recording; an update changes them, and results belong to the versions they were tested on.
- Hyprland was installed after the default-install tests. Keep desktop results in the Hyprland section.
- `status/k116s.yml` has not been updated. Nothing was posted to Aurora.

**Rules that caught us out**
- Speakers: `aurora-speaker-upgrade --check` refused, because no protected playback test is on record for AID50. Don't run it without `--check`, don't unmute the speakers, and don't play to ALSA card `AppleK116` directly. Play only to the headphones or a USB or monitor output, at 10% first.
- HDR on the built-in display: leave it off. It can turn the picture white.
- Don't restart many times in a row, and never reinstall macOS if a screen says so.
- Don't change boot options, the kernel or the device tree without asking.

**Known causes**
- `perf-pmu` and the touchscreen are switched off for this board in `t6050-k116s.dts`.
- `sme` is hidden by default on this type of chip (linux#6008).
- `smc`: sensor `TNSz` reads 1024 C. The other readings are normal.

**Still to do**
1. Hyprland version, `hyprctl monitors`, notch area, two-finger click, Force Touch, brightness keys.
2. Refresh rates and adaptive sync on the built-in screen, then the 2560x1440 USB-C monitor.
3. Camera, privacy light, Center Stage (needs `aurora-camera-denoise-framing`), Touch ID, Bluetooth, NFC.
4. Video decode and encode, AV1, JPEG, ProRes, scaler, Neural Engine, with real jobs. GPU load, ray tracing and mesh shaders, CPU speeds and fans under load.
5. Light and motion sensors, power modes, charge limit, MagSafe light turning green, USB-C charging, sound after sleep, switching the startup disk to macOS and back.
6. Geekbench 6, on the charger after 2 idle minutes. It uploads its result publicly, so ask first.
7. No gear for now: SD card, USB drive, HDMI cable, Thunderbolt devices.
8. Then draft the issues for the speakers, touchscreen, `perf-pmu` and `TNSz`, fill in `status/k116s.yml` with `tools/hv`, and show both before posting or pushing.

## All 80 tests

"Tool" means `aurora-diag suite` covers it. "Tool + you" means it also needs trying by hand.

### First start

| Feature | How to test | Checked by | 14-inch M5 Pro | Board id |
|---|---|---|---|---|
| Starts to the desktop or login | Restart normally, without changing boot options. Does it reach the login? | Tool + you | Working | `boot` |
| Running on 27.2 firmware | Read the firmware version in aurora-diag status. | Tool | Working | `stub-272` |
| Built-in display and brightness | Is the picture clean? Do the brightness keys work from lowest to highest? | Tool + you | Working | `display` |
| Wi-Fi | Connect, then download something large. | Tool + you | Working | `wifi` |
| Keyboard, trackpad, Force Touch | Type, scroll, two-finger click, press firmly. | Tool + you | Working | `input` |
| Built-in keyboard in the boot menu | At the GRUB menu, do the arrow keys and Enter work? | You | Partly works | `boot-kbd-internal` |
| Restart and power off | Restart once and shut down once. Does each finish cleanly? | Tool + you | Working | `reboot` |
| Switch back to macOS and Recovery | Choose macOS as the startup disk from Linux, restart, then come back. | Tool + you | Working | `nvram` |

### Diagnostic tool

| Feature | How to test | Checked by | 14-inch M5 Pro | Board id |
|---|---|---|---|---|
| GPU | Use the tool's result, then run a 3D app for a few minutes. | Tool + you | Working | `gpu` |
| Internal storage | Use the tool's result, plus a large file copy. | Tool + you | Working | `nvme` |
| CPU speeds | Use the tool's result. Every core group should reach its top speed. | Tool | Working | `cpufreq` |
| CPU idle states | Use the tool's result. | Tool | Working | `cpuidle` |
| CPU performance counters | Use the tool's result. | Tool | Working | `perf-pmu` |
| Matrix unit (SME) | Use the tool's result. | Tool | Working | `sme` |
| Memory tagging | Use the tool's result. | Tool | Working | `mte` |
| CPU details | Use the tool's result, plus the output of lscpu. | Tool | Working | `cpu-info` |
| Temperatures, fans and sensors | Use the tool's result. Do the fans speed up under load? | Tool + you | Working | `smc` |
| Secure Enclave | Use the tool's result. | Tool | Working | `sep` |
| Hardware encryption engine | Use the tool's result. | Tool | Working | `crypto-aes` |
| NFC | Use the tool's result. | Tool | Working | `nfc` |
| Neural Engine | The tool only checks that it's detected. Working needs a real job run on it. | Tool + you | Working | `ane` |
| Video playback (H.264, HEVC, VP9) | The tool only checks that it's detected. Play one video of each type with hardware decoding on. | Tool + you | Working | `video` |
| AV1 video playback | Play an AV1 video with hardware decoding on. | Tool + you | Working | `av1` |
| Video encoding | Convert a short clip to H.264 and HEVC with the hardware encoder. | Tool + you | Working | `video-enc` |
| JPEG engine | Needs a real encode and decode for Working. | Tool + you | Working | `jpeg` |
| ProRes engine | Needs a real encode and decode for Working. | Tool + you | Working | `prores` |
| Hardware scaler | Needs a real conversion for Working. | Tool + you | Working | `scaler` |

### By hand

| Feature | How to test | Checked by | 14-inch M5 Pro | Board id |
|---|---|---|---|---|
| Bluetooth | Pair headphones or a mouse and use it for a few minutes. | Tool + you | Working | `bluetooth` |
| Speakers | First check that aurora-diag shows speaker protection running. Then start at low volume. | Tool + you | Partly works | `speakers` |
| Headphone jack | Plug in. Does sound switch over, with left and right correct? Does it switch back? | Tool + you | Working | `headphones` |
| Microphones | Record your voice and play it back on headphones. | Tool + you | Working | `mics` |
| Microphone cuts off when lid closes | Record with sleep turned off, close and open the lid. It should go silent, then recover. | You | Working | `mic-lid-disconnect` |
| Camera | Open a camera app. Is the picture right? | Tool + you | Working | `camera` |
| Center Stage camera | Does the framing follow you? Try the full-resolution modes. | Tool + you | Working | `center-stage` |
| Camera privacy light | Does the indicator show while the camera is on? | You | Working | `cam-privacy-led` |
| Touch ID | Add a fingerprint, then use it to unlock and for sudo. | Tool + you | Working | `touchid-internal` |
| Touch ID off with lid closed | With an external display, close the lid. Touch ID should turn off, then return on opening. | You | Working | `touchid-lid-disable` |
| Touchscreen | Tap, drag and pinch across the whole screen. | Tool + you | Working | `touchscreen` |
| Keyboard backlight | Change it from off to brightest. | Tool + you | Working | `kbd-backlight` |
| Light, lid and motion sensors | Cover the light sensor, tilt the Mac, move the lid. Do the readings change? | Tool + you | Working | `sensors-aop` |

### Sleep and power

| Feature | How to test | Checked by | 14-inch M5 Pro | Board id |
|---|---|---|---|---|
| Sleep and wake | Save your work. Run: sudo aurora-diag suite sleep --sleep. Check Wi-Fi and sound after waking. | Tool + you | Working | `s2idle` |
| Deep sleep and wake | Save your work. Run: sudo aurora-diag suite sleep --sleep --sleep-mode deep. Then try closing the lid. | Tool + you | Working | `deep-sleep` |
| Battery and charging | Unplug and plug in. Is the percentage right? Does a charge limit hold? | Tool + you | Working | `battery` |
| MagSafe and its light | Amber while charging, green when full? | Tool + you | Working | `magsafe` |
| USB-C charging | Charge from each USB-C port. Then charge a phone from the Mac. | Tool + you | Working | `usb-pd` |
| Power modes | Switch between low power, balanced and performance. | Tool + you | Working | `power-profiles` |

### Screen and speed

| Feature | How to test | Checked by | 14-inch M5 Pro | Board id |
|---|---|---|---|---|
| Refresh rates | Switch between 120, 60 and the other rates. No black screen or crash? | You | Working | `refresh` |
| Variable refresh rate | Turn on adaptive sync and scroll or play a game. Any flicker? | You | Working | `vrr` |
| HDR | Turn HDR on and play an HDR video. Do highlights look brighter? | You | Working | `hdr` |
| Notch area | Does the desktop stay clear of the camera area, with full-screen apps still usable? | You | Working | `notch` |
| Ray tracing and mesh shading | Run a Vulkan ray query test and a mesh shader test. | You | Working | `gpu-rt-mesh` |
| GPU neural accelerators | Needs a compute test that uses them. Skip it if you're not sure. | You | Working | `gpu-neural` |
| Geekbench 6 CPU | Plug in, wait 2 minutes idle, then run geekbench6. Put the result link in Link and the scores in What you saw. | You | Working | `bench-cpu` |
| Geekbench 6 GPU | Run geekbench6 --gpu Vulkan, then --gpu OpenCL if it's available. Save both links. | You | Working | `bench-gpu` |

### Needs extra gear

| Feature | How to test | Checked by | 14-inch M5 Pro | Board id |
|---|---|---|---|---|
| USB-C devices | Try a fast USB drive in each port, both ways up. | Tool + you | Working | `usb` |
| SD card reader | Copy files to and from an SD card. | Tool + you | Working | `sdcard` |
| External display | Connect a monitor over USB-C or HDMI. | Tool + you | Working | `ext-display` |
| HDMI port | Connect, change resolution, unplug and plug back in. | You | Working | `hdmi-out` |
| Three external displays | Needs 3 monitors connected at once. | You | Working | `ext-display-max` |
| HDMI at 8K 60 or 4K 240 | Needs an HDMI 2.1 screen and cable. | You | Working | `hdmi-hfr` |
| Sound over HDMI or DisplayPort | Play sound through a monitor or TV. | You | Working | `display-audio` |
| HDMI remote control (CEC) | Needs a TV that supports CEC. | You | Working | `hdmi-cec` |
| Copy protection on external displays | Needs an HDCP 2.2 screen and test tools. Fine to skip. | You | Partly works | `hdcp` |
| High-impedance headphones | Needs headphones of 150 ohms or more. | You | Not tested | `headphones-hiz` |
| Wi-Fi on the 6 GHz band | Needs a Wi-Fi 6E or 7 router. | You | Working | `wifi-6ghz` |
| Wi-Fi 7 | Needs a Wi-Fi 7 router. It failed on the 14-inch. | You | Broken | `wifi7` |
| Touch ID on a Magic Keyboard | Needs a Magic Keyboard with Touch ID. | Tool + you | Not tested | `touchid-external` |
| USB keyboard in the boot menu | Plug in a USB keyboard and use it at the GRUB menu. | You | Not tested | `boot-kbd-usb` |
| Thunderbolt docks and drives | Needs a Thunderbolt dock or drive. | You | Working | `usb4-pcie` |
| Displays through a Thunderbolt dock | Needs a dock with a monitor attached. | You | Partly works | `tb-display-tunnel` |
| Thunderbolt 5 speeds | Needs a Thunderbolt 5 device. | You | Partly works | `tb5` |
| Mac-to-Mac Thunderbolt networking | Needs a second Mac and a Thunderbolt cable. | You | Not tested | `tb-p2p` |
| External GPU | Needs an eGPU. Don't unplug it while running: that hung the 14-inch. | You | Partly works | `egpu` |
| Wake over the network | Needs a second computer to send the wake signal. | You | Partly works | `wake-on-lan` |

### Needs GNOME or KDE

| Feature | How to test | Checked by | 14-inch M5 Pro | Board id |
|---|---|---|---|---|
| On-screen camera and mic indicator | GNOME only. | You | Working | `capture-privacy-overlay` |
| Device Security page | GNOME only: Settings, then Privacy & Security. | Tool + you | Working | `device-security` |
| Smooth desktop and pointer | GNOME or KDE on Wayland. | You | Partly works | `desktop-smooth` |

### Fine to skip

| Feature | How to test | Checked by | 14-inch M5 Pro | Board id |
|---|---|---|---|---|
| Secure boot | Needs tests with tampered boot files, which could stop Linux starting. | Tool + you | Working | `secure-boot` |
| Remote boot attestation | Needs a special verification setup. | Tool + you | Partly works | `boot-attestation` |
| Thread radio | No driver found it on the 14-inch. | You | Broken | `thread` |
