# Circuito 040-sreg-unary-ii-max
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90max) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90bmax) |
|----|----|---| 

# Contenido

* [Ficha: Registro de desplazamiento de 2 bits](#ficha-registro-de-desplazamiento-de-2-bits)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  


🚧 TODO 🚧

# Ficha: Registro de desplazamiento de 2 bits

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/sreg-unary-ii-max.svg)  

# Descargas

* **Circuito Icestudio**: [sreg-unary-ii-max.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/sreg-unary-ii-max.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/sreg-unary-ii-max.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/sreg-unary-ii-max.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/sreg-unary-ii-max.png?raw=true))  

# Descripción

Se implementa el mismo circuito que [unary-ii-max](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90max): es un **contador unario de 2 marcas** que activa la **señal MAX** (y enciende el LED) cuándo se alcanza el valor máximo de la cuenta: 🟢🟢

En este circuito se aplica el **principio de encapsulación** para crear un **bloque nuevo** denominado **02-Sys-SR-basic**, que se encuentra en la colección [iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki). Se trata de un **registro de desplazamiento del sistema de 2 bits**, que se construye mediante la conexión serie de dos biestables del sistema. Por su **entrada serie** se introduce el valor constante `1` y por su **salida serie** se recibe ese mismo `1` dos ciclos después

Lo importante es que tenemos un **nuevo componente** que hace una función muy específica: retrasar su entrada 2 ciclos. Nos da igual cómo está implementado

Este principio es una de las grandes **herramientas intelectuales** que tenemos en la Ingeniería y las Ciencias: **la abstracción**

🚧 TODO 🚧
