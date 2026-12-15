# Qué debe demostrar el LAB-S20

[LAB-S20](../README.md) · [Ensayo E01](ENSAYO-E01.md) · [Ensayo E02](ENSAYO-E02.md) · [Ensayo E03](ENSAYO-E03.md) · 15 de diciembre de 2026

El proyecto está en diseño técnico. El primer prototipo privado E03 integra la ruta de filtros D a 4×. Se han verificado el margen y la distorsión en las condiciones de E02. Siguen pendientes la revisión independiente de arquitectura, la integración del instrumento y la escucha.

## Prioridades del prototipo

| Orden | Comportamiento que debe demostrarse | Criterio y evidencia |
| --- | --- | --- |
| 1 · Nivel y filtros | Controlar la acumulación de energía con ambos filtros resonando | E02 reproduce la sobrecarga de E01 y evalúa alternativas. Repetir con osciladores y modulación reales, conservar el margen mínimo propuesto de 3 dB y medir el coste por bloque en macOS. |
| 2 · Voz sin cables | Tocar, ligar, volver a la tecla anterior y soltar sin dejar notas colgadas | Probar osciladores, ruido, anillo, portamento, envolventes y VCA. Con cola y ruido desactivados, recuperar silencio al terminar la relajación. Verificar cortes cruzados, automatización, alineación de los controles y declaración del retardo de 128 muestras. |
| 3 · Panel | Cambiar conexiones durante una nota sin bloquear el audio | Conservar el contrato P01–P02. Medir saltos, probar las rutas restauradas, conexiones rechazadas y reinicio sin bucles. Revisar lectura, arrastre y desmontaje a escala real. |
| 4 · Arpegiador | Mantener y reemplazar un grupo, cambiar reloj y parar | Extender H01 a cinco modos y cuatro octavas. Verificar offsets por muestra, Gate, Swing, tempos fraccionarios, reinicio de transporte, teclado físico y virtual, y estado al desactivar HOLD. |
| 5 · Eco | Abrir solo las repeticiones y recuperar el centro al reducir anchura | Extender D01 a tiempos fraccionarios y móviles. Comparar señal seca, suma mono, decaimiento y realimentación extrema. La parada normal conserva la cola. La de emergencia debe apagarla. |
| 6 · Entrada externa | Usar una señal externa como audio o como control del instrumento | Probar ausencia de bus, silencio, seguimiento de amplitud, umbrales de disparo y pérdida de entrada. Comprobar que ninguna ruta externa se activa sola. |
| 7 · Sesión | Guardar, cerrar, reabrir y reconocer el mismo instrumento | Comparar identificadores, valores y cables. Arrancar sin teclas retenidas. Rechazar estados incompletos sin pérdida del ajuste en uso. Repetir con bloques variables y cambios de frecuencia. |

El primer recorrido de E03 une dos osciladores, el mezclador, dos filtros y el VCA sin cables ni eco. Ha pasado por el banco numérico. Quedan la prueba de interpretación y la escucha. El siguiente recorrido utiliza la [prueba de muestreo por flancos](PANEL.md) para variar el corte con el arpegiador.

## Puntos de revisión

| Etapa | Estado | Evidencia necesaria para avanzar |
| --- | --- | --- |
| 01 · Arquitectura | En revisión | Revisar el nivel con la voz integrada, el tamaño del panel y las envolventes. Fijar parámetros, presupuesto de CPU, dependencias y plataformas con versiones. |
| 02 · Prototipo | Pendiente de escucha | Verificar E03 en un navegador de escritorio, comparar ambos caminos, medir la latencia de interpretación y registrar las conclusiones. |
| 03 · Verificación | Parcial en componentes | Repetición sobre el artefacto exacto, pruebas de tiempo real, memoria y fugas, reapertura de sesión, validadores y carga por formato. |
| 04 · Auditoría | Pendiente | Una revisión técnica separada de la implementación, con reproducción de hallazgos y resolución de los bloqueantes. |
| 05 · Aceptación musical | Pendiente | Prueba humana a nivel igualado y anotación de comportamiento, ergonomía, carácter y limitaciones. |
| 06 · Entrega | Pendiente | Identidad del artefacto, dependencias, avisos, procedimiento de instalación y retirada, y autorización de entrega. |

## Evidencia por formato

Para cada candidato, guardar revisión Git, SHA-256 del paquete y del binario probado, compilador, arquitectura, sistema, anfitrión, formato, frecuencia, bloque y ajuste utilizado. Distinguir resultados de laboratorio, carga real y escucha. Un resultado en un formato solo acredita ese formato y esa revisión.

| Destino propuesto | Comprobación mínima específica |
| --- | --- |
| AU en macOS arm64 | Registro, auval, carga en Logic Pro, automatización, guardado y reapertura. |
| VST3 en macOS arm64 | Validador disponible, carga en un anfitrión compatible con instrumentos, eventos, reproducción y exportación fuera de línea. |
| Aplicación autónoma | Elección de dispositivo y MIDI, cambio de frecuencia, desconexión, recuperación y cierre. |

Un bloqueo, una nota que no se libera, una salida incontrolada, pérdida de estado o una modificación de rutas inválida impiden aceptar el candidato afectado. El resultado numérico de E01 no sustituye estas verificaciones.
