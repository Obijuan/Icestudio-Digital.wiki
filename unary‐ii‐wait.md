# Circuito 042-unary-ii-wait
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario de 2 marcas con espera en I](#ficha-contador-unario-de-2-marcas-con-espera-en-i)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Barra de progreso](#barra-de-progreso)  
* [Ruta de datos y control](#ruta-de-datos-y-control)  
* [Conceptos nuevos](#conceptos-nuevos) 

# Ficha: Contador unario de 2 marcas con espera en I

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/unary-ii-wait.svg)  

* **Circuito Icestudio**: Caso de estudio: [unary-ii-wait.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/unary-ii-wait.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/unary-ii-wait.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/unary-ii-wait.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/unary-ii-wait.png?raw=true))  

# Descripción

Este circuito es un **contador unario de 2 marcas**, que funciona de manera similar a [unary-ii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii). Pero es capaz de **detenerse** en la cuenta I mientras que el pulsador **SW1** está apretado. Es decir, que es un contador que realiza **una espera** en la cuenta I, hasta que se ponga a `1` la señal del pulsador **SW1**

Esta cuenta la representamos de la siguiente manera:

* **Cuenta**: (sin marca), 🟢 (wait), 🟢🟢

Cuando el contador alcanza la cuenta I, en el ciclo 1, entra un **estado de espera**, que denominamos **wait**. El circuito permanece en este estado indefinidamente, mientras que **SW** sea `0`. En el momento en el que **SW1** se activa, el circuito evoluciona hacia el **siguiente estado**: 🟢🟢

Este estado de **wait** se logra gracias a una **And de habilitación**, presentada en el circuito [enable](https://github.com/Obijuan/Icestudio-Digital/wiki/enable). La entrada **enable** de esta AND se controla mediante el **pulsador**. Cuando el pulsador NO está apretado, la entrada `enable` vale `0`. Y por tanto los **bits 1 NO pasan** desde el biestable iquierdo al derecho. Se quedan **bloqueados**

Pero cuando **SW** es `1`, la puerta AND se habilita, y deja pasar los 1s hacia la derecha

Por otro lado, cuando el contador está en el estado 🟢🟢, si se **suelta** el pulsador `SW1`, el biestable de la derecha se pone a `0`. Es decir, que se **reinicia** a su valor inicial. ¡Lo hemos reseteado!. Decimos que hemos hecho un **reset**

# Barra de progreso

Un **contador unario** se comporta como una **barra de progreso** discreta, en la que se van añadiendo marcas hacia la derecha. El circuito de esta lámina tiene sólo 2 marcas, por lo que representa a **una barra de progreso de 2 posiciones**, que es muy pequeña

Hasta ahora no se había presentado este concepto porque los contadores unarios que hemos visto hasta ahora **funcionan a la velocidad** del **reloj del sistema**. Es decir, que **¡cuentan muy rápido!**. Por ello el concepto barra de progreso **no tiene sentido** porque los humanos no lo podemos apreciar

Sin embargo, en este circuito la evolución de la barra de progreso es apreciable por el ojo humano. Es el primer circuito que funciona **mucho más lento**, y podemos apreciar su evolución con el ojo

En esta **animación** vemos el funcionamiento de este contador, suponiendo que el usuario aprieta el pulsador **SW1** cuando la cuenta es 🟢 

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/barra-progreso-1.gif)  

# Ruta de datos y control

(DEBUG)  
🚧 TODO 🚧

# Conceptos nuevos

* **Estado de espera**
* **Wait**
* **Barra de progreso**

(DEBUG)  
🚧 TODO 🚧

* Más lento que el reloj del sistema!. 
* Primer circuito que es más lento que el reloj del sistema... Primera aproximación al Problema del almacenamiento persistente
* Biestables + puertas enable --> Circuitos lentos!
* Concepto de reset
* Se aborda el problema de la alta velocidad

