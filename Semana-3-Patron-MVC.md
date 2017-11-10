# Modelo vista controlador (MVC)

Modelo Vista Controlador (MVC) es un estilo de arquitectura de software que separa los datos de una aplicación, la interfaz de usuario, y la lógica de control en tres componentes distintos.

Se trata de un modelo muy maduro y que ha demostrado su validez a lo largo de los años en todo tipo de aplicaciones, y sobre multitud de lenguajes y plataformas de desarrollo.

El Modelo que contiene una representación de los datos que maneja el sistema, su lógica de negocio, y sus mecanismos de persistencia.

La Vista, o interfaz de usuario, que compone la información que se envía al cliente y los mecanismos interacción con éste.

El Controlador, que actúa como intermediario entre el Modelo y la Vista, gestionando el flujo de información entre ellos y las transformaciones para adaptar los datos a las necesidades de cada uno.
 
### El modelo es el responsable de:

* Acceder a la capa de almacenamiento de datos. Lo ideal es que el modelo sea independiente del sistema de almacenamiento.
* Define las reglas de negocio (la funcionalidad del sistema). Un ejemplo de regla puede ser: "Si la mercancía pedida no está en el almacén, consultar el tiempo de entrega estándar del proveedor".
* Lleva un registro de las vistas y controladores del sistema.
* Si estamos ante un modelo activo, notificará a las vistas los cambios que en los datos pueda producir un agente externo (por ejemplo, un fichero por lotes  que actualiza los datos, un temporizador que desencadena una inserción, etc.).
 
### El controlador es responsable de:

* Recibe los eventos de entrada (un clic, un cambio en un campo de texto, etc.).
* Contiene reglas de gestión de eventos, del tipo "SI Evento Z, entonces Acción W". Estas acciones pueden suponer peticiones al modelo o a las vistas. Una de estas peticiones a las vistas puede ser una llamada al método "Actualizar()". Una petición al modelo puede ser "Obtener_tiempo_de_entrega ( nueva_orden_de_venta )". 
 
### Las vistas son responsables de:

* Recibir datos del modelo y los muestra al usuario.
* Tienen un registro de su controlador asociado (normalmente porque además lo instancia).
* Pueden dar el servicio de "Actualización()", para que sea invocado por el controlador o por el modelo (cuando es un modelo activo que informa de los cambios en los datos producidos por otros agentes).
 
El flujo que sigue el control generalmente es el siguiente:

<p align="center">
	<img src="https://lh6.googleusercontent.com/MvBsUQ5LR0RHJw7HMyvbXLc6UejpV4D8vG63t05phpaWoL3pBibJoIxb2vUjPOr80LrQ5aRQPGt3QKOKtpu56jvSa-ZNDcjf_1aS2NoMaipT_0-ZIke6Urch5RTp1qEtsiy4_qOk">
</p>
 
1. El usuario interactúa con la interfaz de usuario de alguna forma (por ejemplo, el usuario pulsa un botón, enlace, etc.)
2.  El controlador recibe (por parte de los objetos de la interfaz-vista) la notificación de la acción solicitada por el usuario. El controlador gestiona el evento que llega, frecuentemente a través de un gestor de eventos (handler) o callback.
3. El controlador accede al modelo, actualizándose, posiblemente modificándolo de forma adecuada a la acción solicitada por el usuario (por ejemplo, el controlador actualiza el carro de la compra del usuario). Los controladores complejos están a menudo estructurados usando un patrón de comando que encapsula las acciones y simplifica su extensión.
4. El controlador delega a los objetos de la vista la tarea de desplegar la interfaz de usuario. La vista obtiene sus datos del modelo para generar la interfaz apropiada para el usuario donde se refleja los cambios en el modelo (por ejemplo, produce un listado del contenido del carro de la compra). El modelo no debe tener conocimiento directo sobre la vista. Sin embargo, se podría utilizar el patrón Observador para proveer cierta indirección entre el modelo y la vista, permitiendo al modelo notificar a los interesados de cualquier cambio. Un objeto vista puede registrarse con el modelo y esperar a los cambios, pero aun así el modelo en sí mismo sigue sin saber nada de la vista. El controlador no pasa objetos de dominio (el modelo) a la vista aunque puede dar la orden a la vista para que se actualice. Nota: En algunas implementaciones la vista no tiene acceso directo al modelo, dejando que el controlador envíe los datos del modelo a la vista.
5. La interfaz de usuario espera nuevas interacciones del usuario, comenzando el ciclo nuevamente.

## Reorganización del proyecto (MVC)

El proyecto ya tiene por separado sus modelos, y vistas pero no tiene en su estructura una carpeta para los controladores.

Asi que vamos a crear la carpeta controllers y dentro un archivo llamado main.js.

`estructura del proyecto`
```
hackspace
└─controllers
	main.js
```


En este archivo vamos a extraer todas las peticiones del archivo server.js, ya que estas son las encargadas del flujo de la información y componen al controlador de nuestra aplicación. Con esto nuestro archivo server.js estará mejor estructurado y solo con lo necesario para iniciar y configurar el servidor.

`controllers/main.js`
```javascript
// PETICIONES

// Cuando exista una petición en el servidor  
server.get('/',function(req,res){
	...
});

// Creación de una instancia mediante valores en url
server.get('/agregar/:nombre/:imagen/',function(req,res){
	...
});

// Creación de una instancia mediante valores en url
server.get('/agregar/:nombre/:imagen/',function(req,res){
	...
});

// Peticion get del formulario
server.get('/formulario/',function(req,res){
	...
});

// Peticion post del formulario
server.post('/formulario/',function(req,res){
	...
});

```

Los requerimientos para este nuevo archivo son, express, bycript, y los modelos (speciality y user)

`controllers/main.js`
```javascript
'use strict'

//REQUERIMIENTOS

var express = require('express');
var bcrypt = require('bcrypt');

//Requerimiento de modelo speciality
var Speciality = require('../models/speciality');

//Requerimiento de modelo user
var User = require('../models/user');

//PETICIONES
...  
```


Para poder usar estas peticiones como rutas usaremos router que es parte express. router en un manejador de rutas que nos permitirá exportar las peticiones y ser usadas en cualquier parte del proyecto.


`controllers/main.js`
```javascript
'use strict'

//REQUERIMIENTOS

var express = require('express');
var router = express.Router();
...
//PETICIONES
...  

//EXPORTACION
module.exports = router;
```

Para las peticiones existe un cambio de estructura usando reouter, el ejemplo siguiente muestra este cambio

```javascript

ANTES 

// Cuando exista una petición en el servidor  
server.get('/',function(req,res){
	...
});

AHORA

// Cuando exista una petición en el servidor  
router.route('/')
	.get(function(req,res){
		....
	});
```


`controllers/main.js`
```javascript
...
// PETICIONES

// Cuando exista una petición en el servidor  
router.route('/')
	.get(function(req,res){
		...
	});

// Creación de una instancia mediante valores en url
router.route('/agregar/:nombre/:imagen/')
	.get(function(req,res){
		...
	});

// Creación de una instancia mediante valores en url
router.route('/agregar/:nombre/:imagen/')
	.get(function(req,res){
		...
	});

// Peticion get y post del formulario
router.route('/formulario/')
	.get(function(req,res){
		...
	})
	.post(function(req,res){
		...
	});

...

```

Con esta nueva estructura podemos unir las peticiones get y post del formulario.

Con esto ya hemos separado el código en Modelos, Vistas y Controladores

## Routes

Ahora vamos a crear una carpeta para reunir todas las rutas de las diferentes aplicaciones.

Creamos la carpeta routers con el archivo index.js

```
hackspace
└─routers
	index.js
```

Aquí importamos lo exportado en el controlador main y crearemos una función donde haremos que sea usado por el servidor, finalmente exportamos para ser utilizado en el servidor.

`controllers/main.js`
```javascript
'use strict'

//REQUERIMIENTOS
var router_main = require('../controllers/main.js');

//RUTEO
var routers = function(server) {
	server.use('/', router_main);
};

//EXPORTACION
module.exports = routers;
```

Finalmente pasamos el servidor del archivo server.js, importando así las rutas en el servidor, cabe notar que no se especificó el archivo index,.js, ya que node lo considera como archivo por defecto, asi que solo basta con indicarle la dirección de la carpeta. 

`server.js`
```javascript
// CONFIGURACIONES
...
// Importacion de rutas
require('./routers')(server);
```

El proyecto quedara estructurado de la siguiente manera.

`estructura del proyecto`
```
hackspace
├─controlers
│   main.js
├─models
│   speciality.js  
│   user.js		     
├─node_modules
├─public
│   ...
├─routers
│   index.js
└─views
    especialidades.html
    formulario.html
  package.json	
  server.js
``` 


Iniciamos el servidor con `node server` si la navegación es correcta, significa que las rutas `route('/').get` y `route('/formulario/').get` está funcionando correctamente.

Para comprobar la ruta `route('/agregar/:nombre/:imagen/').get` hacemos la siguiente petición en el navegador.

`navegador`
```
http://localhost:8000/agregar/ALGORITMOS2/algoritmos.png
```

<p align="center">
	<img src="https://lh4.googleusercontent.com/Yd89b73GfKdK5usrO5EQOnC-RJ5rI74NPxgVFijOEJlHQQ1sldSemfGBWyEUlIaJgbt5pyBAhxbCyt9ybHnwnAtToTDSUHmcOqR23b3scvGQs5yzBG4znRqzIDiObcNjREiH8JV1">
</p>

Con lo que se agregara una nueva especialidad, recuerda que el nombre no se puede duplicar.

Para comprobar la ruta `route('/query/').get` hacemos la siguiente petición en el navegador.

`navegador`
```
http://localhost:8000/query/?nombre=ANDROID2&imagen=android.png
```

<p align="center">
	<img src="https://lh6.googleusercontent.com/0rzbFV11yWda2JlrjGtgaCiCctCcafDQU-hp79uGE3is88ohEA2mWuiG4igUiJ4G5CQV-fN48nKbnJSwgLjkshChAC1GItmAh-mANvXDRjlcfx86rz3ZOLnnQY0m8EFT29tk3Jlr">
</p>

Finalmente para comprobar `route('/formulario/').post` llenamos el formulario con un nuevo usuario.


<p align="center">
	<img src="https://lh3.googleusercontent.com/b1Ez7G_Xq_PVyvsyeG4a8OLCROugiGZm-WLRyaYZzL7i4vpUTOUD1-RJByKGfN9ybh-_HYDNt0L1tStjTb631xmP8eZ7F1CIm7suSBpqZ_BSiABvtBqBkOoY0XYGGyGXnJcU4Ue_">
</p>

<p align="center">
	<img src="https://lh6.googleusercontent.com/cmDWHCJkdBDXq57CtF3Tj7EI1H0-7w9SEmnt9dAjYJc9gcADhUBjoeO9HghFD47eHmS-cJwMuWo4_ZkqrF6yCrJOP4XxTnW4Ngk9K2Z3CYYyDvgfc0CWFa_cA09RYTyLhtEVSAjZ">
</p>

Finalmente para comprobar la incorporación del nuevo usuario y la seguridad vamos a la consola de mongo.

`consola mongo`
```
use hackspeace
```

Listado de usuarios

`consola mongo`
```
db.users.find().pretty()
```

<p align="center">
	<img src="https://lh6.googleusercontent.com/thntfcaRsKKTVBQYWeVF-RfUS_5zeHNoWYqEGe_BU3XBO0eyGZ1oK-01xNe1IR2M4zp-i2b0Nmeh9CFh8BLWRu10GoXprI0tjYUivq2btqeGaDHyDWrYAS6UQWCxs_54ZnEZmGMZ">
</p>

Comprobamos que la encriptación de la contraseña sigue funcionando.

`consola mongo`
```
db.specialities.find({nombre:"BACKEND"}).pretty()
```

<p align="center">
	<img src="https://lh5.googleusercontent.com/GDKhQbdW699pncnGtQEVGX4BFjhIkq-vcocDa8hrnX5N2uWrcafTGaL-1B_FbvLFIeXigD7Oq_iJMjil2muvY7V28dSNhtJjVW2kgvULEplQY3ZwmPMDBRsCX3-lj6fqeJAHl9SA">
</p>

Vemos que si ha sido incorporado. Con esto hemos reestructurado el proyecto y comprobado que sigue funcionando correctamente.
