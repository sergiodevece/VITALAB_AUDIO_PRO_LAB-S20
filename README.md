# LAB-S20

**VITALAB Audio Pro · Sintetizador semimodular monofónico**

![Diseño del LAB-S20 en negro y verde, con dos grandes filtros centrales, panel de conexiones a la derecha y 37 teclas](docs/images/lab-s20-concepto-02.png)

*Maqueta conceptual 02 · Frontal propuesto. Las conexiones y las escalas se revisan durante el diseño técnico.*

La idea es poder tocar desde la primera tecla, con todos los cables guardados. Al conectar un cable se cambia qué mueve un filtro, qué dispara una envolvente o cuándo se toma una muestra de una señal.

El diseño toma como referencia el flujo de trabajo del Korg MS-20. Propone dos osciladores, ruido y dos filtros resonantes en serie, primero paso alto y después paso bajo. El arpegiador con **HOLD** deja las manos libres para trabajar con el panel. El eco de cinta reparte las repeticiones en estéreo y conserva la señal directa en el centro.

> **Prototipo privado E05 · 15 de diciembre de 2026.** El arpegiador con HOLD recuerda las teclas al soltar las manos y deja libres los controles del filtro y de la cinta. Al abrir el instrumento, ARP está apagado y se conserva el ajuste de E04. El panel de conexiones y la integración en el DAW siguen pendientes.

## Ingeniería

| Documento | Qué se puede comprobar |
| --- | --- |
| [Arquitectura de la voz](docs/ARQUITECTURA.md) | Recorrido sin cables, doble filtro, comportamiento de HOLD y salida estéreo. |
| [Panel de conexiones](docs/PANEL.md) | Función de los tres cables de la imagen y plano propuesto para 17 salidas y 11 entradas. |
| [Primer ensayo de laboratorio](docs/ENSAYO-E01.md) | Mediciones de filtros, respuesta por bloques, rutas, memoria de teclas y lecturas del eco. Incluye datos descargables. |
| [E02 · Control de la resonancia](docs/ENSAYO-E02.md) | Comparación de cuatro variantes, distorsión, margen, sobremuestreo y latencia. |
| [E03 · Primera voz monofónica](docs/ENSAYO-E03.md) | Osciladores, envolventes, previo asimétrico y comparación a nivel RMS igualado. |
| [E04 · Eco de cinta estéreo](docs/ENSAYO-E04.md) | Tiempos de llegada, retorno cruzado, comparación de la voz seca y margen con realimentación alta. |
| [E05 · Arpegiador con HOLD](docs/ENSAYO-E05.md) | Memoria de teclas, orden de recorrido, precisión del reloj y comparación estéreo con E04. |
| [Plan de validación](docs/VALIDACION.md) | Qué falta para validar la voz, conservar una sesión y evaluar cada formato. |

## Del primer ensayo al prototipo

En el primer ensayo, con ambos filtros resonando a 1 kHz, el pico llegó a +3,53 dBFS tras bajar 12 dB. Con la misma atenuación, la variante D a 4× dejó ese pico en −6,09 dBFS y conservó el nivel de una señal débil dentro de 0,05 dB.

La [ruta de filtros propuesta](docs/ENSAYO-E02.md) superó 44 casos de laboratorio. Sus dos filtros de conversión añaden 128 muestras de retardo. En [E03](docs/ENSAYO-E03.md) la misma voz alimenta dos caminos en paralelo para comparar el efecto del previo durante una pulsación. La primera escucha de E03 con el previo activo y la compensación de nivel apagada orienta el ajuste inicial de [E04](docs/ENSAYO-E04.md).

Al apagar la cinta, ambos canales recuperaron exactamente la voz de E03 con los mismos ajustes. En las 20 pruebas de nivel de E04, el mayor pico estimado fue de −4,07 dBFS.

La primera escucha de E04 fijó la voz y la cinta como referencia. [E05](docs/ENSAYO-E05.md) añade el arpegiador antes de esa voz. Las doce comparaciones con E04 dieron muestras idénticas en ambos canales a igualdad de pulsaciones y ajustes.

---

**VITALAB Audio Pro** · designed by [SerxDev](https://serxdev.org)
