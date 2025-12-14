# Circuito 068-unary-prescaler1:3
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:2%E2%80%90ini) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Divisor del reloj del sistema entre 3](#ficha-divisor-del-reloj-del-sistema-entre-3)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Prescaler 1:3](#prescaler-13)  
* [Principio del prescaler 1:3](#principio-del-prescaler-13)  
* [Árbol de relojes](#%C3%A1rbol-de-relojes)  

🚧 TODO 🚧  

# Ficha: Divisor del reloj del sistema entre 3

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/unary-prescaler1_3.svg)  

# Descargas

* **Circuito Icestudio**: [prescaler1_3.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/unary-prescaler1_3.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/unary-prescaler1_3.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/unary-prescaler1_3.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/unary-prescaler1_3.png?raw=true))  

# Descripción

Este circuito genera una señal de salida cuya **frecuencia** es la **tercera parte** de la de entrada. Es decir, que **divide** la frecuencia del reloj del sistema entre 3: $F_{out}=\frac{F_{sys}}{3}$. Para el caso de la placa Alhambra-II, esta frecuencia es de **4MHz**

Para generar esta señal se utiliza un **contador unario módulo 3**. Por eso el circuito es similar a [unary-mod3](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3) tomando como salida el bit de la derecha

# Prescaler 1:3

Definimos un **prescaler 1:3** como un circuito que genera a su salida una señal con frecuencia igual a la tercera parte de la del reloj del sistema. Los pulsos que genera esta señal son **tics**: tienen una anchura igual al periodo del reloj del sistema

# Principio del prescaler 1:3

* Para generar una señal de frecuencia **Fsys/3** hay que utilizar un **contador unario módulo 3**, y tomar como salida la del biestable de la derecha

# Árbol de relojes

🚧 TODO 🚧  

El reloj que gobierna TODOS nuestros elementos dentro de la FPGA es el **reloj del sistema** que denotamos como **sysclk**. Mediante los **prescalers** generamos señales de temporización de menor frecuencia, para utilizarlas en diferentes partes del circuito

Mediante el circuito **prescaler1:2** obtenemos la señal de frecuencia **Fsys/2**, que en el caso de la Alhambra-II es de 6Mhz

El **árbol de relojes** es un diagrama donde se muestran todas las señales de temporización y cómo se han obtenido a partir del reloj del sistema

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/arbol-relojes.svg)  









🚧 TODO 🚧  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv3/meassure-01.png)  

