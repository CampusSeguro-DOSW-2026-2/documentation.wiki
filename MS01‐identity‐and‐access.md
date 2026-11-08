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

No duplique datos personales en su base de datos: almacene solo el UUID (`X-User-Id`). Para obtener datos de otros usuarios desde su servicio use las rutas internas de MS01, a través del Gateway con su clave de servicio ([Estándares §5](Estándares-de-Integración-y-Contratos-Transversales)):

| Ruta | Uso |
|---|---|
| `POST /api/v1/users/batch` | Hasta 100 usuarios por id. Devuelve `usuarios` y `no_encontrados`. |
| `GET /api/v1/users/by-role?rol=…` | Usuarios con un rol, paginado (p. ej. todos los `BRIGADISTA`). |

* Devuelven activos e inactivos: filtre por `estado`.
* Su servicio debe estar autorizado en MS01 (hoy `ms03` y `ms05`). Para agregar otro, pídalo al squad de MS01 y registre la llamada en los Estándares §5.
* Contrato: tag *Interno (servicios)* del [`swagger.yml`](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/ms01-identity-and-access/api/swagger.yml).

## 3. Endpoints y auditoría

* **Endpoints, acceso y permisos:** tabla en [`1_requirements.md` → API](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/ms01-identity-and-access/1_requirements.md#api-ms01-identity-and-access). El contrato está en el [`swagger.yml`](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/ms01-identity-and-access/api/swagger.yml).
* **Auditoría:** MS01 no expone endpoints de auditoría. Las acciones que emite a MS08 están en [RNF-MS01-10](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/ms01-identity-and-access/1_requirements.md#requerimientos-no-funcionales-rnf). La consulta de esos eventos la ofrece MS08.
