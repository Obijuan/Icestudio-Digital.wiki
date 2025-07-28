# Circuito 044-unary-ii-wait2-simp
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait2) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90rst) |  
|----|----|---| 

# Contenido

* [Ficha: Contador unario de 2 marcas con espera en 0 y I. Simplificación](#ficha-contador-unario-de-2-marcas-con-espera-en-0-y-i-simplificaci%C3%B3n)  
* [Circuito real](#circuito-real)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Contador unario de 2 marcas con espera en 0 y I. Simplificación

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2-simp/unary-ii-wait2-simp.svg)  

* **Circuito Icestudio**: Caso de estudio: [unary-ii-wait2-simp.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2-simp/unary-ii-wait2-simp.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2-simp/unary-ii-wait2-simp.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2-simp/unary-ii-wait2-simp.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2-simp/unary-ii-wait2-simp.png?raw=true))  

# Descripción

Este circuito es **equivalente a** [unary-ii-wait2](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait2). Se trata de un contador unario de 2 marcas, con cuenta manual. Para construir el circuito original se parte de [unary-ii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii), que es un contador unario de 2 marcas. Empieza a contar desde el ciclo 0 y llega a II en el ciclo 2. A este circuito se le añaden 2 puertas AND de habilitación para introducir 2 estados de espera (wait) en los ciclos 0 y 1

A este circuito se le aplica el **principio de la and transparente**: [and1](https://github.com/Obijuan/Icestudio-Digital/wiki/and1) obteniendo la versión simplificada. Según este principio, si una puerta AND tiene una de sus entradas conectada a un bit constante (bit-1), el sintentizador la sustituye por un cable, por lo que **la AND desaparece**

Lo importante de esto es que NO ES UNA ELECCIÓN NUESTRA. Esta simplificación la hace el **sintetizador**. Por ello ambos circuitos son **exactamente iguales**, y **consumen los mismos recursos**. En la versión original se ven las 2 ANDs, para recalcar que hay 2 estados de espera. En su versión simplificada se elimina la de la izquierda, pero conservando exactamente la misma funcionalidad. Esta versión simplificada es quizás un poco menos intuitiva, y no se ve a simple vista que hay un estado de espera en el ciclo 0

En conclusión, este circuito simplificado tiene menos componentes, pero funciona igual. A partir de ahora utilizaremos siempre esta simplificación en los contadores unarios con estados de espera

# Circuito real

En esta imagen se muestra gráficamente la aplicación del **principio de la AND transparente** en el circuito original, y cuál es el circuito resultante

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-ii-wait2-simp/simplificacion.svg)  

# Diagrama de estado

Mismo que el circuito [unary-ii-wait2](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait2)

# Cronograma

Mismo que el circuito [unary-ii-wait2](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait2)

# Recursos

Mismos que el circuito [unary-ii-wait2](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90wait2)

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  5       |  256   | Bloques de E/S |

# Conceptos nuevos

* No hay conceptos nuevos introducidos en este circuito. Es un ejemplo de aplicación del **Principio de la AND transparente**

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 




