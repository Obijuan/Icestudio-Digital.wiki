# Circuito 066-unary-prescaler2
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod2) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini) |
|----|----|---| 

# Contenido

* [Ficha: Divisor del reloj del sistema entre 2](#ficha-divisor-del-reloj-del-sistema-entre-2)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Prescaler 1:2](#prescaler-12)  
* [Principio del prescaler 1:2](#principio-del-prescaler-12)  
* [Árbol de relojes](#%C3%A1rbol-de-relojes)  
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


# Ficha: Divisor del reloj del sistema entre 2

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/unary-prescaler1_2.svg)  

# Descargas

* **Circuito Icestudio**: [unary-prescaler1_2.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/unary-prescaler1_2.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/unary-prescaler1_2.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/unary-prescaler1_2.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/unary-prescaler1_2.png?raw=true))  

# Descripción

Este circuito genera una **señal periódica** cuya frecuencia es **la mitad** de la del reloj del sistema. En el caso de la placa Alhambra-II, que tiene una frecuencia de **12Mhz**, la señal de salida **OUT** generada es de **6Mhz**

Los circuitos que generan una señal periódica cuya frecuencia se obtiene **dividiendo** el reloj del sistema entre un número n se denominan **prescalers** (en ingles). Así, un prescaler 1:2, obtiene una señal de frecuencia $F_{sys}/n$, donde $F_{sys}$ es la frecuencia del reloj del sistema

¿Cómo se realiza esta división? Utilizando un **contador unario módulo 2**. De hecho, este circuito es exactamente el mismo que [unary-mod2](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod2). Pero ahora no nos estamos centrando en la cuenta que realiza, sino en las características de la señal que genera a su salida

# Prescaler 1:2

Definimos un **prescaler 1:2** como un circuito que genera a su salida una señal con la mitad de frecuencia que la del reloj del sistema. Los pulsos que genera esta señal son **tics**: tienen una anchura igual al periodo del reloj del sistema

# Principio del prescaler 1:2

* Para generar una señal de frecuencia **Fsys/2** hay que utilizar un **contador unario módulo 2**, y tomar como salida la del biestable de la derecha

# Árbol de relojes

El reloj que gobierna TODOS nuestros elementos dentro de la FPGA es el **reloj del sistema** que denotamos como **sysclk**. Mediante los **prescalers** generamos señales de temporización de menor frecuencia, para utilizarlas en diferentes partes del circuito

Mediante el circuito **prescaler1:2** obtenemos la señal de frecuencia **Fsys/2**, que en el caso de la Alhambra-II es de 6Mhz

El **árbol de relojes** es un diagrama donde se muestran todas las señales de temporización y cómo se han obtenido a partir del reloj del sistema

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/arbol-relojes.svg)  

# Evolución del estado

El estado es el mismo que el circuito [unary-mod2](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod2)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/estado-1.svg)  

# Diagrama de estado

Es el mismo que el del circuito [unary-mod2](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod2)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/diagrama-estados.svg)  

# Cronograma

Es el mismo que el del circuito [unary-mod2](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod2)

El periodo de la señal de salida es el **doble** del periodo del reloj. Es decir, que su frecuencia es la Mitad de la del reloj del sistema. Cada dos flancos de reloj se produce un periodo de la señal de salida

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/cronograma.svg)  

# Medición con el analizador lógico

En las medidas reales comprobamos cómo la frecuencia de la señal OUT es de **6Mhz**, mientras que la del reloj del sistema es de **12Mhz**. Esto lo calcula el propio programa **pulseview**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/meassure-01.png)  

# Ciclo de trabajo

La señal de salida tienen un ciclo de trabajo del 50%. La señal está a `0` durante 1 ciclo, y a `1`curante otro ciclo. El pulso generado es un `tic`. Así, esta señal **genera 1 tic por cada 2 ciclos de reloj**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-prescaler1_2/ciclo-trabajo-01.svg)  

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  3       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

🚧 TODO 🚧

* **Divisor de frecuencia del sistema**: Circuito que genera a su salida una señal periódica cuya frecuencia es la del sistema dividida entre un número entero N
* **Divisor del sistema entre dos**: Circuito que genera una señal de frecuencia Fsys/2 (la mitad de la frecuencia del sistema). En el caso de la placa Alhambra-II esta señal es de **6Mhz**
* **Principio general de división**: Nos indica cómo obtener una señal de frecuencia **Fsys/N**: Basta con añadir un contador unario módulo N

# Enlaces

🚧 TODO 🚧

* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



