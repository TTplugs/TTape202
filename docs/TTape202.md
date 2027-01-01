# TTape202 · R1 for S2400

Four-head tape echo with tempo divisions, variable speed and control over tails when switching modes.

[Build and installation](../README.md) · [Measurements R1](TTape202-resultados.txt)

## Listening test

1. **Timing.** Use a short hit. Set Mode 2, Repeat 0.77, Sync on, BPM 120, Echo 1, Mix 1 and DryOff on. Zero Feedbk, Reverb, Sat and WowFl. With Tap at H1 Quarter expect 250 ms, with Short Quarter and Long Quarter 125 ms and with Short Dotted8 93.75 ms. BPM is manual.
2. **Speed.** Disable Sync and move Repeat during an audible tail. Tap no longer affects manual timing. Four heads share one tape with smoothly changing speed. The first head ranges from 35 ms to 1 s in Normal or 2 s in Long. Out-of-range divisions clip at that head. Mode 12 retains its special spacing without hardware calibration.
3. **Tails.** With moderate Feedbk, switch between modes 2 and 4 between hits. Carry on retains recorded audio and reverb. Off clears tails on mode changes. These ports do not report external bypass or preset changes. Silent input no longer clears tails.
4. **Direct signal.** Disable DryOff, set Mix to zero and Sat to 0.6. Compare the three Direct settings. The direct preamp filter now has independent state. Tape input is filtered and saturated on each pass. Both paths share the output stage.
5. **Movement.** Start at zero WowFl, then raise it with WFGlob off and on. Zero removes residual wobble. Start Warp and Twist with low feedback and volume.

## Expected panel layout

| Page | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | Mode | Repeat | Feedbk | Echo |
| 2 | Reverb | Sat | WowFl | Bass |
| 3 | Treble | Aged | TimeMd | RevTyp |
| 4 | Direct | Carry | DryOff | InMode |
| 5 | Warp | Twist | TwType | Output |
| 6 | Width | Mix | Tap | Sync |
| 7 | BPM | WFGlob | — | — |

## Verification

Two builds with Arm GNU 13.3, C++17 and ARMv8-A were identical. Loading, audio and controls were checked on Linux ARM64 under QEMU at 44.1 and 48 kHz. At 48 kHz checks covered all twelve modes, all six Tap settings in mode 2, Carry, Direct and manual timing. H4 returned the impulse at 384,000 samples in the eight-second buffer wrap test. An instrumented copy covered four allocation failures and recovery.

Position history adds about 3 MiB per instance at 48 kHz beyond audio storage. CPU use, available memory, sound and panel layout need hardware checks. Response has yet to be compared with original pedal recordings.

Base revision [TTplugs/TTape202](https://github.com/TTplugs/TTape202/tree/27286610c52db0c4a108e3f8c1728dc90a017dcc).
