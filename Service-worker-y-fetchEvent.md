# Contenido de sección

**Service Worker y Fetch Event** | **01:02:25 Horas**
---------------------------------|---------------------
Introducción a la sección  | 02:56
Temas puntuales de la sección | 00:16
Introducción al Service Worker | 05:56
Inicio del proyecto - Service Worker básico | 05:49
Instalación del Service Worker | 10:20
Service Worker - Fetch Event | 11:20
Formas válidas para realizar peticiones desde el evento Fetch | 05:51
Modificando la respuesta de la petición Fetch | 04:37
Tarea - Interceptar y modificar peticiones | 03:28
Manejo de errores en el Fetch Event | 11:25
Nota: Manejo de errores en el Fetch | 00:12
Código fuente de la sección | 00:14
Examen sobre Service Workers | 10 preguntas

## Resumen puntual de la sección:

- Esta sección está enfocada principalmente en el tema del service worker, ¿cómo instalarlo? y ¿qué podemos hacer con él?

- También aprenderemos a modificar respuestas que es un tema crucial cuando llegues al tema del manejo del cache y respuestas offline.

- Pero primero necesito que comprendamos qué puede hacer el service worker y sobre todo, que comprendan el poder que tiene sobre toda su aplicación web

### Introducción a los Services Workers
Un sw se compone de muchos eventsListeners que escuchan eventos como

Eventos | Descripción
------------ | -------------
`install` | Cuando se instala
`activate` | Cuando se activa el sw
`push` | Cuando recibe una notificación push
`fetch` | Cuando hace algún fetch
`sync` | Cuando se recupera la conexión a internet y necesita sincronizar la data
`message` | Cuando recibe algun mensaje de la app



<figure>
  <img src="https://github.com/emilianoduran/pwaUDEMY/blob/service-worker/Doc/img/intro.png" style="width:800px" alt="Captura de pantalla diapositiva del curso"/>
  <figcaption>¿Cómo trabaja un sitio web? - Habitualmente cuando se carga un sitio web se hacen las peticiones al servidor. Archivos html, css,Javascripta y demás assets(imágenes, vídeos, audios). Un a  vez que el servidor recepta las peticiones envia las respuestas para que el navegador pueda construir el sitio web. Cada vez que hacemos un "refresh"del navegador ocurre esto. El service worker será el encargado de recibir esas peticiones y dependiendo de su estado y el estado de la conexión. Si los archivos se encuentran almacenados en cache, el sw devolverá esa respuesta, de lo contrario la información continuará hasta el servidor hasta conseguir la resolución. Que podrían ser los archivos solicitados o un error 404 "no encontrado"</figcaption>
</figure>

***
<figure>
  <img src="https://github.com/emilianoduran/pwaUDEMY/blob/service-worker/Doc/img/intro2.png" style="width:800px" alt="Captura de pantalla diapositiva del curso"/>
  <figcaption>¿Cómo funciona el service worker? - Una vez creado el SW será el encargado de recibir esas peticiones y resolverá dependiendo de su estado y el estado de la conexión. Si los archivos se encuentran almacenados en cache, el sw devolverá esa respuesta, de lo contrario la información continuará hasta el servidor hasta conseguir la resolución. Que podrían ser los archivos solicitados o un error 404 "no encontrado". Las solicitudes que podría procesar son, archivos estáticos (html, css, js, img y demás assets) o solicitudes a distintas apis, y bases de datos locales en el dispositivo del cliente.En caso de poseer esta información dará la respuesta en lugar del servidor aún sin conexión a Internet. </figcaption>
</figure>

***

<figure>
  <img src="https://github.com/emilianoduran/pwaUDEMY/blob/service-worker/Doc/img/intro3.png" style="width:800px" alt="Captura de pantalla diapositiva del curso"/>
  <figcaption>**Corre en el background ** - Una vez creado el SW será el encargado de recibir esas peticiones y resolverá dependiendo de su estado y el estado de la conexión. Si los archivos se encuentran almacenados en cache, el sw devolverá esa respuesta, de lo contrario la información continuará hasta el servidor hasta conseguir la resolución. Que podrían ser los archivos solicitados o un error 404 "no encontrado". Las solicitudes que podría procesar son, archivos estáticos (html, css, js, img y demás assets) o solicitudes a distintas apis, y bases de datos locales en el dispositivo del cliente.En caso de poseer esta información dará la respuesta en lugar del servidor aún sin conexión a Internet. </figcaption>
</figure>