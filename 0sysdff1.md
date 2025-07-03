# Circuito 034-0sysdff1
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/0sysdff0) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Tic en ciclo 0](#ficha-tic-en-ciclo-0)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Pulsos](#pulsos)  
* [TICs](#tics)  
* [Cronograma](#cronograma)  
* [Circuito TIC0](#circuito-tic0)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [diagramas de estados](#diagramas-de-estados)  


# Ficha: Tic en ciclo 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/0sysdff1.svg)  

# Descargas

* **Circuito Icestudio**: [0sysdff1.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/0sysdff1.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/0sysdff1.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/0sysdff1.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/0sysdff1.png?raw=true))  

# Descripción

Este circuito es uno de los **fundamentales** y que se utilizará mucho. Nos permite generar un **pulso inicial** cuya duración es **un ciclo**. El **estado inicial** del biestable D es `1`, por lo que al arrancar el circuito la salida es `1` en el ciclo 0. Pero como por su entrada hay un `0` constante, a partir del ciclo 1 su estado cambia a `0`

Se genera una señal que vale `1` en el ciclo 0, y luego pasa a `0` en el ciclo 1, permaneciendo en reposo hasta que se apague el circuito

Este pulso inicial tiene los siguientes **usos**, que irán apareciendo en láminas posteriores:
* Construir otras señales a partir de este pulso
* Generar la **señal de arranque** para otros circuitos
* Condición inicial para los **contadores one-hot**

# Pulsos

Definimos un **pulso** como una señal digital que está **N** ciclos a nivel alto y luego pasa a `0`. Según donde produzca el pulso la forma varía ligeramente

* Si el pulso se produce en el **ciclo 0**, hablamos de **pulso inicial**. Tiene una duración de N ciclos (N>=1). Este pulso, por definición siempre estará a `1` en el ciclo 0. Su valor en los sucesivos ciclos depende de la duracción. En esta figura vemos un ejemplo de **2 pulsos iniciales**. El primero tiene duración de **2 ciclos** y el siguiente de **3 ciclos**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/pulso-1.svg)  

El valor de los pulsos antes del ciclo 0 NO APLICA para la definición de pulso. Es a partir del ciclo 0, cuando se contabiliza su duración

* Si el pulso se produce en cualquier otro ciclo distinto del inicial, reciben el nombre de pulsos. En estos casos, antes de ponerse el pulso a `1`, están a `0`. Durante N ciclos están a `1` y vuelve a `0`. En esta figura se muestra un ejemplo de **2 pulsos** que se generan en diferentes instantes de tiempo y que tienen también diferentes duraciones

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/pulso-2.svg)  

# TICs

Los **pulsos** que tienen una **duración de 1 ciclo** se denominas **tics**. Tienen nombre propio porque son unas señales que se utilizan muchísimo. Se usan principalmente para indicar que ha ocurrido un **evento** o suceso en el circuito: el usuario ha apretado un pulsador, un circuito ha completado una tarea, ha transcurrido el tiempo establecido...

Si este tic se genera en el ciclo 0, se denomina **tic inicial**

En esta figura se muestran **diferentes tics**. El primero es un tic inicial. El segundo se produce en el ciclo 2 y el tercero en el ciclo 6

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/tic-1.svg)  

# Cronograma

Este circuito genera un **tic inicial**. Es decir, se genera un **pulso inicial de anchura 1 ciclo**. La señal está a `1` en el **ciclo 0** y luego pasa a `0` en el ciclo 1. Permanece en reposo durante todo el tiempo de vida del circuito 

# Circuito TIC0

El circuito abstracto **TIC0** es un circuito secuencial que genera por su salida la **funcion tic0**, la cual se cambia de `1` a `0` en el ciclo 1. Se trata de un pulso inicial de 1 ciclo de duración. Por definición, se llama **tic inicial**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/tic0.svg)  

Si se conecta un LED a su salida, se verá que está apagado indefinidamente. En realidad está encendido durante el ciclo 0, un ciclo después de encender el circuito, pero es tan rápido que el ojo humano no lo detecta. Para nosotros este circuito es similar a LEDOFF-INF

# Evolución del estado

En esta tabla se representa la evolución del estado del circuito. Sólo hay 2 estados: El inicial, donde la señal vale `1`, y el final donde vale `0`

En esta **tabla** se muestra la **evolución**:

![]()  

# Diagramas de estados

Los circuitos con elementos secuenciales tienen un estado: Es decir, almacenan un número. Como hemos visto, según transcurre el tiempo, este estado va cambiando. Decimos que **evoluciona**

Los **diagramas de estados** nos permiten representar gráficamente  el estado del circuito, y hacia dónde va a evolucionar en función del tiempo

## Diagrama de estados del biestable D del sistema

Vamos a dibujar el diagrama de estados del **Biestable D** del sistema. Como almacena un bit, sólo puede estar en dos estados: que denominamos el **estado 0** y el **estado 1**. Cada uno está asociado a los valores `0` y `1` respectivamente. Estos estados se representan mediante dos círculos. Están asociados a la salida `q` del biestable. Si el biestable se encuentra en el **estado 0** significa que tiene **almacenado** el valor `0`, y por tanto por su salida `q` sale `0`

Además se añaden unas flechas que denominamos **transiciones**. Cada flecha representa un **flanco de subida** en el reloj. Es decir, una transición al siguiente ciclo. En la parte superior de la flecha se indica el valor de la entrada `d` del biestable que genera esa transición

El diagrama final para el biestable D del sistema se muestra en esta figura:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ax-sysdff/diagrama-estados-1-sysdff.svg)  

Su lectura se realiza de la siguiente manera:

* Si el biestable se encuentra en el **estado 0** y por su entrada `d` hay un `1`, al llegar un flanco de subida se produce una transición al siguiente estado 1. Lo que almacena ahora el biestable es el valor `1`
* Si el biestable se encuentra en el **estado 1** y llega un `0` por `d`, se cambia al estado 0. Ahora se almacena un `0` 
* Si el biestable está en el estado 0 y llega un `0` por su entrada, en el flanco de reloj permanecerá en ese mismo estado
* Si el biestable está en el estado 1 y llega un `1` por su entrada, en el flanco de reloj permanecerá en ese mismo estado

## Diagrama de estados del circuito **ax-sysdff**

Particularizando ahora para el circuito de la ficha, obtenemos su **diagrama de estados**. Nos indica cómo evoluciona el estado según transcurren los ciclos de reloj

Como la entrada `d` está cableada al valor `1`, no es necesario indicarlo en las tansiciones. Las transiciones ahora representan ciclos

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ax-sysdff/diagrama-estados-2-cto.svg)  

La lectura del diagrama es la siguiente

* Inicialmente el circuito está en el estado 0 (porque el biestable D vale `0` en el ciclo 0)
* En el siguiente ciclo se transita al estado 1 (porque ahora el biestable almacena `1`)
* En el resto de ciclos el biestable sigue estando en el estado 1 (así hasta el infinito...)

Así, de un golpe de vista se puede comprobar la evolución del circuito, y qué es lo que ocurre en cada ciclo

🚧 TODO 🚧

# Medición

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/measure-1.png)  

