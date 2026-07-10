# Circuito 077-zero-sreg-1hot-iii-timer
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90iii%E2%80%90timer) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Temporizador 1-hot de 3 biestables con representacion zero-sreg](#ficha-temporizador-1-hot-de-3-biestables-con-implementaci%C3%B3n-zero-sreg)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Temporizador 1-hot de 3 biestables con implementación zero-sreg

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/zero-sreg-1hot-iii-timer/sreg-1hot-iii-timer.svg)  

# Descargas

* **Circuito Icestudio**: [sreg-1hot-ii-timer.ice](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/sreg-1hot-iii-timer/sreg-1hot-iii-timer.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-1hot-iii-timer/sreg-1hot-iii-timer.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-1hot-iii-timer/sreg-1hot-iii-timer.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-1hot-iii-timer/sreg-1hot-iii-timer.png?raw=true))  

# Descripción

Temporizador unario de 3 biestables, implementando con un **registro de desplazamiento**. Este circuito es equivalente a [1hot-iii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90iii%E2%80%90timer): su comportamiento es exactamente el mismo. Pero los dos biestables de menor peso se han **encapsulado** en un registro de desplazamiento, haciendo que sea más compacto y más fácil de entender

Comienza la cuenta en el ciclo 0, con un valor de `0`, y activa la señal `max` cuando se llega al ciclo 2. Cuanta por tanto desde 0 hasta 2, igual que [1hot-iii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90iii%E2%80%90timer)

🚧 TODO 🚧

# Diagrama de estados

Este es el **diagrama de estado** del circuito **1hot-iii-timer**, que es similar al de [1hot-iii](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90iii). El estado inicial es `000`, que representa la cuenta 0 (ciclo 0)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-iii-timer/diagrama-estado.svg)  

En el siguiente ciclo se pasa al estado `010` (ciclo 1), y en el siguiente al `001` (ciclo 2) y se activa la señal `max` para indicar que se ha llegado a la cuenta máxima. En el siguiente ciclo se produce el **desbordamiento** (overflow)

# Cronograma

La salida del circuito **1hot-iii-timer** es la **señal MAX** que se toma del biestable de más a la derecha

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-iii-timer/cronograma.svg)  

La señal MAX es la que se saca de **B0**. Es un tic en el ciclo 1

El tic se pone a `1` cuando el contador a alcanzado su **valor máximo**

# Medición con el analizador lógico

Realizamos la **medición** de la señal MAX. Necesitamos utilizar la señal **time0**, para detectar el **BIT-BANG**

Este es el resultado:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-iii-timer/measure.png)  

# Recursos


| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  5       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

* No hay conceptos nuevos

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 







