# Circuito 046-sreg-unary-iii-timer
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii%E2%80%90timer) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n) |
|----|----|---| 

# Contenido

* [Ficha: Temporizador unario-iii implementado con registro de desplazamiento](#ficha-temporizador-unario-iii-implementado-con-registro-de-desplazamiento)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Componente 03-sys-SR-basic](#componente-03-sys-sr-basic)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Temporizador unario-iii implementado con registro de desplazamiento

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-iii-timer/sreg-unary-iii-timer.svg)  

# Descargas

* **Circuito Icestudio**: [sreg-unary-iii-timer.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-iii-timer/sreg-unary-iii-timer.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-iii-timer/sreg-unary-iii-timer.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-iii-timer/sreg-unary-iii-timer.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-iii-timer/sreg-unary-iii-timer.png?raw=true))  

# Descripción

Se implementa el mismo circuito que [unary-iii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii%E2%80%90timer): es un **temporizador unario de 3 marcas** que activa la **señal MAX** (y enciende el LED) cuándo se alcanza el valor máximo de la cuenta: 🟢🟢🟢

Pero se implementa utilizando un **Registro de desplazamiento del sistema de 3 bits** encapsulado. Este **nuevo bloque** es similar al definido en [sreg‐02‐sys‐sr‐basic](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%9002%E2%80%90sys%E2%80%90sr%E2%80%90basic) que con un biestable addicional, conectado en serie con los 2 anteriors. Se encuentra en la [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki), y se llama **03-sys-SR-basic**

La entrada serie se conecta a la constante `1`, y así queda construido el temporizador. Por la salida serie se recibe un `1` al cabo de 3 ciclos

# Componente 03-Sys-SR-basic

🚧 TODO 🚧

El **componente 02-Sys-SR-basic** es el primero que hemos construido mediante **encapsulación** (abstracción). Se encuentra en la [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki), a partir de la versión 0.1.1. Por eso lo denominamos como **iceSRegs.02-Sys-SR-basic**

Se trata de un **registro de desplazamiento del sistema de 2 bits**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/icesreg-02-sys-sr-basic.svg)  

En esta figura se muestra el significado de todos los iconos situados dentro del bloque **02-Sys-SR-basic**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/icesreg-02-sys-sr-basic-2.svg)  

* **Icono chincheta** 📌: Se utiliza como símbolo en el biestable del sistema para indicar que **retiene** información. Es capaz de recordar 1 bit, durante 1 ciclo del reloj del sistema
* **Icono chinchetas** 📌📌: En el registro de desplazamiento se utilizan 2 chinchetas para indicar que el componente tiene más de 1 biestables (2 ó más biestables)
* **Número 2**: El número en la parte inferior izquierda indica que este componente tiene **2 biestables** conectados en serie
* **Flecha hacia la derecha** ➡️: Indica que los bits se desplazan desde la izquierda hacia la derecha. Es decir, desde la entrada hacia la salida

Este componente se considera **Básico** porque NO se tiene acceso a los biestables internos, sino que sólo al de la derecha (su salida). Y tampoco se pueden establecer su valores iniciales. Sus dos biestables tiene un valor inicial de `0`. El estado de este componente al arrancar es `00`


# Diagrama de estados

El **diagrama de estado** es el mismo que el de [unary-iii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii%E2%80%90timer)  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-iii-timer/diagrama-estados.svg)  

# Cronograma

El cronograma es el mismo que el del circuito [unary-iii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii%E2%80%90timer). La salida es la **señal MAX**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-iii-timer/cronograma.svg)  

La señal MAX es  un escalón en el ciclo 3

Esta señal se pone a `1` cuando el contador a alcanzado su **valor máximo**. Nos está indicado en qué ciclo el bit `1` que se desplaza llega al biestable de más  a la derecha, y por tanto ya no se podrá propagar más

# Medición con el analizador lógico

El resultado de la medición es el mismo que el del circuito [unary-iii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii%E2%80%90timer).

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-iii-timer/measure-01.png)  

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

🚧 TODO 🚧
No hay conceptos nuevos en este circuito

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki): Colección para Icestudio. Registro de desplazamiento
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


