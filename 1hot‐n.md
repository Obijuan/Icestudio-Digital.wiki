# Circuito 074-1hot-n
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90iii) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador one-hot de N biestables](#ficha-contador-one-hot-de-n-biestables)  
* [Descripción](#descripci%C3%B3n)  
* [Contando hasta el ciclo N-1](#contando-hasta-el-ciclo-n-1)  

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

🚧 TODO 🚧

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/cuenta-2.gif)  

Observamos cómo se produce la cuenta unaria. En cada ciclo aparece una marca nueva, hasta que en el ciclo N se genera la marca N, y se enciende el LED. En los ciclos sucesivos el LED permanece encendido

Mirando el LED0 sabemos cuánto se ha alcanzado el final de la cuenta, y por tanto sabemos cuánto tiempo ha pasado desde el inicio del circuito. ¡Lo que tenemos es un cronómetro unario!

🚧 TODO 🚧


