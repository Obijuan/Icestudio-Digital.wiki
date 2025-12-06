# Circuito 042-concat-sysdff-sreg2
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%90concat%E2%80%90right) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/concat%E2%80%90sreg2%E2%80%90sysdff) |
|----|----|---| 

# Contenido

* [Ficha: Concatenación de un biestable con un registro de desplazamiento encapsulado de 2 bits](#ficha-concatenaci%C3%B3n-de-un-biestable-con-un-registro-de-desplazamiento-encapsulado-de-2-bits)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Construcción de registros de desplazamiento](#construcci%C3%B3n-de-registros-de-desplazamiento)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  


# Ficha: Concatenación de un biestable con un registro de desplazamiento encapsulado de 2 bits  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/concat-sysdff-sreg2/concat-sysdff-sreg2.svg)  

# Descargas

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/concat-sysdff-sreg2/concat-sysdff-sreg2.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/concat-sysdff-sreg2/concat-sysdff-sreg2.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/concat-sysdff-sreg2/concat-sysdff-sreg2.png?raw=true))  

# Descripción

En esta ficha se describe una variación del **principio de construcción de registros por la izquierda**. Si a un **registro de desplazamiento de 2 bits**, que está **encapsulado**, le añadimos un **biestable del sistema**, obtenemos un registro de desplazamiento de 3 bits

# Construcción de registros de desplazamiento

A partir de ahora, para **construir** un registro de desplazamiento, lo podemos hacer bien añadiendo un biestable por la izquierda a otros biestables ya encadenados, o bien añadiéndoselo a un registro encapsulado. El resultado no varía

Gracias a esta nueva forma de construcción podemos ampliar registros previamente creados, aunque estos sean de muchos biestables (de hecho, la cantidad de biestables nos es indiferente). Por ello podemos construir registros mucho más grandes

# Evolución del estado

🚧 TODO 🚧

El registro de desplazamiento de 3 bits es un **tablero de 3 casillas**. Por la entrada serie puede entrar cualquier bit. En este ejemplo supondremos que llegan los bits genéricos `a`, `b` y `c` a partir del ciclo 0. Tras ellos sólo se reciben ceros

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-right/estado-1.svg)  

Al cabo de **3 ciclos** desde el **Bit Bang**, el registro de desplazamiento almacena el valor **cba**, y por su salida serie sale el bit `a`. En el siguiente ciclo (ciclo 4) sale el bit `b`, en el quinto ciclo sale el bit `c` y en el ciclo64 el registro llega al **estado final** (que es el mismo que el inicial)

# Diagrama de estados

🚧 TODO 🚧

Este es el **diagrama de estados** de la evolución del estado anterior: un registro de desplazamiento de 3 bits al que le llega por la entrada los bits `a`, `b` y `c`, en ese orden, y tras ello todos ceros

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-right/diagrama-estados-1.svg)  

# Cronograma

🚧 TODO 🚧

En esta figura se mustra el cronograma cuando la señal de entrada es la misma que la del diagrama de estado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-right/cronograma-1.svg)  

# Conceptos nuevos

🚧 TODO 🚧
* Concatenación de un biestable del sistema con un registro de desplazamiento encapsulado de 2 bits: Es una nueva forma de construir registros de desplazamiento

* **Principio de construcción de registros de desplazamiento por la derecha**: Si tenemos un **registro de desplazamiento de n bits**, y le añadimos un **biestable del sistema** en serie por la derecha, entonces construirmos un **registro de desplazamiento de n+1 bits**

# Enlaces

* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Tablero de juego y bucles espaciales](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario#tablero-de-juego-y-bucles-espaciales). En el Cuaderno técnico CT18 de FPGAs Libres: Fundamentos. Sistema unario

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

