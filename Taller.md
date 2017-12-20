## Inicialializar un proyecto de Node

Para crear un proyecto con Node JS necesitamos crear una carpeta que la contendrá. Ejecutamos el siguiente comando en la terminal.

`consola`
```
mkdir hackspace
```

Este comando crea un directorio o carpeta con el nombre hackspace, si deseas puedes cambiar este nombre.

Ahora ingresaremos a este directorio con el comando cd.

`consola`
```
cd hackspace
```

Una vez situados en la carpeta ejecutamos el comando de npm init.

`consola`
```
npm init
```

A continuación se pedirá brindar cierta información sobre el proyecto, pueden colocar lo que ustedes gusten. 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/package.PNG">
</p>

Esta información creará un archivo en la carpeta de nombre package.json.

Para terminar añade la carpeta del proyecto a Sublime Text.

La carpeta la podrás encontrar siguiendo la dirección que aparece en tu carpeta, como por ejemplo en la imagen superior 

`explorador de archivos`
```
C:\Users\Nestor\hackspace
```

Arrastra la carpeta a sublime o ve en Sublime Text a File -> Open Folder y añádelo.
 
<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/sublimepackage.PNG">
</p>


## Servidor 

Continuando con las seciones en la carpeta creada en el apartado anterior, vamos a correr un servidor de forma local en nuestros computadores utilizando el framework express.

Para instalar esta dependencia ejecutamos en la terminal.

`consola`
```
npm install express --save
```

Una vez instalado, creamos un archivo con el nombre server.js en la raíz del directorio.

Puedes usar la consola con el comando touch

`consola`
```
touch server.js
```

Lo que veremos a continuación es la estructura que tiene el proyecto hasta el momento.

`Estructura del proyecto`
```
hackspace
└─node_modules
  package.json	
  server.js
```

En este archivo copiamos el siguiente código que crea y corre un servidor, el puerto  de comunicaciones 8000, además envía un mensaje al navegador cuando éste realice una petición.

`server.js`
``` javascript
// REQUERIMIENTO DE MODULOS

var express =  require('express');

//CONFIGURACIONES

// Creación del servidor web con express
var server = express();

// PETICIONES

// Cuando exista una petición en el servidor  
server.get('/',function(req,res){
	res.send('Hola mundo');
});

// INICIAR SERVIDOR

// Se corre el servidor en el puerto 8000
server.listen(8000, function() {
	console.log('El servidor esta escuchando en el puerto '+ 8000)
});
```

Como veras nuestro archivo server.js tiene 4 partes.

`server.js`
``` javascript
// REQUERIMIENTO DE MODULOS
...
// CONFIGURACIONES
...
// PETICIONES
...
// INICIAR SERVIDOR
...
```

Se recomiendo mantener este orden para evitar errores.

Guardamos y luego ejecutamos el código en la terminal.

`consola`
```
node server
```

En la terminal obtendremos un mensaje que el servidor esta escuchando en el puerto 8000. 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/escuchandoservidor.PNG">
</p>
  
En el navegador escribimos en la casilla de las url la dirección 

`navegador`
```
localhost:8000 
```

Con esto visualizaremos el mensaje envido en el navegador.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/holamundo.PNG">
</p>
 
Para cancelar la ejecución del servidor utilizamos las teclas Ctrl + C

Con estas simples instrucciones ya hemos creado y probado un servidor.


## mLab

MongoDB, muchas veces mongoDB no logra instalarse correctamente y puede ser frustrante el no poder continuar con el proyecto por eso traemos una alternativa si no lograste instalarlo. Su nombre es [mLab](https://mlab.com/)

Primero create una cuenta [aqui](https://mlab.com/signup/)

<p align="center">
	<img src="https://lh3.googleusercontent.com/KQs-nTwuhGmgSzwzIG0xOInMcw8pP75991Re5UkOlgkJdqJp2LLD2l758Wxrj7h1CU_T04t5vz4Wcdk04UQBVStimdJDCZQID8f1b1waBhhDmiB_On1Y20Aw0K4UekIiUV-4Fq6x">
</p>

Luego verifica tu email, con eso podrás crear un base de datos.

<p align="center">
	<img src="https://lh4.googleusercontent.com/df6S1Fow19dsBQNmntOoNYLabp9WFFBCi3pOlg715VxhogJZhRxhFmpgMBIBdqpHrFi_ZQ02ueQIfg1pMZHU8zpP6VyzC5xpwdxLDLf1VtRPMuOWh8JLBSQdujTrgbWlNR3mvbH4">
</p>

Escoge un proveedor, de preferencia el de amazon, y el plan gratuito.

<p align="center">
	<img src="https://lh5.googleusercontent.com/7rail55aAlqeL6bsO7eZDNiMaOtjybDn7v6qXX_VbKVWeJN7kIP0B5hdPiFy2GnsVmrU4DUiYGtNP1NEIFb-MSYzP6i6vH69vwF5_iGwx32VTswFgEhpovy5D8uOy-y2Xn_do-rI">
</p>


Escoge una region

<p align="center">
	<img src="https://lh6.googleusercontent.com/uhl-ZEUDMhpl8Vrz-ufaeIsYXaKU7KSU6bucGOLx71VKICg37OBjJoWPK33_dIWPvfUvBBgpnyrTFx38XumKgJ9OuZXU9YEL_BrUOQtz0eIAZ2_Y_lxbJX6yizHwXnEO7RJ-TmW5">
</p>

Nombra a la base de datos.

<p align="center">
	<img src="imagen">
</p>

Con eso hemos creado una base de datos de mongo en la Nube.

<p align="center">
	<img src="https://lh4.googleusercontent.com/o2yVv9q32Kz5ayZPYKJJDUIgSO6nq2xdv7sb3MjhbQYrDGJYNa-XEL5cOV5qM_zQWgks2JpafsZnCmKq6NcCm0CG7WijPq3N_YlGArUE8j98GJRogDuMHvpOP45DkcoQoNwDoZS_">
</p>

Entra a la base de datos y te dira que debes crear un usuario. En la sección `Users` podrás agregar un usuario. 


<p align="center">
	<img src="https://lh5.googleusercontent.com/ez6zfxDpdx7VF5AucriXIoAjgFEGafx2GJMCI9DktDQfVAGMq6Y0waPH4b-nT0Trtt-Uq_zd0p1PKHmcg61wDoLAS3V6fZaZuZ1nuZYE0QTh596KtENRqbp8hbaFtcZjngSWIKOV">
</p>

Crea el nuevo usuario y anota el username ( <dbuser> ) y la contraseña ( <dbpassword> ).

<p align="center">
	<img src="https://lh6.googleusercontent.com/iOlPV27VZCdZdYsE_DRh2lyyb5MdUR_Pfa_Cunaq-nUB9b1nJRUgkqMXroi3eyHgzf4dQ0DFuYj7YDVsFLCvx8xLIMSUxwZ6CjylPFOMtzwoSL1_ihJFcc6XHb44UrOoJJvlZ5HF">
</p>


Ahora cuando enlaces la base de datos a mongoose ya no colocaras la dirección de localhost sino la siguiente. 

`especificación`
```
mongodb://<dbuser>:<dbpassword>@ds<projectnumber1>.mlab.com:<projectnumber2>/hackspace
```

### Nota: Todos los comandos realizados en la consola de mongo, tendrán que hacerse manualmente en tu cuenta de mLab.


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
mongoose.connect('mongodb://<dbuser>:<dbpassword>@ds<projectnumber1>.mlab.com:<projectnumber2>/hackspace', { useMongoClient: true });
mongoose.Promise = global.Promise;
```

El nombre de la base de datos va definido en la función connect, en este ejemplo será 'hackspace'

Si estas usando mLab la dirección sera la siguiente.

`especificación`
```
'mongodb://<dbuser>:<dbpassword>@ds<projectnumber1>.mlab.com:<projectnumber2>/hackspace'
```


## Creación de Modelos y Esquemas

Todo en mongoose inicia con un esquema, aquí es donde definimos la forma de la entidad y las propiedades dentro de esta.  

Cada esquema se asigna a una colección en MongoDB y define la forma de los documentos dentro de esa colección. 

Primero creamos una carpeta que contendrá nuestros modelos llamada models, y dentro de esta un archivo llamado datos.js

`estructura del proyecto`
```
hackspace
└─models
    register.js
```

En este archivo vamos a crear el esquema de un dato, con las siguientes consideraciones:

1. El título del esquema será registerSchema (es ingles por consideraciones de buenas prácticas).
2. Tendrá la propiedad de 'value' de tipo numérico que almacena el valor.
3. Tendrá la propiedad de 'created' de tipo fecha que almacena la fecha y la hora en la que la instancia ha sido creada, este valor también es almacenado por default.

`models/register.js`
```javascript
// Requerimiento de mongoose
var mongoose = require('mongoose');
var Schema = mongoose.Schema

// Definición del esquema
var registerSchema = new Schema({
	valor: {type: Number, default: 0},
	created: {type: Date, default: Date.now},
})
```

Cómo información general los tipos de esquemas permitidos son: Number, string, Date, Boolean, Mixed, Buffer, ObjectId, Array.

Para poder utilizar nuestro esquema definido anteriormente, lo que tenemos que hacer es convertirlo a un modelo donde lo podamos trabajar dentro de mongoDB, esto lo logramos con la función mongoose.model(), aquí le especificamos el nombre con el que este modelo será guardado como colección, es este caso 'register'.

Y para que este modelo pueda ser utilizado en otros archivos tenemos que exportarlo con module.exports.

`models/register.js`
```javascript
...  
// Convertimos a modelo y exportamos
module.exports = mongoose.model('register', registerSchema)
```


## API REST

Para que otros usuarios o aplicaciones móviles utilicen la información de nuestra base de datos necesitamos crear una API Rest.

Para entender el concepto te dejo el siguiente video.

##  ¿Que es una API Rest?

<p align="center">
	<a href="https://www.youtube.com/watch?v=wMwON-gwyVM" target="_blank"><img src="https://img.youtube.com/vi/wMwON-gwyVM/0.jpg"></a>
</p>

Primero creamos una nueva carpeta llamada api con un archivo speciality.js en ella.

```
hackspace
└─api
	register.js
```

En este archivo requerimos express y los modelos speciality & user. Y mediante exportamos todas las direcciones que crearemos para trabajar con la información de esta API Rest.


`api/register.js`
```javascript
//REQUERIMIENTOS

var express = require('express');
var router = express.Router();

//Requerimiento de modelo register
var Speciality = require('../models/register');

//OPERACIONES


//EXPORTACION
module.exports = router;
```


Creamos la carpeta routers con el archivo index.js

```
hackspace
└─routers
	index.js
```

Importamos este archivo dentro del archivo de indexación de routers.


`routers/index.js`
```javascript
//REQUERIMIENTO
var router_register = require('../api/register.js');

// RUTEO
var routers = function(server) {
	server.use('/api/', router_register);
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
router.route('/registers')
	.post(function(req,res){
		// valor de variables del body
		var value = req.body.valor;
		// Creacion de un nuevo registro de especialidad
		var registro = new Register({ 
			valor: valor, 
		})
		// Almacenamiento del registro en la base de datos
		registro.save(function(err) {
			if (err) {
				// Si hay un error al momento de guardar el registro 
				//nos muestra succes:false y cual fue el error 
				console.log(err);
				res.json({success:false,error:err});
			} else {
				// Si el registro se completo sin errores 
				// nos devuelve succes:true y el registro creado
				res.json({success:true,registro:registro});
			}
		})
	});
```


##  Creación de cuenta en Heroku

Heroku es una plataforma como servicio de computación en la Nube que soporta distintos lenguajes de programación, como  Ruby, Java, Node.js, Scala, Clojure y Python y PHP.

<p align="center">
	<img src="https://lh3.googleusercontent.com/6JoIIcRwaD7Ga7FypxAZi5EqdQfiy_mmED1T_4ypL7-sjaDRhy8RiKD_YSVCtY9x-5g5zM8dJQkcoRsW7cN08cRFFoDyD5f_n5BZle9UoAOwNU88xcZ7XQPMDJvBpQmMCyfj_pmr">
</p>

Primero vamos a crear una cuenta gratis en [heroku](https://signup.heroku.com/)

<p align="center">
	<img src="https://lh5.googleusercontent.com/TDkxwcOqBGZyDvtOseyrzxAuUlLDqmWp5gX1DnfTzMmsXIOdjxbdgXfw1pFYxTrJGpykqfL1atxxA8VuCoF6ygDxND0K_1UvLwlQGLjmcxua4d1x4qR7PFGO2fhjYdPbABrJk1cw">
</p>

Una vez confirmada la cuenta tendremos acceso al dashboard.

<p align="center">
	<img src="https://lh5.googleusercontent.com/B9tPTEhaitrJQXlrMQsjs1JJbYkFPydLw4_t1TBaxFRU9hh7NDSuhI9kwkpPi2o7dU4CByCZN28bxgPLJqdQ9Y3VAfioPxZTI_W_zOiNmUhNBoSi1QTMiRnAQH839JHHzUsDf-eo">
</p>

## Heroku CLI

Ahora vamos a instalar la consola de Heroku en nuestro proyecto.

[Aquí](https://devcenter.heroku.com/articles/heroku-cli) deberás buscar tu sistema operativo e instalarlo.

O instalarlo con línea de comandos desde la consola.

`consola`
```
npm install -g heroku-cli
```

Para comprobar que se encuentra instalado correctamente, vamos a ejecutar el siguiente comando.

`consola`
```
heroku --version
```

<p align="center">
	<img src="https://lh5.googleusercontent.com/Taxnis645osDDvZJuEBGe_Se2M0YTE3gyAgP7-UZGcoNNZdY4VO3NKj86I0SumuWV-IcjQnViVCrFPbG-NuIS6Hdu42PGDSN2b0q7-cu8RBhoGbRJG1x_3S2D9thJIc8fgFjk_r3">
</p>

## Configuraciones

Tenemos que agregar la versión de node al package.

`consola`
```
node -v
```

<p align="center">
	<img src="https://lh5.googleusercontent.com/Ctc3n5m1vI7zV6iVZ4V3DNU29iG3Zx5DjGwLmbAb2ddYzHcBiRtS1sEsQhfrp1iEth84LaUU9_UTi7-ZD_F8-CaNBmtg0C7fhyEfEarfPOuu_fkNGpzWS-g4_JmCeyDjfA1-W2Gk">
</p>

Agregamos esta versión en archivo package.json, como propiedad engines

`package.json`
```
{
...
  "description": "",
  "engines": {
    "node": "8.9.1"
  },
...
}
```

Ahora vamos a agregar el comando start, en los scripts del package.json

`package.json`
```
{
...
  "scripts": {
    ...
    "start": "node server.js"
  },
...
}
```

## Test de heroku en entorno local

Heroku nos permitirá seguir haciendo pruebas de modo local antes de actualizar el proyecto en la nube, pero hay que tener en cuenta que heroku usará sus propios puerto para levantar el servidor, para tener ambas opciones vamos a modificar el puerto en server.js

`server.js`
```javascript
// INICIAR SERVIDOR

// Se corre el servidor en el puerto 5000
server.listen(process.env.PORT || 5000, function() {
	console.log('El servidor esta escuchando en el puerto '+ 5000)
});
```
  
Ejecutamos el comando en consola y vamos al navegador.

`consola`
```
heroku local web
```

<p align="center">
	<img src="https://lh4.googleusercontent.com/jV2Ls3khZEpAF5y7Azf5SUMsG-pAUNlJruf2JJl9dN91lKTCiTGcBR3pj1wC6vmE8qCOvsUBwEKugEe5sb9YyzCGMtgjtojUgk1z8Ep5uqZElcOWGv_JMlbSsnGlYA6Kxdf5Rq1L">
</p>

`navegador`
```
http://localhost:5000/
```


## Deployment

Primero preparamos los archivos para subir al servidor, haciendo stage en el repositorio .

`consola`
```
git init
```

ahora vamos a crear un archivo que ignore la carpeta node modules, este archivo lleva por nombre gitignore.

`consola`
```
touch .gitignore
```

En este archivo vamos a copiar lo siguiente.

`.gitignore`
```
node_modules/*
```


`consola`
```
git add .
```

`consola`
```
git commit -m "subir a heroku"
```
Ponemos nuestras credenciales de heroku

`consola`
```
heroku login
```

Coloca email y password de tu cuenta de heroku

<p align="center">
	<img src="https://lh3.googleusercontent.com/aYrst_Ogq72xZR0yQ1MoIAwEjpGUGP6FMJqs_q_P2Zy_QTa_4AXB26NatnH1AkeimJoZBzsp-mDF7Nrfc2V3gUXZxfih0w4xBxh5NA1ozgzYiGSOrkKN4q1jLFDltRzvI9-DwWoi">
</p>

Ahora vamos a crear la app con

`consola`
```
heroku create
```

<p align="center">
	<img src="https://lh3.googleusercontent.com/elQkPncHr95ZVJ_kJirADiEPtT_Es63C7txg4vzBWMEY9LjRRU86FM9qvcsTKHR2sVyli_cRqtopLNXt2lPw-jIZyPhDBbkDwlXu5FpK-gi57545HZHktU39lssw4cTzVlZOOVIZ">
</p>

Heroku nos asigna un nombre aleatorio pero podemos colocarle uno que nosotros queramos

`consola`
```
heroku create <nombre de la app>
```

<p align="center">
	<img src="https://lh5.googleusercontent.com/Fx3K0IWTpX6jP63XRFaU3qMD9dcLpGncsmf4XiH9UW_WZn0fUUJ8fgfDwhb7dtezSmtc4f1368SeJEe5f9rfoxMLTwp_CAvNvPcnLUvY4xcMT1mohGaTi9OofsIv6U4xgcaanLOG">
</p>

Hay que enlazar nuestro repositorio a la app recién creada.

`consola`
```
heroku git:remote -a trujillo-hackspace
```

<p align="center">
	<img src="https://lh4.googleusercontent.com/wxsHbmJWuYyWHeEyMB9RgyipcyFQLme08ywl5airJIC6vbcM2N2xtKCwZcGRerQPvrMnsHz3Jsxy6soCco85Mv-euKdcVjw2p9CMTUQYnOdXJ_zgzH3jq_aDy86KFugDkvNwMDKU">
</p>

Ahora hay que subir los archivos al servidor.

`consola`
```
git push heroku master
```

Una vez finalizado la transferencia de archivos vamos a ejecutar.

`consola`
```
heroku open
```

 
Ahora en el navegador vemos el resultado, con esto tenemos tanto la base de datos como la aplicación en la nube. Comparte el link de tu web con quien gustes.


## Potenciometro

`Arduino`
```cpp

void setup() {
  
  Serial.begin(9600);
  while (!Serial) {
    ;
  }

}

void loop() {
  
    int pot = 0;
    int valor = analogRead(pot);
    Serial.println(valor);
}


```

`Arduino`
```cpp
#include <SPI.h>
#include <Ethernet.h>

byte mac[] = {
  0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED
};

IPAddress ip(192, 168, 0, 177);

EthernetClient client;

char server[] = "tallerhackspace.herokuapp.com";

unsigned long lastConnectionTime = 0;
const unsigned long postingInterval = 1000; 

void setup() {
  
  Serial.begin(9600);
  while (!Serial) {
    ;
  }

  delay(1000);

  if (Ethernet.begin(mac) == 0) {
    Serial.println("Configuracion DHCP Fallida");
    Ethernet.begin(mac, ip);
  }
}

void loop() {
  
  if (client.available()) {
    char c = client.read();
    Serial.write(c);
  }

  if (millis() - lastConnectionTime > postingInterval) {
    int pot = 0;
    int valor = analogRead(pot);    
    httpRequest(valor);
  }
}

void httpRequest(int valor) {

  client.stop();

  if (client.connect(server, 80)) {
 
    Serial.println("connectando...");
 
    String host = "tallerhackspace.herokuapp.com";
    String server = "https://tallerhackspace.herokuapp.com";
    String URL = "/api/registros/";
    String datos = "valor=" + String(valor);
    int cantidad = datos.length();
    String content =  "Content-Length:" +  String(cantidad);
     
    client.println("POST "+ URL +" HTTP/1.1");
    client.println("Host: " + host);
    client.println("Connection: close");
    client.println("User-Agent: Arduino/1.0");
    client.println("Content-Type: application/x-www-form-urlencoded");
    client.println(content);
    client.println();
    client.println(datos);
    client.println();
    lastConnectionTime = millis();
  } else {
    Serial.println("Conneccion fallida");
  }
}
```

`NodeMCU`
```cpp
#include <ESP8266HTTPClient.h>
#include <ESP8266WiFi.h>
#include <WiFiClientSecure.h>

const char* ssid = "Autonom0";
const char* password = "UPAO:2016";

WiFiClientSecure client;
//WiFiClient client;
WiFiServer server(80);

void setup()  {

  Serial.begin(115200);
  while (!Serial) {
    ;
  }

  Serial.println("Nos hemos conectado serialmente");

  Serial.print("Conectandose a red : ");
  Serial.println(ssid);
  WiFi.begin(ssid, password); 
  
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  
  Serial.println("");
  Serial.println("WiFi conectado");

  server.begin(); //Iniciamos el servidor
  Serial.println("Servidor Iniciado");
  Serial.println("Ingrese desde un navegador web usando la siguiente IP:");
  Serial.println(WiFi.localIP()); //Obtenemos la IP
  
}


void enviar_nube(String data) {
  long now;
  char host[] = "tallerhackspace.herokuapp.com";
  String URL = "/api/registros/";
  String datos = "valor=" + String(data);
  int longitud = datos.length();
  String content =  "Content-Length:" +  String(longitud);

  if (client.connect(host, 443)) {
    Serial.println("connected");

    Serial.println(URL);
    client.println("POST " + URL + " HTTP/1.1");
    client.print("Host: "); client.println(host);
    client.println("User-Agent: arduino/1.0");
    client.println("Connection: close");
    client.println("Content-Type: application/x-www-form-urlencoded");
    client.println(content);
    client.println("");
    client.println(datos);
    client.println("");
    int now = millis();
    while (millis() - now < 1500) {
      while (client.available()) {
        char c = client.read();
        //Serial.print(c);
      }  
    }
  }
}

void loop () {

    String dataString = "";
    int sensorValue = analogRead(A0); //Lectura del ADC 
    dataString += String(sensorValue);
    Serial.println(dataString);
    enviar_nube(dataString);
 
}
```

### READ

Esta es la operación más simple y se aplica a toda la colección specialities o a un registro en particular, con el método `get`

#### Toda la colección

`api/register.js`
```javascript
...
// OPERACIONES

// READ

// Operacion Read a toda la coleccion
router.route('/registros')
	.get(function(req,res){
		Register.find().sort({'created': -1}).limit(10)
		.then( function(registros) {
			// Servir coleccion  
			res.json(registros);
		})
	});
```

Esto es muy similar a la petición .get de formulario y la home, la diferencia está en que luego de encontrada los datos los devuelve en formato JSON con `res.json()`

Para probarlo vamos a instalar una aplicación que funcionara como aplicación externa y probar nuestras operaciones de API Rest.

## Visualizacion


`views/index.html`
```html
<!DOCTYPE html>
<html>
<head>
	<title></title>
</head>
<body>

<canvas id="myChart" width="200" height="600"></canvas>

<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/2.7.1/Chart.js"></script> 
<script src="https://unpkg.com/axios/dist/axios.min.js"></script>

<script>

var datos;

var canvas =  document.getElementById("myChart");

var ctx = canvas.getContext('2d');

setInterval(function () {
	cargar();
}, 100); 

function cargar () {

	var config = {
		headers: {
			'Access-Control-Allow-Origin': '*',
			'Content-Type': 'application/json',
		}
	};

	axios.get("https://tallerhackspace.herokuapp.com" +'/api/registros',config)
	.then(function(response){
		console.log(response.data);
		lista = response.data;
		datos = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0];
		for(i=0;i<lista.length;i++){
			datos[9-i] = lista[i].valor/1023*5;
		}
		dibujar();
	})
}

function dibujar(){
	var myChart = new Chart(ctx, {
		type: 'line',
		data: {
			labels: ["", "", "", "", "", "", "", "", "", ""],
			datasets: [{
				label: '# of Votes',
				data: datos,
				backgroundColor: [
					'rgba(255, 99, 132, 0.2)',
				],
				borderColor: [
					'rgba(255,99,132,1)',
				],
					borderWidth: 1
				}]
		},
		options: {
			responsive: true,
			maintainAspectRatio: false,
			animation: {
				duration : 0,
			},
			scales: {
				yAxes: [{
					display: true,
					ticks: {
						beginAtZero: true,
						steps: 10,
						stepValue: 5,
						max: 6
					}
				}]
			},
		}
	});
}

</script>
</body>
</html>
```

Ahora vamos a agregar un motor de templates que permitirá servir archivos html cuando el navegador (cliente) lo requiera.

En esta ocasión utilizaremos swig, ejecutamos en la terminal.

`consola`
```
npm install swig --save
```

Ahora, agregamos este motor al proyecto agregando el siguiente código en el archivo server.js, esto nos permitirá mostrar contenido html en el navegador, aquí también damos al servidor la dirección de donde se encuentran los templates (archivos html)

`server.js`
``` javascript
// REQUERIMIENTO DE MODULOS
...
var swig = require('swig');
...
// CONFIGURACIONES
...
// Integracion del motor de templates swig
server.engine('html',swig.renderFile);
server.set('view engine', 'html');
server.set('views', __dirname + '/views');
swig.setDefaults({cache: false});
```

Tener en cuenta que las partes de PETICIONES ( función server.get() ) e INICIAR SERVIDOR ( server.listen()) preferentemente queden en la parte inferior del código luego de todas las CONFIGURACIONES.

Ahora cambiamos el comando send por el de render y enviamos el template index.html

`server.js`
```javascript
// PETICIONES

// Cuando exista una petición en el servidor  
server.get('/',function(req,res){
	res.render('index.html');
});
```

La localización de los templates del proyecto han sido indicadas en la configuración del template.
