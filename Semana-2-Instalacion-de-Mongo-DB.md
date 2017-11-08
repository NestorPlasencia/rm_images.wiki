# Instalación de Mongo DB

## ¿Qué es MongoDB?

MongoDB es una base de datos orientada a documentos. Esto quiere decir que en lugar de guardar los datos en registros, guarda los datos en documentos. Estos documentos son almacenados en BSON, que es una representación binaria de JSON.

Una de las diferencias más importantes con respecto a las bases de datos relacionales, es que no es necesario seguir un esquema. Los documentos de una misma colección - concepto similar a una tabla de una base de datos relacional -, pueden tener esquemas diferentes.

Imaginemos que tenemos una colección a la que llamamos Personas. Un documento podría almacenarse de la siguiente manera:

`ejemplo`
```javascript
{
  Nombre: "Pedro",
  Apellidos: "Martínez Campo",
  Edad: 22,
  Aficiones: ["fútbol","tenis","ciclismo"],
  Amigos: [
   {
     Nombre:"María",
     Edad:22
   },
   {
     Nombre:"Luis",
     Edad:28
   }
  ]
}
```

El documento anterior es un clásico documento JSON. Tiene strings, arrays, subdocumentos y números. En la misma colección podríamos guardar un documento como este:

`ejemplo`
```javascript
{
  Nombre: "Luis",
  Estudios: "Administración y Dirección de Empresas",
  Amigos:12
}
```

Este documento no sigue el mismo esquema que el primero. Tiene menos campos, algún campo nuevo que no existe en el documento anterior e incluso un campo de distinto tipo.

Esto que es algo impensable en una base de datos relacional, es algo totalmente válido en MongoDB.

## ¿Cómo funciona MongoDB?

MongoDB está escrito en C++, aunque las consultas se hacen pasando objetos JSON como parámetro. Es algo bastante lógico, dado que los propios documentos se almacenan en BSON. Por ejemplo:

`ejemplo`
```javascript
db.Clientes.find({Nombre:"Pedro"});
```

La consulta anterior buscará todos los clientes cuyo nombre sea Pedro.

MongoDB viene de serie con una consola desde la que podemos ejecutar los distintos comandos. Esta consola está construida sobre JavaScript, por lo que las consultas se realizan utilizando ese lenguaje. Además de las funciones de MongoDB, podemos utilizar muchas de las funciones propias de JavaSciprt. En la consola también podemos definir variables, funciones o utilizar bucles.

Si queremos usar nuestro lenguaje de programación favorito, existen drivers para un gran número de ellos. Hay drivers oficiales para C#, Java, Node.js, PHP, Python, Ruby, C, C++, Perl o Scala. Aunque estos drivers están soportados por MongoDB, no todos están en el mismo estado de madurez. Por ejemplo el de C es una versión alpha. Si queremos utilizar un lenguaje concreto, es mejor revisar los drivers disponibles para comprobar si son adecuados para un entorno de producción.

## Instalación de MongoDB

La guía para la instalación de mongo db en tu sistema operativo se encuentra en la siguiente documentación. Si tienes problemas para instalarlo contáctate con nosotros para poder ayudarte.

[Documentación e instalacion](https://docs.mongodb.com/manual/administration/install-community/)

Si usas WINDOWS necesitas agregar la carpeta donde la instalaste a las variables de entorno.

Este [tutorial](https://medium.com/@01luisrene/como-agregar-variables-de-entorno-s-o-windows-10-e7f38851f11f) te indica cómo puedes agregar las variable de entorno.

Si hiciste la instalacion por defecto esta es la carpeta que tienes que agregar.

`Explorador de archivos`
```
C:\Program Files\MongoDB\Server\3.4\bin\
```

## Comprobación de instalación de mongoDB 

Para probarlo corremos en la consola el comando mongod

`consola`
```
mongod
```

Esto levantara el servidor de mongo que por defecto corre en el puerto 27017, es lo que mostrara en la consola.

`respuesta de consola`
```
2017-10-27T12:33:43.250-0500 I NETWORK  [thread1] waiting for connections on port 27017
```

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/mongod.PNG">
</p>

Sin cerrar la consola anterior, en una nueva consola ejecutamos el comando mongo

`consola`
```
mongo
```

Con esto accedemos a la consola propia de mongo, aquí vamos a probar unos comandos.

Ver las bases de datos

`consola mongo`
```
show dbs
```

Usar una base de datos

`consola mongo`
```
use local
```

<p align="center">
  <img src="https://raw.githubusercontent.com/NestorPlasencia/rm_images/master/comandosmongo.PNG">
</p>

Para salir de la consola solo presionamos Ctrl + C

Para la siguiente sección deja corriendo mongod y ubícate en la dirección del proyecto en una nueva consola.  
