# Circuito 033-0sysdff0
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/1sysdff1) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Biestable constante 0](#ficha-biestable-constante-0)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito real](#circuito-real)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Biestable constante 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff0/0sysdff0.svg)  

# Descargas

* **Circuito Icestudio**: [0sysdff0.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff0/0sysdff0.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff0/0sysdff0.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff0/0sysdff0.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff0/0sysdff0.png?raw=true))  

# Descripción

Se trata de otro ejemplo de **biestable D constante**, con estado inicial 0 y estado siguiente `0`. Es decir, que tampco cambia nunca de estado. Siempre permanece a `0`, por tanto es equivalente al circuito [ax-bit0](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90bit0)  

Esta configuración específica la denotamos como **0-SYSDFF0**. El primer `0` es el valor que entra por su entrada `d` y el último `0` es el valor inicial

# Circuito Real

Al tratarse de un **biestable constante**, se aplica el **principio de simplificación de biestables constantes** por lo que el sintetizador lo sustituye por el **bit constante 0**. Y por tanto el circuito ocupa los mismos recursos que este

![]()  

# Recursos

Como el circuito es equivalente a [ax-bit1](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90bit1) ocupa sus mismos recursos, aunque con una entrada más (la del reloj)

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |


# Conceptos nuevos

* **Biestable constante**: Es un biestable que NO CAMBIA DE ESTADO. Esto ocurre cuando por su entrada se conecta un bit constante, y su estado inicial tiene ese mismo bit constante
* **Principio de simplificación de biestables constantes**: Si tenemos un biestable constante el **sintetizador** lo simplifica y los sustituye por el bit constante correspondiente
* **1-SYSDFF-1**: Notación empleada para describir un biestable que tiene un `1` constante por su entrada de datos y su estado inicial es también `1`

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


🚧 TODO 🚧


