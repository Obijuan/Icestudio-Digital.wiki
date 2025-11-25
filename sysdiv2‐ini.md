# Circuito 050-sysdiv2-ini
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Divisor del reloj del sistema entre 2, con valor inicial](#ficha-divisor-del-reloj-del-sistema-entre-2-con-valor-inicial)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Señales periódicas y fase](#se%C3%B1ales-peri%C3%B3dicas-y-fase)  


# Ficha: Divisor del reloj del sistema entre 2, con valor inicial

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2-ini/sysdiv2-ini.svg)  

# Descargas

* **Circuito Icestudio**: [sysdiv2-ini.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2-ini/sysdiv2-ini.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2-ini/sysdiv2-ini.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2-ini/sysdiv2-ini.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2-ini/sysdiv2-ini.png?raw=true))  

# Descripción

Generalización del circuito [sysdiv2](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2), que permite especificar el valor de arranque de la señal generada: `0` ó `1`, mediante el parámetro **INI**, que denominamos **valor inicial** o **estado inicial**

La frecuencia de salida de la señal es la misma con independencia de este valor inicial: Fsys/2 (La mitad de la frecuencia del reloj del sistema)

Como el circuito es en realidad un **contador unario de una marca**, que se resetea para empezar desde 0, el parámetro **INI** es el **valor inicial** de este contador

Así, según el valor de **INI** tenemos los dos **circuitos reales** que generan las siguientes secuencias:

* **INI=0**: Secuencia 0-1-0-1-0-1-0-...
* **INI=1**: Secuencia 1-0-1-0-1-0-1-...

Observamos que las secuencias son **complementarias**: una es la negada de la otra

# Señales periódicas y fase

Las señales periódicas se **repiten** en el tiempo. Tienen la peculiaridad de que quedan todalmente definidas especificando sus valores para un único **periodo** [0,T]. El resto de la señal se forma mediante la concatenación de infinitos periodos

El tiempo transcurrido en un periodo se expresa gráficamente mediante una **circunferencia** y un **radio** que gira. En todo momento conocemos la posición del radio mediante su ángulo φ que denominamos **fase**. La idea de **repetición** nace de que al ser una circunfercia, el radio vuelve al punto original transcurrido un tiempo igual al periodo

Este elemento que rota lo llamamo **oscilador**. En esta figura se representa el oscilador en diferentes fases: 0, 90, 180 y 270. Al cabo de un tiempo t=T, se encuentra de nuevo en la fase 0, pero ya ha dado una vuelta

(Dibujo)  

🚧 TODO 🚧

