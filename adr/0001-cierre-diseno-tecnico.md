# ADR 0001: Cierre del diseño técnico del prototipo

**Fecha:** 7 de diciembre de 2026
**Estado:** aceptada

## Contexto

La primera versión de la arquitectura, del modelo de datos y del contrato de API dejó puntos sin resolver: cómo se usa la referencia de pose objetivo, de dónde sale la velocidad de los tramos de dificultad, contra qué sesión se mide un retroceso, cómo llegaría la imagen de un teléfono, cómo se sincronizan cámara y sensor, cómo se ejercen los derechos sobre los datos personales y dónde vive el texto libre, entre otros. Tampoco existía un protocolo para el sensor. El paro del 19 de octubre al 2 de diciembre dejó poco tiempo para resolverlos en conjunto, y la Fase 3, en que se construye el prototipo, dura tres semanas.

## Decisión

Se adopta la versión 1 de `arquitectura.md`, `modelo-datos.md`, `contrato-api.md` y `protocolo-sensor.md`. Cuando la especificación admitía más de una lectura, se eligió la más simple que cumple los criterios de verificación de `requerimientos.md`. Las decisiones concretas son estas:

### Alcance

| N.º | Decisión | Alternativa descartada y motivo |
|---|---|---|
| T1 | El prototipo se construye en dos prioridades: primero el flujo principal, P-01 a P-12 (`arquitectura.md`, sección 1) | Construir todo lo especificado: no cabe en tres semanas |

### Captura

| N.º | Decisión | Alternativa descartada y motivo |
|---|---|---|
| T2 | Cámara web conectada al equipo del especialista | Teléfono por red local: exige un canal propio, WebRTC o WebSocket con TLS dentro de la red de la clínica. Tampoco sirve una aplicación que convierta el teléfono en cámara web, porque el video viajaría por la red y la estimación no correría en el dispositivo que capta la imagen |
| T3 | MediaPipe Pose Landmarker, modelo *lite*, en CPU | YOLO-Pose: necesita un motor de inferencia aparte en el navegador y tiene menos ejemplos para web. El modo GPU de MediaPipe usa WebGL (RNF-04) |
| T4 | Canvas 2D para la reconstrucción y Chart.js para los gráficos | SVG dibujado a mano: más trabajo para animar 15 fotogramas por segundo |
| T5 | El módulo de medición corre en el navegador y sus métricas son las oficiales; el backend guarda y compara | Recalcular en el backend: obligaría a mantener la misma fórmula en JavaScript, para la vista en vivo, y en Java, con resultados idénticos |
| T6 | La sesión se envía completa al finalizar, con un identificador generado por el navegador y una copia en IndexedDB hasta que el backend la recibe | Envío continuo por WebSocket, con cola sin conexión y claves de idempotencia: más piezas para el mismo resultado, y nadie revisa los datos durante la sesión (D1) |
| T7 | Un solo reloj, el del navegador, para cámara y sensor | Sincronizar relojes con mensajes de ida y vuelta: innecesario si ambas series llegan al mismo equipo |
| T8 | La velocidad de los tramos de dificultad sale de la serie de la cámara | Giroscopio: mide el giro del segmento y no el de la articulación, y dejaría los tramos dependiendo del sensor |
| T9 | La referencia de pose objetivo es el rango objetivo, dibujado sobre la reconstrucción (`arquitectura.md`, sección 4.4) | Guardar un esqueleto de referencia por paciente: la definición de tramo de dificultad no lo usa, y registrarlo agrega un paso a la consulta |
| T10 | Los puntos de la cara se descartan en el navegador | Guardar los 33 puntos: los de la cara no se usan, y su geometría podría ayudar a identificar a la persona |
| T11 | Middleware en Python que reenvía el sensor por un WebSocket local | Leer el puerto USB desde el navegador (Web Serial): solo funciona en navegadores basados en Chromium |
| T12 | Sin sensor no se puede iniciar, salvo con un modo para desarrollo y demostraciones (`arquitectura.md`, sección 4.6) | Exigir siempre el sensor: una falla del hardware dejaría sin demostración todo el flujo |

### Comparación entre sesiones

| N.º | Decisión | Alternativa descartada y motivo |
|---|---|---|
| T13 | Estancamiento y retroceso sostenido se miden contra la sesión anterior al grupo evaluado; la basal es solo una referencia en el gráfico | Comparar cada sesión con la inmediatamente anterior: una mejora lenta, de 4° por sesión, se marcaría como estancamiento. Comparar con la basal: no detecta una disminución que llega después de una mejora |
| T14 | Solo las sesiones completas entran en variaciones, avisos y rango objetivo; todas cuentan para la adherencia | Usar todas: una sesión incompleta puede no registrar el ángulo máximo real |
| T15 | La señal perdida, para decidir si una sesión es completa, se mide en la cámara | Sumar también los cortes del sensor: las comparaciones usan el ángulo, y los cortes del sensor se informan aparte |
| T16 | El rango objetivo se da por alcanzado con una tolerancia de 5° en cada límite | Exigir el valor exacto: en extensión completa la medición nunca baja de 0°, y una diferencia menor que la incertidumbre no es detectable (RNF-01) |
| T17 | Cada ficha sigue un movimiento | Varios movimientos por paciente, con rangos objetivo propios: complica la configuración y la evolución |

### Datos

| N.º | Decisión | Alternativa descartada y motivo |
|---|---|---|
| T18 | `movimiento` guarda solo las sesiones; conclusiones, configuración y notificaciones van en `identidad` | Conclusiones en `movimiento`: su texto libre puede nombrar al paciente. La configuración y las notificaciones se consultan junto con la ficha |
| T19 | Series en columnas `jsonb` | Archivos binarios comprimidos: más trabajo para uno o dos MB por sesión, que PostgreSQL ya comprime |
| T20 | Un solo usuario de base de datos para ambos esquemas | Un usuario por esquema: protege más, pero complica la evolución y el panel, que cruzan ambos esquemas. Queda para un despliegue real |
| T21 | El rol sale de los datos de la cuenta: con vínculo activo es especialista y con ficha es paciente | Un campo de rol fijo: podría contradecir a los vínculos |
| T22 | Los adyacentes se asocian al encargado (RF-10, CU-08) | Asignarlos por paciente, como en la versión anterior del Figma |
| T23 | Cualquier especialista del paciente puede cambiar su configuración clínica, y los demás reciben la notificación | Solo el encargado: CU-09 no limita quién la cambia, y RF-11 existe para que los demás revisen el cambio |

### Seguridad y datos personales

| N.º | Decisión | Alternativa descartada y motivo |
|---|---|---|
| T24 | Sesión de servidor con cookie y token CSRF | JWT: más piezas, y un token no se puede anular antes de que venza sin agregar otro mecanismo |
| T25 | La cuenta bloqueada recibe el mismo 401 que una contraseña incorrecta | Código 423: revela que el RUT existe |
| T26 | Los derechos de la Ley 21.719 son operaciones del encargado sobre la ficha, y la supresión borra todos los datos del paciente | Un flujo de solicitudes con estados y plazos: más trabajo sin ganancia para el prototipo. Anonimizar en vez de borrar: conservar esos datos solo serviría para un uso secundario, que D2 dejó fuera |
| T27 | Exportación en JSON, con una vista imprimible en la web | PDF generado en el servidor: una biblioteca más para algo que el navegador ya imprime |
| T28 | El registro de accesos lo consulta solo el encargado | Un rol administrativo: el prototipo no lo tiene |

### Organización del código

| N.º | Decisión | Alternativa descartada y motivo |
|---|---|---|
| T29 | Firmware y middleware en `kinestial-backend`, carpeta `sensor` | Un cuarto repositorio: es poco código y tiene el mismo responsable que el backend |
| T30 | Astro en modo estático; cada isla pide sus datos a la API | Astro con servidor (SSR): agrega un servidor Node entre la web y el backend |

## Consecuencias

- Los cuatro documentos dejan de ser borradores, y el prototipo se construye sobre ellos.
- Lo que la prueba de concepto puede cambiar: el margen de ±5°, la frecuencia de la cámara, la corrección del retraso entre cámara y sensor, la ventana de suavizado y el comportamiento de los tramos de dificultad al inicio y al final del arco. Cada ajuste sube la versión del algoritmo.
- Lo que el prototipo no resuelve y habría que revisar antes de usarlo con pacientes reales: TLS y despliegue en red, un usuario de base de datos por esquema, los plazos de conservación de datos clínicos frente a la supresión, el teléfono como dispositivo de captura, y las personas con más de un rol o atendidas en más de una institución.
- Un cambio a cualquiera de estas decisiones se registra en un ADR nuevo, que indica qué decisión reemplaza.
