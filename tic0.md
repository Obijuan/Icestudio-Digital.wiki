# Circuito 078-tic0
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/zero%E2%80%90sreg%E2%80%901hot%E2%80%90iii%E2%80%90timer) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Tic0: Tic en ciclo 0 (encapsulado)](#ficha-tic0-tic-en-ciclo-0-encapsulado)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Componente tic0](#componente-tic0)  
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

# Componente tic0

🚧 TODO 🚧

El **componente heart-prescaler1:2** se encuentra en la [colección iceheart](https://github.com/FPGAwars/iceHeart), a partir de la versión 1.1. Por eso lo denominamos como **iceheart.prescaler1:2**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-prescaler1_2/iceheart-prescaler1_2.svg)  

En esta figura se muestra el significado de todos los iconos situados dentro del bloque prescaler1:2

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-prescaler1_2/iceheart-prescaler1_2-2.svg)  

* **Icono corazón**: El corazón ❤️ se usa para indicar un **bombeo de bits**. Es decir, que el componente es un generador que expulsa bits a un ritmo constante. En el caso de prescaler1:2 el bombeo es: 0-1-0-1-0-1-0-..., generándose un bit en cada ciclo de reloj del sistema

* **Reloj del sistema**: El texto **sys** indica que este componente **es del sistema**. Es decir, que funciona a la velocidad del reloj del sistema. Esto significa que en cada ciclo hay un cambio de estado. Esto lo vemos en el bombeo de los bits: se genera un nuevo bit por ciclo

* **Salida de tics**: Significa que los instantes en los que la señal se pone a `1`, sólo duran 1 ciclo. Los instantes a `0` podrían durar más, aunque en este caso también duran 1 ciclo. El componente se puede ver como un **bombeo de tics**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-prescaler1_2/iceheart-prescaler1_2-3.svg)

* **Arranque de la señal**: La señal se genera desde el **ciclo 0**. Es decir, en cuanto se alimenta el circuito empiza a generarse esta señal. El valor inicial de arranque es el indicado por su **parámetro**, que por defecto es 0. En el momento de **Bit Bang** arranca la señal con el valor 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-prescaler1_2/iceheart-prescaler1_2-4.svg)  

Si pensamos en el componente **prescaler1:2** como un generador de `tics`, es el de mayor frecuencia: genera un tic cada dos ciclos





![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/icesignals-tic0-1.svg)  

🚧 TODO 🚧

# Implementación de tic0

🚧 TODO 🚧

# Cronograma

El cronograma es el mismo que para el circuito [0sysdff1](https://github.com/Obijuan/Icestudio-Digital/wiki/0sysdff1). En el ciclo 0 aparece un pulso de 1 periodo de duración. A partir del ciclo 1 la señal permanece a `0`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/cronograma.svg)  

# Circuito TIC0

Este circuito es otra implementación del circuito abstracto **TIC0**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/TIC0.svg)  

# Evolución del estado

En esta tabla se representa la evolución del estado del circuito. Sólo hay 2 estados: El inicial, donde la señal vale `1`, y el final donde vale `0`

En esta **tabla** se muestra la **evolución**:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/evolucion-estado.svg)  

# Diagramas de estados

Es el mismo que el del circuito [0sysdff1](https://github.com/Obijuan/Icestudio-Digital/wiki/0sysdff1)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/diagrama-estados.svg)  

# Medición con el analizador lógico

Es el mismo que el del circuito [0sysdff1](https://github.com/Obijuan/Icestudio-Digital/wiki/0sysdff1)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/measure.png)  

# Recursos

Consume los mismos recursos que fel circuito [0sysdff1](https://github.com/Obijuan/Icestudio-Digital/wiki/0sysdff1)


| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Recopilación de componentes

🚧 TODO 🚧



# Conceptos nuevos

* **tic0**: Componente que genera un **tic inicial**. Se encuentra en la colección **iceSignals**

# Enlaces

* [Colección iceSignals](https://github.com/FPGAwars/iceSignals)
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 




