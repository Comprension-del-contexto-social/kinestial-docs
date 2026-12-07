# Kinestial: Contexto y estado del proyecto

**Ramo:** ICC710 Comprensión del Contexto Social 2026, UFRO. Prof. Jorge Hochstetter
**Problemática:** N.º 2: Uso de sensores para rehabilitación. Enfoque **general de traumatismos**, no oncológico.
**Equipo:** Daniel Palma, Rocío Pérez y Fernando Jélvez
**Última actualización:** 15 de octubre de 2026

> **Fuente de verdad de los requerimientos:** `requerimientos.md`. Cualquier contradicción entre este documento y aquel se resuelve a favor de aquel.
>
> **Advertencia de vigencia:** el contenido refleja el estado al 15 de octubre de 2026. Lo avanzado después de esa fecha no está registrado aquí.

---

## 1. Qué es Kinestial

Plataforma web multiinstitución para el seguimiento cuantitativo del rango de movimiento en procesos de rehabilitación.

**El problema.** La evaluación del rango de movimiento depende hoy de la observación visual o del goniómetro manual: una medición por sesión, dependiente de la pericia del evaluador, que informa el ángulo máximo alcanzado pero no el punto del recorrido donde aparece la dificultad.

**La solución.** Captura continua del movimiento mediante estimación de poses por cámara, complementada con un sensor inercial que aporta velocidad y tiempo. El sistema consolida el historial, señala los tramos de dificultad y da soporte a la conclusión clínica que el especialista comunica al paciente.

**Modelo de negocio.** Se vende acceso a una institución que inscribe a sus especialistas, o a un especialista que registra a sus pacientes. El paciente accede solo si fue inscrito.

---

## 2. Organización del equipo

| Integrante | Rol |
|---|---|
| **Daniel Palma** | Tech lead e integración. Arquitectura, stack, contrato de integración, calidad de código, representación 2D en frontend |
| **Fernando Jélvez** | Backend y hardware. Sensores, algoritmos, procesamiento, contrato de API, modelo de datos |
| **Rocío Pérez** | Frontend e investigación clínica. Diseño visual, interfaz, estadísticas kinesiológicas |

Rotación de coordinación: Daniel (iteración 1) → Fernando (iteración 2) → Rocío (iteración 3). Rota la coordinación; las capas técnicas se mantienen.

---

## 3. Decisiones vigentes

Tomadas tras la validación con la contraparte del 5 de octubre. El detalle está en `decisiones.md`.

| # | Decisión |
|---|---|
| D1 | **El centro del producto es la revisión posterior**, no el biofeedback en vivo. La sesión en vivo es instrumento de captura; el visualizador existe para explicarle después al paciente dónde estuvo la dificultad y a qué rango se apunta. Nadie mira la pantalla durante el ejercicio. |
| D2 | **Uso secundario de datos para investigación: fuera de alcance.** |
| D3 | **Margen de error: ±5°**, ajustable según el rendimiento del estimador de pose. |
| D4 | **Equipos interdisciplinarios se resuelven vía notas:** cada profesional aporta notas, aisladas o adheridas a las del encargado, identificadas por especialidad. |
| D5 | Parámetros de trazabilidad: los define el modelo de datos. |
| D6 | RNF-05: dos minutos para configurar e iniciar sesión. |
| D7 | **El acelerómetro se conserva.** El enunciado lo exige y cumple el propósito de medir velocidad y tiempo. |
| D8 | **No se almacena video.** El sistema guarda la serie de puntos corporales y la reconstrucción geométrica derivada: segmentos, vértices y ángulos, sin imagen de la persona. |

---

## 4. Arquitectura

**Captura.** Dos instrumentos complementarios:

| Dispositivo | Pertenece a | Aporta |
|---|---|---|
| Cámara (webcam, teléfono por red local, o cámara de profundidad) | El especialista | Ángulo articular por estimación de poses |
| Sensor inercial | El paciente | Velocidad, tiempo, detección de movimiento |

La estimación de poses se ejecuta **en el dispositivo de captura**; al sistema llega únicamente la serie de puntos corporales. El movimiento observado se contrasta contra un esqueleto base que representa el objetivo.

**Middleware.** El sensor no se conecta directo a una plataforma web: hace falta un puente. Criterio de diseño: procesar lo máximo posible en el dispositivo y enviar telemetría, sin dejar de conservar los datos crudos.

**Stack.** Backend único en Spring Boot. Web en Astro con isla interactiva. Monorepo `firmware/ backend/ web/`. Representación **2D sin WebGL**; Three.js quedó descartado.

**Multiinstitución.** Los datos de un paciente son accesibles solo dentro de la institución que los generó. La única transferencia posible es una exportación explícita generada por un especialista.

---

## 5. Modelo de datos

Estructura acordada (el detalle está en `modelo-datos.md`):

```
Institución
Profesional ──< Vínculo >── Institución
Paciente ──1── Especialista encargado
Encargado ──N── Especialistas adyacentes
Sesión ── serie de puntos, serie inercial, reconstrucción geométrica, métricas
Configuración clínica ── autor + fecha + notificación a los demás
Conclusión clínica ── autor + especialidad + fecha
```

La cuenta pertenece a la persona; el vínculo pertenece a la institución. Revocar un vínculo suspende el acceso sin eliminar la cuenta ni alterar la autoría de las conclusiones ya registradas.

**Acceso.** Un solo inicio de sesión para ambos roles: RUT y contraseña, con el rol resuelto por la cuenta. Activación mediante credencial de un solo uso entregada presencialmente, con vigencia de siete días.

---

## 6. Evidencia del contexto social

Cifras verificadas, con sus límites de alcance.

- **Prevalencia de discapacidad (III ENDISC 2022):** 17,6% de la población adulta nacional, más de 2,7 millones de personas. La Araucanía 22%, Los Ríos 19,5%, Antofagasta 8,1%. Concentrada en los quintiles I y II.
- **Dependencia:** en La Araucanía, 70,7% de los adultos con discapacidad de 60 años y más. **Es cifra regional, no nacional**; el dato nacional equivalente es 9,8% de la población adulta en situación de dependencia.
- **Listas de espera:** 2.134.000 personas por consulta nueva de especialidad (3.er trimestre 2025). Es lista No GES de especialidad médica, **no de kinesiología**: se usa como contexto de saturación del sistema.
- **Adherencia:** no adherencia al ejercicio domiciliario estimada hasta en 50%, sin instrumento validado para medirla.
- **Validez de IMU frente a goniómetro:** ICC entre 0,87 y 0,99, límites de acuerdo bajo 9°; dispositivos de bajo costo reportan error máximo inferior a 5° contra captura óptica.
- **Marco legal:** Ley 21.719 de Protección de Datos Personales.

---

## 7. Prototipo

Figma: https://www.figma.com/design/isv5ZU2hHAerd3Dnc3egjS/

La especificación de pantallas y los casos de uso están en `casos-de-uso.md`.
