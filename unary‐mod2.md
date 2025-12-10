# Circuito 065-unary-mod2
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90modn) | Navegar por los circuitos |  [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2) |
|----|----|---| 

# Contenido

* [Ficha: Contador unario módulo 2](#ficha-contador-unario-m%C3%B3dulo-2)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  

🚧 TODO 🚧

# Ficha: Contador unario módulo 2

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod2/unary-mod2.svg)  

# Descargas

* **Circuito Icestudio**: [unary-mod2.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod2/unary-mod2.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod2/unary-mod2.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod2/unary-mod2.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod2/unary-mod2.png?raw=true))  

# Descripción

En este circuito se implementa un **contador unario módulo 2**. Para ello se utiliza un **contador unario de 1 marca**, que sólo necesita un único biestable, cuyo valor inicial es ´0´ (no hay marca). Este contador realiza la cuenta ´0´, 🟢️, ´0´ 🟢️... donde ´0´ significa que NO hay marca

Para entender cómo lo hemos obtenido partimos del **contador unario módulo 3** que ya conocemos: [unary-mod3](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3) y lo **reducimos** para que tenga sólo 1 marca en vez de 2, por lo que eliminamos el biestable de la izquierda y también la puerta AND.

Cuando el único biestable que queda toma el valor `1`, es decir, que ha llegado a su valor máximo, debido a la puerta **NOT**, en el ciclo siguiente tomará el valor `0` por lo que se resetea, y todo vuelve a comenzar

Aunque es un contador unario de 1 marca, también se puede ver como un **contador binario** de 1 bit. Son equivalentes en este caso



🚧 TODO 🚧