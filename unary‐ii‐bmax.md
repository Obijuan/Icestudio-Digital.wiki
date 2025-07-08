# Circuito 039-unary-ii-bmax
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Señal bmax. Máximo NO alcanzado](#ficha-se%C3%B1al-bmax-m%C3%A1ximo-no-alcanzado)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [La señal bmax](#la-se%C3%B1al-bmax)  

# Ficha: Señal bmax. Máximo NO alcanzado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-bmax/unary-ii-bmax.svg)  

* **Circuito Icestudio**: [unary-ii-bmax.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-bmax/unary-ii-bmax.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-bmax/unary-ii-bmax.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-bmax/unary-ii-bmax.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-bmax/unary-ii-bmax.png?raw=true))  

# Descripción

El circuito es un **contador unario de 2 marcas** similar a [unary-ii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii), pero añadiendo una señal nueva: **bmax**. El significado del nombre es: **below max**. Esta señal es la **inversa** de **MAX**. Su comportamiento se describe así:

* **bmax=1**: El contador unario NO ha alcanzado el valor máximo, está por debajo
* **bmax=0**: El contador NO está por debajo del máximo, está en el máximo

La señal **bmax** la utilizaremos mucho en circuitos futuros. Es la señal que se usa para permitir que los bits `1` avancen al siguiente biestable D, mientras la cuenta no ha alcanzado su valor máximo. Cuando se llega al máximo hace que los biestables se reseteen

# La señal bmax

En esta gráfica se muestra la señal bmax. Como se trata de un contador unario de 2 marcas, la cuenta se realiza en los ciclos 0, 1 y 2. En el ciclo 2 es cuando se ha alcanzado el máximo (MAX se pone a '1'), mientras que en los ciclos 0 y 1 estamos por debajo, por lo que bmax está a `1`

(Dibujo)  

🚧 TODO 🚧

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-bmax/measure-1.png)  

