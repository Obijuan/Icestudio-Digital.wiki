# Circuito 030-sysclk-conn  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Principio del reloj](#ficha-principio-del-reloj-%C3%BAnico)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n) 
* [Circuitos síncronos](#principio-del-reloj-%C3%BAnico)  
* [Conexión automática al reloj del sistema](#conexi%C3%B3n-autom%C3%A1tica-al-reloj-del-sistema)  
* [Cronograma](#cronograma)  
* [Circuito STEP1](#circuito-step1)  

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

Puedes encontrar más información sobre esto en este capítulo del tutorial Diseño Digital para FPGAs, con herramientas libres : [Reglas del diseño síncrono](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki/Cap%C3%ADtulo-22%3A-Reglas-de-dise%C3%B1o-s%C3%ADncrono)  

# Conexión automática al reloj del sistema

Por defecto, Icestudio **conecta automáticamente** la entrada de reloj de todos los biestables y resto de circuitos síncronos al reloj del sistema. Además de ser más cómodo, esta **conexión automática** también nos permite mejorar la legibilidad de los circuitos

Por tanto, ya no es necesario incluir el pin de entrada **CLK** en nuestros diseños. Sólo será necesario si explícitamente queremos referenciar la señal de reloj, o por ejemplo si queremos sacar el reloj por un pin de salida para medirlo con el Analizador lógico

# Cronograma

El cronograma es el mismo que el del circuito [ax-sysdff](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff), ya que son equivalente



# Circuito STEP1

El circuito abstracto **STEP1** es un circuito secuencial que genera por su salida la **funcion escalón1**, la cual se cambia de `0` a `1` en el ciclo 1

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ax-sysdff/step1.svg)  

Si se conecta un LED a su salida, se verá que está encendido indefinidamente. En realidad está apagado durante el ciclo 0, un ciclo después de encender el circuito, pero es tan rápido que el ojo humano no lo detecta. Para nosotros este circuito es similar a LEDON-INF


-----

* [Tutorial: Diseño Digital para FPGAs, con herramientas libres](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki)  