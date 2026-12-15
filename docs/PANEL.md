# Panel de conexiones

[LAB-S20](../README.md) · [Arquitectura](ARQUITECTURA.md) · [Tabla de 187 combinaciones](datos/conexiones.csv)

**Una entrada vacía conserva su ruta interna.** Por ejemplo, el paso alto recibe la suma del mezclador. Si se conecta la salida del primer oscilador a la entrada de audio del paso alto, solo ese oscilador llega al filtro. Al retirar el cable vuelve la mezcla previa sin mover ningún potenciómetro.

## Los tres cables del diseño conceptual

| Cable de la maqueta 02 | Identificadores propuestos | Efecto esperado |
| --- | --- | --- |
| Verde · VCO1 OUT → HP IN | `vco1 → hp.audio` | Sustituye la mezcla por el oscilador 1. Para mover el corte conservando la mezcla se usa `hp.cv`. |
| Ámbar · EG1 OUT → VCA CV IN | `eg1 → vca.cv` | EG1 gobierna la amplitud en lugar de EG2. La desconexión devuelve ese papel a EG2. |
| Azul · LFO OUT → ARP GATE IN | `lfo → arp.step` | El cruce ascendente avanza un paso. La histéresis evita repetirlo si la señal oscila cerca del umbral. |

Los tres cables caben a la vez en el modelo lógico. Proponemos arrancar sin cables para que se oigan ambos osciladores y el reloj responda a los mandos.

## Plano de ocupación

![Propuesta de conexiones con salidas circulares a la izquierda y entradas cuadradas a la derecha](images/panel-e01.svg)

El plano reserva 344 × 404 píxeles, aproximadamente el espacio del panel en la maqueta de 1 585 × 992. Los centros permiten zonas de interacción de 36 × 36 píxeles sin solaparse a esta escala. Se distingue cada salida con un aro y cada entrada con un marco cuadrado. Falta probar las etiquetas con cables conectados y la legibilidad al reducir la ventana.

## Fuentes

| Familia | Salidas propuestas | Representación en el motor |
| --- | --- | --- |
| Audio · 5 | `vco1`, `vco2`, `white`, `pink`, `ext.audio` | Muestras en coma flotante. Las señales internas pueden superar la unidad. |
| Control · 8 | `lfo`, `lfo.inv`, `ext.env`, `eg1`, `eg2`, `eg1.inv`, `eg2.inv`, `sh` | Valores continuos. El destino decide el rango y la profundidad. |
| Puerta · 4 | `lfo.pulse`, `key.gate`, `arp.gate`, `ext.gate` | Estado bajo o alto. Un reloj consume el flanco ascendente. |

Se denomina CV al control interno de un parámetro. Las tomas son virtuales. La inversión del LFO cambia el signo. En las envolventes unipolares se propone el complemento respecto a uno.

## Destinos

| Entrada | Sin cable | Con cable | Opciones válidas en vacío |
| --- | --- | --- | ---: |
| `pitch.cv` | Afinación de teclado y portamento | Suma modulación de control a los dos osciladores | 8 |
| `hp.audio` | Mezclador | Sustituye el audio que recibe el paso alto | 5 |
| `lp.audio` | Salida del paso alto | Sustituye el audio que recibe el paso bajo | 5 |
| `hp.cv` | Corte indicado por el mando | Audio o control modulan el corte | 13 |
| `lp.cv` | Corte del mando y profundidad interna de EG2 | Audio o control reemplazan la fuente de modulación | 13 |
| `vca.cv` | EG2 | Sustituye la señal de amplitud, acotada al intervalo de 0 a 1 | 8 |
| `eg1.trig` | Puerta de voz | Puerta externa o cruce del LFO | 6 |
| `eg2.trig` | Puerta de voz | Puerta externa o cruce del LFO | 6 |
| `sh.in` | Ruido blanco | Audio o control para muestrear, salvo la propia salida | 12 |
| `sh.clk` | Pulso del LFO | Puerta o cruce del LFO | 6 |
| `arp.step` | Reloj interno o del DAW | Puerta o cruce del LFO, salvo la salida del propio arpegiador | 5 |

**Resultado en vacío.** 17 salidas por 11 entradas dan 187 pares. Se admiten 87. Se rechazan 98 por tipo y dos por conexión a sí mismos. Este recuento cubre cables individuales. Una combinación de cables puede cerrar un ciclo aunque cada cable sea admisible por separado.

## Reglas al editar

1. Una salida puede alimentar varios destinos. Una entrada admite un solo cable. Sustituirlo requiere una operación explícita.
2. En las entradas de disparo solo se convierten las señales continuas `lfo` y `lfo.inv`. El banco usa umbrales de 0,6 para activar y 0,2 para rearmar. La salida rectangular del LFO ya es una puerta.
3. Rechazar cualquier ciclo externo sin una ruta de retardo definida. Por ejemplo, `vco1 → sh.in` y `sh → pitch.cv` forman un ciclo. El banco lo rechaza en ambos órdenes y conserva el cable anterior. La realimentación interna del eco es independiente del panel.
4. Validar el estado propuesto completo antes de aplicarlo. Un identificador inválido o una entrada ocupada dejan intacta la última configuración válida. Para el motor en tiempo real falta probar la transición entre dos configuraciones sin saltos audibles.

### Primera prueba de interpretación propuesta

Conectar `arp.gate → sh.clk` y `sh → lp.cv`. Dejar libre `sh.in` para que muestree ruido blanco. Ajustar la profundidad de modulación del paso bajo por encima de cero. Cada flanco ascendente del arpegiador debe capturar una sola muestra. Entre flancos el valor permanece fijo. Al retirar el segundo cable se recupera el control interno del filtro.

## Correcciones para el próximo frontal

- Separar **HP AUDIO** de **HP CV**, y **LP AUDIO** de **LP CV**. Mostrar la ruta que se va a sustituir antes de conectar.
- Rotular **ARP STEP IN** y **ARP GATE OUT** para diferenciar el avance de paso de la duración de la puerta.
- Añadir tomas de entrada y reloj de S&H, distinguir los dos ruidos y dar acceso a la profundidad de modulación. El panel dibujado tiene 15 tomas y el contrato experimental requiere 28. El plano anterior ensaya una distribución en la misma superficie.
- Revisar la colocación del portamento, el anillo, la entrada externa y el recorrido por orden de pulsación. Conservar HOLD visible junto al encendido del arpegiador.
- Distinguir entradas y salidas también por forma o texto. La lectura del estado debe seguir siendo posible sin distinguir el color de los cables.

Estas modificaciones son propuestas de ingeniería. [La maqueta publicada](images/lab-s20-concepto-02.png) se conserva intacta como referencia de diseño.
