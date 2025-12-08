# Circuito 054-unary-n-timer
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%90unary%E2%80%90iii%E2%80%90timer) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait) |
|----|----|---| 

# Contenido

* [Ficha: Temporizador unario de N ciclos](#ficha-temporizador-unario-de-n-ciclos)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  

🚧 TODO 🚧

# Ficha: Temporizador unario de N ciclos

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n-timer/unary-n-timer.svg)   

# Descargas

* **Circuito Icestudio**: Caso de estudio: [unary-12-timer.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n-timer/unary-12-timer.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n-timer/unary-n-timer.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n-timer/unary-n-timer.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n-timer/unary-n-timer.png?raw=true))  

# Descripción

Este circuito es un **esquema de circuito** que describe **cómo construir** un temporizador unario capaz de medir un tiempo de **N ciclos**. Transcurrido ese tiempo, el temporizador activa su señal **MAX**. Esto nos permite saber con total precisión cuándo han transcurrido los N ciclos tras el arranque del sistema en el ciclo 0 (el Bit-bang)

Su estructura es la misma que la del [Circuito unary-n](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n), pero se descartan las salidas de todos los biestables salvo la del situado en la derecha. Así, este circuito tiene en realidad una única salida (MAX), que indica cuándo han transcurrido los N ciclos

# Evolución del estado

🚧 TODO 🚧




