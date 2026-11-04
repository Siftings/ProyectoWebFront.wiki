El front y el backend pueden estar en máquinas distintas. El front se empaqueta en una imagen Docker con nginx y la dirección del backend se define al arrancar el contenedor, no al compilar.

## Front

```bash
docker build -t frontangular .
docker run -p 80:80 \
  -e API_URL=http://<ip-vm-back>:8080/api/v1 \
  -e USUARIO_FIJO_EMAIL=admin@demo.com \
  -e USUARIO_FIJO_ROL=ADMINISTRADOR \
  frontangular
```

| Variable | Qué es |
|---|---|
| `API_URL` | Dirección del API. La usa el navegador de quien abre la app, no el contenedor, así que debe ser una dirección a la que ese navegador llegue. |
| `USUARIO_FIJO_EMAIL` | Correo del usuario fijo del backend. |
| `USUARIO_FIJO_ROL` | `ADMINISTRADOR`, `EDITOR` o `SOLO_LECTURA`. |

Las tres son obligatorias. Si falta alguna, o si el rol no es válido, el contenedor se detiene y dice cuál. Con ellas, el arranque crea `config.json`. nginx devuelve `index.html` en las rutas desconocidas para que funcione el router de Angular.

## Backend

Estas variables van en la máquina del backend, antes de arrancarlo:

| Variable | Valor |
|---|---|
| `CORS_ALLOWED_ORIGINS` | `http://<ip-vm-front>`. Por defecto solo acepta `http://localhost:4200`. |
| `JWT_HABILITADO` | `false` en esta entrega. |
| `USUARIO_FIJO` | El mismo correo que `USUARIO_FIJO_EMAIL`. |

El backend debe correr desde la rama `feat/modo-sin-jwt`. Si el rol o el correo del front no coinciden con el usuario fijo del backend, el menú muestra un rol y el backend aplica otro, y las acciones de más responden 403.

Para mostrar Swagger en la máquina del backend, que lo trae apagado en producción, se agregan `SPRINGDOC_API_DOCS_ENABLED=true` y `SPRINGDOC_SWAGGER_UI_ENABLED=true`.

Con el JWT habilitado hace falta además un `JWT_SECRET` fijo. Si se deja vacío, el backend usa una clave aleatoria y los tokens dejan de valer en cada reinicio.

## HTTP

Las dos máquinas deben usar HTTP. Si el front se sirviera por HTTPS, el navegador bloquearía las llamadas a un backend en HTTP.

## Comprobación

Abrir `http://<ip-vm-front>` y ver que el listado de procesos carga. Si no carga, revisar en la consola del navegador que `API_URL` sea alcanzable y que `CORS_ALLOWED_ORIGINS` tenga la dirección exacta del front.
