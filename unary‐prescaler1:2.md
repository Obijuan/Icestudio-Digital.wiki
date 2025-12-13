# Circuito 066-unary-prescaler2
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod2) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini) |
|----|----|---| 

# Contenido

* [Ficha: Divisor del reloj del sistema entre 2](#ficha-divisor-del-reloj-del-sistema-entre-2)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Ruta de datos y control](#ruta-de-datos-y-control)  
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

🚧 TODO 🚧

Este circuito genera una **señal periódica** cuya frecuencia es **la mitad** de la del reloj del sistema. En el caso de la placa Alhambra-II, que tiene una frecuencia de **12Mhz**, la señal de salida **OUT** generada es de **6Mhz**

Los circuitos que generan una señal periódica cuya frecuencia se obtiene **dividiendo** el reloj del sistema se denominan **divisores del sistema**. Así, este circuito es un **divisor del sistema entre 2**, o más comunmente llamado un **divisor entre 2**

Estos circuitos que generan una señal con una frecuencia obtenida diviendo la señal de reloj entre un número reciben el nombre técnico de **prescalers** (en inglés)

¿Cómo se realiza esta división? El circuito es en realidad un **contador unario de 1 marca** que cuenta 0 y 1, y vuelve a repetir. Es en realidad un **contador unario módulo 2**. Para verlo, partimos del circuito [unary-mod3](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3). Lo reducimos para que tenga sólo 1 marca en vez de 2, por lo que eliminamos el biestable de la izquierda, y también la puerta AND. 

Cuando el único biestable que queda toma el valor `1`, es decir, que ha llegado a su valor máximo, debido a la puerta **NOT**, en el ciclo siguiente tomará el valor `0` por lo que se resetea, y todo vuelve a comenzar

Aunque es un contador unario de 1 marca, también se puede ver como un **contador binario** de 1 bit. Son equivalentes en este caso

# Ruta de datos y control

🚧 TODO 🚧

Aunque es un circuito extremadamente simplificado, su estructura sigue el esquema de división entre **ruta de datos** y **circuito de control**. La ruta de datos está compuesta por **un único biestable** que almacena el estado del contador (`0` ó `1`). El circuito de control es una **única PUERTA NOT**, que toma la salida del biestable, la niega, y la realimenta de nuevo hacia el propio biestable

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2/ruta-datos-control.svg)  

Este esquema se utiliza muchísimo, y lo veremos en multitud de circuitos. Hay un biestable que almacena el **estado actual**, y a su salida se conecta un **circuito combinacional** que calcula el **estado siguiente**. Es el estado que tendrá el circuito en el siguiente ciclo. Pero se calcula en el ciclo actual. Al llegar el flanco de reloj, se actualiza el estado y se calcula el nuevo estado siguiente, que tendrá efecto en el siguiente ciclo de reloj 

En el circuito se puede ver que hay un **bucle espacial**. La propia señal de salida, que se pasa por una puerta NOT, se lleva de nuevo hacia "atrás". El bit de estado se queda "confinado", dando vueltas continuamente en este **bucle espacial**. Una vuelta por cada ciclo de reloj

# Evolución del estado

🚧 TODO 🚧

Este circuito sólo tiene un biestable de estado, que evolucionando cambiando a su valor complementario, en cada ciclo, comenzando por `0`: 0, 1, 0, 1, 0...

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2/estado-1.svg)  

# Diagrama de estado

En el diagrama de estado se ven los dos estados posibles del circuito: `0` y `1`. Se pasa de uno al siguiente en cada ciclo de reloj. Los estados se van alternando

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2/diagrama-estados.svg)  

# Cronograma

🚧 TODO 🚧

El periodo de la señal de salida es el **doble** del periodo del reloj. Es decir, que su frecuencia es la Mitad de la del reloj del sistema. Cada dos flancos de reloj se produce un periodo de la señal de salida

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2/cronograma.svg)  

# Medición con el analizador lógico
 
🚧 TODO 🚧

En las medidas reales comprobamos cómo la frecuencia de la señal OUT es de **6Mhz**, mientras que la del reloj del sistema es de **12Mhz**. Esto lo calcula el propio programa **pulseview**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2/meassure-01.png)  

# Ciclo de trabajo

🚧 TODO 🚧

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdiv2/ciclo-trabajo-01.svg)  

# Recursos

🚧 TODO 🚧

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  3       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Principio general de división

🚧 TODO 🚧

* Para generar una señal de frecuencia **Fsys/N** hay que utilizar un **contador unario módulo N**, y tomar como salida la del biestable de la derecha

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



