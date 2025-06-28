# Circuito 013-not1  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/not0) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/013%E2%80%90notnot)  |
|----|----|---| 

# Contenido

* [Ficha: Generación alternativa del bit-1](#ficha-generaci%C3%B3n-alternativa-del-bit-0)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito real](#circuito-real)  
* [Circuito LEDOFF-INF](#circuito-ledoff-inf)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  
 
# Ficha: Generación alternativa del bit 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not1/not1.svg)  

# Descargas

* **Circuito Icestudio**: [not1.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not1/not1.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not1/not1.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not1/not1.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not1/not1.png?raw=true))  

# Descripción

Este circuito apaga un LED indefinidamente, PERO utilizando la constante **Bit-1**. Es decir, se apaga el LED utilizando **lógica positiva** (1 encendido, 0 apagado). Para ello hay que incluir una **puerta NOT**

Si lo escribimos matemáticamente, para apagar un LED tenemos que hacer esta operación: $LED=0$. Esto mismo se puede expresar de esta otra manera: $LED=\overline{1}$.  Esta expresión es la que se traduce al circuito **not1**, donde se coloca la constante **Bit-1** seguida de una **puerta NOT**

El funcionamiento es bastante obvio. Se parte del **bit-1** que al pasar por la puerta NOT se convierte en un el **bit-0** y es el que hace que se apage el LED

Este circuito, por tanto, es equivalente a [ax-bit0](https://github.com/Obijuan/Icestudio-Digital/wiki/002%E2%80%90ax%E2%80%90bit0)  

# Circuito real

En este circuito se cumplen las premisas del **principio de simplificación**, y por tanto el **sintetizador** detecta que la salida de la puerta NOT es siempre el valor constante **Bit-0** y por ello realiza la sustitución, obteniendo el **circuito real** que es exactamente [ax-bit0](https://github.com/Obijuan/Icestudio-Digital/wiki/002%E2%80%90ax%E2%80%90bit0)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not1/simplificacion-01.svg)  

Los recursos ocupados son, por tanto, los mismos que [ax-bit0](https://github.com/Obijuan/Icestudio-Digital/wiki/002%E2%80%90ax%E2%80%90bit0)

# Circuito: LEDOFF-INF

Este circuito es la **segunda implementación** de LEDOFF-INF: el circuito que mantiene apagado un LED indefinidamente

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  2       |  7680  | Celdas lógicas |
|  IO      |  1       |  256   | Bloques de E/S |

# Conceptos nuevos

No hay conceptos nuevos en este circuito. Es un ejemplo de la aplicación del **principio de simplificación**

# Enlaces

* [iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


