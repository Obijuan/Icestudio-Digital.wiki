| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/012%E2%80%90not1) | Navegar por los circuitos | 🔵  |
|----|----|---| 

# Contenido

* [Ficha: Principio de la doble negación](#ficha-principio-de-la-doble-negaci%C3%B3n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n) 
* [Circuito real](#circuito-real)  

# Ficha: Principio de la doble negación

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/013-notnot/notnot.svg)  

# Descargas

* **Circuito Icestudio**: [notnot.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/013-notnot/notnot.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/013-notnot/notnot.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/013-notnot/notnot.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/013-notnot/notnot.png?raw=true))  

# Descripción

Este circuito es equivalente a [input](https://github.com/Obijuan/Icestudio-Digital/wiki/004%E2%80%90input). Se controla el LED con un pulsador

Cuando el pulsador NO está apretado, se recibe un `0` por la entrada. Al pasar por la primera NOT se convierte en un `1` y vuelve a convertirse a `0` al pasar por la segund puerta NOT, lo que mantiene el LED apagado. Cuando se aprieta el pulsador ocurre lo mismo pero con el bit '1'. Primero se recibe un '1', que pasa '0' a través de la primera NOT, luego se transforma de nuevo en '1' al atravesar la segunda y esto hace que el LED se encienda

Matemáticamente, si llamamos *a* al bit de entrada que llega del pulsador, podemos describir el circuito con la ecuación $LED=\overline{\overline{a}}$

En lógica de circuito, describimos esta propiedad como $\overline{\overline{a}}=a$. Verbalmente se diría así: "Si negamos un bit dos veces, volvemos a obtener el mismo bit inicial"

# Principio de la doble NOT

# Circuito real



🚧 TODO 🚧

