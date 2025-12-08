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

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-04-sys-sr-basic/icesreg-04-sr-basic3.png)  

# Evolución del estado

El registro de desplazamiento de 4 bits es un **tablero de 4 casillas**. Por la entrada serie puede entrar cualquier bit. En este ejemplo supondremos que llegan los bits genéricos `a`, `b`,`c` y `d` a partir del ciclo 0. Tras ellos sólo se reciben ceros

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-04-sys-sr-basic/estado-1.svg)  

Al cabo de **4 ciclos** desde el **Bit Bang**, el registro de desplazamiento almacena el valor **dcba**, y por su salida serie sale el bit `a`. En el siguiente ciclo (ciclo 5) sale el bit `b`, en el sexto ciclo sale el bit `c`, en el ciclo 7 el bit `d` y en el ciclo 8 el registro llega al **estado final** (que es el mismo que el inicial). El valor almacenado es `0000`

# Diagrama de estados

Este es el **diagrama de estados** de la evolución del estado anterior: un registro de desplazamiento de 4 bits al que le llega por la entrada los bits `a`, `b`, `c` y `d`, en ese orden, y tras ello todos ceros

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-04-sys-sr-basic/diagrama-estados-1.svg)  

# Cronograma

En esta figura se mustra el cronograma cuando la señal de entrada es la misma que la del diagrama de estado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-04-sys-sr-basic/cronograma-1.svg)  

# Recopilación de componentes

Estos son todos los componentes de los que disponemos hasta el momento para construir los circuitos

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-04-sys-sr-basic/recopilacion-componentes.svg)  

# Conceptos nuevos

* **04-Sys-SR-basic**: Registro de desplazamiento encapsulado de 4 bits

# Enlaces

* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki): Colección para Icestudio. Registros de desplazamiento
* [Tablero de juego y bucles espaciales](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario#tablero-de-juego-y-bucles-espaciales). En el Cuaderno técnico CT18 de FPGAs Libres: Fundamentos. Sistema unario

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

