# Circuito 021-andk  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/and1) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90or) |
|----|----|---| 

# Contenido

* [Ficha: Principio de simplificación de la AND deshabilitada/transparente](#ficha-principio-de-simplificaci%C3%B3n-de-la-and-deshabilitadatransparente)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito real](#circuito-real)  
* [Circuito LEDOFF-INF](#circuito-ledoff-inf)  
* [Circuito LEDBTN](#circuito-ledbtn)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Principio de simplificación de la AND deshabilitada/transparente

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/andk/andk.svg)  

# Descargas

* **Circuito Icestudio**: [andk.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/andk/andk.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/andk/andk.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/andk/andk.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/andk/andk.png?raw=true))  

# Descripción

Se trata de un **META-Circuito** que se comporta de diferente manera según el valor de la constante denominada **modo**. Cuando el modo es `0`, la puerta AND está **deshabilitada** por lo que sale un `0` por la salida. En este caso se comporta como el circuito [ax-bit0](https://github.com/Obijuan/Icestudio-Digital/wiki/002%E2%80%90ax%E2%80%90bit0), pero con una entrada desconectada

Cuando el modo es `1`, la puerta AND está habilitada y por tanto el circuito se comporta igual que [input](https://github.com/Obijuan/Icestudio-Digital/wiki/004%E2%80%90input)

Matemáticamente lo podríamos describir así:

* **Modo=0**: LED=0. LED siempre apagado
* **Modo=1**. LED=sw1. LED determinado por el estado del pulsador (Pulsado--> encendido, No pulsado--> apagado)

Este **METAcircuito** en realidad agrupa en uno sólo estos dos circuitos: [and0](https://github.com/Obijuan/Icestudio-Digital/wiki/017%E2%80%90and0)  y [and1](https://github.com/Obijuan/Icestudio-Digital/wiki/018%E2%80%90and1)  

# Circuito real

Debido al **principio de simplificación**, la puerta AND desaparece físicamente, y los **circuitos reales** implementados dependen del valor de la constante **modo**

Esto es lo que ocurre cuando el modo es `0`:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/andk/simplificacion-1.svg)  

Y esto cuando el modo es `1`:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/andk/simplificacion-2.svg)  

# Circuito LEDOFF-INF

Cuando el modo es `0`, este circuito es la **cuarta implementación** de LEDOFF-INF

# Circuito LEDBTN

Cuando el modo es `1`, este circuito es la **cuarta implementación** de LEDBTN

# Recursos

* **Modo**: `0`

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  2       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

* **Modo**: `1`

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

No hay conceptos nuevos en este circuito. Es un ejemplo de la aplicación de los **principio de simplificación** de la puerta AND

# Enlaces

* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 





