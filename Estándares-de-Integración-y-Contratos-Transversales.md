# Estándares de Integración y API - CampusSeguro

Este documento establece los contratos transversales obligatorios para **todos los microservicios** desarrollados por los squads. El incumplimiento de estos estándares impedirá la integración con el API Gateway.

## 1. Cabeceras (Headers) y Seguridad

Los microservicios **no validan tokens JWT**. El API Gateway se encarga de esto e inyecta las siguientes cabeceras que cada microservicio debe consumir:

### Cabeceras de Entrada (Obligatorias en endpoints protegidos)
* `X-User-Id` *(String)*: ID del usuario autenticado (ej. `USR-1034`).
* `X-User-Role` *(String)*: Roles separados por coma para validación de permisos locales (ej. `ESTUDIANTE,ADMIN`).
* `X-Correlation-ID` *(String)*: UUID inyectado por el Gateway. **Obligatorio** registrarlo en logs de auditoría.

### Cabeceras de Salida
* `X-Correlation-ID` *(String)*: Debe incluirse en todas las respuestas hacia el cliente para trazabilidad.

## 2. Respuestas de Error Normalizadas

Todo error (4XX o 5XX) debe retornar estrictamente el siguiente esquema `ErrorResponse`. **Prohibido exponer stack traces.**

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

## 3. Códigos de Estado HTTP Obligatorios

* **200 OK:** Petición exitosa (GET, PUT, PATCH).
* **201 Created:** Creación exitosa (POST). Retornar el objeto creado.
* **400 Bad Request:** Error de sintaxis o validación de campos.
* **401 Unauthorized:** Ausencia de las cabeceras de identidad.
* **403 Forbidden:** El `X-User-Role` no tiene permisos para la acción solicitada.
* **404 Not Found:** Recurso inexistente.
* **409 Conflict:** Violación de unicidad (ej. correo duplicado).
* **422 Unprocessable Entity:** Falla de regla de negocio (ej. recurso inactivo).
* **500 Internal Server Error:** Excepción no controlada (mapeada a `ErrorResponse`).

## 4. Paginación de Colecciones

Toda consulta masiva debe estar paginada obligatoriamente usando *Query Parameters*:
* `page`: Índice de página (Inicia en `0`).
* `size`: Tamaño de página (Defecto: `20`, Máximo: `100`).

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

## 5. Control de Estado (Healthcheck)

Todo microservicio debe exponer un endpoint público y sin autenticación para que el API Gateway monitoree su disponibilidad:
* **Endpoint:** `GET /health` (o `GET /api/v1/health`)
* **Respuesta:** HTTP `200 OK`