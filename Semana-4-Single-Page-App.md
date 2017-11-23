# Single Page App

## Instalación de CORS

Para poder utilizar la API desde otra aplicación necesitamos CORS.

El Intercambio de Recursos de Origen Cruzado (CORS) es un mecanismo que utiliza encabezados adicionales HTTP para permitir que un user agent obtenga permiso para acceder a recursos seleccionados desde un servidor.
En la consola del repositorio instalamos una nueva dependencia

`consola`
```
npm install cors --save
```

Integramos la dependencia en el servidor.

`server.js`
```javascript
// REQUERIMIENTO DE MÓDULOS
...
var cors = require('cors');
//CONFIGURACIONES
...
//Configuración de cors
server.use(cors());
```

Subiremos los cambios a heroku

`consola`
```
git add .
```
```
git commit -m “add cors”
```
```
git push heroku master
```

Para comprobar que no hay errores abrimos la aplicacion.

`consola`
```
heroku open
```

<p align="center">
  <img src="https://lh6.googleusercontent.com/HAVBbJMT87Re-8FlV8kt94GBJ5_OYBYTK-BXGxYrSXUhgDLEUIHqFEYU_cbCaon2DT4KIyljlpUTO9elThRP1wfOrDdLW1gWPLLxQTqWr3cqRBwUCr8Gn_9cdlO16h3UiJWRrMoY">
</p>

En la semana 3 hicimos algunos cambios en los iconos de FRONTEND Y BACKEND, es momento de editarlos. 

Ejecutemos postman,Recuerda que tienes que estar autenticado como superusuario.

<p align="center">
  <img src="https://lh6.googleusercontent.com/zXqOj89Jp7vcBz2vepsu-YZbMMSEWw89EDUfuV-C8EgOLz1RsL9lZwZVeysV3s7ok_QFoUsKOiR5TX8LkP_Z4ZAnacZa3zW6VaxFVKf3XzygHib-ZBv56F_IJKAdP9OzB_l3heEU">
</p>

Haremos la siguiente petición, ya no al servidor local sino a nuestra aplicación en Heroku.

`postman`
`PUT`
```
https://trujillo-hackspace.herokuapp.com//api/specialities/FRONTEND
```

En `Body` vamos a enviar 1 propiedad:

* En la casilla Key agregamos `imagen` y en value `frontend.png`

<p align="center">
  <img src="https://lh5.googleusercontent.com/KmjkyDn8NIx1YhpFFko_86_bjX8_GrIU3PU5oeytppAMtqoXFlDqUGyOtMTcN65c--8QEfHT2OqJKtnwvsQE_dFZRR4EuOgBlaQAhFtsNNwdJKnMV6UQNfBJl_h82602OGAn9bJv">
</p>

Ahora para BACKEND

`postman`
`PUT`
```
https://trujillo-hackspace.herokuapp.com//api/specialities/BACKEND
```

En `Body` vamos a enviar 1 propiedad:

* En la casilla Key agregamos `imagen` y en value `backend.png`

<p align="center">
  <img src="https://lh6.googleusercontent.com/GNVxd9ei4Am7X9_O7YgyQZXrjCRepM4Q3G3xlo-Bbxuzoycyo248MvvOOtw4F4VuoiYKflYWJ2pDKohUByrKVImLqKZzzHFmsBuNnOIkA9odgMtWOdQzSeZf3mAZ1R9WIDevRv9e">
</p>

Puedes hacer más pruebas de la API Rest utilizando el servidor de heroku.

<p align="center">
  <img src="https://lh4.googleusercontent.com/bIWMtiN4INSULVtHmcwmn6jWV0R0JWGBV62o5tnPTBdnFHwsnT02l8L8N2kFIyww7Elk1oBx2WPNS8N3xLgiWg1Lpk3twT_Kxv_jFR8ZICwforgHFeDAA9heWIEuwiWS9gPsWGbB">
</p>

Ahora vamos a crear una single page app con Vue.js, en el siguiente [link](https://github.com/NestorPlasencia/hacksapce-spa/blob/master/app.html) puedes descargar el template sobre el cual consumiremos la información de la aplicación de heroku.

<p align="center">
  <img src="https://lh4.googleusercontent.com/FUDmExMhTIJZjmj-ZjJWIsUoiOXLqKhkXI91CQnu6ydlsVsn7gwissxdMPKYEUtlWev6YeBORb0JfBirZTPjtaMwtFDo1CDpp3FTE6rLXWiZ25r8tlbFZt50SmAFC_itRhq9RWCS">
</p>

Aquí vamos a consumir la API Rest de Usuarios para leer, crear, editar y eliminar usuarios.
 
## Listado de especialidades

El template viene con vue.js y axios los encontrarás en head, como scripts.

`app.html`
```html
<!-- Required Vue and Axios -->   
<script src="https://unpkg.com/vue@2.5.8/dist/vue.js"></script>
<script src="https://unpkg.com/axios/dist/axios.min.js"></script>
```

Con Vue vamos a crear una primera aplicación que permite visualizar todas las especialidades. 

Primero vamos a colocar el id `id="app_especialidad"` de la aplicación en el contenedor que posee el `Listado de Especialidades`

`app.html`
```html
<!-- Listado de Especialidades -->
<div id="app_especialidad" class="container pt-2 d-flex align-items-start flex-wrap justify-content-center">
... 
</div>
```

Con este id vamos a iniciar la aplicación con Vue, escribimos el siguiente código en la sección de `Aplicaciones en VueJS`

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
// Direccion de la aplicacion
var host = "https://trujillo-hackspace.herokuapp.com";
// Listado de especialidades
var app_especialidad = new Vue({
  el: '#app_especialidad',
  data: {
    host: host,
    especialidades: [
      {
        nombre: "FRONTEND", 
        imagen: "frontend.png"
      },
      {
        nombre: "BACKEND", 
        imagen: "backend.png"
      },
    ]
  }
})
</script>
```

La variable `host`, variara ya que colocaras la dirección de tu propia aplicación subida a heroku.

Para referenciar a los elementos html utilizamos el elemento `el` ubicando el id nombrado anteriormente, en data almacenamos la ruta de la aplicación en la propiedad `host`, además creamos un array de `especialidades` que servirá para probar las iteraciones en Vue.  

Para hacer una iteración en vue es muy similar a las realizadas con swig.

Para hacer un recorrido por todas las especialidades agregamos una etiqueta `<template>` donde colocamos la sentencia de un bucle for `v-for="especialidad in especialidades"`.

Para el atributo de la imagen utilizamos la siguiente sintaxis `v-bind:src="host +'/img/'+especialidad.imagen"` que concatena la dirección estática de la imagen en la aplicación de heroku.

Para los valores solo hay que encerrarlo entre dos llaves como lo hacíamos en swig `{{especialidad.nombre}}`.

`app.html`
```html
<!-- Listado de Especialidades -->
<div id="app_especialidad" class="container pt-2 d-flex align-items-start flex-wrap justify-content-center">
  <template v-for="especialidad in especialidades">
    <div class="card m-2 ">
    <img class="card-img-top " v-bind:src="host +'/img/'+especialidad.imagen" alt="Card image cap">
    <div class="card-block">
       <h4 class="card-title">{{especialidad.nombre}}</h4>
    </div>
    <ul class="list-group list-group-flush">
      <li class="list-group-item">Inscritos: 1</li>
      <li class="list-group-item">Primer Usuario</li> 
    </ul>
  </template>
</div>  
```

Abramos el archivo en el navegador.

<p align="center">
  <img src="https://lh5.googleusercontent.com/QqytrgD6mYmIUP1THZs-aSqE1w4-TzGxnsyRRVWFJl_gZM7QpsaTr2JLl8uL-heUVWwIicU_YJ3xxxuXbT3YO77fSbjcu61QsZClUAbiHvSiu6EeqYA0c904vBaO0mC-KL5xtaP1">
</p>

Ahora vamos a hacer una petición GET para traer las especialidades de nuestra API Rest, para esto utilizaremos la librería axios.

Primero dejamos vacío el array de especialidades, y crearemos un método (`methods`) llamado `cargar_especialidades` aquí instanciamos una función que permita hacer una petición a la API Rest de especialidades; en la variable `config`, creamos los headers necesarios para que la petición proceda de forma adecuada, al terminar de traer la data que esta nos la muestre en consola con `console.log(response.data);` . Recuerda que para obtener la información no necesitamos permisos de superusuario.

`app.html`
```html
<script>
// Direccion de la aplicacion
var host = "https://trujillo-hackspace.herokuapp.com";
// Listado de especialidades 
var app_especialidad = new Vue({
  el: '#app_especialidad',
  data: {
    host: host,
    especialidades: []
  },
  methods: {
    cargar_especialidades: function(){
      var config = {
        headers: {
         'Access-Control-Allow-Origin': '*',
         'Content-Type': 'application/json',
        }
      };
      axios.get(host+'/api/specialities',config)
      .then(function(response){
        console.log(response.data);      
      })
    }  
  }  
})
</script>
```

Nosotros necesitamos que esta función se ejecute al cargar el elemento, por ello en la propiedad `created` hacemos el llamado de esta función.

`app.html`
```html
<script>
...
// Listado de especialidades 
var app_especialidad = new Vue({
  el: '#app_especialidad',
  data: {
    host: host,
    especialidades: []
  },
  created: function(){
    this.cargar_especialidades();
  },
  methods: {
    cargar_especialidades: function(){
      ...
    }  
  }  
})
</script>
```

Actualizamos la aplicación en el navegador y vemos en la información en el developer tool (Ctrl + Shift + I)

<p align="center">
  <img src="https://lh6.googleusercontent.com/gpOC2VOSlIQbC9zKnXwwSrKuGm2bjl3KUnjp4W6IfX7TITooDdeTQ7WxZDV5997JUhiif_PjSGtHVez18faiYOr4hMZiLRqMGr-QbR1N4z9APbnnrIViH8624FHZaky2Ur1_3Z_E">
</p>

Ahora solo tenemos que actualizar la información de la data `especialidades` en aplicación `app_especialidad`.

`app.html`
```html
<script>
...
// Listado de especialidades 
var app_especialidad = new Vue({
  ...
  methods: {
    cargar_especialidades: function(){
      ...
      axios.get(host+'/api/specialities',config)
      .then(function(response){
        app_especialidad.especialidades = response.data;
      })
    }  
  }  
})
</script>
```

Con este pequeño cambio actualizamos el navegador y aparecerán las 5 especialidades con la información desde la API Rest.

<p align="center">
  <img src="https://lh5.googleusercontent.com/AQpfW_qRov4Aeh2Sdb1I_YzA8KijCuE8P_oKv-5rvVmvBc5s1ujjo3toFe10dxp2vVP9iCB0FyY4OEgCYhI4msfLKBgr8vbFwDAqNMznlnUXYz3veXEF6nthA-4U3dK3HUeQTW6H">
</p>

Ahora vamos a modificar el número de inscritos `{{especialidad.inscritos}}` y los usuarios inscritos.

Para los usuarios inscritos creamos otra etiqueta template que realizara una segunda iteración `v-for="usuario in especialidad.users"` para obtener los nombre de los usuarios `{{usuario.nombres}}`.

`app.html`
```html
<!-- Listado de Especialidades -->
<div id="app_especialidad" class="container pt-2 d-flex align-items-start flex-wrap justify-content-center">
  <template v-for="especialidad in especialidades">
    <div class="card m-2 ">
    <img class="card-img-top " v-bind:src="host +'/img/'+especialidad.imagen" alt="Card image cap">
    <div class="card-block">
       <h4 class="card-title">{{especialidad.nombre}}</h4>
    </div>
    <ul class="list-group list-group-flush">
      <li class="list-group-item">Inscritos: {{especialidad.inscritos}}</li>
        <template v-for="usuario in especialidad.users">
          <li class="list-group-item">{{usuario.nombres}}</li>
        </template>   
    </ul>
  </template>
</div>  
```

Recarguemos el navegador

<p align="center">
  <img src="https://lh4.googleusercontent.com/R6W4EE7w7t-s_2Hc1q-HV3Tyfq6qCanLXlxReG_izls-kQhCNtCn8bskkzCWAKOslA_ZRfulaHG5PVg_5OmGjHvZ1HbFPqv4Qlsu8kxBzPIqteHRewMfe5t0kZXWQ_klzqBtw8v5">
</p>

Ahora tenemos toda la información visualizada sobre las especialidades.

## Listado de usuarios

Primero vamos a colocar el id `id="app_usuario"` de la aplicación en el contenedor que posee el `Listado de Usuarios`

`app.html`
```html
<!-- Listado de Usuarios -->
<div id="app_usuario>
  ...
</div>  
```

Con este id vamos a iniciar la aplicación con Vue, escribimos el siguiente código en la sección de `Aplicaciones en VueJS`

Esta aplicación es muy similar a la anterior, con el siguiente codigo mostrará la información obtenida del API Rest de Especialidades.

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
...
// Listado de usuarios
var app_usuario = new Vue({
  el: '#app_usuario',
  data: {
    host: host,
    usuarios: []
  },
  created: function(){
    this.cargar_usuarios();
  },
  methods: {
    cargar_usuarios: function(){
      var config = {
        headers: {
          'Access-Control-Allow-Origin': '*',
          'Content-Type': 'application/json',
        }
      };
      axios.get(host+'/api/users',config)
      .then(function(response){
        console.log(response.data);
      })
    }
  },
})
</script>
```

<p align="center">
  <img src="https://lh4.googleusercontent.com/LSMH4Cf99Cn3COtHEmAZD5vEB4yj1p0LSuo06IvXLZHIUxububDjdvah5S1GVQXFrxAwtN73cpRrfc9Shnw0vIV0kljlD3FtJkPsCOBv82-EngYuqy3XGRnzS3hOCcrR84U0Lemd">
</p>

Ahora solo tenemos que actualizar la información de la data `usuarios` en aplicación `app_usuario`.

`app.html`
```html
<script>
...
// Listado de usuarios 
var app_usuario = new Vue({
  ...
  methods: {
    cargar_usuarios: function(){
      ...
      axios.get(host+'/api/users',config)
      .then(function(response){
        app_usuario.usuarios = response.data;
      })
    }  
  }  
})
</script>
```

Ahora vamos a modificar el número de inscritos `{{especialidad.inscritos}}` y los usuarios inscritos.

Para los usuarios inscritos creamos otra etiqueta template que realizara una iteración `v-for="usuario in usuarios"` para obtener los nombre de los usuarios `{{usuario.nombres}}`, lo mismo para el email, la especialidad y el username.

`app.html`
```html
<!-- Listado de Usuarios -->
<div id="app_usuario">
  ...
  <div class="container pt-2">
    <table class="table">
      ...
      <tbody>
        <template v-for="usuario in usuarios">
          <tr>
            <td>{{usuario.nombres}}</td>
            <td>{{usuario.email}}</td>
            <td>{{usuario.especialidad}}</td>
            <td>{{usuario.username}}</td>
            <th class="d-flex justify-content-around px-4" >
              <a>
                <i class="fa fa-pencil fa-lg" style="color: #2980b9; cursor:pointer;" aria-hidden="true"></i>
              </a>
              <a>
                <i class="fa fa-trash fa-lg"  style="color: #e74c3c; cursor:pointer;" aria-hidden="true"></i>
              </a>
              </th>
          </tr>
        </template>
      </tbody>
    </table>
  </div>
</div>  
```

Recarguemos el navegador

<p align="center">
  <img src="https://lh5.googleusercontent.com/ps8lWDRz1gZc4EpxiIoiOBf1qW8VzmyG-3EPDB1PYTIYCbCVYqxjTvOhhyepubyIr0wkEhbNvkzdVDQo7a7rMaVOWVJi-UKrdSn39pa-tkHOF8N5D5tnd26CXtULgdtUZqFj63fO">
</p>

Ahora tenemos toda la información sobre nuestros usuarios visualizada.

## Formulario

Primero vamos a colocar el id `id="app_form"` de la aplicación en el contenedor que posee el `Formulario`

`app.html`
```html
<!-- Formulario -->
<div id="app_form">
  ...
</div>  
```

Con este id vamos a iniciar la aplicación con Vue, escribimos el siguiente código en la sección de `Aplicaciones en VueJS`

Esta aplicación vamos a tener el control sobre el formulario y una tarjeta que se actualizara automaticamente, primero vamos a definir toda la data que vamosa a necesitar en esta aplicación.

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
...
// Listado de usuarios
var app_form = new Vue({
  el: '#app_form',
  data: {
    host: host,
    titulo: "Nuevo Usuario",
    nombres: "",
    email: "",
    especialidad: "FRONTEND",
    username: "",
    password: "",
    imagen: "frontend.png",
  },  
})
</script>
```

Coloquemos el título de la sección.

`app.html`
```html
<!-- Formulario -->  
<div id="app_form"> 
  <div class="container pt-2">
    <h4>{{titulo}}</h4>
  </div>
  ... 
<div> 
```

Para poder relacionar la información de los inputs vamos a crear un atributo llamado `v-model`

`app.html`
```html
<!-- Formulario -->  
<div id="app_form"> 
  ...  
  <div class="container pt-2 pb-4 d-flex justify-content-around">
    <form method="post" class="w-50">
      <div class="form-group ">
        <label for="example-text-input" class="col-2 col-form-label">Nombre:</label>
        <input class="form-control" id="nombres" name ="nombres" v-model="nombres" type="text" placeholder="Tu nombre y apellidos" id="example-text-input">
      </div>
      <div class="form-group ">
        <label for="example-email-input" class="col-2 col-form-label">Email:</label>
        <input class="form-control" id="email" name ="email" v-model="email" type="email" placeholder="email@dominio.com" id="example-email-input">
      </div>
      <div class="form-group ">
        <label for="example-select-input" class="col-2 col-form-label">Especialidad:</label>
        <select id="especialidad" name ="especialidad" v-model="especialidad" class="form-control" id="example-select-input" > 
            <option>FRONTEND</option>
        </select>
      </div>
      <div class="form-group ">
        <label for="example-select-input" class="col-2 col-form-label">Username:</label>
        <input class="form-control" id="username" name ="username" v-model="username" type="text" placeholder="Username" id="example-text-input">
      </div>
      <div class="form-group ">
        <label for="example-select-input" class="col-2 col-form-label">Contraseña:</label>
        <input class="form-control" id="password" name ="password" v-model="password" type="password" placeholder="" id="example-text-input">
      </div>
      ...
    </form>
    ...
  </div>
</div>  
```

Cambiamos la dirección de la imagen y cambiamos los valores de la tarjeta de resumen por los valores de la data de la aplicación.

`app.html`
```html
<!-- Formulario -->  
<div id="app_form"> 
  ...  
  <div class="container pt-2 pb-4 d-flex justify-content-around">
    ...
    <div class="card w-50 ml-4" style="height: 370px;"> 
      <div class="d-flex justify-content-center">
        <img class="card-img-top" v-bind:src="host +'/img/'+imagen" alt="Card image cap"> 
      </div>
      <ul class="list-group list-group-flush">
        <li class="list-group-item"><b>Especialidad: </b>&nbsp&nbsp  {{especialidad}} </li>
        <li class="list-group-item"><b>Nombres:      </b>&nbsp&nbsp  {{nombres}} </li>
        <li class="list-group-item"><b>Email:        </b>&nbsp&nbsp  {{email}} </li>
        <li class="list-group-item"><b>Useranme:     </b>&nbsp&nbsp  {{username}} </li>
      </ul>
    </div>
  </div>
</div>  
```

Recargamos el navegador, al momento de llenar el formulario la información se colocará automáticamente en la tarjeta de la derecha.

<p align="center">
  <img src="https://lh6.googleusercontent.com/g5EbUUzDkzgOKOPDK90FJzyEncU_T7yuEKQwuVA728E9009u6QQTrTbM39ppgZnacJCA_TRLZirJRuJ1yPc5X_04v6psuqpINBFixYBz6dYZ-WxOnnM3GO-6--HBVL_fCt5kswA2">
</p>

Ahora necesitamos listar las especialidades, agregamos la variable especialidades en la data de app_form

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
...
// Listado de usuarios
var app_form = new Vue({
  el: '#app_form',
  data: {
    ...
    especialidades : []
  },  
})
</script>
```

Esta data será llenada al momento de la petición GET a especialidades.

`app.html`
```html
<script>
...
// Listado de especialidades 
var app_especialidad = new Vue({
  ...
  methods: {
    cargar_especialidades: function(){
      ...
      axios.get(host+'/api/specialities',config)
      .then(function(response){
        app_especialidad.especialidades = response.data;
        app_form.especialidades = response.data;
      })
    }  
  }  
})
</script>
```

Ahora vamos a hacer una iteración en el listado de opciones en el input de especialidades.

`app.html`
```html
<!-- Formulario -->  
<div id="app_form"> 
  ...  
  <div class="container pt-2 pb-4 d-flex justify-content-around">
    <form method="post" class="w-50">
      ...
      <div class="form-group ">
        <label for="example-select-input" class="col-2 col-form-label">Especialidad:</label>
        <select id="especialidad" name ="especialidad" class="form-control" id="example-select-input" > 
          <template v-for="especialidad in especialidades">
            <option>{{especialidad.nombre}}</option>
          </template>    
        </select>
      </div>
      ...
    </form>
    ...
  </div>
</div>  
```

Actualizamos el navegador y las especialidades se encuentran listadas

<p align="center">
  <img src="https://lh4.googleusercontent.com/VhDjcrAsR60zvw_6t2OD3zEBV85vbMQ8s1c6IluK6VImR4c-wfnImOBWO5qwIikFSzDXcRjvdjcCjGR8eHXO4vqphzBh5g-POLQ9cDFwzZdulm7SdlUZ1wp6i-U19SobplX3qJTB">
</p>

Al cambiar de especialidad cambia el nombre en la tarjeta pero no la imagen, vamos a crear un función para crear esta funcionalidad.

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
...
// Listado de usuarios
var app_form = new Vue({
  el: '#app_form',
  data: {
    ...
  },
  methods:{
    escoger: function(){
      this.imagen = this.especialidad.toLowerCase() + '.png';
    }
  }  
})
</script>
```

Esta función debe ejecutarse al seleccionar una de las opciones del select con el atributo `v-on:change="escoger"`.

`app.html`
```html
<!-- Formulario -->  
<div id="app_form"> 
  ...  
  <div class="container pt-2 pb-4 d-flex justify-content-around">
    <form method="post" class="w-50">
      ...
      <div class="form-group ">
        ...
        <select id="especialidad" name ="especialidad" class="form-control" v-on:change="escoger" id="example-select-input" > 
          ...
        </select>
      </div>
      ...
    </form>
    ...
  </div>
</div>  
```

Recargamos el navegador y al escoger una especialidad la imagen cambia inmediatamente.

<p align="center">
  <img src="https://lh5.googleusercontent.com/IoR6RQg59PJEPGxLCFYyFJMI7anvVBKB3slQ1Lf8YOCoUP-0JIkQswGVvXo6WDJv6rOrkGXLmBJhaWEy3HEdfzeLWByvPCAOHHDZb8lPAsPfj6_14MM5eNYpEq4_79rJBkQtkWDC">
</p>

Si llenamos el formulario y damos en agregar, la página se recarga por ser su evento por defecto, en un single page app la información se actualiza sin tener que recargar el navegador, por ello vamos a anular esta función con `v-on:submit.prevent="submit"`.

`app.html`
```html
<!-- Formulario -->  
<div id="app_form"> 
  ...  
  <div v-on:submit.prevent="submit" class="container pt-2 pb-4 d-flex justify-content-around">
    <form  method="post" class="w-50">
      ...
    </form>
    <div class="card w-50 ml-4" style="height: 370px;"> 
     ...
    </div>
  </div>
</div>  
```

Esto ejecutará una función que solo nos dira que se esta ejecutando el submit.

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
...
// Listado de usuarios
var app_form = new Vue({
  el: '#app_form',
  data: {
    ...
  },
  methods:{
    ...
    submit: function(){
      console.log("Se ejecuta el metodo submmit");
    },
  }  
})
</script>
```

La sección de formulario sólo debe verse cuando se presiona el botón `+ Agregar` para ello vamos agregar la sentencia `v-if="mostrar"` a la sección que mostrará.

`app.html`
```html
<!-- Formulario -->
<div id="app_form" v-if="mostrar">
  ...
</div>  
```

Esta variable `mostrar` vamos a inicializarla en `false`.

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
...
// Listado de usuarios
var app_form = new Vue({
  el: '#app_form',
  data: {
    ...
    mostrar: false
  },
  ...
})
</script>
```

Cuando demos click al botón `+ Agregar` ejecutará la función `v-on:click="mostrar_formulario_agregar"`

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
<!-- Listado de Usuarios -->
<div id="app_usuario">
  <div  class="container pt-2 d-flex justify-content-between">
    <h4>USUARIOS</h4>
    <button v-on:click="mostrar_formulario_agregar" type="button" class="btn btn-primary">
      <i class="fa fa-plus" aria-hidden="true"></i>
      <span>&nbsp&nbsp Agregar</span>
    </button>
  </div>
</div>
</script>     
```

Agregamos esta función en los métodos de app_usuario.

`app.html`
```html
<script>
...
// Listado de usuarios 
var app_usuario = new Vue({
  ...
  methods: {
    ...
    mostrar_formulario_agregar: function(){
      app_form.mostrar = true;
      app_form.titulo = "Nuevo Usuario";
      app_form.nombres = "";
      app_form.email = "";
      app_form.especialidad = "FRONTEND";
      app_form.username = "";
      app_form.imagen = 'frontend.png';
    },
  }  
})
</script>
```

Actualizamos el navegador y comprobamos que inicialmente no aparece el formulario pero al dar click en  `+ Agregar` el formulario aparecerá.

Para ocultarlo cuando agreguemos el usuario (`AGREGAR`) o cancelemos la operacion (`CANCELAR`), utilizamos `v-on:click="agregar"` y `v-on:click="cancelar"` respectivamente.


`app.html`
```html
<!-- Formulario -->  
<div id="app_form"> 
  ...  
  <div class="container pt-2 pb-4 d-flex justify-content-around">
    <form method="post" class="w-50">
      ...
      <button v-on:click="agregar" class="btn btn-primary">AGREGAR</button>
      <button v-on:click="cancelar" class="btn btn-danger">CANCELAR</button>
    </form>
    <div class="card w-50 ml-4" style="height: 370px;"> 
      ...
    </div>
  </div>
</div>  
```

Agregamos estas funciones en los métodos de la app_form.

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
...
// Listado de usuarios
var app_form = new Vue({
  el: '#app_form',
  data: {
    ...
  },
  methods:{
    ...
    cancelar: function(){
      this.mostrar = false;
    },
    agregar: function(){
      this.mostrar = false;
    },
  }  
})
</script>
```

Bien hasta ahora hemos configurado la mayor parte de la single page app. 

## Agregar Usuario

Para las operaciones POST, PUT y DELETE, necesitamos autenticación, vamos a postman y copiamos el harder de `Authorization`

<p align="center">
  <img src="imagen">
</p>

En la función `agregar` de los métodos de `app_form` configuramos la `Authorization` con el token generado en Postman.

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
...
// Listado de usuarios
var app_form = new Vue({
  el: '#app_form',
  data: {
    ...
  },
  methods:{
    ...
    agregar: function(){
      this.mostrar = false;
      axios.defaults.headers.common['Authorization'] = 'Basic TmVzdG9yUGxhc2VuY2lhOjEyMzQ1Ng==';
    },
  }  
})
</script>
```

Recolectamos la información del formulario y lo unimos en un objeto `data`. realizamos la petición POST a axios, dándole esta data, cuando el usuario haya sido agregado tenemos que actualizar la información de usuarios y especialidades con las funciones `especialidades con app_usuario.cargar_usuarios();` y `app_especialidad.cargar_especialidades();` respectivamente.

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
...
// Listado de usuarios
var app_form = new Vue({
  el: '#app_form',
  data: {
    ...
  },
  methods:{
    ...
    agregar: function(){
      this.mostrar = false;
      axios.defaults.headers.common['Authorization'] = 'Basic TmVzdG9yUGxhc2VuY2lhOjEyMzQ1Ng==';
      var data =  {
        nombres: this.nombres,
        email: this.email,
        especialidad: this.especialidad,
        username: this.username,
        password: this.password,
      };
      axios.post( host +'/api/users',data)
      .then(function(response){
        app_usuario.cargar_usuarios();
        app_especialidad.cargar_especialidades();
      })
    },
  }  
})
</script>
```

Actualizamos el navegador, llenemos el formulario y veamos cómo se agrega automáticamente la información en los listados.

<p align="center">
  <img src="https://lh4.googleusercontent.com/34ckbKmU6EsDJ0lhD3vB5N1PlgBkERF4_D1Jd78KuIY78xPyts8VbgnRzTVPncmXBbXHlzjv8MMqAZLSna2_W3nyQg0pa8bZOGmmy4asYYKaad5zr3ziFeQo2cI60LXpEsfa_NW1">
</p>

<p align="center">
  <img src="https://lh4.googleusercontent.com/5W_pkeaUEqYfBIUS5FKqqyhwPNuc1AtnZmnswcBT9hHsfFe-iyDh2E5HcpP3CDNE_SVixKcYM-_cW30a0yKr0yMQMtxCaGoxI1by43T9rAFDL_HThYLy_ayYfjJk3KSYDkqkRmjV">
</p>

## Editar Usuario

Cuando queramos editar el botón de `AGREGAR` tiene que cambiar de nombre a `EDITAR`, en `data` de `app_form` agregamos la variable `titulo_boton` con valor inicial `AGREGAR`. Además de almacenar el username activo antes de ser modificado, para poder ser utilizado en la petición `PUT`.

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
...
// Listado de usuarios
var app_form = new Vue({
  el: '#app_form',
  data: {
    ...
    titulo_boton: "AGREGAR",
    old_username: "",
  },
  ...
})
</script>
```

En el html vamos a colocarlo como variable el texto del botón.

`app.html`
```html
<!-- Formulario -->  
<div id="app_form"> 
  ...  
  <div class="container pt-2 pb-4 d-flex justify-content-around">
    <form method="post" class="w-50">
      ...
      <button v-on:click="agregar" class="btn btn-primary">{{titulo_boton}}</button>
      <button v-on:click="cancelar" class="btn btn-danger">CANCELAR</button>
    </form>
    <div class="card w-50 ml-4" style="height: 370px;"> 
      ...
    </div>
  </div>
</div>  
```

En la tabla de usuarios, hay un icono para editar agreguemos la función `v-on:click="mostrar_formulario_editar(usuario)"` y para el icono de eliminar `v-on:click="eliminar(usuario)"` estas funciones pasan como parámetro el usuario al cual se le realiza el click.

`app.html`
```html
<!-- Listado de Usuarios -->
<div id="app_usuario">
  ...  
  <div class="container pt-2">
    <table class="table">
      <thead class="thead-default">
        ...
      </thead>
      <tbody>
        <template v-for="usuario in usuarios">
          <tr>
            ...
            <th class="d-flex justify-content-around px-4" >
              <a v-on:click="mostrar_formulario_editar(usuario)">
                <i class="fa fa-pencil fa-lg" style="color: #2980b9; cursor:pointer;" aria-hidden="true"></i>
              </a>
              <a v-on:click="eliminar(usuario)">
                <i class="fa fa-trash fa-lg"  style="color: #e74c3c; cursor:pointer;" aria-hidden="true"></i>
              </a>
            </th>
          </tr>
        </template>        
      </tbody>
    </table>
  </div>
</div>  
```

Ahora vamos a crear la función `mostrar_formulario_editar` como un método de usuarios.

`app.html`
```html
<script>
...
// Listado de usuarios 
var app_usuario = new Vue({
  ...
  methods: {
    ...
    mostrar_formulario_editar: function(usuario){
      app_form.mostrar = true;
      app_form.titulo_boton = "EDITAR";
      app_form.titulo = usuario.nombres;
      app_form.nombres = usuario.nombres;
      app_form.email = usuario.email;
      app_form.especialidad = usuario.especialidad;
      app_form.username = usuario.username;
      app_form.imagen = usuario.especialidad.toLowerCase() + '.png';
      app_form.old_username = usuario.username;
    },
  }  
})
</script>
```

En esta misma app en la función `mostrar_formulario_agregar` agregamos una actualizacion, que el `titulo_boton` sea nuevamente `AGREGAR`

`app.html`
```html
<script>
...
// Listado de usuarios 
var app_usuario = new Vue({
  ...
  methods: {
    ...
    mostrar_formulario_agregar: function(){
      ...
      app_form.titulo_boton = "AGREGAR";
    },
  }  
})
</script>
```

En esta función actualizamos toda la data de la app_form haciendo que al dar click toda esta informacion se muestre en la sección formulario lista para ser editada.

<p align="center">
  <img src="https://lh3.googleusercontent.com/sVs3fdoItaLd7aKCXCKo16uwTVcv3dOAl8YkeNdB9GameYI_9AbNggsNrxeJiqaoIhnLvtx1Y-ujliuIs_vFdazcb2NVyx8SeSp8T5zeCfJ1SfI503uIdvo1DwuMFyisDqLr6Pak">
</p>

Ahora tenemos que modificar la función agregar, del botón del formulario para que cuando esté en modo `EDITAR` haga un petición `PUT`, mientras que cuando esté en modo `AGREGAR` haga una petición `POST`

`app.html`
```html
<!-- Aplicaciones en VueJS -->
<script>
...
// Listado de usuarios
var app_form = new Vue({
  el: '#app_form',
  data: {
    ...
  },
  methods:{
    ...
    agregar: function(){
      ...
      if(this.titulo_boton == "AGREGAR" ){
        axios.post( host +'/api/users',data)
        .then(function(response){
          app_usuario.cargar_usuarios();
          app_especialidad.cargar_especialidades();
        })  
      }
      if(this.titulo_boton == "EDITAR"){
        axios.put( host +'/api/users/'+ this.old_username,data)
        .then(function(response){
          app_usuario.cargar_usuarios();
          app_especialidad.cargar_especialidades();
        })  
      }
    },
  }  
})
</script>
```

Vamos a `Editar` a `Carlos Plasencia` cambiándole de `nombre` y de `especialidad`

<p align="center">
  <img src="https://lh4.googleusercontent.com/NXGta4Szyei_IzR5ejf8xKm-XBzneARcgKnhPjzexZnzGDZUHeJu2AWvR2V6iHrzD3D0pLlQ5hO-9gBWEmouT00JfF3EJYaGHN85lG5knbWt076hlZ0wC3zJV5jj6F409tM70GO6">
</p>

<p align="center">
  <img src="https://lh4.googleusercontent.com/UteA8QnXMZbJr0YpL6xtTcSqeYF56P0xLKN9PYmpsDKhCWozI79OWLOBgVr9U83pNobMwhzzgnO1KwzDJhkkf6lo52AMzvr32ygByGOKvckSC0nIrjciTTNdq8KOB65OR_iEr99D">
</p>

Ahora solo nos queda eliminar usuarios.

## Eliminar Usuario

Aquí solo vamos a programar la función `eliminar(usuario)` en la app_usuarios.

`app.html`
```html
<script>
...
// Listado de usuarios 
var app_usuario = new Vue({
  ...
  methods: {
    ...
    eliminar: function(usuario){
      axios.defaults.headers.common['Authorization'] = 'Basic TmVzdG9yUGxhc2VuY2lhOjEyMzQ1Ng==';
      var config = {
          headers: {
            'Access-Control-Allow-Origin': '*',
            'Content-Type': 'application/json',
          },
      };
      axios.delete(host+'/api/users/' + usuario.username,config)
      .then(function(response){
        app_usuario.cargar_usuarios();
        app_especialidad.cargar_especialidades();
      })
    } 
  }  
})
</script>
```

Recarga el navegador da click en el tacho de basura de un usuario y mira como desaparece de las vistas.

Yo elimine a `Luis Jose`

<p align="center">
  <img src="https://lh3.googleusercontent.com/BMCG7Rm9eoygUzNGfdfov941PyVu-NHs3nptKgxm8wNRbo39X_B59CSen6anUVf6yn-sKDEln3P3ppXCicLo8ynGy5UkwDzAWBOYSILTyDY_iaCeE6ONIj7R5VY4swrdr3r7nyNK">
</p>

De esta forma hemos creado una aplicación ajena al proyecto anterior que consume y permite modificar nuestra base de datos gracias a axios de una forma reactiva con Vue.js.