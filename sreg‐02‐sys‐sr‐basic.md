# Circuito 039-sreg-02-sys-sr-basic
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii) |
|----|----|---| 

# Contenido

* [Ficha: Encapsulación del registro de desplazamiento de 2 bits](#ficha-encapsulaci%C3%B3n-del-registro-de-desplazamiento-de-2-bits)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de encapsulación](#principio-de-encapsulaci%C3%B3n)  

🚧 TODO 🚧  

# Ficha: Encapsulación del registro de desplazamiento de 2 bits

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/sreg-02-sys-sr-basic.svg)  

# Descargas

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/sreg-02-sys-sr-basic.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/sreg-02-sys-sr-basic.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/sreg-02-sys-sr-basic.png?raw=true))  

# Descripción

Presentación de un nuevo componente: **02-sys-sr-basic**. Es el mismo **registro de desplazamiento de 2 bits** del circuito [shift-reg2](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2), pero se encuentra **encapsulado** en su propio bloque  

Para su creación se aplica el **principio de encapsulación**, que es una de las **grandes herramientas intelectuales** que tenemos en la Ingeniería y las Ciencias: **la abstracción** 

# Principio de encapsulación

Dado un circuito con una **funcionalidad específica**, creado a partir de la conexión de **N elementos**, podemos construir un **bloque nuevo**, que contenga en su interior el circuito anterior. La funcionalidad de este nuevo bloque es la misma, pero su complejidad está "encapsulada". Esto nos permite usar el nuevo bloque para construir nuevos circuitos más complejos, sin necesidad de conocer los detalles internos. Hemos hecho **abstracción** de ellos y nos quedamos con lo esencial

Así, al usar el bloque **02-Sys-SR-basic** sabemos qué es lo que hace: Es un registro de desplazamiento de 2 bits hacia la derecha. Es decir, que es la conexión serie de 2 biestables del sistema. Podemos considerar este nuevo bloque como un **componente primitivo**, con el que poder construir otros circuitos. A partir de ahora, además de las puertas lógicas y el biestable DFF del sistema, contamos con **los registros de desplazamiento del sistema**

🚧 TODO 🚧  

* Mismos recursos que shift-reg2 (no se incrementa el consumo por aplicar la encapsulación)  
