# Reto semana 3

## Carlos y sus amigos - Segunda Parte

Para este reto vamos utilizar todo lo aprendido en la semana 3, Ahora toda la información de ti y tus amigos tienen que ser servidas en un api.

La estructura del registro de ti y tus amigos tiene la siguiente forma.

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

La primera tarea es crear una petición que te trabaje con la información únicamente de Carlos, sin sus amigos.

`postman`
```
http://localhost:8000/api/carlos/
```

```
{
	"nombres": "Carlos Eduardo",
	"apellidos": "Plasencia Prado",
}
```

Las operaciones que crearas son `GET` para obtener la información  `PUT` para modificarla

La segunda tarea es crear una petición para los amigos de Carlos

`postman`
```
http://localhost:8000/api/amigos/
```

```
[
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
```

En esta petición solo crearas la `GET` para traer la información Y `POST` para agregar nuevos amigos. 

La última tarea es crear una petición para un amigo en particular de Carlos. 


`postman`
```
http://localhost:8000/api/amigos/Nestor Plasencia
```


```
{
	"nombres": "Nestor Amilcar",
	"apellidos": "Plasencia Prado"
}
```

En esta petición las operaciones que crearas son `GET` para obtener el amigo `PUT` para modificarlo y `DELETE` para eliminarlo.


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
