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

🚧 TODO 🚧

