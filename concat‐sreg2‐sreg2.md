# Circuito 045-concat-sreg2-sreg2
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%9003%E2%80%90sys%E2%80%90sr%E2%80%90basic) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%9004%E2%80%90sys%E2%80%90sr%E2%80%90basic) |
|----|----|---| 

# Contenido

* [Ficha: Concatenación de registros de desplazamiento encapsulados](#ficha-concatenaci%C3%B3n-de-registros-de-desplazamiento-encapsulados)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Regla de concatenación de registros de desplazamiento](#regla-de-concatenaci%C3%B3n-de-registros-de-desplazamiento)  
* [Registro de desplazamiento de 4 bits](#registro-de-desplazamiento-de-4-bits)   
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Recopilación de componentes](#recopilaci%C3%B3n-de-componentes)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces) 

# Ficha: Concatenación de registros de desplazamiento encapsulados

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/concat-sreg2-sreg2/concat-sreg2-sreg2.svg)  

# Descargas

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/concat-sreg2-sreg2/concat-sreg2-sreg2.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/concat-sreg2-sreg2/concat-sreg2-sreg2.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/concat-sreg2-sreg2/concat-sreg2-sreg2.png?raw=true))  

# Descripción

En esta ficha se construye un **registro de desplazamiento de 4 bits** mediante la **concatenación** de 2 registros de desplazamiento de 2 bits encapsulados

Aunque en este circuito se construye un registro de desplazamiento de 4 bits, la **regla de concatenación** se puede **generalizar** para registros de desplazamiento encapsulados de cualquier tamaño

# Regla de concatenación de registros de desplazamiento

Dados dos registros de desplazamiento encapsulas de ´n´ y ´m´ bits respectivamente, los podemos concatenar para obtener un nuevo registro de desplazamiento de `n+m` bits

Esta regla es la última necesaria para la construcción de registros de desplazamiento

# Registro de desplazamiento de 4 bits

Con esta regla de concatenación construimos un registro de desplazamiento de 4 bits, que en última instanacia se trata de 4 biestables conectados en serie, lo que introduce un **retardo de 4 ciclos**

# Evolución del estado

El registro de desplazamiento de 4 bits es un **tablero de 4 casillas**. Por la entrada serie puede entrar cualquier bit. En este ejemplo supondremos que llegan los bits genéricos `a`, `b`,`c` y `d` a partir del ciclo 0. Tras ellos sólo se reciben ceros

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/concat-sreg2-sreg2/estado-1.svg)  

Al cabo de **4 ciclos** desde el **Bit Bang**, el registro de desplazamiento almacena el valor **dcba**, y por su salida serie sale el bit `a`. En el siguiente ciclo (ciclo 5) sale el bit `b`, en el sexto ciclo sale el bit `c`, en el ciclo 7 el bit `d` y en el ciclo 8 el registro llega al **estado final** (que es el mismo que el inicial). El valor almacenado es `0000`

# Diagrama de estados

🚧 TODO 🚧

Este es el **diagrama de estados** de la evolución del estado anterior: un registro de desplazamiento de 3 bits al que le llega por la entrada los bits `a`, `b` y `c`, en ese orden, y tras ello todos ceros

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/diagrama-estados-1.svg)  

# Cronograma
🚧 TODO 🚧

En esta figura se mustra el cronograma cuando la señal de entrada es la misma que la del diagrama de estado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-03-sys-sr-basic/cronograma-1.svg)  

# Conceptos nuevos

🚧 TODO 🚧

* **iceheart.03-sys-SR-basic**: Nuevo bloque que encapsula a un **registro de desplazamiento de 3 bits**, del sistema. Este bloque se encuentra en la [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki): Colección para Icestudio. Registros de desplazamiento

# Enlaces

* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki): Colección para Icestudio. Registros de desplazamiento
* [Tablero de juego y bucles espaciales](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario#tablero-de-juego-y-bucles-espaciales). En el Cuaderno técnico CT18 de FPGAs Libres: Fundamentos. Sistema unario

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


