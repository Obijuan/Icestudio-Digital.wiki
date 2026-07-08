# Circuito 075-1hot-ii-timer
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90n) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Temporizador 1-hot de 2 biestables](#ficha-temporizador-1-hot-de-2-biestables)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  

# Ficha: Temporizador 1-hot de 2 biestables

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-ii-timer/1hot-ii-timer.svg)  

# Descargas

* **Circuito Icestudio**: [unary-ii-timer.ice](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/1hot-ii-timer/1hot-ii-timer.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/1hot-ii-timer/1hot-ii-timer.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-ii-timer/1hot-ii-timer.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-ii-timer/1hot-ii-timer.png?raw=true))  

# Descripción

Este circuito es prácticamente igual a [1hot-ii](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90ii), pero la cuenta es interna y no se muestra hacia el exterior. El circuito informa a través de la señal `max` que la cuenta ha alcanzado su **valor máximo**. Por `max` aparece un `tic` en el **ciclo 1**

El temporizador comienza la cuenta en `0`, en el **ciclo 0` y cuenta hasta `1` en el **ciclo 1**. En el **ciclo 2** se produce el overflow: el valor almacenado es inválido (no está en la codificación 1-hot)

Es un circuito con 2 biestables, que cuenta hasta 1 (N=2, Cuenta hasta 2-1) y nos informa
 
# La señal MAX

La señal `max`, que nos informa que se ha alcanzado la cuenta máxima, es un `tic`, a diferencia de los contadores unarios, donde permanece a `1` hasta que se reinicie. Este es el primer circuito que genera el **evento: valor máximo alcanzado**. Este tic lo podemos usar para activar otros circuitos



🚧 TODO 🚧
* La señal max es siempre un pulso. ¡Nuestro primer evento!

