# Circuito 064-unary-modn
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod4) | Navegar por los circuitos |  [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod2) |
|----|----|---| 

# Contenido

* [Ficha: Contador unario módulo N](#ficha-contador-unario-m%C3%B3dulo-n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  

🚧 TODO 🚧

# Ficha: Contador unario módulo N

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-modn/unary-modn.svg)  

# Descargas

* **Circuito Icestudio**: Caso de estudio: [unary-mod8.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-modn/unary-mod8.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-modn/unary-modn.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-modn/unary-modn.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-modn/unary-modn.png?raw=true))  

# Descripción

Es circuito muestra el esquema de un **contador unario módulo N**. Se puede ver como la generalización del circuito [unary-mod4](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod4)

Un **contador módulo N** tiene un **periodo de N ciclos**. Para su implementación se necesitan `N-1` biestables y `N-1` puertas AND, los que conforman un bloque que denominamos **SYSDFF_AND**. El contador módulo N se construye mediante la concatenación de `N-1` de estos módulos

En el extremo derecho hay que colocar el último biestable y generar la señal `ena` mediante la puerta `NOT`



🚧 TODO 🚧

