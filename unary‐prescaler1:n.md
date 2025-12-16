# Circuito 070-unary-prescaler1:n
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:4) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Divisor del reloj del sistema entre n](#ficha-divisor-del-reloj-del-sistema-entre-n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  

🚧 TODO 🚧

# Ficha: Divisor del reloj del sistema entre n

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_n/unary-prescaler1_n.svg)  

# Descargas

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_n/unary-prescaler1_n.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_n/unary-prescaler1_n.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_n/unary-prescaler1_n.png?raw=true))  

# Descripción

Este circuito muestra el esquema de un **prescaler unario 1:n**. Se puede ver como la generalización del circuito [unary-mod4](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:4)  

El prescaler unario 1:n genera una **señal de salida** cuya frecuencia está dada por la ecuación: $F_{out}=\frac{F_{sys}}{n}$. Para el caso de la placa Alhambra-II la frecuencia generada es $\frac{12}{n} Mhz$


🚧 TODO 🚧

Para generar esta señal se utiliza un **contador unario módulo 4**. Por eso el circuito es similar a [unary-mod4](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod4) tomando como salida el bit de la derecha

La cuenta que realiza el contador comienza con un **valor inicial**, que es `000` por defecto. Tiene esta pinta:

* Valor inicial `000`: 000-100-110-111-000-...
* Valor inicial `100`: 100-110-111-000-100...
* Valor inicial `110`: 110-111-000-100-110...
* Valor inicial `111`: 111-000-100-110-111...

Este valor inicial determina **la fase inicial**

🚧 TODO 🚧

* * **Circuito Icestudio**: [prescaler1_3.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.ice?raw=true)  