# K116s status

Updated: 2027-01-02 00:00 UTC

## Now
- Axxzy's new version of the video layer passes: lock screen, brightness and logout crash are fixed. One leftover: colors outside the normal range get brighter on the layer.
- Back on the normal kernel, test kernel removed.
- Next: report the result on omacom/omarchy-pkgs#6340.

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
- [ ] Touchscreen power, aurora-silicon/linux#9492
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
