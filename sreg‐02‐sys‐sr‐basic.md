# Circuito 039-sreg-02-sys-sr-basic
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii) |
|----|----|---| 

# Contenido

* [Ficha: Encapsulación del registro de desplazamiento de 2 bits](#ficha-encapsulaci%C3%B3n-del-registro-de-desplazamiento-de-2-bits)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de encapsulación](#principio-de-encapsulaci%C3%B3n)  
* [Componente 02-sys-SR-basic](#componente-02-sys-sr-basic)  
* [Implementación de 02-sys-SR-basic](#implementaci%C3%B3n-de-02-sys-sr-basic) 
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Recursos](#recursos)  
* [Recopilación de componentes](#recopilaci%C3%B3n-de-componentes)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

🚧 TODO 🚧  

# Ficha: Encapsulación del registro de desplazamiento de 2 bits

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/sreg-02-sys-sr-basic.svg)  

# Descargas

* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/sreg-02-sys-sr-basic.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/sreg-02-sys-sr-basic.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/sreg-02-sys-sr-basic.png?raw=true))  

# Descripción

Presentación de un nuevo componente: **02-sys-sr-basic**. Es el mismo **registro de desplazamiento de 2 bits** del circuito [shift-reg2](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2), pero se encuentra **encapsulado** en su propio bloque  

Para su creación se aplica el **principio de encapsulación**, que es una de las **grandes herramientas intelectuales** que tenemos en la Ingeniería y las Ciencias: **la abstracción** 

# Principio de encapsulación

Dado un circuito con una **funcionalidad específica**, creado a partir de la conexión de **N elementos**, podemos construir un **bloque nuevo**, que contenga en su interior el circuito anterior. La funcionalidad de este nuevo bloque es la misma, pero su complejidad está "encapsulada". Esto nos permite usar el nuevo bloque para construir nuevos circuitos más complejos, sin necesidad de conocer los detalles internos. Hemos hecho **abstracción** de ellos y nos quedamos con lo esencial

Así, al usar el bloque **02-Sys-SR-basic** sabemos qué es lo que hace: Es un registro de desplazamiento de 2 bits hacia la derecha. Es decir, que es la conexión serie de 2 biestables del sistema. Podemos considerar este nuevo bloque como un **componente primitivo**, con el que poder construir otros circuitos. A partir de ahora, además de las puertas lógicas y el biestable DFF del sistema, contamos con **los registros de desplazamiento del sistema**


# Componente 02-Sys-SR-basic

El **componente 02-Sys-SR-basic** es el primero que hemos construido mediante **encapsulación** (abstracción). Se encuentra en la [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki), a partir de la versión 0.1.1. Por eso lo denominamos como **iceSRegs.02-Sys-SR-basic**

Se trata de un **registro de desplazamiento del sistema de 2 bits**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/icesreg-02-sys-sr-basic.svg)  

En esta figura se muestra el significado de todos los iconos situados dentro del bloque **02-Sys-SR-basic**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/icesreg-02-sys-sr-basic-2.svg)  

* **Icono chincheta** 📌: Se utiliza como símbolo en el biestable del sistema para indicar que **retiene** información. Es capaz de recordar 1 bit, durante 1 ciclo del reloj del sistema
* **Icono chinchetas** 📌📌: En el registro de desplazamiento se utilizan 2 chinchetas para indicar que el componente tiene más de 1 biestables (2 ó más biestables)
* **Número 2**: El número en la parte inferior izquierda indica que este componente tiene **2 biestables** conectados en serie
* **Flecha hacia la derecha** ➡️: Indica que los bits se desplazan desde la izquierda hacia la derecha. Es decir, desde la entrada hacia la salida

Este componente se considera **Básico** porque NO se tiene acceso a los biestables internos, sino que sólo al de la derecha (su salida). Y tampoco se pueden establecer su valores iniciales. Sus dos biestables tiene un valor inicial de `0`. El estado de este componente al arrancar es `00`

# Implementación de 02-Sys-SR-basic

En este figura se muestra la implementación del bloque **02-sys-SR-basic**. La entrada de reloj del sistema se conecta directamente a las entrada de reloj de los biestables del sistema. Ambos biestables están conectados en serie: la salida del primero se conecta a la entrada del segundo. La entrada del primero es la **entrada serie** y la salida del segundo es la **salida serie**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/icesreg-02-sys-sr-basic-3.svg)  

Cuando se implementa un bloque en Icestudio, las señales de relo **NO SE CONECTAN** automáticamente al reloj del sistema, sino que hay que hacerlo explícitamente, bien usando cables o etiquetas

Los pines de entrada y salida del componente que se implementa son unas etiquetas especiales que tienen el color de fondo oscuro. 
Desde **Icestudio** basta con hacer doble click para entrar en el bloque y comprobar su implementación:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/sreg-02-sys-sr-basic-4.png)  

El pin de salida superior está no conectado (nc). Se añade para que los pines `si`  y `so` estén a la misma altura y resulte sencillo la conexión en serie entre registros de desplazamiento y biestables


# Evolución del estado

Es la misma que para el circuito [shift-reg2](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2)  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/estado-1.svg)  

# Diagrama de estados

Es el mismo que para el circuito [shift-reg2](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2)  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/diagrama-estados-1.svg)  

# Cronograma

El cronograma es el mismo que para el circuito [shift-reg2](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2)  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-02-sys-sr-basic/cronograma-1.svg)  

# Recursos

Los recursos son los mismos que para el circuito [shift-reg2](https://github.com/Obijuan/Icestudio-Digital/wiki/shift%E2%80%90reg2). No se incrementan por aplicar el principio de encapsulación

# Recopilación de componentes

Hasta ahora sólo hemos utiliza los **componentes primitivos** presentados en la ficha [000-Ini](https://github.com/Obijuan/Icestudio-Digital/wiki/Ini). Con ellos hemos ido construyendo otros circuitos, con los que vamos introduciendo conceptos

Utilizando el **Principio de encapsulación** iremos construyendo **bloques nuevos**, que denominamos **componentes derivados** que luego utilizaremos para construir a su vez otros circuitos más complejos. En esta figura se recopilan todos los componentes primitivos que ya conocemos, junto al nuevo bloque **02-sys-SR-basic**

🚧 TODO 🚧

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/recopilacion-componentes.svg)  

# Conceptos nuevos

🚧 TODO 🚧

* **Registro de desplazamiento**: Conexión serie de biestables, que hace que los bits se desplacen
* **Registro de desplazamiento hacia la derecha**: Los bits se mueven de izquierda a derecha
* **Entrada serie**: Entrada del biestable que está a la izquierda del registro de desplazamiento
* **Salida serie**: Salida dle biestable que está a la derecha del registro de desplazamiento

# Enlaces

* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Tablero de juego y bucles espaciales](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario#tablero-de-juego-y-bucles-espaciales). En el Cuaderno técnico CT18 de FPGAs Libres: Fundamentos. Sistema unario

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



🚧 TODO 🚧

*  [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki)


