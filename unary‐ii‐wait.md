# Circuito 042-unary-ii-wait
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario de 2 marcas con espera en I](#ficha-contador-unario-de-2-marcas-con-espera-en-i)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  

# Ficha: Contador unario de 2 marcas con espera en I

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/unary-ii-wait.svg)  

* **Circuito Icestudio**: Caso de estudio: [unary-ii-wait.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/unary-ii-wait.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/unary-ii-wait.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/unary-ii-wait.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/unary-ii-wait.png?raw=true))  

# Descripción

Este circuito es un **contador unario de 2 marcas**, que funciona de manera similar a [unary-ii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii). Pero es capaz de **detenerse** en la cuenta I mientras que el pulsador **SW1** está apretado. Es decir, que es un contador que realiza **una espera** en la cuenta I, hasta que se ponga a `1` la señal del pulsador **SW1**

Esta cuenta la representamos de la siguiente manera:

* **Cuenta**: (sin marca), 🟢 (wait), 🟢🟢

Cuando el contador alcanza la cuenta I, en el ciclo 1, entra un **estado de espera**, que denominamos **wait**. El circuito permanece en este estado indefinidamente, mientras que **SW** sea `0`. En el momento en el que **SW1** se activa, el circuito evoluciona hacia el **siguiente estado**: 🟢🟢

(DEBUG)  
🚧 TODO 🚧

* Concepto de Ruta de datos y control. 
* Wait!. 
* Más lento que el reloj del sistema!. 
* Primer circuito que es más lento que el reloj del sistema... Primera aproximación al Problema del almacenamiento persistente
* Biestables + puertas enable --> Circuitos lentos!
* Concepto de reset
* Se aborda el problema de la alta velocidad

