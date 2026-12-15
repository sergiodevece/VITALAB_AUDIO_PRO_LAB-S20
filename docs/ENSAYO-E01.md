# E01 · Primer ensayo de filtros y conexiones

[LAB-S20](../README.md) · 15 de diciembre de 2026 · Banco numérico en C++20

**La reserva fija de 12 dB resulta insuficiente con ambas resonancias al máximo del ensayo.** En el peor caso medido, el nivel tras esa atenuación aún supera la unidad digital en 3,53 dB. Mantener el experimento fuera de la ruta de escucha hasta revisar la ganancia.

Las mediciones proceden de señales matemáticas en memoria. El banco no tiene salida de audio. Los valores corresponden a un modelo experimental y no caracterizan un MS-20 físico ni una versión del instrumento lista para tocar.

## 1. Qué ocurre con el nivel

Se comparan dos estímulos de un segundo. En el barrido, los cortes viajan en direcciones opuestas y la resonancia aumenta. En la prueba sostenida, una señal de laboratorio excita ambos filtros en su frecuencia de corte común. El objetivo previo de la segunda prueba era conservar al menos 3 dB de margen después de atenuar 12 dB.

| Frecuencia de muestreo | Barrido con −12 dB | Resonancia coincidente con −12 dB |
| ---: | ---: | ---: |
| 44,1 kHz | −4,19 dBFS | +3,53 dBFS |
| 48 kHz | −3,60 dBFS | +3,53 dBFS |
| 88,2 kHz | −3,16 dBFS | +3,53 dBFS |
| 96 kHz | −3,74 dBFS | +3,53 dBFS |

[Medidas sin redondear y muestras afectadas](datos/margen.csv)

El máximo antes de atenuar fue 5,97864 en coma flotante, con la unidad como referencia. Es un pico interno de muestra. El cálculo no mide picos entre muestras ni indica que ya se haya recortado la señal.

Un segundo experimento conservó intactos los valores de hasta ±0,75 y suavizó los extremos hacia ±0,95. En el caso sostenido a 48 kHz modificó **31 886 de 48 000 muestras**. Poner un techo de salida por sí solo cambiaría gran parte de la señal en ese ajuste. Conviene estudiar primero dónde se acumula la ganancia.

## 2. Resultados y alcance

| ID | Pregunta | Resultado |
| --- | --- | --- |
| F01 | ¿Coinciden los filtros lineales con la función de transferencia? | 176 puntos. Error complejo absoluto máximo de 3,05 × 10⁻¹², por debajo del umbral de 10⁻⁵. Con ambos cortes a 1 kHz y Q = 1/√2, la amplitud medida a 1 kHz fue 0,5. |
| F02 | ¿Cambia el barrido al cambiar el tamaño de bloque? | 24 comparaciones contra bloques de una muestra. Las 1 657 800 comparaciones de muestras fueron idénticas y finitas en el mismo ejecutable. |
| F03 | ¿Influye el orden de los filtros? | Diferencia máxima de 1,11 × 10⁻¹⁶ en el caso lineal y 0,1182 con saturación intermedia. El segundo resultado depende de la ubicación de esa etapa. |
| F04 | ¿Bastan 12 dB de atenuación fija? | Hipótesis descartada en los cuatro casos de resonancia coincidente. En los cuatro barridos sí se alcanzó el margen. |
| F05 | ¿Puede acotarse el valor de muestra en el banco? | Máximo de 0,949783 en los ocho casos. Se ensayaron simetría, monotonía y transparencia en el tramo lineal. Falta valorar distorsión y sobremuestreo. |
| P01 | ¿Qué cables se aceptan por separado? | 87 admitidos, 98 incompatibles y 2 autociclos. El resultado coincide con la tabla de destinos del ensayo. |
| P02 | ¿Qué pasa al cambiar un cable? | Se probaron las tres conexiones de la maqueta, retirada, sustitución, bifurcación, rechazo sin pérdida de estado, dos ciclos con cada orden de inserción y captura de S&H por flanco. |
| H01 | ¿HOLD conserva y sustituye correctamente un grupo? | Se ejercitaron pulsación solapada, liberación, reemplazo de grupo, desconexión de HOLD y parada con identificadores de tecla. El reloj musical sigue pendiente. |
| D01 | ¿Se conservan el centro y la anchura del eco? | 24 configuraciones con impulso y dos lecturas enteras. Posiciones exactas y retorno mono con anchura cero. Pendientes la cinta y la realimentación. |

[Medidas de respuesta](datos/respuesta.csv) · [Matriz de cables individuales](datos/conexiones.csv) · [Reglas del panel](PANEL.md)

## 3. Protocolo para repetir las medidas

**Entorno.** Linux x86_64, GCC 14.2.0, C++20 y doble precisión. Compilación optimizada con `-O2 -ffp-contract=off`. Segunda compilación con `-O1`, AddressSanitizer y UndefinedBehaviorSanitizer. Los resúmenes numéricos y los tres CSV coincidieron byte por byte entre ambas ejecuciones.

**Segundo cálculo.** Se reconstruyeron ambas etapas con una transformación bilineal y se evaluó la respuesta en frecuencia con SciPy 1.17.0 y NumPy 2.3.5. La mayor diferencia absoluta de magnitud frente a los 176 puntos exportados fue de 1,26 × 10⁻¹¹. Este contraste emplea otro método de cálculo dentro del mismo trabajo. Queda pendiente la revisión por otra persona.

**Límite de la comprobación de memoria.** LeakSanitizer se interrumpió al inspeccionar los procesos del entorno. Se repitió la comprobación de direcciones y comportamiento indefinido con la detección de fugas desactivada. No aparecieron diagnósticos de ASan ni UBSan en esa repetición. La detección de fugas sigue pendiente.

**Filtros.** Dos filtros de variables de estado con integración trapezoidal, cada uno de segundo orden. Estado inicial nulo. Para contrastar la respuesta se calcula la transformada discreta de un impulso unitario de dos segundos y se compara con el producto de las transferencias analíticas. Para cada etapa se define `u = j tan(π f / fs) / tan(π fc / fs)`, donde `fc` es su corte, `fs` la frecuencia de muestreo y `j² = −1`. El denominador es `1 + u/Q + u²`. El numerador vale `u²` para el paso alto y `1` para el paso bajo.

| Caso | Paso alto | Paso bajo | Q del paso alto | Q del paso bajo |
| --- | ---: | ---: | ---: | ---: |
| Coincidentes | 1 000 Hz | 1 000 Hz | 1/√2 | 1/√2 |
| Separados | 120 Hz | 5 000 Hz | 1/√2 | 1/√2 |
| Cruzados | 3 600 Hz | 240 Hz | 1,3 | 1,1 |
| Resonantes | 60 Hz | 14 000 Hz | 8 | 4 |

Cada fila se mide en las cuatro frecuencias de muestreo de la primera tabla. Las once frecuencias de análisis son 30, 60, 120, 240, 500, 1 000, 3 600, 5 000, 10 000, 14 000 y 17 000 Hz. Los parámetros del banco sirven para aislar fenómenos y no fijan los extremos de los controles del instrumento.

**Barrido F02.** Ruido determinista xorshift32 con semilla `0x5E2001`, desplazamientos izquierda 13, derecha 17 e izquierda 5 y conversión mediante `x / 2³¹ − 1` para cada entero sin signo de 32 bits. Para `t = n/fs` usar `a = (1 − cos(2πt))/2`, cortes `20 × 750^a` y `20 × 750^(1−a)` en Hz y `Q = 0,5 + 7,5t`. Entre filtros aplicar `tanh(d × x)/d` con `d = 1,7`. Comparar bloques de 32, 64, 127, 257, 512 y el patrón repetido 0/1/7/32/0/257/2048/127 contra el procesado muestra a muestra.

**Intercambio F03.** Impulso de 8 192 muestras a 48 kHz. Paso alto de 700 Hz con Q de 1,1 y paso bajo de 3 900 Hz con Q de 1,4. Repetir ambos órdenes primero sin saturación y después con factor 2 entre las etapas. Umbrales de diferencia máxima fijados en menos de 10⁻⁶ y más de 10⁻³, respectivamente.

**Margen F04–F05.** Repetir F02 y comparar con una excitación senoidal de laboratorio de 1 kHz y amplitud 0,9, ambos cortes a 1 kHz, Q de 8 y factor 1,7. Aplicar una ganancia de `10^(−12/20)`. Medir antes de proteger. Para una magnitud `a` superior a 0,75, el ensayo adicional sustituye la magnitud por `0,75 + 0,20 × tanh((a − 0,75) / 0,20)`, conservando el signo.

**Cabezales D01.** Impulso y lecturas a 100 y 150 ms. Probar mezclas de 0, 25 y 100 % y anchuras de 0 y 100 % en las cuatro frecuencias. Comprobar la posición de cada llegada y el silencio posterior tras recorrer la memoria circular.

## 4. Qué falta antes de escuchar

Comparar, a ganancia igualada, dos alternativas para el control de resonancia. Una reduce la excitación de la segunda etapa en función de su resonancia. La otra limita la energía dentro de la propia realimentación. Repetir el barrido, el caso coincidente y cambios bruscos de parámetros. Registrar ganancia útil, distorsión, aliasing, picos de muestra y picos entre muestras. La selección final también requiere escucha humana.

[Plan de validación](VALIDACION.md) · [Fundamento técnico y fuentes](ARQUITECTURA.md)
