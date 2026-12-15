# LAB-S20

**VITALAB Audio Pro · Sintetizador semimodular monofónico**

![Diseño del LAB-S20 en negro y verde, con dos grandes filtros centrales, panel de conexiones a la derecha y 37 teclas](docs/images/lab-s20-concepto-02.png)

*Maqueta conceptual 02 · Frontal propuesto. Las conexiones y las escalas se revisan durante el diseño técnico.*

La idea es poder tocar desde la primera tecla, con todos los cables guardados. Al conectar un cable se cambia qué mueve un filtro, qué dispara una envolvente o cuándo se toma una muestra de una señal.

El diseño toma como referencia el flujo de trabajo del Korg MS-20. Propone dos osciladores, ruido y dos filtros resonantes en serie, primero paso alto y después paso bajo. El arpegiador con **HOLD** deja las manos libres para trabajar con el panel. El eco de cinta reparte las repeticiones en estéreo y conserva la señal directa en el centro.

> **Diseño y pruebas de laboratorio · 15 de diciembre de 2026.** Se han evaluado los dos filtros en serie, el control de amplitud y la conversión de frecuencia de muestreo. Aún no hay un instrumento instalable ni una comparación sonora validada con el equipo de referencia.

## Ingeniería

| Documento | Qué se puede comprobar |
| --- | --- |
| [Arquitectura de la voz](docs/ARQUITECTURA.md) | Recorrido sin cables, doble filtro, comportamiento de HOLD y salida estéreo. |
| [Panel de conexiones](docs/PANEL.md) | Función de los tres cables de la imagen y plano propuesto para 17 salidas y 11 entradas. |
| [Primer ensayo de laboratorio](docs/ENSAYO-E01.md) | Mediciones de filtros, respuesta por bloques, rutas, memoria de teclas y lecturas del eco. Incluye datos descargables. |
| [E02 · Control de la resonancia](docs/ENSAYO-E02.md) | Comparación de cuatro variantes, distorsión, margen, sobremuestreo y latencia. |
| [Plan de validación](docs/VALIDACION.md) | Qué falta para tocar el primer prototipo, conservar una sesión y evaluar cada formato. |

## Del primer ensayo al prototipo

En el primer ensayo, con ambos filtros resonando a 1 kHz, el pico llegó a +3,53 dBFS tras bajar 12 dB. Con la misma atenuación, la variante D a 4× dejó ese pico en −6,09 dBFS y conservó el nivel de una señal débil dentro de 0,05 dB.

La [ruta de filtros propuesta](docs/ENSAYO-E02.md) superó 44 casos de laboratorio. Sus dos filtros de conversión añaden 128 muestras de retardo. El siguiente paso es integrarla en una voz monofónica y evaluar el carácter del sonido a nivel igualado.

---

**VITALAB Audio Pro** · designed by [SerxDev](https://serxdev.org)
