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
	    	"node": "6.11.3"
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

<p align="center">
	<img src="https://lh3.googleusercontent.com/X-hVjz6Hp9YRQ0qYNhXn804VuuqzyixEspguaFKxaF8Eo3EW5HT8OHV7uPuiZkR5O6QapxgXITWDwlBeNZKODsuHrlvDeNRGANopTTGk_uMhP82ljVFZhKY3rjB-MZsSnS3qryvL">
</p>

## Base de datos en la nube con mLab.

Heroku para tener una base de datos nos pedirá verificar una tarjeta de crédito, para evitarnos estos problemas vamos a alojar nuestra base de datos en mLab.

En la semana 2 se agrego un [tutorial](https://github.com/NestorPlasencia/rm_images/wiki/Semana-2-mLab) de como crearte una cuenta y una base de datos en mLab.

Luego de crear la base de datos y el usuario en el archivo server.js vamos a modificar la ruta en la configuración de mongoose.


`server.js`
```javascript
// Integración de mongoose
mongoose.connect('mongodb://<dbuser>:<dbpassword>@ds<projectnumber1>.mlab.com:<projectnumber2>/hackspace', { useMongoClient: true });
mongoose.Promise = global.Promise;
```

Esta base de datos se encuentra vacia asi que vamos a agregar las especialidades y un usuario.

Para comprobarlo vamos a reiniciar el servidor con:

`consola`
```
heroku local web
```

<p align="center">
	<img src="https://lh3.googleusercontent.com/0CPKRGOr_JYUH2WT7OItgCsmQlIXGkJNkaM1Qa5958inOv44XOiVVq-CqfAdiWw6lQ4_eaAGI_bptTvGF5B-2AS8ctUPTErFvs_j2fiUqmKXxJznzO3MCAIdrtEvYX6RexZwStdo">
</p>

## Exportacion e Importacion de Base de datos.

Si no trabajaste con mLab yb tu base datos la tienes en local, vamos a exportarla.

Primero abre una consola de cmder `como administrador` y recuerda donde instalaste mongo, y  en la consola ejecuta el comando hacia la dirección, si estas en ubuntu usa el famoso sudo.

`consola`
```
cd C:\Program Files\MongoDB\Server\3.4\bin
```

<p align="center">
	<img src="https://lh6.googleusercontent.com/IChMzT3Dg1ckHmWT5ggzAV4vQSrwG5rMkgqh8efY8sqpy0SFycxb1gwxm6vo9V9WOnmab7lQumFsLaS5RASMvdWmEEZ-6Pd3pPWVeqv03bMMNAxr53y0tLPYuGzOtrYE-hkZIx19">
</p>

Aquí vamos a ejecutar el siguiente comando para exportar la base de datos, colección por colección.

`consola`
```
mongoexport --db hackspace --collection users --out users.json
```

<p align="center">
	<img src="https://lh6.googleusercontent.com/b2Zdt_3orkB-7kPd0s1_PvCTJN6m8JH_cZ5YgKEJx2IZCipc4N4TLrV2ruggt3nVcD_bxtvosgf0DB5tko7oz4PQZBG_FMlJ_bFdK9yXroUl9OiAJ_aHh1biTYYkQJJvCVHNy-tA">
</p>

`consola`
```
mongoexport --db hackspace --collection specialities --out specialities.json
```

<p align="center">
	<img src="https://lh6.googleusercontent.com/b5nmmTI2bhS_j46kP3EQuBvIac2f3feCYM7nRw4D41MF_VTZmjyqSqnB2Y3DgjuPp8Q36F_2_cF9oqVFziUb6cIrFJD8DzqT2UzMgnYZtptJOV4fHe8E_rxWl9B0LSeUQ17Q9zo1">
</p>

Ahora es momento de importar la data desde mLab colección por colección.

`consola`
```
mongoimport -h ds<projectnumber1>.mlab.com:<projectnumber2> -d hackspace -c <collection> -u <user> -p <password> --file <input file>

```

<p align="center">
	<img src="https://lh5.googleusercontent.com/TPtmkzVsANhNSnIRGc6s80uR57654zJYQK5YhdOA6OAPmyG6ImQaJQR7yexkG04-hOpX2YKWB6GbBqYdx4gK721YtmeVMN48y89QH_-T2b-HhHYw1Sg9qQcnXLHrCiTmi9f3iu8x">
</p>

<p align="center">
	<img src="https://lh3.googleusercontent.com/hfFuw-kDtnX1gJHzWJDCjT5EIQ6LE_s0vJdIpz7RLfph7X1gFmtym404Hwe6xs3eQev4GLCjqWSADq19cWwAzxdlYwzfEmKRnO50wI1psxQzxLN8c39vPXE7Ii3_lE7Rn2GyHfXy">
</p>

Si vas a tu dashboard de mLab veras que las colecciones ya se han creado con la data indicada.

<p align="center">
	<img src="https://lh6.googleusercontent.com/Dzv8wE3xkP_LWP3L7qQwuUbit-TdX0XqT4El_V88QVmaQEatmPWGZGYr2PjclR8D6h48I3u2lViI8ueOA_UGfZKDQeEt0zsVCtMMa4qs7-pyxTIv2wxSMm1RdZz7n1BHTUOHSSqQ">
</p>

Comprobemos en heroku local, reiniciando el servidor.

`consola`
```
heroku local web
```

<p align="center">
	<img src="https://lh4.googleusercontent.com/65P_DvTVhP-D8lwUq7JY4fHMQDyQPresk0f13xmbIK0vLR8WjmynAo4Dl_hWtRAx8x4mADEGK2PqlQM7pWHESPXNMCqgz99-uv7Qd5lZf5edSyiFURmCToXQKT5-mcifibMnTmk2">
</p>

Ahora ya estamos visualizando la data de nuestra base de datos en la nube.

## Deployment

Primero preparamos los archivos para subir al servidor, haciendo stage en el repositorio .

`consola`
```
git add .
```

`consola`
```
git commit -m “subir a heroku”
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

Hay que enlazar nuestro repositorio a la app recién creada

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

<p align="center">
	<img src="https://lh6.googleusercontent.com/BN3sgS252m7weSREOHxL5vjXeyb19QZkwqKdXeI2pyRZ_rMB0i7r8dVJSOGvNiIWZ6dgDIxdh0CljfTAMxmD5VdhE5UIJM0TId7Aes2LSM7nORQEM3jgtcQP2uZw96I3ToquOnUm">
</p>
 
Ahora en el navegador vemos el resultado, con esto tenemos tanto la base de datos como la aplicación en la nube. Comparte el link de tu web con quien gustes.