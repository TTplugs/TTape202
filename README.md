# TTape202 · LV2 para S2400

Eco de cuatro cabezales con divisiones de tempo, cambios de velocidad y control de las colas al cambiar de modo.

[Panel y prueba de escucha](docs/TTape202.md) · [Mediciones R1](docs/TTape202-resultados.txt)

> Los tiempos y el carácter de algunos ecos han cambiado. Comprueba el ritmo de las repeticiones en una copia del proyecto.

## Compilación e instalación

En Linux ARM64 con GNU Make, GCC, G++, pkg-config y las cabeceras de desarrollo LV2, ejecuta desde una copia limpia del repositorio

```sh
make -j1 all
```

Las carpetas `.lv2` se encuentran en la raíz del proyecto. Copia al directorio de plugins de la tarjeta la carpeta de cada plugin que quieras probar con su biblioteca `.so`, `manifest.ttl` y el otro archivo `.ttl`. Guarda la versión anterior fuera de la ruta de búsqueda para evitar duplicar la URI. Vuelve a escanear los plugins y empieza con el volumen bajo.

## Comprobaciones

Los binarios ARM64 de R1 se probaron en QEMU a 44,1 y 48 kHz. Las guías recogen los ajustes de escucha y las mediciones. Queda por comprobar el panel, el sonido y el consumo de CPU en la S2400 física.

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

[README de la versión anterior](https://github.com/TTplugs/TTape202/blob/27286610c52db0c4a108e3f8c1728dc90a017dcc/README.md)
