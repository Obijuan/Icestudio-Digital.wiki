# Circuito 040-unary-iii
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90bmax) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario de ciclos, de 3 marcas](#ficha-contador-unario-de-ciclos-de-3-marcas)  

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

El circuito tiene **3 biestables**, cada uno almacena una marca. 

🚧 TODO 🚧


Los dos biestables son las casillas donde puede o no haber marca. La representación anterior la podemos poner así en forma de tabla, a partir de los valores de los biestables

| Biestable B1 | Biestable B2 | Descripción |
|--------------|--------------|-------------|
|    0         |  0           | Estado inicial. Cuanta a 0 |
|    1         |  0           | Una marca. Cuenta a 1 |
|    1         |  1           | Dos marcas. Cuenta a 2. Estado final |
|    1         |  1           | Dos marcas. Cuenta a 2. Estado final |
| ...          | ...          | Estado final |

Vemos que este contador llega hasta `11` (🟢️🟢️, dos marcas), y se queda en este estado

¿Pero qué es lo que cuenta este contador?

Este contador tan básico en realidad **está contando ciclos**. La tabla la podemos redefinir así:

| Ciclo | Cuenta unaria | Cuenta decimal | Descripción |
|-------|---------------|----------------|-------------|
|  0    |               |   0            | Estado inicial. Ciclo actual: 0 |
|  1    |   🟢️          |   1            | Ciclo actual: 1   |
|  2    |   🟢️🟢️        |   2            | Estado final. Ciclo actual: 2 (ó mayor) |
|  3    |   🟢️🟢️        |   2            | Estado final... |

A partir del ciclo 2 la cuenta alcanza su valor máximo y por tanto el contador **satura**

Si nos fijamos en la salida del biestable **B0**, vemos que se pone a `1` **cuando alcanza el valor máximo**. Mirando la información de este biestable sabemos que el número de ciclos será >=2. En el **flanco de subida** de esta señal sabremos que estas exactamente en el **ciclo 2**

Por eso, esta señal la denominamos **MAX**. Hemos alcanzado el valor máximo. Estamos en saturación


![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/measure-1.png)  