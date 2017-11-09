# Reto semana 2

## Carlos y sus amigos - Segunda Parte

Para este reto vamos utilizar todo lo aprendido en la semana 2, Ahora toda la información de ti y tus amigos tiene que ser almacenada en mongoDB.

Así que el reto consiste en crear una entidad, que llevara las propiedades de nombres y apellidos, para insertar esta información puedes crear una petición por url como vimos en la sección Esquemas y Modelos

```
/agregar/:nombres/:apellidos/ 
```

Esta entidad además tiene que tener un listado de sus amigos los cuales serán agregados mediante un formulario como vimos en la sección Formularios.

```html
<h3>Agregar amigo</h3>

<form method="post">
		
	<label for="nombres-text" >Nombres:</label>
	<div >
		<input id="nombres" name ="nombres" type="text" placeholder="Nombres" id="nombres-text">
	</div>

	<label for="apellidos-text" >Apellidos:</label>
	<div >
		<input id="apellidos" name ="apellidos" type="text" placeholder="Apellidos" id="apellidos-text">
	</div>

	<button type="submit">Enviar</button>

</form>
```

En resumen la entidad en mongo tendrá la siguiente estructura.

```
{
	"nombres": "Carlos Eduardo",
	"apellidos": "Plasencia Prado",
	"amigos":[
		{
			"nombres": "Nestor Amilcar",
			"apellidos": "Plasencia Prado"
		}
		{
			"nombres": "Brian Gustavo",
			"apellidos": "Britto Juro"
		}
		{
			"nombres": "Luis José Antonio",
			"apellidos": "Díaz López"
		}
	]
}
```

Tendrás que mostrarla en el siguiente template usando swig

```html
<html>
<head>
	<title>Carlos y sus amigos</title>
</head>
<body>
		<h1>Carlos y sus amigos</h1>
		
		<h2>PERSONA</h2>
		<p><b>Nombres: </b> Carlos Eduardo</p>
		<p><b>Apellidos: </b>Plasencia Prado</p>
		
		<h2>AMIGOS</h2>

		<article>	
			<p><b>Nombres: </b>Nestor Amilcar</p>
			<p><b>Apellidos: </b>Plasencia Prado</p>
		</article>


</body>
</html>
``` 


Una vez terminado el reto vamos a subir el archivo a [github](https://github.com/), luego crea un proyecto que te da una dirección parecida a esta `https://github.com/Usuario/Nombredelproyecto`

Si deseas aprender a usar git y github, hay un [curso gratuito](https://devcode.la/cursos/git) en devcode al cual puedes acceder.

Vamos a configurar y crear un repositorio de git para subirlo a github en la consola ubícate en la carpeta que contiene los archivos de tu reto.

Luego vamos a configurar nuestra cuenta de git

Escogemos un usuario

`consola`
```
git config --global user.name "Username"
```

Y un correo electrónico, te recomiendo que sea el mismo con el que creaste tu cuenta de git.

`consola`
```
git config --global user.email user@dominio.com
```

Luego iniciamos un proyecto de git

```
git init
```

Bien ahora vamos a crear un archivo que ignore la carpeta node modules, este archivo lleva por nombre gitignore.

`consola`
```
touch .gitignore
```

En este archivo vamos a copiar lo siguiente.

`.gitignore`
```
node_modules/*
```

Ahora vamos a poner en stage los archivos del reto.

`consola`
```
git add .
```

Hacemos el primer commit.

`consola`
```
git commit -m "first commit"
```

Y relacionamos el repositorio con el proyecto creado en github.

`consola`
```
git remote add origin https://github.com/Usuario/Nombredelproyecto.git
```

Ahora vamos a subir los archivos

`consola`
```
git push -u origin master
```

Comprueba que tu repositorio está correctamente subido y envía el reto.
