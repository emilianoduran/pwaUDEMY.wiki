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
  <img src="./Doc/img/intro.png" style="width:800px" alt="Captura de pantalla diapositiva del curso"/>
  <figcaption>¿Cómo trabaja un service worker?</figcaption>
</figure>