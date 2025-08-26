# Circuito 048-unary-mod4
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario módulo 4](#ficha-contador-unario-m%C3%B3dulo-4)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Ruta de datos y control](#ruta-de-datos-y-control)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   

# Ficha: Contador unario módulo 4

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/unary-mod4.svg)  

# Descargas

* **Circuito Icestudio**: [unary-mod4.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/unary-mod4.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/unary-mod4.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/unary-mod4.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/unary-mod4.png?raw=true))  

# Descripción

Este circuito es la extensión del contador [unary-mod3](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3) a 3 marcas, que cuenta repetidamente desde 0 a 3 en unario. Como es un contador módulo 4, sólo se necesitan 3 biestables (uno para cada marca)

# Ruta de datos y control

Es similar a la del circuito [unary-mod3](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3), pero con un bit adicional

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/ruta-datos-control.svg)  

# Evolución del estado

La cuenta empieza en el Ciclo 0, y se repite **periódicamente** cada 4 ciclos de reloj: `000`, `100`, `110` y `111`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/estado-1.svg)  

# Diagrama de estado

🚧 TODO 🚧

Las transiciones del estado se producen **en cada ciclo**, por eso no se pone la señal que genera esta transición. El diagrama de estados forma un **bucle espacial**, en el que se pasa de un estado al siguiente en cada ciclo, y del último se vuelve al primero

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/diagrama-estados.svg)  

Viendo este diagrama comprendemos perfectamente que el estado del circuito nunca para, y que está dando vueltas constantemente, a la velocidad del reloj del sistema. Se trata de un **diagrama de estados cerrado**, que da vueltas sobre sí mismo

# Cronograma

En el cronograma se aprecia cómo las señales D7 y D6 son **periódicas**. Se muestra su funcionamiento desde el ciclo 0, pero en realidad esto se propaga hasta el infinito, hasta que la alimentación se quite. El que las señales sean periódicas es debido a que su **estado** se repite, debido a la señal de **feedback**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/cronograma.svg)  

# Medición con el analizador lógico
 
Debido a que este circuito genera señales periódicas, NO ES NECESARIO comenzar la captura en el **BIT-BANG**. Por tanto NO NECESITAMOS la señal `time0`. Basta con utilizar alguna de las dos señales de estado. En el pantallazo se ha utilizado el flanco de bajada de la señal `b1` para comenzar la captura

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/meassure-01.png)  

En la captura se comprueba que efectivamente las señales son periódicas, debido a que el estado se repite cíclicamente. Se ha añadido un contador de ciclos de reloj, que comienza en 0, pero NO significa que sea el ciclo 0, sino el primer ciclo a partir de la captura (y la captura se ha elegido para que sea similar a lo que ocurre en el ciclo 0 del Bit-Bang)

🚧 TODO 🚧

* Cuenta de 0 a 3 (iii). Tiene 4 estados



