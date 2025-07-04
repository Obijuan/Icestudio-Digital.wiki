# Circuito 035-1sysdff0-not
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/0sysdff1) | Navegar por los circuitos | [NEXT](https://github.com/Obijuan/Icestudio-Digital/wiki/delay1) |
|----|----|---| 

# Contenido

* [Ficha: Tic0 y Step1 son funciones complementarias](#ficha-tic0-y-step1-son-funciones-complementarias)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Cronograma](#cronograma)  
* [Circuito TIC0](#circuito-tic0)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [diagramas de estados](#diagramas-de-estados)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Recursos](#recursos)  

# Ficha: Tic0 y Step1 son funciones complementarias

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1sysdff0-not/1sysdff0-not.svg)  

# Descargas

* **Circuito Icestudio**: [1sysdff0-not.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1sysdff0-not/1sysdff0-not.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1sysdff0-not/1sysdff0-not.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1sysdff0-not/1sysdff0-not.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1sysdff0-not/1sysdff0-not.png?raw=true))  

# Descripción

En este circuito se genera la función **tic0** de una manera diferente: mediante la negación del circuito [ax-dff](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff), que genera la función **step1**

Como se puede ver en este dibujo, al negar la función **step1** se obtiene el **tic inicial**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1sysdff0-not/step1-tic0.svg)  

# Cronograma

El cronograma es el mismo que el del circuito [0sysdff1](https://github.com/Obijuan/Icestudio-Digital/wiki/0sysdff1)

# Circuito TIC0

Esta es la segunda implementación del circuito **TIC0**, que genera un tic inicial

# Recursos

Exactamente los mismos que el circuito [0sysdff1](https://github.com/Obijuan/Icestudio-Digital/wiki/0sysdff1)  

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

* Las señales Tic0 y Step1 son **complementarias**. Una se obtiene como negación de la otra

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



