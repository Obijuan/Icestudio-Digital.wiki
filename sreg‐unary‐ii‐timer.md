# Circuito 042-sreg-unary-ii-timer
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90timer) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90bmax) |
|----|----|---| 

# Contenido

* [Ficha: Temporizador unario-ii implementado con registro de desplazamiento](#ficha-temporizador-unario-ii-implementado-con-registro-de-desplazamiento)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de encapsulación](#principio-de-encapsulaci%C3%B3n)  
* [Componente 02-sys-SR-basic](#componente-02-sys-sr-basic)  
* [Implementación de 02-sys-SR-basic](#implementaci%C3%B3n-de-02-sys-sr-basic)  


🚧 TODO 🚧

# Ficha: Temporizador unario-ii implementado con registro de desplazamiento

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-timer/sreg-unary-ii-timer.svg)  

# Descargas

* **Circuito Icestudio**: [sreg-unary-ii-timer.ice](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/sreg-unary-ii-timer/sreg-unary-ii-timer.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-timer/sreg-unary-ii-timer.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-timer/sreg-unary-ii-timer.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-timer/sreg-unary-ii-timer.png?raw=true))  

# Descripción

Se implementa el mismo circuito que [unary-ii-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90timer): es un **temporizador unario de 2 marcas** que activa la **señal MAX** (y enciende el LED) cuándo se alcanza el valor máximo de la cuenta: 🟢🟢

En este circuito se aplica el **principio de encapsulación** para crear un **bloque nuevo** denominado **02-Sys-SR-basic**, que se encuentra en la colección [iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki). Se trata de un **registro de desplazamiento del sistema de 2 bits**, que se construye mediante la conexión serie de dos biestables del sistema. Por su **entrada serie** se introduce el valor constante `1` y por su **salida serie** se recibe ese mismo `1` dos ciclos después

Lo importante es que tenemos un **nuevo componente** que hace una función muy específica: retrasar su entrada 2 ciclos. Nos da igual cómo está implementado

Este principio es una de las grandes **herramientas intelectuales** que tenemos en la Ingeniería y las Ciencias: **la abstracción**

# Principio de encapsulación

Dado un circuito con una **funcionalidad específica**, creado a partir de **N elementos**, podemos construir un **bloque nuevo**, que contenga en su interior el circuito anterior. La funcionalidad de este nuevo bloque es la misma, pero su complejidad está "encapsulada". Esto nos permite usar el nuevo bloque para construir nuevos circuitos más complejos, sin necesidad de conocer los detalles internos. Hemos hecho **abstracción** de ellos y nos quedamos con lo esencial

Así, al usar el bloque **02-Sys-SR-basic** sabemos qué es lo que hace: Es un registro de desplazamiento de 2 bits hacia la derecha. Es decir, que es la conexión serie de 2 biestables del sistema. Podemos considerar este nuevo bloque como un componente primitivo, con el que poder construir otros circuitos. A partir de ahora, además de las puertas lógicas y el biestable DFF del sistema, contamos con **los registros de desplazamiento del sistema**

# Componente 02-Sys-SR-basic

El **componente 02-Sys-SR-basic** es el primero que hemos construido mediante **encapsulación** (abstracción). Se encuentra en la [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki), a partir de la versión 0.1.1. Por eso lo denominamos como **iceSRegs.02-Sys-SR-basic**

Se trata de un **registro de desplazamiento del sistema de 2 bits**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/icesreg-02-sys-sr-basic.svg)  

En esta figura se muestra el significado de todos los iconos situados dentro del bloque **02-Sys-SR-basic**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/icesreg-02-sys-sr-basic-2.svg)  

* **Icono chincheta** 📌: Se utiliza como símbolo en el biestable del sistema para indicar que **retiene** información. Es capaz de recordar 1 bit, durante 1 ciclo del reloj del sistema
* **Icono chinchetas** 📌📌: En el registro de desplazamiento se utilizan 2 chinchetas para indicar que el componente tiene más de 1 biestables (2 ó más biestables)
* **Número 2**: El número en la parte inferior izquierda indica que este componente tiene **2 biestables** conectados en serie
* **Flecha hacia la derecha** ➡️: Indica que los bits se desplazan desde la izquierda hacia la derecha. Es decir, desde la entrada hacia la salida

Este componente se considera **Básico** porque NO se tiene acceso a los biestables internos, sino que sólo al de la derecha (su salida). Y tampoco se pueden establecer su valores iniciales. Sus dos biestables tiene un valor inicial de `0`. El estado de este componente al arrancar es `00`

# Implementación de 02-Sys-SR-basic

🚧 TODO 🚧

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/icesreg-02-sys-sr-basic-3.svg)  

El componente **sysdiv2** lo usamos como una **caja negra**. Sabemos lo que hace de puertas para fuera, pero puede tener diferentes implementaciones

Desde **Icestudio**, pinchando en el componente accedemos a su interior, y podemos ver la implementación, que en este caso es el circuito [sysdiv2-ini](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini)  

Esta es su implementación:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/implementacion-1.png)  

Los pines del bloque se muestran en la izquierda y la derecha como etiquetas oscuras sin nombre (porque no se han asignado nombres a los pines). Estos pines se conectan a los componentes de la implementación mediante etiquetas (pero se podrían conectar directamente)

En la implementación en Icestudio, la señal de reloj es **un pin más**, y hay que conectarlo explícitamente a la entrada de reloj de los componentes usados en la implementación. En este caso sólo al biestable del sistema

🚧 TODO 🚧

*  [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki)