# Reto semana 1

## Carlos y sus amigos

Para este reto vamos utilizar todo lo aprendido en la semana 1, desde la creación de un servidor hasta el servicio de información a un template.

La información a mostrar es la siguiente ( Utiliza tu nombre y el de tus amigos  ): 

```javascript
titulo = "Carlos y sus amigos"

persona = {
	nombres: "Carlos Eduardo",
	apellidos: "Plasencia Prado",
	edad: "23",
	...
}

amigos = [
	{
		nombres: "Nestor Amilcar",
		apellidos: "Plasencia Prado",
		edad: "26",
		...
	},
	{
		nombres: "Brian Gustavo",
		apellidos: "Britto Juro",
		edad: "23",
		...
	},
	{
		nombres: "Luis José Antonio",
		apellidos: "Díaz López",
		edad: "23",
		...
	},
	...
]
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
		<p><b>Edad: </b>23</p>

		<h2>AMIGOS</h2>

		<article>	
			<p><b>Nombres: </b> Nestor Amilcar</p>
			<p><b>Apellidos: </b>Plasencia Prado</p>
			<p><b>Edad: </b>26</p>
		</article>

		<article>	
			<p><b>Nombres: </b> Brian Gustavo</p>
			<p><b>Apellidos: </b>Britto Juro</p>
			<p><b>Edad: </b>23</p>
		</article>	

		<article>	
			<p><b>Nombres: </b> Luis José Antonio</p>
			<p><b>Apellidos: </b>Díaz López</p>
			<p><b>Edad: </b>23</p>
		</article>		

</body>
</html>
```
