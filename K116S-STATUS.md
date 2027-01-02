# K116s status

Updated: 2027-01-02 01:42 UTC

## Now
- Touchscreen power: aurora-silicon/linux#9513 by sithglan passes on this Mac at `fffb6b37a42e`, together with a small change to Aurora's keyboard light service. Empty desktop 6.0 W with touch on, 3.8 W with touch off (1 January). Touch is back after 0.7 s. Deep sleep passes with touch on and with touch off, finger touch works afterwards. Result posted; keyboard light pull request: aurora-silicon/kbd-light#29. Our own kernel patch stays unposted.
- Small 45 W charger, aurora-silicon/linux#9157: 7 of 7 plug-ins held within 5 s with #8870 and #8131 (before: 3 of 8). Result posted.
- GitHub works after an automatic restart and login: checked in a real restart.
- Back on the release kernel 7.4.0-aurora29 since 20:49. Touch is off there, as expected.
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
- [x] Touchscreen power tested, aurora-silicon/linux#9513: 6.0 W to 3.8 W with touch off
- [ ] aurora-silicon/linux#9513 and aurora-silicon/kbd-light#29 merged
- [ ] Full screen video on the layer

## Goal: speakers work without unlocking
- [x] Sound tests passed, aurora-silicon/speakerguardd#534 opened
- [x] Volume pop fixed, aurora-silicon/speakerguardd#535 opened
- [x] Hardware result lines for the newest versions
- [ ] A code owner approves #534 and #535

## Goal: Steam works
- [x] Tray icon, aurora-silicon/aurora-steam-native#112 merged
- [ ] Package dependencies, aurora-silicon/alarm-aurora#1156: conflict solved and retested, waiting for CI approval and review
- [ ] Valve's own ARM runtime, ValveSoftware/steam-runtime#884

## Goal: tests without much help
- [x] Hands-off setup installed, test kernel installed through it
- [x] First automatic restart, about 25 seconds
- [ ] Saved logins stay locked after an automatic login

## Other
- aurora-silicon/linux#9157, small charger: waiting for aurora-silicon/linux#8131
- aurora-silicon/linux#9223, amplifier message: a reply is due
- librepods-org/librepods#922, AirPods sound: no answer yet
