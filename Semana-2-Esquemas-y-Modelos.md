# Esquemas y modelos.

## Instalación de mongoose

Mongoose es un módulo que permite conectar la base de datos mongoDB con el servidor de express, para instalarlo ejecutamos el siguiente comando en consola.

`consola`
```
npm install mongoose --save
```

Integramos moongose primero requiriéndolo y luego colocando las configuraciones.

`server.js`
```javascript
// REQUERIMIENTO DE MODULOS
...
var mongoose = require('mongoose');
```

En el archoivo `server.js` vamos a crear una nueva sección para el control y configuracion de las bases de datos, esta sección la llamaremos  `CONFIGURACIONES DB`.

`server.js`
```javascript
// VARIABLES 
...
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

`server.js`
```javascript
// CONFIGURACIONES DB

// Integración de mongoose
mongoose.connect('mongodb://localhost/hackspace', { useMongoClient: true });
mongoose.Promise = global.Promise;
```

El nombre de la base de datos va definido en la función connect, en este ejemplo será 'hackspace'

`especificación`
```
'mongodb://localhost/hackspace'
```

Si estas usando mLab la dirección sera la siguiente.

`especificación`
```
'mongodb://<dbuser>:<dbpassword>@ds<projectnumber1>.mlab.com:<projectnumber2>/hackspace'
```


## Creación de Modelos y Esquemas

Todo en mongoose inicia con un esquema, aquí es donde definimos la forma de la entidad y las propiedades dentro de esta.  

Cada esquema se asigna a una colección en MongoDB y define la forma de los documentos dentro de esa colección. 

Primero creamos una carpeta que contendrá nuestros modelos llamada models, y dentro de esta un archivo llamado speciality.js

`estructura del proyecto`
```
hackspace
└─models
    speciality.js
```

En este archivo vamos a crear el esquema de una especialidad, con las siguientes consideraciones:

1. El título del esquema será specialitySchema (es ingles por consideraciones de buenas prácticas).
2. Tendrá la propiedad de 'nombre' de tipo string y que sea requerido es decir, si esta propiedad no es dada, la instancia no podrá ser creada, tambien poseera la propiedad unique que indica que no puede hacer dos especialidades con el mismo nombre
3. Tendrá la propiedad 'imagen' de tipo string que almacena el nombre del archivo del icono correspondiente.
4. Tendrá la propiedad de 'inscritos' de tipo numérico que almacena la cantidad de personas inscritas en esa especialidad, inicia por default con el valor 0.
5. Tendrá la propiedad de 'created' de tipo fecha que almacena la fecha y la hora en la que la instancia ha sido creada, este valor también es almacenado por default.

`models/speciality.js`
```javascript
'use strict'

// Requerimiento de mongoose
var mongoose = require('mongoose');
var Schema = mongoose.Schema

// Definición del esquema
var specialitySchema = new Schema({
	nombre: {type: String, required: true, unique: true},
	imagen: {type: String },
	inscritos: {type: Number, default: 0},
	created: {type: Date, default: Date.now},
})
```

Cómo información general los tipos de esquemas permitidos son: Number, string, Date, Boolean, Mixed, Buffer, ObjectId, Array.

Para poder utilizar nuestro esquema definido anteriormente, lo que tenemos que hacer es convertirlo a un modelo donde lo podamos trabajar dentro de mongoDB, esto lo logramos con la función mongoose.model(), aquí le especificamos el nombre con el que este modelo será guardado como colección, es este caso 'speciality'.

Y para que este modelo pueda ser utilizado en otros archivos tenemos que exportarlo con module.exports.

`models/speciality.js`
```javascript
...  
// Convertimos a modelo y exportamos
module.exports = mongoose.model('speciality', specialitySchema)
```

## Almacenando información mediante parametros. 

Ahora vamos a crear una instancia de este modelo y así poder crear la base de datos en mongoDB.

En el servidor requerimos al modelo creado luego de la integración de mongoose

`server.js`
```javascript  
// CONFIGURACIONES DB
...
// Requerimiento de modelo speciality
var Speciality = require('./models/speciality'); 
```

En la sección de peticiones agregamos una ruta que nos permitirá pasar los parámetros de nombre y de nombre de la imagen desde la url.

Esta url posee la siguiente sintaxis:

```
/agregar/:nombre/:imagen/
```

`server.js`
```javascript
// PETICIONES
...
// Creacion de una instancia mediante valores en url
server.get('/agregar/:nombre/:imagen/',function(req,res){

}
```

Luego obtendremos estas variables enviadas en la url como parámetros, cuando una variable es colocada en la url se utiliza la sintaxis `req.params` para obtenerlos.

`server.js`
```javascript
// PETICIONES
...
// Creacion de una instancia mediante valores en url
server.get('/agregar/:nombre/:imagen/',function(req,res){
	//Obtencion de parametros de url
	var nombre = req.params.nombre;
	var imagen = req.params.imagen;
}
```

Para crear la instancia y pasarle la información obtenida en la url.

```javascript
// PETICIONES
...
// Creacion de una instancia mediante valores en url
server.get('/agregar/:nombre/:imagen/',function(req,res){
	...
	//Crear una instancia del modelo speciality
	var speciality = new Speciality({ nombre: nombre, imagen: imagen })
}

```

Luego la guardamos con la consideración de que si existe un error lo muestre en consola, y si la instancia ha sido creada se re direcciona automáticamente a la home.

```javascript
// PETICIONES
...
// Creacion de una instancia mediante valores en url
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

La función completa a agregar en la sección peticiones es la siguiente.

`server.js`
```javascript 
// PETICIONES
...
// Creacion de una instancia mediante valores en url
server.get('/agregar/:nombre/:imagen/',function(req,res){
	//Obtencion de parametros de url
	var nombre = req.params.nombre;
	var imagen = req.params.imagen;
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

## Nota: Desde ahora trabajaremos con tres consolas en paralelo.

La primera sera la que corra el servidor de la base de datos, (sino estas usando mLab).

`consola`
```
mongod
```

La segunda sera la consola de mongo (Si estas usando mLab esta consola no sera necesaria, pero todo lo que este especificado como consola mongo, lo podras visualizar en tu dashboard de mLab).

`consola`
```
mongo
```

Y la tercera donde haremos las instalaciones y correremos nuestro servidor local.

`consola`
```
node server
```


Ahora corremos el servidor con `node server`, y en la barra de direcciones del navegador colocamos:

`navegador`
```
http://localhost:8000/agregar/FRONTEND/frontend.png
```

Si todo ha salido normal nos va a dirigir a la página principal y parecerá que nada a cambiando, pero abramos una consola nueva y ejecutemos mongo

## Consulta en MongoDB

`consola`
```
mongo
```

Comprobar que la base de datos ha sido creada en mongo

`consola mongo`
```
show dbs
```

Aqui aparecera la nueva colección con el nombre que le asignamos de 'hackspace', le indicamos que queremos trabajar con ella.  

`consola mongo`
```
use hackspace
```

Para ver las colección ha sido creada ejecutamos show collections

`consola mongo`
```
show collections
```

Aquí vemos que mongodb a pluralizado nuestra colección llamada speciality ha tomado el nombre de specialities.

Para ver el contenido recién añadido de la colección usamos el siguiente comando.

`consola mongo`
```
db.specialities.findOne()
```

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/primerainstancia.PNG">
</p>

Como se observa se ha creado la primera instancia de la colección de spesiality. 

Los valores que le indicamos que colocara por defecto también han sido creados.

Automáticamente mongo crea un '_id' único para esta instancia además de una versión '__v'.
