| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/004%E2%80%90input) | Navegar por los circuitos | 🔵  |
|----|----|---| 

# Contenido

* [Ficha: etiquetas](#ficha-etiquetas)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Etiquetas](#etiquetas)  
* [Circuito LED-INF](#circuito-led-inf)  

# Ficha: Etiquetas

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/005-label/label.svg)  

# Descargas

* **Circuito Icestudio**: [label.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/005-label/label.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/005-label/label.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/005-label/label.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/005-label/label.png?raw=true))  

# Descripción

Este circuito mantiene **un LED encendido infinitamente**. Es un circuito **equivalente** a [ax-bit1](https://github.com/Obijuan/Icestudio-Digital/wiki/001%E2%80%90ax%E2%80%90bit1). PERO se implementa de una manera diferente, utilizando el concepto de **etiqueta**

Una **etiqueta** es un **elemento FICTICIO**, o META-ELEMENTO, que representa **un cable**. El extremo izquierdo del cable se implementa con lo que llamamos la **etiqueta de salida**, accesible desde icestudio en el menú `basic/output label` (Por eso llamamos a este bloque `basic.output label`. El extremo derecho del cable se representa con la **etiqueta de entrada**, accesible desde `basic/input label` (Lo llamamos `basic.input label`)

El circuito es en realidad un **META-CIRCUITO**. Al sintetizarlo se convierte en el mismo circuito que [ax-bit1](https://github.com/Obijuan/Icestudio-Digital/wiki/001%E2%80%90ax%E2%80%90bit1). Si mirásemos con rayos x el interior de la FPGA NO veríamos ninguna etiqueta. Lo que vemos son sus **cables** equivalentes

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/005-label/descripcion-01.svg)  

# Etiquetas

¿Por qué definimos etiquetas? ¿No es mejor tirar los cables directamente en el diseño inicial? Si el circuito tiene pocos cables, y estos son cortos, no hay ningun problema. PERO en la mayoría de los diseños hay MUCHOS cables y muy largos, lo que complica mucho el diseño y su visualización. Recordemos que los cables son uno de los **elementos básicos** de los circuitos digitales

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/005-label/etiquetas-01.jpg)  

Por ello, en el diseño, se hace esta **abstracción** de las etiquetas. Los diseños quedan mucho más **limpios** y **fáciles de entender**

Las etiquetas siempre vienen al menos por **pares**: la etiqueta izquierda y la derecha. Ambas deben tener siempre el **mismo nombre**, o de lo contrario se referirán a cables diferentes. Para colocarlas bien se ponen individualmente los bloques en el menú `basic.output label` y `basic.input label`. Una opción más cómoda es usar la opción `basic.paired labels`, que permite poner las dos etiquetas, de entrada y salida, con el mismo nombre

Como regla nemotécnica sólo hay que saber que las **etiquetas de entrada** son similares a los **pines de entrada** y las **etiquetas de salida** a los **pines de salida**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/005-label/etiquetas-02.svg)  

# Circuito: LED-INF

Este circuito es la **tercera implementación** de LED-INF: el circuito que mantiene encendido un LED indefinidamente

 🚧 TODO 🚧  

