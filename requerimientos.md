# Kinestial: Especificación de requerimientos

Fuente de verdad del proyecto. Entregado como Actividad 6 de ICC710.
Integrantes: Daniel Palma, Rocío Pérez, Fernando Jélvez.

## Contenido

1. Actores
2. Definiciones operacionales
3. Requerimientos funcionales
4. Requerimientos no funcionales
5. Correspondencia entre requerimientos y problemática social
6. Requerimientos de inclusión y ética

---

## 1. Actores

| Actor | Descripción |
| ----- | ----- |
| **Especialista** | Profesional que inscribe pacientes, prepara y ejecuta sesiones, redacta notas y emite las interpretaciones clínicas. Puede ser de cualquier disciplina; el sistema no asume una especialidad específica. |
| **Especialista encargado** | El especialista responsable de un paciente, en relación uno a uno. Asigna a los adyacentes y es el titular del seguimiento. |
| **Especialista adyacente** | Profesional asociado a un encargado, con acceso al seguimiento de sus pacientes. Aporta notas desde su propia especialidad. |
| **Paciente** | Persona en proceso de recuperación por traumatismo. Puede ser de cualquier edad o condición: niños, adultos mayores, personas en el espectro autista, o incluso un especialista respecto de sí mismo. |
| **Sistema** | Captura, calcula, consolida y presenta. No genera interpretaciones. |

---

## 2. Definiciones operacionales

| Término | Definición |
| ----- | ----- |
| **Instrumento de referencia** | Goniómetro universal operado por un especialista, medición única por evaluador. |
| **Tramo de dificultad** | Segmento de 10° del arco en que: (1) el tiempo de permanencia supera 2 veces la mediana de los demás tramos del mismo arco, o (2) la velocidad angular cae bajo el 40% de la velocidad media del movimiento durante al menos 300 ms. Ambos factores son parámetros configurables. |
| **Cambio mínimo detectable** | Variación igual o superior al rango de incertidumbre declarado de la medición (RNF-01). |
| **Estancamiento** | Ausencia de cambio detectable en el ángulo máximo durante N sesiones consecutivas, siendo N configurable por el especialista encargado para el paciente correspondiente, con valor inicial de 3 sesiones. |
| **Retroceso sostenido** | Disminución detectable del ángulo máximo en 2 o más sesiones consecutivas. |
| **Adherencia** | Cociente entre sesiones efectivamente realizadas y sesiones indicadas en el periodo de evaluación vigente. |
| **Rango objetivo** | Rango articular que el especialista define como criterio de alta para ese paciente. Se considera alcanzado cuando el paciente lo logra en 2 sesiones consecutivas. |
| **Sesión completa** | Sesión en que se capturaron todas las repeticiones configuradas sin pérdida de señal superior al 10% del tiempo de captura. |
| **Reconstrucción geométrica** | Representación del movimiento compuesta por segmentos, vértices articulares y ángulos, derivada de la serie de puntos corporales. Constituye la única forma visual que el sistema almacena y presenta; no contiene imagen de la persona. |
| **Dispositivo de captura** | Equipo que provee la imagen para la estimación de poses. Puede ser una cámara web conectada al equipo del especialista o un teléfono vinculado por red local. La estimación se ejecuta en el dispositivo; el sistema recibe únicamente la serie de puntos corporales, a partir de la cual genera la reconstrucción geométrica. |

---

## 3. Requerimientos funcionales

| ID | Requerimiento | Actor | Criterio de verificación |
| ----- | ----- | ----- | ----- |
| **RF-01** | Registrar un paciente con su identificador interno y su consentimiento informado, y habilitar su acceso mediante una credencial de un solo uso, sin exponer datos identificables en el repositorio de movimiento ni entre instituciones | Especialista | Creada una ficha, el repositorio de movimiento no contiene nombre ni RUT. La credencial es válida una sola vez y caduca a los 7 días. Sin consentimiento registrado, toda captura queda bloqueada. |
| **RF-02** | Preparar la sesión de medición configurando articulación, tipo de movimiento, repeticiones, parámetros de captura y el rango objetivo que define el criterio de alta; vincular el dispositivo de captura y calibrar éste y el sensor inercial antes de iniciar | Especialista | El botón de iniciar permanece deshabilitado mientras el dispositivo de captura no esté vinculado y con encuadre validado, o mientras cualquiera de los dos instrumentos no tenga calibración válida. La configuración de la sesión anterior se precarga. |
| **RF-03** | Capturar de forma continua el ángulo articular mediante estimación de poses y la velocidad del movimiento mediante el sensor inercial, sincronizando ambas fuentes | Sistema | Ambas series comparten una misma base temporal con desviación máxima de 100 ms. La captura sostiene la frecuencia de muestreo configurada durante toda la sesión. |
| **RF-04** | Representar el movimiento capturado en dos dimensiones, tanto durante la sesión en aproximación de tiempo real como en la revisión posterior | Sistema | La representación se renderiza sin WebGL. La misma serie produce la misma representación en vivo y en revisión. |
| **RF-05** | Señalar visualmente los tramos del arco donde se detecta dificultad, contrastando el movimiento observado contra la referencia de pose objetivo definida para el paciente | Sistema | Dada una serie con un tramo que cumple la definición de tramo de dificultad, el sistema lo marca; dada una serie uniforme, no marca ninguno. |
| **RF-06** | Almacenar la sesión al finalizar con sus métricas agregadas, la serie de movimiento y los datos obtenidos de la captura junto a su reconstrucción geométrica | Sistema | Finalizada la sesión, los cuatro conjuntos son recuperables y permiten regenerar la reconstrucción geométrica y recalcular las métricas a partir de los datos de captura. |
| **RF-07** | Consolidar el historial del paciente y presentar la comparación de métricas entre sesiones, señalando estancamientos o retrocesos sostenidos, junto a las notas registradas en el periodo | Sistema, Especialista | Con dos o más sesiones, el sistema muestra la variación y la rotula según el cambio mínimo detectable. Cumplidas las condiciones de estancamiento o retroceso, emite la señal correspondiente. |
| **RF-08** | Registrar las conclusiones clínicas de los especialistas tratantes, aisladas o adheridas a la del encargado e identificadas por su especialidad, y publicarlas en el panel del paciente junto a la evidencia que las respalda y su historial | Especialista, Sistema | Toda conclusión publicada muestra autor, especialidad y fecha. Una conclusión en borrador no aparece en el panel del paciente. El panel muestra las conclusiones de todos los especialistas tratantes. |
| **RF-09** | Registrar y visualizar la adherencia del paciente al tratamiento indicado | Sistema, Paciente | El indicador corresponde al cociente definido en la sección 2. Desactivado por el especialista, el bloque no se renderiza en el panel del paciente. |
| **RF-10** | Asignar y revocar especialistas adyacentes sobre los pacientes a cargo, habilitando o retirando su acceso al seguimiento | Especialista encargado | Asignado un adyacente, este accede a los pacientes del encargado. Revocado, pierde el acceso de inmediato sin que se alteren las conclusiones que ya había registrado. |
| **RF-11** | Notificar a los especialistas vinculados cuando se modifica la configuración clínica de un paciente, permitiéndoles solicitar su revisión | Sistema, Especialista | Modificado un umbral o un objetivo, los demás especialistas vinculados reciben la notificación con autor y fecha, y disponen de la acción de solicitar revisión. |

---

## 4. Requerimientos no funcionales

| ID | Categoría | Requerimiento | Criterio de verificación |
| ----- | ----- | ----- | ----- |
| **RNF-01** | Validez metrológica | El error de la medición angular no supera ±5° respecto del instrumento de referencia. Toda medición se presenta acompañada de su rango de incertidumbre, y el sistema no señala como avance ni retroceso una variación inferior a ese rango; por debajo de ese umbral informa "sin cambio detectable". | Contraste contra goniómetro en una muestra de mediciones: el 95% de las diferencias cae dentro de ±5°. Ninguna interfaz muestra un valor angular sin su rango. |
| **RNF-02** | Desempeño | La desincronización entre el movimiento y su representación visual se mantiene bajo 500 ms, con una frecuencia de muestreo suficiente para reconstruir el arco de movimiento. La lectura de los datos ocurre al revisar la sesión y no durante su ejecución, por lo que la latencia no constituye una restricción crítica del sistema. | Medición de extremo a extremo con marca temporal en origen y en render. |
| **RNF-03** | Protección de datos | El tratamiento de los datos cumple los estándares de la Ley 21.719, incluidos los mecanismos operativos para el ejercicio de derechos de acceso, rectificación, supresión, oposición y portabilidad. El acceso y el contenido mostrado se diferencian según el rol de quien usa la plataforma, y los datos de movimiento se almacenan separados de la identidad del paciente y cifrados en tránsito. Los datos de un paciente son accesibles únicamente dentro de la institución que los generó; su transferencia a otra institución ocurre sólo mediante exportación explícita generada por un especialista. La estimación de poses se ejecuta en el dispositivo de captura. El sistema almacena únicamente la serie de puntos corporales y la reconstrucción geométrica derivada de ella; en ningún caso almacena ni retransmite la imagen de video capturada. | Cada derecho ARSOP tiene una operación disponible en la interfaz. Un especialista de otra institución no obtiene datos del paciente por ninguna ruta. Todo el tráfico va sobre TLS. Finalizada una sesión, no existe registro de video en el sistema. Las capturas almacenadas corresponden exclusivamente a reconstrucciones geométricas. |
| **RNF-04** | Accesibilidad y continuidad operativa | La representación del movimiento es bidimensional y no requiere WebGL, por lo que opera en equipos de bajas prestaciones. El sistema reduce de forma controlada el acceso a funciones de visualización ante falta de conectividad, mediante muestreo de capturas y sincronización posterior. | El panel del paciente carga y es operable con WebGL deshabilitado. Sin conectividad, la captura continúa en local y se sincroniza al restablecerse, sin pérdida de datos. Contraste de texto mínimo 4.5:1; cuerpo de texto del panel del paciente no inferior a 16 px; áreas interactivas no inferiores a 44 px. |
| **RNF-05** | Eficiencia clínica | Configurar e iniciar una sesión no toma más de 2 minutos al especialista. Registrar una conclusión clínica no toma más de 1 minuto. | Medición cronometrada con tres usuarios sobre el prototipo, desde la apertura de la pantalla hasta la acción final. |
| **RNF-06** | No interpretación | El sistema no genera, sugiere ni redacta interpretaciones del estado o la evolución del paciente. Toda conclusión mostrada proviene de un especialista identificado, con su especialidad visible. Ningún texto de la interfaz usa terminología diagnóstica ni connotaciones de fracaso. | Revisión de todos los textos de interfaz: ninguno emite juicio sobre el paciente. Los campos de conclusión se presentan vacíos, sin texto sugerido. Ninguna conclusión aparece sin autor. |
| **RNF-07** | Trazabilidad | Toda medición registra fecha, articulación, movimiento, versión del algoritmo de cálculo y el especialista responsable de la sesión. Se registra además qué especialista accedió a qué ficha y cuándo. | Cualquier medición almacenada permite recuperar los cinco campos. El registro de accesos es consultable. |
| **RNF-08** | Adaptabilidad clínica | Los umbrales de alerta y los objetivos de adherencia son ajustables por paciente y no vienen fijos de fábrica. Toda configuración clínica registra qué especialista la estableció y cuándo. El especialista puede desactivar el indicador de adherencia cuando lo estime inconveniente. | Dos pacientes distintos admiten umbrales distintos. Toda configuración muestra autor y fecha. |

---

## 5. Correspondencia entre requerimientos y problemática social

La problemática abordada establece que, en pacientes con debilidad para ejecutar determinados movimientos, resulta difícil identificar con precisión en qué punto del recorrido se origina la dificultad. Los requerimientos críticos de esta especificación responden a esa condición y a las barreras de acceso, continuidad y protección que la rodean.

**RF-03 y RNF-01: Objetivación de una medición hoy subjetiva.**
La evaluación del rango de movimiento depende actualmente de la observación visual directa o del goniómetro manual, instrumentos cuya lectura varía según la pericia del evaluador y que entregan un único valor por sesión. La captura continua mediante estimación de poses sustituye ese valor aislado por una serie reproducible, independiente del operador. El margen declarado de ±5° y la obligación de presentar toda medición con su rango de incertidumbre delimitan explícitamente el alcance de lo que el instrumento puede afirmar, evitando atribuir al dato una exactitud que no posee.

**RF-05: Identificación del punto de dificultad en el arco.**
Constituye la respuesta directa al enunciado de la problemática. El instrumento tradicional informa el ángulo máximo alcanzado, pero no el punto en que se produjo el bloqueo o la compensación. Al señalar los tramos del arco donde se detecta dificultad, el sistema transforma una magnitud escalar en una trayectoria interpretable, que es la información requerida para orientar la intervención terapéutica.

**RF-07: Continuidad del seguimiento.**
El sistema de salud chileno mantiene más de dos millones de personas en lista de espera por consulta de especialidad, condición que convierte el tiempo profesional en un recurso escaso. La consolidación del historial y la señalización de estancamientos o retrocesos sostenidos permiten que el especialista disponga del estado del proceso al iniciar la sesión, en lugar de reconstruirlo a partir de registros parciales o de la memoria de la atención anterior.

**RF-08 y RF-09: Adherencia al tratamiento.**
La literatura estima la no adherencia a programas de ejercicio domiciliario hasta en un 50%, y asocia ese comportamiento, entre otros factores, a la ausencia de evidencia perceptible de progreso. Actualmente la interpretación clínica se comunica de forma verbal y no queda registrada para el paciente. La publicación de la conclusión del especialista junto a la evidencia que la respalda otorga continuidad a esa comunicación más allá del momento de la consulta, y el indicador de adherencia expone el cumplimiento del tratamiento como dato objetivo y no como valoración del paciente.

**RF-01 y RNF-03: Protección de datos de salud.**
Los datos tratados corresponden a información de salud de personas naturales, categoría sujeta al régimen más estricto de la Ley 21.719. La separación estructural entre la identidad del paciente y el repositorio de movimiento implica que un acceso no autorizado a este último no permite identificar a persona alguna. El aislamiento entre instituciones responde a antecedentes documentados de transferencia indebida de información en el sector salud, y restringe la circulación de los datos a una exportación explícita generada por un especialista.

**RNF-04: Prevención de la exclusión del beneficiario previsto.**
El III Estudio Nacional de la Discapacidad establece que el 17,6% de la población adulta del país se encuentra en situación de discapacidad, proporción que asciende al 22% en la Región de La Araucanía, y que la prevalencia se concentra en los quintiles de menores ingresos. Una solución que exigiera equipamiento reciente, capacidad de procesamiento gráfico o conectividad permanente excluiría precisamente a la población que presenta mayor necesidad. La representación bidimensional sin requerimiento de WebGL y la degradación controlada ante falta de conectividad mantienen el sistema operativo en condiciones de infraestructura limitada.

**RNF-06: Preservación del criterio profesional.**
La atribución de interpretaciones clínicas a un sistema automatizado desplazaría la responsabilidad profesional hacia el software y le otorgaría una autoridad que su precisión instrumental no respalda. El sistema describe y cuantifica; la interpretación corresponde en todos los casos a un especialista identificado.

---

## 6. Requerimientos de inclusión y ética

Los siguientes requerimientos no funcionales determinan las condiciones bajo las cuales la solución resulta inclusiva y éticamente admisible. No constituyen controles independientes, sino un conjunto articulado que define el modo en que el sistema trata a las personas sobre las que opera.

**RNF-03. Protección de datos.**
Establece qué información se almacena, quién accede a ella, bajo qué separación estructural respecto de la identidad del titular y mediante qué mecanismos este ejerce sus derechos de acceso, rectificación, supresión, oposición y portabilidad. Delimita asimismo el ámbito institucional de los datos, impidiendo su circulación entre entidades sin una acción explícita de un profesional responsable.

**RNF-04. Accesibilidad y continuidad operativa.**
Garantiza que las condiciones técnicas de operación no determinen quién puede beneficiarse del sistema. Comprende la independencia respecto de capacidades gráficas avanzadas, el funcionamiento ante conectividad intermitente y los parámetros de legibilidad e interacción exigibles para usuarios de edad avanzada o con limitaciones funcionales.

**RNF-06. No interpretación.**
Fija el límite entre la función del sistema y la del profesional. El sistema no emite juicios sobre el estado o la evolución del paciente, no sugiere ni redacta contenido interpretativo, y toda conclusión presentada se atribuye a un especialista identificado con su especialidad visible. El lenguaje de la interfaz excluye terminología diagnóstica y cualquier formulación que connote fracaso.

**RNF-08. Adaptabilidad clínica.**
Impide que los parámetros de evaluación queden fijados de fábrica y, con ello, que la norma del sistema sea definida por la población con que fue calibrado. Los umbrales y objetivos se ajustan por paciente bajo autoría registrada, y el indicador de adherencia puede desactivarse cuando el especialista estime que su presentación resulta perjudicial para un paciente determinado.

**RNF-01. Validez metrológica.**
Opera además como requerimiento ético: la declaración permanente del rango de incertidumbre y la supresión de toda señal de avance o retroceso inferior al cambio mínimo detectable impiden que el sistema comunique progresos o deterioros que la precisión del instrumento no permite sostener.
