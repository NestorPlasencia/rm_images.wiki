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
	<title>	Carlos y sus amigos </title>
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

		<article>	
			<p><b>Nombres: </b>Brian Gustavo</p>
			<p><b>Apellidos: </b>Britto Juro</p>
		</article>	

		<article>	
			<p><b>Nombres: </b>Luis José Antonio</p>
			<p><b>Apellidos: </b>Díaz López</p>
		</article>		

</body>
</html>
``` 
