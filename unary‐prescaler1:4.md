# Circuito 069-unary-prescaler1:4
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90prescaler1:3) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido
* [Ficha: Divisor del reloj del sistema entre 4](#ficha-divisor-del-reloj-del-sistema-entre-4)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Prescaler 1:4](#prescaler-14)  
* [Principio del prescaler 1:4](#principio-del-prescaler-14)  
* [Árbol de relojes](#%C3%A1rbol-de-relojes)  
* [Señal periódica](#se%C3%B1al-peri%C3%B3dica)  
* [Fase inicial](#fase-inicial)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  

🚧 TODO 🚧

# Ficha: Divisor del reloj del sistema entre 4

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.svg)  

# Descargas

* **Circuito Icestudio**: [prescaler1_3.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/unary-prescaler1_4.png?raw=true))  

# Descripción

Este circuito genera una señal de salida cuya **frecuencia** es la **cuarta parte** de la de entrada. Es decir, que **divide** la frecuencia del reloj del sistema entre 4: $F_{out}=\frac{F_{sys}}{4}$. Para el caso de la placa Alhambra-II, esta frecuencia es de **3MHz**

Para generar esta señal se utiliza un **contador unario módulo 4**. Por eso el circuito es similar a [unary-mod4](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod4) tomando como salida el bit de la derecha

La cuenta que realiza el contador comienza con un **valor inicial**, que es `000` por defecto. Tiene esta pinta:

* Valor inicial `000`: 000-100-110-111-000-...
* Valor inicial `100`: 100-110-111-000-100...
* Valor inicial `110`: 110-111-000-100-110...
* Valor inicial `111`: 111-000-100-110-111...

Este valor inicial determina **la fase inicial**

# Prescaler 1:4

Definimos un **prescaler 1:4** como un circuito que genera a su salida una señal con frecuencia igual a la cuarta parte de la del reloj del sistema. Los pulsos que genera esta señal son **tics**: tienen una anchura igual al periodo del reloj del sistema

# Principio del prescaler 1:4

* Para generar una señal de frecuencia **Fsys/4** hay que utilizar un **contador unario módulo 4**, y tomar como salida la del biestable de la derecha

# Árbol de relojes

Mediante el circuito **prescaler1:4** obtenemos la señal de frecuencia **Fsys/4**, que en el caso de la Alhambra-II es de **3Mhz**. Así es como queda el **árbol de relojes**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/arbol-relojes.svg)  

# Señal periódica

La señal generada tiene un periodo de **4 ciclos**. Si partimos del oscilador genérico, lo dividimos en 4 sectores iguales, uno por ciclo. Con esto obtenemos las fases donde la señal cambia de ciclo: φ=0, φ=90, φ=180 y φ=-90

Esta es la función digital:

$$
f(φ) = 
\begin{cases}
0 & \text{si } φ \in [0, 90] \\
0 & \text{si } φ \in [90, 180] \\
0 & \text{si } φ \in (-180, -90] \\
1 & \text{si } φ \in (-90, 0)
\end{cases}
$$

En esta figura se muestra la representación gráfica. El oscilador es continuo y va girando en sentido antihorario. Según entra en los diferentes sectores la función toma los valores digitales correspondientes `0` ó `1`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/oscilador-1.svg)  

# Fase inicial

El oscilador puede comenzar en los valores `000`, `100`, `110` y `111`, que se corresponden con las fases iniciales $φ_0=0$, $φ_0=90$, $φ_0=180$  y $φ_0=-90$  

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/oscilador-2.svg)  

# Evolución del estado

Esta es la evolución del estado del circuito, en función de la fase inicial del oscilador

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/estado-1.svg)  

# Diagrama de estado

El diagrama de estados es el mismo que [unary-mod3](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3). La diferencia está en el valor inicial, que determina el punto de arranque y por tanto el valor de la señal en el instante inicial

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/diagrama-estados.svg)  

# Cronograma

Estos son los cronogramas de las 4 señales que se se generan en función de la **fase inicial**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_4/cronograma.svg)  

🚧 TODO 🚧

