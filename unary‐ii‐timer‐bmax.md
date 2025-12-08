# Circuito 051-unary-ii-timer-bmax
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90timer) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii) |
|----|----|---| 

# Contenido

* [Ficha: Señal bmax. Máximo NO alcanzado](#ficha-se%C3%B1al-bmax-m%C3%A1ximo-no-alcanzado)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Circuito Pulse0-2](#circuito-pulse0-2)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Importancia del circuito](#importancia-del-circuito)  
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  


# Ficha: Señal bmax. Máximo NO alcanzado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-timer-bmax/unary-ii-timer-bmax.svg)  

* **Circuito Icestudio**: [unary-ii-timer-bmax.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-timer-bmax/unary-ii-timer-bmax.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-timer-bmax/unary-ii-timer-bmax.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-timer-bmax/unary-ii-timer-bmax.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-timer-bmax/unary-ii-timer-bmax.png?raw=true))  

# Descripción

El circuito es un **temporizador unario de 2 marcas** similar a [unary-ii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90timer), pero añadiendo una señal nueva: **bmax**. El significado del nombre es: **below max**. Esta señal es la **inversa** de **MAX**. Su comportamiento se describe así:

* **bmax=1**: El contador unario NO ha alcanzado el valor máximo, está por debajo
* **bmax=0**: El contador NO está por debajo del máximo, está en el máximo

La señal **bmax** la utilizaremos mucho en circuitos futuros. Es la señal que se usa para permitir que los bits `1` avancen al siguiente biestable D, mientras la cuenta no ha alcanzado su valor máximo. Cuando se llega al máximo hace que los biestables se reseteen. Cuando se utiliza con esos propósitos recibe el nombre de **ena**, para indicar que es una señal de habilitación

# Cronograma

En esta gráfica se muestra la **señal bmax**, junto a **MAX**. Como se trata de un contador unario de 2 marcas, la cuenta se realiza en los ciclos **0**, **1** y **2**. En el ciclo 2 es cuando se ha alcanzado el máximo (MAX se pone a '1'), mientras que en los ciclos 0 y 1 estamos por debajo, por lo que bmax está a `1`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-timer-bmax/cronograma.svg)  

Observamos también que la señal **bmax** es en realidad un **Pulso** que comienza en el ciclo 0 (pulso inicial) y que tiene una anchura de 2 ciclos. Por ello a esta función la denominamos **pulse0-2**: Un pulso inicial de anchura 2

# Medición con el analizador lógico

Realizamos la **medición** de las señales **MAX** y **bmax**. Necesitamos utilizar la señal **time0**, para detectar el **BIT-BANG**. También añadimos la señal **clk** para observar los **ciclos**, y comprobar que la anchura de **bmax** es efectivamente de 2 ciclos

Este es el resultado:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-timer-bmax/measure-1.png)  

Comprobamos que:

* Las señales MAX y bmax son complementarias (una es la negada de la otra)
* La señal bmax es un pulso inicial de 2 ciclos de duración

# Circuito Pulse0-2

El circuito **Pulse0-2** es el encargado de generar un pulso inicial de 2 ciclos de duración, que también denominamos función o señal Pulse0-2

Esta es la primera implementación

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-timer-bmax/PULSE0-2.svg)  

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  5       |  7680  | Celdas lógicas |
|  IO      |  3       |  256   | Bloques de E/S |

# Conceptos nuevos

* **Señal bmax**: Señal usada en los contadores unarios para indicar que no se ha alcanzado todavía el máximo. Es la negada de MAX

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Colección iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


