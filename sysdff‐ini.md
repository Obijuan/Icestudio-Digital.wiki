# Circuito 031-sysdff-ini
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/sysclk%E2%80%90conn) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Principio del estado inicial](#ficha-principio-del-estado-inicial)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito real](#circuito-real)  

# Ficha: Principio del estado inicial

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/sysdff-ini.svg)  

# Descargas

* **Circuito Icestudio**: [sysdff-ini.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/sysdff-ini.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/sysdff-ini.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/sysdff-ini.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/sysdff-ini.png?raw=true))  

# Descripción

Este circuito es equivalente a [ax-sysdff](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff), pero estableciendo el valor del **estado inicial**. Este valor, si no se especifica, es de `0`. De manera genérica está determinado por el parámetro **INI**

El **estado inicial** se define como el valor que tiene el Biestable en el **ciclo 0**

El valor del **estado inicial** tiene un fuerte impacto en el funcionamiento del circuito, comportándose de diferentes maneras

Cuando `INI` es `0`, lo que se genera es una función escalón. El circuito es equivalente a [ax-sysdff](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff). Sin embargo, cuando `INI` es `1`, la señal de salida del biestable es siempre `1`. Es decir, que es una señal constante `1`, que está así indefinidamente, y desde el ciclo 0. Es equivalente al circuito [ax-bit1](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90bit1)  

Matemáticamente lo podemos describir así:

* **INI=0**: D0=step1() (Función escalón)
* **INI=1**: D0=1  (Bit 1 constante)
  
# Principio del estado inicial

Todo **biestable D** tiene un **estado inicial** que se puede configurar estableciendo su valor mediante su parámetro. Por defecto su valor es `0`. De esta forma, si no se añade ningún valor al parámetro, su estado inicial será `0`

# Circuito real

El valor del estado inicial tiene un fuerte impacto en el **circuito real** que se sintetiza. Cuando el valor del estado inicial (el del ciclo 0) es diferente al valor que llega por su entrada `d`, hay un **cambio de estado**. Debido a esto el **circuito real** es el mismo del diseño

(Dibujo)  


🚧 TODO 🚧

* Principio del estado inicial: Todo biestable tiene un estado inicial, que se establece mediante el parámetro ini. Por defecto su valor es 0