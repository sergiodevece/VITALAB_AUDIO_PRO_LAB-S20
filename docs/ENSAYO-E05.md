# E05 · Arpegiador con HOLD

[LAB-S20](../README.md) · [Voz y cinta de E04](ENSAYO-E04.md) · [Validación](VALIDACION.md) · 15 de diciembre de 2026

El intérprete puede pulsar varias teclas, soltar las manos y seguir ajustando los filtros y el eco. El arpegiador ordena las pulsaciones antes de que lleguen a la voz monofónica. Al abrir el prototipo, ARP y HOLD están apagados, GUARRO y TAPE están activos e IGUALAR sigue apagado.

## Qué recuerda HOLD

| Acción | Respuesta de E05 |
| --- | --- |
| Activar ARP con Q | El motor toma las teclas que siguen pulsadas. Sin teclas, espera. |
| Activar HOLD con Espacio | Al soltar las manos se conserva el grupo. La siguiente pulsación, después de haber soltado todas las teclas, inicia otro grupo. |
| Editar con ADD | Activa ARP y HOLD para añadir o quitar teclas del panel con clics individuales. Las marcas ámbar indican qué teclas conserva la memoria. |
| Apagar HOLD | Se conservan solo las teclas físicamente pulsadas. En ausencia de teclas, la voz entra en relajación. |
| Apagar ARP | La voz vuelve a recibir las pulsaciones directamente. El botón HOLD recupera su función de mantener la última nota. |
| Pulsar STOP o N | Se vacía la memoria y se liberan las teclas. La relajación y los ecos terminan de forma natural. Se puede volver a tocar con los mismos ajustes. |
| Pulsar Esc o cambiar de ventana | Se vacían las memorias de teclas y de cinta y se desactivan HOLD y ADD. |

El panel distingue las teclas físicas, el grupo retenido y la nota que está sonando. Dos fuentes que mantienen la misma altura cuentan como una sola posición del recorrido. Al soltar una, la otra sigue activa. Se conserva la velocidad recibida para cada altura. Los saltos de octava que saldrían del intervalo MIDI se omiten.

## Movimiento y tiempo

MODE selecciona subida, bajada, ida y vuelta sin repetir los extremos, orden de pulsación o recorrido aleatorio. En el último caso se barajan las posiciones en cada vuelta. OCTAVES extiende el recorrido de una a cuatro octavas.

El reloj interno trabaja de 40 a 240 BPM, con diez divisiones, TAP y control de SWING. A tempo fijo, el segundo paso de la pareja se retrasa manteniendo la duración total. El motor conserva las fracciones de muestra para compensar el redondeo en el paso siguiente. GATE va del 10 al 95 % de cada paso y conserva la duración mínima de 12 ms del motor de E04.

El botón **= TAPE** ajusta el tempo del arpegiador una sola vez. Si la cinta está en SYNC, toma sus BPM. En FREE, toma el tiempo nominal izquierdo como pulso y adapta el tempo por factores de dos para respetar el rango del reloj. Mover el tempo del arpegiador deja intactos los parámetros de la cinta. Los relojes quedan independientes.

## Cómo se comprobó el sonido

El motor, los coeficientes FIR, el procesador de audio y la cinta son idénticos a los archivos de E04. La referencia numérica se extrajo del HTML anterior una vez comprobada su huella SHA-256. Para cada frecuencia de muestreo se compararon los dos canales en tres situaciones.

| Caso | Entrada de la comparación | Diferencias |
| --- | --- | ---: |
| direct | Misma pulsación y relajación con el ajuste inicial y ARP apagado. | 0 |
| live | Cambios de HOLD, DUB, tiempo, mezcla, borrado y encendido de la cinta. Los cambios de parámetros de ARP con ARP apagado solo se aplicaron en E05. | 0 |
| gates | E05 recibió una tecla retenida. E04 recibió las aperturas y cierres calculados por separado con el mismo tempo fraccionario, GATE y SWING. Se incluyó la cola tras STOP. | 0 |

Las [doce comparaciones de audio](datos/e05/paridad.csv) cubren 1 367 685 muestras por canal a 44,1, 48, 88,2 y 96 kHz. La igualdad binaria se refiere a esas condiciones y a los mismos eventos de entrada a la voz. Al cambiar las duraciones de las pulsaciones también cambia la evolución de las envolventes.

Las pruebas de nivel, continuidad y posiciones de los cabezales de E04 se repitieron a través de E05 con ARP apagado. Los tres archivos de medidas coincidieron byte por byte con los del [ensayo E04](ENSAYO-E04.md).

## Reloj e interacción

- En las [480 combinaciones de reloj](datos/e05/reloj.csv) se comprobaron 1 966 080 pasos en total. El error máximo de posición fue de media muestra respecto al instante teórico, dentro de la precisión numérica del cálculo.
- Se comprobaron los cinco modos en las cuatro extensiones de octava, el cambio de grupo, las entradas duplicadas, la edición, las pulsaciones breves y la parada. El mismo reloj produjo los mismos eventos con bloques fijos y variables.
- El banco comprobó 65 controles y 37 teclas. Simuló eventos del teclado, puntero y MIDI en las rutas AudioWorklet y de compatibilidad. Se revisó también el dibujo del frontal.

La medición del reloj corresponde a eventos internos. La latencia del navegador, la salida física del Mac y el controlador MIDI quedan pendientes de prueba. El prototipo privado usa HTML y JavaScript. El transporte de un DAW y la entrada externa de reloj aún están en diseño.

SHA-256 del HTML de E05 `53d4a28b759ac95a659a4507b2e25f7b7425dac6b7100411c7e04f30c519c217`
