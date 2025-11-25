# Circuito 050-sysdiv2-ini
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Divisor del reloj del sistema entre 2, con valor inicial](#ficha-divisor-del-reloj-del-sistema-entre-2-con-valor-inicial)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Osciladores y fase](#osciladores-y-fase)  
* [Señal periódica digital](#se%C3%B1al-peri%C3%B3dica-digital)  
* [Fase inicial](#fase-inicial)  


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

# Osciladores y fase

Las señales periódicas se **repiten** en el tiempo. Tienen la peculiaridad de que quedan todalmente definidas especificando sus valores para un único **periodo** [0,T]. El resto de la señal se forma mediante la concatenación de infinitos periodos

Las modelamos mediante **un oscilador** que se representa mediante un **radio** que gira describiendo una **circunferencia**. Podemos pensar en este oscilador como un cronómetro que tiene una aguja que gira en sentido antihorario (sentido positivo de los ángulos). Esta aguja se mueve a una velocidad angular constante. El **ángulo φ** que determina la posición del radio lo denominamos **fase**

Es este **movimiento circular** el que nos permite modelar la idea de **repetición**. Transcurrido un tiempo igual al periodo la aguja habrá completado una vuelta completa, volviendo a empezar

En esta figura se representa el oscilador en diferentes fases: 0, 90, 180 y 270. Al cabo de un tiempo t=T, se encuentra de nuevo en la fase 0, pero ya ha dado una vuelta

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2-ini/osciladores-1.svg)  

# Señal periódica digital

La señales periódicas digitales las modelamos a partir de un oscilador y una **función de fase**, que nos indica el valor de la señal en función de la **fase**. Matemáticamente las definimos así:

$$
f(φ) = 
\begin{cases}
0 & \text{si } φ \in [0, 180] \\
1 & \text{si } a \in (-180, 0]
\end{cases}
$$

El oscilador va dando vueltas. Según en la región que se encuentre la fase, la señal digital se pone a `0` ó a `1`. Esto se muestra gráficamente en la siguiente figura. Cuando la aguja está en el semicírculo superior, la señal digital está a `0`. Cuando entra en el semicírculo inferior, la señal se pone a `1`. Así es como se genera cada periodo de la señal

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2-ini/osciladores-2.svg)  

Las transiciones de un estado a otro de la señal se producen en las fases 0 y 180

# Fase inicial

🚧 TODO 🚧

