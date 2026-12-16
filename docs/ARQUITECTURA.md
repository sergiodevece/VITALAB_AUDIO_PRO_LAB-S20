# Arquitectura del LAB-S20

[LAB-S20](../README.md) · Propuesta 01 · 15 de diciembre de 2026

**Objetivo de interpretación.** Poder mantener un grupo de teclas con HOLD, soltar las manos y cambiar la articulación y el color mediante filtros y cables. El sonido directo permanece centrado. La anchura se crea en los ecos.

El diseño musical y la identidad del frontal son el punto de partida. Las decisiones técnicas de esta página son propuestas comprobables. El [ensayo E01](ENSAYO-E01.md) identifica la parte que ya ha pasado por un banco numérico.

## 1. Recorrido sin cables

```mermaid
flowchart TD
    K["Teclado o MIDI"] --> A["Arpegiador o paso directo"]
    A --> N["Prioridad de nota y portamento"]
    A --> E["Envolventes"]
    N --> O["VCO 1 y VCO 2"]
    O --> M["Mezclador"]
    R["Ruido"] --> M
    M --> H["Paso alto"]
    H --> L["Paso bajo"]
    L --> V["VCA"]
    E --> V
    E -.-> L
    V --> D["Señal directa"]
    V --> T["Eco de cinta L y R"]
    D --> S["Mezcla y nivel de salida"]
    T --> S
    S --> Y["Estéreo"]
```

La línea discontinua representa modulación con profundidad ajustable. En el recorrido inicial la profundidad es cero. Una única voz puede recibir un grupo de teclas del arpegiador. El motor calcula una sola altura en cada instante. Las repeticiones de notas anteriores pueden seguir presentes en el eco.

La entrada externa tiene un recorrido aparte. En E06, la entrada opcional del navegador alimenta un seguidor de envolvente, un detector de disparo y una salida de audio para el panel. El usuario decide si emplea el audio, sus señales de control o ambos. Sin bus disponible, el generador interno tiene que seguir funcionando.

## 2. Decisiones y alternativas

| Decisión propuesta | Motivo y compromiso | Cómo contrastarla |
| --- | --- | --- |
| A01 · Una voz con prioridad de última tecla y retorno a la anterior | Permite ligar dos pulsaciones sin perder la nota que sigue mantenida. Se necesita distinguir teclado físico, memoria del arpegiador y voz activa. | Solapar dos teclas y soltarlas en ambos órdenes. Repetir con HOLD, pedal y parada. |
| A02 · Dos filtros con estado propio, HP antes de LP | Un único paso banda impediría controlar la resonancia de cada borde y experimentar con los cortes cruzados. La no linealidad puede hacer audible el orden. | F01–F04 en [E01](ENSAYO-E01.md). Comparar las dos etapas también por separado. |
| A03 · Panel con rutas internas y sustitución explícita por destino | Permite tocar sin cables y recuperar la ruta inicial al retirar uno. La entrada de audio y la de modulación tienen nombres diferentes. | [Contrato de conexiones](PANEL.md) y pruebas P01–P02. |
| A04 · Estéreo después del VCA | El ataque conserva su posición cuando se abre el eco. El ajuste de anchura solo afecta a las repeticiones. | D01 con impulso, mezcla seca, anchura cero y separación completa. |
| A05 · Núcleo C++20 separado del editor y del anfitrión | Hace posible medir cada módulo sin abrir un DAW. JUCE es candidato para el adaptador y el editor. Su versión y los formatos se fijarán al integrar. | Repetir el mismo ensayo con y sin adaptador. Validar cada formato en su entorno. |

## 3. Qué se busca en el sonido

**Osciladores.** Probar selección de forma, afinación relativa, ancho de pulso y modulación en anillo. Mezclar ruido blanco o rosa con nivel propio. La elección del método antialias requiere medir las formas discontinuas y la modulación en registro agudo.

**Filtros.** Tomar la primera familia de filtros del MS-20 como referencia de carácter. Comparar cómo cambia el nivel al aumentar PEAK, cómo rompe el sonido y qué ocurre al acercar ambos cortes. Dejar que la frecuencia del paso alto supere la del paso bajo. El modelo lineal de trabajo permite medir atenuación, fase y ganancia. La topología definitiva, la saturación dentro de la realimentación y la autooscilación siguen abiertas.

**Envolventes.** La imagen presenta dos ADSR idénticas. Para comparar con el instrumento de referencia proponemos ensayar EG1 con retardo, ataque y relajación, y EG2 con mantenimiento temporal, ataque, caída, sostenido y relajación. El tiempo de mantenimiento de EG2 es independiente del botón HOLD del arpegiador. La decisión afecta a la rotulación y al número de mandos.

**Eco de cinta.** Dos lecturas de una misma memoria circular, con mezcla directa común. Partir de tiempos fijos y añadir después tiempo libre o sincronizado, interpolación al mover TIME, pérdida de agudos por vuelta, saturación, fluctuación lenta y rápida, y realimentación acotada. Escuchar cada incorporación a nivel igualado. El ensayo D01 solo cubre la separación de las lecturas. El [prototipo E04](ENSAYO-E04.md) usa un búfer por canal para permitir que cada cabezal realimente al otro con una señal distinta. El banco de escucha arranca con el efecto activo para oírlo desde la primera pulsación. La propuesta de arranque en seco para una sesión nueva se mantiene en revisión.

## 4. Interpretación y reloj

| Acción | Comportamiento propuesto |
| --- | --- |
| ARP apagado | Las teclas alimentan directamente la voz. La última tecla válida tiene prioridad. |
| Activar ARP | Tomar las teclas físicas actuales. Mantener el grupo separado de la nota que suena. |
| Activar HOLD | Conservar el grupo al soltar todas las teclas. La primera pulsación posterior inicia un grupo nuevo. |
| Desactivar HOLD | Conservar únicamente las teclas que siguen pulsadas. Si no queda ninguna, liberar la voz. |
| Detener transporte | Cancelar eventos pendientes y vaciar teclas y grupo memorizado. Conservar el ajuste de HOLD y permitir la cola del eco. |
| Parada de emergencia | Liberar voz y eventos, vaciar el eco sin bloqueo y volver a un estado conocido. |

El [prototipo E05](ENSAYO-E05.md) recorre las teclas del intérprete en cinco órdenes y de una a cuatro octavas. GATE determina la duración de cada pulsación. SWING retrasa el segundo paso de cada pareja y conserva la duración total a tempo constante. El reloj interno puede tomar una copia del tempo de la cinta. Los mandos del arpegiador dejan intactos los parámetros de los dos cabezales.

El procesador sitúa los pasos y cierres de puerta dentro de cada bloque con precisión de una muestra. Las acciones externas se aplican cuando el motor recibe los mensajes. E05 comprueba la sustitución de grupos, las fuentes duplicadas y el tempo fraccionario. Quedan por validar el pedal y la prioridad de las órdenes simultáneas de transporte.

En [E06](ENSAYO-E06.md), un cable en ARP STEP sustituye el reloj interno. La sincronización con el transporte de un anfitrión se reserva para la integración futura. La parada de emergencia deberá prevalecer sobre cualquier disparo que coincida en la misma muestra.

## 5. Integración y memoria de sesión

- **Control.** El editor envía cambios por identificador estable. Cada cable conserva origen, destino y, cuando proceda, profundidad. El color es una preferencia visual.
- **Motor.** Preparar memoria, líneas de retardo y tablas fuera del hilo de audio. Validar cada modificación de rutas antes del intercambio. Publicar una configuración completa al borde de bloque y devolver la anterior al hilo de control para su retirada. Evitar asignaciones, esperas, destrucciones, acceso a archivos y registro de texto en el procesamiento.
- **Anfitrión.** Consumir los eventos en su posición dentro del bloque y admitir bloques variables, vacíos y mayores que el valor orientativo. Si el bloque supera el espacio reservado, dividirlo conservando estado y posiciones.
- **Recuperación.** Versionar los parámetros y las rutas. No restaurar teclas pulsadas, disparos, memoria de HOLD ni el contenido del eco. Ante datos incoherentes, rechazar la carga completa y preservar el último estado válido. El prototipo E06 arranca sin cables y con la cinta de E05 activa. El estado inicial en el anfitrión sigue pendiente de decisión.

Se propone comenzar la integración en macOS sobre Apple Silicon. Evaluar AU, VST3 y aplicación autónoma por separado. El banco actual funciona fuera del anfitrión.

## Referencias

- [Korg · Arquitectura y revisiones de los filtros del MS-20](https://www.korg.com/es/products/synthesizers/ms_20mini/page_1.php). Referencia de interacción y carácter.
- [Korg · Especificaciones de envolventes, módulos y conexiones](https://www.korg.com/es/products/synthesizers/ms_20mini/page_2.php). Permiten contrastar la maqueta con el hardware.
- [Andrew Simper · Filtro de variables de estado mediante integración trapezoidal](https://cytomic.com/files/dsp/SvfLinearTrapOptimised2.pdf). Base matemática de la referencia lineal.
- [JUCE · AudioProcessor](https://docs.juce.com/master/classjuce_1_1AudioProcessor.html). Contrato del adaptador candidato para eventos y bloques de tamaño variable.
