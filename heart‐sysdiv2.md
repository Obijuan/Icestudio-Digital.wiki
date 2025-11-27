# Circuito 051-heart-sysdiv2
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Encapsulación de sysdiv2-ini en bloque corazón](#ficha-encapsulaci%C3%B3n-de-sysdiv2-ini-en-bloque-coraz%C3%B3n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de encapsulación](#principio-de-encapsulaci%C3%B3n)  

🚧 TODO 🚧  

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



🚧 TODO 🚧  