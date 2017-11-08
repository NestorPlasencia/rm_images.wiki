# Almacenamiento y Consulta

## Consulta a una colección

Continuando con el ejemplo anterior ahora queremos mostrar en el template de especialidades ya no la información de una variable, sino la información que ahora estamos almacenado en nuestra base de datos.

Primero eliminamos la sección de variables, es decir el objeto creado en la primera semana.

`server.js`
``` javascript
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

En la petición de la home ('/'), hacemos la consulta a la colección Speciality.

```
Speciality.find()
```

Luego que la información ha sido obtenida, le damos el nombre de especialidades y servimos la información con res.render

`server.js`
```javascript
// PETICIONES

// Cuando exista una petición en el servidor  
server.get('/',function(req,res){
	Speciality.find()
	.then( function(especialidades) {
		res.render('especialidades.html', {  categorias:especialidades  });
	})
});
```

Detenemos y volvemos a correr el servidor y actualizamos el navegador.

## Ejecución de almacenamiento por petición

Ahora solo podremos visualizar el elemento que agregamos inicialmente.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/frontdb.PNG">
</p>

Hagamos otra instancia, esta vez con la especialidad de backend. Ejecutamos la siguiente dirección en el navegador.

`navegador`
```
http://localhost:8000/agregar/BACKEND/backend.png
```

Si todo sale correcto nos dirigirá a la home pero esta vez con dos especialidades. 

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/frontybackdb.PNG">
</p>

Agregamos los tres faltantes para completar la colección.

`navegador`
```
http://localhost:8000/agregar/ELECTRONICA/electronica.png
```

`navegador`
```
http://localhost:8000/agregar/ANDROID/android.png
```

`navegador`
```
http://localhost:8000/agregar/ALGORITMOS/algoritmos.png
```

Ahora ya podemos visualizar nuestras 5 categorías.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/todosdb.PNG">
</p>

## Consulta en MongoDB

En la consola de mongoDB si seguimos usando el comando `findOne` solo traerá uno, por ello utilizaremos el comando `find()` para obtener todos y el comando `pretty()` para una mejor visualización.

`consola mongo`
```
db.specialities.find().pretty()
```

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/todosdbconsola.PNG">
</p>

Genial ahora tenemos una colección completa en mongoDB y la estamos mostrando en un template.

Recuerdas aquel grafico del servidor con base de datos, vamos a repasarlo para entender todo lo que hemos avanzado.

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/web_base de datos.jpg">
</p>

1. El navegador web solicita la página dinámica. 
2. El servidor web localiza la página y la envía al servidor de aplicaciones. 
3. El servidor de aplicaciones busca instrucciones en la página. 
4. El servidor de aplicaciones envía la consulta al controlador de la base de datos. 
5. El controlador ejecuta la consulta en la base de datos.
6. La información requerida se devuelve al controlador. 
7. El controlador pasa la información al servidor de aplicaciones. 
8. El servidor de aplicaciones inserta los datos en una plantilla y luego pasa la página final al servidor web. 
9. El servidor Web envía la página finalizada al navegador solicitante. 


