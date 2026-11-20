# MS08 — Auditoría y analítica: guía de integración

Lo que los demás squads (MS01–MS07) necesitan para enviar eventos de auditoría a MS08. Las reglas generales (cabeceras, errores, correlación) están en los [Estándares](Estándares-de-Integración-y-Contratos-Transversales) y no se repiten aquí; el contrato del evento está en su **§12**.

**Documentación completa y contrato:** `documentation/ms08-analytics-and-audit` · `api/swagger.yml` (se publica al terminar el contrato de MS08).

## 1. Qué debe hacer su microservicio

MS08 es el único que guarda y consulta la auditoría. Su servicio **solo emite eventos**: no guarda auditoría como destino final, no expone endpoints de auditoría y no llama a MS08 directamente.

* Emita **un evento por cada acción relevante de su dominio**, con `resultado` `EXITO` o `FALLO`.
* Envíelo por el Gateway, de forma **asíncrona**: la respuesta al usuario nunca depende de la auditoría. Si el envío falla, regístrelo en su log con el `correlation_id` y siga.
* Si la acción ocurre dentro de un simulacro o emergencia, **identifique el evento** (sección 3): con eso MS08 calcula indicadores y decide quién ve cada registro.
* **Publique su catálogo de acciones** en su documentación (sección 5).

## 2. Cómo enviar el evento

| | |
|---|---|
| Ruta | `POST ${GATEWAY_URL}/api/v1/audit/events` (ruta **interna**: clave de servicio, sin JWT) |
| Respuesta | `202 Accepted`, sin cuerpo |
| Timeout del cliente | `2000 ms` ([Estándares §1](Estándares-de-Integración-y-Contratos-Transversales)) |

| Cabecera | Valor |
|---|---|
| `X-Service-Key` | La `GATEWAY_SERVICE_KEY` de su servicio |
| `X-Correlation-ID` | El de la petición que originó la acción |
| `Content-Type` | `application/json` |
| `X-User-Id`, `X-User-Role`, `X-User-Permission` | Solo si la acción la origina un usuario: las tres juntas y tal como las recibió. Si falta alguna, el Gateway responde `400 VALIDACION` y el evento se pierde |

* No hace falta `X-Service-Name` ni JWT: su servicio se identifica por la clave y por el campo `modulo`.
* La URL del Gateway y la clave van en variables de entorno; está prohibido hardcodearlas.

### Cuerpo del evento

| Campo | Tipo | Regla |
|---|---|---|
| `id` | UUID | Lo genera su servicio. Recomendado; **obligatorio si reintenta**. |
| `usuario_id` | UUID \| null | Quien ejecuta la acción; `null` si es anónimo. La clave siempre va. |
| `modulo` | string | Su servicio: `MS01` … `MS07`. |
| `accion` | string | `MAYUSCULAS_CON_GUION_BAJO`, del catálogo de su servicio. |
| `recurso_afectado` | string \| null | `<tipo>:<id>`, p. ej. `incidente:7d5e…`. La clave siempre va; `null` solo si no hay recurso. |
| `resultado` | string | `EXITO` o `FALLO`. |
| `fecha_hora` | string | ISO 8601 UTC de **cuando ocurrió la acción**, no del reintento. |
| `correlation_id` | UUID | El de la petición. |
| `detalle` | string \| null | Código genérico del motivo (`CREDENCIALES_INCORRECTAS`). Sin texto libre. |
| `evento_id` | UUID \| null | Id del simulacro o emergencia de MS06; `null` si la acción no pertenece a un evento de MS06. |
| `tipo_evento` | string \| null | `SIMULACRO` o `REAL`. **Obligatorio si hay `evento_id`**; sin `evento_id`, solo `REAL` o `null`. |
| `atributos` | objeto \| null | Datos para indicadores (sección 4). |

```json
{
  "id": "0b8f2f6e-3c5a-4d2e-9a54-6f1d7c1b8e10",
  "usuario_id": "3f6c2a9e-8b1d-4c7a-9e2f-1a5b7c9d0e42",
  "modulo": "MS04",
  "accion": "REGISTRO_CHECKIN",
  "recurso_afectado": "checkin:7d5e4c1a-2b3f-4a6d-8e9f-0a1b2c3d4e5f",
  "resultado": "EXITO",
  "fecha_hora": "2026-11-18T14:32:10Z",
  "correlation_id": "c9a1e2f4-5b6d-4789-a0b1-c2d3e4f5a6b7",
  "detalle": null,
  "evento_id": "5a4b3c2d-1e0f-4a9b-8c7d-6e5f4a3b2c1d",
  "tipo_evento": "SIMULACRO",
  "atributos": { "estado": "SAFE", "punto_encuentro_id": "3f2a9c1e-7b4d-4e8a-9a55-0c1d2e3f4a5b" }
}
```

### Qué auditar

* **Audite:** acciones que crean, modifican, inactivan o eliminan datos de su dominio; acciones de seguridad (login, cambios de acceso, intentos prohibidos); hechos de un evento que sirven para indicadores; y los **fallos** de todas ellas.
* **No audite:** lecturas rutinarias, health checks, llamadas del Gateway ni cada petición HTTP: la auditoría no es un log de accesos.
* **Una acción, un evento**; no envíe uno por cada paso interno.
* **Nunca incluya** contraseñas, hashes, tokens, códigos de recuperación ni datos personales distintos de los ids (nombres, correos, documentos). Aplica también a `detalle` y `atributos`.

## 3. Eventos: simulacro, emergencia real y acciones administrativas

El valor de `evento_id` y `tipo_evento` decide en qué indicadores cuenta el registro y quién lo ve:

| `evento_id` | `tipo_evento` | Qué es | Quién lo ve |
|---|---|---|---|
| con valor | `SIMULACRO` o `REAL` | Acción de un evento de MS06 | Según el tipo |
| `null` | `REAL` | Emergencia real sin evento de MS06 (p. ej. una alerta manual de MS03) | Quien tiene `ms08:audit_real_event:read` |
| `null` | `null` | Administrativo (login, gestión de usuarios…) | Quien tiene ambos permisos |

* No existe `SIMULACRO` sin `evento_id`: todo simulacro es un evento de MS06.
* Cada servicio decide qué acciones son una emergencia real; una alerta informativa o de prueba va con `tipo_evento = null`.
* Las acciones sin `evento_id` no cuentan en los indicadores por evento, pero sí aparecen en la consulta de auditoría.

Ejemplo, una alerta manual de emergencia real (no registrada como evento en MS06):

```json
{
  "modulo": "MS03",
  "accion": "ALERTA_ACTIVADA",
  "recurso_afectado": "alerta:2b9d8c7e-6f5a-4b3c-8d2e-1f0a9b8c7d6e",
  "resultado": "EXITO",
  "evento_id": null,
  "tipo_evento": "REAL",
  "atributos": { "origen": "MANUAL" }
}
```

(Se omiten `id`, `usuario_id`, `fecha_hora`, `correlation_id` y `detalle` para abreviar; siempre se envían.)

## 4. Analítica: `atributos`

MS08 calcula los indicadores con los mismos eventos de auditoría: participantes, confirmación de alertas, check-ins por estado y punto de encuentro, incidentes por categoría, tiempos de respuesta, comparación entre simulacros y zonas o edificios más lentos.

* `atributos` lleva **solo ids, códigos y conteos**: objeto plano (sin anidar), claves en `snake_case`, valores `string` (máx. 100 caracteres), número o booleano, y máximo 20 claves.
* Documente sus claves en el catálogo de su servicio, con su significado.

### Catálogo de hechos por servicio

Cada servicio tiene el mismo bloque: **Evento** (cómo identifica el evento), **Hechos** (qué envía), **Alimenta** (qué indicadores) y **Cambios** (qué debe hacer su squad). Reglas para todos:

* Un hecho se envía **una sola vez** por cada cosa que ocurre.
* `fecha_hora` es cuándo ocurrió (MS08 calcula los tiempos con ella).
* Los nombres de acciones nuevas los confirma cada squad.

### MS01 – Identidad y acceso

**Evento:** ninguno (`evento_id` y `tipo_evento` = `null`). Solo los ve quien tenga ambos permisos de lectura de auditoría.

| `accion` | Cuándo | `recurso_afectado` | `atributos` |
|---|---|---|---|
| `REGISTRO` | Se registra un usuario | `usuario:<id>` | — |
| `LOGIN`, `LOGOUT` | Inicio y cierre de sesión | `usuario:<id>` | — |
| `CAMBIO_ROL`, `CAMBIO_ESTADO` | Se cambia el rol o el estado | `usuario:<id>` | — |
| `CAMBIO_CONTRASENA`, `RECUPERACION` | Cambio o recuperación de contraseña | `usuario:<id>` | — |

**Alimenta:** solo historial y trazabilidad.
**Cambios:** enviar `id` en cada evento; añadir los permisos de MS08 a la Matriz Rol‐Permiso.

### MS02 – Campus y seguridad

**Evento:** ninguno (`evento_id` y `tipo_evento` = `null`): son cambios de la configuración del campus. Solo los ve quien tenga ambos permisos de lectura de auditoría.

Se audita **solo lo que cambia datos** y se envía cuando el cambio ya quedó guardado (`resultado` `EXITO`). Las consultas (`GET`) no se auditan. Hoy MS02 no envía nada.

| `accion` | Cuándo | `recurso_afectado` | `atributos` |
|---|---|---|---|
| `EDIFICIO_CREADO`, `EDIFICIO_ACTUALIZADO`, `EDIFICIO_DESACTIVADO`, `EDIFICIO_REACTIVADO` | Se crea, edita, desactiva o reactiva un edificio | `edificio:<id>` | — |
| `PISO_CREADO`, `PISO_ACTUALIZADO`, `PISO_DESACTIVADO`, `PISO_REACTIVADO` | Ídem, para un piso | `piso:<id>` | `edificio_id` |
| `ESPACIO_CREADO`, `ESPACIO_ACTUALIZADO`, `ESPACIO_DESACTIVADO`, `ESPACIO_REACTIVADO` | Ídem, para un espacio | `espacio:<id>` | `edificio_id`, `piso_id`, `tipo_espacio` |
| `ZONA_SEGURA_CREADA`, `ZONA_SEGURA_ACTUALIZADA`, `ZONA_SEGURA_DESACTIVADA`, `ZONA_SEGURA_REACTIVADA` | Ídem, para una zona segura o punto de encuentro | `zona_segura:<id>` | `codigo` |
| `RUTA_CREADA`, `RUTA_ACTUALIZADA` | Se crea o edita una ruta de evacuación | `ruta:<id>` | `espacio_origen_id`, `zona_segura_destino_id` |
| `RUTA_ESTADO_CAMBIADO` | Cambia el estado de una ruta (`DISPONIBLE`, `BLOQUEADA`, `RESTRINGIDA`) | `ruta:<id>` | `estado_anterior`, `estado_nuevo`, `espacio_origen_id`, `zona_segura_destino_id` |
| `RECOMENDACION_CREADA`, `RECOMENDACION_ACTUALIZADA`, `RECOMENDACION_DESACTIVADA` | Cambia una recomendación preventiva | `recomendacion:<id>` | `ambito` (`EDIFICIO` o `TIPO_ESPACIO`) |

No envíe nombres, descripciones ni el `motivo` de una ruta (texto libre): solo ids y códigos.

**Alimenta:** ningún indicador directamente; deja el rastro de quién cambió el campus y cuándo (por ejemplo, quién bloqueó una ruta). Aun así, MS02 es la **fuente de los ids de ubicación** que usan los demás servicios (`ubicacion_id`, `punto_encuentro_id`): edificio, espacio o zona segura. Para mostrar nombres, el front consulta a MS02 por id (`GET /api/v1/buildings/{id}`, `/spaces/{id}`, `/safe-zones/{id}`).
**Cambios:** crear el cliente de auditoría (asíncrono, por el Gateway) y enviar las acciones de la tabla.

### MS03 – Alertas

**Evento:** `evento_id` = simulacro o evento al que pertenece la alerta (MS03 ya sabe si es simulación). Alerta sin evento: regla de la sección 3.

| `accion` | Cuándo | `recurso_afectado` | `atributos` |
|---|---|---|---|
| `CREATE`, `UPDATE`, `SCHEDULE`, `ACTIVATE`, `ARCHIVE` | Ciclo de vida de la alerta | `alerta:<id>` | — |
| `NOTIFICATION_SENT`, `NOTIFICATION_FAILED` | Termina el envío a los destinatarios | `alerta:<id>` | `destinatarios`, `enviados`, `fallidos` |
| `CONFIRM` | Un usuario confirma la recepción (una vez por usuario; `usuario_id` = quien confirma) | `alerta:<id>` | — |
| `RECIPIENT_RESOLUTION_FAILED` | No se pudieron resolver los destinatarios | `alerta:<id>` | — |

`END` ya no se emite (solo queda en registros antiguos): no se envía a MS08.

**Alimenta:** personas notificadas y % de confirmación (= usuarios distintos con `CONFIRM` ÷ `destinatarios`).
**Cambios:**
* Hoy `AuditServiceImpl` solo guarda en la tabla local `audit_event`; falta enviar a MS08 por el Gateway (con `X-Service-Key`, sin bloquear la operación).
* Hoy el actor es un texto (`actor`); a MS08 va como `usuario_id` (UUID) o `null` si lo hizo el sistema.
* Enviar `resultado` (`EXITO`/`FALLO`), `recurso_afectado` como `alerta:<id>`, `fecha_hora` UTC, `correlation_id`, `evento_id` y `tipo_evento`.
* `details` (hasta 500 caracteres) no se envía tal cual: `detalle` es un código de máximo 100 caracteres. Los estados `from_status`/`to_status` pueden ir como `atributos` (`estado_anterior`, `estado_nuevo`).
* Añadir `destinatarios`, `enviados` y `fallidos`; definir qué alertas manuales cuentan como emergencia real.

### MS04 – Evacuación y check-in

**Evento:** `evento_id` = id del evento; `tipo_evento` según el campo `simulacro` del evento (MS04 ya lo guarda). MS04 **ya envía** a MS08 con el contrato correcto (Gateway, `X-Service-Key`, `correlation_id`, `usuario_id`, `EXITO`/`FALLO`).

| `accion` | Cuándo | `recurso_afectado` | `atributos` |
|---|---|---|---|
| `REGISTRO_CHECKIN` | Primer check-in del usuario en el evento (`usuario_id` = quien reporta) | `checkin:<id>` (si se rechaza: `evento:<id>`) | `estado` (`SAFE`, `EVACUATING`, `NEEDS_ASSISTANCE`, `OFF_CAMPUS`); `punto_encuentro_id` (solo `SAFE`); `ubicacion_tipo` y `ubicacion_id` (solo `NEEDS_ASSISTANCE`) |
| `CAMBIO_ESTADO_CHECKIN` | El usuario cambia su estado (o repite el vigente: `SIN_CAMBIO`) | `checkin:<id>` | los mismos que arriba, más `estado_anterior` |
| `SOLICITUD_ASISTENCIA` | Se envía la solicitud de asistencia a MS05 (`detalle` = estado del envío) | `checkin:<id>` | `ubicacion_tipo`, `ubicacion_id` |
| `CAMBIO_ESTADO_EVENTO` | MS06 le informa que el evento cambia de estado (sin usuario) | `evento:<id>` | `estado_anterior`, `estado_nuevo`, `servicio_origen` |

Solo los hechos con `resultado` `EXITO` cuentan para los indicadores; los `FALLO` (check-in rechazado) quedan como traza.

**Alimenta:** participantes, check-ins por estado y punto de encuentro (último estado de cada usuario), personas que pidieron asistencia (usuarios distintos con `estado` `NEEDS_ASSISTANCE`), tiempo hasta el check-in y tiempo de evacuación (hasta el primer `SAFE`).
**Cambios:**
* Enviar `evento_id` y `tipo_evento` (hoy no los envía) y el campo `id` (opcional).
* Pasar el estado del check-in a `atributos` (`estado`, `estado_anterior`): hoy solo va en `detalle` como texto (`SAFE`, `A->B`), que MS08 no interpreta.
* Cuidar que `detalle` no pase de 100 caracteres (el de `CAMBIO_ESTADO_EVENTO` crece con el nombre del servicio).

### MS05 – Brigadistas e incidentes

**Evento:** `evento_id` = evento del incidente o de la asignación; `tipo_evento` según el evento (MS05 ya lo resuelve con `TipoEventoResolver`).

| `accion` | Cuándo | `recurso_afectado` | `atributos` |
|---|---|---|---|
| `CREAR_INCIDENTE` | Se reporta (`fecha_hora` = fecha de reporte) | `incidente:<id>` | `prioridad` (`ALTA`, `MEDIA`, `BAJA`), `ubicacion_tipo`, `ubicacion_id` |
| `EDITAR_INCIDENTE` | Se edita la descripción | `incidente:<id>` | — |
| `ASIGNAR_RESPONSABLE` | Se asigna o reasigna brigadista | `incidente:<id>` | `responsable_id` |
| `INICIAR_ATENCION` | Primera atención (`fecha_hora` = fecha de primera atención) | `incidente:<id>` | `ubicacion_tipo`, `ubicacion_id` |
| `RESOLVER_INCIDENTE` | Se resuelve | `incidente:<id>` | — |
| `CERRAR_INCIDENTE` | El coordinador cierra | `incidente:<id>` | — |
| `CARGAR_EVIDENCIA` | Se sube una evidencia | `evidencia:<id>` | `incidente_id` |
| `CREACION`, `MODIFICACION`, `RETIRO` | Cambios en la asignación de brigadistas | `asignacion:<id>` | `brigadista_id` |

La «categoría» de un incidente es su **prioridad**.

**Alimenta:** incidentes por categoría, tiempo hasta la primera atención y edificios o zonas con mayor tiempo de respuesta.
**Cambios:**
* Hoy guarda en su tabla local `registro_auditoria` y su interfaz `AuditoriaClient` no tiene implementación hacia MS08: falta enviar por el Gateway.
* Al enviar: `resultado` `EXITO` (hoy `EXITOSO`); `recurso_afectado` como `tipo:id` (hoy `recurso` y `recursoId` separados); `fecha_hora` UTC (hoy hay `LocalDateTime` sin zona en las asignaciones); `correlation_id`.
* `detalle` debe ser un código de máximo 100 caracteres (hoy son frases, algunas con ids): los ids pasan a `atributos`.
* Añadir `prioridad` y `ubicacion_*`.
* Se sugiere renombrar `CREACION`, `MODIFICACION` y `RETIRO` a `ASIGNACION_CREADA`, `ASIGNACION_MODIFICADA` y `ASIGNACION_RETIRADA` (el squad decide).

### MS06 – Simulacros y eventos

**Evento:** `evento_id` = id del evento; `tipo_evento` según `simulacro` del evento.

| `accion` | Cuándo | `recurso_afectado` | `atributos` |
|---|---|---|---|
| `EVENT_CREATED`, `EVENT_UPDATED` | Se crea o edita el evento | `evento:<id>` | — |
| `EVENT_STATUS_CHANGED` | Cambia de estado (distinto de iniciar o finalizar) | `evento:<id>` | `estado_anterior`, `estado_nuevo` |
| `EVENT_STARTED` | Pasa a en curso (`fecha_hora` = `startedAt`) | `evento:<id>` | `automatico` (boolean) |
| `EVENT_FINISHED` | Pasa a finalizado (`fecha_hora` = `endedAt`) | `evento:<id>` | `duracion_segundos` |
| `EVENT_TYPE_CREATED` | Se crea un tipo de evento (sin evento) | `tipo_evento:<id>` | — |

**Alimenta:** `EVENT_STARTED` es el punto cero de los tiempos medios de check-in y de evacuación; `EVENT_FINISHED`, la duración y la comparación entre simulacros.
**Cambios:**
* MS06 ya tiene un buzón de salida (`pending_audit_records`) con reintentos en orden: se mantiene. Lo que cambia es **el contrato**: hoy publica `POST /api/v1/auditoria/registros` con campos en español (`idRegistro`, `tipoRegistro`, `usuarioOrigen`, `accion`, `fechaHoraRegistro`, `evento`, `recurso`, `resultado`, `detalle`, `origen`) y `Authorization: Bearer`. Debe enviar `POST /api/v1/audit/events` **por el Gateway con `X-Service-Key`** (sin `Authorization`) y el cuerpo de la sección 2.
* Equivalencias: `idRegistro` → `id`; `usuarioOrigen` → `usuario_id` (UUID o `null` si es el sistema); `fechaHoraRegistro` → `fecha_hora`; `evento.id` → `evento_id` (y `tipo_evento`); `recurso` `EVENT:<id>` → `evento:<id>`; `tipoRegistro` y `origen` no se envían (MS08 usa `modulo` por `X-Service-Name`); `resultado` `EXITO`/`FALLO`; añadir `correlation_id`.
* `detalle` máximo 100 caracteres y sin texto libre (hoy puede llevar el motivo escrito por el usuario).
* Si MS08 responde 400 por un registro, el buzón debe marcarlo como fallido y seguir con el siguiente; reintentar solo ante 503 o error de red (hoy se detiene en el primero que no se acepta).
* Añadir `EVENT_STARTED`.

### MS07 – Formación y asistente IA

**Evento:** ninguno (`evento_id` y `tipo_evento` = `null`): la formación no está ligada a un simulacro. Solo los ve quien tenga ambos permisos de lectura de auditoría.

MS07 **ya envía** a MS08 por el Gateway (asíncrono, con `id`, después de guardar). No se audita el progreso ni las vistas de contenidos (mucho volumen y sin valor de auditoría).

| `accion` | Cuándo | `recurso_afectado` | `atributos` |
|---|---|---|---|
| `TUTOR_QUERY` | Un usuario consulta al tutor. `detalle` = `RESPONDIDA` o `FUERA_DE_ALCANCE` | `null` | — |
| `EVALUACION_CREADA`, `EVALUACION_ACTUALIZADA` | Se crea o edita una evaluación | `evaluacion:<id>` | — |
| `INTENTO_REGISTRADO` | Un usuario registra un intento de evaluación | `intento:<id>` | `evaluacion_id` |
| `EVALUACION_DESACTIVADA`, `EVALUACION_REACTIVADA` | Se desactiva o reactiva una evaluación | `evaluacion:<id>` | — |
| `CONTENIDO_CREADO`, `CONTENIDO_ACTUALIZADO`, `CONTENIDO_DESACTIVADO`, `CONTENIDO_REACTIVADO` | Administración de contenidos | `contenido:<id>` | `categoria_id` |
| `CATEGORIA_CREADA`, `CATEGORIA_ACTUALIZADA`, `CATEGORIA_DESACTIVADA`, `CATEGORIA_REACTIVADA` | Administración de categorías | `categoria:<id>` | — |

Nunca envíe la pregunta del usuario, la respuesta del tutor ni el texto de los contenidos: solo ids y el código del resultado.

**Alimenta:** ningún indicador de eventos; sirve para trazabilidad (quién consultó al tutor y con qué resultado, quién administra el material).
**Cambios:**
* Enviar `recurso_afectado` en las acciones que hoy lo mandan en `null` (evaluación e intento) y `evaluacion_id` en el intento.
* Añadir las acciones nuevas de administración (el squad confirma cuáles quiere auditar).
* El Gateway pone `X-Service-Name`; su servicio no tiene que enviarlo (si lo envía, debe ser `ms07`).
* Hoy también guarda cada evento en su tabla local `audit_event`. Cuando MS08 esté en producción puede dejar de hacerlo: MS08 es el único que guarda la auditoría.

### Indicadores y de dónde salen

| Indicador | Qué hecho lo alimenta |
|---|---|
| Participantes, notificados y % de confirmación | MS03 `NOTIFICATION_*` y `CONFIRM`; MS04 `REGISTRO_CHECKIN` y `CAMBIO_ESTADO_CHECKIN` |
| Check-ins por estado y punto de encuentro; personas que pidieron asistencia | MS04 `REGISTRO_CHECKIN` y `CAMBIO_ESTADO_CHECKIN` (`estado`, `punto_encuentro_id`) |
| Incidentes por categoría | MS05 `CREAR_INCIDENTE` (`prioridad`) |
| Tiempo hasta el check-in y de evacuación | MS06 `EVENT_STARTED` → primer check-in / primer `SAFE` |
| Tiempo hasta la primera atención; edificios o zonas más lentos | MS05 `CREAR_INCIDENTE` → `INICIAR_ATENCION` (`ubicacion_*`) |
| Comparación entre simulacros | Los mismos indicadores de varios eventos `SIMULACRO` |

## 5. Publique su catálogo de acciones

Cada servicio incluye en su documentación una tabla como esta (la de MS01 está en [RNF-MS01-10](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/ms01-identity-and-access/1_requirements.md#requerimientos-no-funcionales-rnf)):

| `accion` | Cuándo se emite | `recurso_afectado` | Evento | `atributos` |
|---|---|---|---|---|
| `REGISTRO_CHECKIN` | La persona registra su primer estado en el evento | `checkin:<id>` | Sí | `estado`, `punto_encuentro_id` |
| `LOGIN_FALLIDO` | Credenciales incorrectas | `null` | No | — |

## 6. Respuestas, reintentos y validación

| HTTP | `codigo` | Qué hacer |
|---|---|---|
| 202 | — | Listo. También se responde si el `id` ya existía. |
| 400 | `VALIDACION` | Evento mal formado: corrija su servicio, regístrelo en el log y no reintente. |
| 401 | `NO_AUTENTICADO` | Falta la clave de servicio o es inválida: revise `GATEWAY_SERVICE_KEY`. |
| 403 | `PROHIBIDO` | Su clave no está autorizada para la ruta: avise al equipo del Gateway. |
| 503 | `SERVICIO_NO_DISPONIBLE` | MS08 no puede guardar ahora: reintente si lo implementó, o registre en el log. |

Los errores usan el `ErrorResponse` de [Estándares §7.1](Estándares-de-Integración-y-Contratos-Transversales).

* **Reintentos (opcionales):** puede solo registrar el fallo en su log, o reintentar. Si reintenta, envíe siempre el mismo `id`, reintente solo ante timeout, `503` o `5xx` (nunca ante `4xx`), con espera creciente y un máximo de **5 intentos** y **24 horas**, y sin bloquear nunca la operación del usuario. La cola es solo para eventos de auditoría. MS08 es idempotente por `id`.
* **Orden:** MS08 ordena por `fecha_hora`, no por orden de llegada.
* **Qué valida MS08:** `modulo` entre `MS01` y `MS08`; `accion` con formato `^[A-Z][A-Z0-9_]*$`; `resultado` `EXITO` o `FALLO`; `tipo_evento` `SIMULACRO` o `REAL`, obligatorio si hay `evento_id` y, sin él, solo `REAL`; `fecha_hora` en UTC, no más de 5 minutos en el futuro ni más antigua que la retención; claves de primer nivel desconocidas se rechazan.

## 7. Quién consulta la auditoría

Su servicio **no** consulta la auditoría: la ofrece MS08 a los usuarios, con estos permisos ([Matriz Rol‐Permiso](Matriz-Rol‐Permiso)):

| Permiso | Qué permite ver |
|---|---|
| `ms08:audit_drill:read` | Registros de simulacros (`tipo_evento = SIMULACRO`) |
| `ms08:audit_real_event:read` | Registros de eventos reales (`tipo_evento = REAL`), con o sin evento |

* Quien tiene ambos ve todo, incluidos los registros administrativos.
* Asignación inicial: `ORGANIZADOR` → simulacros; `COORDINADOR` → eventos reales; `AUDITOR` y `ADMIN` → ambos.
* La auditoría es de solo lectura. **Retención: 6 meses** desde `fecha_hora`; después se elimina. Los indicadores por evento se conservan.

## 8. Pruebas locales

* No necesita MS08: use un servidor simulado (WireMock o similar) que responda `202`.
* Deje el envío apagado con una variable (p. ej. `AUDIT_ENABLED=false`) hasta que MS08 esté desplegado.
* Pruebe como mínimo: el cuerpo exacto que envía su servicio, que un fallo de MS08 no cambia la respuesta al usuario y que no incluye datos prohibidos.
* Antes de integrar: ¿envía `X-Service-Key` y `X-Correlation-ID`? ¿`fecha_hora` es la real, en UTC? ¿las acciones de un evento llevan `evento_id` y `tipo_evento`? ¿publicó su catálogo?
