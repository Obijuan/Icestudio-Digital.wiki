# Circuito 047-unary-mod3
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii%E2%80%90rst) | Navegar por los circuitos |  [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod4) |
|----|----|---| 

# Contenido

* [Ficha: Contador unario módulo 3](#ficha-contador-unario-m%C3%B3dulo-3)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Ruta de datos y control](#ruta-de-datos-y-control)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Contadores módulo N](#contadores-m%C3%B3dulo-n)  
* [Señales periódicas](#se%C3%B1ales-peri%C3%B3dicas)  
* [Ciclo de trabajo](#ciclo-de-trabajo)  
* [Visualización en los LEDs](#visualizaci%C3%B3n-en-los-leds)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Importancia del circuito](#importancia-del-circuito)  
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia) 

# Ficha: Contador unario módulo 3

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/unary-mod3.svg)  

# Descargas

* **Circuito Icestudio**: [unary-mod3.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/unary-mod3.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/unary-mod3.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/unary-mod3.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/unary-mod3.png?raw=true))  

# Descripción

Este circuito es un contador unario de **2 marcas**, que realiza la cuenta que ya conocemos: `00`, `10` y `11`. PERO tiene la particularidad de que vuelve automáticamente a la cuenta `00` tras llegar a su valor máximo `11`. Es decir, que es un contador que está **contando continuamente**, pero volviendo siempre al principio. Este tipo de contadores reciben el nombre de **contadores módulo N**, siendo N en número de estados por los que pasa el contador. En este circuito el circuito es **módulo 3**, ya que pasa por 3 cuentas diferentes: `00` (inicial), `10` y `11`(valor máximo)

¿Qué es lo que hace que el contador vuelve al comienzo al alcanzar el valor máximo? Utilizamos la señal **MAX** del contador, que es la que sale del biestable de más a la derecha, para realizar el **RESET** del circuito

De hecho, este circuito es muy parecido a [unary-ii-rst](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90rst), pero la señal de reset se obtiene **del propio circuito** en vez de llegar el exterior. Ahora el reset se realiza automáticamente, cada vez que se alcanza el valor máximo, en vez de hacerse de manera manual

Debido a esto, este es el **primer circuito** que está **constantemente en funcionando**. Y NUNCA PARA, hasta que no se quite la alimentación

# Ruta de datos y control

El contador unario de 2 marcas tiene la señal **MAX** que indica cuándo se ha alcanzado su valor máximo. Esta señal es la que se introduce en el **circuito de contol** para generar la microórden de **RESET** (en realidad la de enable, que es su negada) y esta es la que se **realimenta** en el propio circuito para provocar su vuelta al estado inicial

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/ruta-datos-control.svg)  

Es gracias a esta **señal de feedback** por lo que el circuito vuelve a su estado inicial y se realizan las **repeticiones**

# Evolución del estado

La cuenta empieza en el Ciclo 0, y se repite **periódicamente** cada 3 ciclos de reloj: `00`, `10` y `11`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/estado-1.svg)  

# Diagrama de estado

Las transiciones del estado se producen **en cada ciclo**, por eso no se pone la señal que genera esta transición. El diagrama de estados forma un **bucle espacial**, en el que se pasa de un estado al siguiente en cada ciclo, y del último se vuelve al primero

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/diagrama-estados.svg)  

Viendo este diagrama comprendemos perfectamente que el estado del circuito nunca para, y que está dando vueltas constantemente, a la velocidad del reloj del sistema. Se trata de un **diagrama de estados cerrado**, que da vueltas sobre sí mismo

# Cronograma

En el cronograma se aprecia cómo las señales D7 y D6 son **periódicas**. Se muestra su funcionamiento desde el ciclo 0, pero en realidad esto se propaga hasta el infinito, hasta que la alimentación se quite. El que las señales sean periódicas es debido a que su **estado** se repite, debido a la señal de **feedback**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/cronograma.svg)  

# Medición con el analizador lógico
 
Debido a que este circuito genera señales periódicas, NO ES NECESARIO comenzar la captura en el **BIT-BANG**. Por tanto NO NECESITAMOS la señal `time0`. Basta con utilizar alguna de las dos señales de estado. En el pantallazo se ha utilizado el flanco de bajada de la señal `b1` para comenzar la captura

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/meassure-01.png)  

En la captura se comprueba que efectivamente las señales son periódicas, debido a que el estado se repite cíclicamente. Se ha añadido un contador de ciclos de reloj, que comienza en 0, pero NO significa que sea el ciclo 0, sino el primer ciclo a partir de la captura (y la captura se ha elegido para que sea similar a lo que ocurre en el ciclo 0 del Bit-Bang)

# Contadores módulo N

Este circuito es un **contador unario** de **2 marcas**, que realiza la cuenta que ya conocemos: 

* Ciclo 0: 
* Ciclo 1: 🟢
* Ciclo 2: 🟢🟢

Vemos que para realizar esta cuenta el circuito pasa por 3 estados: `00`, `10` y `11`

Definimos un **contador módulo N** como aquel que pasa por **N estados** y los repite indefinidamente

Como este circuito es **módulo 3**, significa que pasa por 3 estados y los repite periódicamente: `00`, `10`, `11`, `00`, `10`, `11`... También nos fijamos que este contador módulo 3 está implementando como un contador unario de 2 marcas

Esta es una **regla general**:

> [!IMPORTANT]
> Un contador unario módulo N tiene N-1 marcas (N-1 biestables)

> [!IMPORTANT]
> Un contador unario de M marcas nos permite implementar un contador unario módulo M+1

El **número de estados** (N) siempre es **una unidad mayor que la cantidad de marcas**, debido al hecho de que en el sistema unario el número 0 (estado 0) se representa como la ausencia de marcas

# Señales periódicas

Con este circuito ha resuelto el **problema de la cuenta única**, introducido en [unary-n](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n#problemas-a-resolver). La cuenta ya no es única, es decir, NO SE REALIZA UNA ÚNICA VEZ, sino que se realiza REPETIDAMENTE

Debido a esto, este es el **primer circuito** que **genera señales periódicas**. Basta con mirar la salida de sus biestables. Como el estado es periódico, cada una de estas señales sigue un patrón periódico. La señal `b1` (la del biestable de la izquierda) sigue este patrón: `0`, `1`, `1`... que se repite periódicamente. La señal `b0` (biestable de la derecha) tiene este otro patrón periódico: `0`, `0`, `1`

Ambas señales son **periódicas**, con un periodo de **3 ciclos**, que es igual a su módulo. Esto nos permite describir esta otra regla general:

> [!IMPORTANT]
> Las señales generadas por el estado de un contador unario **módulo N** son periódicas, y tienen un periodo de **N ciclos**

Todas las señales que salen del estado son periódicas, y tienen el mismo periodo N. En lo que se diferencian es en la cantidad de ciclos que está la señal a `1` y `0`

Para el caso del **contador unario módulo 3** la señal `b1` está 2 ciclos a `1`, mientras que la señal `b0` sólo está 1 ciclo a uno

# Ciclo de trabajo

Todas las señales periódicas tiene un parámetro que ya conocemos: su **periodo**: Es el número de ciclos que tarda la señal en **repetirse**. Pero las señales periódicas tienen otro parámetro muy importante: **el ciclo de trabajo**. Este parámetro nos indica el porcentaje de tiempo que la señal está a `1`. Es decir, dentro de un periodo, cuánto tiempo está la señal a `1`

El **ciclo de trabajo** nos indica la cantidad de **energía** que transmite la señal periódica. Hay dos casos extremos. Uno es cuando la señal NO está ningún ciclo a `0`. Esto sólo ocurre con la señal constante `0`, que por definición NO es periódica. El otro caso extremo es si la señal está todo el rato a `1`, que en este caso se trata de la señal constante `1`, y que tampoco es una señal periódica

Pero sí pueden ocurrir el resto de casos. Para una señal de periodo N, puede ocurrir que la señal está N-1 ciclos a '1', y el restante a `0`, o la mitad de los ciclos a `1` (N/2) y la otra mitad a `0`, o cualquier otra posibilidad.

En cualquiera de los casos, **cuanto mayor es el ciclo de trabajo**, mayor es la energía que porta esta señal digital

El **ciclo de trabajo** de una **señal de periodo N ciclos**, se define como la división entre la cantidad de ciclos que está la señal a `1` dividido entre la cantidad todal de ciclos (N)

$$(Ciclo\ trabajo)W=\frac{Ciclos\ a\ 1}{N}=\frac{T_1}{N}$$  

En esta figura se muestran gráficamente los ciclos de trabajo de las dos señales generadas en el circuito **unary-mod3**: `b1` y `b0`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/ciclo-trabajo-01.svg)  

La señal `b1` tiene **más energía** que la señal `b0`

# Visualización en los LEDs

Cuando se prueba el circuito, y dado que las señales `b1` y `b0` son "muy rápidas", nuestro ojo lo que ve es que los dos LEDs están encendidos. PERO, la señal `b1` transmite más energía al LED que la `b0` dado que su ciclo de trabajo es mayor (66.6% frente al 33.3%)

Debido a esto ambas señales no se ven iguales en los leds, sino que `b1` luce con un poco más de intensidad. Esta diferencia depende del LED utilizado. En los leds de la placa AP-LED8-THT, esta diferencia se aprecia muy poco porque se han usado leds de alta intensidad, que son muy eficientes, y con muy poca energía lucen mucho. Por ello no se aprecia bien la diferencia

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/resultado.svg)  

Sin embargo, si se usan otros LEDs sí se aprecia mejor. Por ejemplo, si usamos los LEDs integrados en la placa Alhambra-II, por ejemplo LED0 y LED1, se aprecia un poco más esta diferencia de intensidad (aunque en la foto no se aprecia demasiado)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/resultado-2.svg)  

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  3       |  256   | Bloques de E/S |

# Conceptos nuevos

* **Señal de Feedback** (Realimentación): Es una señal generada en la ruta de datos que se vuelve a inyectar en el propio circuito, bien directamente o bien modificándola. Permite usar señales del circuito para controlar su comportamiento
* **Este es el primer circuito en usar una señal de feedback**
* **Repeticiones**: Cuando el circuito vuelve a su estado inicial y comienza a funcionar como si acabase de arrancar
* **Este es el primer circuito que realiza repeticiones automáticamente**. Estas repeticiones se realizan gracias a la señal de Feedback
* **Señal periódica**: Es aquella que tiene un patrón que se repite transcurrido un tiempo fijo denominado **periodo** (que lo medimos en ciclos)
* **Este es el primer circuito en generar una señal periódica**. Es debido a que su estado se repite
* Este circuito resuelve el problema de la **cuenta única**. Ahora la cuenta de 0 a 2 (en unario) se repite todo el rato
* **Periodo**: Son los ciclos que tarda una señal en repetirse
* **Ciclo de trabajo**: Es la división entre el número de ciclos que la señal está a `1` (en un periodo) dividido entre el periodo. Nos da información sobre la cantidad de energía que tiene la señal periódica (en cada periodo)
* **Contador módulo N**: Es un contador que tiene N estados que se repiten. Cuando la cuenta alcanza su valor máximo, vuelve de nuevo al estado inicial

# Importancia del circuito

Este circuito ha resuelto el **problema de la cuenta única**, lo que nos permite generar un contador **que NO se detiene nunca**, y que repite su cuenta indefinidamente. Esta característica nos permite generar **señales periódicas**, que son la clave para la **temporización**

# Enlaces

* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



🚧 TODO 🚧
* Efecto visual en los LEDs!!




