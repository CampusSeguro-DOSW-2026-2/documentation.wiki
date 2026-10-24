# Estándares de Integración y API - CampusSeguro

Contratos transversales para el **API Gateway (GW)** y los microservicios (**MS01 a MS08**).

---

## 1. Enrutamiento, Prefijos y CORS

* **Punto de entrada único (Tráfico Externo):** Todo tráfico externo (Postman/Frontend) debe pasar obligatoriamente por el Gateway (http://localhost:8080/api/v1).
  * PROHIBIDO (Frontend): http://localhost:8081/api/v1/usuarios (Llamar directo al microservicio)
  * PERMITIDO (Frontend): http://localhost:8080/api/v1/usuarios (Llamar a través del Gateway)
* **Aislamiento de Microservicios (Tráfico Interno con Variables de entorno):** Los microservicios no deben tener URLs fijas (hardcodeadas) en su código. Deben usar una variable de entorno para que el Gateway los pueda enrutar en cualquier entorno (Local o Docker/Nube).
  * PROHIBIDO (Código): String url = "http://localhost:8081";
  * PERMITIDO (Archivo .env / Propiedades): MICROSERVICE_URL=http://localhost:8081 (En local) o MICROSERVICE_URL=http://ms01-service:8081 (En Docker/Nube).

* **Prefijo base:** Todos los endpoints funcionales inician con `/api/v1/`.
* **CORS:** Gestionado únicamente por el API Gateway. No usar `@CrossOrigin` ni filtros CORS en MS01–MS08.
* **Rutas públicas (sin JWT en Gateway):**
  * `POST /api/v1/auth/register`
  * `POST /api/v1/auth/login`
  * `POST /api/v1/auth/password/forgot`
  * `POST /api/v1/auth/password/reset`
* **Healthcheck:** `GET /actuator/health` es público únicamente
  en la entrada del Gateway. Los healthchecks de MS01–MS08
  son internos y no deben exponerse directamente al exterior.
* **Documentación OpenAPI/Swagger:** habilitada en desarrollo
  local. No se expone públicamente en ambientes desplegados por
  defecto. Su publicación requiere una decisión explícita y una
  ruta de acceso acordada.

---

## 2. Cabeceras y Seguridad JWT

Los microservicios no validan tokens JWT ni incluyen `bearerAuth` en sus contratos OpenAPI. El Gateway valida el token e inyecta la identidad.

### Payload del JWT (Emitido por MS01)
* `sub` *(String)*: ID del usuario (`USR-1034`).
* `roles` *(Array)*: Roles activos (`["ESTUDIANTE", "BRIGADISTA"]`).

### Regla Anti-Spoofing (API Gateway)
El Gateway elimina cualquier cabecera `X-User-Id` o `X-User-Role` enviada por el cliente externo antes de inyectar los valores extraídos del JWT.

### Cabeceras de Entrada (MS01 a MS08)
* `X-User-Id` *(String)*: ID del usuario autenticado (`USR-1034`).
* `X-User-Role` *(String)*: Roles separados por coma sin espacios (`ESTUDIANTE,BRIGADISTA`).
* `X-Correlation-ID` *(String)*: UUID v4 generado o propagado por el Gateway. Se registra en logs y se propaga a otros servicios.

### Cabecera de Salida (Todas las respuestas 2XX, 4XX, 5XX)
* `X-Correlation-ID` *(String)*

---

## 3. Catálogo de Roles y Permisos OpenAPI

Valores únicos en mayúsculas:
* `ESTUDIANTE`, `PROFESOR`, `ADMINISTRATIVO`, `BRIGADISTA`, `COORDINADOR`, `ORGANIZADOR`, `ADMIN`, `AUDITOR`.

Extensiones para declarar permisos en `swagger.yml`:
```yaml
x-permiso: ms02:building:write
x-roles: [ADMIN]
```

---

## 4. Esquema de Error (`ErrorResponse`)

Formato único para respuestas 4XX y 5XX en Gateway y microservicios (sin exponer stack traces). Si no hay errores por campo, enviar `"errores": []`.

```json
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
  "correlation_id": "c19b-472d-a12b"
}
```

---

## 5. Estados HTTP y Códigos de Error

| HTTP Status | Caso de uso | Valor del campo `codigo` |
| :--- | :--- | :--- |
| **200 OK** | `GET`, `PUT`, `PATCH` o acciones `POST` (`/login`, `/logout`). | N/A |
| **201 Created** | Creación (`POST`). Retorna el objeto creado. | N/A |
| **400 Bad Request** | Datos inválidos, ID mal formado o código vencido. | `VALIDACION` \| `CODIGO_INVALIDO` |
| **401 Unauthorized** | Sin JWT/inválido en Gateway, sin cabeceras `X-User-*` o login fallido. | `NO_AUTENTICADO` \| `CREDENCIALES_INCORRECTAS` |
| **403 Forbidden** | Sin permisos, auto-modificación restringida o cuenta inactiva. | `PROHIBIDO` \| `CUENTA_INACTIVA` |
| **404 Not Found** | Recurso o ruta inexistente. | `NO_ENCONTRADO` |
| **409 Conflict** | Dato duplicado o recurso referenciado por ruta activa. | `CONFLICTO` |
| **422 Unprocessable** | Falla de regla de negocio (ej. operar sobre recurso `INACTIVO`). | `REGLA_NEGOCIO` |
| **500 Internal Error** | Error no controlado del servidor. | `ERROR_INTERNO` |
| **502 / 503** | Microservicio destino caído o inaccesible. | `SERVICIO_NO_DISPONIBLE` |
| **504 Timeout** | Microservicio destino supera los `3000 ms` de espera. | `TIEMPO_AGOTADO` |

---

## 6. Paginación e Inactivación Lógica

### Paginación
Query Parameters para consultas masivas (no usar `limit` ni `offset`):
* `page`: Índice de página (inicia en `0`, defecto: `0`).
* `size`: Tamaño de página (mín: `1`, defecto: `20`, máx: `100`).

```json
{
  "contenido": [ ... ],
  "page": 0,
  "size": 20,
  "total_elementos": 150,
  "total_paginas": 8
}
```
*Nota: Catálogos acotados (`/roles`, `/buildings`, `/safe-zones`, `/evacuation-routes`) pueden retornar un `array` directo.*

### Inactivación Lógica
No se usa borrado físico (`DELETE`) en entidades maestras. Se inactivan mediante `PATCH` cambiando el estado entre `ACTIVO` e `INACTIVO`.

---

## 7. Healthcheck

Implementado con Spring Boot Actuator en el Gateway y todos los microservicios:
* **Endpoint público:** `GET /actuator/health`
* **Respuesta:** HTTP `200 OK` (`{"status": "UP"}`) en $\le 200\text{ ms}$.

---

## 8. Auditoría (Hacia MS08)

Los microservicios no exponen endpoints de auditoría; envían los eventos a `ms08-analytics-and-audit` propagando el `X-Correlation-ID` (el siguiente debe verificarse directamnete por ):

Registro Técnico (transverssal): 

Las acciones administrativas y de seguridad (login, logout, cambios de roles, activación/inactivación de entidades) propagan X-Correlation-ID con los datos mínimos exigidos por la arquitectura:   usuario_id, modulo (MS01–MS08), accion, recurso_afectado, fecha_hora, resultado (EXITOSO | FALLIDO) y correlation_id.   

Métricas y Analítica de Dominio (Pendiente):

Nota de integración: Los contratos de eventos tipados necesarios para calcular los indicadores del simulacro (tiempos de respuesta, check-ins consolidados por punto de encuentro, confirmación de alertas e incidentes) están pendientes por definición y publicación del contrato OpenAPI de MS08. Cada squad integrará dichos payloads una vez MS08 formalice sus contratos. Por elmoemnto se tiene algo similar a:

```json
{
  "usuario_id": "USR-1034",
  "accion": "CAMBIO_ESTADO_RUTA",
  "modulo": "MS02",
  "recurso_afectado": "evacuation-routes/7",
  "fecha_hora": "2026-10-20T15:30:00Z",
  "resultado": "EXITOSO",
  "detalle": "Estado cambiado a BLOQUEADA",
  "correlation_id": "c19b-472d-a12b"
}
```