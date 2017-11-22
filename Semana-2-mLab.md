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

## Nota: Todos los comandos realizados en la consola de mongo, tendrán que hacerse manualmente en tu cuenta de mLab.