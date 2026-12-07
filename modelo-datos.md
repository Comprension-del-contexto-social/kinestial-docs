# Kinestial: Modelo de datos

**Versión:** 1, 7 de diciembre de 2026
**Estado:** vigente para el prototipo del Avance 3. Los cambios se registran como ADR en `adr/`.

Los nombres siguen la convención del código (camelCase, en español). En la base de datos van en snake_case, y Spring Boot hace la conversión.

## 1. Dos esquemas

PostgreSQL, con dos esquemas en la misma base:

| Esquema | Qué guarda | ¿Identifica a la persona? |
|---|---|---|
| `identidad` | Instituciones, cuentas, vínculos, fichas, consentimiento, credenciales, configuración clínica, notificaciones, conclusiones y registro de accesos | Sí |
| `movimiento` | Sesiones de medición: series, reconstrucción, métricas y tramos de dificultad | No |

- `movimiento` no tiene nombres, RUT, contacto ni texto libre. Cada sesión se asocia al paciente por `pacienteCodigo`, un UUID aleatorio que solo aparece en `identidad.paciente.codigo_interno`. No hay clave foránea entre los esquemas, así que con acceso solo a `movimiento` no se puede saber de quién es una sesión (RF-01, RNF-03).
- Todo texto libre escrito por personas (conclusiones y motivos de una solicitud de revisión) queda en `identidad`, porque puede nombrar al paciente.
- En el prototipo, el backend usa un solo usuario de base de datos para ambos esquemas.

## 2. Esquema `identidad`

| Entidad | Atributos | Reglas |
|---|---|---|
| `Institucion` | `id` (uuid), `nombre` | Frontera de aislamiento: toda consulta se filtra por la institución activa de la sesión (RNF-03). Se carga como dato de ejemplo |
| `Cuenta` | `id` (uuid), `rut` (único), `nombre`, `hashContrasena` (vacío hasta activar), `estado` (`PENDIENTE`, `ACTIVA` o `BLOQUEADA`), `intentosFallidos`, `creadaEn` | Pertenece a la persona. El rol no se guarda: la cuenta es de especialista si tiene un vínculo activo y de paciente si tiene ficha; en el prototipo, una de las dos cosas. Cinco intentos fallidos seguidos la bloquean (prioridad 2) |
| `VinculoProfesional` | `id` (uuid), `cuentaId`, `institucionId`, `especialidad`, `activo`, `creadoEn`, `revocadoEn` | Revocarlo lo desactiva sin borrar la cuenta ni alterar la autoría de sus conclusiones. Nunca se borra. En el prototipo, cada especialista tiene un vínculo |
| `EspecialistaAdyacente` | `id` (uuid), `encargadoVinculoId`, `adyacenteVinculoId`, `asignadoEn`, `revocadoEn` | Ambos vínculos activos y de la misma institución. Mientras no se revoque, el adyacente accede a todos los pacientes del encargado (RF-10) |
| `Paciente` | `id` (uuid), `institucionId`, `cuentaId`, `codigoInterno` (uuid, único), `encargadoVinculoId`, `contextoClinico`, `creadoEn` | Es la ficha. Quien la crea queda como encargado. `codigoInterno` se genera al azar, nunca a partir del RUT, y es el único dato que comparte con `movimiento` (RF-01). El nombre y el RUT están en la cuenta |
| `Consentimiento` | `id` (uuid), `pacienteId`, `fecha`, `modalidad` (`ESCRITO` o `DIGITAL`), `titular` (`PACIENTE` o `TERCERO`), `terceroNombre`, `terceroRut`, `terceroRelacion`, `registradoPorVinculoId`, `registradoEn`, `revocadoEn` | Cubre el uso de la cámara en las sesiones. Hay consentimiento vigente si existe un registro sin `revocadoEn`. Sin él, el backend rechaza toda sesión (RF-01). Revocarlo es la operación de oposición (prioridad 2) |
| `CredencialActivacion` | `id` (uuid), `cuentaId`, `hashCredencial`, `emitidaPorVinculoId`, `creadaEn`, `expiraEn`, `usadaEn` | 32 bytes aleatorios que se muestran una sola vez; se guarda su hash SHA-256. Vence a los 7 días. Al emitir una nueva se borran las anteriores sin usar (RF-01) |
| `ConfiguracionClinica` | `id` (uuid), `pacienteId`, `version`, `articulacion`, `movimiento`, `lado`, `rangoObjetivoMinimo`, `rangoObjetivoMaximo`, `sesionesSinCambio`, `sesionesConDisminucion`, `sesionesIndicadas`, `periodoAdherenciaDias`, `adherenciaVisible`, `factorPermanencia`, `factorVelocidad`, `duracionMinimaTramoMs`, `autorVinculoId`, `creadaEn` | Cada cambio crea una versión nueva con autor y fecha, y las anteriores no se modifican (RNF-08). La vigente es la de mayor versión. La primera se crea junto con la ficha, con los valores iniciales de `arquitectura.md` (sección 4.7) y el rango objetivo vacío hasta P-06 |
| `Notificacion` | `id` (uuid), `destinatarioVinculoId`, `emisorVinculoId`, `pacienteId`, `tipo` (`CAMBIO_CONFIGURACION` o `SOLICITUD_REVISION`), `configuracionId`, `cambios` (jsonb: parámetro, valor anterior y valor nuevo), `motivo`, `creadaEn`, `leidaEn`, `revisionSolicitadaEn` | Un cambio de configuración genera una notificación para cada uno de los demás especialistas del paciente. Solicitar la revisión genera otra, de tipo `SOLICITUD_REVISION`, para el autor del cambio, con un motivo opcional (RF-11, prioridad 2) |
| `ConclusionClinica` | `id` (uuid), `pacienteId`, `autorVinculoId`, `adheridaAId`, `observacion`, `indicaciones`, `estado` (`BORRADOR` o `PUBLICADA`), `creadaEn`, `publicadaEn` | Solo texto escrito por el especialista: el sistema no genera ni sugiere contenido (RNF-06). Un borrador lo ve solo su autor, y una conclusión publicada no se modifica (RF-08). `adheridaAId` apunta a una conclusión publicada del encargado y queda vacía si la conclusión es aislada o del propio encargado. El nombre y la especialidad del autor se leen de su vínculo, que nunca se borra |
| `RegistroAcceso` | `id` (uuid), `institucionId`, `vinculoId`, `pacienteId`, `accion`, `fechaHora` | Solo se agregan filas (RNF-07). Acciones: `VER_FICHA`, `VER_EVOLUCION`, `VER_SESION`, `EXPORTAR`, `RECTIFICAR`, `REVOCAR_CONSENTIMIENTO` y `SUPRIMIR`. `pacienteId` no tiene clave foránea, para que el registro sobreviva a la supresión de la ficha. Lo consulta el encargado (prioridad 2) |

## 3. Esquema `movimiento`

| Entidad | Atributos | Reglas |
|---|---|---|
| `Sesion` | `id` (uuid, generado por el navegador), `institucionId`, `pacienteCodigo`, `especialistaVinculoId`, `articulacion`, `movimiento`, `lado`, `inicio`, `fin`, `repeticionesIndicadas`, `conSensor`, `completa`, `versionAlgoritmo`, `incertidumbreGrados`, `parametros` (jsonb), `recibidaEn` | Guarda los cinco campos de RNF-07: fecha (`inicio`), articulación, movimiento, versión del algoritmo y especialista responsable. `completa` la calcula el backend al recibir la sesión (`arquitectura.md`, sección 4.3, paso 9). `parametros` guarda todos los valores con que se midió, incluidos la cámara, el rango objetivo y el ángulo de reposo |
| `SeriePuntosCorporales` | `sesionId`, `puntos` (jsonb) | Por cada fotograma, su marca de tiempo y los puntos 11 a 32 en coordenadas normalizadas 2D, con su visibilidad. Nunca imagen (D8) |
| `SerieInercial` | `sesionId`, `muestras` (jsonb) | Existe solo si la sesión tuvo sensor. Por cada muestra, la marca del navegador, la del microcontrolador, la aceleración, la velocidad angular y la marca de movimiento (`protocolo-sensor.md`) |
| `ReconstruccionGeometrica` | `sesionId`, `fotogramas` (jsonb) | Por cada fotograma, los tres vértices de la articulación en píxeles, el ángulo suavizado y si el fotograma es válido. Es lo que se dibuja en P-07, P-08 y P-12 (RF-04) |
| `MetricaSesion` | `sesionId`, `anguloMaximo`, `anguloMinimo`, `velocidadMedia`, `repeticionesDetectadas`, `senalPerdida`, `duracionMs`, `velocidadMediaSensor`, `tiempoEnMovimientoMs` | Ángulos en grados, que se muestran siempre con `incertidumbreGrados` de la sesión (RNF-01). Las dos últimas columnas quedan vacías si no hubo sensor |
| `TramoDificultad` | `id` (uuid), `sesionId`, `repeticion`, `desdeGrados`, `hastaGrados`, `criterio` (`PERMANENCIA`, `VELOCIDAD` o `AMBOS`), `tiempoMs` | Una fila por segmento marcado en cada repetición (`arquitectura.md`, sección 4.3, paso 6). Se muestra con su rango y el número de repeticiones, sin lenguaje diagnóstico (RNF-06) |

Las columnas `jsonb` se mapean en el backend con `@JdbcTypeCode(SqlTypes.JSON)` de Hibernate. Una sesión de dos minutos ocupa entre 1 y 2 MB de JSON (22 puntos a 15 fotogramas por segundo y 50 muestras por segundo del sensor), y PostgreSQL comprime estos valores al guardarlos.

## 4. Operaciones que el modelo debe permitir

- **Regenerar una sesión (RF-06).** Con `SeriePuntosCorporales`, `SerieInercial` y `Sesion.parametros`, el módulo de medición del frontend vuelve a producir la reconstrucción, las métricas y los tramos. Una prueba automática del frontend lo comprueba con una sesión guardada: el resultado debe coincidir con lo almacenado.
- **Comparar sesiones (RF-07).** La evolución lee las sesiones completas del paciente desde `movimiento`, por `pacienteCodigo` y en orden de `inicio`, y los umbrales desde la configuración vigente en `identidad`.
- **Revocar un adyacente (RF-10).** Se completa `revocadoEn`. Los permisos se consultan en cada petición, así que el acceso se pierde de inmediato; sus conclusiones quedan intactas.
- **Suprimir una ficha (Ley 21.719, prioridad 2).** En una transacción se borran la cuenta, la ficha, el consentimiento, las credenciales, la configuración, las notificaciones y las conclusiones del paciente y, en `movimiento`, todas las sesiones con su código interno. Queda solo la entrada `SUPRIMIR` del registro de accesos. Si la normativa sanitaria obliga a conservar estos datos por un plazo, esta operación debe revisarse antes de usar el sistema con pacientes reales.

## 5. Diagrama

Las líneas punteadas son relaciones sin clave foránea.

```mermaid
erDiagram
    INSTITUCION ||--o{ VINCULO_PROFESIONAL : "vincula"
    CUENTA ||--o{ VINCULO_PROFESIONAL : "tiene"
    CUENTA ||--o| PACIENTE : "es"
    CUENTA ||--o{ CREDENCIAL_ACTIVACION : "se activa con"
    INSTITUCION ||--o{ PACIENTE : "registra"
    VINCULO_PROFESIONAL ||--o{ PACIENTE : "es encargado de"
    VINCULO_PROFESIONAL ||--o{ ESPECIALISTA_ADYACENTE : "encarga"
    VINCULO_PROFESIONAL ||--o{ ESPECIALISTA_ADYACENTE : "acompaña"
    PACIENTE ||--o{ CONSENTIMIENTO : "otorga"
    PACIENTE ||--|{ CONFIGURACION_CLINICA : "se configura con"
    CONFIGURACION_CLINICA ||--o{ NOTIFICACION : "genera"
    VINCULO_PROFESIONAL ||--o{ NOTIFICACION : "recibe"
    PACIENTE ||--o{ CONCLUSION_CLINICA : "recibe"
    VINCULO_PROFESIONAL ||--o{ CONCLUSION_CLINICA : "escribe"
    CONCLUSION_CLINICA ||--o{ CONCLUSION_CLINICA : "adherida a"
    PACIENTE ||..o{ REGISTRO_ACCESO : "accesos"
    PACIENTE ||..o{ SESION : "codigo interno"
    SESION ||--|| SERIE_PUNTOS_CORPORALES : "captura"
    SESION ||--o| SERIE_INERCIAL : "registra"
    SESION ||--|| RECONSTRUCCION_GEOMETRICA : "deriva"
    SESION ||--|| METRICA_SESION : "resume"
    SESION ||--o{ TRAMO_DIFICULTAD : "marca"
```
