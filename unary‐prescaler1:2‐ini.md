# Circuito 067-unary-prescaler1:2-ini
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:2) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/heart%E2%80%90sysdiv2) |
|----|----|---| 

# Contenido

* [Ficha: Prescaler 1:2 con valor inicial](#ficha-prescaler-12-con-valor-inicial)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Osciladores y fase](#osciladores-y-fase)  
* [Señal periódica digital](#se%C3%B1al-peri%C3%B3dica-digital)  
* [Fase inicial](#fase-inicial)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Ciclo de trabajo](#ciclo-de-trabajo)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos)  
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia) 


# Ficha: Prescaler 1:2 con valor inicial

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/unary-prescaler1_2-ini.svg)  

# Descargas

* **Circuito Icestudio**: [unary-prescaler1_2-ini.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/unary-prescaler1_2-ini.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/unary-prescaler1_2-ini.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/unary-prescaler1_2-ini.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/unary-prescaler1_2-ini.png?raw=true))  

# Descripción

Generalización del circuito [unary-prescaler1:2](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:2), que permite especificar el valor de arranque de la señal generada: `0` ó `1`, mediante el parámetro **INI**, que denominamos **valor inicial** o **estado inicial**

La frecuencia de salida de la señal es la misma con independencia de este valor inicial: Fsys/2 (La mitad de la frecuencia del reloj del sistema)

Como el circuito es en realidad un **contador unario de una marca**, que se resetea para empezar desde 0, el parámetro **INI** es el **valor inicial** de este contador

Así, según el valor de **INI** tenemos los dos **circuitos reales** que generan las siguientes secuencias:

* **INI=0**: Secuencia 0-1-0-1-0-1-0-...
* **INI=1**: Secuencia 1-0-1-0-1-0-1-...

Observamos que las secuencias son **complementarias**: una es la negada de la otra

# Osciladores y fase


Las señales periódicas se **repiten** en el tiempo. Tienen la peculiaridad de que quedan todalmente definidas especificando sus valores para un único **periodo** [0,T]. El resto de la señal se forma mediante la concatenación de infinitos periodos

Las modelamos mediante **un oscilador** que se representa mediante un **radio** que gira describiendo una **circunferencia**. Podemos pensar en este oscilador como un cronómetro que tiene una aguja que gira en sentido antihorario (sentido positivo de los ángulos). Esta aguja se mueve a una velocidad angular constante. El **ángulo φ** que determina la posición del radio lo denominamos **fase**

Es este **movimiento circular** el que nos permite modelar la idea de **repetición**. Transcurrido un tiempo igual al periodo la aguja habrá completado una vuelta completa, volviendo a empezar

En esta figura se representa el oscilador en diferentes fases: 0, 90, 180 y 270. Al cabo de un tiempo t=T, se encuentra de nuevo en la fase 0, pero ya ha dado una vuelta

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/osciladores-1.svg)  

# Señal periódica digital

La señales periódicas digitales las modelamos a partir de un oscilador y una **función de fase**, que nos indica el valor de la señal en función de la **fase**. Matemáticamente las definimos así:

$$
f(φ) = 
\begin{cases}
0 & \text{si } φ \in [0, 180] \\
1 & \text{si } a \in (-180, 0]
\end{cases}
$$

El oscilador va dando vueltas. Según en la región que se encuentre la fase, la señal digital se pone a `0` ó a `1`. Esto se muestra gráficamente en la siguiente figura. Cuando la aguja está en el semicírculo superior, la señal digital está a `0`. Cuando entra en el semicírculo inferior, la señal se pone a `1`. Así es como se genera cada periodo de la señal

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/osciladores-2.svg)  

Las transiciones de un estado a otro de la señal se producen en las fases 0 y 180

# Fase inicial

La **fase inicial** es la posición de la aguja en el instante inicial (t=0). Se denota como $φ_0$. Cuando el **valor inicial** es INI=0, la secuencia arranca con el valor `0`, que se corresponde con la fase inicial de 0: $φ_0=0$. Por el contrario, cuando el valor inicial es INI=1, la secuencia arranca con el valor `1`, que se corresponde con una fase inicial de 180:  $φ_0=180$

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/osciladores-3.svg)  

# Evolución del estado

Este circuito es en realidad un **meta-circuito** que representa a dos circuitos reales, que se diferencian en el valor inicial. La evolución del estado depende de este valor inicial

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/estado-1.svg)  

# Diagrama de estado

Hay un diagrama de estado para cada uno de los dos **circuitos reales**. Ambos diagramas son similares. Sólo se diferencian en el estado inicial. Cuando INI=0, el estado inicial es el 0, y cuando INI=1, el estado inicial es el 1

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/diagrama-estados.svg)  

# Cronograma

Hay dos cronogramas, uno para cada circuito real

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/cronograma.svg)  

# Medición con el analizador lógico
 
🚧 TODO 🚧

Medimos ambos circuitos reales, con `INI=0` y `INI=1`, por separado. Como lo que nos interesa es su estado en el **ciclo inicial**, tenemos que visualizar el **Bit-bang**. Por ello hay que incluir en el circuito la señal **time0**

Esta es la medición correspondiente al circuito con valor inicial 0 (INI=0). Es igual a la del circuito [unary-prescaler1:2](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:2). La frecuencia de la señal de salida es de **6Mhz**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/measure-1.png)  

Esta es la medición correspondiente al circuito con valor inicial 1 (INI=1). La frecuencia de salida **es la misma**: 6Mhz. Lo único que cambia es el valor inicial 

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/measure-2.png)  


# Ciclo de trabajo

🚧 TODO 🚧

Ambas señales, cuando `INI=0` y `INI=1`, tienen el **mismo ciclo de trabajo** del 50%. La **fase inicial** (o el valor inicial) NO INFLUYE en la cantidad de energía transmitida por ciclo. Es decir, NO INFLUYE en el ciclo de trabajo φ

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2-ini/ciclo-trabajo-01.svg)  

# Recursos

🚧 TODO 🚧

* Recursos consumidos cuando INI=0:

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  3       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

* Recursos consumidos cuando INI=1

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |


# Conceptos nuevos

🚧 TODO 🚧

* **Oscilador**: Objeto matemático que vuelve al comienzo cuando transcurre un tiempo igual al periodo (t=T). Se representa mediante una circunferencia y un radio (aguja) que gira en sentido antihorario, a velocidad angular constante
* **Fase**: Ángulo que forma la aguja del oscilador con el eje x. Se denota por la letra φ. Nos indica la posición del oscilador en un instante de tiempo dado
* **Fase inicial**: Fase del oscilador en el instante inicial (t=0). Para el caso de una señal digital con ciclo de trabajo del 50%, las fases iniciales son 0 y 180 grados, que se corresponden con los valores iniciales 0 y 1 respectivamente

# Enlaces

* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

