# API Rest de Especialidades

Para que otros usuarios o aplicaciones móviles utilicen la información de nuestra base de datos necesitamos crear una API Rest.

Para entender el concepto te dejo el siguiente video.

##  ¿Que es una API Rest?

<p align="center">
	<a href="https://www.youtube.com/watch?v=wMwON-gwyVM" target="_blank"><img src="https://img.youtube.com/vi/wMwON-gwyVM/0.jpg"></a>
</p>

## API Rest Speciality

Primero creamos una nueva carpeta llamada api con un archivo speciality.js en ella.

```
hackspace
└─api
	speciality.js
```

En este archivo requerimos express y los modelos speciality & user. Y mediante exportamos todas las direcciones que crearemos para trabajar con la información de esta API Rest.


`api/speciality.js`
```javascript
'use strict'

//REQUERIMIENTOS

var express = require('express');
var router = express.Router();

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

// RUTEO
var routers = function(server) {
	server.use('/', router_main);
	server.use('/api/', router_speciality);
};
```

A diferencia de las rutas del controlador esta llevara un parámetro constante de `/api/` para diferenciarla.

Las operaciones que vamos a tener disponibles serán las conocidas como CRUD, que responde a las siglas en inglés (Create, Read, Update and Delete), Crear, Leer, Actualizar y Eliminar. Se refiere a las operaciones que se pueden realizar en un almacén de datos.

### READ

Esta es la operación más simple y se aplica a toda la colección specialities o a un registro en particular, con el método `get`

#### Toda la colección

`api/speciality.js`
```javascript
...
// OPERACIONES

// READ

// Operacion Read a toda la coleccion
router.route('/specialities')
	.get(function(req,res){
		// Obtener toda la coleccion specialities
		Speciality.find()
		.then( function(especialidades) {
			// Servir coleccion  
			res.json(especialidades);
		})
	});
```

Esto es muy similar a la petición .get de formulario y la home, la diferencia está en que luego de encontrada los datos los devuelve en formato JSON con `res.json()`

Para probarlo vamos a instalar una aplicación que funcionara como aplicación externa y probar nuestras operaciones de API Rest.

Solo tienes que buscar POSTMAN en google

<p align="center">
	<img src="https://lh4.googleusercontent.com/9Rn5_nOPJf0HNt6x4eh15m3KF7RuQVZHo5OvMw89WxIiH97DiYpSqo29qzYppRzJpjdmYuWc_1fC9fkbQxT9hAV5gfE6GkVpDz3Oz1yy0pGXWlvfE1IDeiFGg7adt-VrIMum_RJ6">
</p>

Iniciar la aplicación


<p align="center">
	<img src="https://lh3.googleusercontent.com/rjaAOX1aO33tEDiTW3hbh8N4w8mePlzZkTExmSerEzMLhZlPh5rT8zr7N3ufoNCQVZ3z2NBB4kBZVrjkxjog_og3RiKQA_f564fGS8fUtBJJ36ovsT0kDIoGGOqx-MmELgeBYkO5">
</p>

Esta aplicación posee un barra de direcciones donde pondremos nuestras urls e ir probando nuestras operaciones GET, POST, PUT y DELETE.

<p align="center">
	<img src="https://lh5.googleusercontent.com/o0ycCa3g8EbF8M0bunFRU_uJhNJZTbVGKHn3OqWwFZ8LnaTcceGbrFna-2FV7p_X26W6HkZXrRj7xEa73H8nzEiwXbcTEPEBhmVsEQCxdHCnXqQGR4SaH84WvSqxo21EannX6x0D">
</p>

Una vez guardada nuestra operación, iniciamos el servidor con `node server`. 

En Postman enviamos la siguiente ruta

`postman`
`GET`
```
http://localhost:8000/api/specialities
```

<p align="center">
	<img src="https://lh3.googleusercontent.com/IeFucWfO5abip-iKegD_JLTMeE9fx9CEaJbhn6uv6TdMQHKSBgvOq1fkZPver_nTOAJ4JAP6TsM3XsfaJPZ-Iq7u9L_lS7iVNbrKrCZA0vQYz22Dol0ypLvSvEjg4YU-C3NbgyPl">
</p>

Como respuesta nos traerá toda la información de la colección specialities.

#### Un solo registro en particular

Ahora vamos a hacer una operación Read pera para un especialidad en particular.

Este registro lo vamos a identificar por el `nombre` y será pasado por parámetros en la url, y servirá para buscarlo dentro de la colección. 


`api/speciality.js`
```javascript
...
// OPERACIONES

// READ
...
// Operacion Read a un registro en particular
router.route('/specialities/:nombre')
	.get(function(req,res){
		// Obtencion de parametros de url
		var nombre = req.params.nombre;
		// Busqueda de resgitro particular
		Speciality.findOne({nombre:nombre})
		.then( function(especialidad) {
			// Servir registro
			res.json(especialidad);  
		})
	});
```

Reiniciamos el servidor con `node server`. Y hacemos la siguiente consulta en postman

`postman`
`GET`
```
http://localhost:8000/api/specialities/BACKEND
```



<p align="center">
	<img src="https://lh4.googleusercontent.com/O1TitAqMzvYJ6J34R5JnnuHmTmzWkit4Px9AV6Vruh2A0-HE6SpqUJq5hSPHBD-5Wu3KBggUVRjdfzb8hDUzoa43yD733nDfP0F5bw1G-08BlI3O6hPWt9TrQb73d2aE9dnQB6ve">
</p>

Nos brinda solo la información del registro BACKEND


### CREATE

La operación de crear sólo puede ser aplicada a la colección en general, mediante el método `post`

#### Toda la colección

En esta operación la información será enviada en el body.

`api/speciality.js`
```javascript
...
// OPERACIONES
...
// CREATE

// Operacion Create en la coleccion
router.route('/specialities')
	.post(function(req,res){
		// Obtencion de variables del body
		var nombre = req.body.nombre;
		var imagen = req.body.imagen;
		// Creacion de un nuevo registro de especialidad
		var especialidad = new Speciality({ 
			nombre: nombre, 
			imagen: imagen 
		})
		// Almacenamiento del registro en la base de datos
		especialidad.save(function(err) {
			if (err) {
				// Si hay un error al momento de guardar el registro 
				//nos muestra succes:false y cual fue el error 
				console.log(err);
				res.json({success:false,error:err});
			} else {
				// Si el registro se completo sin errores 
				// nos devuelve succes:true y el registro creado
				res.json({success:true,especialidad:especialidad});
			}
		})
	});
```

Reiniciamos el servidor con `node server`.

Para probar esta operación vamos a postman seleccionamos el método `POST`, damos clic en `body` y seleccionamos la opción `x-www-form-urlencoded`.


<p align="center">
	<img src="https://lh6.googleusercontent.com/5kBSV46OHeTcEA_JPwwQzBxJLAT_552KX2HqmjQKwQyyj39Xd7_smdB0xZ3Xc4sJxuQwwYhmcmD_B4nCEioyzXq2NOgBjFbEfsCX82ciVtDJ9GEL3K64p279sX6LRf59hmKBsLZP">
</p>

Vamos a hacer la siguiente consulta

`postman`
`POST`
```
http://localhost:8000/api/specialities/
```
En `Body` vamos a enviar 2 propiedades:

* En la casilla Key agregamos `nombre` y en value `ELECTRONICA2`
* En la casilla Key agregamos `imagen` y en value `electronica.png`
	
Enviamos la peticion.



<p align="center">
	<img src="https://lh3.googleusercontent.com/oMtJmaYexKq6gcLXmt3_yTMaOyzaISH_GR6D9jlmo5yclnLGB4uUbx6ZdOq6J68PDcE2LS2OYv3Ow9xNTHD5aCG_3QQbZRunQtOiKcy6Vn-iEZVC86KkR5pWxbjtuuCif4Y4u3DC">
</p>


Nos responde con `success:true` y con los datos del nuevo registro.

<p align="center">
	<img src="https://lh5.googleusercontent.com/CTHHP5Ta4e7Yng_JYMI40FzZgIKbTmpGk9isCIQ1N_Uk0FMpBs1jA5shA6XZCKS8iOaM66aexvq-Ck_fS76vhdZTELAgntWtpNaZZ8tjGax0CzjFHpaCI9vgLZ_Uu-zIhH0bexzK">
</p>

Si ahora intentamos enviar en el `Body`

* En la casilla Key agregamos `nombre` y en value `BACKEND`
* En la casilla Key agregamos `imagen` y en value `backend.png`


<p align="center">
	<img src="https://lh6.googleusercontent.com/KLm9YKaOr3S-TSD1N773BTLR75_g_jR0cND6-x8-WdbqvMFT0rW4XZ13dUXrlK0V8onZlW-tQGSbTveKDTgw-u9bp4TRHc2mXUF06ltBf5ATAzbuPQ7I9QOfnJHOKz5yQPXK6IO6">
</p>

Nos responde `success:false` y con el error que indica que ya existe un registro con el nombre BACKEND

Ahora vamos a realizar otro registro, en el `Body`

* En la casilla Key agregamos `nombre` y en value `BACKEND2`
* En la casilla Key agregamos `imagen` y en value `backend.png`

<p align="center">
	<img src="https://lh6.googleusercontent.com/UevwD0RXFBxY_qo-lq5O0IoNKjqkijf0kUAnd9l87LBLgaHXdfc72ux1_yljsySchim_D0SuUf8IccwzdzxG50-WP3nbSQuQUmi98PCq5p5N91lBTLcM4das3LB-aB3Ss1xFCUex">
</p>


Nos responde con `success:true` y con los datos del nuevo registro, ya que el nombre BACKEND2 aun no esta registrado.

<p align="center">
	<img src="https://lh3.googleusercontent.com/_vUGu4rkC0NkHVpHR0mbloF1cguacfKGbC1n4DtLpIE9QEtMLLSaS6giUdW4si0aObFNMflpHnjLGg9srpGbDLL5tboNoxf95H1hahzlayd5qhQzpD81dEXY7lUxOToJy6v7Qsyk">
</p>

Por último vamos a hacer otro registro, en el `Body`

* En la casilla Key agregamos `nombre` y en value `FRONTED2`
* En la casilla Key agregamos `imagen` y en value `backend.png`

<p align="center">
	<img src="https://lh3.googleusercontent.com/-5dkJE7M7GRCOG7dWH7iPpl7FiEt8xWJ7jU5xhKEXt148DXmRgHSjt1wkPX0zJX94wPWjEryDpG7w62s5nNbfgfthOZtEO_ZO_aITt0DVy_a1ZlXlKoZpoMQ2pR5nJxkoJbg7pS1">
</p>

Nos responde con `success:true` y con los datos del nuevo registro.

Actualizamos el navegador y vemos que el logo de FRONTEND2 no coincide con la categoría. 

<p align="center">
	<img src="https://lh5.googleusercontent.com/y_IrOWfD0Tw2oFd_oMMPYQDGkxmDSyF3wYw6Cgdy7AphDQFJ45JIA1seUCpfHcx4xXpRf9BGlGOKIqgWeym-jmanLe1xYgIsOGi0qePLYWCXnKyHNhnkmw1ZEZEdFHSIpvahXmXu">
</p>

Asi que tendremos que actualizarlo.

### UPDATE

La operación de actualizar solo puede ser aplicada a un registro en particular, mediante el método `put`

#### Un solo registro en particular

En esta operación al igual que el metodo post la informacion es enviada en el body.

`api/speciality.js`
```javascript
...
// OPERACIONES
...
// UPDATE

// Operacion Update de un registro en particular
router.route('/specialities/:nombre')
	.put(function(req,res){
		// Obtencion de parametros de url
		var nombre = req.params.nombre;
		// Obtencion de variables del body
		var new_nombre = req.body.nombre;
		var new_imagen = req.body.imagen;
		// Busqueda del registro por su nombre unico
		Speciality.findOne({nombre:nombre})
		.then( function(especialidad) {
			// Si hay actualizacion en el nombre
			if(new_nombre) {
				// Remmplazamos el anterior varlor por el nuevo
				especialidad.nombre = new_nombre;
			} 
			// Si hay actualizacion en la imagen 
			if(new_imagen) {
				// Remmplazamos el anterior varlor por el nuevo
				especialidad.imagen = new_imagen;
			}
			// Almacenamiento del registro en la base de datos
			especialidad.save(function(err){
				if(err) {
					// Si hay un error al momento de guardar el registro 
					//nos muestra succes:false y cual fue el error 
					console.log(err);
					res.json({success:false,error:err});
				}else{
					// Si el registro se completo sin errores 
					// nos devuelve succes:true y el registro creado
					res.json({success:true,especialidad:especialidad})
				}	
			})
		})
	});
```

Reiniciamos el servidor con `node server`.

Vamos a solucionar el error antes cometido

Vamos a hacer la siguiente consulta

`postman`
`PUT`
```
http://localhost:8000/api/specialities/FRONTEND2
```

En el `Body`

* En la casilla Key agregamos `imagen` y en value `frontend.png`

Enviamos

<p align="center">
	<img src="https://lh4.googleusercontent.com/VaDhvbjXGQV_u5_cebVqkkFxBQcjOnkBzkHwdokDu_E-LrM633OsrlC-e3dtRik0NSph3vI6a_GZrgumZQePGmicsHXzRswyOfrkjqg0U9g5Ut_XCxFwTNikA1XE1FMmer_DJCbF">
</p>

Nos responde con `success:true` y con el registro creado anteriormente modificado, esto lo comprobamos actualizando el navegador.


<p align="center">
	<img src="https://lh5.googleusercontent.com/XqhaXVRTY6c5cjyPJEYT2d4s2CbpoThPC6OeGhVT_GTX4dj-QENV5cEZwfnS4t8b9qglp3x6Bb51P7s2Ew0oABhqyBH5qw21sMZ_mMcI9DxITQLtDDFKuu_BSG_6EbLbPS2TIr0q">
</p>

Puedes probar cambiando el parámetro nombre únicamente o los dos juntos, el resultado será el mismo. Y si intentas cambiar el nombre por uno ya existente te arroja `success:false` y un mensaje diciendo que el registro ya existe.

Ahora queremos eliminar todas especialidades duplicadas.

### DELETE

La operación de eliminar solo puede ser aplicada a un registro en particular, mediante el método `delete`

#### Un solo registro en particular

Aquí no enviaremos nada más que el nombre del registro que queremos eliminar

`api/speciality.js`
```javascript
...
// OPERACIONES
...
// DELETE

// Operacion Update de un registro en particular
router.route('/specialities/:nombre')
	.delete(function(req,res){
		// Obtencion de parametros de url
		var nombre = req.params.nombre;
		// Busqueda del registro por su nombre unico
		Speciality.findOne({nombre:nombre})
		.then( function(especialidad) {
			// Eliminacion del registro
			especialidad.remove(function(err){
				if(err) {
					// Si hay un error al momento de guardar el registro 
					//nos muestra succes:false y cual fue el error 
					console.log(err);
					res.json({success:false,error:err});
				}else{
					// Si el registro se completo sin errores 
					// nos devuelve succes:true
					res.json({success:true})
				}	
			})
		})
	});
```

Vamos a probar esta operación.

Reiniciamos el servidor con `node server` y hacemos la siguiente consulta

`postman`
`DELETE`
```
http://localhost:8000/api/specialities/FRONTEND2
```
	

<p align="center">
	<img src="https://lh5.googleusercontent.com/RYx70hNsLx6ha43Qz10l08vFW0JK_l85vK30FKAlH6lhOeGC7gBB219fickJuiTajevJlv05zpwGPWyM6Zwu_wbbapiSPv4qvPp_9zTxY44VRppuUu_fMjLuJfO07NxWs5rK1sM4">
</p>

Nos responde con `success:true`, vayamos al navegador y actualicemos.

<p align="center">
	<img src="https://lh3.googleusercontent.com/_vUGu4rkC0NkHVpHR0mbloF1cguacfKGbC1n4DtLpIE9QEtMLLSaS6giUdW4si0aObFNMflpHnjLGg9srpGbDLL5tboNoxf95H1hahzlayd5qhQzpD81dEXY7lUxOToJy6v7Qsyk">
</p>

Efectivamente el registro ha sido eliminado

Eliminemos los cuatro restantes con las siguientes consultas.

`postman`
`DELETE`
```
http://localhost:8000/api/specialities/BACKEND2
```

`postman`
`DELETE`
```
http://localhost:8000/api/specialities/ELECTRONICA2
```

`postman`
`DELETE`
```
http://localhost:8000/api/specialities/ANDROID2
```

`postman`
`DELETE`
```
http://localhost:8000/api/specialities/ALGORITMOS2
```

Actualizamos el navegador y vemos que solo han quedado los registros originales.

<p align="center">
	<img src="https://lh5.googleusercontent.com/K2Siw6VLJmR57R7UkU0exCmLh8W73kTQxT0jwNIgVss31LgJJoMXgHCriicEGJ2Kah9P0ls1-NhsaDX_jzh5dCSPYjaST_tp-W_96MAgV8emZP7GaLv08LLoExfzRveivGqiwxjr">
</p>

Con esto se ha finalizado el API Rest del modelo Speciality, podemos leer toda la coleccion asi como registros particulares, crear un nuevo registro, editar un registro existente y eliminar un registro existente. 


