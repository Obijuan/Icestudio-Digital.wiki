# Ficha

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/001-ax-bit1/ax-bit-1.svg)  

# Descargas

* **Circuito Icestudio**: [ax-bit1.ice](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/001-ax-bit1/ax-bit1.ice)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/raw/refs/heads/main/001-ax-bit1/ax-bit-1.svg)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/001-ax-bit1/ax-bit-1.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/001-ax-bit1/ax-bit-1.png?raw=true))  

# Descripción

El circuito **ax-bit1** es nuestro **primer circuito**, cuya misión es sacar un valor constante `1` por el **pin de salida** `D0` de la tarjeta Alhambra-II. Este circuito es el **hola mundo** de la electrónica, y como tal se usa para **comprobar** que nuestro **entorno de desarrollo** lo tenemos operativo: somos capaces de **sintetizar** el circuito y cargarlo en la **FPGA**

El resultado es que se **enciende un LED**, de manera indefinida, hasta que se quite la alimentación del circuito

En vez de usar los **LEDs nativos** de la [placa Alhambra-II](https://github.com/FPGAwars/Alhambra-II-FPGA), se utiliza la placa periférica [AP-LED8](https://github.com/FPGAwars/AP-LED8-THT) que conecta 8 LEDs en los pines de salida desde el **D0** hasta el **D7**, siendo el D0 el de menor peso (LED situado más a la derecha). Se usa esta placa para ver los resultados con mayor claridad, ya que los leds son más grandes y están en posición horizontal. Pero este mismo ejemplo se puede utilizar con los LEDs nativos sin más que cambiar el pin D0 por LED0  

🚧 TODO 🚧  

# Conceptos introducidos en este circuito:

🚧 TODO 🚧  

* **Elementos primitivos**:
  * **Bit constante a 1**. Este componente se encuentra en la colección [iceK](https://github.com/FPGAwars/iceK/wiki), por eso lo denotamos como **icek.bit1**
  * **Cable**
* **Pin de salida**
* **Tarjeta Alhambra-II**
* **Tarjeta AP-LED8**
* Encendido de un LED

# Enlaces

* [Icestudio](https://github.com/FPGAwars/icestudio/wiki): Herramienta de diseño digital para FPGAs
* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes
* [Alhambra-II](https://github.com/Obijuan/videoblog/wiki/Cap%C3%ADtulo-27:-FPGA:-La-placa-Alhambra-II). Puesta en marcha
* [Alhambra-II](https://github.com/FPGAwars/Alhambra-II-FPGA): Repositorio en Github  
* [Placa AP-LED8-THT](https://github.com/FPGAwars/AP-LED8-THT): Github. Placa periférica con 8 LEDs, para la Alhambra-II
* [Cuaderno Técnico de FPGAs Libre Número 16: Conexión de LEDs en la Alhambra II. Placa AP‐LED8‐THT](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.16:-Conexi%C3%B3n-de-LEDs-en-la-Alhambra-II.-Placa-AP%E2%80%90LED8%E2%80%90THT)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

