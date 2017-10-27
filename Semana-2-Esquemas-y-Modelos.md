# Esquemas y modelos.

## Instalación de mongoose

Mongoose es un modulo que permite conectar la base de datos mongoDB con el servidor de express, para instalarlo ejecutamos el siguiente comando en consola.

```
npm install mongoose --save
```

Integramos moongose primero requiriendolo y luego colocando las configuraciones.

`server.js`
``` javascript
// REQUERIMIENTO DE MODULOS
...
var mongoose = require('mongoose');

//CONFIGURACIONES
...
// Integración de mongoose
mongoose.connect('mongodb://localhost/hackspace', { useMongoClient: true });
mongoose.Promise = global.Promise;
```

El nombre de la base de datos va definido en la funcion connect, en este ejemplo sera 'hackspace'

```
'mongodb://localhost/hackspace'
```

## Creacióm de Modelos y Esquemas

Todo en mongoose inicia con un esquema, aquí es donde definimos la forma de la entidad y las propiedades dentro de esta.  

Cada esquema se asigna a una colección en MongoDB y define la forma de los documentos dentro de esa colección. 

Primero creamos una carpeta que contendra nuestros modelos llamada models, y dentro de esta un archivo llamado speciality.js

```
hackspace
└─models
    speciality.js
```

En este archivo vamos a crear el esquema de una especialidad, con las siguientes consideraciones:

1. El titulo del esquema sera specialitySchema ( es ingles por consideraciones de buenas practicas).
2. Tendra la propiedad de 'nombre' de tipo string y que sea requerido es decir si esta propiedad no es dada, la instancia no podra ser creada.
3. Tendra la propiedad 'imagen' de tipo string que almacena el nombre del archivo del icono correspondiente.
4. Tendra la propiedad de 'inscritos' de tipo numerico que almacena la cantidad de personas inscritas en esa especialidad, inicia por default con el valor 0.
5. Tendra la propiedad de 'created' de tipo fecha que almacena la fecha y la hora en la que la instancia a sido creada, este valor tambien es almacenado por default.

`models/speciality.js`
```javascript
'use strict'

//Requerimiento de mongoose
var mongoose = require('mongoose');
var Schema = mongoose.Schema

//Definicion del esquema
var specialitySchema = new Schema({
	nombre: {type: String, required: true},
	imagen: {type: String },
	inscritos: {type: Number, default: 0},
	created: {type: Date, default: Date.now},
})
```

Cómo información general los tipos de esquemas permitidos son: Number, string, Date, Boolean, Mixed, Buffer, ObjectId, Array.

Para poder utilizar nuestro esquema definido anteriormente, lo que tenemos que hacer es convertirlo a un modelo donde lo podamos trabajar dentro de mongoDB, esto lo logramos con la función mongoose.model(), aqui le especificamos el nombre con el que este modelo sera guardado como collecion, es este caso 'speciality'.

Y para que este modelo pueda ser utilizado en otros archivos tenemos que exportarlo con module.exports.

`models/speciality.js`
```javascript   
// Convertimos a modelo y exportamos
module.exports = mongoose.model('speciality', specialitySchema)
```

Ahora vamos a crear una instancia de este modelo y asi poder crear la base de datos en mongoDB.

En el servidor requerimos al modelo creado luego de la integración de mongoose

`server.js`
```javascript  
...
//Requerimiento de modelo speciality
var Speciality = require('./models/speciality'); 
```

En la sección de peticiones agregamos un ruta que nos permitira pasar los parametros de nombre y de el nombre de la imagen desde la url.

Esta url posee la siguiente sintaxis:

```javascript
/agregar/:nombre/:imagen/
```

Luego obtendremos estas variables enviadas en la url como parametros.

```javascript
var nombre = req.params.nombre;
var imagen = req.params.imagen;
```

Para crear la instancia y pasarle la informacion obtenida en la url.

```javascript
var speciality = new Speciality({ nombre: nombre, imagen: imagen })
```

Luego la guardamos con la consideración de que si existe un error lo muestre en consola, y si la instancia a sido creada redireccione automaticamente a la home.

```javascript
speciality.save(function(err) {
	if (err) {
		console.log(err);
	} else {
		res.redirect('/');
	}
}); 
```

La funcion completa a agregar en la seccion peticiones es la siguiente.

`server.js`
```javascript 
// PETICIONES
// Creacion de una instancia mediante valores en url
server.get('/agregar/:nombre/:imagen/',function(req,res){
	var nombre = req.params.nombre;
	var imagen = req.params.imagen;
	var speciality = new Speciality({ nombre: nombre, imagen: imagen })
	speciality.save(function(err) {
		if (err) {
			console.log(err);
		} else {
			res.redirect('/');
		}
	});
});
```

Ahora corremos el servidor y en la barra de direcciones del navegador colocamos:

```
http://localhost:8000/agregar/FRONTEND/frontend.png
```

Si todo ha salido normal nos va a dirigir a la pagina principal y parecera que nada a cambiando.

Pero abramos una consola nueva y ejecutemos mongo

```
mongo
```

Comprobar que la base de datos ha sido creada en mongo

```
show dbs
```

Aqui aparecera la nueva colección con el nombre que le asignamos de 'hackspace', le indicamos que queremos trabajar con ella.  

```
use hackspace
```

Para ver las coleccion ha sido creada ejecutamos show collections

```
show collections
```

Aqui vemos que mongodb a pluralizado nuestra collecion llamada speciality ha tomado el nombre de specialities.

Para ver el contenido recien añadido de la colleccion usamos el siguiente comando.

```
db.specialities.findOne()
```

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/primerainstancia.PNG">
</p>