# E03 · La primera voz del LAB-S20

[LAB-S20](../README.md) · [Filtros de E02](ENSAYO-E02.md) · 15 de diciembre de 2026

**Objetivo.** Comprobar si la misma voz permite pasar de una articulación definida a una saturación intensa sin confundir el cambio de timbre con un aumento de volumen. Se ha preparado un prototipo privado en HTML y JavaScript. Esta revisión pública presenta el diseño y sus medidas.

## Qué se puede tocar en el prototipo

- Una voz con dos osciladores de fase independiente. Cada uno dispone de sierra, pulso, triángulo o seno, cinco registros de octava, afinación fina y ajuste de anchura para el pulso.
- Mezcla de osciladores, ruido blanco y modulación en anillo. La salida de VCO 2 también puede modular la frecuencia del paso bajo aun cuando su nivel en el mezclador esté a cero.
- Filtros D de E02 a 4× en serie. EG 1 controla el paso bajo con retardo, ataque, relajación y profundidad bipolar. EG 2 gobierna la amplitud con mantenimiento temporal, ataque, caída, sostenido y relajación.
- Prioridad de última tecla, retorno a la anterior, portamento, legato o redisparo. Teclado de 37 teclas, entrada MIDI opcional, visualización de la onda y medidor de pico.

El botón HOLD mantiene la última tecla de esta voz. HOLD T en EG 2 controla cuánto dura el nivel máximo antes de la caída. El arpegiador, el panel de cables, la entrada externa y el eco de cinta continúan fuera de esta prueba. La señal monofónica se copia a ambos canales.

## Comparación de carácter

La misma mezcla alimenta dos ramas en paralelo. **BASE** conserva la saturación intermedia del diseño D4×. **GUARRO** añade un previo asimétrico antes del paso alto. DRIVE regula la excitación del previo de 0 a 24 dB. Con DRIVE a cero ambas ramas coinciden. El cambio entre ellas utiliza una transición de 16 ms sin volver a disparar las envolventes.

IGUALAR compara la energía de las dos ramas, con una constante de tiempo de 160 ms, y atenúa la más fuerte. La corrección se suaviza durante la interpretación. Una igualdad de RMS no garantiza la misma sonoridad percibida. Para la primera escucha conviene mantener una tecla durante un segundo, alternar las dos ramas y repetir con el control de nivel desactivado.

### Cuánto cambia una señal grave

Prueba estacionaria a 100 Hz y 48 kHz, amplitud 0,8, cortes de 32 Hz y 14 kHz, Q de 0,7071. Se analizan los armónicos segundo a décimo durante un segundo tras otro segundo de estabilización.

| DRIVE | THD de BASE | THD con previo | Diferencia de nivel antes de igualar |
| ---: | ---: | ---: | ---: |
| 0 dB | 10,62 % | 10,62 % | 0,00 dB |
| +8 dB | 10,62 % | 18,54 % | +0,88 dB |
| +16 dB | 10,62 % | 29,02 % | +1,42 dB |
| +24 dB | 10,62 % | 33,04 % | +1,52 dB |

Con IGUALAR, la diferencia absoluta de RMS quedó por debajo de 0,001 dB en esas cuatro mediciones. La cifra de distorsión describe un estímulo fuerte y un ajuste concreto. En E02 el ensayo nominal empleaba una amplitud de 0,1 y otros cortes. No se deben comparar directamente ambos porcentajes.

[Medidas a 100 Hz](datos/e03/graves.csv) · [Contraste a 1 kHz](datos/e03/caracter.csv)

### Una corrección en el previo

La versión inicial saturaba toda la banda. A +16 dB solo 10 de las 24 excitaciones agudas cumplieron el objetivo de residuo de −60 dBc. La segunda versión separa una banda mediante dos secciones de paso bajo ajustadas a 2,6 kHz. El previo procesa esa banda y conserva el resto por la ruta directa antes de entrar en los filtros.

| Variante | Casos que cumplen el objetivo |
| --- | ---: |
| [Inicial a +16 dB](datos/e03/agudos-inicial.csv) | 10 de 24 |
| [Revisada a +16 dB](datos/e03/agudos-16.csv) | 24 de 24 |
| [Revisada a +24 dB](datos/e03/agudos-24.csv) | 24 de 24 |

Se excitaron los dos filtros con cortes coincidentes y Q de 8 a 6 130, 7 910, 9 410, 11 030, 13 870 y 14 930 Hz. Cada caso se repitió a 44,1, 48, 88,2 y 96 kHz. La comparación cubre estos tonos estacionarios. Queda por investigar el plegado espectral en todo el rango del teclado con modulación extrema y ondas discontinuas.

## Control de calidad

| Prueba | Resultado y límite |
| --- | --- |
| [Ruta base frente al núcleo C++ de E02](datos/e03/paridad.csv) | Impulso, barrido y resonancia a cuatro frecuencias de muestreo. 12 comparaciones con error máximo absoluto inferior a 8 × 10⁻¹⁶. |
| [Nivel de la voz completa](datos/e03/picos.csv) | 48 casos con el volumen al máximo. Peor pico de muestra y pico interpolado a 8× de aproximadamente −4,68 dB respecto a plena escala. |
| Protección de escucha | GUARD actuó sobre 657 de 1 591 488 muestras, repartidas entre los cuatro barridos extremos. La columna raw_max conserva el pico lineal anterior a la protección. |
| Articulación | Se probaron retorno de nota, portamento, HOLD, parada, recuperación, pulsaciones breves y vuelta al silencio. La partición en bloques variables dio la misma salida que el bloque fijo en las pruebas comparadas. |
| Interacción | Se comprobaron por simulación las 37 teclas, 39 controles, dos modos de procesamiento, teclado, puntero y eventos MIDI. La prueba detectó y corrigió una superposición entre teclas negras y blancas. |
| Retardo | La pareja de filtros de conversión conserva 128 muestras de retardo. El retardo completo del navegador y del equipo queda pendiente. |

La verificación se ejecutó en Linux x86_64 con Node.js y una referencia en C++20. ASan y UBSan se aplicaron a la referencia C++ sin detección de fugas. El acceso a archivos locales del navegador de pruebas estaba restringido. No se ha comprobado el funcionamiento en el navegador del estudio, la salida física ni un controlador MIDI real. La interfaz se ha renderizado y los eventos se han probado de forma independiente.

## Próxima decisión de escucha

Determinar si el ataque conserva definición, si la resonancia puede destacar sobre una mezcla y si el previo responde bien al bajar DRIVE. Comparar por separado los graves, el registro agudo y los cortes cruzados. La escucha humana y la revisión de arquitectura permanecen abiertas.

[Estado de validación](VALIDACION.md) · [Diseño de conexiones](PANEL.md)
