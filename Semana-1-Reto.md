# Reto semana 1

## Carlos y sus amigos

Para este reto vamos utilizar todo lo aprendido en la semana 1, desde la creación de un servidor hasta el servicio de información a un template.

La información a mostrar es la siguiente ( Utiliza tu nombre y el de tus amigos  ): 

```javascript
// VARIABLES

var titulo = "Carlos y sus amigos"

var persona = {
	nombres: "Carlos Eduardo",
	apellidos: "Plasencia Prado",
	edad: "23",
}

var amigos = [
	{
		nombres: "Nestor Amilcar",
		apellidos: "Plasencia Prado",
		edad: "26",
	},
	{
		nombres: "Brian Gustavo",
		apellidos: "Britto Juro",
		edad: "27",
	},
	{
		nombres: "Luis José Antonio",
		apellidos: "Díaz López",
		edad: "23",
	},
]
```

Como veras ahora vamos a servir tres variables, si tienes duda de como pasar mas de una variable, la sintaxis correcta es la siguiente:

```javascript
res.render('template.html',{titulo:titulo,persona:persona,amigos:amigos}); 
```

Como ya sabes la primera palabra titulo representa a cómo va a ser reconocida la información dentro del template y la segunda al nombre que le dimos a la información dentro de `server.js`, en el ejemplo anterior hemos utilizado la misma palabra.

Tendrás que mostrarla en el siguiente template usando swig

```html
<html>
<head>
	<title>	Carlos y sus amigos </title>
</head>
<body>
		<h1>Carlos y sus amigos</h1>
		
		<h2>PERSONA</h2>
		<p><b>Nombres: </b> Carlos Eduardo</p>
		<p><b>Apellidos: </b>Plasencia Prado</p>
		<p><b>Edad: </b>23</p>

		<h2>AMIGOS</h2>

		<article>	
			<p><b>Nombres: </b> Nestor Amilcar</p>
			<p><b>Apellidos: </b>Plasencia Prado</p>
			<p><b>Edad: </b>26</p>
		</article>

</body>
</html>
```

Si deseas aprender a usar git y github, hay un [curso gratuito](https://devcode.la/cursos/git) en devcode al cual puedes acceder.

Una vez terminado el reto vamos a subir el archivo a [github](https://github.com/), luego crea un proyecto que te dar una dirección parecida a esta `https://github.com/Usuario/Nombredelproyecto`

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
