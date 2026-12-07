# Kinestial: Arquitectura técnica

**Versión:** 1, 7 de diciembre de 2026
**Estado:** vigente para el prototipo del Avance 3. Los cambios se registran como ADR en `adr/`.

Este documento, junto con `modelo-datos.md`, `contrato-api.md` y `protocolo-sensor.md`, describe cómo se construye el prototipo. Lo que el sistema debe hacer está en `requerimientos.md`, que manda en caso de diferencia. Las decisiones que cerraron este diseño, con las alternativas descartadas, están en `adr/0001-cierre-diseno-tecnico.md`.

## 1. Alcance del prototipo

El prototipo se construye en la Fase 3, entre el 21 de diciembre y el 8 de enero: tres semanas con dos feriados y una evaluación del curso. Por eso el trabajo se ordena en dos prioridades, y la segunda se aborda solo cuando la primera está terminada.

**Prioridad 1, el flujo principal (P-01 a P-12).** Acceso y activación de cuenta, listado y registro de pacientes con consentimiento, preparación y calibración, captura, resumen de la sesión, evolución, conclusión clínica y panel del paciente con su historial. Cubre de RF-01 a RF-09. La configuración clínica parte con los valores iniciales de la sección 4.7, y el rango objetivo se define en P-06.

**Prioridad 2.** Especialistas adyacentes (P-13, RF-10), edición de la configuración clínica con notificaciones (P-14, RF-11), consulta del registro de accesos, operaciones sobre los datos personales (exportar, corregir, revocar el consentimiento y suprimir), bloqueo por intentos fallidos y selector de institución.

**Fuera del prototipo:**

- Teléfono por red local y cámara de profundidad como dispositivo de captura. Se usa una cámara web conectada al equipo del especialista, integrada o USB, idealmente sobre un trípode.
- Sesiones domiciliarias: la adherencia cuenta solo las sesiones hechas en consulta.
- Varios movimientos por paciente: cada ficha sigue un movimiento, por ejemplo la flexión de la rodilla derecha.
- Una persona que es especialista y paciente a la vez, y un paciente atendido en dos instituciones.
- Alta de instituciones y especialistas desde la interfaz: se cargan como datos de ejemplo.
- Notificaciones por correo y despliegue en un servidor: el prototipo corre en un solo equipo.

## 2. Componentes

```mermaid
flowchart LR
    subgraph Consulta["Equipo del especialista"]
        CAM["Cámara web"]
        NAV["Navegador: web Astro e isla de captura"]
        MW["Middleware local (Python)"]
        SEN["Sensor inercial (USB)"]
    end
    API["Backend Spring Boot (API REST)"]
    DB[("PostgreSQL: esquemas identidad y movimiento")]
    PAC["Navegador del paciente: panel"]

    CAM -- "imagen, no sale del navegador" --> NAV
    SEN -- "muestras por USB" --> MW
    MW -- "WebSocket local" --> NAV
    NAV -- "puntos, serie inercial, reconstrucción y métricas" --> API
    PAC --> API
    API --> DB
```

| Componente | Qué hace | Dónde vive |
|---|---|---|
| Isla de captura | Corre MediaPipe sobre la imagen de la cámara, calcula el ángulo, dibuja la reconstrucción 2D, cuenta repeticiones, detecta tramos de dificultad y calcula las métricas con el algoritmo de la sección 4. Guarda la sesión en IndexedDB hasta que el backend la recibe. La imagen solo existe en la memoria del navegador mientras se procesa | `kinestial-frontend` |
| Resto de la web | Vistas del especialista y del paciente, sin WebGL. La reconstrucción de P-08 y P-12 usa el mismo código de dibujo que la captura, y los gráficos usan Chart.js, que dibuja en Canvas 2D | `kinestial-frontend` |
| Middleware local | Lee el sensor por USB y reenvía sus muestras al navegador por un WebSocket que solo acepta conexiones del propio equipo | `kinestial-backend`, carpeta `sensor/middleware` |
| Firmware | Muestrea el sensor a 50 Hz, resta el sesgo del giroscopio y marca si hay movimiento | `kinestial-backend`, carpeta `sensor/firmware` |
| Backend | Cuentas, pacientes, consentimiento, configuración clínica, almacenamiento de sesiones, comparación entre sesiones, conclusiones, panel del paciente y registro de accesos | `kinestial-backend` |
| Base de datos | PostgreSQL con dos esquemas separados (`modelo-datos.md`) | Migraciones en `kinestial-backend` |

## 3. Flujo de una sesión

```mermaid
sequenceDiagram
    actor E as Especialista
    participant W as Navegador (isla de captura)
    participant M as Middleware y sensor
    participant B as Backend

    E->>W: Abre la preparación (P-06)
    W->>B: GET ficha del paciente
    B-->>W: Consentimiento, configuración y datos de la última sesión
    Note over W: Sin consentimiento, P-05 bloquea la captura
    E->>W: Confirma los parámetros y el rango objetivo
    W->>B: PUT configuración, solo si cambió el rango objetivo
    E->>W: Calibrar
    W->>M: calibrar
    W->>W: Encuadre y ángulo de reposo durante 2 s
    M-->>W: Calibración del sensor válida o fallida
    E->>W: Iniciar, habilitado solo con ambas calibraciones
    W->>W: Genera el identificador de la sesión
    loop Repeticiones
        W->>W: Puntos, ángulo con ±5° y reconstrucción 2D
        M-->>W: Muestras del sensor a 50 Hz
    end
    E->>W: Finalizar
    W->>W: Métricas y tramos, copia en IndexedDB
    W->>B: PUT de la sesión completa
    B-->>W: Sesión guardada (P-08)
    W->>W: Borra la copia local
```

Si se corta la conexión durante la captura, la medición sigue: el navegador no necesita al backend para medir. Si el envío final falla, la sesión queda en IndexedDB como "pendiente de envío" y se reenvía sola al volver la conexión, o con el botón Reintentar. Como el identificador lo genera el navegador, un reenvío no duplica la sesión. IndexedDB conserva la sesión aunque se cierre el navegador; la página, en cambio, necesita conexión para volver a cargarse. Para preparar una sesión también se necesita conexión, porque el backend verifica el consentimiento.

## 4. Algoritmo de medición, versión 1

### 4.1 Movimientos del prototipo

| Movimiento | Puntos de MediaPipe (izquierdo / derecho) | Ángulo que se informa | Vista de la cámara |
|---|---|---|---|
| Flexión de rodilla | Cadera, rodilla y tobillo (23, 25, 27 / 24, 26, 28) | 180° menos el ángulo interno en la rodilla | Lateral |
| Flexión de codo | Hombro, codo y muñeca (11, 13, 15 / 12, 14, 16) | 180° menos el ángulo interno en el codo | Lateral |
| Flexión de hombro | Cadera, hombro y codo (23, 11, 13 / 24, 12, 14) | Ángulo en el hombro entre el tronco y el brazo | Lateral |
| Abducción de hombro | Cadera, hombro y codo (23, 11, 13 / 24, 12, 14) | Ángulo en el hombro entre el tronco y el brazo | Frontal |

En los cuatro, un ángulo mayor significa más recorrido y la posición de partida queda cerca de 0°.

### 4.2 Calibración

Con el paciente en la posición de partida, la calibración dura 2 s. La cámara queda calibrada si los tres puntos del movimiento son visibles en todos los fotogramas (encuadre válido) y el ángulo varía menos de 10°; el promedio de esos 2 s es el ángulo de reposo. El sensor queda calibrado si permanece quieto en ese lapso (`protocolo-sensor.md`). Si algo falla, P-06 muestra la causa, por ejemplo "El sensor se movió durante la calibración" o "La cadera no es visible".

### 4.3 Cálculo

1. **Puntos corporales.** MediaPipe Pose Landmarker, modelo *lite*, en el navegador y en CPU (el modo GPU de MediaPipe usa WebGL), sobre una imagen de 640 × 480 a 15 fotogramas por segundo. Son valores por defecto: el especialista puede subirlos en P-06 si el equipo lo permite. Se conservan los puntos 11 a 32, de los hombros a los pies, en 2D y con su visibilidad. Los de la cara (0 a 10) no se usan y se descartan en el navegador.
2. **Ángulo.** Se calcula con los tres puntos de la tabla 4.1, después de pasar las coordenadas normalizadas a píxeles (x por el ancho, y por el alto). Un fotograma es válido si los tres puntos tienen visibilidad de al menos 0,5.
3. **Suavizado.** Promedio de los últimos 3 ángulos válidos. Como solo usa fotogramas pasados, da el mismo resultado en vivo y en la revisión (RF-04).
4. **Velocidad angular.** Diferencia entre dos ángulos suavizados consecutivos dividida por el tiempo entre ellos, en grados por segundo.
5. **Repeticiones.** Una repetición empieza cuando el ángulo supera en 15° al de reposo y termina cuando baja de 10° sobre el reposo; la diferencia entre ambos umbrales evita contar dos veces una oscilación cerca del límite. Su fase de ida va desde el último fotograma, antes de que empiece la repetición, en que el ángulo estaba a menos de 5° del reposo, hasta el ángulo máximo de la repetición. Si desde la repetición anterior no hubo ningún fotograma así, la fase parte en el ángulo más bajo de ese intervalo.
6. **Tramos de dificultad.** La definición operacional se aplica al arco de cada repetición, que es su fase de ida, dividido en segmentos de 10° (de 0° a 10°, de 10° a 20°, etc.). Un segmento es tramo de dificultad si el ángulo permanece en él más tiempo que el factor de permanencia (2) multiplicado por la mediana de los tiempos de los demás segmentos de ese arco, o si, dentro de él, la velocidad angular se mantiene bajo el factor de velocidad (0,40) multiplicado por la velocidad media del arco durante al menos 300 ms seguidos. Los tres valores vienen de la configuración clínica del paciente. En los resúmenes, cada segmento marcado aparece con el número de repeticiones en que se detectó, por ejemplo "40° a 50°, en 4 de 10 repeticiones".
7. **Métricas de la sesión.** Ángulo máximo (el mayor de todas las repeticiones), ángulo mínimo (el menor al inicio de las fases de ida), velocidad angular media de las fases de ida, repeticiones detectadas, porcentaje de señal perdida y duración. Con sensor se agregan la velocidad media del sensor (módulo del giroscopio mientras marca movimiento) y el tiempo en movimiento.
8. **Señal perdida.** Suma de los intervalos de más de 200 ms entre dos fotogramas válidos consecutivos, como porcentaje de la duración de la captura. Se mide en la cámara porque las comparaciones entre sesiones usan el ángulo; los cortes del sensor se informan aparte.
9. **Sesión completa.** Repeticiones detectadas iguales o mayores a las indicadas, y señal perdida de 10 % o menos. Si no se cumple, la sesión se guarda como incompleta. Lo calcula el backend al recibir la sesión.
10. **Incertidumbre.** ±5° fija en esta versión (RNF-01). Todo ángulo se guarda y se muestra con ella.

### 4.4 Referencia de pose objetivo (RF-05)

RF-05 pide contrastar el movimiento con una referencia de pose objetivo. En el prototipo esa referencia es el rango objetivo del paciente: la reconstrucción 2D dibuja en trazo claro el segmento móvil en el ángulo del límite superior del rango, y el arco muestra el rango completo. Así se ve la distancia entre la posición alcanzada y la posición objetivo, sin guardar un esqueleto de referencia por paciente. Los tramos de dificultad siguen la definición operacional (sección 4.3, paso 6).

### 4.5 Comparación entre sesiones

La calcula el backend cada vez que se pide la evolución, sobre las sesiones del movimiento que sigue la ficha.

- Solo las sesiones completas entran en las variaciones, los avisos y el rango objetivo, porque una sesión incompleta puede no registrar el ángulo máximo real. Las incompletas aparecen marcadas en la tabla de P-09 y cuentan para la adherencia.
- **Variación.** Diferencia del ángulo máximo con la sesión completa anterior. Es cambio detectable si su valor absoluto es de 5° o más; si no, se informa "Sin cambio detectable". La primera sesión completa es la basal y se dibuja como referencia en el gráfico.
- **Estancamiento.** Se toma como referencia la sesión completa anterior a las últimas N (N = 3 por defecto). Hay estancamiento si el ángulo máximo de cada una de esas N sesiones queda a menos de 5° del de la referencia. Hacen falta N + 1 sesiones completas.
- **Retroceso sostenido.** Con la misma referencia, aplicada a las últimas K sesiones (K = 2 por defecto), hay retroceso sostenido si el ángulo máximo de cada una de ellas queda al menos 5° por debajo del de la referencia.
- **Rango objetivo alcanzado.** En las dos últimas sesiones completas, el arco medido cubre el rango objetivo salvo diferencias menores que la incertidumbre: el ángulo máximo es mayor o igual al límite superior menos 5°, y el mínimo es menor o igual al límite inferior más 5°.
- **Adherencia.** Sesiones realizadas, completas e incompletas, en los últimos 30 días, sobre las sesiones indicadas para ese periodo. Se muestra como "6 de 8 sesiones".

La web muestra estos avisos con redacción descriptiva, sin las palabras "estancamiento" ni "retroceso" (P-09).

### 4.6 Base temporal y sensor

Las dos series usan el reloj del navegador del especialista, en milisegundos desde el inicio de la captura. Cada fotograma toma la hora en que se entrega a MediaPipe, y cada muestra del sensor, la hora en que llega desde el middleware. Como cámara y sensor están conectados al mismo equipo, no hace falta sincronizar relojes. La prueba de concepto mide el retraso entre ambos caminos (RF-03 exige que no supere 100 ms; el procedimiento está en `protocolo-sensor.md`). Si la cámara llega con un retraso estable, se corrige restando ese valor a sus marcas de tiempo.

Sin sensor conectado, P-06 mantiene deshabilitado el inicio (RF-02). Para desarrollo, y para una demostración en que el sensor falle, existe la variable `PUBLIC_SENSOR_OBLIGATORIO=false` del frontend, que permite iniciar solo con la cámara. La sesión queda marcada como sin sensor y sus métricas del sensor quedan vacías. No es el comportamiento normal del sistema.

### 4.7 Parámetros

| Parámetro | Valor | Se ajusta |
|---|---|---|
| Rango objetivo | Lo define el especialista | Por paciente (P-06 y P-14) |
| Sesiones sin cambio para avisar (N) | 3 | Por paciente (P-14) |
| Sesiones con disminución para avisar (K) | 2 | Por paciente (P-14) |
| Factor de permanencia del tramo | 2 | Por paciente, sin pantalla en el prototipo |
| Factor de velocidad del tramo | 0,40 | Por paciente, sin pantalla en el prototipo |
| Duración mínima del tramo | 300 ms | Por paciente, sin pantalla en el prototipo |
| Sesiones indicadas por periodo | 8 | Por paciente (P-14) |
| Largo del periodo de adherencia | 30 días | Por paciente, sin pantalla en el prototipo |
| Adherencia visible para el paciente | Sí | Por paciente (P-14) |
| Resolución y frecuencia de la cámara | 640 × 480, 15 Hz | Por sesión (P-06) |
| Frecuencia del sensor | 50 Hz | Fija |
| Visibilidad mínima de un punto | 0,5 | Fija en la versión 1 |
| Ventana de suavizado | 3 fotogramas | Fija en la versión 1 |
| Umbrales de repetición | 15° para empezar y 10° para terminar, sobre el reposo | Fijos en la versión 1 |
| Corte de señal | Más de 200 ms sin fotograma válido | Fijo en la versión 1 |
| Calibración | 2 s, con variación del ángulo menor a 10° | Fija en la versión 1 |
| Corrección del retraso de la cámara | 0 ms | Fija; se ajusta tras la prueba de concepto |
| Ancho del segmento de tramo | 10° | Fijo (definición operacional) |
| Incertidumbre | ±5° | Fija (RNF-01) |

Cambiar un valor fijo o una fórmula obliga a subir la versión del algoritmo, que se guarda en cada sesión (RNF-07).

## 5. Seguridad y privacidad

- **Sin video (RNF-03, D8).** La imagen de la cámara solo existe en la memoria del navegador mientras MediaPipe la procesa. Ningún componente guarda ni envía fotogramas. La API no tiene campos para imágenes, y el backend rechaza los campos desconocidos (`contrato-api.md`, sección 1).
- **Identidad separada del movimiento (RNF-03).** Hay dos esquemas: `movimiento` no tiene nombres, RUT ni texto libre, y el paciente aparece solo como un código interno aleatorio (`modelo-datos.md`). Tampoco se guardan los puntos de la cara (sección 4.3).
- **Aislamiento entre instituciones (RNF-03).** Cada consulta se filtra por la institución activa de la sesión. Un recurso de otra institución responde igual que uno inexistente (404), para no revelar que existe.
- **Acceso.** Sesión de servidor con Spring Security: cookie `HttpOnly` con `SameSite=Lax` (y `Secure` al desplegar con HTTPS) y token CSRF en las peticiones que modifican datos. Las contraseñas se guardan con BCrypt. La credencial de activación es un valor aleatorio de 32 bytes, guardado como hash, de un solo uso y con vigencia de 7 días; nunca se deriva del RUT. Los errores de acceso usan un mensaje genérico.
- **Middleware.** Escucha solo en `127.0.0.1`, así que no acepta conexiones desde otros equipos. Por él solo pasan los números del sensor.
- **TLS.** En el prototipo todo corre en un equipo y el tráfico no sale de él. RNF-03 exige TLS para todo el tráfico: un despliegue en red pondría la web y el backend detrás de un proxy con HTTPS, por ejemplo Caddy. El prototipo no lo incluye.
- **Registro de accesos (RNF-07).** Cada vez que un especialista abre una ficha, la evolución, una sesión o una exportación, el backend guarda quién, qué paciente, qué acción y cuándo.

## 6. Entorno del prototipo

- PostgreSQL en Docker, levantado con `docker compose` desde `kinestial-backend`.
- Backend Spring Boot con Java 21. Migraciones con Flyway: una crea los esquemas y otra carga datos de ejemplo con nombres ficticios, los mismos del Figma.
- Frontend Astro en modo estático: las páginas se generan al compilar y cada isla pide sus datos a la API desde el navegador. Como Astro no genera una página por paciente, el identificador va como parámetro de consulta (`/paciente?id=...`).
- En desarrollo y en la demostración, el servidor de Astro reenvía `/api` al backend (proxy de Vite). La web y la API comparten origen, y la cookie de sesión funciona sin configurar CORS.
- El modelo de MediaPipe y sus archivos WASM se sirven desde el propio frontend, para que la captura no dependa de internet.
- Middleware en Python 3, con las bibliotecas `pyserial` y `websockets`.

## 7. Validación con la prueba de concepto

La prueba de concepto, al inicio de la Fase 3, mide:

- El error del ángulo contra el goniómetro en los cuatro movimientos. RNF-01 exige que el 95 % de las diferencias quede dentro de ±5°.
- La frecuencia que sostiene MediaPipe en CPU en los computadores del equipo (RF-03).
- El retraso entre cámara y sensor, con la prueba de `protocolo-sensor.md` (RF-03).
- Los tramos de dificultad, con series sintéticas en las pruebas del módulo de medición y con capturas reales: una serie uniforme no marca ninguno y una con una pausa marca el segmento de la pausa (RF-05). Se revisan en especial el inicio y el final del arco, donde el movimiento acelera y frena. Si quedan marcados en casi todas las repeticiones, se informa a la contraparte, porque la definición operacional no distingue esos casos.

Si un resultado no cumple, se informa en el Avance 3 y el parámetro se ajusta con una versión nueva del algoritmo.

## 8. Trazabilidad

| Requerimiento | Dónde se cumple |
|---|---|
| RF-01 | Backend: ficha con código interno, consentimiento y credencial de un solo uso; sin consentimiento no se guardan sesiones. Web: P-02, P-04 y P-05 |
| RF-02 | Isla de captura: precarga, encuadre y calibración de ambos instrumentos, con el inicio bloqueado hasta completarlas (P-06, sección 4.2) |
| RF-03 | Isla de captura y middleware: ambas series con el reloj del navegador (sección 4.6) |
| RF-04 | El mismo código de dibujo en vivo y en revisión, sobre Canvas 2D, con un suavizado que solo usa fotogramas pasados (sección 4.3, paso 3) |
| RF-05 | Tramos de dificultad (sección 4.3, paso 6) y referencia de pose objetivo (sección 4.4) |
| RF-06 | Backend: guarda las series, la reconstrucción, las métricas y los tramos, con los parámetros usados. El módulo de medición los regenera desde la captura (`modelo-datos.md`, sección 4) |
| RF-07 | Backend: variaciones y avisos (sección 4.5). Web: P-09 |
| RF-08 | Backend: conclusiones con autor, especialidad y fecha; los borradores no llegan al panel. Web: P-10, P-11 y P-12 |
| RF-09 | Backend: adherencia (sección 4.5), que se omite si está oculta. Web: P-11 |
| RF-10 | Backend: adyacentes asociados al encargado. Web: P-13 (prioridad 2) |
| RF-11 | Backend: configuración versionada y notificaciones. Web: P-14 (prioridad 2) |
| RNF-01 | ±5° en todo ángulo y "Sin cambio detectable" bajo ese umbral; validación en la prueba de concepto (sección 7) |
| RNF-02 | Medición y dibujo en el mismo navegador, sin ida y vuelta al servidor |
| RNF-03 | Sección 5. Las operaciones sobre datos personales son de prioridad 2, y TLS queda para un despliegue en red |
| RNF-04 | Sin WebGL (Canvas 2D, Chart.js y MediaPipe en CPU); captura sin conexión con reenvío (sección 3); tamaños y contrastes del sistema de diseño |
| RNF-05 | P-06 precargada en una sola vista; P-10 como panel lateral |
| RNF-06 | Campos de conclusión vacíos, avisos descriptivos y sin verde ni rojo |
| RNF-07 | Cada sesión guarda fecha, articulación, movimiento, versión del algoritmo y especialista; registro de accesos |
| RNF-08 | Configuración clínica por paciente, versionada con autor y fecha |
