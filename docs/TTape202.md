# TTape202 · R1 para S2400

Eco de cuatro cabezales con divisiones de tempo, cambios de velocidad y control de las colas al cambiar de modo.

[Compilación e instalación](../README.md) · [Mediciones R1](TTape202-resultados.txt)

## Qué probar

1. **Pulso.** Usa un golpe corto. Selecciona Mode 2, Repeat 0,77, Sync activado, BPM 120, Echo 1, Mix 1 y DryOff activado. Pon Feedbk, Reverb, Sat y WowFl a cero. Con Tap en H1 Quarter el eco debe llegar a 250 ms. Con Short Quarter y Long Quarter debe llegar a 125 ms. Con Short Dotted8 debe llegar a 93,75 ms. El valor de BPM es manual.
2. **Velocidad.** Desactiva Sync y mueve Repeat con una cola audible. Tap deja de modificar el tiempo manual. Los cuatro cabezales comparten una cinta cuya velocidad cambia progresivamente. Los límites de la primera cabeza son 35 ms y 1 s en Normal o 2 s en Long. Las figuras fuera de rango se recortan en esa primera cabeza. El modo 12 conserva sus separaciones especiales sin calibración física.
3. **Colas.** Con Feedbk moderado, alterna Mode 2 y 4 entre golpes. Carry activado conserva el material registrado y la reverberación. Apagado invalida las colas al cambiar de modo. El anfitrión no comunica por estos puertos el bypass externo ni el cambio de preset. El silencio de entrada ya no borra colas.
4. **Directa.** Desactiva DryOff, pon Mix a cero y Sat a 0,6. Compara los tres ajustes de Direct. El filtro del previo directo ya no comparte estado con la cinta. La entrada a cinta se filtra y satura en cada pasada. Sigue habiendo una etapa de salida común.
5. **Movimiento.** Prueba WowFl a cero y después súbelo con WFGlob apagado y encendido. Con WowFl a cero se elimina la oscilación residual. Prueba Warp y Twist primero con retorno y volumen bajos.

## Distribución prevista

| Página | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | Mode | Repeat | Feedbk | Echo |
| 2 | Reverb | Sat | WowFl | Bass |
| 3 | Treble | Aged | TimeMd | RevTyp |
| 4 | Direct | Carry | DryOff | InMode |
| 5 | Warp | Twist | TwType | Output |
| 6 | Width | Mix | Tap | Sync |
| 7 | BPM | WFGlob | — | — |

## Verificación

Dos compilaciones idénticas con Arm GNU 13.3, C++17 y ARMv8-A. Carga, audio y controles comprobados en Linux ARM64 bajo QEMU a 44,1 y 48 kHz. A 48 kHz se verificaron los doce modos, los seis ajustes de Tap en modo 2, Carry, Direct y el tiempo manual. H4 devolvió el impulso a las 384.000 muestras en la prueba de 8 segundos con vuelta del búfer. Se probaron cuatro fallos de asignación y recuperación en una copia instrumentada.

El historial de posición añade unos 3 MiB por instancia a 48 kHz, además del audio. Falta medir CPU, memoria disponible, escucha y panel en la tarjeta real. La respuesta no se ha cotejado con grabaciones del pedal original.

Base de código [TTplugs/TTape202](https://github.com/TTplugs/TTape202/tree/27286610c52db0c4a108e3f8c1728dc90a017dcc).
