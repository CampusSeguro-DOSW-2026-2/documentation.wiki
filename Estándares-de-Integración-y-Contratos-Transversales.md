# Estándares de Integración y API - CampusSeguro


**Ámbito:** Contratos transversales de cumplimiento obligatorio para el API Gateway (GW) y los microservicios MS01–MS08.
**Objetivo:** Estandarizar la integración independiente de los squads, eliminando divergencias en enrutamiento, cabeceras, autenticación, manejo de errores, paginación, trazabilidad y auditoría.

---

## 1. Enrutamiento, Red y CORS

### 1.1. Topología y Punto de Entrada

* **Ingreso Único:** Todo tráfico externo (Frontend, clientes, Postman) **DEBE** ingresar exclusivamente por el API Gateway.

* **Aislamiento:** Los puertos de MS01–MS08 **NO DEBEN** exponerse al exterior. Deben operar en una red interna autorizada.

* **Comunicación Interna (Inter-servicio):** Solo permitida si forma parte de un contrato de integración explícitamente definido.

* **Enrutamiento Opaco:** El GW no debe exponer al cliente direcciones internas, puertos ni nombres de contenedores.

| Práctica NO Permitida (Rechazo) | Práctica Permitida (Estándar) | 
| ----- | ----- | 
| Frontend invoca `http://localhost:8081/api/v1/...` | Frontend invoca Gateway: `http://localhost:8080/api/v1/...` | 
| Hardcodear URLs de otros servicios en el código. | Configurar destinos por ambiente (variables de entorno). | 
| Usar `localhost` hacia otro contenedor Docker. | Usar resolución DNS interna de Docker (ej. `http://ms01-service:8081`). | 

* **Regla de Configuración:** El Gateway y los microservicios deben resolver las URIs de destino externamente. Un microservicio **NO** debe declarar variables con su propia URL para habilitar el enrutamiento del GW.

### 1.2. Prefijos y Preservación de Contratos

* **Prefijo Obligatorio:** Todo endpoint funcional **DEBE** operar bajo `/api/v1/`.

* **Correspondencia:** Las rutas del GW deben mapear exactamente con el OpenAPI publicado. Prohibido inventar rutas, métodos o prefijos no documentados.

* **Preservación:** El GW debe mantener inalterados el método HTTP, la ruta, query parameters y el payload, modificando únicamente las cabeceras técnicas definidas en la Sección 2.

### 1.3. Excepciones de Autenticación (Rutas Públicas)

Solo los siguientes endpoints de MS01 están exentos de validación JWT en el Gateway:

| Método | Ruta Exacta | 
| ----- | ----- | 
| `POST` | `/api/v1/auth/register` | 
| `POST` | `/api/v1/auth/login` | 
| `POST` | `/api/v1/auth/password/forgot` | 
| `POST` | `/api/v1/auth/password/reset` | 
| `GET` | `/actuator/health` *(Expuesto solo en la entrada del Gateway)* | 

* Prohibido declarar comodines públicos como `/api/v1/auth/**`.

* **Swagger/OpenAPI:** Habilitado localmente. Su exposición en ambientes desplegados requiere aprobación explícita y ruta acordada.

### 1.4. Gestión de CORS

* **Responsabilidad:** Administrado **únicamente** en el Gateway.

* **Restricción MS:** Los microservicios **NO DEBEN** usar `@CrossOrigin` ni filtros CORS.

* **Orígenes:** Configurados por ambiente. Prohibido usar `*` con credenciales habilitadas.

* **Métodos Permitidos:** Limitado a los documentados en OpenAPI (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) y `OPTIONS` (preflight).

* **Cabeceras Permitidas:** Restringidas a `Authorization`, `Content-Type`, `Accept` y `X-Correlation-ID`. El cliente **NO DEBE** enviar `X-User-Id` ni `X-User-Role`.

* **Procesamiento:** `OPTIONS` se resuelve en el GW (sin validar JWT, sin invocar MS). Peticiones de orígenes no autorizados se rechazan de inmediato.

## 2. Identidad y Autorización (Contrato JWT)

### 2.1. Delegación de Responsabilidades

1. **MS01:** Único responsable de autenticar y emitir JWT.

2. **Gateway:** Único responsable de validar firma y caducidad del JWT. No gestiona sesiones, no valida contraseñas ni autoriza reglas de negocio.

3. **Microservicios (MS02-MS08):** **NO DEBEN** re-validar el JWT. Confían en la identidad inyectada por el GW vía cabeceras. Ejecutan la validación de permisos de negocio (autorización).

### 2.2. Restricciones del Token

* **Algoritmo:** `RS256` estricto.

* **Claims Obligatorios:** `iss`, `aud`, `sub`, `roles`, `iat`, `exp` (conforme a `4_jwt-spec.md`).

* **Rechazo Automático (GW):** Tokens con firma, emisor, audiencia, vigencia o estructura inválida son descartados sin consultar a MS01.

### 2.3. Transmutación de Cabeceras

| Cabecera | Dirección | Restricción / Tratamiento | 
| ----- | ----- | ----- | 
| `Authorization` | Cliente → GW | El GW requiere `Bearer <JWT>`. **El GW DEBE eliminar esta cabecera** antes de enrutar al MS. | 
| `X-User-Id` | GW → MS | Inyectada por el GW. Extraída del claim `sub`. | 
| `X-User-Role` | GW → MS | Inyectada por el GW. Extraída del claim `roles` (ej. `ESTUDIANTE,BRIGADISTA`). | 
| `X-Correlation-ID` | Transversal | UUID v4. Se preserva si existe, se genera si falta. Propagado a MS y devuelto al cliente. | 

**Reglas de Inyección de Identidad:**

1. **Sanitización:** El GW **DEBE** purgar cualquier `X-User-Id` o `X-User-Role` enviado originalmente por el cliente (case-insensitive).

2. **Rutas Protegidas:** El GW inyecta `X-User-Id` y `X-User-Role`. El MS **DEBE** exigir su presencia; si falta, procesar como error 401.

3. **Rutas Públicas:** El GW purga identidades del cliente pero **NO** inyecta identidad al MS.

4. **OpenAPI MS:** Los MS deben documentar estas cabeceras explícitamente. **NO DEBEN** declarar `bearerAuth` como security scheme para el MS.

## 3. Catálogo y Matriz de Roles

### 3.1. Identificadores Estrictos

Valores inmutables, únicos y obligatoriamente en MAYÚSCULAS:
`ESTUDIANTE`, `PROFESOR`, `ADMINISTRATIVO`, `BRIGADISTA`, `COORDINADOR`, `ORGANIZADOR`, `ADMIN`, `AUDITOR`.
*Prohibido el uso de alias, sinónimos o variaciones de capitalización.*

### 3.2. Declaración en OpenAPI (Metadata)

La autorización recae en el microservicio, pero la restricción **DEBE** declararse en OpenAPI utilizando las siguientes extensiones:

```
x-permiso: ms02:building:write
x-roles: [ADMIN, COORDINADOR]

```

*(Esta metadata es documentacional; el MS debe implementar el control lógico de la matriz de permisos correspondiente en su código).*

## 4. Estructura de Error Estándar (`ErrorResponse`)

Toda respuesta HTTP `4xx` y `5xx` (del GW o MS) **DEBE** acatar el siguiente esquema.
**Estrictamente prohibido:** Exponer stack traces, secretos, tokens, hashes o detalles de infraestructura.

**Esquema JSON:**

```
{
  "status": 400,
  "codigo": "VALIDACION",
  "mensaje": "Datos de entrada inválidos.",
  "errores": [
    {
      "campo": "primer_nombre",
      "mensaje": "El primer nombre debe tener entre 2 y 30 letras."
    }
  ],
  "correlation_id": "c19b472d-7a2a-4d3b-a12b-abcdef123456"
}

```

**Restricciones de Campos:**

* `status` (int, obligatorio): Exactamente igual al HTTP status code.

* `codigo` (string, obligatorio): Identificador estable en `SNAKE_CASE` (ej. `ERROR_INTERNO`).

* `mensaje` (string, obligatorio): Texto seguro y descriptivo.

* `errores` (array, obligatorio): Lista de objetos `{campo, mensaje}`. Si es general, enviar `[]`.

* `correlation_id` (string, obligatorio): Idéntico al header `X-Correlation-ID`.

**Intervención del Gateway:**
Si un MS devuelve un `ErrorResponse` mal formado, el GW lo enmascara devolviendo un `502 Bad Gateway` genérico y estandarizado, evitando fuga de datos.

## 5. Matriz de Estados HTTP

| HTTP Code | Uso Normativo | Código de Error Sugerido (`codigo`) | 
| ----- | ----- | ----- | 
| `200` / `201` / `204` | Operación exitosa (OK / Creado / Sin Contenido). | *(No aplica el objeto ErrorResponse)* | 
| `400 Bad Request` | Payload mal formado, campos inválidos o formato incorrecto. | `VALIDACION` / `CODIGO_INVALIDO` | 
| `401 Unauthorized` | JWT ausente/inválido o cabeceras de identidad ausentes. | `NO_AUTENTICADO` / `CREDENCIALES_INCORRECTAS` | 
| `403 Forbidden` | Autenticado pero sin los permisos funcionales requeridos. | `PROHIBIDO` / `CUENTA_INACTIVA` | 
| `404 Not Found` | Recurso o ruta inexistente. | `NO_ENCONTRADO` | 
| `405 Method Not Allowed` | Verbo HTTP no soportado por la ruta. | `METODO_NO_PERMITIDO` | 
| `409 Conflict` | Conflicto de estado o dato duplicado. | `CONFLICTO` | 
| `422 Unprocessable` | Payload sintácticamente correcto pero viola regla de negocio. | `REGLA_NEGOCIO` | 
| `500 Internal Error` | Falla técnica no controlada en el servicio. | `ERROR_INTERNO` | 
| `502 Bad Gateway` | Fallo de conexión o respuesta upstream mal formada. | `SERVICIO_NO_DISPONIBLE` | 
| `503 Service Unavail.` | Destino fuera de servicio. | `SERVICIO_NO_DISPONIBLE` | 
| `504 Gateway Timeout` | Supera timeout estático del GW (3000 ms default). | `TIEMPO_AGOTADO` | 

*(El GW propaga los estados sin mutarlos, salvo en casos de caídas de red o timeouts).*

## 6. Observabilidad: Logs y Correlación

### 6.1. Correlación (`X-Correlation-ID`)

* Se exige un formato UUID v4 (ej. `c19b472d-7a2a-4d3b-a12b-abcdef123456`).

* Los microservicios **DEBEN** recuperar este valor de la petición entrante, incluirlo en la consola/salida de logs, y reenviarlo en cualquier llamada HTTP subsecuente (incluyendo eventos a MS08).

### 6.2. Logs Técnicos

* **Contenido Mínimo (GW):** Timestamp, Correlation ID, Method, Path, HTTP Status, Duration, Upstream Destination.

* **Restricción de Seguridad:** **NO SE DEBEN** registrar tokens completos, payloads con PII (información personal), contraseñas o datos criptográficos bajo ninguna circunstancia.

## 7. Paginación y Ciclo de Vida de Entidades

### 7.1. Estándar de Paginación

Endpoints que retornen colecciones masivas deben implementar los siguientes query parameters estrictos (prohibido usar `limit`/`offset`):

* `page`: Índice basado en 0 (Default: 0).

* `size`: Registros por página. (Default: 20, Min: 1, Max: 100).

**Estructura de Respuesta Obligatoria:**

```
{
  "contenido": [...],
  "page": 0,
  "size": 20,
  "total_elementos": 150,
  "total_paginas": 8
}

```

### 7.2. Inactivación Lógica

Entidades maestras con concepto de estado (`ACTIVO`/`INACTIVO`) **DEBEN** utilizar mutaciones de estado en lugar de borrado físico (`DELETE`), a menos que la especificación de dominio dicte lo contrario.

## 8. Monitoreo (Healthchecks)

* **Ruta estándar:** `GET /actuator/health`

* **Gateway:** Expuesto al exterior de forma pública. Retorna `200 OK` con payload `{"status":"UP"}` sin detalles.

* **Microservicios:** Limitado a la red interna. Mismo payload `{"status":"UP"}` o `503 {"status":"DOWN"}` si falla.

* **Restricciones:** Tiempo de respuesta objetivo `≤ 200 ms`. Prohibido realizar llamadas en cascada a otros servicios para determinar el healthcheck básico, ni exponer topologías o secretos en el payload.

## 9. Auditoría Funcional (Integración MS08)

El Gateway **NO** realiza captura de analítica de negocio. Cada microservicio es responsable de emitir sus eventos de auditoría funcional directamente hacia MS08, cumpliendo este contrato:

* **Correlación:** Inyección del `X-Correlation-ID` en el evento.

* **Campos Obligatorios:** `usuario_id` (nullable si es anónimo), `modulo`, `accion` (ej. `CAMBIO_ESTADO_RUTA`), `recurso_afectado`, `fecha_hora` (ISO 8601 UTC), `resultado` (`EXITOSO`, `FALLIDO`).

* **Manejo de Fallos:** Los squads deben acatar la política de reintentos y tolerancia a fallos estipulada en el OpenAPI de MS08. Prohibido crear colas o endpoints alternativos (shadow-IT) no documentados.
