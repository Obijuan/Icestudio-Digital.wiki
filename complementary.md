# Circuito 011-complementary  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90not) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/011%E2%80%90not0)  |
|----|----|---| 

# Contenido

* [Ficha: Principio de complementaridad](#ficha-principio-de-complementaridad)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Señales complementarias](#se%C3%B1ales-complementarias)  
* [Principio de complementariedad](#principio-de-complementariedad)  
* [Cronograma](#cronograma)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)

# Ficha: Principio de complementaridad

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/complementary/complementary.svg)  

# Descargas
 
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/complementary/complementary.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/complementary/complementary.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/complementary/complementary.png?raw=true))  

# Descripción

En esta ficha se describe un **fragmento**. Es un **caso de uso** de la **puerta NOT**. Por la entrada se recibe **una señal** y por la salida de la puerta OR lo que se obtiene es su **complementaria**, también denominada **negada**

Si denotamos por `a` la señal de entrada, y por `x` la señal de salida, matemáticamente escribimos que: $x=\overline{a}$. Es decir, que `x` es la señal complementaria de `a`

# Señales complementarias

Definimos la **señal complementaria** de otra señal como aquella que es la **negada** en todos los intervalos de tiempo.  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/complementary/senal-complementaria.svg)  

# Principio de complementariedad

Dada una señal digital `a`, su **complementaria** es una nueva señal `x` que se calcula aplicando la **operación NOT**: $x=\overline{a}$

La señal complementaria está a nivel `1`en los instantes de tiempo en los que la señal `a` está a `0`, y está a `0` en los intervalos de tiempo en los que está  a `1`

# Cronograma

En el cronograma mostrado en la ficha se presenta la **complementaria** de la señal 1.  La señal 1 está activa durante los ciclos 3,4 y 5, por lo que la señal complementada está a `0` en esos intervalos, y a `1`en el resto

# Conceptos nuevos

* **Señal complementaria**: Se define la señal complementaria de una dada como auqella señal nueva que está activa (a `1`) en los intervalos de tiempo en los que la señal está a `0`, y viceversa, está a '0' en los intervalos donde la original está a `1`
* **Principio de complementaridad**: La señal complementaria se calcula aplicando una operación NOT a la señal original

# Enlaces

* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

