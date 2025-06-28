# Circuito 024-or0  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/union) | Navegar por los circuitos |  [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/or1) |
|----|----|---| 

# Contenido

* [Simplificación de OR transparente](#ficha-simplificaci%C3%B3n-de-or-transparente)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito real](#circuito-real)  
* [Circuito LEDBTN](#circuito-ledbtn)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Simplificación de OR transparente

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or0/or0.svg)  

# Descargas

* **Circuito Icestudio**: [or0.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or0/or0.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or0/or0.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or0/or0.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or0/or0.png?raw=true))  

# Descripción

Este circuito es equivalente a [input](https://github.com/Obijuan/Icestudio-Digital/wiki/004%E2%80%90input). Al apretar el pulsador se enciende el LED, y al soltarse se apaga. Como la puerta OR tiene una entrada constante a `0`, sabemos que "algo más 0 es algo", por lo que la salida es siempre igual a la entrada. El circuito se comporta como un cable

Pero debido al **principio de simplificación**, el sintetizador **elimina** esta OR y la sustituye directamente por un cable, por lo que el circuito es exactamente el mismo que [input](https://github.com/Obijuan/Icestudio-Digital/wiki/004%E2%80%90input)

# Circuito real

Debido al **principio de simplificación** el circuito real que se implementa en la FPGA es el siguiente:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/or0/simplificacion.svg)  

La salida está directamente conectada a la entrada 

# Circuito LEDBTN

Este circuito es la **quinta implementación** de LEDBTN: el circuito que permite controlar un LED mediante un pulsador

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

* **Principio de la OR transparente**: Si una puerta OR tiene una de sus entradas conectada a un bit constante (bit-0), el sintentizador la sustituye por un cable, por lo que la OR desaparece

# Enlaces

* [iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


