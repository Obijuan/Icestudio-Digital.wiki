# Circuito 041-unary-n
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario de ciclos, de N marcas](#ficha-contador-unario-de-ciclos-de-n-marcas)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Contando hasta el ciclo N](#contando-hasta-el-ciclo-n)  
* [Caso de estudio: Contador unario de 12 biestables](#caso-de-estudio-contador-unario-de-12-biestables)  


# Ficha: Contador unario de ciclos de N marcas

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-n.svg)  

* **Circuito Icestudio**: Caso de estudio: [unary-12.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-12.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-n.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-n.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-n.png?raw=true))  

# Descripción

Este circuito es en realidad un **esquema de circuito**, que generaliza la idea de un contador unario de N marcas. Si queremos **contar hasta N**, necesitamos **conectar en serie N biestables D del sistema**. Ya sabemos construir contadores genéricos de N marcas, que cuentan hasta el ciclo N

De esta manera, con este esquema podemos construir **cualquier** contador unario. Esto es muy útil porque significa que ya podemos medir, en principio, **cualquier intervalo de tiempo** a partir del **ciclo 0**

# Contando hasta el ciclo N

Como tenemos **N biestables**, sólo podemos representar **N marcas** y por tanto sólo podemos **contar hasta N**. En esta figura se representa la evolución del estado a medida que transcurren los ciclos. En vez de los valores `1` y `0` se utiliza la marca 🟢️ y su ausencia

(DEBUG)  
🚧 TODO 🚧  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/cuenta-1.svg)  

La salida de estos biestables está conectada a los **LEDs 7**, **6** y **5** respectivamente. Si pudiésemos ver el funcionamiento del circuito a **cámara lenta**, veríamos cómo en estos **LEDs** aparece la **cuenta en unario**, que nos indica **el ciclo en el que estamos**, hasta que se alcanza el **valor máximo** (3), donde saturamos y ya no sabemos exactamente en qué ciclo estamos

En esta **animación** veríamos esta cuenta:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/cuenta-2.gif)  

Aunque es una forma muy rudimentaria, mirando el estado sabemos en qué ciclo estamos:

* **Estado 00**: Estamos en el ciclo 0
* **Estado 10**: Estamos en el ciclo 1
* **Estado 11**: Estamos en el ciclo 2
* **Estado 111**: 
  - Si flanco de subida en biestable B0, 100% que estamos en el ciclo 3
  - Resto de casos, 100% seguro que estamos en un ciclo mayor a 3. Es decir, que podemos garantizar que al menos han pasado 3 ciclos desde el arranque del circuito

# Caso de estudio: Contador unario de 12 Biestables



(DEBUG)  
🚧 TODO 🚧  

* Cuanta tiempo! Hasta donde queramos
* Problema de los recursos!
* Cuántos biestables necesitamos para contar 1 segundo?

