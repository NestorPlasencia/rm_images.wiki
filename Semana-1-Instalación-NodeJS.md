# Instalación de NodeJS

## Instalación de un editor de código

Un editor de código es un software que permite crear y editar código en múltiples lenguajes con una interfaz más amigable, pues podríamos crear código en cualquier editor de texto como el bloc de notas.

Por ejemplo, copia y pega el siguiente código html en el bloc de notas.

`index.html`
```html
<!DOCTYPE html>
<html>
<head>
  <title>Hola bloc</title>
</head>
<body>
  <h1>Hola soy un archivo creado con bloc de notas</h1>
</body>
</html>
``` 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/html_bloc.PNG">
</p>

Guárdalo con la extensión .html 
<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/guardarhtmlbloc.PNG">
</p>
 
Y prueba abrirlo con un navegador como Google Chrome.


## Sintaxis de código.

### NOTA: Desde aquí en adelante vamos a mostrar mucho código y comandos en consola, la forma para que puedas interpretarlo, es entendiendo esta sección, no necesitas crear nada solo interpretar para poder seguir el orden en los siguientes artículos.
 

En la parte superior se indicará el lugar donde se aplicará el comando o la dirección del archivo donde va el código.

Ejemplo

`ejemplo.js`
```javascript
var variable1 = "Esto es un ejemplo de código";
```


Si el archivo ya contiene un contenido agregado y el código mostrado es algo que se tiene que agregar, haré uso de puntos consecutivos para representarlo.

`ejemplo.js`
```javascript
...  // Representa código preexistente
código a agregar
```

Ejemplo

`ejemplo.js`
```javascript
...
var variable2 = 'Esto sigue siendo un ejemplo';
```

El archivo con ambas indicaciones quedaría de la siguiente forma.

`ejemplo.js`
```javascript
var variable1 = "Esto es un ejemplo de código";
var variable2 = 'Esto sigue siendo un ejemplo';
```

Como notaras en la representación anterior en javascript se usa el doble slash para hacer comentarios que ayudarán al entendimiento del código

`ejemplo.js`
```javascript
// Este es un comentario
```

También haré uso de los comentarios para segmentar archivos que necesiten tener un orden para un mejor entendimiento y evitar errores.

`ejemplo.js`
```javascript
// PARTE I

código parte 1

//PARTE II

código parte 2
```

Si necesito agregar código adicional en la PARTE 1 lo detallare de la siguiente forma.

`ejemplo.js`
```javascript
// PARTE I
...
código adicional de la parte 1

```

De esta forma el código final quedara así.

`ejemplo.js`
```javascript
// PARTE I

código parte 1
código adicional de la parte 1

//PARTE II

código parte 2
```


## Instalación de editor de código

Ahora instalaremos un editor de código, en esta ocasión utilizaremos [Sublime Text 3](https://www.sublimetext.com/3), aquí podrás descargarlo.

Una vez instalado arrastramos la carpeta en la cual creaste el archivo y miremos el archivo en el editor.
 
<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/sublimeview.PNG">
</p>

Con los editores de código obtenemos una mejor visualización del código.

## Instalación de [Cmder](http://cmder.net/) en Windows.

Tanto los sistemas de distribución Linux como el sistema operativo de Apple poseen una consola o terminal, Windows también posee una pero con una interfaz un poco complicada, puedes abrirla buscando cmd, si esta interfaz no te agrada puedes descargar un software llamado [cmder](http://cmder.net/).

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/cmderinterfaz.PNG">
</p>

### NOTA: Desde aquí en adelante haremos referencia a Cmder como el uso de consola o terminal.
 
## Instalación de Node JS

Node es un entorno de ejecución de JavaScript del lado del servidor, está disponible en [descargas](https://nodejs.org/es/download/) para los tres principales sistemas operativos.

Una vez instalado vamos a confirmar que se encuentra disponible, para esto ejecutamos el siguiente comando dentro de la terminal.

`consola`
```
node –v
```

Como resultado nos dará la versión de node que hemos instalado.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/nodeversion.PNG">
</p>
 
Si tienes inconvenientes en tu sistema operativo para la instalación, el siguiente video puede ayudarte.

<p align="center">
  <a href="https://www.youtube.com/watch?v=PLD8sZPevEU" target="_blank"><img src="https://img.youtube.com/vi/PLD8sZPevEU/0.jpg"></a>
</p>

## Inicialializar un proyecto de Node


Para entender un poco más de la forma en la que puedes usar la consola, este pequeño video te será de gran ayuda.

<p align="center">
  <a href="https://www.youtube.com/watch?v=kRHjketWYdk
" target="_blank"><img src="https://img.youtube.com/vi/kRHjketWYdk/0.jpg"></a>
</p>

Para crear un proyecto con Node JS necesitamos crear una carpeta que la contendrá. Ejecutamos el siguiente comando en la terminal.

`consola`
```
mkdir hackspace
```

Este comando crea un directorio o carpeta con el nombre hackspace, si deseas puedes cambiar este nombre.

Ahora ingresaremos a este directorio con el comando cd.

`consola`
```
cd hackspace
```

Una vez situados en la carpeta ejecutamos el comando de npm init.

`consola`
```
npm init
```

A continuación se pedirá brindar cierta información sobre el proyecto, pueden colocar lo que ustedes gusten. 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/package.PNG">
</p>

Esta información creará un archivo en la carpeta de nombre package.json.

Para terminar añade la carpeta del proyecto a Sublime Text.

La carpeta la podrás encontrar siguiendo la dirección que aparece en tu carpeta, como por ejemplo en la imagen superior 

`explorador de archivos`
```
C:\Users\Nestor\hackspace
```

Arrastra la carpeta a sublime o ve en Sublime Text a File -> Open Folder y añádelo.
 
<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/sublimepackage.PNG">
</p>
|

