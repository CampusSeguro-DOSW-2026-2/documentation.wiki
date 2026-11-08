# Conexión al API Gateway en la nube

Qué debe hacer cada squad para que su microservicio, desplegado en su propia VM (Azure o AWS), quede detrás del GW. **El código del MS no cambia**: sigue las reglas de los [Estándares](Estándares-de-Integración-y-Contratos-Transversales). Solo cambian el firewall y un Caddy de borde en su VM.

El GW es la única puerta:
* El firewall de su VM solo acepta la IP del GW.
* Su Caddy solo acepta conexiones que presenten el certificado de cliente del GW (mTLS).

Así nadie puede llegar directo a su MS ni falsificar `X-User-*` o `X-Service-Name`. Cada VM tiene dos entornos: **producción en `443`** y **prueba en `8443`**.

## 1. Qué entrega y qué recibe

| Usted entrega al dueño del GW | Recibe del dueño del GW, por entorno (prueba y producción) |
|---|---|
| La IP pública **estática** de su VM (Azure: IP Standard estática; AWS: Elastic IP) | `servidor.crt` y `servidor.key` (certificado de su MS, emitido para su IP) |
| Los prefijos publicados en su `swagger.yml` | `ca.pem` (la CA que valida al GW) |
| Sus rutas internas y quién las llama ([Estándares §5](Estándares-de-Integración-y-Contratos-Transversales)) | Su `GATEWAY_SERVICE_KEY` (distinta por entorno) |
| El puerto interno de su MS (`808N`) | `GATEWAY_URL` y la IP del GW |

`servidor.key` y `GATEWAY_SERVICE_KEY` son secretos:
* van por un canal privado;
* se guardan con permisos `600` en la VM o en GitHub Secrets;
* **nunca** van al repositorio.

## 2. Alta de su MS en el GW (lo hace el dueño del GW)

Con lo que usted entregó, el dueño del GW da de alta su MS. **Solo es configuración: la lógica de enrutamiento del GW no cambia.** Lo hace una sola vez, cuando su MS ya está desplegado en su VM: si la ruta apunta a una `MSnn_URI` que no existe, el GW no arranca.

| # | Qué agrega | Dónde | ¿Siempre? |
|---|---|---|---|
| 1 | Sus dos certificados de servidor: `infra/mtls/emitir-servidor.sh test msNN <IP>` y `… prod msNN <IP>` | Kit del GW (se los entrega a usted) | Sí |
| 2 | `MSnn_URI=https://<IP de su VM>:8443` | Variable `GW_EXTRA_ENV` del Environment `gw-test` | Sí |
| 3 | `MSnn_URI=https://<IP de su VM>:443` | Variable `GW_EXTRA_ENV` del Environment `gw-prod` | Sí |
| 4 | Su ruta: `id`, `uri: ${MSnn_URI}` y los prefijos de su `swagger.yml` | `gateway.routes` de `application.yaml`, por PR a `develop` | Sí |
| 5 | Sus rutas internas (método + ruta exacta) | `gateway.access.internal-routes` de `application.yaml`, en el mismo PR | Solo si tiene |
| 6 | Su clave de servicio `GW_SERVICE_KEY_MSnn` | Secreto de `gw-test` y de `gw-prod` (una distinta por entorno) | Solo si llama a otros MS |

Ejemplo del PR para MS05 (los prefijos son los de su `swagger.yml`):

```yaml
gateway:
  routes:
    - id: ms01                       # sin cambios
      ...
    - id: ms05
      uri: ${MS05_URI}
      paths:
        - /api/v1/<su prefijo>/**
  access:
    internal-routes:
      ...                            # las existentes, sin cambios
      - { method: POST, path: /api/v1/<su ruta interna> }   # solo si tiene
```

Reglas:
* **Rutas protegidas:** no se declaran. Todo lo que no es público ni interno exige JWT.
* **Rutas públicas:** solo las de los [Estándares §2](Estándares-de-Integración-y-Contratos-Transversales). Agregar una exige un PR en los Estándares.
* **Prefijos:** solo los publicados en su `swagger.yml`. Si cambian, avise al dueño del GW para un nuevo PR.
* **`GW_EXTRA_ENV` solo lleva las `MSnn_URI`.** No use `GATEWAY_ROUTES_N_*`: esas variables reemplazan la tabla de rutas completa, y cualquier ruta que se omita (por ejemplo, las de MS01) desaparece.
* **Despliegue:** el merge a `develop` despliega `gw-test`. Producción se despliega a mano desde `main`.

Mientras su MS no esté dado de alta, el GW responde `404 NO_ENCONTRADO` a sus prefijos.

## 3. Firewall de su VM (Azure NSG = AWS Security Group)

| Entrada | Origen | Para qué |
|---|---|---|
| `443/tcp` y `8443/tcp` | Solo `<IP del GW>/32` | Producción y prueba, a través de su Caddy |
| `22/tcp` | Solo la IP de quien administra | SSH |
| Nada más | — | Ni el `808N` del MS ni el `5432` de la BD |

## 4. Caddy de borde

Copie a su VM las dos plantillas del repositorio del GW:
* [`infra/caddy/Caddyfile.microservicio`](https://github.com/CampusSeguro-DOSW-2026-2/api-gateway/blob/develop/infra/caddy/Caddyfile.microservicio)
* [`infra/caddy/docker-compose.microservicio.yml`](https://github.com/CampusSeguro-DOSW-2026-2/api-gateway/blob/develop/infra/caddy/docker-compose.microservicio.yml)

Póngalas junto a la carpeta `certs/`:

```text
certs/prod/servidor.crt  certs/prod/servidor.key  certs/prod/ca.pem
certs/test/servidor.crt  certs/test/servidor.key  certs/test/ca.pem
```

```bash
# En la VM (Linux, por SSH). UPSTREAM_* = nombre y puerto de su MS en la red campus-edge
UPSTREAM_PROD=ms05-prod:8085 UPSTREAM_TEST=ms05-test:8085 docker compose -f docker-compose.microservicio.yml up -d
```

En el compose de cada entorno de su MS:
* sin `ports`;
* el servicio se une a la red del borde con su alias.

```yaml
services:
  ms05:
    networks:
      edge:
        aliases: [ms05-prod]   # ms05-test en el stack de prueba
networks:
  edge:
    name: campus-edge
    external: true
```

No quite `strict_sni_host insecure_off` de la plantilla: el GW llega por IP, y sin esa línea Caddy responde `421`.

## 5. Su microservicio

* **Llamadas a otros MS:** solo a través de `GATEWAY_URL`:
  * producción: `https://<dominio del GW>`;
  * prueba: `https://<dominio del GW>:8443`.
* **Cabeceras de esas llamadas:**
  * `X-Service-Key` con su `GATEWAY_SERVICE_KEY`;
  * el `X-Correlation-ID` que recibió;
  * los `X-User-*` que recibió, si actúa por un usuario.
* **Timeout de esas llamadas:** el de los Estándares §1.
* **Sin CORS ni validación del JWT:** lee `X-User-Id`, `X-User-Role` y, en rutas internas, `X-Service-Name`.
* **Health:** el GW no lo enruta. Se prueba dentro de la VM:
  ```bash
  docker run --rm --network campus-edge curlimages/curl:8.11.1 -s http://ms05-prod:8085/actuator/health
  ```

## 6. Verificación

```bash
# Desde su PC: el acceso directo a su MS falla por timeout (el firewall solo acepta al GW)
curl -m 5 -k https://<IP de su VM>:443/
# A través del GW: sin token 401 NO_AUTENTICADO; con token, la respuesta de su MS
curl -i https://<dominio del GW>/api/v1/<su prefijo>
curl -i https://<dominio del GW>/api/v1/<su prefijo> -H "Authorization: Bearer <token>"
# [Windows]: los mismos comandos con curl.exe
```

## 7. Errores frecuentes

| Síntoma (respuesta del GW) | Causa | Solución |
|---|---|---|
| `502 SERVICIO_NO_DISPONIBLE` y en el log de su Caddy un error TLS | El certificado no es de esa IP, la CA es la del otro entorno, o `prod` y `test` quedaron cruzados | Revise la carpeta `certs/` de cada entorno; si cambió la IP, pida un certificado nuevo |
| `504 TIEMPO_AGOTADO` en todas las solicitudes | El firewall no deja pasar la IP del GW, o Caddy no está arriba | Revise la regla de entrada y `docker compose ps` del borde |
| `502` sin error TLS en Caddy | Caddy no llega a su MS (alias o puerto de `UPSTREAM_*`) | Revise el alias en la red `campus-edge` y el puerto del MS |
| `421 Misdirected Request` | Se quitó `strict_sni_host insecure_off` del Caddyfile | Use la plantilla sin cambios |

## 8. Entorno de prueba compartido

GW y MS01 ya están desplegados en prueba. Puede integrarse contra ellos desde su PC antes de desplegar su MS:

| Qué | Valor |
|---|---|
| URL base (prueba) | `https://<dominio del GW>:8443` |
| Frontend local | Se acepta el origen `http://localhost:5173` (CORS) |
| Producción | No se usa para pruebas |

* **Usuarios de prueba:** regístrelos con `POST /api/v1/auth/register` (correo institucional). Para darles un rol distinto de `ESTUDIANTE`, pídaselo al dueño del GW, que es el administrador de MS01 en prueba.
* **Token:** `POST /api/v1/auth/login` devuelve `token`. Envíelo como `Authorization: Bearer <token>`.
* **Llamadas internas (MS → MS):** pida al dueño del GW la `GATEWAY_SERVICE_KEY` **de prueba** de su MS y envíela como `X-Service-Key`. Por ejemplo, MS03 y MS05 pueden consultar MS01:
  ```bash
  curl -i "https://<dominio del GW>:8443/api/v1/users/by-role?rol=BRIGADISTA" -H "X-Service-Key: <su clave de prueba>"
  # [Windows]: curl.exe con los mismos argumentos
  ```
* **Sus propias rutas:** el GW responde `404` hasta que su MS esté desplegado y dado de alta (§2).
* Los datos de prueba se pueden borrar en cualquier momento: no use datos reales.
