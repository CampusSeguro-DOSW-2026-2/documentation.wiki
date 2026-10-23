# Estándares de Integración y API - CampusSeguro

Este documento establece los contratos transversales obligatorios para **todos los microservicios** desarrollados por los squads. El incumplimiento de estos estándares impedirá la integración con el API Gateway y con otros módulos del ecosistema.

## 1. Cabeceras (Headers) y Seguridad

Los microservicios **no validan tokens JWT**. (Está estrictamente prohibido incluir configuraciones de `bearerAuth` u otra validación directa en los contratos OpenAPI locales). El API Gateway se encarga de esto de forma centralizada e inyecta las siguientes cabeceras que cada microservicio debe consumir:

### Cabeceras de Entrada (Obligatorias en endpoints protegidos)
- `X-User-Id` *(String)*: ID del usuario autenticado (ej. `USR-1034`).
- `X-User-Role` *(String)*: Roles separados por coma para validación de permisos locales (ej. `ESTUDIANTE,ADMIN`).
- `X-Correlation-ID` *(String)*: UUID inyectado por el Gateway. **Obligatorio** registrarlo en logs de auditoría y propagarlo en llamadas asíncronas o síncronas a otros servicios (ej. MS08).

### Cabeceras de Salida
- `X-Correlation-ID` *(String)*: Debe incluirse en todas las respuestas hacia el cliente para trazabilidad de principio a fin.

## 2. Catálogo Oficial de Roles

Para autorizar operaciones mediante la cabecera `X-User-Role`, los microservicios deben usar **exclusivamente** la nomenclatura oficial definida en la arquitectura. Está prohibido utilizar variables en inglés (ej. `COORDINATOR`, `AUDITOR`) o inventar nuevos roles. Los valores exactos son:
- `ESTUDIANTE`, `PROFESOR`, `ADMINISTRATIVO`, `BRIGADISTA`, `COORDINADOR`, `ORGANIZADOR`, `ADMIN`, `AUDITOR`.

## 3. Respuestas de Error Normalizadas

Todo error (4XX o 5XX) debe retornar estrictamente el siguiente esquema `ErrorResponse`. **Prohibido exponer stack traces de Java/Spring.**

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

## 4. Catálogo de Códigos de Error (Campo `codigo`)

Para garantizar que el frontend y el API Gateway procesen los errores programáticamente, el campo `"codigo"` del JSON de error debe usar exclusivamente los siguientes valores estándar (en mayúsculas y sin espacios):

- **`VALIDACION`**: Para HTTP 400 (errores de formato, validación de datos o campos faltantes).
- **`NO_ENCONTRADO`**: Para HTTP 404 (el recurso solicitado no existe en la base de datos).
- **`PROHIBIDO`**: Para HTTP 403 (el rol del usuario no tiene permisos para la acción solicitada).
- **`CONFLICTO`**: Para HTTP 409 (choques de estado, duplicidad de datos como correos, o violaciones de unicidad).
- **`REGLA_NEGOCIO`**: Para HTTP 422 (fallas de lógica del dominio, por ejemplo, intentar operar sobre un recurso inactivo).
- **`ERROR_INTERNO`**: Para HTTP 500 (excepciones no controladas del servidor).

## 5. Códigos de Estado HTTP Obligatorios

- **200 OK:** Petición exitosa (GET, PUT, PATCH).
- **201 Created:** Creación exitosa (POST). Retornar el objeto creado de forma inmediata.
- **400 Bad Request:** Error de sintaxis o validación de campos. (Acompañado de código `VALIDACION`).
- **401 Unauthorized:** Ausencia de las cabeceras de identidad (Gateway bloqueó la petición o faltan las variables inyectadas).
- **403 Forbidden:** El `X-User-Role` no tiene permisos para la acción solicitada. (Acompañado de código `PROHIBIDO`).
- **404 Not Found:** Recurso inexistente. (Acompañado de código `NO_ENCONTRADO`).
- **409 Conflict:** Violación de unicidad. (Acompañado de código `CONFLICTO`).
- **422 Unprocessable Entity:** Falla de regla de negocio. (Acompañado de código `REGLA_NEGOCIO`).
- **500 Internal Server Error:** Excepción no controlada (mapeada al cuerpo `ErrorResponse` con código `ERROR_INTERNO`).

## 6. Paginación de Colecciones

Toda consulta masiva debe estar paginada obligatoriamente usando *Query Parameters* en la URL. No se permite el uso de variables diferentes como `limit` u `offset`:
- `page`: Índice de página (Inicia en `0`).
- `size`: Tamaño de página (Defecto: `20`, Máximo: `100`).

**Esquema de salida obligatorio:**
```json
{
  "contenido": [ ... ],
  "page": 0,
  "size": 20,
  "total_elementos": 150,
  "total_paginas": 8
}
```

## 7. Control de Estado (Healthcheck)

Todo microservicio debe exponer un endpoint público y sin requerimiento de identidad para que el API Gateway pueda monitorear su disponibilidad y no enrutar tráfico a contenedores caídos:
- **Endpoint:** `GET /health` (o `GET /api/v1/health`)
- **Respuesta:** HTTP `200 OK`