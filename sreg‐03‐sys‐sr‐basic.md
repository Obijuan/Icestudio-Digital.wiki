# Circuito 044-sreg-03-sys-sr-basic
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/concat%E2%80%90sreg2%E2%80%90sysdff) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/concat%E2%80%90sreg2%E2%80%90sreg2) |
|----|----|---| 

# Contenido

* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Componente 03-sys-SR-basic](#componente-03-sys-sr-basic)  


🚧 TODO 🚧

# Ficha: Registro de desplazamiento encapsulado de 3 bits

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/sreg-03-sys-sr-basic.svg)  

# Descargas

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/sreg-03-sys-sr-basic.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/sreg-03-sys-sr-basic.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/sreg-03-sys-sr-basic.png?raw=true))  

# Descripción

Presentación de un nuevo componente: **03-sys-sr-basic**. Es un registro de desplazamiento de 3 bits que se encuentra **encapsulado** en su propio bloque  

Debido al **principio de encapsulamiento**, sabemos que este componente es un registro de desplazamiento de 3 bits, PERO nos es indiferente cómo está implementado. Se puede construir de múltiples maneras

# Componente 03-Sys-SR-basic

🚧 TODO 🚧

El **componente 02-Sys-SR-basic** es el primero que hemos construido mediante **encapsulación** (abstracción). Se encuentra en la [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki), a partir de la versión 0.1.1. Por eso lo denominamos como **iceSRegs.02-Sys-SR-basic**

Se trata de un **registro de desplazamiento del sistema de 2 bits**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/icesreg-02-sys-sr-basic.svg)  

En esta figura se muestra el significado de todos los iconos situados dentro del bloque **02-Sys-SR-basic**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/icesreg-02-sys-sr-basic-2.svg)  

* **Icono chincheta** 📌: Se utiliza como símbolo en el biestable del sistema para indicar que **retiene** información. Es capaz de recordar 1 bit, durante 1 ciclo del reloj del sistema
* **Icono chinchetas** 📌📌: En el registro de desplazamiento se utilizan 2 chinchetas para indicar que el componente tiene más de 1 biestables (2 ó más biestables)
* **Número 2**: El número en la parte inferior izquierda indica que este componente tiene **2 biestables** conectados en serie
* **Flecha hacia la derecha** ➡️: Indica que los bits se desplazan desde la izquierda hacia la derecha. Es decir, desde la entrada hacia la salida

Este componente se considera **Básico** porque NO se tiene acceso a los biestables internos, sino que sólo al de la derecha (su salida). Y tampoco se pueden establecer su valores iniciales. Sus dos biestables tiene un valor inicial de `0`. El estado de este componente al arrancar es `00`


