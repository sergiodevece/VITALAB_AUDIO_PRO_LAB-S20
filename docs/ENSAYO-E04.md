# E04 · Eco de cinta estéreo para el LAB-S20

[LAB-S20](../README.md) · [Voz de E03](ENSAYO-E03.md) · [Validación](VALIDACION.md) · 15 de diciembre de 2026

El ataque de la voz se mantiene en el centro y las repeticiones se separan a izquierda y derecha. El intérprete puede soltar la tecla, mantener DUB y mover TIME para cambiar la altura de los ecos mientras se extinguen. El objetivo del ensayo es comprobar qué ocurre en ese gesto y al volver al sonido seco.

## Primera escucha y ajuste inicial

La primera escucha de E03 destacó el cuerpo del sonido con el previo activo y la compensación RMS apagada. Esa preferencia orienta el arranque de E04. La comparación a nivel igualado sigue abierta, ya que el cambio de nivel también afecta a la percepción del timbre.

| Control | Al abrir E04 | Qué modifica |
| --- | --- | --- |
| GUARRO e IGUALAR | Previo a +16 dB, compensación apagada | Conservan los dos caminos de E03. |
| TAPE y MIX | Activo, 36 % de efecto | Mezcla lineal de voz y retorno. El ataque directo conserva la misma posición en ambos canales. |
| TIME y relación R/L | 360 y 540 ms nominales | En FREE, el cabezal izquierdo admite de 45 a 1 500 ms. El derecho puede tardar 1, 4/3, 3/2 o 2 veces ese tiempo. |
| TAP y SYNC | Reloj interno disponible, 125 BPM | TAP calcula el tempo medio y activa SYNC. El control admite de 40 a 240 BPM y siete divisiones. |
| FEEDBACK y DUB | 69 % y 99 % momentáneo | DUB se mantiene con V o con el botón. Al soltar, el retorno vuelve al valor del mando. |
| TAPE SAT y TONE | 43 % y 6 400 Hz | La grabación se satura de forma progresiva y cada lectura pierde agudos. |
| WOW, FLUTTER y WIDTH | 27 %, 19 % y 100 % | Fluctuaciones lentas y rápidas del tiempo de lectura. WIDTH a cero centra las repeticiones. |

## Recorrido de la señal

El eco recibe la voz después del VCA. La [propuesta inicial](ARQUITECTURA.md) contemplaba dos lecturas de una memoria común. E04 usa dos memorias circulares para que los canales puedan recibir realimentaciones distintas. Cada canal toma el 74 % de su propio retorno y el 26 % del otro antes de aplicar FEEDBACK. La interpolación lineal permite tiempos fraccionarios. Al girar TIME, los cabezales se desplazan de forma continua.

La realimentación está limitada al 99 %. La saturación y una curva de protección suave actúan al escribir en memoria. Al terminar la envolvente de amplitud, el proceso continúa para reproducir los ecos. El reloj de SYNC es interno. HOLD retiene una sola nota y es independiente de DUB. El arpegiador y las conexiones siguen en diseño.

| Gesto | Resultado previsto |
| --- | --- |
| Llevar MIX a cero | Sale la voz seca y la cinta sigue grabando. |
| Apagar TAPE con R | La transición dura unos 10 ms y al terminar se vacían ambas memorias. |
| Pulsar CLEAR o C | El retorno se desvanece en unos 6 ms. Una nota sostenida continúa y puede generar ecos nuevos. |
| Pulsar Esc o perder el foco de la ventana | El motor libera la voz, HOLD y DUB y descarta los ecos. |

## Banco de pruebas

Las pruebas se repitieron a 44,1, 48, 88,2 y 96 kHz con señales de ensayo. El motor de voz y sus coeficientes FIR conservan los mismos archivos de E03. El panel de E04 cambia el valor inicial de IGUALAR.

| Comprobación | Resultado |
| --- | --- |
| [Continuidad de la voz](datos/e04/continuidad.csv) | A ajustes idénticos, error máximo cero por canal con TAPE apagado, con MIX a cero y tras volver a la voz seca. Se omitieron 12 ms de transición en la última comparación. |
| [Posición de los cabezales](datos/e04/cabezales.csv) | Con modulación desactivada, los impulsos llegaron en los índices previstos a 100 y 150 ms, a 360 y 540 ms y a 3 y 6 segundos. Primer retorno cruzado a 250 ms para la primera pareja. |
| Anchura y bloques | Con WIDTH a cero ambos canales coincidieron. La salida mono coincidió con la semisuma estéreo dentro de 10⁻⁷. Cambiar la partición de bloques conservó las muestras de ambos canales. |
| Cola y parada | Hubo retorno tras cerrarse el VCA. CLEAR conservó la voz sostenida. Tras borrar, apagar o pulsar PÁNICO, las memorias anteriores no reaparecieron en las pruebas. |
| Decaimiento con DUB | Un pulso de 10 ms excitó dos cabezales a 60 ms con saturación y fluctuación a cero. El máximo entre 9 y 10 s quedó 13,01 dB por debajo del máximo de los primeros 200 ms. El tiempo de caída depende del ajuste. |
| [Margen de salida](datos/e04/picos.csv) | En 20 casos estéreo, el máximo de muestra fue −4,08 dBFS y el máximo estimado con interpolación a 8× fue −4,07 dBFS. Ambos aparecieron en el canal derecho a 44,1 kHz con retorno al 99 % y MIX al 100 %. |
| Interacción simulada | Se comprobaron los centros de 54 controles y 37 teclas, eventos MIDI y de puntero, TAP, cancelación de DUB y pérdida de foco. Se ejercitaron el procesador de AudioWorklet y la ruta de compatibilidad mediante interfaces simuladas. |

En los datos de continuidad, las columnas de cada comparación cuentan las muestras comprobadas por canal. En los datos de cabezales, los índices parten de cero. En los datos de nivel, cada caso dura dos segundos. Se probaron el ajuste inicial, saturación máxima, retorno alto sin saturación, cambios de tiempo y anchura y resonancias coincidentes. La interpolación se hizo con un filtro FIR de 1 025 coeficientes y ventana de Kaiser. El margen registrado corresponde a estos casos.

## Límites y próxima escucha

El banco se ejecutó en Linux x86_64 con Node.js, NumPy y SciPy. Se revisó el renderizado del panel por separado. Quedan por comprobar el navegador del estudio, la salida física, el MIDI real y el coste por bloque en macOS. El ensayo corresponde al prototipo HTML privado.

En la próxima escucha interesa comprobar si el grave se mantiene definido al sumar a mono, si el movimiento de TIME resulta expresivo y si la transición de DUB al valor habitual de FEEDBACK se puede controlar con una mano.

SHA-256 del HTML ensayado `5f552251414c459d6eb15351bdc61d4a6b43ba7f5924955280e84478e1d66270`
