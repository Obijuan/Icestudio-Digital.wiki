# Circuito 040-unary-iii
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90bmax) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario de ciclos, de 3 marcas](#ficha-contador-unario-de-ciclos-de-3-marcas)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Contando hasta el ciclo 3](#contando-hasta-el-ciclo-3)  

# Ficha: Contador unario de ciclos, de 3 marcas

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/unary-iii.svg)  

* **Circuito Icestudio**: [unary-iii.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/unary-iii.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/unary-iii.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/unary-iii.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/unary-iii.png?raw=true))  

# Descripción

Este circuito es un **contador unario** de **3 marcas**, y se incrementa en cada ciclo. Comienza en el **ciclo 0** sin marcas y llega al **ciclo 3** con 3 marcas. La cuenta unaría que realiza se representa así:

* **Ciclo 0**: Ninguna marca
* **Ciclo 1**: 🟢️ (una marca)
* **Ciclo 2**: 🟢️🟢️ (Dos marcas)
* **Ciclo 3**: 🟢️🟢️🟢️ (Tres marcas)

Puedes encontrar más información sobre el **sistema unario** en el [cuaderno ténico CT18: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

El circuito tiene **3 biestables**, cada uno almacena una marca. En esta tabla se muestra la **evolución del estado**:

| Biestable B1 | Biestable B2 | Biestable B3 | Descripción |
|--------------|--------------|--------------|-------------|
|    0         |  0           | 0            | Estado inicial. Cuenta a 0 |
|    1         |  0           | 0            | Una marca. Cuenta a 1  |
|    1         |  1           | 0            | Dos marcas. Cuenta a 2 |
|    1         |  1           | 1            | Tres marcas. Cuenta a 3. Estado final |
| ...          | ...          | ...          | Estado final |

El contador llega hasta `111` (🟢️🟢️🟢️, tres marcas), y se queda en este estado

Lo que cuenta **son ciclos**. En esta tabla se resume la cuenta unaria de los ciclos:

| Ciclo | Cuenta unaria | Cuenta decimal | Descripción |
|-------|---------------|----------------|-------------|
|  0    |               |   0            | Estado inicial. Ciclo actual: 0 |
|  1    |   🟢️          |   1            | Ciclo actual: 1   |
|  2    |   🟢️🟢️        |   2            | Estado final. Ciclo actual: 2  |
|  3    |   🟢️🟢️🟢️      |   3            | Estado final. Ciclo actual: 3 (ó mayor) |

A partir del ciclo 3 la cuenta alcanza su valor **máximo** y por tanto el contador **satura**

La salida del Biestable **B0** es la **señal MAX**, que ya conocemos. Indica que el contador ha llegado a su valor máximo. Si la negamos, obtenemos la señal **bmax**, que está a `1` mientras el contador NO ha alcanzado el máximo

# Contando hasta el ciclo 3

Como tenemos **3 biestables**, sólo podemos representar **3 marcas** y por tanto sólo podemos **contar hasta 3**. En esta figura se representa la evolución del estado a medida que transcurren los ciclos. En vez de los valores `1` y `0` se utiliza la marca 🟢️ y su ausencia

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/cuenta-1.svg)  

La salida de estos biestables está conectada a los **LEDs 7**, **6** y **5** respectivamente. Si pudiésemos ver el funcionamiento del circuito a **cámara lenta**, veríamos cómo en estos **LEDs** aparece la **cuenta en unario**, que nos indica **el ciclo en el que estamos**, hasta que se alcanza el **valor máximo** (3), donde saturamos y ya no sabemos exactamente en qué ciclo estamos

En esta **animación** veríamos esta cuenta:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii/cuenta-2.gif)  


🚧 (DEBUG)
🚧 TODO 🚧




Aunque es una forma muy rudimentaria, mirando el estado sabemos en qué ciclo estamos:

* **Estado 00**: 100% de seguridad que estamos en el ciclo 0
* **Estado 10**: 100% de seguridad que estamos en el ciclo 1
* **Estado 11**: 
  - Si flanco de subida en biestable B0, 100% que estamos en el ciclo 2
  _ Resto de casos, 100% seguro que estamos en un ciclo mayor a 2. Es decir, que podemos garantizar que al menos han pasado 2 ciclos desde el arranque del circuito


🚧 TODO 🚧

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/measure-1.png)  