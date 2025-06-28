# Circuito 025-or1  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/or0) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/ork) |
|----|----|---| 

# Contenido

* [Ficha: Simplificación de habilitación](#ficha-simplificaci%C3%B3n-de-habilitaci%C3%B3n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito real](#circuito-real)  
* [Circuito LED-INF](#circuito-led-inf)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Simplificación de habilitación

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or1/or1.svg)  

# Descargas

* **Circuito Icestudio**: [or1.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or1/or1.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or1/or1.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or1/or1.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or1/or1.png?raw=true))  

# Descripción

Este circuito deja encendido un LED indefinidamente, porque la puerta OR, al tener una entrada siempre a '1', su salida está **habilitada permanentemente**. Además, debido a esto, se aplica **el principio de simplificación** y el sintetizador sustituye la OR por el **bit-1**, de manera que el circuito es equivalente a [bit-1](https://github.com/Obijuan/Icestudio-Digital/wiki/001%E2%80%90ax%E2%80%90bit1)  

# Circuito real

Debido al **principio de simplificación** el circuito real que se implementa en la FPGA es el siguiente:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or1/simplificacion.svg)  

La salida está siempre a `1`, y la entrada se deja sin conectar (pero ocupa espacio: consume 1 bloque IO)  

# Circuito LED-INF

Este circuito es la **quinta implementación** de LED-INF: el circuito que mantiene encendido un LED indefinidamente

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

No hay conceptos nuevos en este circuito. Es un ejemplo de la aplicación del **principio de simplificación**, adaptado a la **puerta OR**

# Enlaces

* [iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

