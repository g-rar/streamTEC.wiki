### Ingeniería en computación, ITCR.
### Primer examen del curso de diseño de software, grupo 2.
### Primer semestre 2020.
### Realizado por: Gerardo López Calderón.
### Fecha de entrega: Por definir

# Contenidos
* [Introducción](https://github.com/g-rar/streamTEC/wiki/Documentaci%C3%B3n#introducci%C3%B3n)
* [Problema](https://github.com/g-rar/streamTEC/wiki/Documentaci%C3%B3n#problema)
* [Estrategia](https://github.com/g-rar/streamTEC/wiki/Documentaci%C3%B3n#estrategia)
* [Solución](https://github.com/g-rar/streamTEC/wiki/Documentaci%C3%B3n#soluci%C3%B3n)
* [Diagramas y patrones](https://github.com/g-rar/streamTEC/wiki/Documentaci%C3%B3n#diagramas-y-patrones)
* [Sobre accesibilidad](https://github.com/g-rar/streamTEC/wiki/Documentaci%C3%B3n#algunas-palabras-sobre-accesibilidad)
* [Principios SOLID](https://github.com/g-rar/streamTEC/wiki/Documentaci%C3%B3n#principios-solid)
* [Distribución de trabajo](https://github.com/g-rar/streamTEC/wiki/Documentaci%C3%B3n#distribuci%C3%B3n-de-trabajo)
* [Conlusiones y recomendaciones](https://github.com/g-rar/streamTEC/wiki/Documentaci%C3%B3n#conclusiones-y-recomendaciones)
* [Referencias](https://github.com/g-rar/streamTEC/wiki/Documentaci%C3%B3n#referencias)
# Introducción
En este trabajo se buscó una solución enfocada en el modelado de datos y arquitectura de software. El propósito general es hacer un prototipo de una plataforma de streaming que ofrezca suscripciones para consumir contenido como música y videos. Se implementó con tecnología web usando Angular y Firebase.

## Problema
Se nos pidió desarrollar un prototipo funciona de una aplicación que brinde un servicio de streaming de música y videos. Tomando en consideración patrones de diseño, accesibilidad y los principios SOLID. La aplicación tiene diferentes tipos de suscripciones de los usuarios, con descuentos de cumpleaños y creación de playlists personalizadas por usuario. Se declararon cuatro tipos de suscripción (solo música, solo video, premium y bajo demanda) y no se dió mucha explicación acerca de lo que un usuario podía o no podía hacer con cada suscripción. Además de esto, no se nos dió un formato para entregar la documentación (henos aquí) y se nos permite usar la tecnología que querramos, por lo que había cierto espacio para la interpretación.

## Estrategia
Se estudiaron los principios SOLID y se construyó la solución teniéndolos en cuenta. Para implementar patrones de diseño en lugar de decidir uno o varios patrones y construir la aplicación, se replanteó el problema para que la construcción de los patrones fuera más intuitiva. En otras palabras se buscó replantear el problema para que los patrones fueran una solución natural, en vez de una meta per se.

Con respecto a las suscripciones se tomó la siguiente interpretación:
* **Bajo demanda**: Cuando el usuario crea la cuenta, por defecto adquiere una suscripción "bajo demanda", lo cuál significa que no puede consumir ningún contenido, tanto música como video, que no se haya comprado. Este tipo de suscripción es gratuito ya se que paga por producto individual. Además, después de comprar un producto podrá tener acceso aún si ese producto no lo incluye su suscripción actual.
* **Solo música, solo video**: Estos le cobran al usuario una mensualidad que les da acceso ilimitado solo al tipo de contenido correspondiente (sólo múscia, sólo video). Además pueden comprar o consumir cualquier contenido que hayan comprado, aún si no es del tipo de la suscripción.
* **Premium**: Se cobra una mensualidad más alta, pero permite consumir cualquier contenido. Aún si se cancela esta suscripción el usuario puede consumir todo el contenido que haya comprado.

## Solución
### La tecnología a usar, una buena manera de replantear el problema 
Se implementó la solución como una aplicación web desarrollada con Angular en el lenguaje TypeScript. TypeScript es un lenguaje de que viene de JavaScript, y es poco usual ver un lenguaje que no sea de POO siendo usado para enseñar o aprender de patrones de diseño. Convenientemente, TypeScript le añade a JavaScript muchas funcionalidades pero principalmente da la posibilidad de escribir código "pseudo-estáticamente tipado". Por lo que es más conveniente a la hora de traducir patrones de diseño a TypeScript.

Otra ventaja de usar web, es que uno puede diseñar la interfaz con html y css, dando mucha libertad para personalización, con el beneficio sumado de que Angular permite diseñar componentes de interfaz reutilizables en distintos sitios de la página.

Una última razón para utilizar un framework como angular es que el diseño del framework incentiva la implementación de patrones, separando la lógica de la interfaz en componentes y la lógica de la aplicación en servicios. Con respecto a los diseños se detallarán más adelante.

También se utilizó [firebase](https://firebase.google.com/) para el almacenamiento de datos y manejo de usuarios, y se implementó la  [API de datos de YouTube](https://developers.google.com/youtube/v3) para la generación de contenido. Lo cual me lleva a...

### Funcionalidad adicional, los patrones ahora sí parecen necesarios...
La intención inicial de la aplicación era que se utilizaran datos dummy almacenados en memoria apegandose al diseño propio. Pero esto genera el problema de que se realiza la aplicación utilizando los patrones de diseño porque los patrones de diseño son un requerimiento **del problema** y no una solución **para el problema**. Por esta razón (además de desafío propio) se añadieron las siguientes características:
* **Es una verdadera aplicación web**: Está almacenada en el host de gitHubPages y es utilizable desde cualquier dispositivo con un navegador de internet (parcialmente, se recomienda usarse en un navegador de escritorio 😅).
* **Persistencia de datos**: Usa la BD de Firestore para guardar información sobre los productos y de los usuarios.
* **Manejo de usuarios**: Usa Firebase Authentication para la creación de cuentas usando correo y contraseña. 
* **Consumo de una API externa** (no usable actualmente): Para la generación (y consumo) de contenido se utilizan videos de YouTube, tanto para videos como para música. Se puede crear contenido en la dirección [/addContent](https://g-rar.github.io/streamTEC/addContent) e ingresando una URL de algún video de youtube junto con unos pocos datos adicionales para cumplir con los requerimientos. **Disclaimer**: Se ha excedido el límite de consultas para consumir la API, por lo que no se puede generar más contenido, sin embargo los vídeos se pueden ver con normalidad.

## Diagramas y patrones:
No creo conveniente hacer un diagrama de clases con todos los elementos que genera angular, pues sería muy poca de la información sería relevante a la evaluación. Por lo que voy a usar los diagramas para ilustrar elementos significativos de la aplicación. Podríamos empezar hablando del modelado de datos para el producto.
### Productos
Como estamos trabajando solo con modelo de datos, se representa la información de los productos como interfaces de TypeScript. Para los productos se hace una herencia sencilla.

![](https://i.ibb.co/t4fm3Nj/Anotaci-n-2020-06-09-214338.png)

Sin embargo, como se generan los productos desde la API de YouTube, necesitamos conocer también cómo van a llegar los datos de allí, el diagrama de la respuesta de la API se ve algo como esto:

![](https://i.ibb.co/QCN9n02/Anotaci-n-2020-06-09-215002.png)

VideoListResponse es el objeto raíz que retorna la API. Hay mucha información que no necesitamos para construir nuestro producto y hace falta añadir información que la API no me puede dar. Naturalmente surge la siguiente idea: 
### Patrón builder
La solución al problema es la construcción de una clase que pueda tomar todos esos datos junto con los que haga falta y construir el producto como lo necesito. Así que se implementó la clase productBuilder.
![](https://i.ibb.co/5r0czF5/Anotaci-n-2020-06-09-220036.png)

### Almacenamiento de datos, una aproximación a MVC
Ya tenemos nuestros productos constuidos, ahora la pregunta es cómo guardarlos en la BD. Firestore aporta una librería con la que podemos hacer llamadas y guardar objetos, pero hacer cada una de esas llamadas implica varias líneas de código por lo que se usa un "controlador" (Angular prefiere llamarlos "servicios") que administra toda la lógica relacionada a los productos, nótese como este hace las llamadas al servicio de Firestore:
![](https://i.ibb.co/ypXyrFh/Anotaci-n-2020-06-09-221459.png)

Del mismo modo se implementó un controlador similar para los usuarios, más específicamente la lógica de autenticación y del usuario autenticado, por lo que a este controlador de usuarios se le llama servicio de 'auth' (por eso y porque es una convención de firebase):

![](https://i.ibb.co/DYhgTKH/Anotaci-n-2020-06-09-223204.png)

### Una breve aparición de Observable
Como plus añadido nótese como se tiene en el diagrama anterior la propiedad user$, el '$' en TypeScript se usa como sufijo para denotar que esa propiedad es un **observable**, cuyo uso en realidad es común en el desarrollo web. Es genial para hacer cambios dinámicos en la aplicación dependiendo de la información del usuario. 

### Modelo de usuario
Solo faltaría la interfaz de modelo para los usuarios y ya tendríamos una implementación aproximada a la arquitectura Model View Controller. Con los Views siendo por supuesto los componentes de la UI.

![](https://i.ibb.co/GWT2JMt/Anotaci-n-2020-06-09-223942.png)

## Algunas palabras sobre accesibilidad
Una ventaja más que ofrece el desarrollo web, es que añadir capacidades de accesibilidad es extremadamente sencillo. Practicamente que el navegador hace todo por uno, pues a la ventana del navegador se le puede hacer zoom para que el contenido sea visible para todos los usuarios. Además existen narradores de pantalla que leen automáticamente el contenido de la página, como [ChromeVox](https://chrome.google.com/webstore/detail/chromevox-classic-extensi/kgejglhpjiefppelpmljglcjbhoiplfn/related?hl=en). Otro tema importante fue la selección de colores para que hubiera sufiente contraste entre el texto, el fondo, y demás componentes de la interfaz. Para esto y otras pruebas de accesibilidad se utilizó la extensión [axe-coconut](https://chrome.google.com/webstore/detail/axe-coconut-web-accessibi/iobddmbdndbbbfjopjdgadphaoihpojp/related?hl=en) cuya función es analizar una página y buscar errores de accesibilidad, después se hicieron las correcciones correspondientes: como poner texto alternativo a los thumbnails e íconos de navegación.

## Principios SOLID:
Aunque la metodología SOLID surgió de la programación orientada a objetos, muchas de las buenas prácticas se pueden traducir al entorno de Angular-TypeScript. Particularmente en esta aplicación se hizo, en términos generales, lo siguiente:
* **S**: Cada componente y servicio se encarga a nivel lógico de una única tarea. Un único "rol": el servicio (controlador) de productos se encargan de la lógica de manejo, obtención y guardado de productos, así también con el servicio  o controlador de usuarios, los componentes de interfaz solo manejan la lógica necesaria para mostrar información y procesar inputs del usuario.
* **O**: A nivel de navegación se construyó el menú lateral para que sea sencillo añadir nuevos íconos o nuevas opciones. La lógica de manejo de productos no depende de qué tipo de producto sea, lo cual permite que se puedan añadir tipos de productos, además se construyeron los thumbnails de modo que se puede añadir la plantilla html para mostrar un tipo de producto nuevo y a partir del tipo se usa la plantilla correspondiente, sin necesidad de modificar código existente.
* **L**: La construcción de los thumbnails se hizo de modo que un thumbnail reciba un producto (clase padre) y sin importar qué clase hija sea ese producto el thumbnail se contruye correctamente. Pero aparte de los productos, no se utiliza más herencia.
* **I**: Se construyeron varias páginas, una para cada "actividad" del usuario (siguiendo la filosofía de desarrollo en Android). A nivel de código cada componente y servicio depende únicamente de los elementos que utiliza o de los que se compone. 
* **D**: Los servicios funcionan como abstracciones, que además Angular agrega a las clases mediante inyección de dependencias. Los controladores en sí mismos se entienden como abstracciones de "administrador" de información para clases particulares.

## Distribución de trabajo
Todo yo 😅. Sería justo darle crédito a los desarrolladores de las tecnologías web, Angular, Firebase y la API YouTube que hicieron las herramientas para realizar este trabajo 💖.

## Conclusiones y recomendaciones
Fue un trabajo grande en comparación con el enunciado. Sin embargo se logró mucho en poco tiempo. Como reflexión acerca de los patrones de diseño y recomendación para la arquitectura y diseño de software quería que este proyecto fuera testimonio de que los patrones de diseño deben verse como **herramientas** para la solución de problemas, no como problemas a resolver en sí mismos. Por ejemplo: si un proyecto no tiene la intención de expandirse en alcance en ningún momento, diseñar la aplicación para que sea expandible en cada minucioso aspecto puede en realidad ser contraproducente y solo añadir costo/complejidad en el desarrollo y mantenimiento de modo innecesario. Por eso el arquitecto de software tiene que diseñar la solución al problema respondiendo al problema y a futuros problemas potenciales, balanceando que no crezca en complejidad innecesaria.

## Referencias
* Firebase: https://firebase.google.com/
* Angular: https://angular.io/
* Principios SOLID: https://en.wikipedia.org/wiki/SOLID
* Video sobre accesibilidad en web: https://www.youtube.com/watch?v=-ao_Kc_8rpE&t=216s
* Extensión de Chrome para pruebas de accesibilidad: https://chrome.google.com/webstore/detail/axe-coconut-web-accessibi/iobddmbdndbbbfjopjdgadphaoihpojp/related?hl=en
* Lector de pantalla para chrome: https://chrome.google.com/webstore/detail/chromevox-classic-extensi/kgejglhpjiefppelpmljglcjbhoiplfn/related?hl=en