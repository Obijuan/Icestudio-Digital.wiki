# Circuito 041-sreg-concat-right
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%90concat%E2%80%90left) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/concat%E2%80%90sysdff%E2%80%90sreg2) |
|----|----|---| 

# Contenido

* [Ficha: Construcción de registros de desplazamiento por la derecha](#ficha-construcci%C3%B3n-de-registros-de-desplazamiento-por-la-derecha)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de construcción de registros de desplazamiento por la izquierda](#principio-de-construcci%C3%B3n-de-registros-de-desplazamiento-por-la-izquierda)  
* [Registro de desplazamiento de 3 bits](#registro-de-desplazamiento-de-3-bits)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Construcción de registros de desplazamiento por la derecha

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-right/sreg-concat-right.svg)  

🚧 TODO 🚧

# Descargas

🚧 TODO 🚧

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-left/sreg-concat-left.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-left/sreg-concat-left.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-left/sreg-concat-left.png?raw=true))  

# Descripción

🚧 TODO 🚧

En esta ficha se describe cómo construir un **registro de desplazamiento de 3 bits** a partir de uno de 2 bits mediante la **regla** de añadir un biestable por la **izquierda**

Aunque esta regla se está aplicando a un ejemplo concreto, nos sirve para generalizarla y enunciar el **Principio de construcción de registros de desplazamiento por la izquierda**

# Principio de construcción de registros de desplazamiento por la izquierda

🚧 TODO 🚧

Si tenemos un **registro de desplazamiento de n bits**, y le añadimos un **biestable del sistema** en serie por la izquierda, entonces construirmos un **registro de desplazamiento de n+1 bits**

Este es el principio que utilizamos para construir registros de desplazamiento de cualquier número de biestables. Partimos del Circuito [shift-reg2](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2), le aplicamos este principio y obtenemos el registro de desplazamiento de 3 bits. Repiendo el proceso, obtenemos registros de desplazamiento de 4, 5, 6 ... y n bits

# Registro de desplazamiento de 3 bits

🚧 TODO 🚧

Como ejemplo, en esta ficha se construye un **registros de desplzamiento de 3 bits**. Los bits entran por su entrada serie y se desplazan hacia la derecha hasta que llegan a su salida serie. Como tiene 3 biestables, introduce un **retraso de 3 ciclos**

# Evolución del estado

🚧 TODO 🚧

El registro de desplazamiento de 3 bits es un **tablero de 3 casillas**. Por la entrada serie puede entrar cualquier bit. En este ejemplo supondremos que llegan los bits genéricos `a`, `b` y `c` a partir del ciclo 0. Tras ellos sólo se reciben ceros

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-left/estado-1.svg)  

Al cabo de **3 ciclos** desde el **Bit Bang**, el registro de desplazamiento almacena el valor **cba**, y por su salida serie sale el bit `a`. En el siguiente ciclo (ciclo 4) sale el bit `b`, en el quinto ciclo sale el bit `c` y en el ciclo64 el registro llega al **estado final** (que es el mismo que el inicial)

# Diagrama de estados

🚧 TODO 🚧

Este es el **diagrama de estados** de la evolución del estado anterior: un registro de desplazamiento de 3 bits al que le llega por la entrada los bits `a`, `b` y `c`, en ese orden, y tras ello todos ceros

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-left/diagrama-estados-1.svg)  

# Cronograma

🚧 TODO 🚧

En esta figura se mustra el cronograma cuando la señal de entrada es la misma que la del diagrama de estado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-left/cronograma-1.svg)  

# Conceptos nuevos

🚧 TODO 🚧

* **Principio de construcción de registros de desplazamiento por la izquierda**: Si tenemos un **registro de desplazamiento de n bits**, y le añadimos un **biestable del sistema** en serie por la izquierda, entonces construirmos un **registro de desplazamiento de n+1 bits**
* **Registro de desplazamiento de 3 bits**. Como ejemplo del principio de construcción de registros de desplazamiento por la izquierda se crea un registro de desplazamiento de 3 bits

# Enlaces

* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Tablero de juego y bucles espaciales](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario#tablero-de-juego-y-bucles-espaciales). En el Cuaderno técnico CT18 de FPGAs Libres: Fundamentos. Sistema unario

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

