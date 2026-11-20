# Cómo agregar un microservicio al gateway

Procedimiento del equipo del GW para dar de alta un microservicio (`MSnn`) en el API Gateway, una vez que su squad hizo lo que le toca en la [conexión al API Gateway](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/integration/gateway-connection.md). Es solo configuración: la lógica de enrutamiento del GW no cambia. Los cambios se hacen en el repositorio [`api-gateway`](https://github.com/CampusSeguro-DOSW-2026-2/api-gateway) y en las variables y secretos de sus entornos de GitHub `gw-test` y `gw-prod`.

## 1. Antes de empezar

El squad ya le envió el mensaje de alta ([conexión al API Gateway §4](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/integration/gateway-connection.md#4-mensaje-de-alta-al-equipo-del-gw-su-squad)) con la IP de su VM, sus prefijos y sus rutas internas, y su health responde `UP`. Los prefijos y las rutas internas están publicados en el `api/openapi.yml` de la carpeta de su microservicio en el repositorio `documentation`: el GW no enruta nada que no esté ahí.

## 2. Orden obligatorio

La tabla de rutas del GW referencia la URI de cada microservicio con `${MSNN_URI}` y esa variable no tiene valor por defecto. Si una ruta llega al GW antes que su URI, el GW no arranca. Por eso se hace en este orden:

| # | Qué | Dónde |
|---|---|---|
| 1 | Certificados de servidor de prueba y de producción | Kit del GW (`infra/mtls`) |
| 2 | Clave de servicio de cada entorno | Secreto `GW_SERVICE_KEY_MSNN` en `gw-test` y `gw-prod` |
| 3 | `MSNN_URI` de prueba | Variable `GW_EXTRA_ENV` de `gw-test` |
| 4 | `MSNN_URI` de producción | Variable `GW_EXTRA_ENV` de `gw-prod` |
| 5 | Ruta y rutas internas, si el microservicio agrega prefijos | `src/main/resources/application.yaml`, por Pull Request |

## 3. Certificados

Con la CA de cada entorno ya generada (`infra/mtls/generar-ca.sh <entorno>`), se emite el certificado del servidor del microservicio con la misma IP o DNS que tendrá en `MSNN_URI`, porque el GW verifica que el certificado corresponda al destino:

```bash
infra/mtls/emitir-servidor.sh test msNN <IP>
infra/mtls/emitir-servidor.sh prod msNN <IP>
```

Cada ejecución deja `msNN.crt` y `msNN.key` en `infra/mtls/out/<entorno>/`. Al squad se le entregan, por un canal privado, renombrados a `servidor.crt` y `servidor.key` y junto con el `ca.pem` de cada entorno, en una carpeta `certs/` con `test/` y `prod/`; el squad los guarda solo en su VM.

## 4. Clave de servicio

Solo la necesita un microservicio que llama a otros a través del GW. Se genera una por entorno y distintas entre sí:

```bash
openssl rand -base64 48
```

Se guarda como secreto `GW_SERVICE_KEY_MSNN` en `gw-test` y en `gw-prod`, y se entrega al squad por un canal privado: el squad la guarda como `GATEWAY_SERVICE_KEY` en sus entornos.

## 5. URI del microservicio

En la variable `GW_EXTRA_ENV` de cada entorno se agrega una línea `CLAVE=valor` por microservicio:

| Entorno | Línea |
|---|---|
| `gw-test` | `MSNN_URI=https://<IP>:8443` |
| `gw-prod` | `MSNN_URI=https://<IP>:443` |

`GW_EXTRA_ENV` lleva solo las `MSnn_URI`. Nunca se agregan variables `GATEWAY_ROUTES_N_*`: reemplazan la tabla de rutas completa y borran las de los demás microservicios. `MS01_URI` tiene su propia variable en cada entorno.

## 6. Ruta en `application.yaml`

La tabla de rutas ya tiene una entrada por cada microservicio, de `ms01` a `ms08`. Este paso es necesario solo cuando el microservicio agrega prefijos o rutas internas nuevas. Se edita `application.yaml` y se abre un Pull Request a `develop`:

```yaml
gateway:
  routes:
    - id: msNN
      uri: ${MSNN_URI}
      paths:
        - /api/v1/<prefijo>/**
  access:
    internal-routes:
      - { method: POST, path: /api/v1/<ruta interna> }   # solo si tiene
```

* **Rutas públicas:** solo las de los [Estándares §2](https://github.com/CampusSeguro-DOSW-2026-2/documentation/blob/main/integration/standards.md#2-topología-puertos-y-enrutamiento). Agregar una exige un Pull Request en los Estándares.
* **Rutas protegidas:** no se declaran. Todo lo que no es público ni interno exige JWT.
* **Rutas internas:** se declaran en `access.internal-routes` y se autorizan con la clave de servicio.

## 7. Desplegar

1. **Prueba:** el merge a `develop` redespliega `gw-test`. En *Actions*, el workflow CI termina con el job `desplegar-test`, que verifica que el health responde 200 y que una ruta protegida responde 401.
2. **Producción:** cuando prueba funcione, se mezcla `develop` en `main` y en *Actions › Desplegar a producción › Run workflow* se elige la rama `main`, se escribe el tag `sha-xxxxxxx` que ya funcionó en prueba y se aprueba el despliegue. Un tag anterior es el rollback.

## 8. Verificar

Desde un equipo con acceso al entorno de prueba:

```bash
GW=https://campusseguro-gw.northcentralus.cloudapp.azure.com:8443
# Por el GW, sin token: 401 NO_AUTENTICADO
curl -i $GW/api/v1/<prefijo>
# Directo a la VM del microservicio: debe dar timeout, porque solo entra el GW
curl -m 5 -k https://<IP>:8443/
# [Windows]: use curl.exe con los mismos argumentos
```

Con un token válido, la ruta debe responder lo que responde el microservicio. Mientras el microservicio no esté dado de alta, el GW responde `404 NO_ENCONTRADO` a sus rutas.

## 9. Roles de prueba

Para probar los permisos del microservicio se le dan roles a un usuario de prueba con el token del administrador:

```bash
curl -X PATCH $GW/api/v1/users/roles \
  -H "Authorization: Bearer <token del administrador>" \
  -H "Content-Type: application/json" \
  -d '{"ids":["<id del usuario>"],"agregar":["BRIGADISTA"],"retirar":[]}'
```
