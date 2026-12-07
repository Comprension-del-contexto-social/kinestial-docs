# Kinestial: Casos de uso y especificación de pantallas

**Versión 2**, 15 de octubre de 2026
Alineado con los 11 RF y 8 RNF de `requerimientos.md` y con las decisiones D1 a D8 de `decisiones.md`.

---

## 1. Actores

| Actor | Rol en los casos de uso |
|---|---|
| **Especialista** | Inscribe pacientes, prepara y ejecuta sesiones, redacta conclusiones. De cualquier disciplina. |
| **Especialista encargado** | Titular del seguimiento de un paciente, en relación uno a uno. Asigna adyacentes. |
| **Especialista adyacente** | Accede al seguimiento de los pacientes del encargado y aporta notas desde su especialidad. |
| **Paciente** | Ejecuta el movimiento y consulta su panel. No administra. |
| **Sistema** | Captura, calcula, consolida y presenta. No interpreta. |

---

## 2. Casos de uso

### CU-01. Registrar paciente y habilitar su acceso
**Actores:** Especialista encargado, Sistema. **Cubre:** RF-01

**Precondición:** el especialista tiene sesión iniciada y vínculo activo con la institución.

**Flujo principal**
1. El especialista selecciona la creación de un nuevo paciente.
2. Ingresa datos de identificación, contexto clínico y articulación en tratamiento.
3. El sistema genera un identificador interno y lo asocia a la ficha.
4. El especialista registra el consentimiento informado, que incluye el uso de cámara durante las sesiones, con fecha, modalidad y titular.
5. El sistema genera una credencial de activación de un solo uso con vigencia de siete días.
6. El especialista entrega la credencial al paciente de forma presencial.

**Alternativos**
- 4.a. Sin consentimiento otorgado → la ficha se crea en ese estado y toda captura queda bloqueada.
- 4.b. Consentimiento otorgado por tercero → se registra su identidad y vínculo.
- 5.a. La credencial caduca sin usarse → el especialista genera una nueva.

**Postcondición:** existe una ficha con identificador interno; los registros de movimiento se asocian a ese identificador.

---

### CU-02. Activar cuenta y acceder a la plataforma
**Actores:** Paciente, Especialista, Sistema. **Cubre:** RF-01. **Restringe:** RNF-03

**Flujo principal**
1. El usuario ingresa su RUT y la credencial de activación.
2. El sistema valida la credencial y solicita definir una clave propia.
3. El usuario la define y confirma.
4. El sistema invalida la credencial y habilita la cuenta.
5. En accesos posteriores, el usuario ingresa con RUT y clave.
6. El sistema resuelve el rol desde la cuenta y presenta la vista correspondiente.

**Alternativos**
- 2.a. Credencial inválida o caducada → se rechaza el intento; el usuario solicita una nueva.
- 5.a. Credenciales incorrectas → mensaje genérico, sin revelar si el identificador existe.
- 5.b. Intentos excedidos → cuenta bloqueada; la habilita el especialista.
- 6.a. El especialista tiene vínculos con más de una institución → selector de institución **después** de autenticar.

**Postcondición:** el usuario accede solo a lo que su rol habilita.

---

### CU-03. Preparar y calibrar la sesión
**Actores:** Especialista, Sistema. **Cubre:** RF-02. **Restringe:** RNF-05

**Precondición:** paciente con consentimiento registrado; dispositivo de captura y sensor inercial disponibles.

**Flujo principal**
1. El especialista abre la ficha e inicia una nueva sesión.
2. El sistema precarga la configuración de la sesión anterior.
3. El especialista confirma o modifica articulación, movimiento, repeticiones y parámetros de captura.
4. Define o confirma el rango objetivo que constituye el criterio de alta.
5. Vincula el dispositivo de captura: cámara conectada al equipo o teléfono por red local.
6. Posiciona el dispositivo, valida el encuadre del segmento corporal y coloca el sensor inercial.
7. El sistema calibra ambos instrumentos e informa el resultado.
8. El sistema habilita el inicio de la captura.

**Alternativos**
- 2.a. Sin sesiones previas → configuración sin precargar.
- 5.a. El dispositivo no establece conexión → se informa y se indica el procedimiento de vinculación; el inicio sigue deshabilitado.
- 7.a. Calibración fallida → se indica la causa probable y se permite reintentar.

**Postcondición:** sesión configurada, dispositivo vinculado y ambos instrumentos calibrados.

---

### CU-04. Ejecutar la sesión de medición
**Actores:** Especialista, Paciente, Sistema. **Cubre:** RF-03, RF-04, RF-05, RF-06. **Restringe:** RNF-01, RNF-02, RNF-03, RNF-04, RNF-07

**Flujo principal**
1. El especialista inicia la captura.
2. El paciente ejecuta el movimiento bajo su guía.
3. El sistema captura el ángulo articular por estimación de poses y la velocidad por sensor inercial, sincronizando ambas series.
4. El sistema representa el movimiento en dos dimensiones y acompaña todo valor angular de su rango de incertidumbre.
5. El sistema identifica y señala los tramos que cumplen la definición de tramo de dificultad.
6. El especialista finaliza la captura.
7. El sistema calcula las métricas agregadas y almacena la sesión con la serie de puntos, la serie inercial y la reconstrucción geométrica.
8. El sistema registra fecha, articulación, movimiento, versión del algoritmo y especialista responsable.

**Alternativos**
- 3.a. Pérdida de señal de un instrumento → se advierte, se marca el tramo y se permite reanudar.
- 3.b. El dispositivo de captura interrumpe la transmisión → se conserva la serie inercial y se reanuda la estimación al restablecerse.
- 3.c. Pérdida de conectividad → la captura continúa en local y se sincroniza después.
- 6.a. Interrupción anticipada → la sesión se almacena señalada como incompleta.

**Postcondición:** sesión almacenada. No existe registro de video en el sistema.

---

### CU-05. Revisar la evolución del paciente
**Actores:** Especialista, Sistema. **Cubre:** RF-07. **Restringe:** RNF-01, RNF-08

**Precondición:** al menos dos sesiones almacenadas.

**Flujo principal**
1. El especialista accede a la evolución del paciente.
2. El sistema presenta la comparación de métricas del periodo, con su banda de incertidumbre.
3. Rotula cada variación según el cambio mínimo detectable, informando "sin cambio detectable" cuando corresponda.
4. Contrasta las mediciones contra el rango objetivo.
5. Señala estancamientos o retrocesos sostenidos, indicando el umbral configurado que los originó.
6. Presenta las notas registradas en el periodo.

**Alternativos**
- 1.a. Una sola sesión → se presenta esa sesión y se informa que la comparación requiere dos.
- 4.a. Rango objetivo alcanzado en dos sesiones consecutivas → el sistema informa el cumplimiento del criterio de alta.

---

### CU-06. Registrar y publicar la conclusión clínica
**Actores:** Especialista, Sistema. **Cubre:** RF-08. **Restringe:** RNF-05, RNF-06

**Flujo principal**
1. El especialista selecciona el registro de una conclusión desde la evolución.
2. El sistema presenta los campos de redacción, **sin contenido previo ni texto sugerido**.
3. El especialista redacta en lenguaje dirigido al paciente y las indicaciones para el periodo siguiente.
4. Indica si la conclusión es aislada o adherida a la del encargado.
5. El sistema previsualiza cómo la verá el paciente, con la evidencia que la acompaña.
6. El especialista publica.
7. El sistema la registra con autor, especialidad y fecha, y la publica en el panel del paciente.

**Alternativos**
- 6.a. Guardado como borrador → no aparece en el panel del paciente.

---

### CU-07. Consultar el panel del paciente
**Actores:** Paciente, Sistema. **Cubre:** RF-08, RF-09. **Restringe:** RNF-04, RNF-06

**Flujo principal**
1. El paciente accede a su panel.
2. El sistema presenta primero la conclusión más reciente del encargado, con autor, especialidad y fecha.
3. Presenta las conclusiones de los adyacentes del periodo, identificadas por especialidad.
4. Presenta la evidencia objetiva que las respalda.
5. Presenta el indicador de adherencia del periodo vigente.
6. El paciente consulta el historial de conclusiones anteriores.

**Alternativos**
- 2.a. Sin conclusiones publicadas → se presentan las mediciones y se informa que aún no hay comentarios profesionales.
- 5.a. Indicador de adherencia desactivado → el bloque no se presenta.

---

### CU-08. Gestionar especialistas adyacentes
**Actores:** Especialista encargado, Sistema. **Cubre:** RF-10. **Restringe:** RNF-03, RNF-07

**Flujo principal**
1. El encargado accede a la gestión de su equipo.
2. Selecciona un especialista de la institución y lo asigna como adyacente.
3. El sistema habilita su acceso al seguimiento de los pacientes del encargado.
4. El sistema registra la asignación con autor y fecha.

**Alternativos**
- 2.a. El especialista no tiene vínculo activo con la institución → la asignación se impide.
- 4.a. Revocación → el acceso se retira de inmediato y las conclusiones ya registradas se conservan sin alteración.

---

### CU-09. Ajustar la configuración clínica y notificar
**Actores:** Especialista, Sistema, Especialistas vinculados. **Cubre:** RF-11. **Restringe:** RNF-07, RNF-08

**Flujo principal**
1. El especialista accede a la configuración clínica del paciente.
2. Modifica umbrales de estancamiento o retroceso, objetivo de adherencia o rango objetivo.
3. El sistema registra la configuración con autor y fecha.
4. El sistema notifica a los demás especialistas vinculados, indicando autor, fecha y parámetro modificado.
5. Los notificados pueden solicitar la revisión de la modificación.

**Alternativos**
- 2.a. Desactivación del indicador de adherencia → deja de presentarse en el panel del paciente y se notifica.
- 5.a. Solicitud de revisión → el sistema la registra y la comunica al autor del cambio.

---

## 3. Inventario de pantallas

| ID | Pantalla | Rol | Casos de uso |
|---|---|---|---|
| P-01 | Acceso | Ambos | CU-02 |
| P-02 | Activación de cuenta | Ambos | CU-02 |
| P-03 | Listado de pacientes | Especialista | entrada general |
| P-04 | Registro de paciente y consentimiento | Especialista | CU-01 |
| P-05 | Bloqueo por consentimiento faltante | Especialista | CU-01 alt. |
| P-06 | Preparación, vinculación y calibración | Especialista | CU-03 |
| P-07 | Sesión en vivo | Especialista | CU-04 |
| P-08 | Resumen de sesión | Especialista | CU-04 |
| P-09 | Evolución del paciente | Especialista | CU-05 |
| P-10 | Registro de conclusión clínica | Especialista | CU-06 |
| P-11 | Panel del paciente: Inicio | Paciente | CU-07 |
| P-12 | Panel del paciente: Mi progreso | Paciente | CU-07 |
| P-13 | Gestión de especialistas adyacentes | Encargado | CU-08 |
| P-14 | Configuración clínica y notificaciones | Especialista | CU-09 |

**Flujo principal a conectar en el prototipo:**
P-01 → P-03 → P-06 → P-07 → P-08 → P-09 → P-10 → P-11
**Ramas:** P-03 → P-04 → P-05; P-03 → P-13; P-09 → P-14

---

## 4. Trazabilidad requerimiento → pantalla

| RF | Pantallas que lo materializan |
|---|---|
| RF-01 | P-04, P-05, P-02 |
| RF-02 | P-06 |
| RF-03 | P-07 |
| RF-04 | P-07, P-08, P-09 |
| RF-05 | P-07, P-08 |
| RF-06 | P-08 |
| RF-07 | P-09 |
| RF-08 | P-10, P-11, P-12 |
| RF-09 | P-11 |
| RF-10 | P-13 |
| RF-11 | P-14 |

---

## 5. Especificación de las pantallas clave

### P-06. Preparación, vinculación y calibración
Dos pasos en una vista, para sostener el límite de dos minutos.

**Configuración:** articulación, movimiento, repeticiones, parámetros, rango objetivo. Precargada desde la sesión anterior, con distintivo visible.
**Instrumentos:** vinculación del dispositivo de captura con vista de encuadre, estado del sensor inercial, acción de calibrar y resultado.

**Estados:** dispositivo no vinculado, vinculado sin calibrar, calibrando, calibración válida, calibración fallida con causa.

El inicio permanece deshabilitado hasta que ambos instrumentos estén calibrados y el encuadre validado.

---

### P-07. Sesión en vivo
Por D1 **ya no es la pantalla insignia**. Es instrumento de captura y control, de factura sobria.

- Reconstrucción geométrica del movimiento en 2D, sin WebGL.
- Arco recorrido con los tramos de dificultad señalados.
- Medidor angular con su rango de incertidumbre siempre visible.
- Repetición actual sobre el total y tiempo transcurrido.
- Controles grandes: el especialista los opera de pie y a distancia.

**Estados:** lista para iniciar, capturando, señal perdida, sin conectividad, pausada.

**Reglas:** los tramos de dificultad **no se marcan en rojo**: se marcan en azul con etiqueta descriptiva. El valor angular nunca aparece sin su rango.

---

### P-09. Evolución del paciente
La pantalla de mayor peso tras D1.

- Gráfico de evolución con banda de incertidumbre dibujada.
- Comparación contra la medición basal y contra el rango objetivo.
- Tabla de sesiones; las variaciones bajo el cambio mínimo detectable se rotulan "sin cambio detectable".
- Alertas de estancamiento o retroceso, con el umbral visible y acceso a ajustarlo.
- Notas del periodo, de todos los especialistas tratantes.
- Acción primaria: registrar conclusión.

---

### P-10. Registro de conclusión clínica
Panel lateral sobre P-09.

- Dos campos guiados y breves: qué se observó, qué trabajar hasta la próxima sesión.
- Selector: conclusión aislada o adherida a la del encargado.
- Previsualización de lo que verá el paciente.
- Acciones: guardar borrador, publicar.

**Lo que esta pantalla no tiene:** ninguna sugerencia de texto, plantilla automática ni resumen generado. Los campos vacíos son el argumento de RNF-06.

---

### P-11. Panel del paciente: Inicio
Sin WebGL, tipografía grande, lenguaje llano.

| Jerarquía | Contenido |
|---|---|
| 1 | **Conclusión del especialista encargado**: texto grande, con autor, especialidad y fecha |
| 2 | **Notas de los adyacentes** del periodo, asociadas a la anterior, cada una con su especialidad |
| 3 | **Indicaciones hasta la próxima sesión** |
| 4 | **Evidencia:** evolución del ángulo con banda de incertidumbre, y última medición con su rango |
| 5 | **Adherencia** del periodo |

El orden importa más que el contenido: la conclusión arriba y el gráfico debajo es lo que hace del panel un canal de comunicación clínica y no un tablero de rendimiento.

**Estados:** sin conclusiones, con conclusión del encargado, con notas de varios especialistas, adherencia desactivada.

---

## 6. Sistema visual

**Contraste medido sobre blanco.** Los tres colores de marca son para pintar, no para escribir:

| Color | Contraste | Uso |
|---|---|---|
| `#50ECCA` menta | 1.48:1 | Relleno y acento. Nunca texto |
| `#50EC7C` verde | 1.54:1 | Relleno. Nunca texto |
| `#50C0EC` azul | 2.08:1 | Relleno. Nunca texto |
| `#216F5E` | 6.00:1 | Texto de marca ✓ |
| `#134A3E` | 10.11:1 | Texto destacado ✓ |
| `#2C718C` | 5.46:1 | Texto informativo y series de datos ✓ |
| `#616463` | 5.98:1 | Texto secundario ✓ |
| `#222323` | 15.76:1 | Texto principal ✓ |

Sobre el fondo `#EEF1F0` todos bajan cerca de un 12%: `#216F5E` queda en 5.28 y `#2C718C` en 4.80, ambos aún sobre el mínimo de 4.5.

**Prohibición semántica.** No usar verde para "mejora" ni rojo para "retroceso" en nada que vea el paciente: esa codificación es interpretación, y la interpretación la hace el especialista (RNF-06).

**Tipografía.** Vista profesional 16 px base. **Vista del paciente 18 px base, 20 px para la conclusión clínica.** Mínimo absoluto 16 px en el panel del paciente (RNF-04).

**Forma.** Radio de tarjeta 16, botón 10, campo 8. Escala de 8 px. Área táctil mínima 44 × 44.

**Componentes críticos:** "Valor con incertidumbre" y "Chip de variación" con su estado *sin cambio detectable* existen como componentes propios para que ningún número se dibuje suelto. Es RNF-01 garantizado desde el diseño.

---

## 7. Nota sobre las maquetas renderizadas

Las ocho pantallas renderizadas el 1 de octubre sirven como referencia visual de la paleta, la tipografía y la composición. Dos cosas quedaron desactualizadas en ellas: la sesión en vivo aparece como pantalla insignia, lo que D1 revirtió, y el panel del paciente muestra una sola conclusión de una sola persona, sin la estructura multiprofesional de D4.
