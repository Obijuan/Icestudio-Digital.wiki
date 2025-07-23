# Circuito 043-unary-ii-wait2
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario de 2 marcas con espera en 0 y I](#ficha-contador-unario-de-2-marcas-con-espera-en-0-y-i)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Barra de progreso](#barra-de-progreso)  
* [Ruta de datos y control](#ruta-de-datos-y-control)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Reset](#reset)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Importancia del circuito](#importancia-del-circuito)  
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  


# Ficha: Contador unario de 2 marcas con espera en 0 y I

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/unary-ii-wait2.svg)  

* **Circuito Icestudio**: Caso de estudio: [unary-ii-wait2.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/unary-ii-wait2.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/unary-ii-wait2.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/unary-ii-wait2.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/unary-ii-wait2.png?raw=true))  

# Descripción

Este circuito implementa un **contador unario** de 2 marcas que funciona manualmente. Tiene **2 estados de espera**, asociados a los estados `00` (Cuenta 0, sin marcas) y `10` (Cuenta: 🟢)

Este circuito es similar al  [unary-ii-wait](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait), pero añadiendo un estado de espera adicional al comienzo. Esto se logra añadiendo otra **puerta AND de habilitación**, entre el `1` de la izquierda y el primer biestable D

Debido a este estado de espera inicial, al arrancar el circuito permanece en el estado `00`. Cuando se deja pulsado el botón `SW1`, el `1`se conecta queda conectado con el primer biestable y se escribe la primera marca: El contador cuenta I, y pasa al estado `10`. Y aquí permanece en el segundo estado de espera, que es el mismo que el del circuito  [unary-ii-wait](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait)

Si se aprita `SW2` (manteniendo pulsador `SW1`), el sistema realiza la siguiente cuenta: 🟢🟢, y alcanza su valor máximo

Cuando se liberan ambos pulsadores, los dos biestables se **reinicial** (se hace un reset) y el contador vuelve a su **estado inicial**, por lo que la cuenta puede volver a comenzar

En este circuito la **ruta de datos** está controlada por **2 señales** de control, ambas provenientes de los pulsadores (Control manual)

# Barra de progreso

Al ser un contador unario de 2 marcas, en realidad está representando una **barra de progreso** de 2 marcas, pero esta vez el avance de la barra se produce **manualmente** mediante la pulsación de los botones `SW1` y `SW2`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/barra-progreso-1.gif)  

Lo que estamos haciendo **manualmente** es introducir un número unario, especificando la primera marca con `SW1`, y la segunda con `SW2`. El resultado se refleja en los LEDs, y la barra avanza hacia la derecha

Una vez que se suelta los pulsadores, el contador vuelve a **su estado inicial**

Este es el **primer circuito** que sufre un **reset** y puede volver a su estado inicial, por lo que el proceso de cuenta se puede repetir indefinidamente. ¡Es el primer circuito que no tiene un fin! ¡Podemos repetir su funcionamiento cuantas veces queramos!

# Ruta de datos y control

La **ruta de datos** está formada por los **dos biestables** conectados entre ellos por la **puerta AND** de habilitación (Igual que en el circuito [unary-ii-wait](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait)), y por el **bit-1** constante que ahora está conectado al biestable izquierdo a través de otra **puerta AND** de habilitación

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/ruta-datos-1.svg)  

La misión de estas dos puertas es dejar pasar los `1`s (enable), o bien realizar un **reset** (poner a `0`) los biestables. El **circuito de control** lo componen las **2 señales de control** que vienen de los **pulsadores externos**

# Evolución del estado

El estado es el mismo que en el circuito [unary-ii-wait](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait). Hay 2 biestables, porque es un contador unario de 2 marcas. La diferencia es que ahora, al arrancar en el **ciclo 0** el estado NO evoluciona automáticamente y cambia en el ciclo 1, sino que permanece a `00` (los dos biestables en estado de reset) hasta que en el **instante i** se aprieta el pulador `SW1`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/estado-1.svg)  

En ese **ciclo i** se habilita la entrada del primer biestable y se captura el primer `1`. El estado ahora es `10`. Mientras `SW1` siga pulsado el estado permanece igual, hasta que en el instante `j` está apretado el pusaldor `SW2` y por tanto el circuito evoluciona hacia el estado `11`, alcanzando su valor **máximo**. Ambos biestables valen `1`. El contador **ha finalizado la cuenta**. Lo podríamos considerar como un **estado final**

# Reset

Mientras los dos pulsadores estén apretados, el circuto se mantiene con la cuenta máxima. En un momento determinado, por ejemplo en el **ciclo w**, se sueltan los dos pulsadores. En ese momento las AND de habilitación sacan un `0` por sus salidas y ambos biestables capturan ese valor `0`, volviendo a **su estado inicial**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/estado-2.svg)  

Este proceso no se tiene por qué realizar en un único ciclo. Si sólo se suelta `SW1`, primero se resetea el biestable izquierdo y en el siguiente ciclo se propaga al derecho (da igual si `SW2` está o no apretado)

Como este circuito está controlado por un humano, trabajamos a velocidad **humana**, por tanto no nos fijamos en los detalles. El resultado es que el contador vuelve a `0`, aunque el transitorio puede durar más de un ciclo

Este es el **primer circuito** en el que se puede hacer un **RESET**, para llevar el circuito a su estado inicial, y por así volver a comenzar (repetir)


# Diagrama de estado

El diagrama de estados **aproximado** es el mostrado en este figura

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/diagrama-estado.svg)  

No están dibujados todos los detalles. Se tiene en cuenta que las señales `SW1` y `SW2` funcionan a velocidad **humana**. El RESET en realidad tiene un transitorio que se está obviando en este diagrama. Estrictamente el reset sólo se podruce cuando `SW1` y `SW2` son `0` a la vez. Cuando el usuario tiene ambos pulsadores apretados y los suelta, no se ponen ambas señales a `0` a la vez, sino que uno lo hace antes. Por ello hay un transitorio inapreciable por el ojo humano en el que el circuito pasa por diferentes estados antes de llegar de nuevo al inicial. También ocurre que las señales `SW1` y `SW2` tiene efectos "rebotes" y no pasan de `1` a `0` de manera limpia. Todos estos efectos se han ignorado porque lo que nos interesa es el comportamiento en la velocidad humana

Es irrelevante, en este circuito, los ciclos que tarde en llegar al estado inicial de manera estable. Lo importante es que lo alcanzará, completando el reset

# Cronograma

En este cronograma se muestra la evolución de las señales de salida de los biestables cuando se aprietan los pulsadores SW1 y SW2 en los ciclos i y j respectivamente (En realidad se supone que se prietan un ciclo antes, y que tienen efecto en el ciclo siguiente)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/cronograma.svg)  

Igual que en el circuito anterior, hay que tener en cuenta que `SW1` y `SW2` son señanes **asíncronas**, que se pueden producir en cualquier momento. Se ha supuesto que se han generado en la mitad de los ciclos i-1 y j-1, pero podrían ocurrir en cualquier momento. El cambio de estado, no obstante, se produce de manera **síncrona** con el reloj

# Medición con el analizador lógico

Vamos a realizar diferentes mediciones. En la primera comprobamos lo que ocurre tras el **Bit-Bang**, cuando ninguno de los pulsadores `SW1` o `SW2` están apretados

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2/meassure-1.png)  

Comprobamos que el circuito se queda en el estado de **wait0**: el estado inicial `00`. No evoluciona mientras no se apriete el pulsador SW1

En la segunda medición verificamos la transición del estado `00` al estado `10` al apretar el pulsador `SW1` y cómo permanece en el nuevo estado (estado de `wait1`)

(captura)  

(DEBUG)  
🚧 TODO 🚧

Vamos a realizar diferentes mediciones. La primera la realizamos al arrancar el circuito, sin tener el pulsador SW1 apretado. Sabemos que en este caso el circuito debe evolucionar el estado `10` y quedarse ahí (wait)

Lo comprobamos con la medición:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/meassure-1.png)  

Efectivamente el **estado inicial**, tras el **Bit-bang** es `00`. En el siguiente ciclo se pasa directamente al estado `10` (b1=1, b0=0), y PERMANECE AHÍ. Con esto comprobamos que efectivamente este es un **estado de espera**

Si repetimos la medición con el pulsador SW1 apretado desde el **ciclo 0**, el resultado es exactamente el mismo que el circuito [unary-ii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii). Se realiza la cuenta hasta II y permanece en ese estado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/meassure-2.png)  

En la medión lo comprobamos. El sistema evoluciona automáticamente, en cada ciclo, por los estados `00`, `10` y `11`. El contador unario cuenta con normalidad

En la siguiente medición empezamos a medir cuándo se aprieta el pulsador, y NO desde el ciclo 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/meassure-3.png)  

Aunque en la captura aparecen los números de ciclos, pero son relativos al momento de comenzar la captura (que es ligeramente anterior a apretar el pulsador). En esta captura YA NO VEMOS el Bit-Bang!, sino unos ciclos N desde el comienzo. Comprobamos que efectivamente, el estado era `10`, y al apretar el pulsador, el estado evoluciona a `11`

Y ya por último, la última medición es comprobar el **Reset**: lo que ocurre al liberar el pulsador

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait/meassure-4.png)  

Efectivamente el estado evoluciona de `11` hacia `10`. Es decir, el biestable de la derecha (b0) se ha reseteado

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  4       |  256   | Bloques de E/S |

# Conceptos nuevos

* **Estado de espera**: Estado del circuito que NO evoluciona automáticamente en el siguiente ciclo, sino que permanece en ese mismo estado hasta que se activa alguna señal
* **Wait**: Es el nombre que usamos para denominar a los estados de espera
* **Barra de progreso**: Así denominamos a la cuenta unaria, cuando se realiza a una velocidad que los humanos podemos ver. El resultado es unas "luces" que avanzan de izquierda a derecha, similar a una barra de progreso o un vúmetro digital de LEDs
* **Ruta de datos**: Es la parte del circuito por donde se mueven los datos (fichas). Es lo que hasta ahora hemos conocido como **tablero de juego**
* **Señal de control**: Es una señal especial de 1 bit que sirve para establecer cómo se debe comportar un bit de datos. Decimos que esta señal controla ese dato (Ej. dejándolo pasar o no)
* **Circuito de control**: Es el circuito que genera las señales de control
* **Elementos de control**: Componentes de la ruta de datos que son gobernados por las señales de control, y que son los que físicamente modifican el comportamiento del dato
* **Concepto de reset**: Decimos que un biestable se ha inicializado, que se ha reseteado o que recibe un **reset** cuándo vuelve a su estado inicial
* **Señal asíncrona**: Son las señales que se generan con independencia del reloj del sistema. Por ejemplo las señales que se activan por la voluntad del usuario (como los pulsadores)

# Importancia del circuito

El circuito **Unary-ii-wait** es otro circuito **clave**, que abre muchas posibilidades nuevas

* Es el primer circuito que NO funciona a la velocidad del sistema, sino de manera más lenta. Esto es debido a que su funcionamiento depende de lo que haga el usuario. Por tanto funciona a velocidad humana
* Este es el primer circuito que **reacciona** a un evento. Aquí por reaccionar nos referimos a **cambiar de estado**

Con este circuito se empiezan a **abordar problemas** planteados anteriormente:

* **Problema de la cuenta de eventos**: Todavía no se ha solucionado, PERO este circuito evoluciona de un estado a otro SOLO cuando se produce el evento de apretar el pulsador
* **Problema de la alta velocidad**: Usando esta misma idea de los estados de espera, logramos un circuito que NO funciona a la máxima velocidad. Esto nos da pistas para solucionarlo por completo: hay que introducir estados de espera
* **Problema del almacenamiento persistente**: Si bien todavía NO está resuelto, ya tenemos pistas de cómo lograrlo... también con estados de espera

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



