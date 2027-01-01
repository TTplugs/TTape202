# TTape202 · LV2 for S2400

Four-head tape echo with tempo divisions, variable speed and control over echo tails when switching modes.

[Panel and listening guide](docs/TTape202.md) · [R1 measurements](docs/TTape202-resultados.txt)

> Some echo times and timbres have changed. Check the timing of the repeats on a copy of your project.

## S2400 CPU1

**[Download TTape202 for ARM64](https://github.com/TTplugs/TTape202/releases/download/s2400-cpu1/TTape202-S2400-CPU1-ARM64.zip)**

The tape processor reuses EQ gains, filter coefficients and head timing when their inputs stay unchanged.

The ARM64 builds matched the previous release bit for bit in the audio tests at 44.1 and 48 kHz under QEMU. Actual CPU savings depend on the project and have not been measured on the S2400 DSP card.

## Build and install

On ARM64 Linux, install GNU Make, GCC, G++, pkg-config and the LV2 development headers. Run the following command from a clean checkout.

```sh
make -j1 all
```

The `.lv2` folders are in the project root. Copy each complete plugin folder to the card’s plugin directory, including the `.so` library, `manifest.ttl` and the other `.ttl` file. Move previous versions outside the scan path to avoid duplicate URIs. Rescan the plugins and start at low volume.

## Verification

The R1 ARM64 builds were tested under QEMU at 44.1 and 48 kHz. See the listening guides for settings and measurements. The panel, sound and CPU load still need checking on a physical S2400.

## Quick Presets

### Tape Slap

- `mode_selector`: `1`
- `repeat_rate`: `0.22`
- `intensity`: `0.28`
- `echo_vol`: `0.55`
- `reverb_vol`: `0.08`
- `saturation`: `0.18`
- `wow_flutter`: `0.09`
- `bass`: `-0.10`
- `treble`: `0.18`
- `tape_age`: `0`
- `time_mode`: `0`
- `reverb_type`: `0`
- `direct_mode`: `1`
- `carryover`: `1`
- `kill_dry`: `0`
- `input_mode`: `1`
- `warp`: `0`
- `twist`: `0`
- `twist_type`: `0`
- `output_db`: `0.00`
- `stereo_width`: `0.35`
- `dry_wet`: `0.42`
- `tap_setting`: `0`
- `repeat_sync`: `0`
- `sync_bpm`: `120.00`

### Dub Spiral

- `mode_selector`: `7`
- `repeat_rate`: `0.58`
- `intensity`: `0.78`
- `echo_vol`: `0.72`
- `reverb_vol`: `0.24`
- `saturation`: `0.36`
- `wow_flutter`: `0.28`
- `bass`: `0.20`
- `treble`: `-0.12`
- `tape_age`: `1`
- `time_mode`: `1`
- `reverb_type`: `1`
- `direct_mode`: `1`
- `carryover`: `1`
- `kill_dry`: `0`
- `input_mode`: `1`
- `warp`: `0`
- `twist`: `0`
- `twist_type`: `1`
- `output_db`: `-1.50`
- `stereo_width`: `0.70`
- `dry_wet`: `0.58`
- `tap_setting`: `2`
- `repeat_sync`: `0`
- `sync_bpm`: `120.00`

### Ambient Wash

- `mode_selector`: `12`
- `repeat_rate`: `0.64`
- `intensity`: `0.66`
- `echo_vol`: `0.63`
- `reverb_vol`: `0.42`
- `saturation`: `0.24`
- `wow_flutter`: `0.33`
- `bass`: `-0.08`
- `treble`: `-0.04`
- `tape_age`: `1`
- `time_mode`: `1`
- `reverb_type`: `4`
- `direct_mode`: `0`
- `carryover`: `1`
- `kill_dry`: `0`
- `input_mode`: `1`
- `warp`: `0`
- `twist`: `0`
- `twist_type`: `2`
- `output_db`: `-2.00`
- `stereo_width`: `0.88`
- `dry_wet`: `0.66`
- `tap_setting`: `5`
- `repeat_sync`: `0`
- `sync_bpm`: `120.00`

[Previous README](https://github.com/TTplugs/TTape202/blob/27286610c52db0c4a108e3f8c1728dc90a017dcc/README.md)
