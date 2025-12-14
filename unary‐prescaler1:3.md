# Circuito 068-unary-prescaler1:3
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:2%E2%80%90ini) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Divisor del reloj del sistema entre 3](#ficha-divisor-del-reloj-del-sistema-entre-3)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Prescaler 1:3](#prescaler-13)  
* [Principio del prescaler 1:3](#principio-del-prescaler-13)  
* [Árbol de relojes](#%C3%A1rbol-de-relojes)  
* [Señal periódica](#se%C3%B1al-peri%C3%B3dica)  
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


🚧 TODO 🚧  

# Ficha: Divisor del reloj del sistema entre 3

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/unary-prescaler1_3.svg)  

# Descargas

* **Circuito Icestudio**: [prescaler1_3.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/unary-prescaler1_3.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/unary-prescaler1_3.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/unary-prescaler1_3.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/unary-prescaler1_3.png?raw=true))  

# Descripción

Este circuito genera una señal de salida cuya **frecuencia** es la **tercera parte** de la de entrada. Es decir, que **divide** la frecuencia del reloj del sistema entre 3: $F_{out}=\frac{F_{sys}}{3}$. Para el caso de la placa Alhambra-II, esta frecuencia es de **4MHz**

Para generar esta señal se utiliza un **contador unario módulo 3**. Por eso el circuito es similar a [unary-mod3](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3) tomando como salida el bit de la derecha

La cuenta que realiza el contador comienza con un **valor inicial**, que es `00` por defecto. Tiene esta pinta:

* Valor inicial `00`: 00-10-11-00-10-11...
* Valor inicial `10`: 10-11-00-10-11-00...
* Valor inicial `11`: 11-00-10-11-00-10...

Este valor inicial determina **la fase inicial**

# Prescaler 1:3

Definimos un **prescaler 1:3** como un circuito que genera a su salida una señal con frecuencia igual a la tercera parte de la del reloj del sistema. Los pulsos que genera esta señal son **tics**: tienen una anchura igual al periodo del reloj del sistema

# Principio del prescaler 1:3

* Para generar una señal de frecuencia **Fsys/3** hay que utilizar un **contador unario módulo 3**, y tomar como salida la del biestable de la derecha

# Árbol de relojes

Mediante el circuito **prescaler1:3** obtenemos la señal de frecuencia **Fsys/3**, que en el caso de la Alhambra-II es de **4Mhz**. Así es como queda el **árbol de relojes**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/arbol-relojes.svg)  

Según vayamos creando nuevos prescalers, este árbol irá creciendo, y cada vez podremos generar más señales de temporización


# Señal periódica

La señal generada tiene un periodo de 3 ciclos. Si partimos del oscilador genérico, lo dividimos en 3 sectores iguales, uno por ciclo. Con esto obtenemos las fases donde la señal cambia de ciclo: φ=0, φ=120 y φ=-120

Esta es la función digital:

$$
f(φ) = 
\begin{cases}
0 & \text{si } φ \in [0, 120] \\
0 & \text{si } φ \in [-120, 120] \\
1 & \text{si } a \in (-120, 0]
\end{cases}
$$

En esta figura se muestra la representación gráfica. El oscilador es continuo y va girando en sentido antihorario. Según entra en los diferentes sectores la función toma los valores digitales correspondientes `0` ó `1`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/oscilador-1.svg)  

# Fase inicial

El oscilador puede comenzar en los valores `00`, `10` y `11`, que se corresponden con las fases iniciales $φ_0=0$, $φ_0=120$ y $φ_0=-120$  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/oscilador-2.svg)  


# Evolución del estado

Esta es la evolución del estado del circuito, en función de la fase inicial del oscilador

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/estado-1.svg)  

# Diagrama de estado

El diagrama de estados es el mismo que [unary-mod3](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3). La diferencia está en el valor inicial, que determina el punto de arranque y por tanto el valor de la señal en el instante inicial

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/diagrama-estados.svg)  

# Cronograma

Estos son los cronogramas de las 3 señales que se se generan en función de la **fase inicial**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_3/cronograma.svg)  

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



🚧 TODO 🚧  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv3/meassure-01.png)  

