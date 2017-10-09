# Creación de Servidor local

Ahora vamos a correr un servidor de forma local en nuestros computadores utilizando el framework express.

Para instalar esta dependencia ejecutamos en la terminal.

```
npm install express --save
```

Una vez instalado creamos un archivo con el nombre server.js en la raíz del directorio.

En este archivo copiamos el siguiente código

``` javascript
// Creación del servidor web 
var express =  require('express'); 
var server = express();

// Se corre el servidor en el puerto 8000
server.listen(8000, function() {
	console.log('El servidor esta escuchando en el puerto '+ 8000)
});

// Cuando exista una petición en el servidor  
server.get('/',function(req,res){
	res.send('Hola mundo');
});
```

Guardamos y luego en la terminal ejecutamos el código

```
node server
```

En la terminal obtendremos un mensaje de que el servidor esta escuchando en el puerto 8000. 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/escuchandoservidor.PNG">
</p>
  
En el navegador escribimos en la casilla de las url la dirección 

```
localhost:8000 
```

Con esto visualizaremos el mensaje envido en el navegador.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/holamundo.PNG">
</p>
 
Para cancelar la ejecución del servidor utilizamos las teclas ctrl + C

Con estas simples instrucciones ya hemos creado y probado un servidor, pero nosotros no queremos mostrar simples mensajes, sino páginas web, en la esta dirección podrás descargar una plantilla creada para estas semanas descárgala aquí.

Para visualizar el template solo abre en el navegador los archivos html de la carpeta views

```especialidades.html```
<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/especialidades.PNG">
</p>


```formulario.html```
<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/formulario.PNG">
</p>
  
Agregamos las carpetas en la raíz del proyecto

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/agregartemplate.PNG">
</p>
 
Ahora vamos a agregar un motor de templates que permitirá renderear archivos html cuando el navegador (cliente) lo requiera.

En esta ocasión utilizaremos swig, ejecutamos en la terminal.

```
npm install swig --save
```

Ahora agregamos este motor al proyecto agregando el siguiente código en el archivo server.js

``` javascript
// Integracion del motor de templates swig
var swig = require('swig');
server.engine('html',swig.renderFile);
server.set('view engine', 'html');
server.set('views', __dirname + '/views');
swig.setDefaults({cache: false});
```

Ahora cambiamos el comando send por el de render y enviamos la vista especialidades.html

```javascript
res.render('especialidades.html');
```

La localización de las vistas del proyecto han sido indicadas en la configuración del template.

Levatamos nuevamente el servidor con node server y actualizamos el navegador en la dirección localhost:8000

El resultado no será el mismo que se visualizó al descargar el proyecto, esto se debe a que los archivos estáticos aún no se encuentran direccionados.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/sinestaticos.PNG">
</p>
 
Agregamos la siguiente instrucción en el archivo server.js para direccionar los archivos estáticos

```javascript
server.use(express.static(__dirname + '/public'));
```

En la vistas especialidades.html cambiamos el direccionamiento de los archivos eliminando public

```html
<link rel="stylesheet" href="../public/css/bootstrap.min.css" >
<link rel="stylesheet" href="../public/css/main.css" >
<img class="card-img-top " src="../public/img/frontend.png" alt="Card image cap">
<script src="../public/js/jquery-3.1.1.slim.min.js" ></script>
<script src="../public/js/tether.min.js" ></script>
<script src="../public/js/bootstrap.min.js"></script>
```

Ahora solo serán de la siguiente manera

```html
<link rel="stylesheet" href=" /css/bootstrap.min.css" >
<link rel="stylesheet" href=" /css/main.css" >
<img class="card-img-top " src="/img/frontend.png" alt="Card image cap">
<script src=" /js/jquery-3.1.1.slim.min.js" ></script>
<script src=" /js/tether.min.js" ></script>
<script src=" /js/bootstrap.min.js"></script>
```

Detenemos y volvemos a correr el servidor y actualizamos el navegador y ahora ya podemos visualizar de manera correcta el template. 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/especialidades.PNG">
</p>
  
Si das click en el link al formulario nos dará error, porque aún no le hemos asignado una ruta.

Agregamos el siguiente código junto a la sección de rendereo anterior

```javascript
server.get('/formulario/',function(req,res){
	res.render('formulario.html');
});
```

Recuerda actualizar las rutas estáticas en la vista de formulario eliminando la palabra public
```html
<link rel="stylesheet" href="../public/css/main.css" >
```
Por

```html
<link rel="stylesheet" href=" /css/main.css" >
```

Y ambos archivos cambiaremos la dirección de referencia en el panel de navegación superior por el de las rutas asignadas en el archivo server.js

```html
<a class="nav-link" href="./especialidades.html">Especialidades</a> 
<a class="nav-link" href="./formulario.html">Formulario</a>
```

Por 

```html
<a class="nav-link" href="/">Especialidades</a>
<a class="nav-link" href="/formulario/">Formulario</a>
```

Detenemos y volvemos a correr el servidor y ahora si funciona correctamente el direccionamiento.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/formulario.PNG">
</p>
  
Hasta este punto hemos servido archivos estáticos al navegador, si leíste la introducción recordaras este gráfico.
 
<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/web_estatica.jpg">
</p>
 
1. El navegador web solicita la página estática. 
2. El servidor localiza la página. 
3. El servidor Web envía la página al navegador solicitante. 

Ahora voy a mostrarte como agregar información a la vista desde el servidor, vamos a crear un array de datos que contenga el nombre de cada una de las especialidades de hackspace y el nombre del archivo de su imagen correspondiente.
Copiamos y pegamos el siguiente código al inicio del archivo server.js

```javascript
var especialidades = [	
	{
		nombre: 'FRONTEND',
		imagen: 'frontend.png'
	},
	{
		nombre: 'BACKEND',
		imagen: 'backend.png'
	},
	{
		nombre: 'ELECTRONICA',
		imagen: 'electronica.png'
	},
	{
		nombre: 'ANDROID',
		imagen: 'android.png'
	},
	{
		nombre: 'ALGORITMOS',
		imagen: 'algoritmos.png'
	},
];
```

En la vista especialidades.js cambiaremos un poco el código con la sintaxis de swig, toda la documentación de este motor la encuentras [aquí](http://node-swig.github.io/swig-templates/)

Insertamos la sección de card dentro de un bucle

```html
{% for especialidad in especialidades %}
    <div class="card m-2 ">  
    …
    </div>
{% endfor %}
```

Cambiamos la dirección de la imagen 

```html
<img class="card-img-top " src="/img/frontend.png" alt="Card image cap">
```

Por 

```html
<img class="card-img-top " src="/img/{{especialidad.imagen }}" alt="Card image cap">
```

También el nombre de la especialidad

```html
<h4 class="card-title">Especialidad</h4>
```

Por

```html
<h4 class="card-title">{{ especialidad.nombre }}</h4>
```

Ahora serviremos la variable creada en el archivo server.js, en el comando render de la vista especialidades agregamos la variable y el nombre con el que será reconocido en la vista.

```javascript
res.render('especialidades.html', {  especialidades:especialidades  });
```

Detenemos y reiniciamos el servidor, luego actualizamos el navegador.

Lo obtenido es una tarjeta por cada una de las especialidades con los valores indicados en la variable creada en el servidor.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/buclefor.PNG">
</p>
 
Con esto hemos creado una página dinámica que puede cambiar su presentación con la información que se le brinda en el servidor.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/web_dinamica.jpg">
</p>
 
1. El navegador web solicita la página dinámica. 
2. El servidor web localiza la página y la envía al servidor de aplicaciones. 
3. El servidor de aplicaciones busca instrucciones en la página y la termina. 
4. El servidor de aplicaciones pasa la página terminada al servidor web. 
5. El servidor web envía la página finalizada al navegador solicitante. 

La interacción con base de datos la veremos la próxima semana. Los espero.
