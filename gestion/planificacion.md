# Kinestial: Planificación y cronograma

**Versión:** 5, 7 de diciembre de 2026
**Responsable:** Daniel Palma (coordinación)

Esta planificación se reconstruyó el 3 de diciembre de 2026, al terminar el paro federado que suspendió las actividades desde la segunda mitad de octubre hasta el 2 de diciembre. Sus fechas siguen la planificación del curso que se publicó en el campus virtual después del paro. Se distingue lo **ejecutado**, cuyas fechas se pueden comprobar en los documentos del proyecto, de lo **planificado** desde la reanudación. El seguimiento diario de las tareas se lleva en el tablero de GitHub Projects de la organización.

## 1. Hitos del curso

| Fecha | Hito | Estado |
|---|---|---|
| 25/09/2026 | Avance 1: propuesta, maquetas y repositorio | Entregado |
| 02/10/2026 | Actividad 5: validación y refinamiento de requerimientos | Entregada |
| 16/10/2026 | Actividad 6: especificación de requerimientos y prototipo en Figma | Entregada |
| 19/10/2026 al 02/12/2026 | Paro federado, sin actividades | |
| 07/12/2026 | Informe de avance y estado del proyecto | Pendiente |
| 18/12/2026 | Avance 2: presentación de la propuesta final, requerimientos y Figma | Pendiente |
| 08/01/2027 | Avance 3: presentación del prototipo final y entrega de la documentación | Pendiente |

## 2. Vista general del semestre

```mermaid
gantt
    title Vista general del semestre
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Curso
    Avance 1                                :milestone, done, c1, 2026-09-25, 0d
    Informe de avance                       :milestone, c2, 2026-12-07, 0d
    Avance 2                                :milestone, crit, c3, 2026-12-18, 0d
    Avance 3                                :milestone, c4, 2027-01-08, 0d
    section Proyecto
    Fase 1, validación y especificación     :done, f1, 2026-09-26, 2026-10-17
    Paro federado                           :f0, 2026-10-19, 2026-12-03
    Fase 2, recuperación                    :active, f2, 2026-12-03, 2026-12-19
    Fase 3, construcción                    :f3, 2026-12-21, 2027-01-09
```

## 3. Fase 1: lo ejecutado antes del paro

```mermaid
gantt
    title Fase 1. Validación y especificación (ejecutado)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Curso
    Avance 1                                    :milestone, done, h0, 2026-09-25, 0d
    Actividad 5                                 :milestone, done, h2, 2026-10-02, 0d
    Actividad 6                                 :milestone, done, h6, 2026-10-16, 0d
    section Diseño
    Maquetas de referencia (8 pantallas)        :done, h1, 2026-10-01, 1d
    section Contraparte
    Reunión de validación                       :milestone, done, h3, 2026-10-05, 0d
    Registro de cambios y decisiones D1 a D8    :done, h4, 2026-10-06, 4d
    section Especificación
    Casos de uso v2 y documento de contexto     :done, h5, 2026-10-10, 6d
```

## 4. Fase 2: recuperación hasta el Avance 2

Desde el 10 de diciembre, Daniel Palma trabaja a distancia. Por eso las diapositivas y el guion del Avance 2 quedan listos antes de esa fecha. Cada avance lo expone un integrante distinto: Daniel Palma expuso el Avance 1, Rocío Pérez expone el Avance 2 y Fernando Jélvez, el Avance 3.

```mermaid
gantt
    title Fase 2. Recuperación hasta el Avance 2 (planificado)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Coordinación
    Diagnóstico del estado y de la rúbrica          :done, r1, 2026-12-03, 1d
    Repositorio de documentación y tablero          :done, r3, 2026-12-04, 4d
    section Contraparte
    Acta de la reunión del 5/10                     :done, r5, 2026-12-04, 1d
    section Diseño técnico
    Cerrar el diseño técnico del prototipo          :done, r6, 2026-12-04, 4d
    section Informe de avance
    Redacción por secciones                         :r7, 2026-12-07, 1d
    Ensamblaje, anexos y revisión                   :r8, 2026-12-07, 1d
    Entrega del informe                             :milestone, crit, r9, 2026-12-07, 0d
    section Prototipo
    Figma, bloque A (reglas y pantallas existentes) :r10, 2026-12-04, 6d
    Figma, bloque B (pantallas nuevas)              :r11, after r10, 2d
    section Avance 2
    Diapositivas y guion                            :r12, 2026-12-08, 2d
    Capturas del Figma final en las diapositivas    :r13, 2026-12-12, 5d
    Ensayo de la exposición                         :r14, 2026-12-17, 1d
    Exposición del Avance 2                         :milestone, crit, r15, 2026-12-18, 0d
```

## 5. Detalle de tareas

| ID | Tarea | Responsable | Inicio | Fin | Depende de | Estado | Evidencia |
|---|---|---|---|---|---|---|---|
| h0 | Avance 1: propuesta, maquetas y repositorio | Equipo | 25/09 | 25/09 | | Hecho | Entrega del Avance 1 |
| h1 | Maquetas de referencia (8 pantallas) | Rocío Pérez | 01/10 | 01/10 | h0 | Hecho | `docs/casos-de-uso.md`, sección 7 |
| h2 | Actividad 5: validación y refinamiento de requerimientos | Equipo | 02/10 | 02/10 | h0 | Hecho | Informe de la Actividad 5 |
| h3 | Reunión de validación con la contraparte | Daniel Palma | 05/10 | 05/10 | h2 | Hecho | Acta (r5) |
| h4 | Registro de cambios y decisiones D1 a D8 | Daniel Palma | 06/10 | 09/10 | h3 | Hecho | `docs/decisiones.md` |
| h5 | Casos de uso v2 y documento de contexto | Daniel Palma | 10/10 | 15/10 | h4 | Hecho | `docs/casos-de-uso.md`, `docs/contexto.md` |
| h6 | Actividad 6: especificación de requerimientos y prototipo en Figma | Equipo (Figma: Rocío Pérez) | 16/10 | 16/10 | h4, h5 | Entregado; el Figma se aparta de la especificación | `docs/requerimientos.md`, `docs/figma/` |
| | Paro federado | | 19/10 | 02/12 | | | |
| r1 | Diagnóstico del estado del proyecto y de la rúbrica | Daniel Palma | 03/12 | 03/12 | | Hecho | Este documento |
| r3 | Repositorio de documentación y tablero en GitHub | Daniel Palma | 04/12 | 07/12 | r1 | Hecho | Repositorio `kinestial-docs` y tablero de la organización |
| r5 | Acta de la reunión del 5/10 | Daniel Palma | 04/12 | 04/12 | h3 | Hecho | `docs/actas/2026-10-05-acta-contraparte.md` |
| r6 | Cerrar el diseño técnico del prototipo: arquitectura, modelo de datos, contrato de API y protocolo del sensor | Daniel Palma | 04/12 | 07/12 | r1 | Hecho | `docs/adr/0001-cierre-diseno-tecnico.md` |
| r7 | Redacción del informe por secciones | Equipo | 07/12 | 07/12 | r1 | Pendiente | `docs/informe/` |
| r8 | Ensamblaje, anexos y revisión del informe | Daniel Palma | 07/12 | 07/12 | r5, r7 | Pendiente | `docs/informe/` |
| r9 | **Entrega del informe de avance** | Daniel Palma | 07/12 | 07/12 | r8 | Pendiente | Informe en PDF |
| r10 | Correcciones del Figma, bloque A | Rocío Pérez | 04/12 | 09/12 | r1 | Pendiente | Archivo de Figma |
| r11 | Correcciones del Figma, bloque B | Rocío Pérez | 10/12 | 11/12 | r10 | Pendiente | Archivo de Figma |
| r12 | Diapositivas y guion del Avance 2 | Daniel Palma | 08/12 | 09/12 | r9 | Pendiente | Archivo de la presentación |
| r13 | Capturas del Figma final en las diapositivas | Rocío Pérez | 12/12 | 16/12 | r11, r12 | Pendiente | Archivo de la presentación |
| r14 | Ensayo de la exposición | Equipo (Daniel Palma a distancia) | 17/12 | 17/12 | r13 | Pendiente | |
| r15 | **Exposición del Avance 2** | Rocío Pérez | 18/12 | 18/12 | r14 | Pendiente | |

## 6. Fase 3: construcción (21 de diciembre al 8 de enero)

La fase termina con el Avance 3, el 8 de enero de 2027. El alcance del prototipo, en dos prioridades, está en `docs/arquitectura.md`, sección 1, y las tareas se detallan en el tablero después del Avance 2. El plazo es corto: incluye los feriados del 25 de diciembre y del 1 de enero, y la evaluación teórica 3 del 4 de enero. Daniel Palma participa a distancia durante toda la fase.

| Tarea | Responsable |
|---|---|
| Prueba de concepto de la estimación de poses contra un goniómetro (validar el margen de ±5° y la frecuencia de la cámara) | Daniel Palma |
| Firmware del sensor y middleware puente según `docs/protocolo-sensor.md`, con su prueba de sincronía | Fernando Jélvez |
| Backend (Spring Boot) de prioridad 1, según `docs/modelo-datos.md` y `docs/contrato-api.md` | Fernando Jélvez |
| Frontend (Astro): sistema de diseño, componentes, vistas e isla de captura | Daniel Palma |
| Documentación final para el Avance 3 | Equipo |
| Exposición del Avance 3 | Fernando Jélvez |

## 7. Riesgos

| Riesgo | Efecto | Mitigación |
|---|---|---|
| El coordinador está fuera de Chile desde el 10 de diciembre hasta marzo | No puede asistir a las exposiciones ni a reuniones presenciales | Diapositivas y guion del Avance 2 listos antes del 10/12. Rocío Pérez expone el Avance 2 y Fernando Jélvez, el Avance 3. La coordinación sigue por GitHub y Discord, y Daniel Palma participa en los ensayos por videollamada |
| Tareas asignadas que no reciben respuesta | Atraso en entregables con fecha fija | Plazos cortos con punto de control. Si un plazo vence sin avance, la tarea se reasigna y el cambio queda registrado en el tablero |
| El margen de ±5° no está validado | El RNF-01 podría no cumplirse | Prueba de concepto al inicio de la Fase 3 |
| La Fase 3 dura tres semanas, con dos feriados y una evaluación | El prototipo final podría quedar incompleto | El alcance se ordena en dos prioridades (`docs/arquitectura.md`, sección 1), y la segunda se aborda solo con la primera terminada |

## 8. Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1 | 03/12/2026 | Línea base reconstruida tras el paro |
| 2 | 03/12/2026 | Se incorpora la planificación del curso actualizada (Avance 2 el 18/12 y Avance 3 el 08/01/2027) y el plan se extiende hasta la exposición |
| 3 | 04/12/2026 | Se confirman las fechas de la Fase 1. Se quita la revisión del Figma con la contraparte. La preparación del Avance 2 se ajusta al viaje del coordinador: diapositivas antes del 10/12 y exposición a cargo de Rocío Pérez. Se renumeran las tareas r6 a r15 |
| 4 | 07/12/2026 | Se quitan las tareas r2 (la reunión de equipo no se realizó; las tareas se asignaron directamente) y r4. La redacción y el ensamblaje del informe se concentran el 07/12, y los anexos de diseño técnico van como borradores sin validar. El repositorio y el tablero quedan creados (r3) |
| 5 | 07/12/2026 | La tarea r6 se reasigna a Daniel Palma, que cierra el diseño técnico del prototipo: versión 1 de la arquitectura, el modelo de datos y el contrato de API, protocolo del sensor y ADR 0001. El alcance de la Fase 3 queda definido en la arquitectura |
