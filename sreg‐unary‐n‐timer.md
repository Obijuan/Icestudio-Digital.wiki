# Circuito 055-sreg-unary-n-timer
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n%E2%80%90timer) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait) |
|----|----|---| 

# Contenido

* [Ficha: Temporizador unario de N ciclos implementado con registro de desplazamiento encapsulado](#ficha-temporizador-unario-de-n-ciclos-implementado-con-registro-de-desplazamiento-encapsulado)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [META-componente: Registro de desplazamiento de N bits](#meta-componente-registro-de-desplazamiento-de-n-bits)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Recursos](#recursos)  
* [Recopilación de componentes](#recopilaci%C3%B3n-de-componentes)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia) 

# Ficha: Temporizador unario de N ciclos implementado con registro de desplazamiento encapsulado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-n-timer/sreg-unary-n-timer.svg)  

# Descargas

* **Circuito Icestudio**: Caso de estudio: [unary-12-timer.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-n-timer/unary-12-timer.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-n-timer/sreg-unary-n-timer.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-n-timer/sreg-unary-n-timer.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-n-timer/sreg-unary-n-timer.png?raw=true))  

# Descripción

Esta ficha describe un esquema de circuito similar a [unary-n-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n%E2%80%90timer), pero implementada mediante un **registro de desplazamiento de N bits encapsulado**

Para representar de forma genérica a cualquier registro de desplazamiento de N bits, utilizamos un **META-Componente**

# META-componente: Registro de desplazamiento de N bits

Un **META-componente** es un **bloque ficticio**, que no existe ni siquiera en el propio Icestudio. Lo utilizamos en los esquemas para representar un **bloque concreto**, asignando un valor a sus parámetros

Así, en el caso de un **Registro de desplazamiento de N bits**, el parámetro es `N`. En los esquemas utilizamos el META-Componente, pero luego en los circuitos reales se tiene que sustituir por su bloque correspondiente

En esta figura se muestra un ejemplo. El Meta-registro de desplazamiento de N bits se sustituye por su registro de desplazamiento concreto, por ejemplo de 2, 3 ó 4 bits...

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-n-timer/meta-componente-1.svg)  

# Evolución del estado

Es la misma que para el circuito [unary-n-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n%E2%80%90timer)  

# Diagrama de estados

Es el mismo que para el circuito [unary-n-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n%E2%80%90timer)  

# Cronograma

Es el mismo que para el circuito [unary-n-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n%E2%80%90timer)  

# Recursos

Son los mismos que para el circuito [unary-n-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n%E2%80%90timer)  

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  4       |  256   | Bloques de E/S |

# Recopilación de componentes

Estos son todos los componentes de los que disponemos hasta el momento para construir los circuitos

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-n-timer/recopilacion-componentes.svg)  

Al incluir el **META**-componente, se está representando a todos los registro de desplazamiento de N bits. Por ello, a partir de ahora, utilizaremos sólo este componente en las recopilaciones de componentes futuras

# Conceptos nuevos

* **META-Componente**: Componentes virtual parametrizado, que representa a muchos componentes reales
* **Meta-registro de desplazamiento**: Es el meta-componentes usado para representar a TODOS los registros de desplazamiento del sistema, básicos

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


