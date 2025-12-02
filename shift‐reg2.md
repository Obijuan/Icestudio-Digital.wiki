# Circuito 038-shift-reg2
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/shift) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%9002%E2%80%90sys%E2%80%90sr%E2%80%90basic) |
|----|----|---| 

# Contenido

* [Ficha: Registro de desplazamiento de 2 bits](#ficha-registro-de-desplazamiento-de-2-bits)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Registro de desplazamiento de 2 bits](#registro-de-desplazamiento-de-2-bits)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Registro de desplazamiento de 2 bits

![shift-reg2](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/shift-reg2/shift-reg2.svg)  

# Descargas

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/shift-reg2/shift-reg2.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/shift-reg2/shift-reg2.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/shift-reg2/shift-reg2.png?raw=true))  

# Descripción

En este **fragmento** de circuito se muestran **dos biestables** conectados en **serie**. Por el biestable de la izquierda entran los bits, y por el de la derecha salen. Esta configuración la denominamos un **registro de desplazamiento** de 2 bits. La parte izquierda se denomina la **entrada serie** y la parte derecha la **salida serie**

Dado que hay 2 biestables conectados en serie, el efecto de este fragmento es **retrasar 2 ciclos** la señal de entrada

# Registro de desplazamiento de 2 bits

Los registros de desplazamiento **transportan** los bits de izquierda a derecha, uno por cada ciclo del reloj. Se comportan por tanto como **cintas transportadoras** de bits. Como el desplazamiento se realiza hacia la derecha, estos registros también reciben el nombre de **registros de desplazamiento a la derecha**

# Evolución del estado

El registro de desplazamiento es un **tablero de 2 casillas**. Por la entrada serie puede entrar cualquier bit. En este ejemplo supondremos que inicialmente llega el bit genérico `a` y en el ciclo 1 el bit `b`, y tras ellos todo ceros. Esta es la evaluación:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/shift-reg2/estado-1.svg)   

Al cabo de **2 ciclos** desde el **Bit Bang**, el registro de desplazamiento almacena el valor **ba**, y por su salida serie sale el bit `a`. En el siguiente ciclo (ciclo 3) sale el bit `b` y en el ciclo 4 el registro llega al **estado final** (que es el mismo que el inicial)

En esta **animación** lo vemos en funcionamiento. Al verla se comprende mejor el concepto **desplazamiento**, y cómo, efectivamente, este registro se comporta como una **cinta transportadora**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/shift-reg2/estado-3.gif)  

# Diagrama de estados

Este es el **diagrama de estados** de la evolución del estado anterior: un registro de desplazamiento de 2 bitss al que le llega por la entrada los bits `a` y `b`, en ese orden, y tras ello todos ceros

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/shift-reg2/diagrama-estados-1.svg)  

# Cronograma

En esta figura se mustra el cronograma cuando la señal de entrada es la misma que la del diagrama de estado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/shift-reg2/cronograma-1.svg)  

# Conceptos nuevos

* **Registro de desplazamiento**: Conexión serie de biestables, que hace que los bits se desplacen
* **Registro de desplazamiento hacia la derecha**: Los bits se mueven de izquierda a derecha
* **Entrada serie**: Entrada del biestable que está a la izquierda del registro de desplazamiento
* **Salida serie**: Salida dle biestable que está a la derecha del registro de desplazamiento

# Enlaces

* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Tablero de juego y bucles espaciales](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario#tablero-de-juego-y-bucles-espaciales). En el Cuaderno técnico CT18 de FPGAs Libres: Fundamentos. Sistema unario

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

