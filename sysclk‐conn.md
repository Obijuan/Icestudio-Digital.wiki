# Circuito 030-sysclk-conn  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Principio del reloj](#ficha-principio-del-reloj-%C3%BAnico)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n) 
* [Circuitos síncronos](#principio-del-reloj-%C3%BAnico)  

# Ficha: Principio del reloj único

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysclk-conn/sysclk-conn.svg)  

# Descargas

* **Circuito Icestudio**: [sysclk-conn.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysclk-conn/sysclk-conn.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysclk-conn/sysclk-conn.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysclk-conn/sysclk-conn.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysclk-conn/sysclk-conn.png?raw=true))  

# Descripción

Este circuito es equivalente a [ax-sysdff](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff): Un biestable D del sistema con su entrada conectada a `1`. Genera la señal **escalón 1** (STEP1)

PERO en este circuito la **entrada de reloj** del Biestable **se ha conectado automáticamente** al **reloj del sistema**, que llega por el pin CLK. Pero NO es necesario incluir este pin en el diseño

Esto hace que los **circuitos síncronos** se puedan dibujar de manera **más compacta**, ocupando un poco menos de espacio. Y hace innecesario incluir el pin de entrada CLK

# Principio del reloj único

El **principio del reloj único** es una de las reglas básicas del diseño síncrono. Esta regla nos dice que en los **circuitos síncronos** (que serán todos los que diseñemos), **todos los biestables deben estar gobernados por un único reloj**: el reloj del sistema. Para cumplir esta regla, en Icestudio TODOS los elementos secuenciales se conectan directamente al reloj del sistema. Así se evita que el usuario cometa errores, como conectar la entrada de reloj a otro elemento diferente al del reloj del sistema

Esta **conexión automática** también nos permite mejorar la legibilidad de los circuitos

Puedes encontrar más información sobre esto en este capítulo del tutorial Diseño Digital para FPGAs, con herramientas libres : [Reglas del diseño síncrono](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki/Cap%C3%ADtulo-22%3A-Reglas-de-dise%C3%B1o-s%C3%ADncrono)  



-----

* [Tutorial: Diseño Digital para FPGAs, con herramientas libres](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki)  