# LAB-S20

**VITALAB Audio Pro · Sintetizador semimodular monofónico**

![Diseño del LAB-S20 en negro y verde, con dos grandes filtros centrales, panel de conexiones a la derecha y 37 teclas](docs/images/lab-s20-concepto-02.png)

*Maqueta conceptual 02 · Frontal propuesto. Las conexiones y las escalas se revisan durante el diseño técnico.*

La idea es poder tocar desde la primera tecla, con todos los cables guardados. Al conectar un cable se cambia qué mueve un filtro, qué dispara una envolvente o cuándo se toma una muestra de una señal.

El diseño toma como referencia el flujo de trabajo del Korg MS-20. Propone dos osciladores, ruido y dos filtros resonantes en serie, primero paso alto y después paso bajo. El arpegiador con **HOLD** deja las manos libres para trabajar con el panel. El eco de cinta reparte las repeticiones en estéreo y conserva la señal directa en el centro.

> **Diseño y pruebas de laboratorio · 15 de diciembre de 2026.** El primer banco numérico cubre componentes aislados. Aún no hay un instrumento instalable ni una comparación sonora validada con el equipo de referencia.

## Ingeniería

| Documento | Qué se puede comprobar |
| --- | --- |
| [Arquitectura de la voz](docs/ARQUITECTURA.md) | Recorrido sin cables, doble filtro, comportamiento de HOLD y salida estéreo. |
| [Panel de conexiones](docs/PANEL.md) | Función de los tres cables de la imagen y plano propuesto para 17 salidas y 11 entradas. |
| [Primer ensayo de laboratorio](docs/ENSAYO-E01.md) | Mediciones de filtros, respuesta por bloques, rutas, memoria de teclas y lecturas del eco. Incluye datos descargables. |
| [Plan de validación](docs/VALIDACION.md) | Qué falta para tocar el primer prototipo, conservar una sesión y evaluar cada formato. |

## Primer hallazgo

Con los dos filtros ajustados a la misma frecuencia y la resonancia alta, el modelo de prueba superó la escala completa incluso después de bajar 12 dB. El siguiente paso es controlar la ganancia entre etapas y medir cómo afecta al carácter del filtro antes de conectar la salida a escucha.

---

**VITALAB Audio Pro** · designed by [SerxDev](https://serxdev.org)
