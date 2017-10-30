# Introducción

## Roles en el desarrollo de productos digitales.

En la etapa de desarrollo de productos digitales para la web tenemos dos perfiles muy comunes: el frontend developer y el backend developer. Para entender sus funciones y campos de desarrollo te presentamos el siguiente video.

<p align="center">
  <a href="https://www.youtube.com/watch?v=ge4h5uJN6KI&t=6m30s" target="_blank"><img src="https://img.youtube.com/vi/ge4h5uJN6KI/0.jpg"></a>
</p>

Ahora que conocemos la parte del desarrollo de un producto digital de la que está encargado un backend developer, veamos cómo funciona una aplicación web como el ejemplo mostrado de airbnb.

## ¿Qué es una aplicación web?

Una aplicación Web es un sitio Web que contiene páginas con contenido variable, parcialmente o en su totalidad. El contenido final de una página se determina sólo cuando el usuario solicita cierta información del servidor Web. Dado que el contenido final de la página varía de una petición a otra, este tipo de página se denomina página dinámica.
 
Por ejemplo cada vez que abres la página de YouTube aparece una lista de videos diferentes para cada usuario y se actualiza según el contenido que consumas. 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/youtube_recomendaciones.PNG">
</p>

Las aplicaciones Web se crean en respuesta a diversas necesidades o problemas. A continuación, se describen los usos más habituales de las aplicaciones Web y se proporciona un ejemplo.

## Usos comunes de las aplicaciones Web

Las aplicaciones Web pueden tener numerosos usos, tanto para los visitantes como para los desarrolladores, entre otros:

* Permitir a los usuarios localizar información de forma rápida y sencilla en un sitio Web en el que se almacena gran cantidad de contenido.

Este tipo de aplicación web ofrece a los visitantes la posibilidad de buscar contenido, organizarlo y navegar por él de la manera que estimen oportuna. 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/google_busqueda.PNG">
</p>
 
* Recoger, guardar y analizar datos suministrados por los visitantes de los sitios.

En el pasado, los datos introducidos en los formularios HTML se enviaban como mensajes de correo electrónico a los empleados o a aplicaciones CGI para su procesamiento. Una aplicación Web permite guardar datos de formularios directamente en una base de datos, además de extraer datos y crear informes basados en la Web para su análisis. Ejemplos de ello son las páginas de los bancos en línea, las páginas de tiendas en línea, las encuestas y los formularios con datos suministrados por el usuario.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/facebook_registro.PNG">
</p>
 
* Actualizar sitios Web cuyo contenido cambia constantemente.

Una aplicación Web evita al diseñador Web tener que actualizar continuamente el código HTML del sitio. Los proveedores de contenido, como los editores de noticias, proporcionan el contenido a la aplicación Web y ésta actualiza el sitio automáticamente. 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/partido_envivo.PNG">
</p>

## Funcionamiento de una aplicación Web

Una aplicación Web es un conjunto de páginas Web estáticas y dinámicas. Una página Web estática es aquélla que no cambia cuando un usuario la solicita: el servidor Web envía la página al navegador Web solicitante sin modificarla, por el contrario, el servidor modifica las páginas Web dinámicas antes de enviarlas al navegador solicitante. La naturaleza cambiante de este tipo de página es la que le da el nombre de dinámica.

## Procesamiento de páginas web estáticas

Un sitio Web estático consta de un conjunto de páginas y de archivos HTML relacionados alojados en un equipo que ejecuta un servidor Web.

Un servidor Web es un software que suministra páginas Web en respuesta a las peticiones de los navegadores Web. 
La petición de una página se genera cuando el usuario hace clic en un vínculo de una página Web, elige un marcador en un navegador o introduce una URL en el cuadro de texto Dirección del navegador.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/facebook_url.PNG">
</p>
 
El contenido final de una página Web estática lo determina el diseñador de la página y no cambia cuando se solicita la página. A continuación se incluye un ejemplo:

```html
<!DOCTYPE html>
  <html>
    <head>
      <title>Hola mundo en HTML</title>
    </head>
    <body>
      <h1>Hola mundo</h1>
      <p>Esta es un ejemplo sencillo de un archivo html.</p>
    </body>
</html>
```
El diseñador escribe todas y cada una de las líneas de código HTML de la página antes de colocarla en el servidor. El código HTML no cambia una vez colocado en el servidor y por ello, este tipo de páginas se denomina página estática.

Cuando el servidor Web recibe una petición de una página estática, el servidor lee la solicitud, localiza la página y la envía al navegador solicitante, como se muestra en el siguiente ejemplo:

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/web_estatica.jpg">
</p>
 
1. El navegador web solicita la página estática. 
2. El servidor localiza la página. 
3. El servidor Web envía la página al navegador solicitante. 

En el caso de las aplicaciones Web, algunas líneas de código no están determinadas cuando el usuario solicita la página. Estas líneas deben determinarse mediante algún mecanismo antes de enviar la página al navegador. En la siguiente sección se describe dicho mecanismo.

## Procesamiento de páginas dinámicas

Cuando un servidor Web recibe una petición para mostrar una página Web estática, el servidor la envía directamente al navegador que la solicita. Cuando el servidor Web recibe una petición para mostrar una página dinámica, sin embargo, reacciona de distinta forma: transfiere la página a un software especial encargado de finalizar la página. Este software especial se denomina servidor de aplicaciones.

El servidor de aplicaciones lee el código de la página, finaliza la página en función de las instrucciones del código y elimina el código de la página. El resultado es una página estática que el servidor de aplicaciones devuelve al servidor Web, que a su vez la envía al navegador solicitante. Lo único que el navegador recibe cuando llega la página es código HTML puro. A continuación, se incluye una vista de este proceso: 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/web_dinamica.jpg">
</p>

1. El navegador web solicita la página dinámica. 
2. El servidor web localiza la página y la envía al servidor de aplicaciones. 
3. El servidor de aplicaciones busca instrucciones en la página y la termina. 
4. El servidor de aplicaciones pasa la página terminada al servidor web. 
5. El servidor web envía la página finalizada al navegador solicitante. 

## Acceso a una base de datos

Un servidor de aplicaciones le permite trabajar con recursos del lado del servidor, como las bases de datos. Por ejemplo, una página dinámica puede indicar al servidor de aplicaciones que extraiga datos de una base de datos y los inserte en el código HTML de la página.

El uso de una base de datos para almacenar contenido permite separar el diseño del sitio Web del contenido que se desea mostrar a los usuarios del sitio. En lugar de escribir archivos HTML individuales para cada página, sólo se necesita escribir una página —o plantilla— para los distintos tipos de información que se desea presentar. Posteriormente, podrá cargar contenido en una base de datos y, seguidamente, hacer que el sitio Web recupere el contenido en respuesta a una solicitud del usuario. También puede actualizar la información en un único origen y, posteriormente, implantar ese cambio en todo el sitio Web sin necesidad de editar manualmente cada página. 

En el siguiente ejemplo se muestra el proceso de consulta de base de datos y de devolución de los datos al navegador:
 
<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/web_base de datos.jpg">
</p>

1. El navegador web solicita la página dinámica. 
2. El servidor web localiza la página y la envía al servidor de aplicaciones. 
3. El servidor de aplicaciones busca instrucciones en la página. 
4. El servidor de aplicaciones envía la consulta al controlador de la base de datos. 
5. El controlador ejecuta la consulta en la base de datos.
6. La información requerida se devuelve al controlador. 
7. El controlador pasa la información al servidor de aplicaciones. 
8. El servidor de aplicaciones inserta los datos en una plantilla y luego pasa la página final al servidor web. 
9. El servidor Web envía la página finalizada al navegador solicitante. 

Puede utilizar prácticamente cualquier base de datos con su aplicación Web, siempre y cuando se haya instalado el controlador de base de datos correcto en el servidor.

Con esto hemos hecho una pequeña revisión de todo lo que iremos aprendiendo juntos estas 4 semanas.