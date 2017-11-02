# Introducción

Hola, amigos de Hackspace, bienvenidos a este entrenamiento, mi nombre es Nestor Plasencia, en este primer artículo quiero brindarles los principales alcances sobre el entrenamiento.

## REQUISITOS

El principal requisito es que tengas muchas ganas de aprender, y algunos conceptos muy básicos de programación, si no los tienes no te preocupes, en su momento te los explicaré de una forma muy sencilla al igual que los conceptos de electrónica.

Si te preguntas si necesitas comprar un Arduino para llevar este entrenamiento, la respuesta es NO, pero sí que sería ideal que tengas un Arduino para una experiencia mucho más enriquecedora.

Si no tienes una tarjeta, te presento a [circuits.io](https://circuits.io/) una web que nos permite simular proyectos basados en Arduino. Aquí podemos implementar de forma virtual muchos de los circuitos básicos, simularlos de una manera muy interactiva y finalmente podrás compartirlos con toda la comunidad.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh6.googleusercontent.com/IruiLQLbA3XAJRKOWN70PBCT6lH2dEVUirHcUmFHhn2r_rUZLAVlehb_Uw5OB1Fzxv314jjNyeEVozWxSAN_BWcSAeEwhTsw--xXxMuaFcTCeIbYXksVnVP_QkvgNmHTHVCUiNbw">
</p>

## COMPONENTES

Los componentes que utilizaremos los podrás encontrar en cualquier tienda de electrónica, toma nota.

Primero el Arduino, existen muchos modelos de arduino de diferente precio y características pero sin duda la versión Arduino UNO es la ideal para iniciar. Este componente es el principal ya que sobre él programaremos todas las actividades.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh6.googleusercontent.com/guJ-cqTwp8koYurGP_b_Ml_fKTZyzAxxTO1kWiI151Q0ewDHxXVyEJfSSnL2iI-LzIsLI785vqfiIIqieofaTNCfeK2LmeaIP1FOjK1LBWLMZNW0rRUXVBOj7XN_FY9bNtmPHNbcBvOj66eovg">
</p>
 
También utilizaremos LEDs, estos diodos emisores de luz se han popularizado muchísimo, llegando a desplazar en varios sectores a las clásicas bombillas. En las actividades servirán como indicadores visuales. En el entrenamiento haremos uso de un led monocromático difuso (el color queda a su criterio). 

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh6.googleusercontent.com/nIRs8yP_KKnzoXublID42Hk9H22kaqWatFWUNanFuEH54wpoA7QLwBudPtx195JzNL-QUh21M8uhYlXVC84godXWj44BnMLAfBINw224BOKRyQO3kYkvi3_WJMZBVmYwZvlYM01-_m1TGkOf-Q">
</p>

Agrega un Led RGB difuso con el cual se puede iluminar de cualquier color, dependiendo de su configuración. 

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh4.googleusercontent.com/4twiqRWXk_wlAHBDJ-Svswnn1O63Pq6lF3fnx9z1ux46An01w1P6Ciu6Vg0VSI3LxkLTSsxUl07STbLXkWR2WehjqgxnJCL5--QVaZrRzB3ycBAeESVf5orRmD47BHPX6sZUT9m-s2OOL3dScw">
</p>

También usaremos 3 potenciómetros, estos son reguladores como los diales de volumen en los equipos de sonido.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh5.googleusercontent.com/TsL_SzozeRWsiC42qyY0OmF4IqXiWDyUtRAFO7JvLUBZipqhjW6ah58wFWPZBkfCls9j3hJ99W1HKf2InQ7lKh8D7EQToRYYiNsYKwfsjxoEnVU05KBno-Z0A0b00ocETisxLVXP">
</p>

Utilizaremos resistores, estos son componentes electrónicos por los cuales la corriente eléctrica circula con restricciones, nosotros utilizaremos unas muy pequeñas. Usaremos 3 resistores de 220 ohm y uno de 10 kohm,  pidelos en estos valores.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh5.googleusercontent.com/MRXOgv2B8AhZ2OEg6YkPcj9hFwIxkMtgB8dooi9mGgTWdzjWHXLJLUpTmrIVaAHvy0aFbtDqtO8mQVRqt29KR_vL6iHCwFgFpLSTtcl0HgnDURx9VzYKmNJzcuGLyoeY_7YibXIq">
</p>

Todos los días realizamos centenares de clicks. Internamente el mouse contiene unos componentes llamados pulsadores, en el entrenamiento utilizaremos solo uno.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh5.googleusercontent.com/KHL_3Nzoj0vzPNIiP4m9YKjV_Y6JCJBRg0XDnnU6D_4iuqRRx47dDIGZstwd3coHi--GwbNjQt0KWzQZJRvq0phhI_t95iqV9jiSEMSWv_-GCt1Qyf1edpwk4wmpbcLNungEaW--1K-d2VhdJw">
</p>

En los circuitos electrónicos es común soldar los componentes a las tarjetas electrónicas, para no tener que hacer este tedioso trabajo utilizaremos una protoboard que nos ayudará a conectar los componentes sin necesidad de soldarlos, y de esta manera poder reutilizarlos.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh5.googleusercontent.com/qAfBY3-S38YomThm-_6F5fy7ALnquh3pT2sGfM-RbULRBNRIrAvjNB59VfG2mdqVz38WMZX-JbCTsYrEjXHLQO7N72VWo8-kvv7CV4s2FNpTwuig2UPxs3ZsUZu2KCWjjEPOnr3g-tZZCWczVg">
</p>

Por último no olvidemos que necesitamos hacer conexiones y necesitaremos conductores para esto necesitaremos un mínimo de 15 unidades, pueden ser de cualquier color pero de preferencia te recomiendo:

* 5 cables rojos
* 5 cables negros
* 4 cables azules
* 1 cables verde

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh3.googleusercontent.com/F-wDdpYm4dUk5KOkntT1_TbLUt40lqKiG4sCm_IX0wz82cHV-1VWzxACRCeDAjfYx7ANPYL-ec6IkA77wbPVQUi8Um7YEhAQksTfg_TTlxrVWOHJ7N6cZ-4iiJ0qweYswNqaq2f3U4tyHKSBiA">
</p>

## APRENDIZAJES

Este entrenamiento está estructurado para que aprendas :

### Conocimientos de programación básica, tales como:

* Algoritmos
* Funciones
* Variables
* Ciclos
* Y Arrays

### Programación de microcontroladores, con conceptos tales como: 

* Entradas y salidas de un sistema
* Variables analógicas y digitales

### Conocimientos de Electrónica básica, tales como

* Voltaje
* Corriente
* Resistencia 

### Y el uso componentes electrónicos, tales como:

* Leds
* Resistores
* Protoboards
* Pulsadores
* Y Potenciómetros.


Empezaremos por hacer parpadear un led

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://media.giphy.com/media/l2ZE3nbWjIJ2T47eM/giphy.gif">
</p>

Controlaremos su comportamiento con un pulsador

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://media.giphy.com/media/3o6EQvNxLM4y4Ektry/giphy.gif">
</p>

Luego regularemos su brillo con un potenciometro

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://media.giphy.com/media/3otWpl9SbjUVsd69ag/giphy.gif">
</p>

Y finalmente cambiaremos los colores en un led RGB.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://media.giphy.com/media/3otWpEixEvecCEXqE0/giphy.gif">
</p>

Este entrenamiento no solo seguirás pasos y conexiones, pues te explicaré el porqué de cada conexión en nuestros circuitos.

Anímate y acompáñame en este entrenamiento de la programación en el mundo de Arduino.
