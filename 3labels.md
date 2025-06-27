# Circuito 009-3labels  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/label%E2%80%90dup) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/010%E2%80%90ax%E2%80%90not)   |
|----|----|---| 

# Contenido

* [Ficha: Etiqueta con dos conexiones](#ficha-etiqueta-con-dos-conexiones)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Varias etiquetas](#varias-etiquetas)  
* [Circuito 2LEDON-INF](#circuito-2ledon-inf)  
* [Cronograma](#cronograma)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Etiqueta con dos conexiones

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/3labels/3labels.svg)  

# Descargas

* **Circuito Icestudio**: [3labels.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/3labels/3labels.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/3labels/3labels.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/3labels/3labels.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/3labels/3labels.png?raw=true))  

# Descripción

Este circuito **enciende 2 LEDs indefinidamente**. Es equivalente al circuito [paralell](https://github.com/Obijuan/Icestudio-Digital/wiki/paralell) y consume los **mismos recursos**

Está implementado de una manera diferente, mediante una **etiqueta** con **2 conexiones**. Cuando definimos una **etiqueta** necesitamos al menos 2 bloques de etiqueta: uno situado a la izquierda y otro a la derecha, ambos con el **mismo nombre**. Podemos añadir más etiquetas en la derecha (etiquetas de entrada), con el mismo nombre. Cada una de ellas representa **una conexión**. Cada nueva conexión es una **duplicación de bits**, exactamente igual que como lo hacemos con los **puntos de conexion** y los **cables**

# Varias etiquetas

Un par de etiquetas, con el **mismo nombre**, una a la izquierda y otra a la derecha representan una **conexión mediante un cable**. Pero podemos añadir etiquetas en la derecha (etiquetas de entrada), con el mismo nombre, para realizar más conexiones

La **regla importante** es:  En una **conexión múltiple**, con varias etiquetas con el mismo nombre, **SÓLO PUEDE HABER UNA** en la izquierda, y todas las que se quieran en la derecha

En esta figura se muestra un ejemplo del establecimiento de 3 conexiones, utilizando etiquetas y cables. Ambos circuitos son equivalentes

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/3labels/etiquetas-01.svg)  

# Circuito 2LEDON-INF

Esta es la **tercera implementación** del circuito 2LEDON-INF, que enciende 2 LEDs indefinidamente, hasta que se quite la alimentación

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/paralell/circuito-2LEDON-INF.svg)  

# Cronograma

El cronograma de este circuito es igual al del circuito [paralell](https://github.com/Obijuan/Icestudio-Digital/wiki/paralell)

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

Conceptos nuevos que no estaban en los circuitos anteriores:

* **Regla de etiquetas**: En una conexión múltiple, sólo puede haber una etiqueta en la izquierda (etiqueta de salida) y todas las que se quieran a la derecha (etiquetas de entrada)

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



