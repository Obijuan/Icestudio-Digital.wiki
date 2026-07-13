# Circuito 078-tic0
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/zero%E2%80%90sreg%E2%80%901hot%E2%80%90iii%E2%80%90timer) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Tic0: Tic en ciclo 0 (encapsulado)](#ficha-tic0-tic-en-ciclo-0-encapsulado)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Cronograma](#cronograma)  
* [Circuito TIC0](#circuito-tic0)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [diagramas de estados](#diagramas-de-estados)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia) 

# Ficha: Tic0: Tic en ciclo 0 (encapsulado)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/tic0.svg)  

# Descargas

* **Circuito Icestudio**: [tic0.ice](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/tic0/tic0.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/tic0.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/tic0.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/tic0.png?raw=true))  

# Descripción

Circuito que genera un **tic** en el ciclo 0 (tic inicial). Es equivalente al circuito [0sysdff1](https://github.com/Obijuan/Icestudio-Digital/wiki/0sysdff1), pero encapsulado en un **nuevo componente** llamado **tic0**, disponible en la colección [iceSignals](https://github.com/FPGAwars/iceSignals)

Este circuito es la base para construir números en **codificación one hot**

# Cronograma

🚧 TODO 🚧

Este circuito genera un **tic inicial**. Es decir, se genera un **pulso inicial de anchura 1 ciclo**. La señal está a `1` en el **ciclo 0** y luego pasa a `0` en el ciclo 1. Permanece en reposo durante todo el tiempo de vida del circuito 

# Circuito TIC0

🚧 TODO 🚧

El circuito abstracto **TIC0** es un circuito secuencial que genera por su salida la **funcion tic0**, la cual se cambia de `1` a `0` en el ciclo 1. Se trata de un pulso inicial de 1 ciclo de duración. Por definición, se llama **tic inicial**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/tic0.svg)  

Si se conecta un LED a su salida, se verá que está apagado indefinidamente. En realidad está encendido durante el ciclo 0, un ciclo después de encender el circuito, pero es tan rápido que el ojo humano no lo detecta. Para nosotros este circuito es similar a LEDOFF-INF

# Evolución del estado

🚧 TODO 🚧

En esta tabla se representa la evolución del estado del circuito. Sólo hay 2 estados: El inicial, donde la señal vale `1`, y el final donde vale `0`

En esta **tabla** se muestra la **evolución**:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/evolucion-estado.svg)  

# Diagramas de estados

🚧 TODO 🚧

En esta figura se muestra el **diagrama de estados** del circuito **0sysdff1**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/diagrama-estados.svg)  

La lectura del diagrama es la siguiente

* Inicialmente el circuito está en el estado 1 (porque el biestable D vale `1` en el ciclo 0)
* En el siguiente ciclo se transita al estado 0 (porque ahora el biestable almacena `0`)
* En el resto de ciclos el biestable sigue estando en el estado 0 (así hasta el infinito...). Nunca sale de él. Por eso se llama **estado final**

Así, de un golpe de vista se puede comprobar la evolución del circuito, y qué es lo que ocurre en cada ciclo

# Medición con el analizador lógico

🚧 TODO 🚧

La señal generada en **D0** es un **tic inicial**. Para medirlo correctamente hay que incluir la señal `time0` (Ver circuito [time0](https://github.com/Obijuan/Icestudio-Digital/wiki/time0)). Además, también incluimos el reloj del sistema (clk)

El circuito completo, que incluye las mediciones de `time0` y `clk`, es el mostrado en esta figura, aunque la única señal que nos interesa medir es la salida del biestable, que en esta medición se saca por el pin `D2`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/measure-2.svg)  

Este es el resultado:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/0sysdff1/measure-1.png)  

Tras el **BIT-BANG** la señal `q` se pone a `1`(y el analizador empieza la captura). Al cabo de un ciclo (que dura 83.3ns), la salida `q` se vuelve a poner a `0`. Comprobamos que efectivamente se trata de **un tic inicial**

La anchura del pulso se mide desde el **Bit-bang**. Vemos que efectivamente es de 1 ciclo. Antes del Bit-bang el pin está a `1`, pero es debido a la configuración de la FPGA

# Recursos

🚧 TODO 🚧

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

🚧 TODO 🚧

* **Pulso**: Señal que está activa **N** ciclos y luego pasa a `0`
* **Pulso inicial**: Un pulso que arranca en el ciclo 0
* **Tic**: Un pulso de duración 1 ciclo (N = 1)
* **Tic inicial**: Un pulso inicial de 1 ciclo
* **Circuito TIC0**: Circuito que genera un tic inicial. Se puede implementar de diferentes maneras


# Enlaces

🚧 TODO 🚧

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



🚧 TODO 🚧


