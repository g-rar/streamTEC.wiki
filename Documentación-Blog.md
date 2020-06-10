# (Documentación informal) Servicios de stream del TEC: streamTEC
Ingeniería en computación, ITCR.

Primer examen del curso de diseño de software, grupo 2.

Primer semestre 2020.

Realizado por: Gerardo López Calderón.

## Problema
Se nos pidió desarrollar un prototipo funciona de una aplicación que brinde un servicio de streaming de música y videos. Tomando en consideración patrones de diseño, accesibilidad y los principios SOLID. La aplicación tiene diferentes tipos de suscripciones de los usuarios, con descuentos de cumpleaños y creación de playlists personalizadas por usuario. Se declararon cuatro tipos de suscripción (solo música, solo video, premium y bajo demanda) y no se dió mucha explicación acerca de lo que un usuario podía o no podía hacer con cada suscripción. Además de esto, no se nos dió un formato para entregar la documentación (henos aquí) y se nos permite usar la tecnología que querramos, por lo que había cierto espacio para la interpretación.

## Estrategia
Se estudiaron los principios SOLID y se construyó la solución teniéndolos en cuenta. Para implementar patrones de diseño en lugar de decidir uno o varios patrones y contruir la aplicación, se replanteó el problema para que la construcción de los patrones fuera más intuitiva. En otras palabras se buscó replantear el problema para que los patrones fueran una solución natural, en vez de una meta per se.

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
La intención inicial de la aplicación era que se utilizaran datos almacenados en memoria apegandose al diseño propio. Pero esto genera el problema de que se realiza la aplicación utilizando los patrones de diseño porque los patrones de diseño son un requerimiento **del problema** y no una solución **para el problema**. Por esta razón (además de desafío propio) se añadieron las siguientes características:
* **Es una verdadera aplicación web**: Está almacenada en el host de gitHubPages y es utilizable desde cualquier dispositivo con un navegador de internet (parcialmente, se recomienda usarse en un navegador de escritorio 😅).
* **Persistencia de datos**: Usa la BD de Firestore para guardar información sobre los productos y de los usuarios.
* **Manejo de usuarios**: Usa Firebase Authentication para la creación de cuentas usando correo y contraseña. 
* **Consumo de una API externa**: Para la generación (y consumo) de contenido se utilizan videos de YouTube, tanto para videos como para música. Se puede crear contenido en la dirección [/addContent](https://g-rar.github.io/streamTEC/addContent) e ingresando una URL de algún video de youtube junto con unos pocos datos adicionales para cumplir con los requerimientos.

# Ahora sí, la documentación que pidió la profe jejeps
## Diagramas y patrones:
Creo conveniente hacer un diagrama de clases con todos los elementos que genera angular, pues sería muy poca de la información sería relevante a la evaluación. Por lo que voy a usar los diagramas para ilustrar elementos significativos de la aplicación. Y
