# Frontend — Despliegue en la nube

Cómo está desplegado el frontend ([repositorio `frontend`](https://github.com/CampusSeguro-DOSW-2026-2/frontend)) y cómo se conecta al API Gateway (GW). Las reglas generales están en los [Estándares](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/integration/standards.md) y los datos del GW en la [conexión al API Gateway](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/integration/gateway-connection.md); aquí no se repiten.

## 0. Datos

| Dato | Valor |
|---|---|
| URL del frontend en **prueba** | `https://campusseguroftest.z41.web.core.windows.net` |
| GW que usa en prueba | `https://campusseguro-gw.northcentralus.cloudapp.azure.com:8443` |
| URL del frontend en **producción** | El punto de conexión principal de la cuenta de producción ([§3](#3-crear-un-entorno-por-ejemplo-producción), paso 2) |
| Origen a permitir en CORS de `gw-test` | `https://campusseguroftest.z41.web.core.windows.net` (sin `/` final) |

## 1. Cómo funciona

| Tramo | Cómo |
|---|---|
| Navegador → frontend | HTTPS. Archivos estáticos (HTML, JS, CSS) servidos por el **sitio web estático de Azure Storage**. |
| Navegador → GW | HTTPS + JWT (`Authorization: Bearer`). El frontend **solo** llama al GW, nunca a un MS. |
| GW → MS | Lo de siempre ([conexión al API Gateway](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/integration/gateway-connection.md)). El frontend no interviene. |

* El frontend **no** necesita VM, Caddy, mTLS, certificados ni `GATEWAY_SERVICE_KEY`: el GW nunca lo llama, lo carga el navegador del usuario.
* Cabeceras que envía al GW: `Authorization`, `Content-Type`, `Accept` y `X-Correlation-ID` (las permitidas en [Estándares §2.1](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/integration/standards.md#21-cors)).
* La URL del GW se fija al compilar (`VITE_API_URL`) desde la variable `GATEWAY_URL` del entorno. No hay URLs fijas en el código.
* Rutas con `#` (hash router): no requiere reglas de reescritura en el servidor.

**¿Por qué Azure Storage y no Azure Static Web Apps?** Las suscripciones *Azure for Students* solo permiten desplegar en algunas regiones (en la nuestra: `westus`, `mexicocentral`, `spaincentral`, `belgiumcentral`, `chilecentral`) y Static Web Apps no existe en ninguna de ellas. El sitio web estático de Storage existe en todas, sirve lo mismo por HTTPS y cuesta centavos al mes.

## 2. CI/CD

Archivo [`.github/workflows/ci-cd.yml`](https://github.com/CampusSeguro-DOSW-2026-2/frontend/blob/develop/.github/workflows/ci-cd.yml):

| Evento | Qué hace | Entorno de GitHub | GW |
|---|---|---|---|
| Pull request a `develop` o `main` | Revisa tipos, lint y compila | — | — |
| Push a `develop` | Compila y publica en la cuenta de prueba | `front-test` | Prueba (`:8443`) |
| Push a `main` | Compila y publica en la cuenta de producción (requiere aprobación) | `front-prod` | Producción (`:443`) |

Publica `dist/` en el contenedor `$web` con `azcopy sync` (borra lo que ya no existe). `/assets` lleva caché larga e `index.html` va sin caché, para que cada despliegue se vea de inmediato.

### Variables y secretos (*Settings › Environments*)

| Nombre | Tipo | `front-test` | `front-prod` |
|---|---|---|---|
| `GATEWAY_URL` | Variable | `https://campusseguro-gw.northcentralus.cloudapp.azure.com:8443` | `https://campusseguro-gw.northcentralus.cloudapp.azure.com` |
| `STORAGE_ACCOUNT` | Variable | `campusseguroftest` | Nombre de la cuenta de producción |
| `AZURE_STORAGE_SAS_TOKEN` | Secreto | SAS de la cuenta de prueba | SAS de la cuenta de producción |

* `front-test` solo despliega desde `develop`; `front-prod` solo desde `main` y con revisor obligatorio.
* Si falta alguno de los tres valores, el despliegue se omite con una advertencia (el CI sigue funcionando).
* El token SAS vence: al expirar, generar uno nuevo y reemplazar el secreto.

## 3. Crear un entorno (por ejemplo, producción)

1. **Azure (cuenta de estudiante):** *Cuenta de almacenamiento* en el grupo `CampusSeguro`, región permitida (usamos **Mexico Central**), servicio principal *Azure Blob Storage*, carga *Uso general*, rendimiento **Estándar**, redundancia **LRS**. En *Avanzado*: espacio de nombres jerárquico **desactivado** y acceso con clave de la cuenta **activado**. Lo demás por defecto.
2. *Administración de datos › Sitio web estático*: **Habilitado**; documento de índice y de error: `index.html`. Copiar el **punto de conexión principal**.
3. *Seguridad y redes › Firma de acceso compartido*: servicio **Blob**; tipos de recurso **Contenedor** y **Objeto**; permisos **Lectura, Escribir, Eliminar, Lista, Agregar, Crear** (nada más); solo HTTPS; con fecha de expiración. Copiar el **token SAS**.
4. **GitHub (admin del repositorio `frontend`):** crear el Environment con su rama, el secreto y las variables del §2.
5. Hacer merge a la rama del entorno.
6. **Equipo del GW:** pedir por mensaje privado que agregue el punto de conexión a `CORS_ALLOWED_ORIGINS` del GW correspondiente.

## 4. Verificación

```bash
FRONT=https://campusseguroftest.z41.web.core.windows.net
GW=https://campusseguro-gw.northcentralus.cloudapp.azure.com:8443
# El sitio responde 200
curl -i $FRONT/
# Preflight CORS: debe devolver Access-Control-Allow-Origin con la URL del frontend
curl -i -X OPTIONS $GW/api/v1/auth/login -H "Origin: $FRONT" -H "Access-Control-Request-Method: POST" -H "Access-Control-Request-Headers: content-type"
# [Windows]: use curl.exe con los mismos argumentos
```

Luego, en el navegador: registrarse con un correo `@escuelaing.edu.co` o `@mail.escuelaing.edu.co` e iniciar sesión ([conexión al API Gateway §10](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/integration/gateway-connection.md#10-probar-contra-el-entorno-de-prueba-compartido)).

## 5. Errores frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| El sitio carga pero el login falla; la consola dice *CORS* | El origen del frontend no está en el CORS del GW | Pedirlo al equipo del GW (§3, paso 6) |
| Las llamadas tardan y fallan (*timeout*) | El GW está caído | Avisar al equipo del GW |
| `404 NO_ENCONTRADO` en una pantalla | El MS de esa pantalla aún no está desplegado o dado de alta en el GW | Es del squad de ese MS ([conexión al API Gateway §9](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/integration/gateway-connection.md#9-alta-en-el-gw-y-verificación)) |
| El job *Desplegar* dice que faltan valores | Falta `STORAGE_ACCOUNT` o `AZURE_STORAGE_SAS_TOKEN` en el entorno | §2 |
| `azcopy` responde `403` | El SAS venció o le faltan permisos | Generar uno nuevo (§3, paso 3) |
| `RequestDisallowedByAzure` al crear un recurso | Región no permitida en *Azure for Students* | *Directiva › Asignaciones › Allowed resource deployment regions* muestra las regiones permitidas |

## 6. Costo

Plan de pago por uso de Azure Storage: unos MB de archivos y tráfico mínimo, con 100 GB de salida gratis al mes. En la práctica, centavos de dólar al mes, descontados de los créditos de *Azure for Students*.
