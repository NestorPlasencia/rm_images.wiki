# Formularios

## ¿Que es un formulario?

Un formulario web dentro de una página web permite al usuario introducir datos los cuales son enviados a un servidor para ser procesados. Los formularios web se parecen a los formularios de papel usando casillas de selección, botones de opción, o campos de texto.

Además de servir como plantillas para nueva información, los formularios web también pueden ser usados para consultar y mostrar información existente.

## Preparando el template del formulario

Si das click en el link al formulario nos dará error, porque aún no le hemos asignado una ruta.

### Nota: El archivo fomulario ha sido actualizado puedes descargarlo [aqui](https://github.com/NestorPlasencia/templatehackspace/blob/master/views/formulario.html)

Agregamos el siguiente código en las peticiones, haciendo la consulta a la base de datos y luego enviándole también el listado de especialidades.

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

Detenemos y volvemos a correr el servidor con `node server` y ahora si funciona correctamente el direccionamiento.

<p align="center">
  <img src="https://lh5.googleusercontent.com/fyL4M-PwJ3vIsnFw-tdbJwIxGOtZMrnTA_FUGKZLKPcnGzx1O3T8LOtQEVtk34Yp4exiNWEd826cO_AjxadRVt9xjQBpcYCgQ_mX_zqGw5e6A09hd0eInogcJiAALP3BjZKmDfiq">
</p>

## Añadiendo opciones a la etiqueta select

Pero al dar click en el select no nos da la elección de una especialidad, vamos a modificar el template.

En la sección de option vamos a introducirlo dentro de un bucle for que hará un recorrido por las 5 categorías, además guardamos el id de la categoría en el atributo value del elemento option. 

`views/formulario.html`
```html
{% for categoria in categorias %}
	<option value={{categoria.nombre}}>{{categoria.nombre}}</option>
{% endfor %}
```

<p align="center">
  <img src="https://lh6.googleusercontent.com/-UH8x-02D0IM6gqr5z9bkrhkOnG26GCDP4w5CrVjqu708dWpC0UAPMuN2xjnoWiQ_EFmGKkkdg-faBBjPIZn8nZWavDMiwD7zbiJ-g4LFCA14E8cekRwjte6d5p9nXep5LEH-cGY">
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

Este modelo llevará el nombre de user, tendrá como propiedades los nombres requeridos,  email requerido y único, una especialidad, que almacena el nombre único de una de las especialidades creadas anteriormente. Añadiremos un username único y requerido, y una contraseña también requerida.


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
	especialidad: {type: String, required: true },
	username: {type: String, required: true, unique:true},
	password: {type: String, required: true},
	created: {type: Date, default: Date.now},
})

// Convertimos a modelo y exportamos
module.exports = mongoose.model('user', userSchema)
```

Ahora vamos a modificar el esquema anterior para que las especialidades puedan almacenar cada uno de sus suscriptores.

Agregamos la propiedad users la cual contendrá un array, la información que vamos a almacenar de los usuarios que se añadan a esta entidad, tanto los nombres como sus usernames y id, son sus nombres y el id que le genera automáticamente mongoDB.

`models/speciality.js`
```javascript
...
//Definicion del esquema
var specialitySchema = new Schema({
	nombre: {type: String, required: true, unique: true},
	imagen: {type: String },
	inscritos: {type: Number, default: 0},
	created: {type: Date, default: Date.now},
	users:[
		{
			nombres: {type: String },
			username: {type: String},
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

Cuando llenemos el formulario y presionemos el botón enviar se hará un petición del tipo post la cual enviará la información llenada al servidor.

Agreguemos la siguiente petición en la sección de peticiones del servidor, ahora la información enviada desde el formulario la capturamos con la sintaxis de `req.body`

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
  <img src="https://lh6.googleusercontent.com/vjbVOjOvjdIGUegCwQjlKJ43nRJV3lUB3KxDjPkT2N34NnbA73rCKEm8hJapdfZr1aVk5k3fZBdn1sEUY0YaJlci6IcP-WTDG7iIYcrj-brJPNk2lu6AcCtIf1k8YqTQJydk7QjZ">
</p>

El navegador se quedará pensando, pero vamos a ver qué sucede en la consola del servidor.


<p align="center">
  <img src="https://lh5.googleusercontent.com/INvkkc9Tgx5mmKYxQM5VmkZeT68kG4fzV0cdRgExw5dOz5vhqKM80KucW1RPQpjjZrMgAJonmjqKndAJQovfOzGRBwW9lUWVvUuU8wpNis96_4GfeM_6KhiHewf_opYhks5ePVbs">
</p>

Ahora vamos a organizar esta información y guardarla en la colección creada llamada users.

Primero almacenamos los valores en variables.

```javascript
// PETICIONES
...
// Peticion post del formulario
server.post('/formulario/',function(req,res){
	// Regitro de informacion del formulario
	var nombres = req.body.nombres;
	var email = req.body.email;
	var especialidad = req.body.especialidad;
	var username= req.body.username;
	var password=req.body.password;
});
```	

Creamos una nueva instancia de users.	

```javascript
// PETICIONES
...
// Peticion post del formulario
server.post('/formulario/',function(req,res){
	...
	// Creacion de una nueva instancia del modelo user
	var user = new User({ 
		nombres: nombres, 
		email: email, 
		especialidad: especialidad,
		username: username,
		password: password
	});
```	

Guardamos la información y si no hay error dirigimos a la home.

```javascript
// PETICIONES
...
// Peticion post del formulario
server.post('/formulario/',function(req,res){
	...
	// Guardar el usuario creado
	user.save()
	})
});	
```

Pero recuerda que también tenemos que guardar este usuario en la especialidad y además aumentar el número de inscritos.

Primero nos aseguramos que no exista ningun error y luego vamos a hacer una consulta a la colección de especialidades y buscamos el nombre de la especialidad que hemos elegido, dentro de la informacion brindada se encuentra el id del usuario, por ello es que esta busqueda se realiza luego de que el usuario ha sido creado.


```javascript
// PETICIONES
...
// Peticion post del formulario
server.post('/formulario/',function(req,res){
	...
	// Guardar el usuario creado
	user.save(function(err){
		// Aseguramiento de no errores
		if( err ){
			console.log(err);
		} else {
			// Busqueda de la especialidad elegida
			Speciality.findOne({nombre: especialidad})
		}		
	})
});	
```

Luego de encontrar esta especialidad agregamos a su propiedad users, los nombres, el username y el id del usuario que acabamos de crear. 

```javascript
// PETICIONES
...
// Peticion post del formulario
server.post('/formulario/',function(req,res){
	...
	// Guardar el usuario creado
	user.save(function(err){
		// Aseguramiento de no errores
		if( err ){
			console.log(err);
		} else {
			// Busqueda de la especialidad elegida
			Speciality.findOne({nombre: especialidad})
			.then( function(especialidad) {
				// Registro de nuevo usuario a su especialidad
				especialidad.users.push({ 
					nombres: user.nombres, 
					username:user.username, 
					ref:user._id 
				});
			})
		}		
	})
});	
```


Aumentamos en 1 el número de inscritos.


```javascript
// PETICIONES
...
// Peticion post del formulario
server.post('/formulario/',function(req,res){
	...
	// Guardar el usuario creado
	user.save(function(err){
		// Aseguramiento de no errores
		if( err ){
			console.log(err);
		} else {
			// Busqueda de la especialidad elegida
			Speciality.findOne({nombre: especialidad})
			.then( function(especialidad) {
				...
				// Aumento del numero de inscritos a la especialidad
				especialidad.inscritos++;
			})
		}		
	})
});	
```


Ahora guardamos la actualización, si no hay error recién podremos redirigir al home.

```javascript
// Peticion post del formulario
server.post('/formulario/',function(req,res){
	...
	// Guardar el usuario creado
	user.save(function(err){
		// Aseguramiento de no errores
		if( err ){
			console.log(err);
		} else {
			// Busqueda de la especialidad elegida
			Speciality.findOne({nombre: especialidad})
			.then( function(especialidad) {
				...
				// Guardar los cambios hechos en la especialidad
				especialidad.save(function(err) {
					// Aseguramiento de no errores
					if( err ){
						console.log(err);
					} else {
						// Redireccion a home
						res.redirect('/');
					}
				})
			})
		}		
	})
});	
```

Reorganizando todo el código explicado anteriormente a continuación se muestra la petición completa que tienes que agregar en el servidor.

`server.js`
```javascript
// PETICIONES
...
// Petición post del formulario
server.post('/formulario/',function(req,res){
	// Regitro de informacion del formulario
	var nombres = req.body.nombres;
	var email = req.body.email;
	var especialidad = req.body.especialidad;
	var username = req.body.username;
	var password = req.body.password;
	// Creacion de una nueva instancia del modelo user
	var user = new User({ 
		nombres: nombres, 
		email: email, 
		especialidad: especialidad,
		username: username,
		password: password,
	});
	// Guardar el usuario creado
	user.save(function(err) {
		// Aseguramiento de no errores
		if( err ){
			console.log(err);
		} else {
			// Busqueda de la especialidad elegida
			Speciality.findOne({nombre: especialidad })
			.then( function(especialidad) {
				// Registro de nuevo usuario a su especialidad
				especialidad.users.push({ 
					nombres: user.nombres, 
					username:user.username, 
					ref:user._id 
				});
				// Aumento del numero de inscritos a la especialidad
				especialidad.inscritos++;
				// Guardar los cambios hechos en la especialidad
				especialidad.save(function(err) {
					// Aseguramiento de no errores
					if( err ){
						console.log(err);
					} else {
						// Redireccion a home
						res.redirect('/');
					}
				})
			})
		}
	})
});
```

##  Almacenamiento de usuarios mediante formulario

Reiniciamos el servidor, vamos a la sección del formulario lo llenamos y presionamos enviar.

<p align="center">
  <img src="https://lh6.googleusercontent.com/vjbVOjOvjdIGUegCwQjlKJ43nRJV3lUB3KxDjPkT2N34NnbA73rCKEm8hJapdfZr1aVk5k3fZBdn1sEUY0YaJlci6IcP-WTDG7iIYcrj-brJPNk2lu6AcCtIf1k8YqTQJydk7QjZ">
</p>

Para comprobar que la información ha sido guardada vamos a hacer la consulta en la consola de mongo.

`consola mongo`
```
db.users.find().pretty()
```


<p align="center">
  <img src="https://lh6.googleusercontent.com/lsWPUxZs6LNB8WYHyeJ82hYdOJeJXaqZsyFZNQp60xYgzGbHUqjo7bjRzd-85gI52X0VW7HntNRliB-h6ku2n7ShRH55DNra_O_TgqxKInu3Vl61ocp8ucs2RmO9B6Alp_yq1f46">
</p>

El nuevo usuario ha sido registrado, pero tenemos que estar seguros que ha sido listado en la especialidad. Ejecutamos una consulta en la consola de mongo.

`consola mongo`
```
db.specialities.find().pretty()
```

<p align="center">
  <img src="https://lh3.googleusercontent.com/BOfmnsFlQcEs7JmdrCRAMOz6X472KcPG3_Q2HEYyIIovXNKSjdxyH-wHUOAR2of1kthk8lghf_i43EpCN5VKBuBKrotRBIT0KwqS1_r5Gk8U_GONaLE4fqFoH1Rg32ZoD4GnTlZ3">
</p>

El usuario ha sido listado en la categoría elegida y el número de inscritos se ha incrementado.

Finalmente para visualizar los nombres de los inscritos en cada categoría cambiamos el template especialidades con un bucle for. Y para apreciar el número de inscritos agreguemos esta información en el template


`views/especialidades.html`
```html
<ul class="list-group list-group-flush">
<li class="list-group-item">Inscritos: {{categoria.inscritos}}</li>
	{% for user in categoria.users %}
		<li class="list-group-item">{{user.nombres}}</li>
	{% endfor %}
</ul>
```

Reiniciamos el servidor y al actualizar observamos que ahora aparece el usuario en la categoría indicada.


<p align="center">
  <img src="https://lh4.googleusercontent.com/rA6vtD3MfsuQUxVaHk_Cyl4b0i7lrKZwhtui0akN221yRD_OEZjJ6OYmFgzLPIxsepblk_2HaHHvlQ8-8EI2oK1mU9nJZM5XhpMtANinZR0TSBkhs503XM6u9LTWbeb0PlvfWzCJ">
</p>

Llenemos nuevamente el formulario.


<p align="center">
  <img src="hhttps://lh5.googleusercontent.com/cimFIp15uEOfwbtbbq0VYMO0EiEJsdEFm-oI4-jEobjr2eKSuXKxYFEjTGefvH4Ko17xIt10K1jBDOkRH_LZgqKuthO6YprTLnNlF1dSXBvFayyZZWYS8o-sOkevZJHHPEYB8h_A">
</p>

Al presionar enviar automáticamente aparece en el listado.

<p align="center">
  <img src="https://lh5.googleusercontent.com/skMQMIOztVqXLh2BuH9REwKY-jNqA0mK5rpypd8xAU47nCpTMHXRgKBi8Sd-OGK4hnhCNORHGCEaZmIZis-bhcrlzLkpF1CrYPuTGEoil-gKAGph5A_1OGrf4-gDgF30uMIDrrH0">
</p>

# Encriptación de contraseñas

Un aspecto importante cuando se tiene usuarios es la seguridad, como habrás visto en nuestra base de datos se está almacenando las contraseñas, si esta base de datos llega a ser hackeada el acceso a estas contraseñas sería muy fácil.

Tenemos que eliminar estos usuarios, para ello vamos a la consola de mongo, y no aseguramos que estemos usando la base de datos hackspace

`consola mongo`
```
use hackspace
```

Eliminamos la colección de usuarios

`consola mongo`
```
db.users.drop()
```

<p align="center">
  <img src="https://lh5.googleusercontent.com/tRWZ0a3T09yv5D4fcndIJQfIjhBBafuB0RaEaFcMUjvxHn1B806CrTp14jnhzBGQydjSo1fUW7uv-JLKW5KTTISGfy1f3k7-bz7sJ19pgDhu7SNvQizb0g8FLHveX_BAxP2nI3H5">
</p>

Pero estos usuarios aún siguen registrados en backend, con el siguiente comando los buscamos.

`consola mongo`
```
db.specialities.find({nombre:"BACKEND"})
```

<p align="center">
  <img src="https://lh5.googleusercontent.com/XaRwfD1l3avLPK3_-yvh5jdV6jH-GDSJwhSMz22dqJFvGwxa-EFBML0ozPjvJs-G5QvDYmgCs1t4aeWwAzbjmIGk7o50aFjh7fnujqSFVrbLesjaM3jCxAkXuvcJ4lGBgW4e2rzf">
</p>

Así que vamos a eliminarlos y dejar el número de inscritos en 0, utilizamos la función  update()

`consola mongo`
```
db.specialities.update({nombre:"BACKEND"},{$set:{users:[],inscritos:0}})
```

Volvemos a consultar y observamos que ya no hay usuarios en la categoría backend.


<p align="center">
  <img src="https://lh5.googleusercontent.com/idT9g5Rou5o3hZVaWIBAgquQJeJycqlMfs8sWILTe2R9Qz3ZABjNfAeP0zbvmcuVhzGBw1O1wQzY-siriiZKfGE2DmfCBrAy8i-nfyyC5lJubhmPY4jmMcArYrqswwPTg9a86jJn">
</p>

Reiniciamos el servidor con `node server` y actualizamos el navegador, y confirmamos que no hay usuarios.

<p align="center">
  <img src="https://lh6.googleusercontent.com/QhEOraCKHfBdv9DRV7rej7a-UmzgZgrNBY32JDXO4E-HvaFS0P1eYzUqRiGghvpr7AX1-EnW1SQMltZmHKcNQU55D2QrTngMGAcJfNqS7CqV1DFp93tlwylv8U76lY3CbazG3BsC">
</p>

Para que estas contraseñas sean seguras tenemos almacenarlas  encriptadas.

Primero instalamos el módulo bcrypt.

`consola`
```
npm install bcrypt --save
```

Requerimos al módulo en el servidor

`server.js`
```javascript
// REQUERIMIENTO DE MODULOS
...
var bcrypt = require('bcrypt');
```

Y antes de almacenar la contraseña la encriptamos, este módulo encripta encripta la contraseña combinandola con una información aleatoria, el número 10 indica el número de veces que pasará pasar por un algoritmo, en este caso 10. Al crear el usuario ya no almacenamos la contraseña sino el hash creado luego de la encriptación.


`server.js`
```javascript
// PETICIONES

// Petición post del formulario
server.post('/formulario/',function(req,res){
	// Regitro de informacion del formulario
	...
	var password = req.body.password;
	// Encriptacion de contraseña
	var saltRounds = 10;
	var salt = bcrypt.genSaltSync(saltRounds);
	var hash = bcrypt.hashSync(password,salt);
	// Creacion de una nueva instancia del modelo user
	var user = new User({ 
		nombres: nombres, 
		email: email, 
		especialidad: especialidad,
		username: username,
		password: hash,
	});
	...
)};
```
	
Llenamos nuevamente el formulario y Enviamos

<p align="center">
  <img src="https://lh6.googleusercontent.com/vjbVOjOvjdIGUegCwQjlKJ43nRJV3lUB3KxDjPkT2N34NnbA73rCKEm8hJapdfZr1aVk5k3fZBdn1sEUY0YaJlci6IcP-WTDG7iIYcrj-brJPNk2lu6AcCtIf1k8YqTQJydk7QjZ">
</p>

Al consultar nuevamente en la base de datos, observamos que la contraseña ha sido almacenada totalmente encriptada.

`consola mongo`
```
db.users.find().pretty()

```

<p align="center">
  <img src="https://lh4.googleusercontent.com/1nUdniZ9IzJ0E2OmdTO3eP6CvrKNPyyVqdvlGghtoekVxhGmvsr7u16mEA9mck7Ui_61oAJM1iCjj3M7cKRU15Y_6gawddiZGLCiK9qzmetm49m2JPNRtRyLSLnRrK9GYEhVaXqr">
</p>
