# Circuito 052-unary-iii-timer
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90timer%E2%80%90bmax) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/sreg%E2%80%90unary%E2%80%90ii%E2%80%90timer) |
|----|----|---| 

# Contenido

* [Ficha: Temporizador unario de 3 ciclos](#ficha-temporizador-unario-de-3-ciclos)  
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

# Ficha: Temporizador unario de 3 ciclos

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-timer/unary-iii-timer.svg)  

# Descargas

* **Circuito Icestudio**: [unary-iii-timer.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-timer/unary-iii-timer.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-timer/unary-iii-timer.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-timer/unary-iii-timer.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-timer/unary-iii-timer.png?raw=true))  

# Descripción

Es un **temporizador** unario de 3 marcas, que cuenta hasta el ciclo 3, y activa la señal **MAX**. Se construye a partir del contador unario de 3 marcas, [unary-iii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii), quedándose sólo con la salida del biestable derecho. El resto de biestables no están conectados hacia el exterior

# Diagrama de estados

El **diagrama de estado** es el mismo que el de [unary-iii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii)  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-timer/diagrama-estados.svg)  

# Cronograma

La salida del circuito **unary-iii-timer** es la **señal MAX** que se toma del biestable de más a la derecha

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-timer/cronograma.svg)  

La señal MAX es la que se saca de **B0**. Es un escalón en el ciclo 3

Esta señal se pone a `1` cuando el contador a alcanzado su **valor máximo**. Nos está indicado en qué ciclo el bit `1` que se desplaza llega al biestable de más  a la derecha, y por tanto ya no se podrá propagar más

# Medición con el analizador lógico

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-timer/measure-1.png)  

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

No hay conceptos nuevos en este circuito

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


