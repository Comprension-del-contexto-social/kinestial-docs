# Acta de reunión con la contraparte

**Proyecto:** Kinestial
**Curso:** ICC710 Comprensión del Contexto Social, UFRO, 2026

**Fecha:** lunes 5 de octubre de 2026
**Hora:** 10:11 a.m.
**Lugar:** Universidad de La Frontera
**Duración:** 35 minutos
**Asistentes:** profesor Francisco Escobar, contraparte del proyecto, y Daniel Palma, líder técnico del equipo
**Registro:** grabación de audio consensuada para uso interno del equipo

## Objetivo

Presentar la propuesta del proyecto a la contraparte y validar con ella los requerimientos en su versión de ese momento: nueve funcionales y ocho no funcionales.

## Desarrollo

Daniel presentó la propuesta y leyó los requerimientos uno por uno, y la contraparte comentó cada bloque. Entre paréntesis va el minuto de la grabación en que se trata cada tema.

### Propuesta y modelo de negocio

1. La contraparte confirmó que el proyecto aborda la rehabilitación por traumatismos en general y no la problemática oncológica, que corresponde a otro grupo (00:11).
2. La plataforma web se vende a una institución o a un especialista, y el especialista inscribe a sus pacientes y lleva su seguimiento. Ante la pregunta de la contraparte, se aclaró que es una aplicación multitenant y no de marca blanca (01:57).
3. La contraparte advirtió que las instituciones de salud no pueden compartir datos entre sí, como mostró el caso de farmacias e isapres. Las notas, los avances y el seguimiento de un paciente solo pueden salir de una institución mediante una exportación que el profesional genera de forma manual (02:28). El equipo ya lo tenía considerado.
4. Daniel leyó la problemática y el objetivo general del proyecto (04:08).

### Requerimientos funcionales

5. **Visualización en tiempo real.** La contraparte explicó el concepto de *near real-time*: el tiempo real depende de qué tan oportuno debe ser el dato en cada contexto, no de la velocidad. Durante el ejercicio ni el paciente ni el especialista miran el dato, así que el retraso puede ser irrelevante (05:59 a 08:18).
6. **Visualizador.** Lo consideró importante para que el paciente entienda qué movimiento le molesta (08:36). Pidió tener en cuenta que la mejora no suele ser lineal: avanza y luego se estabiliza cerca de un punto óptimo (09:23). Propuso definir ese punto óptimo para cada paciente, de modo que si lo alcanza se pueda considerar listo (10:06). Daniel indicó que corresponde al rango que configura el especialista en el RF-02.
7. **Especialistas por paciente.** El modelo solo consideraba varios pacientes por especialista. La contraparte pidió una relación de muchos a muchos, por los reemplazos y porque un paciente puede tener especialistas complementarios, como kinesiólogo, terapeuta o nutricionista. Un nutricionista, por ejemplo, no revisa el movimiento, pero puede complementar el informe (10:37 a 12:30).
8. **Constancia del paciente.** Daniel planteó eliminar este requerimiento porque no le parecía funcional. La contraparte pidió mantenerlo, reformulado como un indicador de adherencia al tratamiento (13:48 a 14:44).
9. La contraparte aprobó el conjunto de requerimientos funcionales (14:48).

### Requerimientos no funcionales y captura

10. **Margen de error.** Daniel presentó ±10° como valor por confirmar con la contraparte (14:49). La contraparte no fijó una cifra y señaló que, para medir bien, el acelerómetro tiene que complementarse con una cámara (15:44).
11. **Cámara y acelerómetro.** Con un modelo de estimación de poses, la cámara permite comparar la postura del paciente con un esqueleto base que representa el objetivo. El acelerómetro mide la velocidad con que se llega al ángulo y el esfuerzo, por lo que es complementario (16:04 a 18:01).
12. **Equipos.** El sensor es del paciente y la cámara es responsabilidad del especialista (19:08 a 20:45). La cámara puede ser un teléfono en trípode o palo selfie con iluminación, una webcam con cable, un teléfono conectado por wifi o una cámara de profundidad (20:46 a 21:38).
13. **Costo.** En salud el presupuesto no es la restricción principal, pero el bajo costo importa en los centros con menos recursos. La contraparte comparó una clínica privada, como la Alemana, con el consultorio Miraflores: una solución de bajo costo y suficientemente precisa sirve para todos (22:02 a 24:41).
14. Usar la cámara del teléfono desde una plataforma web es viable; existen herramientas web de realidad aumentada (25:23).
15. **Middleware.** El sensor necesita un puente para enviar sus datos a la plataforma web (26:10 a 26:41). Conviene procesar lo máximo posible en el dispositivo, sin dejar de almacenar los datos, porque podrían servir para estudios futuros (26:44 a 27:00). Para controlar los tiempos basta con detectar si hay movimiento o no y contrastarlo con la cámara mediante marcas de tiempo (27:22 a 28:15).
16. **Latencia.** Los 500 ms son un valor generoso, pensado para el peor caso. Como los datos no se miran durante el ejercicio, la latencia no es crítica (28:35 a 30:18).
17. **Protección de datos** según la Ley 21.719: sin observaciones (30:19).
18. **Representación del movimiento.** La contraparte recomendó no complicarse con el 3D, porque el movimiento de cada articulación es bidimensional, incluso el del hombro. Mencionó los gemelos digitales como alternativa (31:14 a 32:20).
19. **Eficiencia clínica y no interpretación:** sin observaciones (32:20 a 33:30).
20. **Trazabilidad.** Los parámetros se definirán junto con el modelo de datos, tema de la clase siguiente de la contraparte (33:45).
21. **Configuración clínica.** Más que restringir quién puede establecerla, importa registrar quién la estableció. Debe haber un encargado por paciente, y los demás especialistas pueden visar la configuración o pedir una corrección (34:20 a 34:48).
22. Daniel propuso que cada paciente tenga un especialista encargado y que este tenga especialistas adyacentes con acceso a sus pacientes. La contraparte lo dejó a criterio del equipo (34:55 a 35:15).

## Acuerdos

Los números de cambio y de decisión remiten a `decisiones.md`; los requerimientos, a `requerimientos.md`.

| N.º | Acuerdo | Dónde quedó |
|---|---|---|
| 1 | Los datos no se comparten entre instituciones y solo salen por una exportación del profesional | Cambio 14; RF-01, RNF-03 |
| 2 | El producto se centra en la revisión posterior de la sesión; la latencia no es crítica y 500 ms es un techo | Cambio 9; D1; RNF-02 |
| 3 | El rango objetivo de cada paciente funciona como criterio de alta | RF-02 |
| 4 | Relación de muchos a muchos entre especialistas y pacientes, con un encargado por paciente y especialistas adyacentes | Cambios 10, 11 y 16; D4; RF-08, RF-10 |
| 5 | Se usa "especialista" en lugar de "kinesiólogo" | Cambio 15 |
| 6 | La constancia se mantiene como indicador de adherencia al tratamiento | RF-09 |
| 7 | La cámara mide el ángulo; el acelerómetro, la velocidad y el tiempo | Cambios 1, 2 y 7; D7 |
| 8 | El sensor es del paciente y la cámara, del especialista | Cambios 3 y 4 |
| 9 | Un middleware conecta el sensor con la web; se procesa en el dispositivo y se conservan los datos | Cambios 5 y 6 |
| 10 | La representación del movimiento es 2D | Cambio 8; RNF-04 |
| 11 | Toda configuración clínica registra quién la estableció, y los demás especialistas pueden pedir una corrección | Cambios 12 y 13; RF-11, RNF-08 |

## Pendientes

- Mostrar el prototipo en Figma a la contraparte (35:17). Quedó para otra reunión, que no se realizó.
- Definir los parámetros de trazabilidad junto con el modelo de datos (33:45). Quedó registrado como D5.
- Fijar el margen de error angular, ya que la contraparte no dio una cifra (14:49).

## Observaciones

Tres decisiones de `decisiones.md` no salen de esta reunión; las tomó el equipo después:

- **D3, margen de error de ±5°.** En la reunión se presentó ±10° y la contraparte no dio una cifra.
- **D2, uso secundario de los datos fuera del alcance del prototipo.** La contraparte sugirió conservar los datos para estudios futuros (27:00). El sistema los conserva, pero el prototipo no los usa con otros fines.
- **D8, no almacenar video.** No se trató en la reunión.
