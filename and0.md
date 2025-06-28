# Circuito 019-and0  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/intersection) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/and1) |
|----|----|---| 

# Contenido

* [Ficha: Simplificación de deshabilitación](#ficha-simplificaci%C3%B3n-de-deshabilitaci%C3%B3n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito real](#circuito-real)  
* [Circuito LEDOFF-INF](#circuito-ledoff-inf)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Simplificación de deshabilitación

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and0/and0.svg)  

# Descargas

* **Circuito Icestudio**: [and0.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and0/and0.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and0/and0.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and0/and0.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and0/and0.png?raw=true))  

# Descripción

Este circuito deja apagado un LED indefinidamente, porque la puerta AND, al tener una entrada siempre a '0', su salida está **deshabilitada permanentemente**. Además, debido a esto, se aplica **el principio de simplificación** y el sintetizador sustituye la AND por el **bit-0**, de manera que el circuito es equivalente a [bit-0](https://github.com/Obijuan/Icestudio-Digital/wiki/002%E2%80%90ax%E2%80%90bit0)  

# Circuito real

Debido al **principio de simplificación** el circuito real que se implementa en la FPGA es el siguiente:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and0/simplificacion.svg)  

La salida está siempre a `0`, y la entrada se deja sin conectar (pero ocupa espacio: consume 1 bloque IO)  

# Circuito LEDOFF-INF

Este circuito es la **tercera implementación** de LEDOFF-INF: el circuito que mantiene apagado un LED indefinidamente

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  2       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

No hay conceptos nuevos en este circuito. Es un ejemplo de la aplicación del **principio de simplificación**, adaptado a la **puerta AND**

# Enlaces

* [iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 








