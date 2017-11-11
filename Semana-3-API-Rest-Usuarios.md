## API Rest User

Primero creamos un archivo user.js en la carpeta api.

```
hackspace
└─api
	speciality.js
	user.js
```

En este archivo requerimos express, bcrypt y los modelos speciality & user. Y exportamos todas las direcciones que crearemos para trabajar con la información de esta API Rest.


`api/user.js`
```javascript
'use strict'

//REQUERIMIENTOS

var express = require('express');
var router = express.Router();
var bcrypt = require('bcrypt');

//Requerimiento de modelo speciality
var Speciality = require('../models/speciality');
//Requerimiento de modelo user
var User = require('../models/user');  

//OPERACIONES


//EXPORTACION
module.exports = router;
```

Importamos este archivo dentro del archivo de indexación de routers.

`routers/index.js`
```javascript
//REQUERIMIENTO
var router_main = require('../controllers/main.js');
var router_speciality = require('../api/speciality.js');
var router_user = require('../api/user.js');

// RUTEO
var routers = function(server) {
	server.use('/', router_main);
	server.use('/api/', router_speciality);
	server.use('/api/', router_user);
};
```

A diferencia de las rutas del controlador esta tambien llevara un parámetro constante de `/api/` para diferenciarla.

Las operaciones que vamos a tener disponibles serán las conocidas como CRUD, que responde a las siglas en inglés (Create, Read, Update and Delete), Crear, Leer, Actualizar y Eliminar. Se refiere a las operaciones que se pueden realizar en una base de datos.

### READ

Esta es la operación más simple y se aplica a toda la colección users o a un registro en particular, con el método `get`

#### Toda la colección

Aquí no vemos mayor diferencia con la operación creada en speciality

`api/user.js`
```javascript
...
// OPERACIONES

// READ

// Operacion Read a toda la coleccion
router.route('/users')
	.get(function(req,res){
		// Obtener toda la coleccion users
		User.find()
		.then( function(usuarios) {
			// Servir coleccion  
			res.json(usuarios);
		})
	});
```

Reiniciamos el servidor con `node server`. 

En Postman enviamos la siguiente ruta

`postman`
`GET`
```
http://localhost:8000/api/users
```


<p align="center">
	<img src="https://lh4.googleusercontent.com/qABsKIvh7Np4QztO49hOvzJfVt0o1oS8PSQnjHya5Q1RhkQHnA8N5QfkyPGDSpnzctkcSqK1BaGidazhqR63cqXI7wKQ-juRI86LzZu763SAG5qqw416K3pubOnV_YPOp07YYQiW">
</p>

Como respuesta nos traerá toda la información de la colección users. Pero a tener cuidado estamos enviando la información de las contraseñas que es algo muy sensible.

Asi que vamos a modificar el código para que esta informacion no sea servida.

`api/user.js`
```javascript
...
// OPERACIONES

// READ

// Operacion Read a toda la coleccion
router.route('/users')
	.get(function(req,res){
		...
		.then( function(usuarios) {
			// Inciar de JSON
			informacion = {};
			informacion = [] ;
			// Recorrido por informacion 
			usuarios.forEach(function (usuario){
				// Seleccion de informacion a servir
				var user = {
					nombres: usuario.nombres,
					email: usuario.email,
					especialidad: usuario.especialidad,
					username: usuario.username
				}
				// Incorporacion de regitro al JSON
				informacion.push(user);
			})
			// Servir informacion.
			res.json(informacion);
		})
	});
```

Reiniciamos el servidor con `node server`. 

En Postman enviamos la siguiente ruta

`postman`
`GET`
```
http://localhost:8000/api/users
```

<p align="center">
	<img src="https://lh4.googleusercontent.com/bl57Er1mYX9IosKXOXX5Tw6NdELJPxtR6w7ci3_m4IY63ms7donfVIZLyn75B_I-NaBHpfxHfnfWoLLvByxcbPlhXnsbQKd3sMf7qGFfs6jNCeQyTNd7gNjFGVDcFZokV8jgonwZ">
</p>

Como vemos ahora solo se envia la informacion deseada.


#### Un solo registro en particular

Ahora vamos a hacer una operación Read pera para un usuario en particular.

Este registro lo vamos a identificar por el `username` y será pasado por parámetros en la url, y servirá para buscarlo dentro de la colección. 


`api/user.js`
```javascript
...
// OPERACIONES

// READ
...
// Operacion Read a un registro en particular
router.route('/users/:username')
	.get(function(req,res){
		// Obtencion de parametros de url
		var username = req.params.nombre;
		// Busqueda de resgitro particular
		Speciality.findOne({username:username})
		.then( function(usuario) {
			// Seleccion de informacion a servir
			var user = {
				nombres: usuario.nombres,
				email: usuario.email,
				especialidad: usuario.especialidad,
				username: usuario.username
			}
			// Servir registro
			res.json(user);  
		})
	});
```

Aquí también realizamos un filtro de información.

Reiniciamos el servidor con `node server`. Y hacemos la siguiente petición en postman

`postman`
`GET`
```
http://localhost:8000/api/users/NestorPlasencia
```


<p align="center">
	<img src="https://lh4.googleusercontent.com/w6fGhxH8EePOtd8xGzjvD2xc3he0ZuNAAQ7QQT7xoA7HkiEBcaLsEWdwtNb5INx6EZi1rn8EMd1mintIvSBzW5fPHDbVn9xApsLh4hR09l7Ml6vZNRuaIHrGH8ASKwNQxTQlZuGy">
</p>

Nos brinda solo la información del usuario NestorPlasencia


### CREATE

La operación de crear sólo puede ser aplicada a la colección en general, mediante el método `post`

#### Toda la colección

En esta operación la información será enviada en el body.

`api/user.js`
```javascript
...
// OPERACIONES
...
// CREATE

// Operacion Create en la coleccion
router.route('/users')
	.post(function(req,res){
		// Obtencion de variables del body
		var nombres = req.body.nombres;
		var email = req.body.email;
		var especialidad = req.body.especialidad;
		var username = req.body.username;
		var password = req.body.password;
		// Encriptacion de contraseña
		var saltRounds = 10;
		var salt = bcrypt.genSaltSync(saltRounds);
		var hash = bcrypt.hashSync(password,salt);
		// Creacion de un nuevo registro de usuario
		var usuario = new User({ 
			nombres: nombres, 
			email: email,
			especialidad: especialidad,
			username: username,
			password, hash,
		})
		// Almacenamiento del registro en la base de datos
		usuario.save(function(err) {
			if (err) {
				// Si hay un error al momento de guardar el registro 
				// nos muestra success:false y cual fue el error 
				console.log(err);
				res.json({success:false,error:err});
			} else {
				// Si el registro se completo sin errores 
				// nos devuelve success:true y el registro creado
				res.json({success:true,especialidad:especialidad});
			}
		})
	});
```

Hasta aquí no hay gran diferencia a lo visto en la operación create, sólo la encriptación de la contraseña, pero recuerda que con cada usuario que registramos debemos indexarlo en la especialidad y aumentar en 1 su contador.


`api/user.js`
```javascript
...
// OPERACIONES
...
// CREATE

// Operacion Create en la coleccion
router.route('/users')
	.post(function(req,res){
		...
		// Almacenamiento del registro en la base de datos
		usuario.save(function(err) {
			if (err) {
				...
			} else {
				//Busca la especialidad elegida por el usuario
				Speciality.findOne({nombre: especialidad })
				.then( function(especialidad) {
					// Registro de nuevo usuario a su especialidad
					especialidad.users.push({ 
						nombres: usuario.nombres, 
						username: usuario.username, 
						ref: usuario._id 
					});
					// Aumento del numero de inscritos a la especialidad
					especialidad.inscritos++;
					// Guardar los cambios hechos en la especialidad
					especialidad.save(function(err) {
						// Aseguramiento de no errores
						if( err ){
							// Si hay un error al momento de guardar el registro 
							// nos muestra success:false y cual fue el error 
							console.log(err);
							res.json({success:false,error:err});
						} else {
							// Si el registro se completo sin errores 
							// nos devuelve success:true y el registro creado
							res.json({success:true,usuario:usuario});
						}
					})
				})
			}
		})
	});
```

El código final quedaría de la siguiente forma

`api/user.js`
```javascript
...
// OPERACIONES
...
// CREATE

// Operacion Create en la coleccion
router.route('/users')
	.post(function(req,res){
		// Obtencion de variables del body
		var nombres = req.body.nombres;
		var email = req.body.email;
		var especialidad = req.body.especialidad;
		var username = req.body.username;
		var password = req.body.password;
		// Encriptacion de contraseña
		var saltRounds = 10;
		var salt = bcrypt.genSaltSync(saltRounds);
		var hash = bcrypt.hashSync(password,salt);
		// Creacion de un nuevo registro de usuario
		var usuario = new User({ 
			nombres: nombres, 
			email: email,
			especialidad: especialidad,
			username: username,
			password: hash,
		})
		// Almacenamiento del registro en la base de datos
		usuario.save(function(err) {
			if (err) {
				// Si hay un error al momento de guardar el registro 
				// nos muestra success:false y cual fue el error 
				console.log(err);
				res.json({success:false,error:err});
			} else {
				//Busca la especialidad elegida por el usuario
				Speciality.findOne({nombre: especialidad })
				.then( function(especialidad) {
					// Registro de nuevo usuario a su especialidad
					especialidad.users.push({ 
						nombres: usuario.nombres, 
						username: usuario.username, 
						ref: usuario._id 
					});
					// Aumento del numero de inscritos a la especialidad
					especialidad.inscritos++;
					// Guardar los cambios hechos en la especialidad
					especialidad.save(function(err) {
						// Aseguramiento de no errores
						if( err ){
							// Si hay un error al momento de guardar el registro 
							// nos muestra success:false y cual fue el error 
							console.log(err);
							res.json({success:false,error:err});
						} else {
							// Si el registro se completo sin errores 
							// nos devuelve success:true y el registro creado
							res.json({success:true,usuario:usuario});
						}
					})
				})
			}
		})
	});
```

Cuando realicemos esta operación no importa que nos devuelva toda la información del usuario ya que esta operación solo estará disponible para usuarios con privilegios, esto lo veremos en la sección de middlewares.

Reiniciamos el servidor con `node server`.

Vamos a hacer la siguiente consulta

`postman`
`POST`
```
http://localhost:8000/api/users/
```

En `Body` vamos a enviar 5 propiedades:

* En la casilla Key agregamos `nombres` y en value `Brian Britto`
* En la casilla Key agregamos `email` y en value `brianbritto@gmail.com`
* En la casilla Key agregamos `especialidad` y en value `ANDROID`
* En la casilla Key agregamos `username` y en value `BrianBritto`
* En la casilla Key agregamos `password` y en value `123456`
	
Enviamos la peticion.

<p align="center">
	<img src="https://lh5.googleusercontent.com/JccM9Wdghr6NcP8IMKBNKqd7BRw4av-YnrtXou8HSLdA5r4IH_QJ9_0zmC2CNSoTHX7NUcvNCPmKUGC-7Y_haDxQkxtW9ZrFnH6JXiJDq3w7gdGaX85bC3IWfd9FrURoRdng_6zp">
</p>

Nos responde con `success:true` y con los datos del nuevo registro y con la contraseña encriptada.

Si actualizamos el navegador vemos que el registro en la especialidad y el conteo son correctos.

<p align="center">
	<img src="https://lh5.googleusercontent.com/FYBah2okbiLB3UqEvUiLt_rtksdU18qfPDhHBTGCH7tW81b-qkaCDPTisXoSe1HOWQhjrt-7y1oesIVzoo9YaKDzsb_tWgKAcY_Psx2TDWpv9RnzrF01_gMtHAPJY8cujg7dzXp5">
</p>

### UPDATE

La operación de actualizar solo puede ser aplicada a un registro en particular, mediante el método `put`

#### Un solo registro en particular

En esta operación al igual que el método post la información es enviada en el body.

##### Email

Primero vamos a actualizar el email

`api/user.js`
```javascript
...
// OPERACIONES
...
// UPDATE

router.route('/users/:username')
	.put(function(req,res){
		// Obtencion de parametros de url
		var username = req.params.username;
		// Obtencion de variables del body
		var new_nombres = req.body.nombres;
		var new_email = req.body.email;
		var new_especialidad = req.body.especialidad;
		var new_username = req.body.username;
		var new_password = req.body.password;
		// Busqueda del registro por su nombre unico
		User.findOne({username:username})
		.then( function(usuario) {
			// Si hay actualizacion en el email
			if(new_email) {
				// Registro de nuevo email
				usuario.email = new_email;
			}
			// Actualizar el registro de usuario en la base de datos
			usuario.save(function(err){
				if(err) {
					// Si hay un error al momento de guardar el registro 
					//nos muestra success:false y cual fue el error 
					console.log(err);
					res.json({success:false,error:err});
				}else{
					// Si el registro se completo sin errores 
					// nos devuelve success:true y el registro creado
					res.json({success:true,usuario:usuario})
				}	
			})	
		})
	});
```


Reiniciamos el servidor con `node server`.

Vamos a hacer la siguiente consulta

`postman`
`GET`
```
http://localhost:8000/api/users/NestorPlasencia
```

<p align="center">
	<img src="https://lh3.googleusercontent.com/UIj9JwsTKFar9NUfEAnUa6quDpyUPYTJbuOTNfy5PKkgiyon9IylJLw4VorGGg4mybV8rmA89JW21thAIRAmdhZuLvaK-lnMB41VGu0HkjB4Uk9ilxaHGdlzwbgFjCjpc4XwHsFV">
</p>

Observamos que el email es `nplasencia82@gmail.com`

Vamos a actualizarlo

`postman`
`PUT`
```
http://localhost:8000/api/users/NestorPlasencia
```


En `Body` vamos a enviar 1 propiedad:

* En la casilla Key agregamos `email` y en value `nestorplasencia@gmail.com`
	
Enviamos la peticion.

<p align="center">
	<img src="https://lh3.googleusercontent.com/X9lgJ0laIj89_vmbpa2fiPwFABy9jTf263E8ho3xkfaqmh15dcEtrXfGcU8ihfhJqPShWj95grS-roEtgtN3-1Ou0EDRqLSz_1WoUguaOg6AGJgMc-RpMqIIOT4PIELpJIn5OMan">
</p>

Observamos que email ha sido cambiado.

##### Contraseña

Ahora vamos a cambiar la contraseña
`api/user.js`
```javascript
...
// OPERACIONES
...
// UPDATE

router.route('/users/:username')
	.put(function(req,res){
		...
		// Busqueda del registro por su nombre unico
		User.findOne({username:username})
		.then( function(usuario) {
			...
			// Si hay actualizacion en la contraseña
			if(new_password) {
				// Encriptacion de contraseña
				var saltRounds = 10;
				var salt = bcrypt.genSaltSync(saltRounds);
				var hash = bcrypt.hashSync(new_password,salt);
				// Registro de nueva contraseña encriptada
				usuario.password = hash;
			}			
			// Actualizar el registro de usuario en la base de datos
			usuario.save(function(err){
				...
			})	
		})
	});
```

Ha diferencia del email la contraseña tiene que ser hasheada antes de ser ingresada.

Si vamos a la última petición PUT encontramos que la contraseña hasheada es: 

`$2a$10$dAUI8QsxVjXle9BkDXNtUeN5OjkXvs7Kb1xvSTbWJYEqkV1xxVqfO`

Reiniciamos el servidor con `node server`.

Vamos a actualizar la contraseña

`postman`
`PUT`
```
http://localhost:8000/api/users/NestorPlasencia
```


En `Body` vamos a enviar 2 propiedades:

* En la casilla Key agregamos `email` y en value `nestorplasencia@gmail.com`
* En la casilla Key agregamos `password` y en value `654321`
	
Enviamos la peticion.

<p align="center">
	<img src="https://lh3.googleusercontent.com/2C-5xU0bwYrHRtXghhUd1wU9ZipO1lprbPcgls_sijziRZxuy2iAEUuOIOo8bL0Vit5Xou42OQ1VOuV9KIoSy5qy5ULGW429UjZI5gMRoHlUtDErGBcpIldZQN33dxy-6tkWL2Bx">
</p>

Observamos que la nueva encriptación es totalmente distinta a la anterior.

`$2a$10$l3peFxKK57J45UBdWMRBYeD3Bg5ZwYkTUtRkdNecdJJAX2iUXMG4C`

##### Nombres

Ahora vamos a cambiar la nombres

`api/user.js`
```javascript
...
// OPERACIONES
...
// UPDATE

router.route('/users/:username')
	.put(function(req,res){
		...
		User.findOne({username:username})
		.then( function(usuario) {
			// Almacenamos la especialidad anterior del usuario
			var old_espepecialidad = usuario.especialidad;
			// Almacenamos el username anterior
			var old_username = usuario.username;
			...
			// Si hay actualizacion en los nombres 
			if(new_nombres) {
				if( new_nombres != usuario.nombres){
					// Registro de nuevos nombres
					usuario.nombres = new_nombres;
					// Buscamos la especialidad
					Speciality.findOne({nombre: old_espepecialidad })
					.then( function(especialidad) {
						// Buscamos al usuario
						var user = especialidad.users.find(function(user) {
							return user.username == old_username;
						});
						// Actualizamos los nombres 
						user.nombres = new_nombres;
						// Actualizamos el registro de la especialidad
						especialidad.save(function(err){
							if(err) {
								// Si hay un error al momento de guardar el registro 
								//nos muestra success:false y cual fue el error 
								console.log(err);
								res.json({success:false,error:err});
							}
						});
					})
				}
			} 		
			// Actualizar el registro de usuario en la base de datos
			usuario.save(function(err){
				...
			})	
		})
	});
```

Esta actualización es más compleja que las anteriores, ya que el nombre tiene que ser cambiado no solo en la colección users, sino también en la colección specialities.

Por la complejidad que presenta se crea un condicional que confirma la diferencia entre los nombres anteriores con los nuevos, si estos son iguales pues no ejecuta ningún cambio.

Para evitar conflicto en el cambio de username o especialidad, almacenamos estas variables con el prefijo `old_` y es con estas variables que realizamos las peticiones y comparaciones.

Vamos a cambiar los nombres, los nombres actuales son: `Nestor Plasencia`

Reiniciamos el servidor con `node server`.

Vamos a actualizar los nombres.

`postman`
`PUT`
```
http://localhost:8000/api/users/NestorPlasencia
```


En `Body` vamos a enviar 3 propiedades:

* En la casilla Key agregamos `email` y en value `nestorplasencia@gmail.com`
* En la casilla Key agregamos `password` y en value `654321`
* En la casilla Key agregamos `nombres` y en value `Nestor Prado`
	
Enviamos la peticion.

<p align="center">
	
<img src="https://lh6.googleusercontent.com/-dM49_-VuBuccrLfrnSuxUuJNHjTD_V6BOFNlH1gfFRPMYOtBy1TW7GxuIhl5rCx3a_vfwogMhtqkRwq8TuXuPqD3jBEzTRnG2DgThlbFF_A7w5zh0Vkwh7qxepxzQTDo6lMm0Px">
</p>


Observamos que los nombres han sido alterados en este registro. Para comprobar que ha sido cambiado en el listado de usuarios por especialidad, actualizamos el navegador.

<p align="center">
	<img src="https://lh4.googleusercontent.com/x98cQImDQ9WmezqHXqSJVbi6mLRClYE-Vu3o3ncot2fbzhEcEgvRAJ7nrWYZC-d26_bTuJ-VMetTHYqiGt5bupoYT8_M8a7IogIcYwZsJNVsYsoAIrXVKTWM6IuJidyy5MEStcQv">
</p>

Efectivamente en el listado también ha sido alterados.

##### Username

Ahora vamos a cambiar el username

`api/user.js`
```javascript
...
// OPERACIONES
...
// UPDATE

router.route('/users/:username')
	.put(function(req,res){
		...
		User.findOne({username:username})
		.then( function(usuario) {
			...			
			// Si hay actualizacion en el username   
			if(new_username) {
				if( new_username != usuario.username){
					// Registro de nueva username
					usuario.username = new_username;
					// Buscamos la especialidad
					Speciality.findOne({nombre: old_espepecialidad })
					.then( function(especialidad) {
						// Buscamos al usuario
						var user = especialidad.users.find(function(user) {
							return user.username == old_username;
						});
						// Actualizamos el username 
						user.username = new_username;
						especialidad.save(function(err){
							if(err) {
								// Si hay un error al momento de guardar el registro 
								//nos muestra success:false y cual fue el error 
								console.log(err);
								res.json({success:false,error:err});
							}
						});
					})
				}	
			}  		
			// Actualizar el registro de usuario en la base de datos
			usuario.save(function(err){
				...
			})	
		})
	});
```

La actualización del username es idéntica a la de los nombres, tambien tendria que actualizar el registro en el listado de las especialidades.

Vamos a cambiar el username, el username actual es : `NestorPlasencia`

Reiniciamos el servidor con `node server`.

Vamos a actualizar los nombres.

`postman`
`PUT`
```
http://localhost:8000/api/users/NestorPlasencia
```


En `Body` vamos a enviar 4 propiedades:

* En la casilla Key agregamos `email` y en value `nestorplasencia@gmail.com`
* En la casilla Key agregamos `password` y en value `654321`
* En la casilla Key agregamos `nombres` y en value `Nestor Prado`
* En la casilla Key agregamos `username` y en value `NestorPrado`
	
Enviamos la peticion.

<p align="center">
	<img src="https://lh5.googleusercontent.com/aJUIR8QDCb-GOTA6o1ex5J5rtC3acNVgMNS8ZnyILEa1zIw8QgRPk1zV3F9Y2hO_ZHAeenge-f-p9D-WrzxCu9snYaf9imtUrAx3gHK3-8k-DjmVqsiO4rDs3v03YQD-c8tGPoXo">
</p>

Observamos que el username ha sido alterado en este registro. Para comprobar que ha sido cambiado en el listado de usuarios por especialidad, hagmaos la siguiente peticion en Postman.


`postman`
`GET`
```
http://localhost:8000/api/specialities/BACKEND
```


<p align="center">
	<img src="https://lh6.googleusercontent.com/ViwSayqZ5IvgnTBznmB1tT9EIER9jZ8fFaSUVs071o4p6xEs9Icxr2mVHq-9pKD1bmOB7jeiFJ14kt3-H5rhyWUQudMt14eUazt0b75lE1qSqD-yjSxfAiT1w3KEMkRpdN4lUg6d">
</p>

Efectivamente en el listado también ha sido alterado el username.


##### Especialidad

Ahora vamos a cambiar la especialidad

`api/user.js`
```javascript
...
// OPERACIONES
...
// UPDATE

router.route('/users/:username')
	.put(function(req,res){
		...
		User.findOne({username:username})
		.then( function(usuario) {
			...			
			// Si hay actualizacion en la especialidad   
			if(new_especialidad) {
				if( new_especialidad !=  usuario.especialidad ){
					// egistro de nueva especialidad
					usuario.especialidad = new_especialidad;
					// Indexamos el registro a la nueva especialidad
					Speciality.findOne({nombre: new_especialidad })
					.then( function(especialidad) {
						especialidad.users.push({ 
							nombres: usuario.nombres, 
							username: usuario.username, 
							ref:usuario._id, 
						});
						especialidad.inscritos++;
						especialidad.save(function(err) {
							if( err ){
								console.log(err);
								console.log('especialidad');
								res.json({success:false,error:err});
							}else{
								// Eliminar el registro de la especialidad anterior
								Speciality.findOne({nombre:old_espepecialidad})
								.then(function(especialidad_anterior){
									especialidad_anterior.inscritos--;
									var user = especialidad_anterior.users.find(function(user) {
										return user.username == old_username;
									});
									user.remove();
									especialidad_anterior.save(function(err){
										if(err) {
											// Si hay un error al momento de guardar el registro 
											//nos muestra success:false y cual fue el error 
											console.log(err);
											res.json({success:false,error:err});
										}
									});
								})
							}  
						})
					})
				}
			}	
			// Actualizar el registro de usuario en la base de datos
			usuario.save(function(err){
				...
			})	
		})
	});
```

Tener en cuenta la asincronicidad de Node JS es decir que pueden surgir errores, pero como el usuario se guarda en un hilo diferente, este usuario se guardará con errores. por ello cambiamos la estructura anterior para asegurarnos que el usuario se guarde correctamente


`api/user.js`
```javascript
...
// OPERACIONES
...
// UPDATE

router.route('/users/:username')
	.put(function(req,res){
		...
		User.findOne({username:username})
		.then( function(usuario) {
			...			
			// Si hay actualizacion en la especialidad   
			if(new_especialidad) {
				if( new_especialidad !=  usuario.especialidad ){
					
					Speciality.findOne({nombre: new_especialidad })
					.then( function(especialidad) {
						// Registro de nueva especialidad
						usuario.especialidad = new_especialidad;
						// Indexamos el registro a la nueva especialidad
						especialidad.users.push({ 
							nombres: usuario.nombres, 
							username: usuario.username, 
							ref:usuario._id, 
						});
						especialidad.inscritos++;
						especialidad.save(function(err) {
							if( err ){
								// Si hay un error al momento de guardar el registro 
								//nos muestra success:false y cual fue el error 
								console.log(err);
								res.json({success:false,error:err});
							}else{
								console.log("Estoy pasando por aqui")
								// Eliminar el registro de la especialidad anterior
								Speciality.findOne({nombre:old_espepecialidad})
								.then(function(especialidad_anterior){
									especialidad_anterior.inscritos--;
									var user = especialidad_anterior.users.find(function(user) {
										return user.username == old_username;
									});
									user.remove();
									especialidad_anterior.save(function(err){
										if(err) {
											// Si hay un error al momento de guardar el registro 
											//nos muestra success:false y cual fue el error 
											console.log(err);
											res.json({success:false,error:err});
										}else{
											// Actualizar el registro de usuario en la base de datos
											usuario.save(function(err){
												...
											})
										}
									});
								})
							}  
						})
					})
				}else{
					// Actualizar el registro de usuario en la base de datos
					usuario.save(function(err){
						...
					})
				}
			}else{
				// Actualizar el registro de usuario en la base de datos
				usuario.save(function(err){
					...
				})	
			} 	
		})
	});
```


De esta forma aseguramos que el si hay un cambio de especialidad, el usuario se guarde al final de todas las comprobaciones

Vamos a cambiar a NestorPrado, a la especialidad de `ELECTRONICA`.

Reiniciamos el servidor con `node server`.

Hacemos la siguiente petición

`postman`
`PUT`
```
http://localhost:8000/api/users/NestorPrado
```


En `Body` vamos a enviar 5 propiedadades:

* En la casilla Key agregamos `email` y en value `nestorplasencia@gmail.com`
* En la casilla Key agregamos `password` y en value `654321`
* En la casilla Key agregamos `nombres` y en value `Nestor Prado`
* En la casilla Key agregamos `username` y en value `NestorPrado`
* En la casilla Key agregamos `especialidad` y en value `ELECTRONICA`
	
Enviamos la peticion.

<p align="center">
	<img src="https://lh5.googleusercontent.com/5ObVvPzV6GboEU216gdd-scxmb-N6uePatkCimwa2CAEdAsjCAg6o-ei9icHSyrKSK-nFPVYnmllcOtM1bKGRslRqJrx1vG0dkptzkTJlXa9LTPBCjq4PJIR5c6ahT4Fy3hGH4hj">
</p>

Observamos que la especialidad ha sido cambiada a electrónica. Actualizamos en el navegador y comprobamos.


<p align="center">
	<img src="https://lh3.googleusercontent.com/hSYrVAaZYLRTHg74zYCUQMtLaFwz2XGfDQZGT1tgksZT7eBBszYqos7yqVppzn3TmR_rhXICwYuMQSQ7JZBdqIk9nHjUQ2--JC2Isy7STc22gChSXxQf23fHSKCPiH51P4dVLEUj">
</p>

Efectivamente en el listado también ha sido cambiado y los contadores actualizados.


Para finalizar esta parte dejo aqui el codigo completo de la operación update.


`api/user.js`
```javascript
...
// OPERACIONES
...
// UPDATE

router.route('/users/:username')
	.put(function(req,res){
		// Obtencion de parametros de url
		var username = req.params.username;
		// Obtencion de variables del body
		var new_nombres = req.body.nombres;
		var new_email = req.body.email;
		var new_especialidad = req.body.especialidad;
		var new_username = req.body.username;
		var new_password = req.body.password;
		// Busqueda del registro por su nombre unico
		User.findOne({username:username})
		.then( function(usuario) {

			// Almacenamos la especialidad anterior del usuario
			var old_espepecialidad = usuario.especialidad;
			// Almacenamos el username anterior
			var old_username = usuario.username;
			// Si hay actualizacion en el email
			if(new_email) {
				// Registro de nuevo email
				usuario.email = new_email;
			}
			// Si hay actualizacion en la contraseña
			if(new_password) {
				// Encriptacion de contraseña
				var saltRounds = 10;
				var salt = bcrypt.genSaltSync(saltRounds);
				var hash = bcrypt.hashSync(new_password,salt);
				// Registro de nueva contraseña encriptada
				usuario.password = hash;
			}
			// Si hay actualizacion en los nombres 
			if(new_nombres) {
				// Si no hay cambio no actualizar
				if( new_nombres != usuario.nombres){
					// Registro de nuevos nombres
					usuario.nombres = new_nombres;
					// Buscamos la especialidad
					Speciality.findOne({nombre: old_espepecialidad })
					.then( function(especialidad) {
						// Buscamos al usuario
						var user = especialidad.users.find(function(user) {
							return user.username == old_username;
						});
						// Actualizamos los nombres 
						user.nombres = new_nombres;
						// Actualizamos el registro de la especialidad
						especialidad.save(function(err){
							if(err) {
								// Si hay un error al momento de guardar el registro 
								//nos muestra success:false y cual fue el error 
								console.log(err);
								res.json({success:false,error:err});
							}
						});
					})
				}
			}
			// Si hay actualizacion en el username   
			if(new_username) {
				if( new_username != usuario.username){
					// Registro de nueva username
					usuario.username = new_username;
					// Buscamos la especialidad
					Speciality.findOne({nombre: old_espepecialidad })
					.then( function(especialidad) {
						// Buscamos al usuario
						var user = especialidad.users.find(function(user) {
							return user.username == old_username;
						});
						// Actualizamos el username 
						user.username = new_username;
						especialidad.save(function(err){
							if(err) {
								// Si hay un error al momento de guardar el registro 
								//nos muestra success:false y cual fue el error 
								console.log(err);
								res.json({success:false,error:err});
							}
						});
					})
				}	
			}

			// Si hay actualizacion en la especialidad   
			if(new_especialidad) {
				if( new_especialidad !=  usuario.especialidad ){
					Speciality.findOne({nombre: new_especialidad })
					.then( function(especialidad,err) {
						// Registro de nueva especialidad
						usuario.especialidad = new_especialidad;
						// Indexamos el registro a la nueva especialidad
						especialidad.users.push({ 
							nombres: usuario.nombres, 
							username: usuario.username, 
							ref:usuario._id, 
						});
						especialidad.inscritos++;
						especialidad.save(function(err) {
							if( err ){
								// Si hay un error al momento de guardar el registro 
								//nos muestra success:false y cual fue el error 
								console.log(err);
								res.json({success:false,error:err});
							}else{
								console.log("Estoy pasando por aqui")
								// Eliminar el registro de la especialidad anterior
								Speciality.findOne({nombre:old_espepecialidad})
								.then(function(especialidad_anterior){
									especialidad_anterior.inscritos--;
									var user = especialidad_anterior.users.find(function(user) {
										return user.username == old_username;
									});
									user.remove();
									especialidad_anterior.save(function(err){
										if(err) {
											// Si hay un error al momento de guardar el registro 
											//nos muestra success:false y cual fue el error 
											console.log(err);
											res.json({success:false,error:err});
										}else{
											// Actualizar el registro de usuario en la base de datos
											usuario.save(function(err){
												if(err) {
													// Si hay un error al momento de guardar el registro 
													//nos muestra success:false y cual fue el error 
													console.log(err);
													res.json({success:false,error:err});
												}else{
													// Si el registro se completo sin errores 
													// nos devuelve success:true y el registro creado
													res.json({success:true,usuario:usuario})
												}	
											})
										}
									});
								})
							}  
						})
					})
				}else{
					// Actualizar el registro de usuario en la base de datos
					usuario.save(function(err){
						if(err) {
							// Si hay un error al momento de guardar el registro 
							//nos muestra success:false y cual fue el error 
							console.log(err);
							res.json({success:false,error:err});
						}else{
							// Si el registro se completo sin errores 
							// nos devuelve success:true y el registro creado
							res.json({success:true,usuario:usuario})
						}	
					})
				}
			}else{
				// Actualizar el registro de usuario en la base de datos
				usuario.save(function(err){
					if(err) {
						// Si hay un error al momento de guardar el registro 
						//nos muestra success:false y cual fue el error 
						console.log(err);
						res.json({success:false,error:err});
					}else{
						// Si el registro se completo sin errores 
						// nos devuelve success:true y el registro creado
						res.json({success:true,usuario:usuario})
					}	
				})	
			} 		 	
			
		})
	});
```


No temas para eliminar es mucho más sencillo.




### DELETE

La operación de eliminar solo puede ser aplicada a un registro en particular, mediante el método `delete`

#### Un solo registro en particular

Aquí no enviaremos nada más que el username del registro que queremos eliminar



`api/user.js`
```javascript
...
// OPERACIONES
...
// DELETE

// Operacion delete de un registro en particular
router.route('/specialities/:username')
	.delete(function(req,res){
		// Obtencion de parametros de url
		var username = req.params.username;
		// Busqueda del registro por su nombre unico
		User.findOne({username:username})
		.then( function(usuario) {
			// Eliminar el registro de la especialidad 
			Speciality.findOne({nombre:usuario.especialidad})
			.then(function(especialidad){
				especialidad.inscritos--;
				var user = especialidad.users.find(function(user) {
					return user.username == username;
				});
				user.remove();
				especialidad.save( function(err){
					if(err) {
						// Si hay un error al momento de guardar el registro 
						//nos muestra success:false y cual fue el error 
						console.log(err);
						res.json({success:false,error:err});
					}else{
						usuario.remove(function(err){
							if(err) {
								// Si hay un error al momento de guardar el registro 
								//nos muestra success:false y cual fue el error 
								console.log(err);
								res.json({success:false,error:err});
							}else{
								// Si el registro se completo sin errores 
								// nos devuelve success:true y el registro creado
								res.json({success:true})
							}
						})	
					}

				})
			})
		})
	});
```

Vamos a probar esta operación.

Reiniciamos el servidor con `node server` y hacemos la siguiente consulta

`postman`
`DELETE`
```
http://localhost:8000/api/users/NestorPrado
```

	

<p align="center">
	<img src="https://lh4.googleusercontent.com/BOLfV_7HTZMmXHSMR54AxWW_7AfAmDAutgifnxk0eaK2lYJNo7bAfLsyvZ2S-vQpxkGjCN2w4ypySL2jTdhPhq_vFgJyYD8py7RUkwwFlB4n-NxNQnY08MiUdr9inRu8mUd5IvyP">
</p>

Nos responde con `success:true`, vayamos al navegador y actualicemos.

<p align="center">
	<img src="https://lh4.googleusercontent.com/s7v8Y_i9a9PqPLhXbG93Pf0VofzBn9QymBjT5x0pP9JR1C9RMkhmPZfYTGB8MNWdfhCtsdoIo-0VcyRn5UEvzjt7z6fkQtp-S-66VsRHQkbZWOLYwqn26jlTOFhjcs1ThaHeDwAu">
</p>

Efectivamente el registro ha sido eliminado


Con esto se ha finalizado el API Rest del modelo Users, podemos leer toda la coleccion asi como registros particulares, crear un nuevo registro, editar un registro existente y eliminar un registro existente. 
