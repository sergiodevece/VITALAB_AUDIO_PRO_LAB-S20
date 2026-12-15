# E02 · Control de la resonancia del LAB-S20

[LAB-S20](../README.md) · [Punto de partida E01](ENSAYO-E01.md) · 15 de diciembre de 2026

**Propuesta para el primer prototipo de voz.** Probar la variante D con sobremuestreo 4×. En la prueba que desbordó el margen en E01, el pico de muestra pasó de +3,53 a −6,09 dBFS con la misma atenuación de salida de 12 dB. Con excitación muy débil, el nivel de la fundamental cambió menos de 0,046 dB. El circuito experimental no lleva limitador final.

El resultado describe este banco numérico. La elección musical, la estabilidad con cualquier ruta de modulación y el rendimiento en macOS siguen abiertos.

![Picos máximos de muestra de la referencia y la variante D en seis ensayos](images/e02-margen.svg)

## 1. Qué se ha cambiado

El primer filtro de paso alto podía entregar una amplitud de 7,2 a la etapa de saturación intermedia. El segundo filtro recibía una señal ya muy alterada. Medir solo el nivel final ocultaba cómo contribuía cada etapa.

| Variante | Intervención | Qué decide el ensayo |
| --- | --- | --- |
| R | Se conserva E01 con ambos filtros y saturación intermedia. | Los ocho picos originales se reproducen con error absoluto inferior a 10⁻¹⁰. |
| A | Se reduce la entrada del segundo filtro según su resonancia. | Recupera margen, pero pierde 9,28 dB con excitación débil. Se descarta. |
| B | Se añade amortiguación cúbica dentro del segundo filtro. | Conserva la señal débil. En la prueba de 9 410 Hz necesita 16× entre los factores ensayados para cumplir el objetivo de residuo en las cuatro frecuencias de muestreo. |
| C | Se incorpora esa amortiguación también al primer filtro. | Con 8× hay margen en los 44 casos. Cuatro superan el límite de distorsión al excitar solo el paso alto con resonancia alta. |
| D | Se regula la amortiguación con la energía almacenada en cada filtro y se reduce la excitación de la saturación intermedia cuando sube la resonancia del primero. | A 4× cumple los criterios de los 44 casos y las 24 comprobaciones espectrales. Pasa a evaluación de prototipo. |

[Medidas de R, A, B y C](datos/e02/medidas.csv) · [Comparación del residuo por factor](datos/e02/factores.csv) · [Frecuencias adicionales de C](datos/e02/extension.csv)

### La prueba que cambió la decisión

Se mantuvo la señal a 1 kHz, amplitud 0,9, paso alto a 1 kHz con Q de 8 y paso bajo abierto a 15 kHz con Q de 1/√2. Se midieron los armónicos 2 a 10. Los siguientes resultados corresponden a 48 kHz con cálculo interno a 8×.

| Intervención | Distorsión armónica total a la salida del paso bajo |
| --- | ---: |
| C sin saturación intermedia | 13,58 % |
| C con saturación intermedia | 24,17 % |
| Amortiguación de D conservando la excitación original | 23,57 % |
| D con excitación ajustada según la resonancia | 3,58 % |

Modificar solo la amortiguación dejaba casi intacto el problema. El cambio combinado redujo la distorsión. Se aplicó el límite del 6 % también a los casos con una sola resonancia fuerte. El ensayo conserva los cuatro incumplimientos de C.

[Medidas antes y después de cada etapa](datos/e02/aislar.csv) · [Ruta C a 8×](datos/e02/flujo.csv)

## 2. Resultados de la ruta completa de filtros D a 4×

Se probaron once estímulos a 44,1, 48, 88,2 y 96 kHz con conversión de entrada y salida, control de amplitud y dos segundos de cola. Se usaron bloques fijos de 257 muestras y también bloques irregulares de 0 a 2 048. La salida fue idéntica con los dos repartos de bloques en los 44 casos.

| Medida | Criterio del banco | Peor valor observado |
| --- | ---: | ---: |
| Pico de muestra | ≤ −3 dBFS | −4,64 dBFS |
| Pico entre muestras estimado | ≤ −3 dB respecto a plena escala | −4,58 dB |
| Cambio absoluto de nivel nominal | ≤ 0,10 dB | 0,001 dB |
| Cambio absoluto con resonancia y señal débil | ≤ 1 dB | 0,046 dB, redondeado al alza |
| THD nominal a 1 kHz | ≤ 0,5 % | 0,2252 % |
| THD con los dos cortes a 1 kHz y Q de 8 | ≤ 6 % | 0,30 % |
| THD con una sola resonancia fuerte a 1 kHz | ≤ 6 % | 3,59 %, redondeado al alza |

El peor pico se produjo con cambios bruscos de parámetros a 88,2 kHz. La comprobación de pico entre muestras interpoló la salida a 8× y repitió el peor caso a 16×. Este procedimiento de laboratorio es independiente del sobremuestreo del motor. No constituye una certificación de medida.

**Qué escuchar con especial atención.** Con solo el paso alto resonante, a 48 kHz la fundamental subió 5,84 dB frente a R mientras disminuían los armónicos. Con las dos resonancias coincidentes bajó 9,64 dB. Hace falta igualar el nivel por ajuste antes de juzgar la pegada y el carácter.

[44 casos de D a 4×](datos/e02/flujo_D_4.csv) · [Comparación con D a 8×](datos/e02/flujo_D.csv) · [Picos y retardo](datos/e02/latencia_D_4.csv)

## 3. Por qué se propone 4×

Para cada factor se repitieron seis excitaciones de laboratorio a 6 130, 7 910, 9 410, 11 030, 13 870 y 14 930 Hz en las cuatro frecuencias de muestreo. Se midió el residuo entre 20 Hz y 20 kHz fuera de la fundamental y sus armónicos. El objetivo fue mantenerlo al menos 60 dB por debajo de la fundamental en cada caso.

| Factor de D | Casos dentro del objetivo |
| --- | ---: |
| 1× | 11 de 24 |
| 2× | 21 de 24 |
| **4×** | **24 de 24** |
| 8× | 24 de 24 |

La primera comparación generó las entradas matemáticas a la frecuencia interna. Se repitieron las 24 pruebas a 4× con entrada a frecuencia del anfitrión y ambos filtros de conversión activos. Las 24 cumplieron de nuevo. El residuo es un indicador de plegado espectral para estas señales periódicas. Faltan barridos más densos, modulación rápida, ondas discontinuas y mezcla de armónicos.

[Comparación de factores](datos/e02/extension_factores_D.csv) · [Comprobación de la ruta causal](datos/e02/agudos_D_4.csv)

### Tiempo de proceso y latencia

Medianas locales por bloque a 48 kHz en Linux x86_64, GCC 14.2 y doble precisión. Cada medición promedia ocho bloques. Se tomaron 65 mediciones después del calentamiento. Incluyen ambos filtros de conversión y el núcleo de prueba. Se excluyen interfaz, anfitrión y resto del instrumento.

| Bloque | D a 4× | D a 8× |
| ---: | ---: | ---: |
| 64 muestras | 29,85 µs | 61,69 µs |
| 257 muestras | 128,12 µs | 244,30 µs |
| 512 muestras | 255,34 µs | 489,67 µs |

Ambas rutas añaden **128 muestras de retardo de conversión**, equivalentes a 2,67 ms a 48 kHz. Cada filtro FIR aporta 64 muestras del anfitrión. La reducción del factor ahorró tiempo de cálculo y mantuvo la misma latencia. La latencia completa de interpretación dependerá también del controlador, la interfaz y el anfitrión.

[Coste a 4×](datos/e02/coste4_D.csv) · [Coste a 8×](datos/e02/coste8_D.csv)

## 4. Controles de calidad y límites

- Una optimización inicial interrumpía colas diminutas al acabar un bloque. Se detectó una discrepancia de 3,51 × 10⁻¹²¹ y se retiró esa salida anticipada. Los estados residuales se tratan por submuestra, conservando ambas memorias FIR.
- La ejecución con AddressSanitizer y UndefinedBehaviorSanitizer reprodujo los resultados de la ruta D a 4× en las cuatro frecuencias. La detección de fugas se mantuvo desactivada por la limitación del entorno documentada en E01.
- El banco se ejecuta en memoria sin emitir sonido. No acredita fidelidad al MS-20, autooscilación, seguridad frente a todos los parches, carga en un DAW ni valoración auditiva.
- El siguiente recorrido propuesto integra la voz monofónica con la mezcla de osciladores, los dos filtros y el VCA. Comienza sin cables y con el eco apagado. Antes de escuchar, comprobar arranque en silencio, retorno a la tecla anterior, portamento, fin de la relajación y compensación de retardo.

[Plan de validación](VALIDACION.md) · [Arquitectura](ARQUITECTURA.md)

### Referencias metodológicas

[Andrew Simper, integración trapezoidal de filtros](https://cytomic.com/files/dsp/SvfLinearTrapOptimised2.pdf) · [Vadim Zavalishin, The Art of VA Filter Design](https://www.native-instruments.com/fileadmin/ni_media/downloads/pdf/VAFilterDesign_2.0.0a.pdf) · [ITU-R BS.1770-5, anexo 2 sobre estimación del pico verdadero](https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/en) · [SciPy, remuestreo polifásico](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.resample_poly.html)

Los parámetros de amortiguación, estímulos y criterios de decisión son propuestas experimentales de este proyecto.
