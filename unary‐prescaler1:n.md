# Circuito 070-unary-prescaler1:n
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:4) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Divisor del reloj del sistema entre n](#ficha-divisor-del-reloj-del-sistema-entre-n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Prescaler 1:N](#prescaler-1n)  
* [Principio del prescaler unario](#principio-del-prescaler-unario)  

🚧 TODO 🚧

# Ficha: Divisor del reloj del sistema entre n

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_n/unary-prescaler1_n.svg)  

# Descargas

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_n/unary-prescaler1_n.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_n/unary-prescaler1_n.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_n/unary-prescaler1_n.png?raw=true))  

# Descripción

Este circuito muestra el esquema de un **prescaler unario 1:n**. Se puede ver como la generalización del circuito [unary-mod4](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:4)  

El prescaler unario 1:n genera una **señal de salida** cuya frecuencia está dada por la ecuación: $F_{out}=\frac{F_{sys}}{n}$. Para el caso de la placa Alhambra-II la frecuencia generada es $\frac{12}{n} Mhz$

Para generar esta señal se utiliza un **contador unario módulo n**. El circuito de este prescaler es similar a [unary-modn](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90modn), pero quedándose sólo con la salida del bit de la derecha

# Prescaler 1:N

Definimos un **prescaler 1:N** como un circuito que genera a su salida una señal con frecuencia igual $\frac{F_sys}{N}$. Se trata de una **señal periódica normalizada**: los pulsos que genera son **tics**: tienen una anchura igual al periodo de reloj

Este circuito se implementa a partir de un **contador unario módulo N** (Circuito: [unary-modn](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90modn))

En esta tabla se **resumen** sus características:

|  PROPIEDAD        |   VALOR                   |
|-------------------|---------------------------|
| Implementación:   | Contador unario módulo N  |
| Periodo:          | N ciclos                  |
| Estado:           | N-1 biestables            |
| Ciclo de trabajo: | 1/N                       |
| Fase inicial:     | i*360/N, con i ∈ [0, N-1] |

# Principio del prescaler unario

* Para generar una señal de frecuencia **Fsys/N** hay que utilizar un **contador unario módulo N**, y tomar como salida la del biestable de la derecha

🚧 TODO 🚧


* Conceptos nuevos: Señal periódica normalizada
* Concepto nuevo: Principio del prescaler unario
* **Circuito Icestudio**: [prescaler1_3.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.ice?raw=true)


