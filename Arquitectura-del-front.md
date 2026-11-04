El front es una aplicación de una sola página hecha con Angular, con componentes standalone y CSS propio. Habla con el backend por HTTP. No usa librerías de interfaz ni de diagramas.

## Carpetas

Todo está en `src/app/`:

- `core/`: configuración, servicios del API, manejo de errores y el layout (barra superior y contenido).
- `shared/`: componentes reutilizables. Son el paginador, el diálogo de confirmación, la alerta de error, el mensaje de error por campo, la etiqueta de estado y los componentes SVG del diagrama.
- `features/`: una carpeta por pantalla o recurso: procesos, roles, usuarios, permisos, compartidos, registro, invitación y editor.
- `models/`: las interfaces TypeScript del contrato del backend, un archivo por dominio.

## Servicios

Hay un servicio por recurso del API: procesos, pools, lanes, nodos, arcos, mensajes, correlaciones, roles, usuarios, invitaciones, empresas, compartidos y permisos de estructura. Cada uno usa `HttpClient` y devuelve observables. Los filtros solo viajan como parámetros cuando tienen valor, y la paginación es de 10 elementos por página, con la página en base 0.

## Estado

Las pantallas simples guardan su estado en signals dentro del componente. Los listados mandan cada consulta a un `Subject` y la resuelven con `switchMap`, así una consulta nueva cancela la anterior. El editor del diagrama tiene su propio `EditorStateService`, que guarda el diagrama, la selección y los errores, y vuelve a cargar el diagrama después de cada cambio.

## Comunicación entre componentes

Los componentes compartidos reciben datos con `input()` y avisan con `output()`. El paginador emite la página pedida, el diálogo emite `confirmar` o `cancelar`, y el lienzo del diagrama recibe el árbol y emite la selección y los movimientos sin conocer el servicio. Quien decide qué hacer es el componente padre.

## Rutas

Las rutas viven en `app.routes.ts` y cada pantalla se carga con `loadComponent`. Una ruta comodín (`**`) lleva al inicio. La navegación interna usa `routerLink` o `Router.navigate`, para no recargar la página y no perder el estado en memoria. El servidor devuelve `index.html` en cualquier ruta desconocida: `ng serve` lo hace solo y nginx lo hace con `try_files`.

## Configuración en runtime

La dirección del backend no se fija al compilar. Antes de arrancar, la app lee `config.json` con `provideAppInitializer`. Ese archivo trae `apiUrl` y el `usuarioFijo` (correo y rol). En Docker, el contenedor genera el archivo al arrancar a partir de variables de entorno.

## Usuario y roles

En esta entrega no hay login. El backend atiende todas las peticiones como un usuario fijo y el front lee su correo y su rol de `config.json`. Según el rol se ocultan o se deshabilitan acciones:

- `ADMINISTRADOR` puede todo.
- `EDITOR` crea y edita, pero no elimina ni gestiona usuarios, roles, permisos ni compartidos.
- `SOLO_LECTURA` solo consulta.

El backend aplica las mismas reglas. Si una acción no está permitida, responde 403 y el front muestra su detalle.

## Errores

El backend responde los errores como `application/problem+json`. Unas funciones puras en `core/errors` leen el `detail` y los errores por campo de un 400. El texto del backend se muestra tal cual.

## Editor del diagrama

El diagrama es un SVG dibujado con componentes Angular. Permite crear pools, lanes, actividades, gateways, eventos, arcos y mensajes entre pools, y mover los nodos arrastrándolos. Un proceso publicado queda en solo lectura, igual que para un rol sin permiso de edición. El visor de procesos compartidos usa el mismo lienzo, sin arrastre.

## Pruebas

Las pruebas usan Vitest y se corren con `npm test`. Cubren los servicios del API, las utilidades puras (errores, disposición y arrastre del diagrama), la lógica del editor, los componentes compartidos y algunas pantallas, como el listado de procesos, el registro y la invitación.
