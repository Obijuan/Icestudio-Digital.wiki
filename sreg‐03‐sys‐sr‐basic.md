# Circuito 044-sreg-03-sys-sr-basic
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/concat%E2%80%90sreg2%E2%80%90sysdff) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/concat%E2%80%90sreg2%E2%80%90sreg2) |
|----|----|---| 

# Contenido

* [Ficha: Registro de desplazamiento encapulado de 3 bits](#ficha-registro-de-desplazamiento-encapsulado-de-3-bits)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Componente 03-sys-SR-basic](#componente-03-sys-sr-basic)  
* [Construcción de un registro de desplazamiento de 3 bits](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%9003%E2%80%90sys%E2%80%90sr%E2%80%90basic#construcci%C3%B3n-de-un-registro-de-desplazamiento-de-3-bits)  
* [Implementación de 03-sys-SR-basic](#implementaci%C3%B3n-de-03-sys-sr-basic)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Recopilación de componentes](#recopilaci%C3%B3n-de-componentes)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces) 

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

# Construcción de un registro de desplazamiento de 3 bits

Un registro de desplazamiento de 3 bits se puede implementar de 4 maneras diferente aplicando las reglas de construcción que se han definido en circuitos previos:

1. Partir del registro de desplazamiento de 2 bits definido en [shift-reg2](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2) y añadir un biestable por la izquierda usando la regla definida en [sreg-concat-left](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%90concat%E2%80%90left)  

2. Partir de [shift-reg2](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2) y añadir un biestable por la derecha usando la regla definida en [sreg-concat-right](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%90concat%E2%80%90right)  

3. Partir del registro de desplazamiento encapsulado de 2 bits definido en [sreg-02-sys-sr-basic](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%9002%E2%80%90sys%E2%80%90sr%E2%80%90basic)  y añadir un biestable por la izquierda usando la regla definida en [concat-sysdff-sreg2](https://github.com/Obijuan/Icestudio-Digital/wiki/concat%E2%80%90sysdff%E2%80%90sreg2)  

4. Partir de [sreg-02-sys-sr-basic](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%9002%E2%80%90sys%E2%80%90sr%E2%80%90basic) y añadir un biestable por la derecha [concat-sreg2-sysdff](https://github.com/Obijuan/Icestudio-Digital/wiki/concat%E2%80%90sreg2%E2%80%90sysdff)  

Una vez construido el registro se aplica el principio de encapsulación

# Implementación de 03-Sys-SR-basic

En este figura se muestra una de las 4 posibles implementación del bloque **03-sys-SR-basic**. La entrada de reloj del sistema se conecta directamente a las entrada de reloj de los biestables del sistema. Todos los biestables están conectados en serie: la salida de los biestables a la izquierda se conectan a las entradas de los biestables de la derecha. La entrada del primero es la **entrada serie** y la salida del tercero es la **salida serie**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/icesreg-03-sys-sr-basic2.svg)  

Esta es la implementación en Icestudio:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/icesreg-03-sys-sr-basic3.png)  

# Evolución del estado

El registro de desplazamiento de 3 bits es un **tablero de 3 casillas**. Por la entrada serie puede entrar cualquier bit. En este ejemplo supondremos que llegan los bits genéricos `a`, `b` y `c` a partir del ciclo 0. Tras ellos sólo se reciben ceros

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/estado-1.svg)  

Al cabo de **3 ciclos** desde el **Bit Bang**, el registro de desplazamiento almacena el valor **cba**, y por su salida serie sale el bit `a`. En el siguiente ciclo (ciclo 4) sale el bit `b`, en el quinto ciclo sale el bit `c` y en el ciclo64 el registro llega al **estado final** (que es el mismo que el inicial)

# Diagrama de estados

Este es el **diagrama de estados** de la evolución del estado anterior: un registro de desplazamiento de 3 bits al que le llega por la entrada los bits `a`, `b` y `c`, en ese orden, y tras ello todos ceros

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/diagrama-estados-1.svg)  

# Cronograma

En esta figura se mustra el cronograma cuando la señal de entrada es la misma que la del diagrama de estado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/cronograma-1.svg)  

# Recopilación de componentes

En esta figura se resumen todos los **componentes primitivos** y **componentes derivados** utilizados hasta el momento

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/recopilacion-componentes.svg)  

# Conceptos nuevos

* **iceheart.03-sys-SR-basic**: Nuevo bloque que encapsula a un **registro de desplazamiento de 3 bits**, del sistema. Este bloque se encuentra en la [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki): Colección para Icestudio. Registros de desplazamiento

# Enlaces

* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki): Colección para Icestudio. Registros de desplazamiento
* [Tablero de juego y bucles espaciales](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario#tablero-de-juego-y-bucles-espaciales). En el Cuaderno técnico CT18 de FPGAs Libres: Fundamentos. Sistema unario

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

