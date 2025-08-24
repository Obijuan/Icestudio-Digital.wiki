# Circuito 047-unary-mod3
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii%E2%80%90rst) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario módulo 3](#ficha-contador-unario-m%C3%B3dulo-3)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Ruta de datos y control](#ruta-de-datos-y-control)  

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



🚧 TODO 🚧




