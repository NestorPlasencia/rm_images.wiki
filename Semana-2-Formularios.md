# Formularios

## ¿Que es un formulario?

Un formulario web dentro de una página web permite al usuario introducir datos los cuales son enviados a un servidor para ser procesados. Los formularios web se parecen a los formularios de papel usando casillas de selección, botones de opción, o campos de texto.

Además de servir como plantillas para nueva información, los formularios web también pueden ser usados para consultar y mostrar información existente.

## Preparando el template del formulario

Si das click en el link al formulario nos dará error, porque aún no le hemos asignado una ruta.

Agregamos el siguiente código en las peticiones, enviándole también el listado de especialidades.

`server.js`
```javascript
// PETICIONES
...
// Petición get del formulario
server.get('/formulario/',function(req,res){
	Speciality.find()
	.then( function(especialidades) {
		res.render('formulario.html', {  categorias:especialidades  });
	})
});
```

Recuerda actualizar las rutas estáticas en la vista de formulario eliminando la palabra public

`views/formulario.html`
```html
<link rel="stylesheet" href="../public/css/bootstrap.min.css" >
<link rel="stylesheet" href="../public/css/main.css" >
<script src="../public/js/jquery-3.1.1.slim.min.js" ></script>
<script src="../public/js/tether.min.js" ></script>
<script src="../public/js/bootstrap.min.js"></script>
```

Por

`views/formulario.html`
```html
<link rel="stylesheet" href="/css/bootstrap.min.css" >
<link rel="stylesheet" href="/css/main.css" >
<script src="/js/jquery-3.1.1.slim.min.js" ></script>
<script src="/js/tether.min.js" ></script>
<script src="/js/bootstrap.min.js"></script>
```

Y ambos archivos cambiaremos la dirección de referencia en el panel de navegación superior por el de las rutas asignadas en el archivo server.js

`views/especialidades.html` y `views/formulario.html`
```html
<a class="nav-link" href="./especialidades.html">Especialidades</a> 
<a class="nav-link" href="./formulario.html">Formulario</a>
```

Por 
`views/especialidades.html` y `views/formulario.html`
```html
<a class="nav-link" href="/">Especialidades</a>
<a class="nav-link" href="/formulario/">Formulario</a>
```

Detenemos y volvemos a correr el servidor y ahora si funciona correctamente el direccionamiento.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/formulario.PNG">
</p>

## Añadiendo opciones a la etoiqueta select

Pero al dar click en el select no nos da la elección de una especialidad, vamos a modificar el template.

En la sección de option vamos a introducirlo dentro de un bucle for que hará un recorrido por las 5 categorías, además guardamos el id de la categoría en el atributo value del elemento option. 

`views/formulario.html`
```html
{% for categoria in categorias %}
	<option value={{categoria.id}}>{{categoria.nombre}}</option>
{% endfor %}
```

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/opciones.PNG">
</p>

## Modelo de usuario.

El formulario que tenemos es para registrar usuarios; su nombre, email y una de las especialidades que hemos creado.

Para esto vamos a crear su propio esquema y modelo. En la carpeta models agregamos el archivo user.js

`estructura del proyecto`
```
hackspace
└─models
    speciality.js
    user.js
```

Este modelo llevara el nombre de user, y a diferencia del modelo speciality es el tipo de la propiedad especialidad, que almacenara el id de una de las especialidades creadas anteriormente.

Además para evitar que se repita un usuario hacemos que el correo sea único con la propiedad unique en la propiedad email.

`models/user.js`
```javascript
'use strict'

//Requerimiento de mongoose
var mongoose = require('mongoose');
var Schema = mongoose.Schema

//Definición del esquema
var userSchema = new Schema({
	nombres: {type: String, required: true},
	email: {type: String, required: true, unique:true },
	especialidad: {type: Schema.Types.ObjectId, ref: 'speciality'},
	created: {type: Date, default: Date.now},
})

// Convertimos a modelo y exportamos
module.exports = mongoose.model('user', userSchema)
```

Ahora vamos a modificar el esquema anterior para que las especialidades puedan almacenar cada uno de sus suscriptores.

Agregamos la propiedad users la cual contendrá un array, la información que vamos a almacenar de los usuarios, son sus nombres y el id que le genera automáticamente mongoDB.

`models/speciality.js`
```javascript
...
//Definicion del esquema
var specialitySchema = new Schema({
	nombre: {type: String, required: true, unique:true},
	imagen: {type: String },
	inscritos: {type: Number, default: 0},
	created: {type: Date, default: Date.now},
	users:[
		{
			nombres: {type: String },
			ref: {type: Schema.Types.ObjectId, ref: 'user'},
		}
	]
})
``` 

En el servidor vamos a requerir el nuevo modelo creado.

`server.js`
```javascript
// CONFIGURACIONES DB
...
//Requerimiento de modelo user
var User = require('./models/user');
```

## Integracion de body-parser

Body-parser es un módulo que codifica la información proveniente del cliente. Para instalarlo ejecutamos el siguiente comando en consola.

`consola`
```
npm install body-parser --save
```

Para integrarlo lo requerimos y configuramos.

`server.js`
```javascript
// REQUERIMIENTO DE MODULOS
...
var bodyParser = require('body-parser');

//CONFIGURACIONES
...
// Integración de body parser
server.use(bodyParser.urlencoded({ extended: false }));
server.use(bodyParser.json());
```

## Almacenamiento mediante POST

Cuando llenemos el formulario y presionemos el botón enviar se hará un petición del tipo post la cual enviara la información llenada al servidor.

Agreguemos la siguiente petición en la sección de peticiones del servidor.

`server.js`
```javascript
// PETICIONES
...
// Peticion post del formulario
server.post('/formulario/',function(req,res){
	console.log(req.body);
});
```

Reiniciamos el servidor, vamos a la sección del formulario lo llenamos y presionamos enviar.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/formuariofill.PNG">
</p>

El navegador se quedara pensando, pero vamos a ver qué sucede en la consola del servidor.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/dataconsola.PNG">
</p>

La información está llegando, pero como apreciaras en especialidad nos llega el ID de la especialidad y no el nombre.

Ahora vamos a organizar esta información y guardarla en la colección creada llamada users.

Primero almacenamos los valores en variables.

```javascript
var nombres = req.body.nombres;
var email = req.body.email;
var especialidad_id = req.body.especialidad;
```	

Creamos una nueva instancia de users.	

```javascript
var user = new User({ nombres: nombres, email: email, especialidad: especialidad_id });
```	

Guardamos la información y si no hay error redirigimos a la home.

```javascript
user.save(function(err) {
	if( err ){
		console.log(err);
	} else {
		res.redirect('/');
	}
})
```

Pero recuerda que también tenemos que guardar este usuario en la especialidad y además aumentar el número de inscritos.

Así que primero vamos a hacer una consulta a la colección de especialidades y buscamos el id que hemos elegido.

```javascript
Speciality.findOne({_id: especialidad_id })
```

Luego de encontrar esta especialidad agregamos a su propiedad users, los nombres y el id del usuario que acabamos de crear 

```javascript
.then( function(especialidad) {
	especialidad.users.push({ nombres: user.nombres, ref:user._id });
})
```

Aumentamos en 1 el número de inscritos.

```javascript
.then( function(especialidad) {
	especialidad.users.push({ nombres: user.nombres, ref:user._id });
	especialidad.inscritos++;
})
```

Y guardamos la actualización, sino hay error recién podremos redirigir al home.

```javascript
.then( function(especialidad) {
	especialidad.users.push({ nombres: user.nombres, ref:user._id });
	especialidad.inscritos++;
	especialidad.save(function(err) {
		if( err ){
			console.log(err);
		} else {
			res.redirect('/');
		}
	})
})
```

Reorganizando todo el código explicado anteriormente a continuación se muestra la petición completa que tienes que agregar en el servidor.

`server.js`
```javascript
// PETICIONES
...
// Petición post del formulario
server.post('/formulario/',function(req,res){
	var nombres = req.body.nombres;
	var email = req.body.email;
	var especialidad_id = req.body.especialidad;
	var user = new User({ nombres: nombres, email: email, especialidad: especialidad_id });
	user.save(function(err) {
		if( err ){
			console.log(err);
		} else {
			Speciality.findOne({_id: especialidad_id })
			.then( function(especialidad) {
				especialidad.users.push({ nombres: user.nombres, ref:user._id });
				especialidad.inscritos++;
				especialidad.save(function(err) {
					if( err ){
						console.log(err);
					} else {
						res.redirect('/');
					}
				})
			})
		}
	})
});
```

Reiniciamos el servidor, vamos a la sección del formulario lo llenamos y presionamos enviar.

Para comprobar que la información ha sido guardada vamos a hacer la consulta en la consola de mongo.

`consola mongo`
```
db.users.find().pretty()
```

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/datauser.PNG">
</p>

El nuevo usuario ha sido registrado, pero tenemos que estar seguros que ha sido listado en la especialidad. Ejecutamos una consulta en la consola de mongo.
`consola mongo`
```
db.specialities.find().pretty()
```

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/dataspeciality.PNG">
</p>

El usuario ha sido listado en la categoría elegida y el número de inscritos se ha incrementado.

Finalmente para visualizar los nombres de los inscritos en cada categoría cambiamos el template especialidades con un bucle for.

`views/especialidades.html`
```html
<ul class="list-group list-group-flush">
	{% for user in categoria.users %}
		<li class="list-group-item">{{user.nombres}}</li>
	{% endfor %}
</ul>
```

Reiniciamos el servidor y al actualizar observamos que ahora aparece el usuario en la categoría indicada.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/userfirst.PNG">
</p>

Llenemos nuevamente el formulario.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/formulariofillcarlos.PNG">
</p>

Al presionar enviar automáticamente aparece en el listado.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/usersecond.PNG">
</p>

Para apreciar el número de inscritos agreguemos esta información en el template

`views/especialidades.html`
```html
<ul class="list-group list-group-flush">
	<li class="list-group-item">Inscritos: {{categoria.inscritos}}</li>
	{% for user in categoria.users %}
		<li class="list-group-item">{{user.nombres}}</li>
	{% endfor %}
</ul>
```

Completamos la lista con todos los instructores de hackspace y el resultado final será el siguiente.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/todosfront.PNG">
</p>

 
