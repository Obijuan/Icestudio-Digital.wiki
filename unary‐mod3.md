# Circuito 047-unary-mod3
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii%E2%80%90rst) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario módulo 3](#ficha-contador-unario-m%C3%B3dulo-3)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Ruta de datos y control](#ruta-de-datos-y-control)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia) 

# Ficha: Contador unario módulo 3

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/unary-mod3.svg)  

# Descargas

* **Circuito Icestudio**: [unary-mod3.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/unary-mod3.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/unary-mod3.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/unary-mod3.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/unary-mod3.png?raw=true))  

# Descripción

Este circuito es un contador unario de **2 marcas**, que realiza la cuenta que ya conocemos: `00`, `10` y `11`. PERO tiene la particularidad de que vuelve automáticamente a la cuenta `00` tras llegar a su valor máximo `11`. Es decir, que es un contador que está **contando continuamente**, pero volviendo siempre al principio. Este tipo de contadores reciben el nombre de **contadores módulo N**, siendo N en número de estados por los que pasa el contador. En este circuito el circuito es **módulo 3**, ya que pasa por 3 cuentas diferentes: `00` (inicial), `10` y `11`(valor máximo)

¿Qué es lo que hace que el contador vuelve al comienzo al alcanzar el valor máximo? Utilizamos la señal **MAX** del contador, que es la que sale del biestable de más a la derecha, para realizar el **RESET** del circuito

De hecho, este circuito es muy parecido a [unary-ii-rst](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90rst), pero la señal de reset se obtiene **del propio circuito** en vez de llegar el exterior. Ahora el reset se realiza automáticamente, cada vez que se alcanza el valor máximo, en vez de hacerse de manera manual

Debido a esto, este es el **primer circuito** que está **constantemente en funcionando**. Y NUNCA PARA, hasta que no se quite la alimentación

# Ruta de datos y control

El contador unario de 2 marcas tiene la señal **MAX** que indica cuándo se ha alcanzado su valor máximo. Esta señal es la que se introduce en el **circuito de contol** para generar la microórden de **RESET** (en realidad la de enable, que es su negada) y esta es la que se **realimenta** en el propio circuito para provocar su vuelta al estado inicial

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/ruta-datos-control.svg)  

Es gracias a esta **señal de feedback** por lo que el circuito vuelve a su estado inicial y se realizan las **repeticiones**

# Evolución del estado

La cuenta empieza en el Ciclo 0, y se repite **periódicamente** cada 3 ciclos de reloj: `00`, `10` y `11`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/estado-1.svg)  

# Diagrama de estado

Las transiciones del estado se producen **en cada ciclo**, por eso no se pone la señal que genera esta transición. El diagrama de estados forma un **bucle espacial**, en el que se pasa de un estado al siguiente en cada ciclo, y del último se vuelve al primero

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/diagrama-estados.svg)  

Viendo este diagrama comprendemos perfectamente que el estado del circuito nunca para, y que está dando vueltas constantemente, a la velocidad del reloj del sistema. Se trata de un **diagrama de estados cerrado**, que da vueltas sobre sí mismo

# Cronograma

En el cronograma se aprecia cómo las señales D7 y D6 son **periódicas**. Se muestra su funcionamiento desde el ciclo 0, pero en realidad esto se propaga hasta el infinito, hasta que la alimentación se quite. El que las señales sean periódicas es debido a que su **estado** se repite, debido a la señal de **feedback**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/cronograma.svg)  

# Medición con el analizador lógico

🚧 TODO 🚧

En esta primera medición se muestra lo que ocurre en los primeros ciclos tras el **Bit-Bang**. El comportamiento es el mismo que el circuito [unary-ii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii): un contador unario de 2 marcas, que pasa por los estados `00`, `10` y `11`, donde alcanza su valor máximo

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-rst/measure-1.png)  

En esta medición se muestra lo que ocurre cuando se aprieta el pulsador de reset `RST`. Comprobamos que se pasa al estado inicial `00`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-rst/measure-2.png)  

En la última medición observamos lo que ocurre al soltar el botón de reset: la cuenta comienza

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-rst/measure-3.png)  

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  4       |  256   | Bloques de E/S |

# Conceptos nuevos

Este es el **primer circuito** que incluye una señal **rst** que permite hacer un **Reset manual del circuito**. En circuitos previos se producía un reset, pero NO a partir de una única señal de reset

* **Microórden**: Señal de salida del **circuito de control**, que se usa para gobernar los elmementos de control de la ruta de datos
* **Micrórden de Reset**: Señal, en lógica positiva, que lleva a todos los biestables de la ruta de datos a **su estado inicial**

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



🚧 TODO 🚧
* Contador modulo N --> N-1 marcas (biestables)
* Generación de señales PERIÓDICAS!
* Efecto visual en los LEDs!!




