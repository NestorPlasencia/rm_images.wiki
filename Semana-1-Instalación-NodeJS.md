# Instalación de NodeJS

## Instalación de un editor de código

Un editor de código es un software que permite crear y editar código en múltiples lenguajes con una interfaz más amigable, pues podríamos crear código en cualquier editor de texto como el bloc de notas.

Por ejemplo, copia y pega el siguiente código html en el bloc de notas.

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
 
## Instalación de Node JS

Node es un entorno de ejecución de JavaScript del lado del servidor, está disponible en [descargas](https://nodejs.org/es/download/) para los tres principales sistemas operativos.

Una vez instalado vamos a confirmar que esta disponible, para esto ejecutamos el siguiente comando dentro de la terminal.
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

Para crear un proyecto con Node JS necesitamos crear una carpeta que la contendrá, ejecutamos el siguiente comando en la terminal.
```
mkdir hackspace
```
Este comando crea un directorio o carpeta con el nombre hackspace, si deseas puedes cambiar este nombre

Ahora ingresaremos a este directorio con el comando cd
```
cd hackspace
```
Una vez en situados en la carpeta ejecutamos el comando de npm init
```
npm init
```
A continuación se pedirá brindar cierta información sobre el proyecto, pueden colocar lo que ustedes gusten. 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/package.PNG">
</p>

Esta información creara un archivo en la carpeta de nombre package.json.
 
<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/sublimepackage.PNG">
</p>
