El backend trae dos colecciones de Postman en su carpeta `postman/`:

- `Facimus-HU-Flow`: un flujo completo en 15 carpetas, desde el registro de una empresa hasta la eliminación lógica de un proceso. Cada petición lleva sus pruebas.
- `Facimus-Procesos-API`: peticiones de los recursos principales, agrupadas por recurso.

## Cómo correrlas

1. Arrancar el backend con el JWT habilitado. En local no hace falta definir `JWT_SECRET`: si está vacío, el backend usa una clave aleatoria y lo avisa en el log.
2. Importar las dos colecciones en Postman. La variable `baseUrl` ya vale `http://localhost:8080`.
3. Abrir `Facimus-HU-Flow`, elegir Run y ejecutarla completa.

`HU-Flow` registra su propia empresa, con un NIT y unos correos distintos en cada corrida, así que se puede repetir sin limpiar la base.

## Resultado del flujo completo

![Resumen del Runner](images/postman-runner-resumen.png)

La corrida ejecutó 104 pruebas: **93 aprobadas y 11 fallidas**. Los fallos están en las carpetas de mensajes (11) y correlaciones (12).

Los fallos vienen de dos reglas del backend que las peticiones de la colección no cumplen. Repetí los pasos a mano para comprobarlo.

**1. Política de fallo en mensajes con destino externo.** Los dos `POST /procesos/{id}/mensajes` de la colección declaran un destino externo (`SERVICIO_WEB` y `CORREO`) y no envían `politicaFalloNotificacion`. El backend responde 409 con "Debe definirse que ocurre si falla la notificacion externa.". Al agregar ese campo, los dos mensajes se crean (201), el listado devuelve los 2 y la edición responde 200.

Como el mensaje no se crea, `mensaje1Id` queda sin valor y las peticiones siguientes van a `/mensajes/null` y responden 400. Eso explica los fallos de editar mensaje y de las cuatro peticiones de correlación.

**2. Correlación igual a la del Message Throw.** La colección guarda la correlación `empleadoId` y espera leerla de vuelta. El backend responde 409 con "La correlacion debe coincidir con la definida en el Message Throw.", porque el evento THROW del flujo usa `idSolicitud`. Aun con el primer problema resuelto, esas pruebas seguirían fallando.

Ninguno de los dos casos es un error del front: la colección quedó desfasada respecto a las reglas actuales del backend.

## Casos probados a mano

| Caso | Esperado | Obtenido |
|---|---|---|
| Login con credenciales correctas | 200 con `accessToken`, `Bearer` y 1800 segundos | 200 con los tres datos |
| Crear un proceso | 201, estado `BORRADOR` | 201, estado `BORRADOR` |
| Un lector intenta crear un proceso | 403 | 403, "No tienes permisos para realizar esta operacion." |
| Consultar procesos sin token | 401 | 401, "Se requiere un token valido para acceder a este recurso." |
| Crear un arco entre dos nodos que ya están conectados | Rechazo por regla de negocio | 409, "Ya existe un arco entre estos dos nodos." |

El último caso se llama "Crear arco sin condicion desde gateway falla" en la colección. El rechazo que devolvió el backend es por el arco repetido, no por la condición que falta.

**Login**

![Petición de login](images/postman-login-peticion.png)

![Respuesta de login](images/postman-login-respuesta.png)

**Crear proceso**

![Petición para crear proceso](images/postman-proceso-peticion.png)

![Respuesta al crear proceso](images/postman-proceso-respuesta.png)

**Lector sin permiso**

![Petición del lector](images/postman-lector-peticion.png)

![Respuesta 403](images/postman-lector-respuesta-403.png)

**Sin token**

![Respuesta 401](images/postman-sin-token-respuesta-401.png)

**Arco repetido**

![Petición del arco](images/postman-arco-peticion.png)

![Respuesta 409](images/postman-arco-respuesta-409.png)
