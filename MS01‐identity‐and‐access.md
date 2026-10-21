# Guía de Integración con MS01 (Identidad y Acceso) para otros Squads

Este documento resume exclusivamente lo que los demás microservicios (MS02 a MS08) necesitan saber para integrarse con el modelo de seguridad, identidad y acceso de CampusSeguro.

## 1. El Modelo de Autenticación (Token Offloading)

Los microservicios individuales **no deben decodificar ni validar tokens JWT** en su código fuente. El flujo de seguridad centralizado funciona así:

1. MS01 genera un JWT firmado con RS256 tras un login exitoso.


2. El cliente web/móvil envía este token en la cabecera `Authorization: Bearer <token>`.


3. El **API Gateway** intercepta la petición, verifica la firma, expiración (60 min) y validez del token.


4. El Gateway elimina la cabecera `Authorization` y **inyecta tres nuevas cabeceras HTTP** con la identidad del usuario.


5. La petición llega a su microservicio (MS02-MS08) con la identidad garantizada y limpia en las cabeceras.



## 2. Cabeceras Obligatorias de Identidad

Todo endpoint protegido en CampusSeguro recibirá automáticamente estas cabeceras. Si faltan en una petición a un endpoint protegido, su microservicio debe responder `401 Unauthorized`.

| Cabecera | Descripción | Ejemplo |
| --- | --- | --- |
| `X-User-Id` | El identificador único del usuario autenticado. Úselo para registrar quién creó un recurso o hizo un check-in.

 | `USR-1034` |
| `X-User-Role` | Los roles vigentes del usuario, **separados por coma**. Úselo para autorizar la acción.

 | `ESTUDIANTE,BRIGADISTA` |
| `X-Correlation-ID` | UUID de trazabilidad generado por el Gateway. **Debe propagarlo** en todas sus peticiones salientes y en sus logs.

 | `c19b-472d-a12b` |

> **¿Cómo probar localmente sin el Gateway?**
> Al desarrollar en local (Postman, cURL, Insomnia), no necesita pedirle un JWT a MS01. Simplemente inyecte manualmente las cabeceras `X-User-Id` y `X-User-Role` en su cliente HTTP para simular cualquier usuario y rol.

## 3. Autorización y Permisos

La identidad se transporta mediante **Roles** (ej. `BRIGADISTA`), pero la autorización interna de su microservicio debe basarse en **Permisos** (ej. `ms05:incident:update`).

* **No asuma jerarquías:** Ningún rol hereda permisos de otro. Un usuario con múltiples roles recibe la unión de sus permisos.


* **Implementación:** Cada squad debe mapear internamente los roles recibidos en `X-User-Role` contra la **Matriz Rol-Permiso** oficial para decidir si aprueba o rechaza (403 Forbidden) la petición.



### Matriz de Roles (Catálogo Oficial)

Los valores exactos que pueden llegar en `X-User-Role` son: `ESTUDIANTE`, `PROFESOR`, `ADMINISTRATIVO`, `BRIGADISTA`, `COORDINADOR`, `ORGANIZADOR`, `ADMIN`, `AUDITOR`.

Consulte la [Matriz Rol-Permiso completa](https://www.google.com/search?q=3_matriz-roles-permisos.md) para programar las restricciones en los controladores de su microservicio.

## 4. Consumo de Datos de Usuario (Llamadas Síncronas)

Si su microservicio necesita mostrar información adicional del usuario (como sus nombres o correo) en una interfaz o reporte, no debe duplicar estos datos en su base de datos. Solo almacene el `X-User-Id`[cite: 15] y consulte a MS01 cuando requiera el detalle.

**Endpoint útil para otros squads:**

* `GET /api/v1/users/{id}`: Devuelve los datos básicos del usuario. Requiere que la petición lleve las cabeceras de identidad y que el solicitante sea `ADMIN` (o según los acuerdos de integración entre microservicios).



**Estructura de respuesta esperada:**

```json
{
  "id": "USR-1034",
  "primer_nombre": "María",
  "segundo_nombre": "José",
  "primer_apellido": "Pérez",
  "segundo_apellido": "Gómez",
  "correo": "maria.perez@escuelaing.edu.co",
  "roles": ["ESTUDIANTE"],
  "estado": "ACTIVO"
}

```

*(Nota: El contrato exacto de campos como `primer_nombre`, `primer_apellido`, etc., se define en la especificación OpenAPI de MS01)*[cite: 15].

## 5. Catálogo de Endpoints (MS01)

A continuación se listan los endpoints expuestos por **MS01 - Identidad y Acceso**[cite: 14]. 

**Regla de Integración (Servidor a Servidor):** Si su microservicio necesita consumir alguno de los endpoints protegidos de MS01 (por ejemplo, `GET /users/{id}` para obtener datos de un perfil), su petición HTTP interna **debe incluir obligatoriamente** las cabeceras `X-User-Id`, `X-User-Role` y `X-Correlation-ID`[cite: 14, 15].

### Endpoints Públicos (No requieren JWT ni cabeceras de identidad)
El API Gateway deja pasar estas peticiones directamente[cite: 14].

| Método | Ruta (`/api/v1`) | Propósito |
|---|---|---|
| `POST` | `/auth/register` | Registrar un nuevo usuario institucional[cite: 14]. |
| `POST` | `/auth/login` | Autenticar y emitir el token JWT[cite: 14]. |
| `POST` | `/auth/password/forgot` | Solicitar código de recuperación al correo[cite: 14]. |
| `POST` | `/auth/password/reset` | Restablecer la contraseña con el código[cite: 14]. |

### Endpoints Protegidos (Requieren cabeceras `X-User-*`)
El API Gateway o el microservicio llamador debe inyectar la identidad en las cabeceras[cite: 14, 15].

| Método | Ruta (`/api/v1`) | Acceso Requerido | Propósito |
|---|---|---|---|
| `POST` | `/auth/logout` | Autenticado | Cerrar sesión y auditar el evento[cite: 14]. |
| `PUT` | `/users/me/password` | Autenticado | Cambiar la contraseña de la sesión actual[cite: 14]. |
| `GET` | `/users/me` | Autenticado | Consultar el perfil propio (determinado por `X-User-Id`)[cite: 14]. |
| `PUT` | `/users/me` | Autenticado | Actualizar el perfil propio[cite: 14]. |
| `GET` | `/roles` | Autenticado | Consultar los roles y permisos propios (o todos si es ADMIN)[cite: 14]. |
| `GET` | `/users` | ADMIN | Listar, filtrar y buscar usuarios del sistema[cite: 14]. |
| `GET` | `/users/{id}` | ADMIN | Consultar la información detallada de un usuario específico[cite: 14]. |
| `PATCH` | `/users/status` | ADMIN | Activar o inactivar usuarios[cite: 14]. |
| `PATCH` | `/users/roles` | ADMIN | Agregar o retirar roles a los usuarios[cite: 14]. |

> **Nota sobre Auditoría:** MS01 no posee endpoints para consultar la auditoría[cite: 15]. La consulta de estos eventos de seguridad se delega y centraliza completamente en **MS08 (Analítica y Auditoría)**[cite: 14, 15].