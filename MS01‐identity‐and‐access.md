<html><head></head><body>
<h2>API: ms01-identity-and-access</h2>
<p>Usuarios, autenticación, roles, permisos y sesiones.</p>

Categoría | Método | Ruta (/api/v1) | Acceso | RF asociado
-- | -- | -- | -- | --
Autenticación y sesión | POST | /auth/register | Público | 01
  | POST | /auth/login | Público | 02
  | POST | /auth/logout | Autenticado | 04
Recuperación y cambio de clave | POST | /auth/password/forgot | Público | 08
  | POST | /auth/password/reset | Público | 08
  | PUT | /users/me/password | Autenticado | 08
Perfil propio | GET | /users/me | Autenticado | 03, 05, 06
  | PUT | /users/me | Autenticado | 06
Administración de usuarios | GET | /users | ADMIN | 05, 07
  | GET | /users/{id} | ADMIN | 05, 07
  | PATCH | /users/status | ADMIN | 07
Roles y permisos | GET | /roles | ADMIN | 05
  | PUT | /users/{id}/roles | ADMIN | 05
Auditoría | GET | /auth/audit-events | AUDITOR, ADMIN | 09


<p><strong>Valores permitidos:</strong> <code>status</code>: <code>ACTIVO</code>, <code>INACTIVO</code> · <code>roles</code>: <code>ESTUDIANTE</code>, <code>PROFESOR</code>, <code>ADMINISTRATIVO</code>, <code>BRIGADISTA</code>, <code>COORDINADOR</code>, <code>ORGANIZADOR</code>, <code>ADMIN</code>, <code>AUDITOR</code> · <code>action</code>: <code>REGISTRO</code>, <code>LOGIN</code>, <code>LOGOUT</code>, <code>CAMBIO_ROL</code>, <code>CAMBIO_ESTADO</code>, <code>CAMBIO_CONTRASENA</code>, <code>RECUPERACION</code>, <code>TOKEN_INVALIDO</code> · <code>result</code>: <code>EXITO</code>, <code>FALLO</code>.</p>
<hr>
<h2>JSON</h2>
<h3>POST <code>/auth/register</code></h3>
<p>Request</p>
<pre><code class="language-json">{
  "email": "maria.perez@escuelaing.edu.co",
  "fullName": "María José Pérez",
  "password": "Campus#2026",
  "confirmPassword": "Campus#2026"
}
</code></pre>
<p>Response <code>201</code></p>
<pre><code class="language-json">{
  "id": "USR-1034",
  "email": "maria.perez@escuelaing.edu.co",
  "roles": ["ESTUDIANTE"],
  "status": "ACTIVO"
}
</code></pre>
<h3>POST <code>/auth/login</code></h3>
<p>Request</p>
<pre><code class="language-json">{
  "email": "maria.perez@escuelaing.edu.co",
  "password": "Campus#2026"
}
</code></pre>
<p>Response <code>200</code></p>
<pre><code class="language-json">{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "tokenType": "Bearer",
  "expiresIn": 3600,
  "user": {
    "id": "USR-1034",
    "email": "maria.perez@escuelaing.edu.co",
    "roles": ["ESTUDIANTE"]
  }
}
</code></pre>
<h3>POST <code>/auth/logout</code></h3>
<p>Sin cuerpo. Response <code>200</code></p>
<pre><code class="language-json">{ "message": "Sesión cerrada." }
</code></pre>
<h3>POST <code>/auth/password/forgot</code></h3>
<p>Request</p>
<pre><code class="language-json">{ "email": "maria.perez@escuelaing.edu.co" }
</code></pre>
<p>Response <code>200</code> (igual exista o no el correo)</p>
<pre><code class="language-json">{ "message": "Si el correo está registrado, enviamos un código de recuperación." }
</code></pre>
<h3>POST <code>/auth/password/reset</code></h3>
<p>Request</p>
<pre><code class="language-json">{
  "email": "maria.perez@escuelaing.edu.co",
  "code": "482913",
  "newPassword": "Nueva#2026",
  "confirmNewPassword": "Nueva#2026"
}
</code></pre>
<p>Response <code>200</code></p>
<pre><code class="language-json">{ "message": "Contraseña actualizada. Inicie sesión de nuevo." }
</code></pre>
<h3>PUT <code>/users/me/password</code></h3>
<p>Request</p>
<pre><code class="language-json">{
  "currentPassword": "Campus#2026",
  "newPassword": "Nueva#2026",
  "confirmNewPassword": "Nueva#2026"
}
</code></pre>
<p>Response <code>200</code></p>
<pre><code class="language-json">{ "message": "Contraseña actualizada." }
</code></pre>
<h3>GET <code>/users/me</code></h3>
<p>Response <code>200</code></p>
<pre><code class="language-json">{
  "id": "USR-1034",
  "fullName": "María José Pérez",
  "email": "maria.perez@escuelaing.edu.co",
  "roles": ["ESTUDIANTE"],
  "permissions": ["ROUTE_VIEW", "CHECKIN_CREATE", "TUTOR_USE"],
  "status": "ACTIVO"
}
</code></pre>
<h3>PUT <code>/users/me</code></h3>
<p>Request (solo <code>fullName</code> es editable)</p>
<pre><code class="language-json">{ "fullName": "María José Pérez Gómez" }
</code></pre>
<p>Response <code>200</code>: igual a <code>GET /users/me</code>.</p>
<h3>GET <code>/users</code></h3>
<p>Query: <code>search</code> (correo, parcial), <code>status</code>, <code>role</code>, <code>page</code> (0), <code>size</code> (1–100, por defecto 20).</p>
<p>Response <code>200</code></p>
<pre><code class="language-json">{
  "content": [
    {
      "id": "USR-1034",
      "fullName": "María José Pérez",
      "email": "maria.perez@escuelaing.edu.co",
      "roles": ["ESTUDIANTE"],
      "status": "ACTIVO"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1
}
</code></pre>
<h3>GET <code>/users/{id}</code></h3>
<p>Response <code>200</code></p>
<pre><code class="language-json">{
  "id": "USR-1034",
  "fullName": "María José Pérez",
  "email": "maria.perez@escuelaing.edu.co",
  "roles": ["ESTUDIANTE"],
  "status": "ACTIVO"
}
</code></pre>
<h3>PATCH <code>/users/status</code></h3>
<p>Uno o varios usuarios. Se valida todo antes de aplicar: si alguno no existe (<code>404</code>) o es el propio administrador (<code>403</code>), no se cambia ninguno.</p>
<p>Request</p>
<pre><code class="language-json">{
  "userIds": ["USR-1034", "USR-1050"],
  "status": "INACTIVO"
}
</code></pre>
<p>Response <code>200</code></p>
<pre><code class="language-json">{
  "results": [
    { "id": "USR-1034", "status": "INACTIVO" },
    { "id": "USR-1050", "status": "INACTIVO" }
  ]
}
</code></pre>
<h3>GET <code>/roles</code></h3>
<p>Response <code>200</code> (una entrada por cada uno de los 8 roles)</p>
<pre><code class="language-json">{
  "roles": [
    {
      "code": "BRIGADISTA",
      "name": "Brigadista",
      "permissions": ["ASSISTANCE_REQUEST_VIEW", "INCIDENT_CREATE"]
    },
    {
      "code": "AUDITOR",
      "name": "Auditor / Observador",
      "permissions": ["AUDIT_VIEW"]
    }
  ]
}
</code></pre>
<h3>PUT <code>/users/{id}/roles</code></h3>
<p>Request (reemplaza los roles; mínimo uno)</p>
<pre><code class="language-json">{ "roles": ["ESTUDIANTE", "BRIGADISTA"] }
</code></pre>
<p>Response <code>200</code></p>
<pre><code class="language-json">{
  "userId": "USR-1034",
  "roles": ["ESTUDIANTE", "BRIGADISTA"]
}
</code></pre>
<h3>GET <code>/auth/audit-events</code></h3>
<p>Query: <code>user</code> (correo o id), <code>action</code>, <code>result</code>, <code>from</code>, <code>to</code> (ISO 8601), <code>page</code>, <code>size</code>.</p>
<p>Response <code>200</code></p>
<pre><code class="language-json">{
  "content": [
    {
      "id": "AUD-000123",
      "user": "USR-3001",
      "action": "CAMBIO_ROL",
      "resource": "USR-1034",
      "timestamp": "2026-10-19T15:00:00Z",
      "result": "EXITO"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1
}
</code></pre>
<h3>JWT (RF-MS01-03)</h3>
<p>Se envía en cada petición protegida:</p>
<pre><code>Authorization: Bearer &lt;accessToken&gt;
</code></pre>
<p>Claims (payload firmado; sin contraseñas ni datos sensibles):</p>
<pre><code class="language-json">{
  "sub": "USR-1034",
  "email": "maria.perez@escuelaing.edu.co",
  "roles": ["ESTUDIANTE"],
  "iat": 1792420200,
  "exp": 1792423800
}
</code></pre>
<p>Token ausente, expirado, alterado o firmado con otra clave: <code>401</code></p>
<pre><code class="language-json">{
  "status": 401,
  "code": "TOKEN_INVALID",
  "message": "El token es inválido o ha expirado.",
  "path": "/api/v1/users/me",
  "timestamp": "2026-10-19T14:30:00Z"
}
</code></pre>
<h3>Error (cualquier endpoint)</h3>
<pre><code class="language-json">{
  "status": 400,
  "code": "VALIDATION_ERROR",
  "message": "La contraseña no cumple la política.",
  "path": "/api/v1/auth/register",
  "timestamp": "2026-10-19T14:30:00Z",
  "details": [
    { "field": "password", "issue": "debe tener 8 a 64 caracteres, con mayúscula, minúscula, número y carácter especial" }
  ]
}
</code></pre></body></html><a id="api-ms01-identity-and-access"></a>

## API: ms01-identity-and-access

Usuarios, autenticación, roles, permisos y sesiones.

| Categoría | Método | Ruta (/api/v1) | Acceso | RF asociado |
|---|---|---|---|---|
| **Autenticación y sesión** | POST | `/auth/register` | Público | [[01](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-01)](#rf-ms01-01) |
| | POST | `/auth/login` | Público | [[02](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-02)](#rf-ms01-02) |
| | POST | `/auth/logout` | Autenticado | [[04](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-04)](#rf-ms01-04) |
| **Recuperación y cambio de clave** | POST | `/auth/password/forgot` | Público | [[08](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-08)](#rf-ms01-08) |
| | POST | `/auth/password/reset` | Público | [[08](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-08)](#rf-ms01-08) |
| | PUT | `/users/me/password` | Autenticado | [[08](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-08)](#rf-ms01-08) |
| **Perfil propio** | GET | `/users/me` | Autenticado | [[03](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-03)](#rf-ms01-03), [[05](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-05)](#rf-ms01-05), [[06](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-06)](#rf-ms01-06) |
| | PUT | `/users/me` | Autenticado | [[06](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-06)](#rf-ms01-06) |
| **Administración de usuarios** | GET | `/users` | ADMIN | [[05](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-05)](#rf-ms01-05), [[07](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-07)](#rf-ms01-07) |
| | GET | `/users/{id}` | ADMIN | [[05](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-05)](#rf-ms01-05), [[07](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-07)](#rf-ms01-07) |
| | PATCH | `/users/status` | ADMIN | [[07](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-07)](#rf-ms01-07) |
| **Roles y permisos** | GET | `/roles` | ADMIN | [[05](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-05)](#rf-ms01-05) |
| | PUT | `/users/{id}/roles` | ADMIN | [[05](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-05)](#rf-ms01-05) |
| **Auditoría** | GET | `/auth/audit-events` | AUDITOR, ADMIN | [[09](https://claude.ai/chat/47a09c4d-26e4-4179-bdbb-beec2bd3c3f3?artifact=f5112f71-4b8f-49c8-b0bd-409a65666fad#rf-ms01-09)](#rf-ms01-09) |

**Valores permitidos:** `status`: `ACTIVO`, `INACTIVO` · `roles`: `ESTUDIANTE`, `PROFESOR`, `ADMINISTRATIVO`, `BRIGADISTA`, `COORDINADOR`, `ORGANIZADOR`, `ADMIN`, `AUDITOR` · `action`: `REGISTRO`, `LOGIN`, `LOGOUT`, `CAMBIO_ROL`, `CAMBIO_ESTADO`, `CAMBIO_CONTRASENA`, `RECUPERACION`, `TOKEN_INVALIDO` · `result`: `EXITO`, `FALLO`.

---

## JSON

### POST `/auth/register`

Request
```json
{
  "email": "maria.perez@escuelaing.edu.co",
  "fullName": "María José Pérez",
  "password": "Campus#2026",
  "confirmPassword": "Campus#2026"
}
```
Response `201`
```json
{
  "id": "USR-1034",
  "email": "maria.perez@escuelaing.edu.co",
  "roles": ["ESTUDIANTE"],
  "status": "ACTIVO"
}
```

### POST `/auth/login`

Request
```json
{
  "email": "maria.perez@escuelaing.edu.co",
  "password": "Campus#2026"
}
```
Response `200`
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "tokenType": "Bearer",
  "expiresIn": 3600,
  "user": {
    "id": "USR-1034",
    "email": "maria.perez@escuelaing.edu.co",
    "roles": ["ESTUDIANTE"]
  }
}
```

### POST `/auth/logout`

Sin cuerpo. Response `200`
```json
{ "message": "Sesión cerrada." }
```

### POST `/auth/password/forgot`

Request
```json
{ "email": "maria.perez@escuelaing.edu.co" }
```
Response `200` (igual exista o no el correo)
```json
{ "message": "Si el correo está registrado, enviamos un código de recuperación." }
```

### POST `/auth/password/reset`

Request
```json
{
  "email": "maria.perez@escuelaing.edu.co",
  "code": "482913",
  "newPassword": "Nueva#2026",
  "confirmNewPassword": "Nueva#2026"
}
```
Response `200`
```json
{ "message": "Contraseña actualizada. Inicie sesión de nuevo." }
```

### PUT `/users/me/password`

Request
```json
{
  "currentPassword": "Campus#2026",
  "newPassword": "Nueva#2026",
  "confirmNewPassword": "Nueva#2026"
}
```
Response `200`
```json
{ "message": "Contraseña actualizada." }
```

### GET `/users/me`

Response `200`
```json
{
  "id": "USR-1034",
  "fullName": "María José Pérez",
  "email": "maria.perez@escuelaing.edu.co",
  "roles": ["ESTUDIANTE"],
  "permissions": ["ROUTE_VIEW", "CHECKIN_CREATE", "TUTOR_USE"],
  "status": "ACTIVO"
}
```

### PUT `/users/me`

Request (solo `fullName` es editable)
```json
{ "fullName": "María José Pérez Gómez" }
```
Response `200`: igual a `GET /users/me`.

### GET `/users`

Query: `search` (correo, parcial), `status`, `role`, `page` (0), `size` (1–100, por defecto 20).

Response `200`
```json
{
  "content": [
    {
      "id": "USR-1034",
      "fullName": "María José Pérez",
      "email": "maria.perez@escuelaing.edu.co",
      "roles": ["ESTUDIANTE"],
      "status": "ACTIVO"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1
}
```

### GET `/users/{id}`

Response `200`
```json
{
  "id": "USR-1034",
  "fullName": "María José Pérez",
  "email": "maria.perez@escuelaing.edu.co",
  "roles": ["ESTUDIANTE"],
  "status": "ACTIVO"
}
```

### PATCH `/users/status`

Uno o varios usuarios. Se valida todo antes de aplicar: si alguno no existe (`404`) o es el propio administrador (`403`), no se cambia ninguno.

Request
```json
{
  "userIds": ["USR-1034", "USR-1050"],
  "status": "INACTIVO"
}
```
Response `200`
```json
{
  "results": [
    { "id": "USR-1034", "status": "INACTIVO" },
    { "id": "USR-1050", "status": "INACTIVO" }
  ]
}
```

### GET `/roles`

Response `200` (una entrada por cada uno de los 8 roles)
```json
{
  "roles": [
    {
      "code": "BRIGADISTA",
      "name": "Brigadista",
      "permissions": ["ASSISTANCE_REQUEST_VIEW", "INCIDENT_CREATE"]
    },
    {
      "code": "AUDITOR",
      "name": "Auditor / Observador",
      "permissions": ["AUDIT_VIEW"]
    }
  ]
}
```

### PUT `/users/{id}/roles`

Request (reemplaza los roles; mínimo uno)
```json
{ "roles": ["ESTUDIANTE", "BRIGADISTA"] }
```
Response `200`
```json
{
  "userId": "USR-1034",
  "roles": ["ESTUDIANTE", "BRIGADISTA"]
}
```

### GET `/auth/audit-events`

Query: `user` (correo o id), `action`, `result`, `from`, `to` (ISO 8601), `page`, `size`.

Response `200`
```json
{
  "content": [
    {
      "id": "AUD-000123",
      "user": "USR-3001",
      "action": "CAMBIO_ROL",
      "resource": "USR-1034",
      "timestamp": "2026-10-19T15:00:00Z",
      "result": "EXITO"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1
}
```

### JWT (RF-MS01-03)

Se envía en cada petición protegida:

```
Authorization: Bearer <accessToken>
```

Claims (payload firmado; sin contraseñas ni datos sensibles):
```json
{
  "sub": "USR-1034",
  "email": "maria.perez@escuelaing.edu.co",
  "roles": ["ESTUDIANTE"],
  "iat": 1792420200,
  "exp": 1792423800
}
```

Token ausente, expirado, alterado o firmado con otra clave: `401`
```json
{
  "status": 401,
  "code": "TOKEN_INVALID",
  "message": "El token es inválido o ha expirado.",
  "path": "/api/v1/users/me",
  "timestamp": "2026-10-19T14:30:00Z"
}
```

### Error (cualquier endpoint)

```json
{
  "status": 400,
  "code": "VALIDATION_ERROR",
  "message": "La contraseña no cumple la política.",
  "path": "/api/v1/auth/register",
  "timestamp": "2026-10-19T14:30:00Z",
  "details": [
    { "field": "password", "issue": "debe tener 8 a 64 caracteres, con mayúscula, minúscula, número y carácter especial" }
  ]
}
```