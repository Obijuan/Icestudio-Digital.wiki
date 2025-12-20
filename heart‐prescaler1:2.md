# Circuito 071-heart-prescaler1:2
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:n) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Encapsulación de unary-prescaler-ii-ini en bloque corazón](#ficha-encapsulaci%C3%B3n-de-unary-prescaler-ii-ini-en-bloque-coraz%C3%B3n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de encapsulación](#principio-de-encapsulaci%C3%B3n)  
* [Componente sysdiv2](#componente-sysdiv2)  
* [Implementación de sysdiv2](#implementaci%C3%B3n-de-sysdiv2)  
* [Árbol de relojes](#%C3%A1rbol-de-relojes)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Ciclo de trabajo](#ciclo-de-trabajo)  
* [Recursos](#recursos)  
* [Recopilación de componentes](#recopilaci%C3%B3n-de-componentes)  
* [Conceptos nuevos](#conceptos-nuevos)  
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Encapsulación de unary-prescaler-ii-ini en bloque corazón

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-prescaler1_2/heart-prescaler1_2.svg)  

# Descargas

* **Circuito Icestudio**: [heart-prescaler1_2.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-prescaler1_2/heart-prescaler1_2.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-prescaler1_2/heart-prescaler1_2.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-prescaler1_2/heart-prescaler1_2.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-prescaler1_2/heart-prescaler1_2.png?raw=true))  

# Descripción

Prescaler 1:2 que está **encapsulado** en un bloque nuevo. Se construye a partir del circuito []()  

🚧 TODO 🚧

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

# Implementación de sysdiv2

El componente **sysdiv2** lo usamos como una **caja negra**. Sabemos lo que hace de puertas para fuera, pero puede tener diferentes implementaciones

Desde **Icestudio**, pinchando en el componente accedemos a su interior, y podemos ver la implementación, que en este caso es el circuito [sysdiv2-ini](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini)  

Esta es su implementación:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/implementacion-1.png)  

Los pines del bloque se muestran en la izquierda y la derecha como etiquetas oscuras sin nombre (porque no se han asignado nombres a los pines). Estos pines se conectan a los componentes de la implementación mediante etiquetas (pero se podrían conectar directamente)

En la implementación en Icestudio, la señal de reloj es **un pin más**, y hay que conectarlo explícitamente a la entrada de reloj de los componentes usados en la implementación. En este caso sólo al biestable del sistema

# Árbol de relojes

El reloj que gobierna TODOS nuestros elementos dentro de la FPGA es el **reloj del sistema** que denotamos como **sysclk**. A partir de este reloj podemos generar señales de temporización de menor frecuencia, para utilizarlas en diferentes partes del circuito

Mediante el circuito **sysdiv2** obtenemos la señal de frecuencia **Fsys/2**, que en el caso de la Alhambra-II es de 6Mhz

En **árbol de relojes** es un diagrama donde se muestran todas las señales de temporización y cómo se han obtenido a partir del reloj del sistema

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/arbol-relojes.svg)  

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
 
Medimos la salida del componente **sysdiv2**, con su valor inicial por defecto (0), en la tarjeta **Alhambra-II**. Es el mismo que para el circuito [sysdiv2-ini](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini). Es necesario generar la señal **time0** para medir desde el **Bit-bang**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/meassure-1.png)  

# Ciclo de trabajo

Es mismo que para el circuito [sysdiv2-ini](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini), con valor inicial 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/ciclo-trabajo-01.svg)  

# Recursos

* Recursos consumidos cuando el valor inicial es 0:

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  3       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Recopilación de componentes

Hasta ahora sólo hemos utiliza los **componentes primitivos** presentados en la ficha [000-Ini](https://github.com/Obijuan/Icestudio-Digital/wiki/Ini). Con ellos hemos ido construyendo otros circuitos, con los que vamos introduciendo conceptos

Utilizando el **Principio de encapsulación** iremos construyendo **bloques nuevos**, que denominamos **componentes derivados** que luego utilizaremos para construir a su vez otros circuitos más complejos. En esta figura se recopilan todos los componentes primitivos que ya conocemos, junto al nuevo bloque **sysdiv2**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/recopilacion-componentes.svg)  

# Conceptos nuevos

* **iceheart.sysdiv2**: Nuevo bloque para generar una señal cuya frecuencia es la mitad que la del sistema. En el caso de la Alhambra-II, la señal generada es de **6Mhz**. Este bloque se encuentra en la [Colección iceHeart](https://github.com/FPGAwars/iceHeart)
* **Principio de encapsulación**: Ocultamiento de la implementación de un circuito dentro un bloque, al que sólo se puede acceder mediante sus pines entrada y salida. Este nuevo bloque se puede usar como un ladrillo para construir circuitos más complejos
* **Árbol de relojes**: diagrama donde se muestran todas las señales de temporización y cómo se han obtenido a partir del reloj del sistema
* **Elementos derivados** / **Componentes derivados**: Son los nuevos bloques que constuirmos a partir de otros bloques, utilizando el principio de encapsulación

# Enlaces

* [iceHeart](https://github.com/FPGAwars/iceHeart): Colección de Icestudio con generadores de señales para temporización (corazones)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


