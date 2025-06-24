# Circuito 001-ax-bit1  
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/Ini) | Navegar por los circuitos  | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/002%E2%80%90ax%E2%80%90bit0)  |
|----|----|----|

# Contenido

* [Ficha: Elemento primitivo: Bit-1](#ficha-elemento-primitivo-bit-1)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito LEDON-INF](#circuito-ledon-inf)  
* [Cronograma](#cronograma)  
* [Recursos](#recursos)  
* [Resumen de conceptos](#resumen-de-conceptos)  
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Elemento primitivo: Bit-1

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ax-bit1/ax-bit-1.svg)  

# Descargas

* **Circuito Icestudio**: [ax-bit1.ice](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/ax-bit1/ax-bit1.ice)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/Fichas/ax-bit1/ax-bit-1.svg)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ax-bit1/ax-bit-1.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ax-bit1/ax-bit-1.png?raw=true))  

# Descripción

El circuito **ax-bit1** es nuestro **primer circuito**, cuya misión es sacar un valor constante `1` por el **pin de salida** `D0` de la tarjeta Alhambra-II. Este circuito es el **hola mundo** de la electrónica, y como tal se usa para **comprobar** que nuestro **entorno de desarrollo** lo tenemos operativo: somos capaces de **sintetizar** el circuito y cargarlo en la **FPGA**

El resultado es que se **enciende un LED**, de manera indefinida, hasta que se quite la alimentación del circuito

En vez de usar los **LEDs nativos** de la [placa Alhambra-II](https://github.com/FPGAwars/Alhambra-II-FPGA), se utiliza la placa periférica [AP-LED8](https://github.com/FPGAwars/AP-LED8-THT) que conecta 8 LEDs en los pines de salida desde el **D0** hasta el **D7**, siendo el D0 el de menor peso (LED situado más a la derecha). Se usa esta placa para ver los resultados con mayor claridad, ya que los leds son más grandes y están en posición horizontal. Pero este mismo ejemplo se puede utilizar con los LEDs nativos sin más que cambiar el pin D0 por LED0  

# Circuito: LEDON-INF

El circuito **LEDON-INF** es una **abstracción** que representa un circuito digital que **enciende un LED** indefinidamente. Esto es, el LED estará encendido mientras el circuito esté **alimentado**. En cuanto se quita la alimentación el LED se apaga

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/ax-bit1/ledon-inf.svg)  

El circuito **Fichas/ax-bit1** presentado en esta lámina es **la primera implementación** de **LEDON-INF**. Veremos en láminas sucesivas que se puede implementar de otras formas, pero todas ellas son **equivalentes**

# Cronograma

Para representar la **evolución de las salidas** del circuito con **el tiempo** utilizamos una representación gráfica que llamamos [cronograma](https://es.wikipedia.org/wiki/Diagrama_de_tiempos). En este primer cicuito de ejemplo vemos que el pin de salida **D0** permanece al valor constante 1 durante todo el tiempo (hasta el infinito). Por eso la señal D0 es **plana**. NO HAY VARIACIONES

# Recursos

| Recurso  | Candidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  1       |  256   | Bloques de E/S |

La tarjeta Alhambra-II viene con la FPGA **ICE40HX8K** de Lattice que tiene un total de **7680 céldas lógicas** (LC), **256 bloques de E/S** (IO) y **32 bloques de RAM**. El circuito **ax-bit1**, que es el hola mundo, sólo consume **una celda lógica**. Y como sólo tiene **1 pin de salida** solo se gasta **un bloque de entrada salida**

# Resumen de conceptos

Este es el primer circuito. Se introducen los siguientes **conceptos**, que serán utilizados en los circuitos sucesivos

* **Bit constante a 1**. En un **elemento primitivo**. Está localizado en la colección [iceK](https://github.com/FPGAwars/iceK/wiki), por eso lo denotamos como **icek.bit1**. El bit `1` es la base de la **lógica positiva**. En esta lógica se considera que `1` es igual a **encendido**, **on**, **activado**...
* **Cable**: Es otro **elemento primitivo**. Se empleado para conectar el bloque Bit-1 y el **pin de salida**
* **Cronograma**: Representación gráfica de las salidas del circuito con el tiempo del sistema (ciclos)
* **Texto en bloque de salida**: El bloque **Pin de salida** tiene un desplegable para seleccionar el pin de salida mediante su nombre. Además, se le puede asociar un **Texto** que sirva como documentación para indicar qué es lo que está conectado en ese pin. En este circuito el nombre es **LED** por que en el pin **D0** se ha conectado un LED de la tarjeta **AP-LED8**
* **Sintetizar**: Es el proceso mediante el cual el circuito gráfico dibujado en Icestudio se transforma en un **circuito real** que se puede cargar en la FPGA. Lo que se genera en la síntesis es el **bitstream**. Es un fichero que contiene los bits necesarios para interconectar todos los elementos de la FPGA y que se forme el circuito
* **Cargar**: Es el proceso mediante el cual se envía nuestro diseño (bitstream) a la FPGA, y al cabo de unos segundos aparece el circuito. El proceso completo de Síntesis+Carga se realiza en **Icestudio** directamente al apretar el botón de **Upload**
* **Tarjeta Alhambra II**: Es la tarjeta con FPGA que se ha utilizado para sintentizar y validar este circuito. Por supuesto, este circuito se puede sintetizar en cualquier otra placa, sin más que cambiar el pin de salida
* **Tarjeta AP-LED8-THT**: Placa periférico con 8 LEDs para la Tarjeta Alhambra-II

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes. Incluye el elemento **bit-1** que es el elemento fundamental que se usa en este circuito
* [Placa Alhambra-II](https://github.com/FPGAwars/Alhambra-II-FPGA): Placa con FPGA Alhambra-II. Repositorio en Github  
* [Placa Alhambra-II](https://github.com/Obijuan/videoblog/wiki/Cap%C3%ADtulo-27:-FPGA:-La-placa-Alhambra-II). Puesta en marcha de la placa Alhambra-II
* [Placa AP-LED8-THT](https://github.com/FPGAwars/AP-LED8-THT): Github. Placa periférica con 8 LEDs, para la Alhambra-II
* [Cuaderno Técnico de FPGAs Libre Número 16: Conexión de LEDs en la Alhambra II. Placa AP‐LED8‐THT](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.16:-Conexi%C3%B3n-de-LEDs-en-la-Alhambra-II.-Placa-AP%E2%80%90LED8%E2%80%90THT)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

# TODO

🚧 TODO 🚧

* Notas históricas. ¿En qué taller o documentación se hizo este circuito por primera vez en Icestudio?
