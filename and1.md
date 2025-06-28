# Circuito 020-and1  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/and0) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/andk) |
|----|----|---| 

# Contenido

* [Ficha: Principio de la AND transparente](#ficha-principio-de-la-and-transparente)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito real](#circuito-real)  
* [Circuito LEDBTN](#circuito-ledbtn)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Principio de la AND transparente

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and1/and1.svg)  

# Descargas

* **Circuito Icestudio**: [and1.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and1/and1.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and1/and1.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and1/and1.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and1/and1.png?raw=true))  

# Descripción

Este circuito se comporta exactamente igual que [input](https://github.com/Obijuan/Icestudio-Digital/wiki/004%E2%80%90input). Se trata de una puerta AND de habilitación. Como por una de sus entradas se recibe el valor `1`, la puerta está habilitada indefinidamente, conectando la otra entrada directamente con la salida

Sin embargo, como la entrada de **enable** está a `1` indefinidamente, se aplica el **principio de simplificación** y el sintetizador sustituye esta puerta por **un cable**. La puerta AND desaparece, y no consume recursos

# Circuito real

Debido al **principio de simplificación** el circuito real que se implementa en la FPGA es el siguiente:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/and1/simplificacion.svg)  

Es decir, el circuito [input](https://github.com/Obijuan/Icestudio-Digital/wiki/004%E2%80%90input)  

# Circuito LEDBTN

Este circuito es la **tercera implementación** del circuito LEDBTN, que controla un LED con el pulsador

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

* **Principio de la AND transparente**: Si una puerta AND tiene una de sus entradas conectada a un bit constante (bit-1), el sintentizador la sustituye por un **cable**, por lo que la AND desaparece

# Enlaces

* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


