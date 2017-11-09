# Almacenamiento y Consulta

## Consulta a una colección

Continuando con el ejemplo anterior ahora queremos mostrar en el template de especialidades ya no la información de una variable, sino la información que ahora estamos almacenado en nuestra base de datos.

Primero eliminamos la sección de variables, es decir el objeto creado en la primera semana.

`server.js`
``` javascript
// REQUERIMIENTO DE MODULOS
...
// CONFIGURACIONES
...
// CONFIGURACIONES DB
...
// PETICIONES
...
// INICIAR SERVIDOR
...
```

En la petición de la home ('/'), hacemos la consulta a la colección Speciality.

```
Speciality.find()
```

Luego que la información ha sido obtenida, le damos el nombre de especialidades y servimos la información con res.render

`server.js`
```javascript
// PETICIONES

// Cuando exista una petición en el servidor  
server.get('/',function(req,res){
	// Consulta al modelo Speciality en la base de datos.
	Speciality.find()
	.then( function(especialidades) {
		res.render('especialidades.html', {  categorias:especialidades  });
	})
});
```

La funcion `.then` es conocida como promesa, es decir que el codigo interno a esta no se ejecutara hasta que haya obtenido toda la información de la base de datos.

Detenemos y volvemos a correr el servidor con `node server` y actualizamos el navegador.

Ahora solo podremos visualizar el elemento que agregamos inicialmente.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/frontdb.PNG">
</p>

Hagamos otra instancia, esta vez con la especialidad de backend. Ejecutamos la siguiente dirección en el navegador.

`navegador`
```
http://localhost:8000/agregar/BACKEND/backend.png
```

Si todo sale correcto nos dirigirá a la home pero esta vez con dos especialidades. 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/frontybackdb.PNG">
</p>

Creamos una tercera especialidad.

`navegador`
```
http://localhost:8000/agregar/ELECTRONICA/electronica.png
```


## Almacenando información mediante consultas.

En la sección de peticiones agregamos una ruta que nos permitirá pasar los parámetros de nombre y de nombre de la imagen desde una consulta en la url.

Esta url posee la siguiente sintaxis:

```
/query/?nombre=Nombre&imagen=imagen
```

`server.js`
```javascript
// PETICIONES
...
// Creacion de una instancia mediante consulta en url
server.get('/query/',function(req,res){

}
```

Luego obtendremos estas variables enviadas en la url como consultas, cuando una variable es colocada en la url como consulta, se utiliza la sintaxis `req.query` para obtenerla.

`server.js`
```javascript
// PETICIONES
...
// Creacion de una instancia mediante consulta en url
server.get('/query/',function(req,res){
	//Obtencion de consultas de la url
	var nombre = req.query.nombre;
	var imagen = req.query.imagen;
}
```

Luego la guardamos utilizamos el mismo código de la consulta anterior.

```javascript
// PETICIONES
...
// Creación de una instancia mediante consulta en url
server.get('/agregar/:nombre/:imagen/',function(req,res){
	...
	//Guardar instancia del modelo
	speciality.save(function(err) {
		if (err) {
			console.log(err);
		} else {
			// Redireccion a home
			res.redirect('/');
		}
	}); 
}

```
`server.js`

La petición quedaría de la siguiente forma

`server.js`
```javascript
// PETICIONES
...
// Creación de una instancia mediante consulta en url
server.get('/query/',function(req,res){
	//Obtencion de consultas de la url
	var nombre = req.query.nombre;
	var imagen = req.query.imagen;
	// Creacion de una instancia mediante valores en url
	var speciality = new Speciality({ nombre: nombre, imagen: imagen })
	//Guardar instancia del modelo
	speciality.save(function(err) {
		if (err) {
			console.log(err);
		} else {
			// Redireccion a home
			res.redirect('/');
		}
	});	
});
```

Detenemos y volvemos a correr el servidor con `node server`.

Colocamos las siguientes peticiones en el navegador

`navegador`
```
http://localhost:8000/query/?nombre=ANDORID&imagen=android.png
```

`navegador`
```
http://localhost:8000/query/?nombre=ALGORITMOS&imagen=algoritmos.png
```

Ahora ya podemos visualizar nuestras 5 categorías.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/todosdb.PNG">
</p>

## Consulta en MongoDB

En la consola de mongoDB asegúrate de estar usando la base de datos hackspace.

`consola mongo`
```
use hackspace
```

Si seguimos usando el comando `findOne` solo traerá uno, por ello utilizaremos el comando `find()` para obtener todos y el comando `pretty()` para una mejor visualización.

`consola mongo`
```
db.specialities.find().pretty()
```

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/todosdbconsola.PNG">
</p>

Genial ahora tenemos una colección completa en mongoDB y la estamos mostrando en un template.

Recuerdas aquel grafico del servidor con base de datos, vamos a repasarlo para entender todo lo que hemos avanzado.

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


