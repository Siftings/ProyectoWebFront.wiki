El backend publica la documentación de su API con springdoc, en formato OpenAPI 3.1.

## Cómo abrirlo

Con el backend corriendo en local:

- Interfaz: `http://localhost:8080/swagger-ui/index.html`
- Especificación en JSON: `http://localhost:8080/v3/api-docs`

En el perfil de producción está apagado. Para verlo en una máquina desplegada hay que arrancar el backend con `SPRINGDOC_API_DOCS_ENABLED=true` y `SPRINGDOC_SWAGGER_UI_ENABLED=true`.

![Vista general de Swagger](images/swagger-vista-general.png)

## Qué cubre

La especificación tiene 74 operaciones en 16 grupos: Autenticación, Empresas, Usuarios, Invitaciones de usuario, Roles de proceso, Permisos de estructura, Procesos, Procesos compartidos, Pools, Lanes, Actividades, Gateways, Eventos de mensaje, Arcos, Mensajes y Correlación de mensajes. Todas tienen un resumen.

Cada operación declara sus respuestas de error. El 401 aparece en todas menos en el registro de empresa y en aceptar una invitación. Además hay 404 en 60, 400 en 31, 403 en 41 y 409 en 19. Los errores usan el formato `ProblemDetail` (`title`, `detail`, `status`, `instance`).

![Procesos compartidos y permisos de estructura](images/swagger-compartidos-permisos.png)

![Autenticación e invitaciones](images/swagger-auth-invitaciones.png)

Al expandir una operación se ven su descripción, los parámetros y las respuestas:

![Operación expandida](images/swagger-endpoint-expandido.png)

Los esquemas traen sus restricciones: campos obligatorios, longitud mínima, formatos y enums.

![Esquema LoginRequest](images/swagger-esquema-login.png)

![Esquema EmpresaResponse](images/swagger-esquema-empresa.png)

Lo que no traen es descripción ni ejemplo por campo, y las respuestas no incluyen ejemplos.

## Probar con autenticación

Cuando el backend corre con el JWT habilitado, casi todas las operaciones piden token. El inicio de sesión y el registro de empresa son las dos que no.

1. Ejecutar `POST /api/v1/auth/login` con un correo y una clave.
2. Copiar el valor de `accessToken` de la respuesta. Dura 30 minutos.
3. Pulsar **Authorize**, pegar solo el token (Swagger agrega `Bearer` por su cuenta) y confirmar.

![Ventana Authorize](images/swagger-authorize-token.png)

Con el token cargado, la ventana muestra el esquema `bearerAuth` como autorizado y las operaciones se pueden ejecutar con **Try it out**.

![Token cargado](images/swagger-authorize-activo.png)
