# Circuito 074-1hot-n
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90iii) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador one-hot de N biestables](#ficha-contador-one-hot-de-n-biestables)  
* [Descripción](#descripci%C3%B3n)  
* [Contando hasta el ciclo N-1](#contando-hasta-el-ciclo-n-1)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Circuito TicN](#circuito-tic-n)  
* [Midiendo el tiempo](#midiendo-el-tiempo)  
* [Caso de estudio: Contador unario de 13 biestables](#caso-de-estudio-contador-unario-de-13-biestables)  
* [Recursos](#recursos)  
* [Limitaciones en la cuenta y el tiepo medido](#limitaciones-en-la-cuenta-y-el-tiempo-medido)  
* [Problemas a resolver](#problemas-a-resolver)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia) 

# Ficha: Contador one-hot de N biestables

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/1hot-n.svg)  

# Descargas

* **Circuito Icestudio**: [1hot-13](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/1hot-13.ice?raw=true)  (Caso de estudio para N=13)
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/1hot-n/1hot-n.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/1hot-n.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/1hot-n.png?raw=true))  

# Descripción

Este circuito es en realidad un **esquema de circuito**, que generaliza la idea de **un contador 1-hot de N biestables**. Si queremos **contar hasta N**, necesitamos **conectar en serie N+1 biestables D del sistema**. O lo que es lo mismo, un **contador 1-hot de N biestables** puede contar hasta **N-1**

Con este esquema podemos construir **cualquier** contador 1-hot, de cualquier número de biestables y capaz de contar hasta cualquier número (siempre que haya espacio físico para incluir todos los biestables necesarios)

# Contando hasta el ciclo N-1

Como tenemos **N biestables**, hay **N casillas** por donde la marca se puede desplazar. Dado que en el biestable de la izquierda debe haber una marca inicial, este contador sólo puede **contar hasta N-1**. En esta figura se representa la evolución del estado a medida que transcurren los ciclos. En vez de los valores `1` y `0` se utiliza la marca 🟢️ y su ausencia

Los biestables los numeramos empezando por el de la izquierda, que es el N-1, hasta el de la derecha, que es el 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/cuenta-1.svg)  


Las salidas de los biestable están conectados a LEDs. Si pudiésemos ver el funcionamiento del circuito a **cámara lenta**, veríamos cómo la marca se va desplazando hacia la derecha, por las casillas (Biestables D), encendiendo el LEDs correspondiente, hasta que llega al último y se enciende el LED0. Esta es la señal que nos indica que se ha alcanzado el valor máximo. En el siguiente ciclo la marca sale del tablero y se obtiene un **valor inválido** del contador, que lo asociados a la condición de **overflow**

En esta **animación** veríamos esta cuenta:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/cuenta-2.gif)  

Observamos cómo se produce la cuenta 1-hot. En cada ciclo la marca se desplaza una posición a la derecha, hasta que en el ciclo N-1 llega al biestable N. En el ciclo N y siguientes el contador entra en overflow

# Diagrama de estados

Este es el **diagrama de estado** del circuito **1hot-n**. El estado inicial es `100...0` (que representa la cuenta 0 (ciclo 0)  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/diagrama-estados.svg)  

A partir del ciclo N, el estado siempre es `000...0`, que se corresponde con el **overflow**, y no se producen más cambios: Ya no hay movimiento de la marca en el tablero 

# Cronograma

Cuando tomamos la salida del último biestable (el del extremo derecho) del circuito **1hot-n**, lo que se obtiene es la función **tic-N**: Un pulso mínimo en el **ciclo N-1**. La salida del resot de biestables también devuelve un Tic, que indica el ciclo actual. Así, la salida de $B_0$ es un tic en el ciclo 0, la de $B_1$ en el 1... y la $B_{N-1}$ en el ciclo N-1

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/cronograma.svg) 

# Circuito Tic-N

El circuito **Tic-N** es un circuito que **cuenta** ciclos usando codificación 1-hot y que devuelve un tic cuando se ha alcanzado su valor máximo en el **ciclo N-1**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n/Tic-N.svg)  

El tiempo que está la señal a nivel bajo, que es el mismo tiempo que tarda en activarse, lo representanmos mediante **D**. Es un tiempo igual a **N-1 ciclos**

# Midiendo el tiempo

La señal **MAX** tarda un tiempo **D** en activarse desde que se enciende el circuito. Este tiempo, medido en ciclos es **N-1**. Pero si lo medimos en tiempo, la duración **D** en **segundos** es de:

$$D = (N-1).T = \frac{N-1}{F_{sys}}$$

Donde **N** es el **número de biestables** del contador unario y **T** es el periodo de cada ciclo. Este periodo es la inversa de la frecuencia del reloj del sistema $F_{sys}$

Esta fórmula es muy **importante** porque nos permite determinar **cuántos biestables** necesitamos para esperar un tiempo **D**, o a la inversa, conocer cuánto tiempo tarda un contador de **N biestables**

# Caso de estudio: Contador unario de 13 Biestables

🚧 TODO 🚧

Vamos a estudiar el caso particular de **un contador unario** de **12 biestables D** del sistema. Como tiene 12 biestables, nos permite contar hasta el ciclo 12. Aplicando la fórmula anterior, podemos calcular la duración de esta señal. Como se está utilizando la placa **Alhambra-II**, sabemos que $F_{sys}=12Mhz$, y al tener 12 biestables escribimos que $N=12$

Sustituyendo en la fórmula tenemos que:

$$D = \frac{N}{F_{sys}} = \frac{12}{12Mhz} = \frac{1}{10^6} = 10^{-6} = {1µs}$$

Este circuito empieza a contar en el ciclo 0 y enciendo los leds en los siguientes ciclos. El último LED (D0) se activa con la señal MAX, cuando han transcurrido exactamente **1µs** (un micro-segundo)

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

¡¡Sólo podemos medir un tiempo igual a **640µs** (aprox.)!!

# Problemas a resolver

Ya sabemos hacer circuitos para **contar**. Y más concretamente para contar **ciclos**. PERO nos encontramos con la limitación de que sólo podemos contar hasta **7680**, que en tiempo es igual a 640µs

Además, esta cuenta se realiz **una única vez**, comenzando en el **Bit-Bang**. Pero una vez alcanzado el valor máximo, ya NO PODEMOS VOLVER A CONTAR

Así que nos surgen los siguientes **PROBLEMAS**:

* **Problema de la cuenta única**:  ¿Cómo hacer para que una cuenta se pueda repetir más de una vez?
* **Problema de la cuenta máxima**: ¿Cómo hacer para aumentar nuestra cuenta?

Son problemas generales, pero de momento como lo único que sabemos es **contar tiempo**, estos problemas los aplicamos a la medida del tiempo, y los podemos reformular de la siguiente manera:

* **Problema del tiempo relativo**: ¿Cómo podemos medir un intervalo de tiempo? (y no sólo absoluto, desde el Bit-Bang)
* **Problema del tiempo máximo**: ¿Cómo podemos hacer para medir un tiempo mayor a 640µs?

Añadimos, además, otros problemas importantes:

* **Problema del almacenamiento persistente**: ¿Cómo podemos hacer para que un biestble almacena la misma información durante más de un ciclo?. Su comportamiento es capturar el dato de la entrada en cada ciclo del sistema...
* **Problema de la cuenta de eventos**: ¿Cómo podemos contar otras cosas que no sea ciclos?
* **Problema de la alta velocidad**: ¿Cómo hacer circuitos que funcionen más lentamente para que los humanos podamos ver su evolución?

Y de manera **más concreta**, nos podemos hacer las siguientes preguntas (son aplicación de lo anterior):

* **Problema del segundo**: ¿Cómo podemos medir un intervalo de tiempo de 1 segundo?
* **Problema de la señal de 1Hz**: ¿Cómo podemos generar una señal de frecuencia 1Hz? (Periodo total de 1 segundos. Medio seugundo a nivel alto y medio a nivel bajo, que se repita indefinidamente)

Si hacemos un cálculo rápido para entender el **problema del segundo**, con lo que sabemos ahora, tendríamos que utilizar **12 millones de Biestables D** para construir un contador unario que active una señal al cabo de 1 segundo

Estos problemas aparecen porque **la cuenta unaria es muy limitada**. Es muy sencilla y fácil de implementar, pero tiene esta **limitación** de que **NO ESCALA**. Se necesitan muchísimos biestables para realizar cuentas grandes. Aunque el sistema unario lo seguiremos usando, por su simplicidad, necesitamos nuevas ideas para superar estas limitaciones

# Conceptos nuevos

Al **generalizar** el contador unario de 2 y 3 marcas, nos encontramos con que ***aparecen problemas nuevos**, que de momento no podemos resolver con lo que tenemos:

* **Problema de la cuenta única**:  ¿Cómo hacer para que una cuenta se pueda repetir más de una vez?
* **Problema de la cuenta máxima**: ¿Cómo hacer para aumentar nuestra cuenta?
* **Problema del almacenamiento persistente**: ¿Cómo podemos hacer para que un biestble almacena la misma información durante más de un ciclo?
* **Problema de la cuenta de eventos**: ¿Cómo podemos contar otras cosas que no sea ciclos?
* **Problema de la alta velocidad**: ¿Cómo hacer circuitos que funcionen más lentamente para que los humanos podamos ver su evolución?

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



🚧 TODO 🚧


