# Circuito 011-not0  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90not) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/012%E2%80%90not1)  |
|----|----|---| 

# Contenido

* [Ficha: Generación alternativa del bit-1](https://github.com/Obijuan/Icestudio-Digital/wiki/011%E2%80%90not0#ficha-generaci%C3%B3n-alternativa-del-bit-1)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de simplificación](#principio-de-simplificaci%C3%B3n)  
* [Circuito LED-INF](#circuito-led-inf)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Generación alternativa del bit 1

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not0/not0.svg)  

# Descargas

* **Circuito Icestudio**: [not0.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not0/not0.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not0/not0.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not0/not0.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not0/not0.png?raw=true))  

# Descripción

Este circuito enciende un LED indefinidamente, PERO utilizando la constante **Bit-0**. Es decir, se enciende el LED utilizando **lógica negativa** (0 encendido, 1 apagado). Para ello hay que incluir una **puerta NOT**

Si lo escribimos matemáticamente, para encender un LED tenemos que hacer esta operación: $LED=1$. Esto mismo se puede expresar de esta otra manera: $LED=\overline{0}$.  Esta expresión es la que se traduce al circuito **not0**, donde se coloca la constante **Bit-0** seguida de una **puerta NOT**

El funcionamiento es bastante obvio. Se parte del **bit-0** que al pasar por la puerta NOT se convierte en un el **bit-1** y es el que hace que se encienda el LED

Este circuito, por tanto, es equivalente a [ax-bit1](https://github.com/Obijuan/Icestudio-Digital/wiki/001%E2%80%90ax%E2%80%90bit1)  

# Principio de Simplificación  

Este circuito está formado por elementos que ya hemos visto en circuitos previos. Podríamos suponer que los recursos consumidos serían iguales a la suma de los recursos de cada uno de estos componentes. Observando los recursos del circuito [ax-bit0](https://github.com/Obijuan/Icestudio-Digital/wiki/002%E2%80%90ax%E2%80%90bit0), deducimos que el componente **Bit-0** ocupa 2 celdas lógicas. Observando el circuito [ax-not](https://github.com/Obijuan/Icestudio-Digital/wiki/010%E2%80%90ax%E2%80%90not), la puerta NOT ocupa 3. Podríamos deducir que este circuito ocupa en total 5 celdas lógicas

PERO esto NO es así. Resulta que ocupa **¡¡SOLO 1 celda!!**. ¿Qué está pasando aquí?

Lo que está pasando es que se aplica el **principio de simplificación**. Resulta que el **bit-0** es CONSTANTE. Es decir, que no cambia nunca su valor durante toda la vida del circuito. Como está conectado directamente a una **puerta NOT**, la salida de esta puerta es SIEMPRE el **bit-1**. Nunca cambia. El **sintetizador** analiza el circuito y detecta esta salida constante, por lo que la sustituye por **bit-1**

De esta forma, el circuito **not0** es exactamente **el mismo** que el circuito [ax-bit1](https://github.com/Obijuan/Icestudio-Digital/wiki/001%E2%80%90ax%E2%80%90bit1)

En realidad **not0** lo podemos considerar también como un METACIRCUITO. El sintetizador lo procesa y lo convierte en el circuito REAL, que está simplificado, y es el que se configura en la FPGA

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/not0/simplificacion-01.svg)  

# Circuito: LED-INF

Este circuito es la **cuarta implementación** de LED-INF: el circuito que mantiene encendido un LED indefinidamente

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  1       |  256   | Bloques de E/S |

# Conceptos nuevos

Conceptos nuevos que no estaban en los circuitos anteriores:

* **Principio de simplificación**: Si la salida de un circuito es constante durante toda la vida del circuito, se puede sustituir por el bit constante equivalente (bit 0 ó 1). Esto es lo que hace el sintetizador en una primera fase, y luego lo carga en la FPGA

# Enlaces

* [iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


