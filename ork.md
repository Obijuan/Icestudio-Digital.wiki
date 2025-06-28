# Circuito 026-ork  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/or1) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/clk) |
|----|----|---| 

# Contenido

* [Ficha: Principio de simplificación de la OR transparente/habilitación](#ficha-principio-de-simplificaci%C3%B3n-de-la-or-transparentehabilitaci%C3%B3n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito real](#circuito-real)  
* [circuito LED-INF](#circuito-led-inf)  
* [Circuito LEDBTN](#circuito-ledbtn)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Principio de simplificación de la OR transparente/habilitación

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ork/ork.svg)  

# Descargas

* **Circuito Icestudio**: [ork.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ork/ork.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ork/ork.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ork/ork.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ork/ork.png?raw=true))  

# Descripción

Se trata de un **META-Circuito** que se comporta de diferente manera según el valor de la constante denominada **modo**. Cuando el modo es `1`, la puerta OR está **habilitada** por lo que sale un `1` por la salida. En este caso se comporta como el circuito [ax-bit1](https://github.com/Obijuan/Icestudio-Digital/wiki/001%E2%80%90ax%E2%80%90bit1), pero con una entrada desconectada

Cuando el modo es `0`, la puerta OR es transparente y por tanto el circuito se comporta igual que [input](https://github.com/Obijuan/Icestudio-Digital/wiki/004%E2%80%90input)

Matemáticamente lo podríamos describir así:

* **Modo=1**: LED=1. LED siempre encendido
* **Modo=0**. LED=sw1. LED determinado por el estado del pulsador (Pulsado--> encendido, No pulsado--> apagado)

Este **METAcircuito** en realidad agrupa en uno sólo estos dos circuitos: [or0](https://github.com/Obijuan/Icestudio-Digital/wiki/022%E2%80%90or0)  y [or1](https://github.com/Obijuan/Icestudio-Digital/wiki/023%E2%80%90or1)  

# Circuito real

Debido al **principio de simplificación**, la puerta OR desaparece físicamente, y los **circuitos reales** implementados dependen del valor de la constante **modo**

Esto es lo que ocurre cuando el modo es `1`:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ork/simplificacion-1.svg)  

Y esto cuando el modo es `0`:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ork/simplificacion-2.svg)  

# Circuito LED-INF

Cuando el modo es `1`, este circuito es la **sexta implementación** de LED-INF

# Circuito LEDBTN

Cuando el modo es `0`, este circuito es la **sexta implementación** de LEDBTN

# Recursos

En ambos modos los recursos ocupados son los mismos:

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

No hay conceptos nuevos en este circuito. Es un ejemplo de la aplicación de los **principio de simplificación** de la puerta OR

# Enlaces

* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


