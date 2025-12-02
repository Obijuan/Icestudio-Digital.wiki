# Circuito 042-sreg-unary-ii-timer
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90timer) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90bmax) |
|----|----|---| 

# Contenido

* [Ficha: Temporizador unario-ii implementado con registro de desplazamiento](#ficha-temporizador-unario-ii-implementado-con-registro-de-desplazamiento)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de encapsulación](#principio-de-encapsulaci%C3%B3n)  
* [Componente 02-sys-SR-basic](#componente-02-sys-sr-basic)  
* [Implementación de 02-sys-SR-basic](#implementaci%C3%B3n-de-02-sys-sr-basic)  


🚧 TODO 🚧

# Ficha: Temporizador unario-ii implementado con registro de desplazamiento

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-timer/sreg-unary-ii-timer.svg)  

# Descargas

* **Circuito Icestudio**: [sreg-unary-ii-timer.ice](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/sreg-unary-ii-timer/sreg-unary-ii-timer.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-timer/sreg-unary-ii-timer.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-timer/sreg-unary-ii-timer.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-timer/sreg-unary-ii-timer.png?raw=true))  

# Descripción

Se implementa el mismo circuito que [unary-ii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90timer): es un **temporizador unario de 2 marcas** que activa la **señal MAX** (y enciende el LED) cuándo se alcanza el valor máximo de la cuenta: 🟢🟢

Pero se implementa utilizando el **Registro de desplazamiento del sistema de 2 bits**, que se definió en este circuito: [sreg-sys-sr-basic](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%9002%E2%80%90sys%E2%80%90sr%E2%80%90basic). La entrada serie se conecta a la constante `1`, y así queda construido el temporizador. Por la salida serie se recibe un `1` al cabo de 2 ciclos

Este es el primer circuito construido con un **componente derivado**



🚧 TODO 🚧

*  [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki)