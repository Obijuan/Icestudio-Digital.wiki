# Circuito 048-unary-mod4
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Contador unario módulo 4](#ficha-contador-unario-m%C3%B3dulo-4)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Ruta de datos y control](#ruta-de-datos-y-control)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  
* [Medición con el analizador lógico](#medici%C3%B3n-con-el-analizador-l%C3%B3gico)   
* [Ciclo de trabajo](#ciclo-de-trabajo)  


# Ficha: Contador unario módulo 4

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/unary-mod4.svg)  

# Descargas

* **Circuito Icestudio**: [unary-mod4.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/unary-mod4.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/unary-mod4.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/unary-mod4.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/unary-mod4.png?raw=true))  

# Descripción

Este circuito es la extensión del contador [unary-mod3](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3) a 3 marcas, que cuenta repetidamente desde 0 a 3 en unario. Como es un contador módulo 4, sólo se necesitan 3 biestables (uno para cada marca)

# Ruta de datos y control

Es similar a la del circuito [unary-mod3](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3), pero con un bit adicional

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/ruta-datos-control.svg)  

# Evolución del estado

La cuenta empieza en el Ciclo 0, y se repite **periódicamente** cada 4 ciclos de reloj: `000`, `100`, `110` y `111`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/estado-1.svg)  

# Diagrama de estado

El diagrama de estados es cíclico, porque es un contador módulo 4. Al llegar a la cuenta máxima se retorna al estado inicial (en el siguiente ciclo de reloj)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/diagrama-estados.svg)  

# Cronograma

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/cronograma.svg)  

Se observa cómo las 3 señales que salen del estado son **periódicas**

# Medición con el analizador lógico
 
![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/meassure-01.png)  

# Ciclo de trabajo

🚧 TODO 🚧




