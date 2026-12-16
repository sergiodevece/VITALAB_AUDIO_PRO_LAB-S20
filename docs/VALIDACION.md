# Qué debe demostrar el LAB-S20

[LAB-S20](../README.md) · [Ensayo E01](ENSAYO-E01.md) · [Ensayo E02](ENSAYO-E02.md) · [Ensayo E03](ENSAYO-E03.md) · [Ensayo E04](ENSAYO-E04.md) · [Ensayo E05](ENSAYO-E05.md) · [Ensayo E06](ENSAYO-E06.md) · [Ensayo E07](ENSAYO-E07.md) · 16 de diciembre de 2026

El prototipo privado E07 permite ensayar la grabación en un HTML independiente. En la primera sesión de E06, el intérprete pudo modificar los cables en directo sin percibir clics, saltos de volumen ni notas retenidas de forma involuntaria. Falta validar la toma real de E07 y su recuperación en el equipo de destino.

## Prioridades del prototipo

| Orden | Comportamiento que debe demostrarse | Criterio y evidencia |
| --- | --- | --- |
| 1 · Nivel y filtros | Controlar la acumulación de energía con ambos filtros resonando | E02 reproduce la sobrecarga de E01 y evalúa alternativas. Repetir con osciladores y modulación reales, conservar el margen mínimo propuesto de 3 dB y medir el coste por bloque en macOS. |
| 2 · Voz sin cables | Tocar, ligar, volver a la tecla anterior y soltar sin dejar notas colgadas | Probar osciladores, ruido, anillo, portamento, envolventes y VCA. Con cola y ruido desactivados, recuperar silencio al terminar la relajación. Verificar cortes cruzados, automatización, alineación de los controles y declaración del retardo de 128 muestras. |
| 3 · Panel | Cambiar conexiones durante una nota sin bloquear el audio | E06 contrasta P01–P02, gestos simulados, retirada y recuperación de cables. La primera escucha durante el recableado fue favorable. Queda medir el coste por bloque en macOS. |
| 4 · Arpegiador | Mantener y reemplazar un grupo, cambiar reloj y parar | E05 cubre los cinco modos, cuatro octavas, GATE, SWING, órdenes de parada, sustitución y liberación de HOLD con reloj interno. Faltan el teclado MIDI físico, las fuentes de reloj externas y el transporte del anfitrión. |
| 5 · Eco | Abrir solo las repeticiones y recuperar el centro al reducir anchura | E04 verifica tiempos fraccionarios, centro, señal seca, decaimiento y parada de emergencia en el banco. Escuchar cambios de tiempo, comprobar la suma mono en el equipo y medir la carga en tiempo real. |
| 6 · Entrada externa | Usar una señal externa como audio o como control del instrumento | Probar ausencia de bus, silencio, seguimiento de amplitud, umbrales de disparo y pérdida de entrada. Comprobar que ninguna ruta externa se activa sola. |
| 7 · Sesión | Guardar, cerrar, reabrir y reconocer el mismo instrumento | Comparar identificadores, valores y cables. Arrancar sin teclas retenidas. Rechazar estados incompletos sin pérdida del ajuste en uso. Repetir con bloques variables y cambios de frecuencia. |
| 8 · Grabación | Capturar la salida estéreo y conservar el final de la toma | E07 comprueba la continuidad de las muestras y el contenedor WAV en el banco. Realizar una toma larga en el navegador de destino, exportar, localizar el archivo, reabrirlo en un DAW y escuchar la cola. |

El primer recorrido de E03 une dos osciladores, el mezclador, dos filtros y el VCA sin cables ni eco. E04 añade dos cabezales y deja que las repeticiones sigan al terminar la envolvente de amplitud. E05 permite conservar las teclas desde el arpegiador. E06 añade la [prueba de muestreo por flancos](PANEL.md) para controlar el filtro desde el arpegiador.

## Puntos de revisión

| Etapa | Estado | Evidencia necesaria para avanzar |
| --- | --- | --- |
| 01 · Arquitectura | En revisión | Revisar el nivel con la voz integrada, el tamaño del panel y las envolventes. Fijar parámetros, presupuesto de CPU, dependencias y plataformas con versiones. |
| 02 · Prototipo | Primera escucha de E06 | Probar E07 durante una interpretación, incluidos cambios de mando y cableado con REC activo, escucha del WAV guardado y comprobación de MIDI físico. |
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
