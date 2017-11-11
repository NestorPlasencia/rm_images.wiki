## Super Usuario

Un super usuario es aquel que tiene permisos especiales para realizar ciertas acciones, como por ejemplo tener permisos de modificar la base de datos mediante las operaciones de CREATE, UPDATE y DELETE.

Vamos a modificar el esquema del usuario y agregar la propiedad is_super con la bandera de `default:false`

`api/speciality.js`
```javascript
...
//Definición del esquema
var userSchema = new Schema({
	...
	is_super: {type: Boolean, default: false}
})
...

```

Vamos a crear mediante formulario a un nuevo usuario.

Riniciamos el servidor con `node server`. 

LLenamos el formulario

<p align="center">
	<img src="https://lh5.googleusercontent.com/_JWF4rIOMU7oHn9txXwds5xiUrBoA5hreWqz3R9IHiIQ2sj1FlwZKWQ5S63gJluf02jJn3z7hUK9V--sj6SO0LK81PMLzrXQXjW8KnS9CbN6_HTHq7MEeiCUGiB-U2F3zPJ7umNv">
</p>

Vamos a consultar en mongo, primero asegurate de estar usando la base de datos hackspace

`consola mongo`
```
use hackspace
```

`consola mongo`
```
db.users.find({username:"NestorPlasencia"}).pretty()
```


<p align="center">
	<img src="https://lh6.googleusercontent.com/3ktvShY5CnpyKdYxF0xg-SyqySRdaV9ZJZsZPuX3Kv27pFLHtuf80iprZumZ5-b9r-fzx2sIu5CsN4Eep1bx_h8Egh9jKb2743EJOs1qDQizbREUvGDuD-djJNjzk3tDxd6RcSyb">
</p>

Observamos que el nuevo usuario ya tiene la propiedad `is_super`, pero en falso para darle los permisos correspondientes vamos a modificar el valor de false por true, utilizamos en mongo el siguiente comando.


`consola mongo`
```
db.users.update({username:"NestorPlasencia"},{$set:{is_super:true}})
```

Volvemos a consultar

`consola mongo`
```
db.users.find({username:"NestorPlasencia"}).pretty()
```

<p align="center">
	<img src="https://lh4.googleusercontent.com/9mGMXfhKbv87FfexvHa07aBshRQC086Zz0_cCdbFzii9YflHt-UIg09U6ruyh0HycYB6_xWEohi9Pb-DKl40PtxIrZYe1r1NUF2WudtktYzXOhmyCd--rN2gmM5o14hEhu7vs6-k">
</p>

Ahora ya tenemos nuestro super usuario.	


## Middleware

Los middlewares son validaciones que se hacen al momento de realizar una petición en el cliente, antes que llegue al servidor.

Primero creamos la carpeta `middlewares` con un archivo js llamado `access.js`.

`estructura del proyecto`
```
hackspace
└─middlewares
	access.js
```

En este archivo vamos a requerir el modelo de usuario y el módulo bcrypt


`middlewares/access.js`
```javascript
'use strict'
// REQUERIMIENTOS

var bcrypt = require('bcrypt');
//Requerimiento de modelo user
var User = require('../models/user'); 

// VERIFICACION

var access = function(req,res,next){

}

// EXPORTACION

module.exports = access;
```

Esta función evalúa si el usuario tiene los permisos adecuados y que su usuario y contraseña son correctos, cuando está seguro de eso envía la sentencia next(), que permite que la petición llegue al servidor.

En la verificación haremos uso del username y password para validar y permitir el acceso a las operaciones. Estas variables las vamos a mandar inicialmente por el body. 


`middlewares/access.js`
```javascript
...
// VERIFICACION
var access = function(req,res,next){
	// Obtener variables de verificacion
	var username = req.body.username;
	var password = req.body.password;	
}
...
```

Buscamos al usuario.

`middlewares/access.js`
```javascript
...
// VERIFICACION
var access = function(req,res,next){
	...
	// Buscamos el usuario 
	User.findOne({username: username})
	.then(function(usuario){
		....
	})
}
...
```


Si el usuario no es encontrado nos dara un error diciendo que el usuario con el username indicado no existe.

```javascript
...
// VERIFICACION
var access = function(req,res,next){
	...
	// Buscamos el usuario 
	User.findOne({username: username})
	.then(function(usuario){
		if(usuario){
			
		}else{
			return res.json({success:false,error:"El usuario no existe."})
		}
	})
}
...
```

Si el usuario es encontrado, vamos a verificar que cuente con los permisos de superusuario, si no los tiene devolverá un error diciendo que el usuario no tiene los permisos adecuados.

`middlewares/access.js`
```javascript
...
// VERIFICACION
var access = function(req,res,next){
	...
	// Buscamos el usuario 
	User.findOne({username: username})
	.then(function(usuario){
		if(usuario){
			if(usuario.is_super == true){
				
			}else{
				return res.json({success:false,error:"El usuario no tiene permisos."})
			}
		}else{
			return res.json({success:false,error:"El usuario no existe."})
		}
	})
}
...
```

Si el usuario cuenta con los permisos adecuados vamos a validar que la contraseña sea válida. Para ello vamos a usar la función `compareSync` de `bcrypt` ; esta función encripta la contraseña dada y la compara con la que tiene almacenada en base de datos, si esto es válido devolverá la sentencia `next()` y permitirá el acceso de la petición al servidor.

`middlewares/access.js`
```javascript
...
// VERIFICACION
var access = function(req,res,next){
	...
	// Buscamos el usuario 
	User.findOne({username: username})
	.then(function(usuario){
		if(usuario){
			if(usuario.is_super == true){
				if(bcrypt.compareSync(password,usuario.password)){
					return next();
				}else{
					return res.json({success:false,error:"La contraseña es incorrecta."})	
				}	
			}else{
				return res.json({success:false,error:"El usuario no tiene permisos."})
			}
		}else{
			return res.json({success:false,error:"El usuario no existe."})
		}
	})
}
...
```

La función access nos ha quedado de la siguiente manera

`middlewares/access.js`
```javascript
...
// VERIFICACION
var access = function(req,res,next){
	// Obtener variables de verificacion
	var username = req.body.username;
	var password = req.body.password;	
	// Buscamos el usuario 
	User.findOne({username: username})
	.then(function(usuario){
		if(usuario){
			if(usuario.is_super == true){
				if(bcrypt.compareSync(password,usuario.password)){
					return next();
				}else{
					return res.json({success:false,error:"La contraseña es incorrecta."})	
				}	
			}else{
				return res.json({success:false,error:"El usuario no tiene permisos."})
			}
		}else{
			return res.json({success:false,error:"El usuario no existe."})
		}
	})
}
...
```
	

Para agregarla en las apis creadas solo hay que requerir al archivo y podremos usar la función `access` para validar nuestras operaciones.

Para que la función se ejecute luego de la petición en el cliente la colocamos antes de cada callback o función de las peticiones `post` `put` y `delete`

`api/speciality.js`
```javascript
//REQUERIMIENTOS
...
//Requerimiento de middleware access
var Access = require('../middlewares/access');   

//OPERACIONES
...
// CREATE
// Operacion Create en la coleccion
router.route('/specialities')
	.post(Access,function(req,res){
		...
	});

// UPDATE
// Operacion Update de un registro en particular
router.route('/specialities/:nombre')
	.put(Access,function(req,res){
		...
	});

// DELETE
// Operacion Update de un registro en particular
router.route('/specialities/:nombre')
	.delete(Access,function(req,res){
		...
	});
```


`api/user.js`
```javascript
//REQUERIMIENTOS
...
//Requerimiento de middleware access
var Access = require('../middlewares/access');   

//OPERACIONES
...
// CREATE
// Operacion Create en la coleccion
router.route('/users')
	.post(Access,function(req,res){
		...
	});

// UPDATE
// Operacion Update de un registro en particular
router.route('/users/:username')
	.put(Access,function(req,res){
		...
	});
// DELETE
// Operacion Update de un registro en particular
router.route('/users/:username')
	.delete(Access,function(req,res){
		...
	});
```

Vamos a comprobar el funcionamiento intentando modificar el logo a una especialidad.

Reiniciamos el servidor con `node server`

Vamos a hacer la siguiente petición. 

`postman`
`PUT`
```
http://localhost:8000/api/specialities/FRONTEND
```

En `Body` vamos a enviar 1 propiedad:

* En la casilla Key agregamos `imagen` y en value `electronica.png`

<p align="center">
	<img src="https://lh6.googleusercontent.com/eYQsQjMMYP5vetVndMMPQ5PopK7WmdAZMcfwKPRKJ9JtLP_XqbOswfHtBEQToM_YP3D2AUtAS-rrIJaKMgEANZcCCdS484xAsSJRsLys9WsfT4J1Qnc3oPYPUbqWwScNbt6s9sus">
</p>

Nos dirá que el usuario no existe.

Agreguemos la propiedad de username.

En `Body` vamos a enviar 2 propiedades:

* En la casilla Key agregamos `imagen` y en value `electronica.png`
* En la casilla Key agregamos `username` y en value `CarlosPlasencia`

<p align="center">
	<img src="https://lh5.googleusercontent.com/DyXPIO-Xd4jrHwkJ9UHzptm-Xo1yct7nASwk_CjJktBmja_0N0xmqPojbvaiF5tv35J1tdndBLhzKpIhSoD5I599OExHbrr_JvkRAaeIwH6vq5onAbUaRX6cbbdFX_xwFkX-HEYR">
</p>

Nos dirá que no tenemos permisos, ya que el superusuario es NestorPlasencia

Agreguemos este usuario y una contraseña errónea

En `Body` vamos a enviar 3 propiedades:

* En la casilla Key agregamos `imagen` y en value `electronica.png`
* En la casilla Key agregamos `username` y en value `NestorPlasencia`
* En la casilla Key agregamos `password` y en value `123`

<p align="center">
	<img src="https://lh4.googleusercontent.com/imda5ZtIHKdKPIg_FJvmsNNDbRuxdEOy0KnNO7r3618U3HYzGzXsL1rrGn4qah3BAr8ePOB2jmuvSOg5_q4SYq0AES63sG0SqHZ-FyecZGfpf5IpleBkcsQoWdBCEEceOG1pJdS5">
</p>

Nos indica que la contraseña es incorrecta.

Ahora vamos a colocar la contraseña correcta.

En `Body` vamos a enviar 3 propiedades:

* En la casilla Key agregamos `imagen` y en value `electronica.png`
* En la casilla Key agregamos `username` y en value `NestorPlasencia`
* En la casilla Key agregamos `password` y en value `123456`

<p align="center">
	<img src="https://lh6.googleusercontent.com/HMKKvhIoEzmNHwQGQmwTT3ZLOOL59j2PZbjWnmLMsQdk1NqA0WGz6WZDjc97TVwCbxZxmMhiFhI3M1PL7WjWEn8kfQ6DO4eBRX8_nKaNk5T_hcrmqKjNkHJg3-vpMLYYDO6bmdwr">
</p>

Ahora que ya hemos pasado todos los controles, hemos podido realizar la petición con éxito.

Pasar tu usuario y contraseña en texto plano es peligroso, ya que las peticiones son interceptadas, por eso existen métodos que permiten encriptar estos valores antes de ser enviados y desencriptados en la llegada al servidor, esto es conocido como Authorization.


## Authorization 

En postma hay una pestaña que dice `Authorization`

<p align="center">
	<img src="https://lh6.googleusercontent.com/2HH3-f_olRjpqiJYQhNlSDhsbWh7it6Y6Oj-0kkrsfUP5pjj58LkV7gS0nvPUUNWNB0oZJ8WFYdEEqzIlsj-wNfv5gTM0iPohuossBj8QxLUQxIBOCrqtPJfY1BGizXHwvMQNmMl">
</p>

En `Type` escogemos `Basic Auth` llenamos el formulario y presionamos `Update Request`

<p align="center">
	<img src="https://lh6.googleusercontent.com/vXtOzD3Y5fWLuJjzI3eQEQ6Qs1H2_rrefghClBEwweMU9lIjq22rps0cKs0sQxu4XhyDLm9H3sOluVO1XPATJhveMzcQiFK1xX_0RSHILGG46_IgT77kT1tA4YAJ0eqEzB5qsQ9A">
</p>

Eso genera un header con los valores de usuario y contraseña encriptados. Esto lo veremos si vamos a la pestaña `Headers`, las credenciales han sido encriptadas y colocadas en el header de `Authorization`.

<p align="center">
	<img src="https://lh3.googleusercontent.com/t_AyUIqd2jbdhuZbm1mgcW1ldUuhMtHrPwFCZ0pkdSMCp2K4m2EXYpf06V0UukcwkFUnCc1ipVgAkIpHOHC3XvgSwQh-5TZxtchU9KleH4824kKegmbsJRykmdTNfQnp-vU7ybrJ">
</p>

Eliminamos las propiedades creadas en el body y vamos a modificar el algoritmo del middleware access, para desencriptar el username y la contraseña.

`middlewares/access.js`
```javascript
...
// VERIFICACION
var access = function(req,res,next){
	var auth = req.headers['authorization'];
	if(auth){
		var tmp = auth.split(' ');   
		var buf = new Buffer(tmp[1], 'base64'); 
		var plain_auth = buf.toString();        
		var creds = plain_auth.split(':');
		var username = creds[0];
		var password = creds[1];
		// Buscamos el usuario 
		User.findOne({username: username})
		.then(function(usuario){
			...
		})
	}else{
		return res.json({success:false,error:"El contenido no esta disponible."})
	}
}
...
```

Vamos a cambiar el logo a otra especialidad 

Reiniciamos el servidor con `node server`

`postman`
`PUT`
```
http://localhost:8000/api/specialities/BACKEND
```

En `Body` vamos a enviar 1 propiedad:

* En la casilla Key agregamos `imagen` y en value `algotritmos.png`

<p align="center">
	<img src="https://lh6.googleusercontent.com/Vl3CFbs_RB0YrAgzUAbPrV0MMKNynfzkQ96d71VP9yszcylvLYU8DC9ma40YhZuQF7DAWD4uoz1cwGBaY0cS8ylw3HU-pXvgIBsL5U_mH88XdfaeQfWq6kKUsR20P7hIeKFi41n0">
</p>

La petición se concretó con éxito.

Vamos a verificar actualizando el navegador y comprobar el cambio de logos.

<p align="center">
	<img src="https://lh4.googleusercontent.com/dbEBa5Q6qV_x3rREg9Av6s9pGWufeKO8E7Qf31hXYz5pCmcjCwUPeLgbGx73jpoJP_kqJ2whKRYKJM5_5Qq1Z7Y4ZyTUao6P56XNc1Yh9A1udPDIB-Nyz6O4E3qWpAjuNKhcSQnk">
</p>



