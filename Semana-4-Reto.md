# Reto semana 4

Esta semana solo vamos a requerir:

* El link del proyecto que estamos siguiendo en los tutoriales en su cuenta de github.

* El link de su aplicacion (El proyecto que estamos siguiendo) en heroku (De preferencia agreguen sus propios usuarios en las especialidades)
 
* El archivo app.html consumiendo la propia API Rest de su aplicacion en Heroku (Puedes usar drive, github o dropbox)

### Como subir proyectos a github

Crea un proyecto que te da una dirección parecida a esta `https://github.com/Usuario/Nombredelproyecto`

Si deseas aprender a usar git y github, hay un [curso gratuito](https://devcode.la/cursos/git) en devcode al cual puedes acceder.

Vamos a configurar y crear un repositorio de git para subirlo a github en la consola ubícate en la carpeta que contiene los archivos de tu reto.

Luego vamos a configurar nuestra cuenta de git

Escogemos un usuario

`consola`
```
git config --global user.name "Username"
```

Y un correo electrónico, te recomiendo que sea el mismo con el que creaste tu cuenta de git.

`consola`
```
git config --global user.email user@dominio.com
```

Luego iniciamos un proyecto de git

```
git init
```

Bien ahora vamos a crear un archivo que ignore la carpeta node modules, este archivo lleva por nombre gitignore.

`consola`
```
touch .gitignore
```

En este archivo vamos a copiar lo siguiente.

`.gitignore`
```
node_modules/*
```

Ahora vamos a poner en stage los archivos del reto.

`consola`
```
git add .
```

Hacemos el primer commit.

`consola`
```
git commit -m "first commit"
```

Y relacionamos el repositorio con el proyecto creado en github.

`consola`
```
git remote add origin https://github.com/Usuario/Nombredelproyecto.git
```

Ahora vamos a subir los archivos

`consola`
```
git push -u origin master
```

Comprueba que tu repositorio está correctamente subido y envía el reto.
