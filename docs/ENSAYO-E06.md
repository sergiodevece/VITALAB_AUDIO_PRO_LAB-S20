# E06 · Panel semimodular

[LAB-S20](../README.md) · [Conexiones](PANEL.md) · [Arpegiador de E05](ENSAYO-E05.md) · [Validación](VALIDACION.md) · 16 de diciembre de 2026

**El panel vacío conserva la salida estéreo de E05.** En 16 comparaciones de laboratorio se comprobaron 1 569 384 muestras de cada canal. No hubo diferencias binarias. El panel arranca vacío y la entrada externa queda cerrada.

## Cómo probar el panel

1. Activar el arpegiador con Q y HOLD con la barra espaciadora. Tocar una tecla y soltarla.
2. Pulsar S&H → LP. El cable ARP GATE → S&H CLK hace que cada paso tome una muestra del ruido blanco. S&H → LP CV usa esa muestra para cambiar el corte del paso bajo. LP CV ajusta la profundidad y S&H LAG suaviza el movimiento.
3. Pulsar BYPASS para escuchar la ruta interna con el cableado en pausa. Pulsar de nuevo para reanudarlo.
4. Pulsar MAQUETA y confirmar al sustituir las conexiones. El primer oscilador alimenta el paso alto, la primera envolvente controla la amplitud y el modulador avanza el arpegiador. LFO RATE controla ahora la velocidad.
5. Con N se liberan las notas y el eco se extingue de forma natural. Esc apaga la voz y los ecos y cierra la entrada externa.

## Qué se conserva

Los archivos de la voz, los coeficientes FIR, el arpegiador y el delay de cinta conservan las huellas de E05. Con el panel vacío, el bloque completo se dirige al procesamiento de E05. Los mandos nuevos quedan fuera del recorrido de audio. La comparación usa el HTML original como referencia independiente.

| Prueba sin cables | Comportamiento contrastado |
| --- | --- |
| dry | Voz directa, cinta apagada y bloques de 128 muestras. |
| tape | Cinta estéreo, DUB, movimiento de tiempo, relajación y bloques variables. |
| arp | Reloj interno con tempo fraccionario, SWING, HOLD y parada con cola. |
| viaje | Ajustes reconstruidos a partir de una sesión, con tres octavas, orden aleatorio y realimentación alta. |

Cada prueba se ejecutó a 44,1, 48, 88,2 y 96 kHz con la misma entrada y el mismo estado inicial en ambos motores. Los [resultados por canal](datos/e06/e05-e06.csv) incluyen el número de muestras comprobadas. Una segunda prueba en JavaScriptCoreGTK 2.54.3 a 48 kHz comparó otras 139 264 muestras por canal sin diferencias.

Al quitar un cable durante una nota se recupera la ruta interna de la entrada, con una transición de unos 8 ms para las señales continuas. Los filtros y el eco conservan su historia. Las repeticiones ya grabadas con el panel conectado se siguen oyendo. La comparación binaria requiere partir del mismo estado, incluidas las memorias de la cinta.

## Señales y destinos

| Elemento | Comportamiento en E06 |
| --- | --- |
| LFO | De 0,05 a 30 Hz, con seno, triángulo, sierra y pulso. Salidas directa, invertida y rectangular. |
| Sample & Hold | Ruido blanco y pulso del LFO como entradas internas. Una muestra por flanco ascendente. Suavizado regulable hasta 800 ms. |
| Afinación y filtros | PITCH ofrece una profundidad bipolar de hasta 12 semitonos. HP CV y LP CV admiten hasta cinco octavas en cada sentido. LP CV sustituye la profundidad de EG1 y conserva la FM interna. |
| Audio | HP AUDIO sustituye la suma del mezclador. LP AUDIO sustituye la salida del paso alto con una lectura alineada al procesamiento a 4×. |
| Envolventes y VCA | Las dos envolventes disponen de entradas de disparo independientes. VCA CV sustituye a EG2. La apertura por tecla limita las fuentes que podrían dejar la salida abierta indefinidamente. |
| ARP STEP | Una puerta o un cruce del LFO toma el control del avance. Para el LFO se usan umbrales de 0,6 y 0,2. Sin flancos no se avanza. |
| EXT | Entrada mono opcional, con seguidor de envolvente y detector de puerta. Requiere confirmación y permiso del navegador. La ruta externa se ensayó con señales sintéticas. |

## Validación y límites

- La [tabla de E01](datos/conexiones.csv) clasifica 187 pares. E06 admite 87, rechaza 98 por tipo y dos por conexión a sí mismos. El banco [ejercitó las 87 rutas](datos/e06/panel.csv) a cada frecuencia y también comprobó los ciclos de varios cables en ambos órdenes.
- Con ARP GATE como reloj, se observaron cuatro capturas en 750 ms a 125 BPM y división de corchea. Un LFO senoidal a 5 Hz conectado a ARP STEP produjo cinco avances en un segundo.
- La [prueba de cambios en vivo](datos/e06/movimiento.csv) envió 256 actualizaciones en dos segundos por frecuencia, con configuraciones de hasta once cables. Se obtuvieron las mismas muestras con bloques fijos y variables, sin fallos numéricos. La diferencia entre muestras contiguas en cada frontera incluye la propia variación de la señal. No permite descartar clics por sí sola.
- Se repitieron los ensayos de E05 y se probaron por simulación las dos rutas de procesamiento, los gestos del panel, la recuperación del JSON y la desconexión de la entrada opcional. Se revisó el frontal renderizado por separado.
- La entrada externa, la salida de audio del Mac, el MIDI físico y la carga en el navegador de destino siguen pendientes de prueba. El prototipo se distribuye de forma privada como HTML autónomo.

## Archivos de sonido

Guardar genera un JSON local con los parámetros, las conexiones y el estado de BYPASS. Cargar valida los identificadores, las conexiones, los rangos y los ciclos antes de aplicar el archivo. La recuperación empieza en silencio, con HOLD y EXT apagados. El archivo no contiene grabaciones, colas ni pulsaciones.

SHA-256 del HTML E06 `d5c7fb31099752e8e5a2a3800cbeb04a15a62c41802b8fbf87dfffd05095bedc`
