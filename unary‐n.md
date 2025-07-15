# Circuito 041-unary-n
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario de ciclos, de N marcas](#ficha-contador-unario-de-ciclos-de-n-marcas)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Contando hasta el ciclo N](#contando-hasta-el-ciclo-n)  
* [Caso de estudio: Contador unario de 12 biestables](#caso-de-estudio-contador-unario-de-12-biestables)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Circuito STEPN](#circuito-step-n)  
* [Midiendo el tiempo](#midiendo-el-tiempo)  
* [Caso de estudio: Contador unario de 12 biestables](#caso-de-estudio-contador-unario-de-12-biestables)  
* [Recursos](#recursos)  
* [Limitaciones en la cuenta y el tiepo medido](#limitaciones-en-la-cuenta-y-el-tiempo-medido)  
* [Problemas a resolver](#problemas-a-resolver)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  


# Ficha: Contador unario de ciclos de N marcas

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-n.svg)  

* **Circuito Icestudio**: Caso de estudio: [unary-12.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-12.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-n.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-n.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-n.png?raw=true))  

# Descripción

Este circuito es en realidad un **esquema de circuito**, que generaliza la idea de un contador unario de N marcas. Si queremos **contar hasta N**, necesitamos **conectar en serie N biestables D del sistema**. Ya sabemos construir contadores genéricos de N marcas, que cuentan hasta el ciclo N

De esta manera, con este esquema podemos construir **cualquier** contador unario. Esto es muy útil porque significa que ya podemos medir, en principio, **cualquier intervalo de tiempo** a partir del **ciclo 0**

# Contando hasta el ciclo N

Como tenemos **N biestables**, sólo podemos representar **N marcas** y por tanto sólo podemos **contar hasta N**. En esta figura se representa la evolución del estado a medida que transcurren los ciclos. En vez de los valores `1` y `0` se utiliza la marca 🟢️ y su ausencia


![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-n.svg)  


La salida del último biestable se conecta al **LED0**. Si pudiésemos ver el funcionamiento del circuito a **cámara lenta**, veríamos cómo la marca se va desplazando hacia la derecha, por las casillas (Biestables D) hasta que llega al último y se enciende el LED. Esta es la señal que nos indica que se ha alcanzado el valor máximo. A partir de ahí sabemos que han transcurrido al menos N ciclos

En esta **animación** veríamos esta cuenta:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/cuenta-2.gif)  

Observamos cómo se produce la cuenta unaria. En cada ciclo aparece una marca nueva, hasta que en el ciclo N se genera la marca N, y se enciende el LED. En los ciclos sucesivos el LED permanece encendido

Mirando el LED0 sabemos cuánto se ha alcanzado el final de la cuenta, y por tanto sabemos cuánto tiempo ha pasado desde el inicio del circuito. ¡Lo que tenemos es un cronómetro unario!

# Diagrama de estados

Este es el **diagrama de estado** del circuito **unary-n**. El estado inicial es `000...0` (Hay N `0`s, que representa la cuenta 0 (ciclo 0)  
Es una generalización de los diagramas que hemos visto en los circuitos [unary-ii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii) y [unary-iii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii)  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/diagrama-estados.svg)  

A partir del ciclo N, el estado siempre es `111...1`, y no se producen más cambios: Ya no hay movimiento de marcas en el tablero 

# Cronograma

Cuando tomamos la salida del último biestable (el del extremo derecho) del circuito **unary-n**, lo que se obtiene es la función **step-N**: Un escalón en el **ciclo N**. Esta es la señal que se utiliza como **arranque** o inicialización de otros circuitos

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/cronograma.svg)  

# Circuito STEP-N

El circuito **STEP-N** es un circuito que **cuenta en unario** ciclos y que enciende el LED a su salida cuánto se ha alcanzado el **ciclo N**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/STEP-N.svg)  

El tiempo que está la señal a nivel bajo, que es el mismo tiempo que tarda en activarse, lo representanmos mediante **D**. Es un tiempo igual a **N ciclos**

# Midiendo el tiempo

Este circuito genera una **señal de arranque** que tarda un tiempo **D** en activarse desde que se enciende el circuito. Este tiempo, medido en ciclos es **N**. Pero si lo medimos en tiempo, la duración **D** en **segundos** es de:

$$ D = N.T = \frac{N}{F_{sys}}$$

Donde **N** es el **número de biestables** del contador unario y **T** es el periodo de cada ciclo. Este periodo es la inversa de la frecuencia del reloj del sistema $F_{sys}$

Esta fórmula es muy **importante** porque nos permite determinar **cuántos biestables** necesitamos para esperar un tiempo **D**, o a la inversa, conocer cuánto tiempo tarda un contador de **N biestables**

# Caso de estudio: Contador unario de 12 Biestables

Vamos a estudiar el caso particular de **un contador unario** de **12 biestables D** del sistema. Como tiene 12 biestables, nos permite contar hasta el ciclo 12. Aplicando la fórmula anterior, podemos calcular la duración de esta señal. Como se está utilizando la placa **Alhambra-II**, sabemos que $F_{sys}=12Mhz$, y al tener 12 biestables escribimos que $N=12$

Sustituyendo en la fórmula tenemos que:

$$D = \frac{N}{F_{sys}} = \frac{12}{12Mhz} = \frac{1}{10^6} = 10^{-6} = {1µs}$$

Este circuito activa la señal (o enciende el LED) transcurridos exactamente **1µs** (un micro-segundo)

Este es el primer circuito con el que podemos medir este tiempo de 1µs. Esta es la pinta que tiene en **Icestudio**:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/unary-12-1.png)  

Para comprobar su funcionamiento realizamos las **mediciones** con el **analizador lógico**. Incluimos las señales de **time0**, para deterctar el **Bit-Bang** y el **reloj**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-n/measure-1.png)  

Desde el analizador vemos que efectivamente la señal se pone a 1 en el **ciclo 12**. Midiendo el tiempo con el propio analizador vemos que efectivamente la señal **step-12** está a `0` durante **1µs** (En la captura del analizador la señal se llama s_1us)  

# Recursos

En cada celda lógica hay un biestable D. Por tanto para implementar un contador unario de N biestables necesitamos al menos **N celdas lógicas**. Debido a la inclusión de la constante `1`, necesitamos un bloque adicional, porque lo que, de manera general (y aproximada) el número celdas lógicas utilizadas por un contador unario de N marcas es de **N+1**

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  4       |  256   | Bloques de E/S |

# Limitaciones en la cuenta y el tiempo medido

¿Cuál es la cuenta máxima ($N_{max}$) a la que podemos llegar? Dado que es un contador unario de $N_{max}$ marcas, necesitamos $N_{max}$ biestables (+1 adicional). Sabiendo que en total tenemos **7680 celdas lógicas** en la placa **Alhambra-II**, llegamos a la conclusión de que **como mucho** podríamos contar hasta **7680** ciclos (sería uno menos, pero lo redondeamos)

Si esto lo pasamos a tiempo (calculando $$D_{max}$$), tenemos que **el tiempo máximo** que se puede medir es:

$$D_{max} = \frac{N_{max}}{F_{sys}} = \frac{7680}{12Mhz} = 640x10^{-6} = 640µs$$

¡¡Sólo podmeos medir un tiempo igual a **640µs** (aprox.)!!

# Problemas a resolver

(DEBUG)  
🚧 TODO 🚧  

# Conceptos nuevos

(DEBUG)  
🚧 TODO 🚧  

No hay conceptos nuevos en este circuito. Es una extensión del contador unario de 2 marcas

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



(DEBUG)  
🚧 TODO 🚧  

* Cuanta tiempo! Hasta donde queramos
* Problema de los recursos!
* Cuántos biestables necesitamos para contar 1 segundo?

