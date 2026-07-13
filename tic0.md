# Circuito 078-tic0
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/zero%E2%80%90sreg%E2%80%901hot%E2%80%90iii%E2%80%90timer) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Tic0: Tic en ciclo 0 (encapsulado)](#ficha-tic0-tic-en-ciclo-0-encapsulado)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Componente tic0](#componente-tic0)  
* [Implementación de tic0](#implementaci%C3%B3n-de-tic0)  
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

El **componente tic0** se encuentra en la [Colección iceSignals](https://github.com/FPGAwars/iceSignals). Lo denominamos como **icesignals.tic0**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/icesignals-tic0-1.svg)  

En esta figura se muestra el significado de todos los iconos situados dentro del bloque tic0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/icesignals-tic0-2.svg)  

* **Icono pulso** (grande): Este icono indica que el circuito genera un pulso genérico

* **Reloj del sistema**: El texto **sys** indica que este componente **es del sistema**. Es decir, que funciona a la velocidad del reloj del sistema. Esto significa que en cada ciclo hay un cambio de estado. Esto lo vemos en el bombeo de los bits: se genera un nuevo bit por ciclo

* **Salida de tics**: Significa que por la salida salen `tics`. En el caso concreto de este componente es un único tic en el ciclo 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/icesignals-tic0-3.svg)

* **Arranque de la señal**: La señal se genera desde el **ciclo 0**. Es decir, en cuanto se alimenta el circuito se genera la señal

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/tic0/icesignals-tic0-4.svg)  

# Implementación de tic0

El componente **tic0** lo usamos como una **caja negra**. Sabemos lo que hace de puertas para fuera, pero puede tener diferentes implementaciones

Desde **Icestudio**, pinchando en el componente accedemos a su interior, y podemos ver la implementación, que en este caso es el circuito [0sysdff1](https://github.com/Obijuan/Icestudio-Digital/wiki/0sysdff1)

Esta es su implementación:

🚧 TODO 🚧

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-prescaler1_2/implementacion-1.png)  

Los pines del bloque se muestran en la izquierda y la derecha como etiquetas oscuras sin nombre (porque no se han asignado nombres a los pines). Estos pines se conectan a los componentes de la implementación mediante etiquetas (pero se podrían conectar directamente)

En la implementación en Icestudio, la señal de reloj es **un pin más**, y hay que conectarlo explícitamente a la entrada de reloj de los componentes usados en la implementación. En este caso sólo al biestable del sistema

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




