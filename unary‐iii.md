# Circuito 040-unary-iii
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90bmax) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario de ciclos, de 3 marcas](#ficha-contador-unario-de-ciclos-de-3-marcas)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Contando hasta el ciclo 3](#contando-hasta-el-ciclo-3)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Circuito UCONT3](#circuito-ucont3)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Importancia del circuito](#importancia-del-circuito)  
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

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

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/cuenta-2.gif)  

Aunque es una forma muy rudimentaria, mirando el estado sabemos en qué ciclo estamos:

* **Estado 00**: Estamos en el ciclo 0
* **Estado 10**: Estamos en el ciclo 1
* **Estado 11**: Estamos en el ciclo 2
* **Estado 111**: 
  - Si flanco de subida en biestable B0, 100% que estamos en el ciclo 3
  - Resto de casos, 100% seguro que estamos en un ciclo mayor a 3. Es decir, que podemos garantizar que al menos han pasado 3 ciclos desde el arranque del circuito

# Diagrama de estados

Este es el **diagrama de estado** del circuito **unary-iii**. El estado inicial es `000`, que representa la cuenta 0 (ciclo 0)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/diagrama-estados.svg)  

En el siguiente ciclo se pasa al estado `100` (ciclo 1 en unario), luego al estado `110` y por último al estado final `111` (ciclo 3 en unario). A partir del ciclo 3, el estado siempre es `111`, y no se producen más cambios: Ya no hay movimiento de marcas en el tablero 

# Cronograma

🚧 (DEBUG)
🚧 TODO 🚧

La salida del circuito **unary-ii** la podemos tomar de cualquiera de los biestables **B1** ó **B0**. La señal correspondiente a **B1** es la que ya conocemos del circuito [sysclk-conn](https://github.com/Obijuan/Icestudio-Digital/wiki/sysclk%E2%80%90conn): un escalón en el ciclo 1. Esta señal se puede utilizar como **señal de arranque** para señalizar a otro circuito que puede comenzar

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii/cronograma.svg)  

La señal nueva es la que se saca de **B0**. Es un escalón en el ciclo 2. O lo que es lo mismo, un escalón en el ciclo 1 al que se le aplica un retraso de 1 ciclo

Pero esta señal, además, tiene otro significado muy importante cuando estamos utilizando este circuito como **contador de ciclos**: La señal **MAX**

Esta señal se pone a `1` cuando el contador a alcanzado su **valor máximo**. Nos está indicado en qué ciclo el bit `1` que se desplaza llega al biestable de más  a la derecha, y por tanto ya no se podrá propagar más

# Circuito UCONT3

El circuito **UCONT2** es un circuito que **cuenta en unario** en 2 LEDs. Como funciona a **la velocidad del reloj del sistema**, esto es, muy rápido, los humanos no apreciamos esta cuenta. Simplemente veremos cómo hay **2 LEDs encendidos**, correspondientes a las **2 marcas** de la cuenta unaria. El significado es: estamos en un **ciclo mayor a 2**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii/UCONT2.svg)  

# Medición con el analizador lógico

Realizamos la **medición** de las señales de los **dos biestables**. Necesitamos utilizar la señal **time0**, para detectar el **BIT-BANG**

Este es el resultado:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii/measure-1.png)  

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  3       |  7680  | Celdas lógicas |
|  IO      |  3       |  256   | Bloques de E/S |

# Conceptos nuevos

* **Contador**. Este es el primer circuito que realiza una cuenta, aunque de manera rudimentaria
* **Contador unario**. Este es el primer circuito que cuenta en unario, con dos marcas
* **Contador de tiempo**. Este es el primer circuito que cuenta tiempo. Es decir, que tiene noción de en qué ciclo estamos, y así poder reaccionar a eso
* **Señal MAX**: Es la señal que se pone a `1` cuando el contador alcanza **su valor máximo** (En los siguientes ciclos saturará)

# Importancia del circuito

El circuito **Unary-ii** es otro circuito **clave**, que abre muchas posibilidades nuevas:

* Debido al movimiento de sus bits, este circuito es capaz de **contar**. Esta es una **habilidad** nueva que hasta ahora NO TENIAMOS
* Además, lo que cuenta este circuito son **ciclos**. Esto nos permite **cronometrar**. Ahora sabemos cuánto tarda en llegar una señal, o activar una señal transcurridos un número de ciclos

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



🚧 (DEBUG)
🚧 TODO 🚧







🚧 TODO 🚧

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii/measure-1.png)  