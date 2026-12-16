# Panel de conexiones

[LAB-S20](../README.md) · [Arquitectura](ARQUITECTURA.md) · [Ensayo E06](ENSAYO-E06.md) · [Tabla de 187 combinaciones](datos/conexiones.csv)

**Una entrada vacía conserva su ruta interna.** Por ejemplo, el paso alto recibe la suma del mezclador. Si se conecta la salida del primer oscilador a la entrada de audio del paso alto, solo ese oscilador llega al filtro. Al retirar el cable vuelve la mezcla previa sin mover ningún potenciómetro.

## Los tres cables del diseño conceptual

| Cable de la maqueta 02 | Identificadores propuestos | Efecto esperado |
| --- | --- | --- |
| Verde · VCO1 OUT → HP IN | `vco1 → hp.audio` | Sustituye la mezcla por el oscilador 1. Para mover el corte conservando la mezcla se usa `hp.cv`. |
| Ámbar · EG1 OUT → VCA CV IN | `eg1 → vca.cv` | EG1 gobierna la amplitud en lugar de EG2. La desconexión devuelve ese papel a EG2. |
| Azul · LFO OUT → ARP GATE IN | `lfo → arp.step` | El cruce ascendente avanza un paso. La histéresis evita repetirlo si la señal oscila cerca del umbral. |

E06 arranca sin cables. El botón MAQUETA conecta los tres de la tabla. El panel del prototipo rotula la entrada de avance del arpegiador como ARP STEP.

## Plano de ocupación

![Propuesta de conexiones con salidas circulares a la izquierda y entradas cuadradas a la derecha](images/panel-e01.svg)

El plano inicial reserva 344 × 404 píxeles, aproximadamente el espacio del panel en la maqueta de 1 585 × 992. Los centros permiten zonas de interacción de 36 × 36 píxeles sin solaparse a esta escala. Se distingue cada salida con un aro y cada entrada con un marco cuadrado. E06 conserva los aros y los marcos en un panel lateral más alto. Las dos columnas dejan una zona libre central para los cables.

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
| `lp.cv` | Corte del mando y profundidad interna de EG1 | Audio o control reemplazan la fuente de modulación | 13 |
| `vca.cv` | EG2 | Sustituye la señal de amplitud, acotada al intervalo de 0 a 1 | 8 |
| `eg1.trig` | Puerta de voz | Puerta externa o cruce del LFO | 6 |
| `eg2.trig` | Puerta de voz | Puerta externa o cruce del LFO | 6 |
| `sh.in` | Ruido blanco | Audio o control para muestrear, salvo la propia salida | 12 |
| `sh.clk` | Pulso del LFO | Puerta o cruce del LFO | 6 |
| `arp.step` | Reloj interno en E06 | Puerta o cruce del LFO, salvo la salida del propio arpegiador | 5 |

**Resultado en vacío.** 17 salidas por 11 entradas dan 187 pares. Se admiten 87. Se rechazan 98 por tipo y dos por conexión a sí mismos. Este recuento cubre cables individuales. Una combinación de cables puede cerrar un ciclo aunque cada cable sea admisible por separado.

## Reglas al editar

1. Una salida puede alimentar varios destinos. Una entrada admite un solo cable. Sustituirlo requiere una operación explícita.
2. En las entradas de disparo solo se convierten las señales continuas `lfo` y `lfo.inv`. El banco usa umbrales de 0,6 para activar y 0,2 para rearmar. La salida rectangular del LFO ya es una puerta.
3. Rechazar cualquier ciclo externo sin una ruta de retardo definida. Por ejemplo, `vco1 → sh.in` y `sh → pitch.cv` forman un ciclo. El banco lo rechaza en ambos órdenes y conserva el cable anterior. La realimentación interna del eco es independiente del panel.
4. Validar el estado propuesto completo antes de aplicarlo. Un identificador inválido o una entrada ocupada dejan intacta la última configuración válida. E06 interpola los niveles de las rutas continuas durante unos 8 ms al tocar. Falta valorar las transiciones por escucha.

### Primera prueba de interpretación

El botón S&H → LP permite conectar `arp.gate → sh.clk` y `sh → lp.cv`. Dejar libre `sh.in` para que muestree ruido blanco. Ajustar la profundidad de modulación del paso bajo por encima de cero. Cada flanco ascendente del arpegiador debe capturar una sola muestra. Entre flancos el valor permanece fijo. Al retirar el segundo cable se recupera el control interno del filtro.

## Manejo del panel en E06

- Una salida redonda y una entrada cuadrada forman un cable. Se puede arrastrar o elegir los dos extremos mediante clics. La interfaz ilumina las tomas compatibles.
- El nombre situado bajo cada entrada identifica la señal que recibe. HP AUDIO y LP AUDIO sustituyen una señal de audio. HP CV y LP CV cambian el corte.
- En la tabla inicial figuraba EG2 como origen del control de LP. La ruta comprobada en E05 usa EG1 para el filtro y EG2 para la amplitud. La tabla actual recoge esa ruta.
- BYPASS conserva el dibujo y devuelve el control a las rutas internas. QUITAR TODO retira los cables. DESHACER permite recuperar el cableado previo.
- El archivo JSON guarda los mandos y las conexiones, incluida la pausa del panel. Al cargar, HOLD y la entrada externa quedan apagados.

La [maqueta publicada](images/lab-s20-concepto-02.png) sigue siendo una referencia visual. Los resultados del instrumento se recogen en el [ensayo E06](ENSAYO-E06.md).
