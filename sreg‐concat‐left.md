# Circuito 040-sreg-concat-left
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%9002%E2%80%90sys%E2%80%90sr%E2%80%90basic) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii) |
|----|----|---| 

# Contenido

* [Ficha: Construcción de registros de desplazamiento por la izquierda](#ficha-construcci%C3%B3n-de-registros-de-desplazamiento-por-la-izquierda)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de construcción de registros de desplazamiento por la izquierda](#principio-de-construcci%C3%B3n-de-registros-de-desplazamiento-por-la-izquierda)  
* [Registro de desplazamiento de 3 bits](#registro-de-desplazamiento-de-3-bits)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  


🚧 TODO 🚧

# Ficha: Construcción de registros de desplazamiento por la izquierda

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-left/sreg-concat-left.svg)  

# Descargas

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-left/sreg-concat-left.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-left/sreg-concat-left.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-concat-left/sreg-concat-left.png?raw=true))  

# Descripción

En esta ficha se describe cómo construir un **registro de desplazamiento de 3 bits** a partir de uno de 2 bits mediante la **regla** de añadir un biestable por la **izquierda**

Aunque esta regla se está aplicando a un ejemplo concreto, nos sirve para generalizarla y enunciar el **Principio de construcción de registros de desplazamiento por la izquierda**

# Principio de construcción de registros de desplazamiento por la izquierda

Si tenemos un **registro de desplazamiento de n bits**, y le añadimos un **biestable del sistema** en serie por la izquierda, entonces construirmos un **registro de desplazamiento de n+1 bits**

Este es el principio que utilizamos para construir registros de desplazamiento de cualquier número de biestables. Partimos del Circuito [shift-reg2](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2), le aplicamos este principio y obtenemos el registro de desplazamiento de 3 bits. Repiendo el proceso, obtenemos registros de desplazamiento de 4, 5, 6 ... y n bits

# Registro de desplazamiento de 3 bits

Como ejemplo, en esta ficha se construye un **registros de desplzamiento de 3 bits**. Los bits entran por su entrada serie y se desplazan hacia la derecha hasta que llegan a su salida serie. Como tiene 3 biestables, introduce un **retraso de 3 ciclos**

# Evolución del estado

🚧 TODO 🚧

