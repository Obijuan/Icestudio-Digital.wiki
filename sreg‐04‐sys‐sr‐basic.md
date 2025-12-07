# Circuito 046-sreg-04-sys-sr-basic
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/concat%E2%80%90sreg2%E2%80%90sreg2) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii) |
|----|----|---| 

# Contenido

* [Ficha: Registro de desplazamiento encapsulado de 4 bits](#ficha-registro-de-desplazamiento-encapsulado-de-4-bits)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Componente 04-sys-SR-basic](#componente-04-sys-sr-basic)  
* [Implementación de 04-sys-SR-basic](#implementaci%C3%B3n-de-04-sys-sr-basic)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Recopilación de componentes](#recopilaci%C3%B3n-de-componentes)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces) 


# Ficha: Registro de desplazamiento encapsulado de 4 bits

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-04-sys-sr-basic/sreg-04-sys-sr-basic.svg)  

# Descargas

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-04-sys-sr-basic/sreg-04-sys-sr-basic.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-04-sys-sr-basic/sreg-04-sys-sr-basic.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-04-sys-sr-basic/sreg-04-sys-sr-basic.png?raw=true))  

# Descripción

Presentación de un nuevo componente: **04-sys-sr-basic**. Es un registro de desplazamiento de 4 bits que se encuentra **encapsulado** en su propio bloque  

Debido al **principio de encapsulamiento**, sabemos que este componente es un registro de desplazamiento de 4 bits, PERO nos es indiferente cómo está implementado. Se puede construir de múltiples maneras

# Componente 04-Sys-SR-basic

El **componente 04-Sys-SR-basic** se construido mediante **encapsulación** (abstracción). Se encuentra en la [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki), a partir de la versión 0.1.1. Por eso lo denominamos como **iceSRegs.04-Sys-SR-basic**

Se trata de un **registro de desplazamiento del sistema de 4 bits**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-04-sys-sr-basic/icesreg-04-sys-sr-basic.svg)  

Este componente se considera **Básico** porque NO se tiene acceso a los biestables internos, sino que sólo al de la derecha (su salida). Y tampoco se pueden establecer su valores iniciales. Sus tres biestables tiene un valor inicial de `0`. El estado de este componente al arrancar es `0000`

# Implementación de 04-Sys-SR-basic

En este figura se muestra una de las múltiples posibles implementación del bloque **04-sys-SR-basic**. La entrada de reloj del sistema se conecta directamente a las entrada de reloj de los biestables del sistema. Todos los biestables están conectados en serie: la salida de los biestables a la izquierda se conectan a las entradas de los biestables de la derecha. La entrada del primero es la **entrada serie** y la salida del tercero es la **salida serie**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-04-sys-sr-basic/icesreg-04-sr-basic2.svg)  

Esta es la implementación en Icestudio:

🚧 TODO 🚧

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/icesreg-03-sys-sr-basic3.png)  

🚧 TODO 🚧

