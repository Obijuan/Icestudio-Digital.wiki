# Circuito 070-unary-prescaler1:n
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:4) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Divisor del reloj del sistema entre n](#ficha-divisor-del-reloj-del-sistema-entre-n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Prescaler 1:N](#prescaler-1n)  
* [Principio del prescaler unario](#principio-del-prescaler-unario)  
* [Frecuencias generadas en la Alhambra-II](#frecuencias-generadas-en-la-alhambra-ii)  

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

* Para implementar un prescaler unario 1:N hay que utilizar un **contador unario módulo N**, y tomar como salida la del biestable de la derecha

# Frecuencias generadas en la Alhambra-II

Con este prescaler genérico, ya somos capaces de generar **muchas señales** de temporización, cuyas frecuencias dependen del valor N: $F_{out}=\frac{F_{Sys}}{N}$

Para el caso de la placa Alhambra-II, sabemos que $F_{Sys}=12Mhz$, por tanto podemos generar señales de frecuencias $F_{out}=\frac{12}{N}Mhz$

🚧 TODO 🚧

| Divisor (N) | Prescaler  |Frecuencia | Descripción |
|-------------|------------|-----------|-------------|
|  1          | 1:1        | 12Mhz     | Fsys: Reloj del sistema |
|  2          | 1:2        | 6Mhz      |   |
|  3          | 1:3        | 4Mhz      |   |
|  4          | 1:4        | 3Mhz      |   |
|  6          | 1:6        | 2Mhz      |   |
|  12         | 1:12       | 1Mhz      |   |
|  120        | 1:120      | 100Khz    |   |
|  600        | 1:600      | 20Khz     | Comienzo del rango audible |
|  1200       | 1:1200     | 10Khz     | Audible  |
| 7680        | 1:7680     | 1.5Khz (aprox) | Audible. Frecuencia mínima |



🚧 TODO 🚧


* Conceptos nuevos: Señal periódica normalizada
* Concepto nuevo: Principio del prescaler unario
* **Circuito Icestudio**: [prescaler1_3.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.ice?raw=true)


