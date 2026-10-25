# MS01 — Identidad y acceso: guía de integración

Lo que los demás squads (MS02–MS08) y el Gateway necesitan de MS01. Las reglas generales (JWT, cabeceras, errores) están en los [Estándares](Estándares-de-Integración-y-Contratos-Transversales) y no se repiten aquí.

**Documentación completa y contrato:** [`documentation/ms01-identity-and-access`](https://github.com/CampusSeguro-DOSW-2026-2/documentation/tree/main/ms01-identity-and-access) · [`swagger.yml`](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/ms01-identity-and-access/api/swagger.yml)

## 1. Qué recibe su microservicio

MS01 emite el JWT al hacer login. El Gateway lo valida y su servicio **nunca lo ve**: solo recibe estas cabeceras:

| Cabecera | Ejemplo | Uso en su servicio |
|---|---|---|
| `X-User-Id` | `3f6c2a9e-8b1d-4c7a-9e2f-1a5b7c9d0e42` | UUID del usuario. Guárdelo como referencia (p. ej. quién hizo el check-in). |
| `X-User-Role` | `BRIGADISTA,ESTUDIANTE` | Roles separados por coma. Autorice con la [Matriz Rol‐Permiso](Matriz-Rol‐Permiso). |
| `X-Correlation-ID` | `c19b472d-7a2a-4d3b-a12b-abcdef123456` | Inclúyalo en sus logs, errores y llamadas salientes. |

* Si faltan `X-User-Id` o `X-User-Role` en un endpoint protegido, responda `401 NO_AUTENTICADO`.
* Un cambio de roles o de estado se refleja cuando el usuario vuelve a iniciar sesión (máximo 60 min).
* **Pruebas locales:** no necesita MS01 ni un JWT; envíe las cabeceras a mano desde Postman.

## 2. Datos de usuario

No duplique datos personales en su base de datos: almacene solo el UUID (`X-User-Id`). Hoy, la consulta de otros usuarios (`GET /api/v1/users/{id}`) solo está permitida para `ADMIN` y `AUDITOR`. Si su servicio necesita mostrar datos de otros usuarios (p. ej. nombres de brigadistas), regístrelo en la decisión abierta n.º 2 de los [Estándares](Estándares-de-Integración-y-Contratos-Transversales).

## 3. Endpoints (prefijo `/api/v1`)

| Método | Ruta | Acceso | Permiso |
|---|---|---|---|
| `POST` | `/auth/register` | Público | — |
| `POST` | `/auth/login` | Público | — |
| `POST` | `/auth/password/forgot` | Público | — |
| `POST` | `/auth/password/reset` | Público | — |
| `POST` | `/auth/logout` | Todos los roles | `ms01:session:logout` |
| `PUT` | `/users/me/password` | Todos los roles | `ms01:password:change` |
| `GET` | `/users/me` | Todos los roles | `ms01:profile:read` |
| `PUT` | `/users/me` | Todos los roles | `ms01:profile:write` |
| `GET` | `/roles` | Todos (ADMIN recibe el catálogo completo) | `ms01:role:read_own` / `ms01:role:read_all` |
| `GET` | `/users` | ADMIN, AUDITOR | `ms01:user:read` |
| `GET` | `/users/{id}` | ADMIN, AUDITOR | `ms01:user:read` |
| `PATCH` | `/users/status` | ADMIN | `ms01:user:status` |
| `PATCH` | `/users/roles` | ADMIN | `ms01:user:roles` |

## 4. Auditoría

MS01 no expone endpoints de auditoría. Emite a MS08 (según los Estándares, `modulo: MS01`) las acciones `REGISTRO`, `LOGIN`, `LOGOUT`, `CAMBIO_ROL`, `CAMBIO_ESTADO`, `CAMBIO_CONTRASENA` y `RECUPERACION`. La consulta de esos eventos la ofrece MS08.
