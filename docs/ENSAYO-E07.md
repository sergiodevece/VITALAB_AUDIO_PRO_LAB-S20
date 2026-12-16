# E07 · Grabación estéreo

[LAB-S20](../README.md) · [Panel de E06](ENSAYO-E06.md) · [Validación](VALIDACION.md) · 16 de diciembre de 2026

E07 es una edición de prueba en HTML para evaluar el grabador de una posible aplicación autónoma. La referencia LIVE permanece en E06. Para la futura integración en VITADAW se prevé utilizar el sistema de grabación del anfitrión.

## Qué se graba

REC copia la salida digital izquierda y derecha del instrumento después de la voz, el panel, el eco de cinta y el control de nivel. La grabación incluye los movimientos que se oyen durante la interpretación. Cada toma tiene una duración calculada a partir de las muestras recibidas. La captura mantiene la frecuencia de muestreo del contexto de audio.

| Acción | Resultado |
| --- | --- |
| REC | Empieza una toma, incluido cualquier silencio anterior a la primera pulsación. |
| N o STOP del arpegiador | Libera las notas y deja que las repeticiones sigan entrando en la grabación. |
| FIN | Conserva las muestras restantes del último bloque y cierra la toma. El instrumento puede seguir sonando. |
| Esc o pérdida de foco de la ventana | Solicita el cierre de la toma y detiene el instrumento. |
| Escuchar | Silencia la interpretación en directo y reproduce el WAV elegido. |
| Guardar WAV | Solicita una ubicación de guardado o inicia una descarga convencional. El frontal distingue una escritura confirmada de una descarga solicitada. |
| Guardar sonido | Conserva un archivo JSON compatible con E06. Los parámetros y cables permiten recuperar el sonido. Las notas y los gestos de la interpretación están en el audio grabado. |

REC funciona sin pedir micrófono. Si el intérprete ha activado EXT y la ha incorporado al sonido, su contribución forma parte de la mezcla de salida. Las tomas se mantienen temporalmente en la sesión hasta un límite conjunto de 1 GiB. Conviene guardar cada WAV antes de cerrar o recargar.

## Cómo se protege la señal

El motor de E06 calcula los dos canales. Solo después de calcularlos, el grabador copia sus valores a paquetes de hasta 8 192 pares de muestras. Las dos rutas de audio, AudioWorklet y compatibilidad, usan el mismo capturador. Los paquetes llevan número de orden y posición de inicio. Si se agotan los bloques disponibles o se detecta una discontinuidad, el grabador identifica la toma como parcial y conserva la parte válida recibida.

La exportación ofrece PCM de 24 bits y coma flotante de 32 bits. Se conserva el nivel del instrumento. En PCM se redondean los valores y se acotan al intervalo representable. En coma flotante se conservan los bits de cada muestra finita de la salida.

## Pruebas numéricas

| Ensayo | Resultado |
| --- | --- |
| [Comparación con E06](datos/e07/grabador.csv) | Dos configuraciones de siete cables, dos formatos y cuatro frecuencias de muestreo. Cero diferencias en la salida de monitorización en 1 505 300 muestras por canal, contando los tramos anteriores, interiores y posteriores a REC. |
| Lectura del WAV | Igualdad binaria en 32 bits flotantes. En PCM de 24 bits, error máximo de medio paso de cuantización en las señales del ensayo. |
| [Continuidad de los paquetes](datos/e07/wav.csv) | Señales de comprobación independientes por canal a 44,1, 48, 88,2 y 96 kHz. Decodificación mediante SciPy. Cero diferencias en los marcadores. |
| Duración larga | Dos archivos de 300 segundos a 48 kHz, uno por formato. Cada uno contenía 14 400 000 muestras por canal. FFprobe confirmó el formato, la duración y los dos canales. |
| Casos límite | Se comprobaron tomas vacías, bloques parciales, límites de memoria, pérdida de paquetes, valores no finitos, nombres de archivo y rutas simuladas de guardado y cancelación. |

El ensayo largo fue una prueba numérica fuera de tiempo real. No mide la carga de interfaz en el Mac, los altavoces ni la estabilidad del navegador durante una sesión en directo. Quedan pendientes la escucha de una interpretación real y su reapertura desde disco. El código y las configuraciones personales se mantienen privados.

SHA-256 del HTML E07 `0a6d23b1327152b246f2f63954c309b52f699e4ff1bc7f9bd327d6d483e1466f`
