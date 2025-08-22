# Circuito 046-unary-iii-rst
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90rst) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario de 3 marcas con Reset](#ficha-contador-unario-de-3-marcas-con-reset)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Ruta de datos y control](#ruta-de-datos-y-control)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  


# Ficha: Contador unario de 3 marcas con reset

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/unary-iii-rst.svg)  

# Descargas

* **Circuito Icestudio**: [unary-iii-rst.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/unary-iii-rst.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/unary-iii-rst.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/unary-iii-rst.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/unary-iii-rst.png?raw=true))  

# Descripción

Este circuito es un contador unario de 3 marcas, similar a [unary-iii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii), con entrada de **reset**. Es una extensión a **3 bits** del contador unario de 2 marcas: [unary-ii-rst](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90rst). Esto nos permite ver cómo generalizar para obtener un contador unario de n marcas con reset. Sólo hay que extender hacia la derecha el circuito, anadiendo un biestable y una puerta AND, que es el elemento de control que permite poner a 0 el biestable

# Ruta de datos y control

En este figura se muestra el esquema del circuito, para entender **su esencia**. La idea general es que hay dos elementos de control (las puertas AND) que permiten la interconexión entre los biestables, aunque debido al **principio de la AND transparente** la ANDs de la izquierda se ha simplificado

La **señal de reset**, modificada mediante la NOT que no se muestra en el esquema, es la que controla directamente a estos elementos. La genera el circuito de control
    
![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-rst/ruta-datos-control-1.svg)  

La clave del reset es que esta señal de control es **la misma** para ambos elementos, a diferencia de los circuitos anteriores que se usaban 2 señales de control

# Microórden Reset

Las señales de control, generadas en el circuito de control, reciben el nombre genérico de **microórdenes**. Decimos que este circuito de control genera la **microórden Reset**. En realidad viene del exterior, y es manual, pero el circuito de control realiza un procesamiento (puerta NOT) y a su salida se obtiene la señal que realiza la acción del reset

En esta figura se muestra un circuito de control genérico, que incluye la **microórden de Reset**, además de muchas otras

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-rst/control-microordenes.svg)  

# Evolución del estado

Partimos de un estado genérico cualquiera, que puede ser `00`, `01` ó `11`. Nos es indiferente. En el **ciclo i** se aprieta el pulsador `SW1`, lo que provoca que el estado pase a `00` en el siguiente ciclo (i+1). Estamos en el **estado inicial**. Mientras el pulsador esté apretado, el circuito permanece en este estado inicial

En el **ciclo j** se suelta el pulsador, por lo que en el siguiente ciclo (j+1) la cuenta comienza (I) y en el siguiente alcanza el máximo (II). Permanecerá en su valor máximo hasta que se vuelva a apretar el **reset**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-rst/estado-1.svg)  

# Cronograma

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-rst/cronograma.svg)  

# Medición con el analizador lógico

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
