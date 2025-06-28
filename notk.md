# Circuito 014-notk  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/not1) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/013%E2%80%90notnot)  |
|----|----|---| 

# Contenido

* [Constante definida con lógica negativa](#ficha-constante-definida-con-l%C3%B3gica-negativa)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito real](#circuito-real)  
* [Circuito LEDOFF-INF](#circuito-ledoff-inf)  
* [Circuito LEDON-INF](#circuito-ledon-inf)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Constante definida con lógica negativa

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/notk/notk.svg)  

# Descargas

* **Circuito Icestudio**: [notk.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/notk/notk.svg?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/notk/notk.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/notk/notk.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/notk/notk.png?raw=true))  

# Descripción

Se trata de un **META-Circuito** que se comporta de diferente manera según el valor de la constante **k_n**. Cuando `k_n` es `0`,  sale un `1` por la salida. Se comporta como el circuito [ax-bit1](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90bit1)

Cuando el `k_n` es `1`, sale un `0`. El circuito se comporta igual que [ax-bit0](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90bit0)

La nomenclatura `k_n` significa que la constante `k` está definida en **lógica negativa**

Matemáticamente, el comportamiento del circuito lo podríamos describir así:

* **k_n=0**: LED=1. LED siempre encendido
* **k_n=1**. LED=0. LED siempre apagado

Este **METAcircuito** en realidad agrupa en uno sólo estos dos circuitos: [not0](https://github.com/Obijuan/Icestudio-Digital/wiki/not0)  y [not1](https://github.com/Obijuan/Icestudio-Digital/wiki/not1)  

# Circuito real

Debido al **principio de simplificación**, la puerta NOT desaparece físicamente, y los **circuitos reales** implementados dependen del valor de la constante `k_n`

Esto es lo que ocurre cuando `k_n` es `0`:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/notk/simplificacion-1.svg)  

Y esto cuando el `k_n` es `1`:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/notk/simplificacion-2.svg)  

# Circuito LEDOFF-INF

Cuando `k_n` es `1`, este circuito es otra **implementación** de LEDOFF-INF

# Circuito LEDON-INF

Cuando `k_n` es `0`, este circuito es otra **implementación** de LEDON-INF

# Recursos

* **k_n**: `0`

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  1       |  256   | Bloques de E/S |

* **k_n**: `1`

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  2       |  7680  | Celdas lógicas |
|  IO      |  1       |  256   | Bloques de E/S |

# Conceptos nuevos

No hay conceptos nuevos en este circuito. Es un ejemplo de la aplicación de los **principio de simplificación** de la puerta NOT

# Enlaces

* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


