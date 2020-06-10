# Servicios de stream del TEC: streamTEC
Ingeniería en computación, ITCR.

Primer examen del curso de diseño de software, grupo 2.

Primer semestre 2020.

Realizado por: Gerardo López Calderón.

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

Como plus añadido nótese como se tiene la propiedad user$, el '$' en TypeScript se usa como sufijo para denotar que esa propiedad es un **observable**, cuyo uso en realidad es común en el desarrollo web.

Solo faltaría la interfaz de modelo para los usuarios y ya tendríamos una implementación aproximada a la arquitectura Model View Controller. Con los Views siendo por supuesto los componentes de la UI.

![](https://i.ibb.co/GWT2JMt/Anotaci-n-2020-06-09-223942.png)

## Algunas palabras sobre accesibilidad
Una ventaja más que ofrece el desarrollo web, es que añadir capacidades de accesibilidad es extremadamente sencillo. Practicamente que el navegador hace todo por uno, pues a la ventana del navegador se le puede hacer zoom para que el contenido sea visible para todos los usuarios. Otro tema importante fue la selección de colores para que hubiera sufiente contraste entre el texto, el fondo, y demás componentes de la interfaz. Para realizar ajustes de colores en caso de que el usuario sea daltónico, se pueden usar diversos plug-ins para el navegador para que se ajuste el contenido al tipo de daltonismo que padezca el usuario.

## Principios SOLID:
* **S**: Cada componente y servicio se encarga a nivel lógico de una única tarea. Un único "rol": el servicio (controlador) de productos se encargan de la lógica de manejo, obtención y guardado de productos, así también con el servicio  o controlador de usuarios, los componentes de interfaz solo manejan la lógica necesaria para mostrar información y procesar inputs del usuario.
* **O**: A nivel de navegación se construyó el menú lateral para que sea sencillo añadir nuevos íconos o nuevas opciones. Se construyeron los thumbnails de modo que se puede añadir la plantilla html para mostrar un tipo de producto nuevo y a partir del tipo se usa la plantilla correspondiente, sin necesidad de modificar código existente.
* **L**: La construcción de los thumbnails se hizo de modo que un thumbnail reciba un producto (clase padre) y sin importar qué clase hija sea ese producto el thumbnail se contruye correctamente. 
* **I**: Se construyeron varias páginas, una para cada "actividad" del usuario (siguiendo la filosofía de desarrollo en Android)
* **D**: Los servicios funcionan como abstracciones, que además Angular agrega a las clases mediante inyección de dependencias.