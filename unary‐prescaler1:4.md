# Circuito 069-unary-prescaler1:4
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:3) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido
* [Ficha: Divisor del reloj del sistema entre 4](#ficha-divisor-del-reloj-del-sistema-entre-4)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Prescaler 1:4](#prescaler-14)  
* [Principio del prescaler 1:4](#principio-del-prescaler-14)  
* [Árbol de relojes](#%C3%A1rbol-de-relojes)  

🚧 TODO 🚧

# Ficha: Divisor del reloj del sistema entre 4

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.svg)  

# Descargas

* **Circuito Icestudio**: [prescaler1_3.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.png?raw=true))  

# Descripción

Este circuito genera una señal de salida cuya **frecuencia** es la **cuarta parte** de la de entrada. Es decir, que **divide** la frecuencia del reloj del sistema entre 4: $F_{out}=\frac{F_{sys}}{4}$. Para el caso de la placa Alhambra-II, esta frecuencia es de **3MHz**

Para generar esta señal se utiliza un **contador unario módulo 4**. Por eso el circuito es similar a [unary-mod4](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod4) tomando como salida el bit de la derecha

La cuenta que realiza el contador comienza con un **valor inicial**, que es `000` por defecto. Tiene esta pinta:

* Valor inicial `000`: 000-100-110-111-000-...
* Valor inicial `100`: 100-110-111-000-100...
* Valor inicial `110`: 110-111-000-100-110...
* Valor inicial `111`: 111-000-100-110-111...

Este valor inicial determina **la fase inicial**

# Prescaler 1:4

Definimos un **prescaler 1:4** como un circuito que genera a su salida una señal con frecuencia igual a la cuarta parte de la del reloj del sistema. Los pulsos que genera esta señal son **tics**: tienen una anchura igual al periodo del reloj del sistema

# Principio del prescaler 1:4

* Para generar una señal de frecuencia **Fsys/4** hay que utilizar un **contador unario módulo 4**, y tomar como salida la del biestable de la derecha

# Árbol de relojes

🚧 TODO 🚧

Mediante el circuito **prescaler1:3** obtenemos la señal de frecuencia **Fsys/3**, que en el caso de la Alhambra-II es de **4Mhz**. Así es como queda el **árbol de relojes**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/arbol-relojes.svg)  

Según vayamos creando nuevos prescalers, este árbol irá creciendo, y cada vez podremos generar más señales de temporización

🚧 TODO 🚧

