# Kinestial: Cambios tras la validación con la contraparte

**Reunión:** 5 de octubre de 2026. **Emitido:** 9 de octubre
Lista de cambios y decisiones ya tomadas. El detalle está en el acta de la reunión (`actas/2026-10-05-acta-contraparte.md`).

---

## 1. Lo que cambia en la arquitectura

1. **La cámara pasa a ser el instrumento principal de medición.** Estimación de poses (MediaPipe o YOLO). La contraparte dijo que para medir el ángulo articular la cámara es necesaria, no opcional.
2. **El acelerómetro se conserva y cambia de rol.** Pasa a medir velocidad, tiempo y detección de movimiento. Cámara = ángulo. Acelerómetro = velocidad. Complementarios.
3. **La cámara es del especialista; el acelerómetro es del paciente.** El equipamiento de cámara es responsabilidad del centro.
4. **Opciones de cámara, de menor a mayor costo:** teléfono transmitiendo por wifi → webcam con cable → trípode con soporte e iluminación → cámara de profundidad.
5. **Hace falta un middleware.** El sensor no se conecta directo a una web. Hay que construir el puente.
6. **Procesar lo máximo posible en el dispositivo**, enviar telemetría. Pero conservar los datos crudos igual.
7. **Se compara contra un esqueleto base** que representa el objetivo. La diferencia entre la pose observada y ese esqueleto es la métrica.
8. **Adiós 3D. Adiós Three.js.** El movimiento por articulación es 2D. Incluso el hombro, que es rotativo, se mide y representa en dos dimensiones. Opcional: 2.5D desde la vista de cámara.
9. **La latencia deja de ser crítica.** Nadie mira la pantalla durante el ejercicio: ni el especialista, que está guiando, ni el paciente, que está ejecutando. Los 500 ms son un techo pesimista.

## 2. Lo que cambia en el modelo de datos

10. **La relación entre especialista y paciente pasa a ser de muchos a muchos.** Por reemplazos, equipos interdisciplinarios y especialistas complementarios.
11. **Estructura acordada:** cada paciente tiene **un especialista encargado** (1:1). El encargado tiene **especialistas adyacentes** asociados. Los adyacentes ven a los pacientes del encargado.
12. **Toda configuración clínica registra quién la estableció y cuándo.**
13. **Aviso entre especialistas:** si alguien cambia una configuración, los demás quedan notificados y pueden pedir corrección.
14. **Aislamiento entre instituciones:** notas, avances, movimiento y datos guardados no se comparten entre instituciones. La única salida es un informe exportable que genera manualmente el profesional.
15. **Terminología: "especialista", no "kinesiólogo".** En modelo y requerimientos. En la vista del paciente se usa la profesión concreta de quien escribe.
16. **Notas multiprofesional:** cada especialista puede crear notas para el paciente, **aisladas o adheridas a la nota del encargado**, siempre rotuladas con su especialidad.

## 3. Decisiones tomadas

| # | Decisión |
|---|---|
| D1 | **El centro del producto se desplaza a la revisión posterior.** La sesión en vivo deja de ser la pantalla insignia y pasa a ser instrumento de captura. El visualizador existe para explicarle después al paciente dónde estuvo la dificultad y a qué rango hay que llegar. |
| D2 | **Uso secundario de datos: fuera de alcance** para el prototipo y la validación de la propuesta. |
| D3 | **Margen de error: se baja a ±5°**, ajustable según qué tan bien funcione el estimador de pose. No más de ±5°. |
| D4 | **Equipo interdisciplinario: resuelto vía notas.** Cada profesional aporta notas al paciente, aisladas o adheridas a las del encargado, identificadas por especialidad. |
| D5 | **Parámetros de trazabilidad:** los define el modelo de datos. |
| D6 | **RNF-05: dos minutos** para configurar e iniciar sesión. |
| D7 | **El acelerómetro se conserva.** El enunciado lo pide explícitamente y cumple el propósito de medir velocidad y tiempo. |
| D8 | **No se almacena video.** El sistema guarda la serie de puntos corporales y la reconstrucción geométrica derivada: segmentos, vértices y ángulos, sin imagen de la persona. |

## 4. Requerimientos reescritos

Los cambios de esta sección ya están aplicados en `requerimientos.md`, que es la fuente de verdad vigente.

| ID | Qué cambió |
|---|---|
| **RF-01** | Aislamiento entre instituciones, no solo entre pacientes; credencial de activación de un solo uso |
| **RF-02** | El rango objetivo es el **criterio de alta**; se vincula el dispositivo de captura y se calibran ambos instrumentos |
| **RF-08** | Las notas pueden provenir de varios especialistas, aisladas o adheridas a la del encargado, con la especialidad del autor |
| **RF-09** | Deja de ser "constancia": pasa a ser **indicador de adherencia al tratamiento** |
| **RF-10** | Nuevo: asignar y revocar especialistas adyacentes |
| **RF-11** | Nuevo: notificar a los especialistas vinculados la modificación de la configuración clínica |
| **RNF-01** | Margen de error **±5°** en lugar de ±10° |
| **RNF-02** | 500 ms como techo, declarando que la latencia no es restricción crítica |
| **RNF-03** | Absorbe el aislamiento multiinstitución y la cláusula de no almacenamiento de video |
| **RNF-04** | Representación **2D sin WebGL** |
| **RNF-08** | Autoría de la configuración y notificación a los demás especialistas |

## 5. Dos consecuencias que hay que mirar

**El cambio a ±5° arregla un problema que teníamos.** Con ±10°, las diferencias entre sesiones consecutivas (del orden de 2 a 8 grados) caían todas bajo el cambio mínimo detectable, y el historial se llenaba de "sin cambio detectable". Con ±5° buena parte de esas variaciones pasa a ser reportable. El chip "sin cambio detectable" sigue existiendo y sigue siendo necesario, pero deja de ser el estado permanente del sistema.

**Las notas multiprofesional cambian el panel del paciente.** Hasta ahora el panel mostraba una nota, de una persona. Ahora puede mostrar varias, de especialidades distintas, algunas adheridas a otras. Lo razonable es que la del encargado quede arriba y las adyacentes aparezcan asociadas a ella, cada una con su especialidad visible.

---

## Lo que NO cambió

El encuadre del problema, el modelo de negocio y de cuentas, la postura de no interpretación, la protección de datos y la eficiencia clínica pasaron sin observaciones. El problema sigue siendo general de traumatismos, no el oncológico, que es de otro grupo; ya hubo una confusión previa al respecto.
