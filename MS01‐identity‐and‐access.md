# Resumen de API: MS01 - Identidad y Acceso

Tabla de referencia rápida con los endpoints expuestos por el microservicio y los códigos de respuesta HTTP definidos en el contrato.

| Categoría | Método | Endpoint | Códigos HTTP de Respuesta |
|---|---|---|---|
| **Autenticación y sesión** | `POST` | `/auth/register` | `201`, `400`, `409` |
| | `POST` | `/auth/login` | `200`, `400`, `401`, `403` |
| | `POST` | `/auth/logout` | `200`, `401` |
| **Recuperación y cambio de clave** | `POST` | `/auth/password/forgot` | `200`, `400` |
| | `POST` | `/auth/password/reset` | `200`, `400` |
| | `PUT` | `/users/me/password` | `200`, `400`, `401` |
| **Perfil propio** | `GET` | `/users/me` | `200`, `401` |
| | `PUT` | `/users/me` | `200`, `400`, `401` |
| **Administración de usuarios** | `GET` | `/users` | `200`, `400`, `401`, `403` |
| | `GET` | `/users/{id}` | `200`, `401`, `403`, `404` |
| | `PATCH` | `/users/status` | `200`, `400`, `401`, `403`, `404` |
| **Roles y permisos** | `GET` | `/roles` | `200`, `401` |
| | `PATCH` | `/users/roles` | `200`, `400`, `401`, `403`, `404` |