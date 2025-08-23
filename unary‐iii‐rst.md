# Circuito 046-unary-iii-rst
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90rst) | Navegar por los circuitos |  [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90mod3) |
|----|----|---| 

# Contenido

* [Ficha: Contador unario de 3 marcas con Reset](#ficha-contador-unario-de-3-marcas-con-reset)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Ruta de datos y control](#ruta-de-datos-y-control)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Diagrama de estado](#diagrama-de-estado)  
* [Cronograma](#cronograma)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  


# Ficha: Contador unario de 3 marcas con reset

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/unary-iii-rst.svg)  

# Descargas

* **Circuito Icestudio**: [unary-iii-rst.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/unary-iii-rst.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/unary-iii-rst.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/unary-iii-rst.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/unary-iii-rst.png?raw=true))  

# Descripción

Este circuito es un contador unario de 3 marcas, similar a [unary-iii](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90iii), con entrada de **reset**. Es una extensión a **3 bits** del contador unario de 2 marcas: [unary-ii-rst](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90rst). Esto nos permite ver cómo generalizar para obtener un contador unario de n marcas con reset. Sólo hay que extender hacia la derecha el circuito, anadiendo un biestable y una puerta AND, que es el elemento de control que permite poner a 0 el biestable

# Ruta de datos y control

El esquema del circuito es similar al de [unary-ii-rst](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90rst) pero añadiendo un nuevo biestable y una nueva **AND** de control
    
![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/ruta-datos-control-1.svg)  

El circuito de control general la **microórden de reset** que llega como **ena** a las puertas AND, para permitir o no el paso de los bits desde el biestable anterior

# Evolución del estado

La evolución del estado es similar a la del circuito [unary-ii-rst](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90rst), pero con un biestable más, por lo que la cuenta que realiza es `000`, `100`, `110` y `111`. Al apretar el pulsador de reset se vuelve al estado `000`

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/estado-1.svg)  

# Diagrama de estado

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/diagrama-estados.svg)  

# Cronograma

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-iii-rst/cronograma.svg)  

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  5       |  7680  | Celdas lógicas |
|  IO      |  5       |  256   | Bloques de E/S |

# Conceptos nuevos

En este circuito NO hay conceptos nuevos. Es una aplicación de las mismas ideas del circuito [unary-ii-rst](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90rst) pero con un bit adicional

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


