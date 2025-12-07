# Circuito 044-sreg-03-sys-sr-basic
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/concat%E2%80%90sreg2%E2%80%90sysdff) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/concat%E2%80%90sreg2%E2%80%90sreg2) |
|----|----|---| 

# Contenido

* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Componente 03-sys-SR-basic](#componente-03-sys-sr-basic)  
* [Implementación de 03-sys-SR-basic](#implementaci%C3%B3n-de-03-sys-sr-basic)  


🚧 TODO 🚧

# Ficha: Registro de desplazamiento encapsulado de 3 bits

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/sreg-03-sys-sr-basic.svg)  

# Descargas

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/sreg-03-sys-sr-basic.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/sreg-03-sys-sr-basic.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/sreg-03-sys-sr-basic.png?raw=true))  

# Descripción

Presentación de un nuevo componente: **03-sys-sr-basic**. Es un registro de desplazamiento de 3 bits que se encuentra **encapsulado** en su propio bloque  

Debido al **principio de encapsulamiento**, sabemos que este componente es un registro de desplazamiento de 3 bits, PERO nos es indiferente cómo está implementado. Se puede construir de múltiples maneras

# Componente 03-Sys-SR-basic

El **componente 03-Sys-SR-basic** es el segundo que hemos construido mediante **encapsulación** (abstracción). Se encuentra en la [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki), a partir de la versión 0.1.1. Por eso lo denominamos como **iceSRegs.03-Sys-SR-basic**

Se trata de un **registro de desplazamiento del sistema de 3 bits**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/icesreg-03-sys-sr-basic.svg)  

Este componente se considera **Básico** porque NO se tiene acceso a los biestables internos, sino que sólo al de la derecha (su salida). Y tampoco se pueden establecer su valores iniciales. Sus tres biestables tiene un valor inicial de `0`. El estado de este componente al arrancar es `000`

# Implementación de 03-Sys-SR-basic

🚧 TODO 🚧

En este figura se muestra la implementación del bloque **03-sys-SR-basic**. La entrada de reloj del sistema se conecta directamente a las entrada de reloj de los biestables del sistema. Todos los biestables están conectados en serie: la salida de los biestables a la izquierda se conectan a las entradas de los biestables de la derecha. La entrada del primero es la **entrada serie** y la salida del tercero es la **salida serie**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-iii-timer/icesreg-03-sys-sr-basic2.svg)  

Esta es la implementación en Icestudio:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-iii-timer/icesreg-03-sys-sr-basic3.png)  

🚧 TODO 🚧
