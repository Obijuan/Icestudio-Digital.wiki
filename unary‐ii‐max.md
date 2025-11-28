# Circuito 039-unary-ii-max
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90bmax) |
|----|----|---| 

# Contenido

* [Ficha: Señal MAX. 2 Ciclos transcurridos](#ficha-se%C3%B1al-max-2-ciclos-transcurridos)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  



🚧 TODO 🚧  

# Ficha: Señal MAX. 2 Ciclos transcurridos

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-max/unary-ii-max.svg)  

# Descargas

* **Circuito Icestudio**: [unary-ii-max.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-max/unary-ii-max.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-max/unary-ii-max.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-max/unary-ii-max.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-max/unary-ii-max.png?raw=true))  

# Descripción

Este circuito es prácticamente igual a [unary-ii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii), pero la cuenta es **interna**. NO se muestra en los LEDs. El circuito informa a través de su **señal MAX**, que la cuenta ha alcanzado su **valor máximo**. O lo que es lo mismo, que **han transcurrido 2 ciclos**

Es en realidad un circuito que empieza a contar ciclos en el **ciclo 0**, y activa su señal MAX cuando se ha alcanzado el **ciclo 2**. Es decir, que **se dispara** en el ciclo 2. El valor de la cuenta no nos interesa, sólo si han transcurrido los 2 ciclos

# Diagrama de estados

Este es el **diagrama de estado** del circuito **unary-ii-max**, que es similar al de [unary-ii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii). El estado inicial es `00`, que representa la cuenta 0 (ciclo 0)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-max/diagrama-estado.svg)  

En el siguiente ciclo se pasa al estado `10` (ciclo 1 en unario) y luego al estado final `11` (ciclo 2 en unario). En este estado es cuando se activa la señal MAX para indicar que han transcurrido los 2 ciclos

# Cronograma

🚧 TODO 🚧  

La salida del circuito **unary-ii** la podemos tomar de cualquiera de los biestables **B1** ó **B0**. La señal correspondiente a **B1** es la que ya conocemos del circuito [sysclk-conn](https://github.com/Obijuan/Icestudio-Digital/wiki/sysclk%E2%80%90conn): un escalón en el ciclo 1. Esta señal se puede utilizar como **señal de arranque** para señalizar a otro circuito que puede comenzar

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii/cronograma.svg)  

La señal nueva es la que se saca de **B0**. Es un escalón en el ciclo 2. O lo que es lo mismo, un escalón en el ciclo 1 al que se le aplica un retraso de 1 ciclo

Pero esta señal, además, tiene otro significado muy importante cuando estamos utilizando este circuito como **contador de ciclos**: La señal **MAX**

Esta señal se pone a `1` cuando el contador a alcanzado su **valor máximo**. Nos está indicado en qué ciclo el bit `1` que se desplaza llega al biestable de más  a la derecha, y por tanto ya no se podrá propagar más

🚧 TODO 🚧  

