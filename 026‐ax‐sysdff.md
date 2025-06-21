| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/025%E2%80%90clk) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Elemento primitivo sys-dff (Biestable D)](#ficha-elemento-primitivo-sys-dff-biestable-d)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n) 
* [Biestable D del sistema](#biestable-d-del-sistema)  

# Ficha: Elemento primitivo sys-dff (Biestable D)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/026-ax-sysdff/ax-sysdff.svg)  

# Descargas

* **Circuito Icestudio**: [ax-sysdff.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/026-ax-sysdff/ax-sysdff.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/026-ax-sysdff/ax-sysdff.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/026-ax-sysdff/ax-sysdff.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/026-ax-sysdff/ax-sysdff.png))  

# Descripción

En este circuito se presenta el último **elemento primitivo**: El **biestable D** del sistema. Se trata de un **elemento secuencial**, que **almacena 1 bit**. Tiene 2 entradas. Una es la del reloj,  `clk` y la otra es de datos, `d`. Tiene una única salida, `q`, que es el valor almacenado en el biestable

El valor del biestable, por defecto es `0`. Es el valor que tiene almacenado en el **ciclo 0**, cuando arranca el circuito

Por la entrada `d` se conecta un `1` constante. La salida `q` está conectada a un LED para ver el resultado

El **funcionamiento del circuito** es el siguiente. En el **ciclo 0** el **LED está apagado**, porque el biestable está a '0'. Cuando llega el **flanco de subida del reloj**, se **captura** el `1` que llega por su entrada, y pasa a ser el nuevo valor almacenado en el biestable. Por ello el LED **se enciende**

Es decir, que este circuito tiene apagado el LED en el **ciclo 0** y lo enciende en el **ciclo 1**. En el resto de ciclos permanece encendido (hasta que se apague o reinicie el circuito)

# Biestable D del sistema

🚧 TODO 🚧


Se introduce el funcionamiento de la **puerta OR**. Es un **elemento primitivo** que permite **combinar** dos bits en uno. En este circuito se hace una **prueba MANUAL**. Las dos entradas de la puerta OR, denotadas como `a` y `b` se conectan a los **dos pulsadores** de la placa Alhambra-II. La salida de la OR, `x`, se conecta al **LED** del pin `D0`

El circuito, cuando NO está apretado ningún pulsador, mantiene el **LED apagado**. En el resto de casos, el **LED se enciende**. Es decir, si apretamos el pulsador `SW1`, o el `SW2` o ambos, el LED se enciende




* Introducción del biestable del sistema. (MUY IMPORTANTE!). 
* El circuito que implementa es STEP0 (un escalon en ciclo 0).
* Primera señal variable. 
* Concepto del tiempo. 
* Dos instantes: ciclo 0 y ciclo 1. 
* Funcionamiento sys-dff: captura muy rápido... todo el rato. 
* Este circuito es también un contador unario, que solo cuenta hasta 1... igual se puede menciar despues...