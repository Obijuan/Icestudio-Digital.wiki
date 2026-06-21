# Circuito 073-1hot-iii
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90ii) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador 1-hot de 3 marcas](#ficha-contador-one-hot-de-3-marcas)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Contando hasta el ciclo 2](#contando-hasta-el-ciclo-2)  
* [Estado del circuito](#estado-del-circuito)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos)  
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Contador one-hot de 3 marcas

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-iii/1hot-iii.svg)  

# Descargas

* **Circuito Icestudio**: [1hot-iii.ice](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/1hot-iii/1hot-iii.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/1hot-iii/1hot-iii.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-iii/1hot-iii.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-iii/1hot-iii.png?raw=true))  

# Descripción

Contador **1-hot** de **3 marcas**, que se incrementa en cada ciclo. Comienza en el ciclo 0, alcanza su valor máximo en el ciclo 2 y luego entra en **overflow** (Valores inválidos)

* **Ciclo 0**: 🟢️▪️▪️ (100)
* **Ciclo 1**: ▪️🟢️▪️ (010)
* **Ciclo 2**: ▪️▪️🟢️ (001) Valor máximo
* **Ciclo 3**: ▪️▪️▪️ (000) Overflow
* **Ciclo 4**: ▪️▪️▪️ (000) Overflow

El circuito tiene **3 biestables**, una para cada "casilla" por donde se mueve la marca. En esta tabla se muestra la evolución del estado

| Biestable B2 | Bietable B1 | Biestable B0 | Descripción |
|--------------|-------------|--------------|-------------|
|  1           | 0           |  0           | Estado inicial. Cuenta a 0 |
|  0           | 1           |  0           | Desplazamiento a la derecha. Cuenta a 1 |
|  0           | 0           |  1           | Desplazamiento a la derecha. Cuenta a 2. Valor máximo alcanzado |
|  0           | 0           |  0           | Tablero vacío. Overflow. Valor inválido. Etado final |
|  0           | 0           |  0           | ... |

El contador alcanza su **valor máximo** en el **ciclo 2**, con el valor `001`. A partir del siguiente ciclo la ficha sale del tablero, por lo que el tablero queda vacío y ya no hay más desplazamientos. Es un valor erróneo, que en este caso indica que el contador ha hecho **overflow**. Permanece en este estado indefinidamente, hasta que se quite la alimentación

La salida del Biestable B0 es la **señal MAX**, que ya conocemos. Indica que el contador ha llegado a su valor máximo. Es un **tic** para indicar el evento de **cuenta máxima alcanzada**

# Contando hasta el ciclo 2

El circuito tiene 3 biestables, que representan las 3 casillas del tablero. La casilla izquierda es la cuenta 0 y la derecha la cuenta 2. En esta figura se representa la evolución del estado a medida que transcurren los ciclos

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-iii/cuenta-1.svg)  

La salida de estos biestables está conectada a los LEDs 2, 1 y 0 respectivamente. Si pudiésemos ver el funcionamiento del circuito a cámara lenta, veríamos cómo en estos LEDs aparece la cuenta 1-hot, en la que el LED de la izquierda avanza hacia la derecha hasta que sale fuera y el contador entra en overflow

En esta **animación** veríamos esta cuenta:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-iii/cuenta-2.gif)  

# Estado del circuito

El estado del circuito está definido por sus **3 biestables**. En total este circuito puede tener 2³=8 estados, pero de ellos sólo 3 son válidos. Los que se corresponden a los valores `100`, `010` y `001`. El estado `000` es el que indica overflow

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-iii/estado.svg)  

# Diagrama de estado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-iii/diagrama-estado.svg)  

El estado final es el de overflow, donde permanece **indefinidamente** hasta que se quite la alimentación

# Cronograma

🚧 TODO 🚧

Es mismo que para el circuito [shift](https://github.com/Obijuan/Icestudio-Digital/wiki/shift)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-ii/cronograma-1.svg)  

# Medición con el analizador lógico

🚧 TODO 🚧

Es similar al del circuito [shift](https://github.com/Obijuan/Icestudio-Digital/wiki/shift)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-ii/meassure.png)  

# Recursos

🚧 TODO 🚧

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  5       |  7680  | Celdas lógicas |
|  IO      |  3       |  256   | Bloques de E/S |

# Conceptos nuevos

🚧 TODO 🚧

* **Codificación 1-hot**: Representación de números unarios en los que sólo hay una marca. Esta marca es un puntero o ficha cuya posición indica el número
* **Contador 1-hot**: Un circuito que cuenta ciclos utilizando la codificación 1-hot
* Este circuito es la base del **pensamiento espacial** y de los **autómatas**

# Enlaces

🚧 TODO 🚧

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [CT18: Fundamentos. Sistema Unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


