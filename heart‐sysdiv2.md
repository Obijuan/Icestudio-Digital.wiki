# Circuito 051-heart-sysdiv2
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Encapsulación de sysdiv2-ini en bloque corazón](#ficha-encapsulaci%C3%B3n-de-sysdiv2-ini-en-bloque-coraz%C3%B3n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de encapsulación](#principio-de-encapsulaci%C3%B3n)  
* [Componente sysdiv2](#componente-sysdiv2)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Ciclo de trabajo](#ciclo-de-trabajo)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos)  
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Encapsulación de sysdiv2-ini en bloque corazón

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/heart-sysdiv2.svg)  

# Descargas

* **Circuito Icestudio**: [heart-sysdiv2.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/heart-sysdiv2.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/heart-sysdiv2.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/heart-sysdiv2.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/heart-sysdiv2.png?raw=true))  

# Descripción

**Circuito oscilador** que produce una **señal periódica** con frecuencia $\frac{Fsys}{2}$. También lo llamamos **generador**. Para el caso de la placa **Alhambra-II** la frecuencia generada es de **6Mhz**

La manera de construirlo es mediante el circuito [sysdiv2-ini](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini).

En esta lámina se aplica **el principio de encapsulación**. Creamos un componente nuevo y nos centramos sólo en su **funcionalidad**: un generador de señal cuadrada con frecuencia la mitad de la del sistema. Lo metemos en un **nuevo bloque**, que tiene como entrada la señal de reloj del sistema (sysclk), y como salida la señal generada. Intermamente está construir con el circuito  [sysdiv2-ini](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini), pero esto es indiferente. Lo importante es que tenemos un nuevo componente que hace una función muy específica. Nos da igual cómo está implementado. De hecho, se puede implementar de muchas maneras. El circuito sysdiv2-ini es sólo una de ellas (la primera)

Este principio es una de las **grandes herramientas intelectuales** que tenemos en la Ingeniería y las Ciencias: **la abstracción**

# Principio de encapsulación

Dado un circuito con una **funcionalidad específica**, creado a partir de **N elementos**, podemos construir un **bloque nuevo**, que contenga en su interior el circuito anterior. La funcionalidad de este nuevo bloque es la misma, pero su complejidad está "encapsulada". Esto nos permite usar el nuevo bloque para construir nuevos circuitos más complejos, sin necesidad de conocer los detalles internos. Hemos hecho **abstracción** de ellos y nos quedamos con lo esencial

Así, al usar el **bloque corazón** sabemos qué es lo que hace: Generar una señal de frecuencia $\frac{Fsys}{2}$. Pero nos da igual qué hay en su interior. Hacemos abstracción de ello. Podemos considerar este nuevo bloque como un componente primitivo, con el que poder construir otros circuitos. A partir de ahora, además de las puertas lógicas y el biestable DFF del sistema, contamos con un bloque generador

# Componente sysdiv2

El **componente sysdiv2** es el primero que hemos construido mediante **encapsulación** (abstracción). Se encuentra en la [colección iceheart](https://github.com/FPGAwars/iceHeart), a partir de la versión 1.1. Por eso lo denominamos como **iceheart.sysdiv2**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/iceheart-sysdiv2-1.svg)  

En esta figura se muestra el significado de todos los iconos situados dentro del bloque sysdiv2

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/iceheart-sysdiv2-2.svg)  

* **Icono corazón**: El corazón ❤️ se usa para indicar un **bombeo de bits**. Es decir, que el componente es un generador que expulsa bits a un ritmo constante. En el caso de sysdiv2 el bombeo es: 0-1-0-1-0-1-0-..., generándose un bit en cada ciclo de reloj del sistema

* **Reloj del sistema**: El texto **sys** indica que este componente **es del sistema**. Es decir, que funciona a la velocidad del reloj del sistema. Esto significa que en cada ciclo hay un cambio de estado. Esto lo vemos en el bombeo de los bits: se genera un nuevo bit por ciclo

* **Salida de tics**: Significa que los instantes en los que la señal se pone a `1`, sólo duran 1 ciclo. Los instantes a `0` podrían durar más, aunque en este caso también duran 1 ciclo. El componente se puede ver como un **bombeo de tics**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/iceheart-sysdiv2-3.svg)

* **Arranque de la señal**: La señal se genera desde el **ciclo 0**. Es decir, en cuanto se alimenta el circuito empiza a generarse esta señal. El valor inicial de arranque es el indicado por su **parámetro**, que por defecto es 0. En el momento de **Bit Bang** arranca la señal con el valor 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/iceheart-sysdiv2-4.svg)  

Si pensamos en el componente **sysdiv2** como un generador de `tics`, es el de mayor frecuencia: genera un tic cada dos ciclos

# Evolución del estado

Es la misma que para el circuito [sysdiv2-ini](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/estado-1.svg)  

# Diagrama de estado

Es mismo que para el circuito [sysdiv2-ini](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini), con valor inicial 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/diagrama-estados.svg)  

# Cronograma

Es mismo que para el circuito [sysdiv2-ini](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini), con valor inicial 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/cronograma.svg)  

# Medición con el analizador lógico
 
🚧 TODO 🚧  

Medimos ambos circuitos reales, con `INI=0` y `INI=1`, por separado. Como lo que nos interesa es su estado en el **ciclo inicial**, tenemos que visualizar el **Bit-bang**. Por ello hay que incluir en el circuito la señal **time0**

Esta es la medición correspondiente al circuito con valor inicial 0 (INI=0). Es igual a la del circuito [sysdiv2](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2). La frecuencia de la señal de salida es de **6Mhz**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2-ini/measure-1.png)  

Esta es la medición correspondiente al circuito con valor inicial 1 (INI=1). La frecuencia de salida **es la misma**: 6Mhz. Lo único que cambia es el valor inicial 

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2-ini/measure-2.png)  


# Ciclo de trabajo

Ambas señales, cuando `INI=0` y `INI=1`, tienen el **mismo ciclo de trabajo** del 50%. La **fase inicial** (o el valor inicial) NO INFLUYE en la cantidad de energía transmitida por ciclo. Es decir, NO INFLUYE en el ciclo de trabajo φ

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2-ini/ciclo-trabajo-01.svg)  

# Recursos

* Recursos consumidos cuando INI=0:

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  3       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

* Recursos consumidos cuando INI=1

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |


# Conceptos nuevos

* **Oscilador**: Objeto matemático que vuelve al comienzo cuando transcurre un tiempo igual al periodo (t=T). Se representa mediante una circunferencia y un radio (aguja) que gira en sentido antihorario, a velocidad angular constante
* **Fase**: Ángulo que forma la aguja del oscilador con el eje x. Se denota por la letra φ. Nos indica la posición del oscilador en un instante de tiempo dado
* **Fase inicial**: Fase del oscilador en el instante inicial (t=0). Para el caso de una señal digital con ciclo de trabajo del 50%, las fases iniciales son 0 y 180 grados, que se corresponden con los valores iniciales 0 y 1 respectivamente

# Enlaces

* [iceHeart](https://github.com/FPGAwars/iceHeart)  
* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

🚧 TODO 🚧  
* Implementación de bloques en Icestudio
* Recopilación de componentes
