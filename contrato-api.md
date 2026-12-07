# Kinestial: Contrato de API

**Versión:** 1, 7 de diciembre de 2026
**Estado:** vigente para el prototipo del Avance 3. Los cambios se registran como ADR en `adr/`.

API REST del backend (`kinestial-backend`), usada por la web (`kinestial-frontend`). El canal entre el sensor, el middleware y el navegador está en `protocolo-sensor.md`. La columna "Prioridad" remite al alcance de `arquitectura.md`, sección 1.

## 1. Convenciones

- JSON en UTF-8, bajo el prefijo `/api`. Rutas y campos en español; los campos, en camelCase.
- La web y la API comparten origen (`arquitectura.md`, sección 6), así que no hace falta CORS.
- **Sesión.** Al ingresar, Spring Security crea una sesión de servidor y el navegador recibe su cookie (`HttpOnly`, `SameSite=Lax`). Las peticiones que modifican datos (POST, PUT, PATCH y DELETE) llevan la cabecera `X-XSRF-TOKEN` con el valor de la cookie `XSRF-TOKEN`.
- El cliente nunca envía su rol ni su institución: el backend los toma de la sesión. Los permisos se revisan en cada petición.
- Fechas en ISO 8601 con zona horaria. Ángulos en grados. Los tiempos de las series, en milisegundos desde el inicio de la captura.
- El backend rechaza los campos desconocidos (`spring.jackson.deserialization.fail-on-unknown-properties=true`), y las series se reciben como estructuras con tipos definidos, no como JSON libre. Ningún cuerpo puede transportar una imagen (RNF-03, D8).

## 2. Tipos comunes

**`MedicionAngular`.** Todo ángulo que la API entrega para mostrar va en este formato, y la web lo dibuja con el componente "Valor con incertidumbre" (RNF-01).

```json
{ "valor": 95.2, "incertidumbre": 5.0 }
```

**`VariacionAngular`.** Diferencia del ángulo máximo entre dos sesiones. `detectable` es verdadero si el valor absoluto de la diferencia es igual o mayor que la incertidumbre. Si es falso, el campo `diferencia` no se envía y la web muestra "Sin cambio detectable".

```json
{ "diferencia": 6.1, "incertidumbre": 5.0, "detectable": true }
{ "incertidumbre": 5.0, "detectable": false }
```

**Errores.** Código HTTP y un cuerpo con un código estable y un mensaje neutro (RNF-06):

```json
{ "codigo": "CONSENTIMIENTO_REQUERIDO", "mensaje": "La ficha no tiene un consentimiento vigente." }
```

| HTTP | Cuándo |
|---|---|
| 400 | Datos inválidos (`DATOS_INVALIDOS`) |
| 401 | Sin sesión, o credenciales incorrectas |
| 403 | Sin permiso para la acción, o sin consentimiento vigente |
| 404 | No existe, o pertenece a otra institución: la respuesta es la misma para no revelar que existe |
| 409 | Conflicto con el estado actual, por ejemplo publicar una conclusión ya publicada |

## 3. Permisos

"Encargado" es el encargado del paciente, y "adyacente", un adyacente de ese encargado. Para cualquier otro especialista, el paciente no existe (404).

| Acción | Encargado | Adyacente | Paciente |
|---|---|---|---|
| Registrar un paciente (quien lo registra queda como encargado) | Sí | Sí | No |
| Ver ficha, evolución y sesiones | Sí | Sí | Solo las propias, por `/api/mi-panel` |
| Capturar sesiones | Sí | Sí | No |
| Escribir conclusiones | Sí | Sí | No |
| Cambiar la configuración clínica | Sí | Sí | No |
| Asignar y revocar adyacentes | Sí | No | No |
| Exportar, corregir, revocar el consentimiento y suprimir | Sí | No | No |
| Consultar el registro de accesos y desbloquear la cuenta del paciente | Sí | No | No |

## 4. Autenticación (`/api/autenticacion`)

| Ruta | Prioridad | Qué hace | Respuestas |
|---|---|---|---|
| `POST /ingresar` | 1 | `{ rut, contrasena }`. Crea la sesión | 200 `{ nombre, rol, especialidad, institucion }` (`especialidad` e `institucion` solo para especialistas). 401 con "RUT o contraseña incorrectos.", también si la cuenta está pendiente o bloqueada |
| `POST /activar` | 1 | `{ rut, credencial, contrasena }`. Define la contraseña (8 caracteres o más) y anula la credencial | 204. 400 con "No fue posible activar la cuenta.", sin decir si falló el RUT, la credencial o el plazo |
| `POST /salir` | 1 | Cierra la sesión | 204 |
| `GET /yo` | 1 | Datos de la sesión actual, para que la web elija la vista | 200 como `/ingresar`. 401 |

Cinco intentos fallidos seguidos bloquean la cuenta (prioridad 2); el encargado la desbloquea (sección 10).

## 5. Pacientes y consentimiento (`/api/pacientes`)

| Ruta | Prioridad | Qué hace | Respuestas |
|---|---|---|---|
| `GET /` | 1 | Pacientes del especialista en su institución: los propios y los de los encargados con que es adyacente | 200 `[{ id, nombre, articulacion, movimiento, lado, consentimientoVigente, fechaUltimaSesion, relacion }]`, con `relacion` igual a `ENCARGADO` o `ADYACENTE` |
| `POST /` | 1 | `{ rut, nombre, contextoClinico, articulacion, movimiento, lado }`. Crea la cuenta pendiente, la ficha con su código interno, la primera versión de la configuración y la credencial | 201 `{ id, credencial, expiraEn }`; la credencial se muestra una sola vez. 409 con "No fue posible crear la ficha con ese RUT." |
| `GET /{id}` | 1 | Ficha: nombre, RUT, contexto clínico, consentimiento vigente, estado de la cuenta, configuración vigente y `ultimaSesion` (parámetros para precargar P-06). Registra `VER_FICHA` | 200. 404 |
| `POST /{id}/consentimiento` | 1 | `{ fecha, modalidad, titular, tercero }`; `tercero` (`{ nombre, rut, relacion }`) solo si el titular es un tercero | 201. 409 si ya hay uno vigente |
| `POST /{id}/credencial` | 1 | Emite una credencial nueva y borra las anteriores sin usar | 201 `{ credencial, expiraEn }`. 409 si la cuenta ya está activa |

## 6. Configuración clínica

| Ruta | Prioridad | Qué hace | Respuestas |
|---|---|---|---|
| `GET /api/pacientes/{id}/configuracion` | 1 | Versión vigente e historial | 200 `{ vigente, historial: [{ version, autor, especialidad, fecha, cambios: [{ parametro, anterior, nuevo }] }] }` |
| `PUT /api/pacientes/{id}/configuracion` | 1 | Todos los parámetros de `arquitectura.md`, sección 4.7, que se ajustan por paciente. Si algo cambió, crea una versión nueva y notifica a los demás especialistas del paciente (las notificaciones son de prioridad 2) | 200 con la versión vigente. 400 si un valor está fuera de rango, por ejemplo un rango objetivo fuera de 0° a 180° |

## 7. Sesiones

| Ruta | Prioridad | Qué hace | Respuestas |
|---|---|---|---|
| `PUT /api/pacientes/{id}/sesiones/{sesionId}` | 1 | Guarda una sesión capturada. `sesionId` lo genera el navegador al iniciar la captura | 201 con el resumen de `GET`. 200 sin cambios si la sesión ya existía: así un reenvío desde IndexedDB es seguro. 403 `CONSENTIMIENTO_REQUERIDO`. 400 si los datos no cumplen el formato |
| `GET /api/pacientes/{id}/sesiones/{sesionId}` | 1 | Resumen para P-08: los datos de RNF-07, si está completa, las métricas, los tramos agrupados por segmento y la reconstrucción. Registra `VER_SESION` | 200. 404 |
| `GET /api/pacientes/{id}/sesiones/{sesionId}/captura` | 1 | Devuelve la sesión con el mismo formato con que se guardó, para regenerarla (RF-06) | 200. 404 |

Cuerpo del `PUT`. Los arreglos se muestran con un elemento; en `p` van los puntos 11 a 32, en ese orden, como `[x, y, visibilidad]`. `inercial` es `null` si la sesión no tuvo sensor.

```json
{
  "inicio": "2026-12-28T15:02:10-03:00",
  "fin": "2026-12-28T15:04:31-03:00",
  "articulacion": "RODILLA",
  "movimiento": "FLEXION",
  "lado": "DERECHO",
  "repeticionesIndicadas": 10,
  "versionAlgoritmo": "1.0.0",
  "parametros": {
    "camara": { "ancho": 640, "alto": 480, "fps": 15 },
    "rangoObjetivo": { "minimo": 0, "maximo": 120 },
    "anguloReposo": 3.1,
    "factorPermanencia": 2,
    "factorVelocidad": 0.4,
    "duracionMinimaTramoMs": 300,
    "visibilidadMinima": 0.5,
    "ventanaSuavizado": 3,
    "umbralInicioRepeticion": 15,
    "umbralFinRepeticion": 10,
    "corteSenalMs": 200,
    "correccionCamaraMs": 0,
    "incertidumbre": 5
  },
  "puntos": [
    { "t": 0, "p": [[0.412, 0.305, 0.98]] }
  ],
  "inercial": [
    { "t": 12, "ms": 183245, "acel": [0.12, 9.71, 0.2], "giro": [0.4, -12.3, 0.1], "mov": false }
  ],
  "reconstruccion": [
    { "t": 0, "vertices": [[263.7, 146.4], [270.2, 250.9], [268.0, 352.1]], "angulo": 4.2, "valido": true }
  ],
  "metricas": {
    "anguloMaximo": 95.2,
    "anguloMinimo": 2.8,
    "velocidadMedia": 48.1,
    "repeticionesDetectadas": 10,
    "senalPerdida": 3.5,
    "duracionMs": 141000,
    "velocidadMediaSensor": 52.3,
    "tiempoEnMovimientoMs": 61000
  },
  "tramos": [
    { "repeticion": 4, "desde": 40, "hasta": 50, "criterio": "PERMANENCIA", "tiempoMs": 820 }
  ]
}
```

El backend comprueba que los ángulos estén entre 0° y 180°, que las marcas de tiempo no retrocedan y que las series no estén vacías, y calcula `completa` (`arquitectura.md`, sección 4.3, paso 9). Las métricas que envía el navegador son las oficiales: el backend no las recalcula.

## 8. Evolución y conclusiones

| Ruta | Prioridad | Qué hace | Respuestas |
|---|---|---|---|
| `GET /api/pacientes/{id}/evolucion` | 1 | Sesiones del movimiento de la ficha, variaciones, avisos y adherencia (`arquitectura.md`, sección 4.5). Registra `VER_EVOLUCION` | 200, ver el ejemplo |
| `GET /api/pacientes/{id}/conclusiones` | 1 | Conclusiones publicadas de todos los especialistas y borradores propios, de la más reciente a la más antigua | 200 `[{ id, autor: { nombre, especialidad, esEncargado }, adheridaA, observacion, indicaciones, estado, fecha }]` |
| `POST /api/pacientes/{id}/conclusiones` | 1 | `{ observacion, indicaciones, adheridaA, publicar }`. Con `publicar` falso queda en borrador. `adheridaA` es opcional y debe ser una conclusión publicada del encargado | 201. 400 si ambos textos están vacíos |
| `PUT /api/pacientes/{id}/conclusiones/{conclusionId}` | 1 | Edita un borrador propio | 200. 409 si ya está publicada |
| `POST /api/pacientes/{id}/conclusiones/{conclusionId}/publicar` | 1 | Publica un borrador propio con la fecha actual | 200. 409 si ya está publicada |

Ejemplo de evolución. Una sesión incompleta trae `"completa": false` y `"variacion": null`; la primera sesión completa también trae `variacion` nula.

```json
{
  "articulacion": "RODILLA",
  "movimiento": "FLEXION",
  "lado": "DERECHO",
  "rangoObjetivo": { "minimo": 0, "maximo": 120 },
  "sesiones": [
    {
      "id": "8f0c2d4e-…",
      "fecha": "2026-12-28T15:02:10-03:00",
      "completa": true,
      "repeticiones": { "indicadas": 10, "detectadas": 10 },
      "anguloMaximo": { "valor": 95.2, "incertidumbre": 5.0 },
      "variacion": { "diferencia": 6.1, "incertidumbre": 5.0, "detectable": true },
      "tramos": [{ "desde": 40, "hasta": 50, "repeticiones": 4 }]
    }
  ],
  "basal": { "sesionId": "1b2e7a90-…", "anguloMaximo": { "valor": 71.0, "incertidumbre": 5.0 } },
  "avisos": {
    "estancamiento": { "activo": false, "umbral": 3 },
    "retrocesoSostenido": { "activo": false, "umbral": 2 },
    "rangoObjetivoAlcanzado": false
  },
  "adherencia": { "realizadas": 6, "indicadas": 8, "periodoDias": 30 }
}
```

Los nombres de los avisos son los de las definiciones de `requerimientos.md`. En pantalla, P-09 los muestra con redacción descriptiva.

## 9. Panel del paciente (`/api/mi-panel`)

| Ruta | Prioridad | Qué hace | Respuestas |
|---|---|---|---|
| `GET /api/mi-panel` | 1 | Contenido de P-11, en el orden en que se muestra | 200, ver el ejemplo |
| `GET /api/mi-panel/historial` | 1 | Contenido de P-12: todas las conclusiones publicadas y todas las sesiones completas, de la más reciente a la más antigua | 200 |
| `GET /api/mi-panel/sesiones/{sesionId}` | 1 | Reconstrucción, métricas y tramos de una sesión propia, para verla en P-12 | 200. 404 |

Reglas: nunca devuelve borradores (RF-08); si la adherencia está oculta para el paciente, la clave `adherencia` no aparece (RF-09); sin conclusiones publicadas, `conclusionEncargado` es `null` y la web informa que aún no hay comentarios profesionales (CU-07); la evolución incluye solo sesiones completas.

```json
{
  "conclusionEncargado": {
    "autor": "Camila Rojas",
    "especialidad": "Kinesiología",
    "fecha": "2026-12-28T16:00:00-03:00",
    "observacion": "<texto escrito por la especialista encargada>",
    "indicaciones": "<texto escrito por la especialista encargada>",
    "adheridas": [
      {
        "autor": "Daniela Muñoz",
        "especialidad": "Enfermería",
        "fecha": "2026-12-28T17:10:00-03:00",
        "observacion": "<texto escrito por la especialista adyacente>",
        "indicaciones": ""
      }
    ]
  },
  "conclusionesAdyacentes": [],
  "ultimaMedicion": {
    "fecha": "2026-12-28T15:02:10-03:00",
    "anguloMaximo": { "valor": 95.2, "incertidumbre": 5.0 },
    "variacion": { "incertidumbre": 5.0, "detectable": false }
  },
  "evolucion": [
    { "fecha": "2026-12-28T15:02:10-03:00", "anguloMaximo": { "valor": 95.2, "incertidumbre": 5.0 } }
  ],
  "rangoObjetivo": { "minimo": 0, "maximo": 120 },
  "adherencia": { "realizadas": 6, "indicadas": 8, "periodoDias": 30 }
}
```

`conclusionesAdyacentes` trae la conclusión publicada más reciente, no adherida, de cada especialista adyacente.

## 10. Equipo, notificaciones y datos personales (prioridad 2)

| Ruta | Qué hace | Respuestas |
|---|---|---|
| `GET /api/equipo/adyacentes` | Adyacentes activos del encargado | 200 `[{ asignacionId, vinculoId, nombre, especialidad, asignadoEn }]` |
| `GET /api/equipo/especialistas` | Especialistas con vínculo activo en la institución, para elegir en P-13 | 200 |
| `POST /api/equipo/adyacentes` | `{ vinculoId }`. Asigna un adyacente (RF-10) | 201. 409 si el vínculo está inactivo, es de otra institución o ya está asignado |
| `DELETE /api/equipo/adyacentes/{asignacionId}` | Revoca la asignación; el acceso se pierde en la petición siguiente | 204 |
| `GET /api/notificaciones` | Notificaciones del especialista | 200 `[{ id, tipo, paciente: { id, nombre }, emisor: { nombre, especialidad }, cambios, motivo, fecha, leida }]` |
| `POST /api/notificaciones/{id}/leida` | Marca una notificación como leída | 204 |
| `POST /api/notificaciones/{id}/solicitar-revision` | `{ motivo }`, opcional. Avisa al autor del cambio (RF-11) | 201. 409 si ya se pidió |
| `GET /api/pacientes/{id}/accesos` | Registro de accesos de la ficha (RNF-07) | 200 `[{ fecha, especialista, especialidad, accion }]` |
| `POST /api/pacientes/{id}/desbloquear` | Desbloquea la cuenta del paciente | 204 |

Cada derecho de la Ley 21.719 tiene una operación en la ficha del paciente, a cargo del encargado y registrada en el registro de accesos (RNF-03):

| Derecho | Operación | Ruta |
|---|---|---|
| Acceso y portabilidad | Exportar la ficha completa en JSON, con las sesiones en el formato del `PUT`. La web ofrece además una vista imprimible. Es también la única forma de llevar los datos a otra institución | `GET /api/pacientes/{id}/exportacion` |
| Rectificación | Corregir el nombre, el RUT o el contexto clínico | `PATCH /api/pacientes/{id}` |
| Oposición | Revocar el consentimiento, lo que bloquea nuevas capturas | `DELETE /api/pacientes/{id}/consentimiento` |
| Supresión | Borrar la ficha, la cuenta, las conclusiones, la configuración y todas las sesiones (`modelo-datos.md`, sección 4) | `DELETE /api/pacientes/{id}` |
