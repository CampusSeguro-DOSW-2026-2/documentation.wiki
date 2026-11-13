# CampusSeguro — Wiki de integración

Punto central de las reglas que comparten todos los squads. Un producto único, integrado por todos.

## Orden de lectura

1. **[Estándares de Integración y Contratos Transversales](Estándares-de-Integración-y-Contratos-Transversales):** reglas obligatorias para el Gateway y MS01–MS08 (puertos, JWT, cabeceras, llamadas internas, errores, logs, paginación, auditoría). Es la única fuente de esos valores.
2. **[Matriz Rol‐Permiso](Matriz-Rol‐Permiso):** los códigos de permiso de cada microservicio y su asignación inicial a los roles.
3. **[Conexión al API Gateway en la nube](Conexión-al-API-Gateway):** guía paso a paso para conectar su MS al GW: datos del GW, VM y firewall, qué enviar y recibir, variables de su repositorio, despliegue y verificación.
4. **Guía de integración de cada microservicio:**
   * [MS01 — Identidad y acceso](MS01‐identity‐and‐access)
   * MS02–MS08: pendiente de cada squad.

## Dónde vive cada cosa

| Qué | Dónde |
|---|---|
| Reglas transversales, matriz y guías de integración | Esta wiki |
| Requerimientos, contrato OpenAPI y diagramas de cada MS | Repositorio [documentation](https://github.com/CampusSeguro-DOSW-2026-2/documentation) |
| Requerimientos y contrato OpenAPI del API Gateway | Repositorio [documentation](https://github.com/CampusSeguro-DOSW-2026-2/documentation) (`api-gateway/`) |

## Cómo se cambia algo

Las decisiones que afectan contratos, autenticación, observabilidad o integración se concertan entre squads. Se acuerdan antes de editar la página, se registran en el *Historial* de los Estándares y, mientras no se resuelven, quedan en sus *Decisiones abiertas*.
