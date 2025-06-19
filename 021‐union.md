| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/020%E2%80%90ax%E2%80%90or) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Fihca: Principio de unión](#ficha-principio-de-uni%C3%B3n)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Unión de señales](#uni%C3%B3n-de-se%C3%B1ales)  
* [Principio de unión](#principio-de-uni%C3%B3n)  

# Ficha: Principio de unión

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/021-union/union.svg)  

# Descargas
 
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/021-union/union.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/021-union/union.png?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/021-union/union.png?raw=true))  

# Descripción

En esta ficha se describe un **fragmento**. Es un **caso de uso** de la **puerta OR**. Por las entradas se reciben **2 señales independientes**, y por la salida de la puerta OR lo que se obtiene es su **unión**

Si denotamos por `a` y `b` las dos señales de entrada, y por `x` la señal de salida, matemáticamente escribimos que: $x=a∪b$. Es decir, que `x` es el resultado de la unión de las señales `a` y `b`

# Unión de señales

Definimos la unión de dos señales como aquella nueva señal que está a `1` en los intervalos de tiempo donde alguna de las señales de entrada, o ambas,  están a `1`. En los intervalos donde las dos señales están a `0`, la unión vale `0`

En esta figura se muestra cómo se calcula gráficamente esta unión. Partimos de las dos señales de entrada, que son independientes. Las superponemos. Nos fijamos en los intervalos donde alguna está a `1`. Construimos la nueva señal haciendo que esté a `1` en esos intervalos, y `0` en resto

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/021-union/union-senales.svg)  

La operación de **unión de señales** nos permite **crear** señales nuevas a partir de unas señales originales. Este mecanismo de construcción lo utilizaremos más adelante, en circuitos más avanzados

# Principio de unión

Dadas dos señales digitales `a` y `b`, su **unión** es una nueva señal `x` que se calcula aplicando la **operación OR** entre ambas: $x=a∪b=a+b$

Esta señal unión está a nivel `1` en los instantes de tiempo en los que `a` o `b` también están a `1`. Sólo en los intervalos donde las entradas están a `0` su valor será `0`
