# K116s status

Updated: 2027-01-02 00:10 UTC

## Now
- Touchscreen power: works with two fixes, the kernel patch and a small change to Aurora's keyboard light service. Empty desktop 5.7 W with touch on, 4.2 W with touch off (1 January). Touch is back 0.7 s after turning it on. Deep sleep passes with touch on and with touch off. sithglan has an own draft for the kernel part, aurora-silicon/linux#9513, and asked for a test on this Mac: that is running now. Ours stays unposted; the keyboard light fix is still needed.
- Small 45 W charger, aurora-silicon/linux#9157: 7 of 7 plug-ins held within 5 s with #8870 and #8131 (before: 3 of 8). Reply drafted.
- GitHub works after an automatic restart and login: checked in a real restart.
- The same test kernel has the charger fixes aurora-silicon/linux#8870 and #8131, for #9157.
- aurora-silicon/linux#9494: result for the exact commit posted. aurora-silicon/linux#9223: answered, the message is still there with #7812.

## Goal: longer battery life
Whole Mac, on battery, measured on a K116s.

| What | Before | After | In normal use yet? |
|---|---|---|---|
| Video in a window | 9.3 to 9.7 W | 6.5 to 6.7 W | No, needs aurora-silicon/linux#9494 and omacom/omarchy-pkgs#6339, #6340 |
| Same, newer kernel with the touchscreen on | 10.3 to 11.1 W | 8.1 to 8.3 W | No, same |
| Empty desktop | 4.7 W (aurora27) | 4.8 to 4.9 W (aurora29) | No gain so far |
| Empty desktop on Aurora's newest code | 4.8 to 4.9 W | 5.8 to 6.1 W | Worse: touchscreen, reported as aurora-silicon/linux#9492 |

- [x] Measure where the power goes
- [x] Video layer in the kernel, aurora-silicon/linux#9494 opened
- [x] Fixes for the lock screen and the darker video, sent to Axxzy
- [ ] aurora-silicon/linux#9494 merged
- [x] Axxzy's new version tested, 9.7 W against 6.7 W
- [ ] Touchscreen power, aurora-silicon/linux#9492: patch works, also over sleep; pull requests next
- [ ] Full screen video on the layer

## Goal: speakers work without unlocking
- [x] Sound tests passed, aurora-silicon/speakerguardd#534 opened
- [x] Volume pop fixed, aurora-silicon/speakerguardd#535 opened
- [ ] Hardware result lines for the newest versions
- [ ] An owner approves #534, a maintainer renews parity.json for #535

## Goal: Steam works
- [x] Tray icon, aurora-silicon/aurora-steam-native#112 merged
- [ ] Package dependencies, aurora-silicon/alarm-aurora#1156: approved, merge conflict to push
- [ ] Valve's own ARM runtime, ValveSoftware/steam-runtime#884

## Goal: tests without much help
- [x] Hands-off setup installed, test kernel installed through it
- [x] First automatic restart, about 25 seconds
- [ ] Saved logins stay locked after an automatic login

## Other
- aurora-silicon/linux#9157, small charger: waiting for aurora-silicon/linux#8131
- aurora-silicon/linux#9223, amplifier message: a reply is due
- librepods-org/librepods#922, AirPods sound: no answer yet
