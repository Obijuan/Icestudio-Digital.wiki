# Circuito 080-1hot-n-timer
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/tic0%E2%80%90sreg%E2%80%901hot%E2%80%90iii%E2%80%90timer) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90mod2) |
|----|----|---| 



# Contenido
* [Ficha: Temporizador 1-hot de N biestables](#ficha-temporizador-1-hot-de-n-biestables)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Implementaciones equivalentes](#implementaciones-equivalentes)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estados](#diagrama-de-estados)  
* [Cronograma](#cronograma)  
* [Midiendo el tiempo](#midiendo-el-tiempo)  
* [Caso de estudio: Temporizador 1-hot de 13 biestables](#caso-de-estudio-temporizador-1-hot-de-13-biestables)  
* [Mediciones con el analizador lógico](#mediciones-con-el-analizador-l%C3%B3gico)  
* [Limitaciones en el tiempo medido](#limitaciones-en-el-tiempo-medido)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  


# Ficha: Temporizador 1-hot de N biestables

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n-timer/1hot-n-timer.svg)  

# Descargas

* **Circuito Icestudio**: Caso de estudio: [1hot-n-timer.ice](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/1hot-n-timer/1hot-n-timer.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/1hot-n-timer/1hot-n-timer.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n-timer/1hot-n-timer.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n-timer/1hot-n-timer.png?raw=true))  

# Descripción

Este circuito es un **esquema de circuito** que describe **cómo construir** un temporizador 1hot de **N biestables**, que es capaz de medir un tiempo de **N-1 ciclos**. Transcurrido ese tiempo, el temporizador activa su señal **MAX**. Esto nos permite saber con total precisión cuándo han transcurrido los N-1 ciclos tras el arranque del sistema en el ciclo 0 (el Bit-bang)

Su estructura es la misma que la del [Circuito 1hot-n](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90n), pero se descartan las salidas de todos los biestables salvo la del situado en la derecha. Así, este circuito tiene en realidad una única salida (MAX), que indica cuándo han transcurrido los N-1 ciclos

De los **N biestables** del temporizador, **1** se utiliza para generar el **tic** inicial, que se inyecta en un **registro de desplazamiento** a la derecha de **N-1 biestables**, que es por donde se propaga este tic

# Implementaciones equivalentes

El temporizador 1hot de N biestables tiene **diferentes implementaciones equivalentes**:

* **Implementación sólo con biestables**: Sólo se utilizan componentes primitivos: Biestables y constantes

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n-timer/implementacion-1.svg)  

* **Implementación zero-sreg**: Se usa un biestable que almacena el tic inicial, que luego se propaga a la derecha por el registro de desplazamiento

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n-timer/implementacion-2.svg)  

* **Implementación tic0-sreg**: Componente tic0 en serie con un registro de desplazamiento a la derecha de N-1 bits. Esta es la implemención más compacta y con más abstracciones

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n-timer/implementacion-3.svg)  

# Evolución del estado

El estado del circuito es el mismo que el de [Circuito 1hot-n](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90n). Está formado por N biestables conectados en serie

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n-timer/estado-1.svg)  

# Diagrama de estados

El diagrama de estados es el miso que el de [Circuito 1hot-n](https://github.com/Obijuan/Icestudio-Digital/wiki/1hot%E2%80%90n)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n-timer/diagrama-estados.svg)  

# Cronograma

El cronograma sólo incluye una señal, la correspondiente a la salida del temporizador: MAX. Se activa una vez que han transcurrido los N-1 ciclos

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n-timer/cronograma.svg)  

# Midiendo el tiempo

La señal **MAX** tarda un tiempo **D** en activarse desde que se enciende el circuito. Este tiempo, medido en ciclos es **N-1**. Pero si lo medimos en tiempo, la duración **D** en **segundos** es de:

$$D = (N-1).T = \frac{N-1}{F_{sys}}$$

Donde **N** es el **número de biestables** del contador 1-hot y **T** es el periodo de cada ciclo. Este periodo es la inversa de la frecuencia del reloj del sistema $F_{sys}$

Esta fórmula es muy **importante** porque nos permite determinar **cuántos biestables** necesitamos para esperar un tiempo **D**, o a la inversa, conocer cuánto tiempo tarda un temporizador unario de **N biestables**

# Caso de estudio: temporizador 1-hot de 13 Biestables

Vamos a estudiar el caso particular de **un temporizador 1hot** de **13 biestables D** del sistema. Como tiene 13 biestables, nos permite contar hasta el ciclo 12. Aplicando la fórmula anterior, podemos calcular la **duración** de esta señal. Como se está utilizando la placa **Alhambra-II**, sabemos que $F_{sys}=12Mhz$, y al tener 13 biestables, $N=13$

Sustituyendo en la fórmula tenemos que:

$$D = \frac{N-1}{F_{sys}} = \frac{12}{12Mhz} = \frac{1}{10^6} = 10^{-6} = {1µs}$$

Este circuito empieza a contar en el ciclo 0 y el LED0 se enciende con la señal MAX, cuando han transcurrido exactamente **1µs** (un micro-segundo)

Esta es la implementación utilizando la representación **tic0-sreg**:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n-timer/caso-estudio-13-biestables.png)  

## Mediciones con el analizador lógico

Todas las implementaciones son equivalentes. En este pantallazo se muestran las mediciones para la implementación **tic0-sreg**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/1hot-n-timer/measure.png)  

Comprobamos que efectivamente el temporizador se activa transcurrido **1µs**

# Limitaciones en el tiempo medido

¿Cuál es el tiempo máximo que podemos medir? Dado que es un temporizador 1-hot de ${N-1}_{max}$ ciclos, necesitamos $N_{max}$ biestables. Sabiendo que en total tenemos **7680 celdas lógicas** en la placa **Alhambra-II**, llegamos a la conclusión de que **como mucho** podríamos contar hasta **7680** ciclos (sería uno menos, pero lo redondeamos)

Si esto lo pasamos a tiempo (calculando $$D_{max}$$), tenemos que **el tiempo máximo** que se puede medir es:

$$D_{max} = \frac{{N-1}_{max}}{F_{sys}} = \frac{7679}{12Mhz} = 640x10^{-6} = 640µs$$ 

¡¡Sólo podemos medir un tiempo igual a **640µs** (aprox.)!!
Este tiempo es similar al del circuito [unary-n-timer](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90n%E2%80%90timer) (aunque mide un ciclo menos)
 
# Recursos

En cada celda lógica hay un biestable D. Por tanto para implementar un temporizador 1hot de N biestables necesitamos al menos **N celdas lógicas**. Debido a la inclusión de la constante `0`, necesitamos un bloque adicional, porque lo que, de manera general (y aproximada) el número celdas lógicas utilizadas por un temporizador unario de N marcas es de **N+2**

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  N+2     |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

* No hay conceptos nuevos introducidos

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceSignals](https://github.com/FPGAwars/iceSignals)
* [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki): Colección para Icestudio. Registros de desplazamiento
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

