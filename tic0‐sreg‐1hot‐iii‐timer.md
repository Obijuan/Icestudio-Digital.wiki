# Circuito 079-tic0-sreg-1hot-iii-timer
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/tic0) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Temporizador 1-hot de 3 biestables con representacion tic0-sreg](#ficha-temporizador-1-hot-de-3-biestables-con-implementaci%C3%B3n-tic0-sreg)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Representación zero-sreg](#representaci%C3%B3n-zero-sreg)
* [Temporizadores de 2 ciclos: Unario vs 1hot](#temporizadorescontadores-de-2-ciclos-unario-vs-1hot)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Temporizador 1-hot de 3 biestables con implementación tic0-sreg

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0-sreg-1hot-iii-timer/tic0-sreg-1hot-iii-timer.svg)  

# Descargas

* **Circuito Icestudio**: [zero-sreg-1hot-iii-timer.ice](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/tic0-sreg-1hot-iii-timer/tic0-sreg-1hot-iii-timer.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0-sreg-1hot-iii-timer/tic0-sreg-1hot-iii-timer.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0-sreg-1hot-iii-timer/tic0-sreg-1hot-iii-timer.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0-sreg-1hot-iii-timer/tic0-sreg-1hot-iii-timer.png?raw=true))  

# Descripción

Temporizador unario de 3 biestables, equivalente a [zero-sreg-1hot-iii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/zero%E2%80%90sreg%E2%80%901hot%E2%80%90iii%E2%80%90timer): su comportamiento es exactamente el mismo. Está implementando utilizando el circuito [tic0](https://github.com/Obijuan/Icestudio-Digital/wiki/tic0) conectado en serie con un registro de desplazamiento

En total tiene 3 biestables. Uno para el **tic0** y dos en el **registro de desplazamiento**

Comienza la cuenta en el ciclo 0, donde aparece un tic inicial que se propaga por el registro de desplazamiento hasta que se activa la señal `max` en el ciclo 2. Cuanta por tanto desde 0 hasta 2, igual que [zero-sreg-1hot-iii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/zero%E2%80%90sreg%E2%80%901hot%E2%80%90iii%E2%80%90timer)

Esta forma de implementación del temporizador 1hot la denominamos **tic0-sreg**, por la conexión en serie de estas dos partes: El tic0 y el registro de desplazamiento

# Representación zero-sreg

Un temporizador 1-hot de 3 bits realiza esta cuenta:

|Ciclo | Valor | Cuenta   | Descripción |
|------|-------|----------|-------------|
| 0    | 100   |   0      | Inicio      |
| 1    | 010   |   1      | Cuenta en marcha |
| 2    | 001   |   2      | Valor máximo |
| 3    | 000   |  invalid | Overflow |

Aunque tiene 3 biestables, sólo cuenta 2 ciclos: transición del 0 al 1, y del 1 al 2. Sin embargo, con los contadores unarios obtenemos esta cuenta sólo con 2 biestables

En la representación tc0-sreg aislamos el biestable que representa el `0`, y lo separamos del resto de bits que funcionan igual que en el caso de los unarios: 2 bits cuentan 2 ciclos. Esto nos permite comparar más fácilmente los contadores unarios con los one hot

Esta representación es similar a la **zero-sreg**, pero permite construir los circuitos de forma un poco **más compacta**

# Temporizadores/contadores de 2 ciclos: Unario vs 1hot

🚧 TODO 🚧   

Aunque la codificación de las cuentas es diferente entre contadores unarios y 1hot, su comportamiento es similar. Para contar 2 ciclos necesitamos 2 biestables conectados en serie (un registro de desplazamiento de 2 bits). Lo que cambia es el bit que entra por la izquierda. En el caso de contadores unarios por la izquierda entra un bit constante 1. Sin embargo en los one hots entra un `tic`: un `1` en el ciclo 0 que luego se transforma en un `0`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/zero-sreg-1hot-iii-timer/unario-vs-1hot.svg)  

En la figura vemos la diferencia. Es el mismo registro de desplazamiento, de 2 bits. Por lo que la cuenta 2 ciclos. Pero el bit que determina el siguiente valor de la cuenta difiere

Se ve claramente cómo el 1hot tiene en realidad 3 biestables, pero como sólo 2 pertenecen al registro de desplazamiento, la cuenta es sólo hasta 2

En esta animación se muestra el funcionamiento de ambos:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/zero-sreg-1hot-iii-timer/unario-vs-1hot-anim.gif)  

# Diagrama de estados
🚧 TODO 🚧  
Este es el **diagrama de estado** del circuito **zero-sreg-1hot-iii-timer**, es el mismo que el de [1hot-iii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90iii%E2%80%90timer)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/zero-sreg-1hot-iii-timer/diagrama-estados.svg)  

# Cronograma
🚧 TODO 🚧  
El cronograma es el mismo que el de [1hot-iii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90iii%E2%80%90timer)

El estado se ha separado en sus dos partes mediante un guión `-`: el valor 0 y el registro de desplazamiento

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/zero-sreg-1hot-iii-timer/cronograma.svg)  

# Medición con el analizador lógico
🚧 TODO 🚧  
Realizamos la **medición** de la señal MAX. Necesitamos utilizar la señal **time0**, para detectar el **BIT-BANG**

Este es el resultado:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/zero-sreg-1hot-iii-timer/measure.png)  

# Recursos
🚧 TODO 🚧  
| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  5       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos
🚧 TODO 🚧  
* **Implementación zero-sreg**: Es la nomenclatura utilizada para indicar que el contador/timer 1-hot construido se divide en dos la unión en serie de dos partes: Un biestable inicializado a 1 que vale cero a partir del ciclo 1 y un registro de desplazamiento inicializado a 0. Esta representación permite comparar fácilmente los contadores unarios con los 1-hot

# Enlaces
🚧 TODO 🚧  
* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


