| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/Dup) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/009%E2%80%903labels)  |
|----|----|---| 

# Contenido

* [Ficha: Etiqueta con duplicación de bits](#ficha-etiqueta-con-duplicaci%C3%B3n-de-bits)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Construcción del circuito](#construcci%C3%B3n-del-circuito)  
* [Circuito 2LEDON-INF](#circuito-2ledon-inf)  
* [Cronograma](#cronograma)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Etiqueta con duplicación de bits

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/label-dup/label-dup.svg)  

# Descargas

* **Circuito Icestudio**: [label-dup.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/label-dup/label-dup.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/label-dup/label-dup.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/label-dup/label-dup.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/label-dup/label-dup.png?raw=true))  

# Descripción

Este circuito **enciende 2 LEDs indefinidamente**. Es equivalente al circuito [paralell](https://github.com/Obijuan/Icestudio-Digital/wiki/006%E2%80%90paralell) y consume los **mismos recursos**

Está implementado de una manera diferente, mediante una **etiqueta** que define el cable **on**. De la etiqueta derecha se sacan dos cables, uno hacia `D1' y otro hacia `D0`

En este circuito NO se introducen ni principios ni conceptos nuevos. Es una aplicación directa del **principio de duplicación de bits**. Para la construcción de este circuito partimos del circuito [label](https://github.com/Obijuan/Icestudio-Digital/wiki/005%E2%80%90label) y luego lo extendemos conectando una salida adicional, utilizando el **principio de duplicación de bits** enunciado en el circuito [dup](https://github.com/Obijuan/Icestudio-Digital/wiki/007%E2%80%90Dup)   

# Construcción del circuito

Este es el primer circuito que podemos construir a partir de circuitos primitivos definidos previamente. Es por tanto un **circuito derivado**

Los **principios fundamentales de construcción** de este circuito se pueden definir mediante el siguiente **razonamiento**, o **reglas de producción**

* Hipótesis 1: Circuito primitivo *label*
* Hipótesis 2: Regla *dup*
* Acción: Aplicar Hipótesis 2 en la etiqueta derecha de 1
* **RESULTADO**: Circuito *label-dup*

# Circuito 2LEDON-INF

Esta es la **tercera implementación** del circuito 2LEDON-INF, que enciende 2 LEDs indefinidamente, hasta que se quite la alimentación

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/006-paralell/circuito-2LEDON-INF.svg)  

# Cronograma

El cronograma de este circuito es igual al del circuito [paralell](https://github.com/Obijuan/Icestudio-Digital/wiki/006%E2%80%90paralell)

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

Conceptos nuevos que no estaban en los circuitos anteriores:

* **Circuito derivado**: Circuito construido a partir de otros circuitos más fundamentales (primitivos) definidos anterioremente

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

