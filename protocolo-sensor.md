# Kinestial: Protocolo del sensor inercial

**Versión:** 1, 7 de diciembre de 2026
**Estado:** vigente para el prototipo del Avance 3. Los cambios se registran como ADR en `adr/`.

Describe cómo se comunican el sensor, el middleware y el navegador (`arquitectura.md`, sección 2). El firmware y el middleware viven en `kinestial-backend`, carpeta `sensor`.

## 1. Hardware

- Una placa con USB y una unidad inercial de 6 ejes (acelerómetro y giroscopio). Sirve, por ejemplo, un ESP32 o un Arduino con un módulo MPU-6050. La placa concreta la elige el responsable de hardware: basta con que cumpla este protocolo.
- Conexión por cable USB al equipo del especialista, que también la alimenta. Un cable de 2 m o más permite que el paciente se mueva. La conexión inalámbrica queda fuera del prototipo.
- El sensor se fija con una banda elástica al segmento que se mueve: la pierna, bajo la rodilla, para la flexión de rodilla; el antebrazo para la flexión de codo; el brazo para los movimientos de hombro.
- Rangos sugeridos: ±4 g para el acelerómetro y ±500 °/s para el giroscopio.

## 2. Firmware y middleware (USB)

Puerto serie a 115200 baudios. Texto, un mensaje por línea, con los campos separados por comas.

| Mensaje del firmware | Formato | Cuándo |
|---|---|---|
| Muestra | `M,<ms>,<ax>,<ay>,<az>,<gx>,<gy>,<gz>,<mov>` | 50 veces por segundo |
| Listo | `E,LISTO` | Al encender |
| Calibración | `C,VALIDA` o `C,FALLIDA,MOVIMIENTO` | Al terminar una calibración |

- `ms`: milisegundos desde que se encendió la placa (`millis()`).
- `ax`, `ay`, `az`: aceleración en m/s², con dos decimales.
- `gx`, `gy`, `gz`: velocidad angular en °/s, con dos decimales y el sesgo ya restado.
- `mov`: `1` si el módulo de la velocidad angular supera 10 °/s, y `0` si no.

El middleware envía `CAL` para iniciar una calibración. El firmware lee el giroscopio durante 2 s. Si en algún eje la diferencia entre la lectura mayor y la menor supera 5 °/s, el sensor se movió: responde `C,FALLIDA,MOVIMIENTO` y conserva el sesgo anterior. Si no, guarda el promedio de cada eje como sesgo y responde `C,VALIDA`.

## 3. Middleware y navegador (WebSocket)

El middleware escucha en `ws://127.0.0.1:8765` y atiende a un navegador a la vez. Los mensajes van en JSON.

| Mensaje | Sentido | Ejemplo |
|---|---|---|
| Estado | Middleware a navegador | `{ "tipo": "estado", "sensor": "conectado" }` |
| Muestra | Middleware a navegador | `{ "tipo": "muestra", "ms": 183245, "acel": [0.12, 9.71, 0.2], "giro": [0.4, -12.3, 0.1], "mov": false }` |
| Resultado de la calibración | Middleware a navegador | `{ "tipo": "calibracion", "resultado": "fallida", "causa": "MOVIMIENTO" }` |
| Pedido de calibración | Navegador a middleware | `{ "tipo": "calibrar" }` |

- El estado (`conectado` o `desconectado`) se envía cuando se conecta el navegador y cada vez que cambia. Si el sensor se desconecta, el middleware intenta abrir el puerto de nuevo cada 2 s.
- El navegador marca cada muestra con su propio reloj al recibirla (`arquitectura.md`, sección 4.6). El campo `ms` sirve para detectar muestras perdidas: entre dos muestras seguidas debería haber unos 20 ms.
- Si pasan más de 500 ms sin muestras durante la captura, P-07 muestra "Se perdió la señal del sensor" y la cámara sigue midiendo.
- La causa `MOVIMIENTO` se muestra en P-06 como "El sensor se movió durante la calibración".

## 4. Puesta en marcha

```bash
cd kinestial-backend/sensor/middleware
pip install pyserial websockets
python middleware.py                          # usa la placa si hay una sola conectada
python middleware.py --puerto /dev/ttyUSB0    # en Windows, por ejemplo COM3
```

## 5. Prueba de sincronía (RF-03)

RF-03 exige que las dos series compartan una base temporal con una desviación máxima de 100 ms. Como el navegador marca ambas con su reloj, queda por medir cuánto tarda cada camino en llegar a él.

1. Fijar el sensor en el antebrazo y ubicar la cámara de lado, como para la flexión de codo.
2. Hacer 10 flexiones rápidas, con una detención marcada al final de cada una.
3. En cada flexión, comparar el instante de mayor velocidad angular según la cámara, calculada sin suavizar, con el de mayor velocidad del giroscopio. La diferencia es el retraso de la cámara respecto del sensor.
4. Informar el promedio y el máximo de las 10 diferencias. Con 15 fotogramas y 50 muestras por segundo, cada diferencia puede errar en unos 40 ms; por eso se promedian.
5. Si el retraso supera 100 ms pero es estable, se registra como corrección del retraso de la cámara (`arquitectura.md`, sección 4.7), con una versión nueva del algoritmo, y se repite la prueba.
