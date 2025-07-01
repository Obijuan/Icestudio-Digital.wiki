# Circuito 030-sysclk-conn  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Principio del reloj](#ficha-principio-del-reloj-%C3%BAnico)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n) 
* [Circuitos síncronos](#principio-del-reloj-%C3%BAnico)  
* [Conexión automática al reloj del sistema](#conexi%C3%B3n-autom%C3%A1tica-al-reloj-del-sistema)  
* [Cronograma](#cronograma)  
* [Circuito STEP1](#circuito-step1)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Principio del reloj único

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysclk-conn/sysclk-conn.svg)  

# Descargas

* **Circuito Icestudio**: [sysclk-conn.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysclk-conn/sysclk-conn.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysclk-conn/sysclk-conn.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysclk-conn/sysclk-conn.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysclk-conn/sysclk-conn.png?raw=true))  

# Descripción

Este circuito es equivalente a [ax-sysdff](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff): Un biestable D del sistema con su entrada conectada a `1`. Genera la señal **escalón 1** (STEP1)

PERO en este circuito la **entrada de reloj** del Biestable **se ha conectado automáticamente** al **reloj del sistema**, que llega por el pin CLK. Pero NO es necesario incluir este pin en el diseño

Esto hace que los **circuitos síncronos** se puedan dibujar de manera **más compacta**, ocupando un poco menos de espacio. Y hace innecesario incluir el pin de entrada CLK

# Principio del reloj único

El **principio del reloj único** es una de las reglas básicas del diseño síncrono. Esta regla nos dice que en los **circuitos síncronos** (que serán todos los que diseñemos), **todos los biestables deben estar gobernados por un único reloj**: el reloj del sistema. Para cumplir esta regla, en Icestudio TODOS los elementos secuenciales se conectan directamente al reloj del sistema. Así se evita que el usuario cometa errores, como conectar la entrada de reloj a otro elemento diferente al del reloj del sistema

Puedes encontrar más información sobre esto en este capítulo del tutorial Diseño Digital para FPGAs, con herramientas libres : [Reglas del diseño síncrono](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki/Cap%C3%ADtulo-22%3A-Reglas-de-dise%C3%B1o-s%C3%ADncrono)  

# Conexión automática al reloj del sistema

Por defecto, Icestudio **conecta automáticamente** la entrada de reloj de todos los biestables y resto de circuitos síncronos al reloj del sistema. Además de ser más cómodo, esta **conexión automática** también nos permite mejorar la legibilidad de los circuitos

Por tanto, ya no es necesario incluir el pin de entrada **CLK** en nuestros diseños. Sólo será necesario si explícitamente queremos referenciar la señal de reloj, o por ejemplo si queremos sacar el reloj por un pin de salida para medirlo con el Analizador lógico

# Reglas de la placa

En Icestudio se realiza esta **conexión automática** del reloj del sistema a las entradas de reloj de los circuitos síncronos. Esta conexión está controlada por la opción  **Edit/Prefereces/Advanced Features/Board Rules**, que por defecto está activada. Si se **desactiva**, al colocar el biestable **icek.sys-dff** la entarda clk se deja sin conectar. Por el contrario, sin está **activa**, al colocar el biestable sale con el recuadro amarillo indicando que se ha conectado automáticamente al reloj del sistema

En este pantallazo se muestra la opción de **Board Rules**, cuando está activada

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysclk-conn/reglas-placa-1.png)  

# Cronograma

El cronograma es el mismo que el del circuito [ax-sysdff](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff), ya que son equivalentes

# Circuito STEP1

Este circuito es otra implementación del circuito abstracto **STEP1**,  que genera por su salida la **funcion escalón1**, la cual se cambia de `0` a `1` en el ciclo 1

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ax-sysdff/step1.svg)  

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  2       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

* **Biestable D del sistema**. Es un elemento primitivo que **almacena 1 bit** de información
* **iceFF**: Nombre de la colección de Icestudio con Biestables
* **iceFF.sys-dff**. Nombre del biestable D del sistema en Icestudio
* **Circuito STEP1**: Circuito que genera la función escalón en el ciclo 1
* **Estado de un circuito**: Es la cantidad de bits almacenados
* **Evolución del estado**: Los diferentes valores que toman los bits almacenados a lo largo del tiempo
* **Diagrama de estado**: Representación gráfica de la evolución del estado
* **Tabla de transiciones**: Tabla que indica cuál es el siguiente estado en función de las entradas
* **Estado inicial**: Valor inicial de los biestables del circuito
* Este es el primer circuito que genera una **señal NO constante**
* Este es el primer circuito que tiene **estado**
* Este es el primer circuito que **almacena un bit**
* Es el primer circuito que realiza un **retraso** de 1 ciclo

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



-----

* [Tutorial: Diseño Digital para FPGAs, con herramientas libres](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki)  