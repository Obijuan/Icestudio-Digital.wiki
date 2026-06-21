# Circuito 074-1hot-n
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90iii) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador one-hot de N biestables](#ficha-contador-one-hot-de-n-biestables)  
* [Descripción](#descripci%C3%B3n)  
* [Contando hasta el ciclo N-1](#contando-hasta-el-ciclo-n-1)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Circuito TicN](#circuito-tic-n)  
* [Midiendo el tiempo](#midiendo-el-tiempo)  


🚧 TODO 🚧

# Ficha: Contador one-hot de N biestables

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/1hot-n.svg)  

# Descargas

* **Circuito Icestudio**: [1hot-13](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/1hot-13.ice?raw=true)  (Caso de estudio para N=13)
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/1hot-n/1hot-n.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/1hot-n.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/1hot-n.png?raw=true))  

# Descripción

Este circuito es en realidad un **esquema de circuito**, que generaliza la idea de **un contador 1-hot de N biestables**. Si queremos **contar hasta N**, necesitamos **conectar en serie N+1 biestables D del sistema**. O lo que es lo mismo, un **contador 1-hot de N biestables** puede contar hasta **N-1**

Con este esquema podemos construir **cualquier** contador 1-hot, de cualquier número de biestables y capaz de contar hasta cualquier número (siempre que haya espacio físico para incluir todos los biestables necesarios)

# Contando hasta el ciclo N-1

Como tenemos **N biestables**, hay **N casillas** por donde la marca se puede desplazar. Dado que en el biestable de la izquierda debe haber una marca inicial, este contador sólo puede **contar hasta N-1**. En esta figura se representa la evolución del estado a medida que transcurren los ciclos. En vez de los valores `1` y `0` se utiliza la marca 🟢️ y su ausencia

Los biestables los numeramos empezando por el de la izquierda, que es el N-1, hasta el de la derecha, que es el 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/cuenta-1.svg)  


Las salidas de los biestable están conectados a LEDs. Si pudiésemos ver el funcionamiento del circuito a **cámara lenta**, veríamos cómo la marca se va desplazando hacia la derecha, por las casillas (Biestables D), encendiendo el LEDs correspondiente, hasta que llega al último y se enciende el LED0. Esta es la señal que nos indica que se ha alcanzado el valor máximo. En el siguiente ciclo la marca sale del tablero y se obtiene un **valor inválido** del contador, que lo asociados a la condición de **overflow**

En esta **animación** veríamos esta cuenta:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/cuenta-2.gif)  

Observamos cómo se produce la cuenta 1-hot. En cada ciclo la marca se desplaza una posición a la derecha, hasta que en el ciclo N-1 llega al biestable N. En el ciclo N y siguientes el contador entra en overflow

# Diagrama de estados

Este es el **diagrama de estado** del circuito **1hot-n**. El estado inicial es `100...0` (que representa la cuenta 0 (ciclo 0)  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/diagrama-estados.svg)  

A partir del ciclo N, el estado siempre es `000...0`, que se corresponde con el **overflow**, y no se producen más cambios: Ya no hay movimiento de la marca en el tablero 

# Cronograma

Cuando tomamos la salida del último biestable (el del extremo derecho) del circuito **1hot-n**, lo que se obtiene es la función **tic-N**: Un pulso mínimo en el **ciclo N-1**. La salida del resot de biestables también devuelve un Tic, que indica el ciclo actual. Así, la salida de $B_0$ es un tic en el ciclo 0, la de $B_1$ en el 1... y la $B_{N-1}$ en el ciclo N-1

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/cronograma.svg) 

# Circuito Tic-N

El circuito **Tic-N** es un circuito que **cuenta** ciclos usando codificación 1-hot y que devuelve un tic cuando se ha alcanzado su valor máximo en el **ciclo N-1**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/Tic-N.svg)  

El tiempo que está la señal a nivel bajo, que es el mismo tiempo que tarda en activarse, lo representanmos mediante **D**. Es un tiempo igual a **N-1 ciclos**

# Midiendo el tiempo

La señal **MAX** tarda un tiempo **D** en activarse desde que se enciende el circuito. Este tiempo, medido en ciclos es **N-1**. Pero si lo medimos en tiempo, la duración **D** en **segundos** es de:

$$D = (N-1).T = \frac{N-1}{F_{sys}}$$

Donde **N** es el **número de biestables** del contador unario y **T** es el periodo de cada ciclo. Este periodo es la inversa de la frecuencia del reloj del sistema $F_{sys}$

Esta fórmula es muy **importante** porque nos permite determinar **cuántos biestables** necesitamos para esperar un tiempo **D**, o a la inversa, conocer cuánto tiempo tarda un contador de **N biestables**


🚧 TODO 🚧


