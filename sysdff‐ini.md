# Circuito 031-sysdff-ini
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/sysclk%E2%80%90conn) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/1sysdff1) |
|----|----|---| 

# Contenido

* [Ficha: Principio del estado inicial](#ficha-principio-del-estado-inicial)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Circuito real](#circuito-real)  
* [Evolución del estado](#evoluci%C3%B3n-del-estado)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos) 
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia)  

# Ficha: Principio del estado inicial

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/sysdff-ini.svg)  

# Descargas

* **Circuito Icestudio**: [sysdff-ini.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/sysdff-ini.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/sysdff-ini.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/sysdff-ini.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/sysdff-ini.png?raw=true))  

# Descripción

Este circuito es equivalente a [ax-sysdff](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff), pero estableciendo el valor del **estado inicial**. Este valor, si no se especifica, es de `0`. De manera genérica está determinado por el parámetro **INI**

El **estado inicial** se define como el valor que tiene el Biestable en el **ciclo 0**

El valor del **estado inicial** tiene un fuerte impacto en el funcionamiento del circuito, comportándose de diferentes maneras

Cuando `INI` es `0`, lo que se genera es una función escalón. El circuito es equivalente a [ax-sysdff](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90sysdff). Sin embargo, cuando `INI` es `1`, la señal de salida del biestable es siempre `1`. Es decir, que es una señal constante `1`, que está así indefinidamente, y desde el ciclo 0. Es equivalente al circuito [ax-bit1](https://github.com/Obijuan/Icestudio-Digital/wiki/ax%E2%80%90bit1)  

Matemáticamente lo podemos describir así:

* **INI=0**: D0=step1() (Función escalón)
* **INI=1**: D0=1  (Bit 1 constante)
  
# Principio del estado inicial

Todo **biestable D** tiene un **estado inicial** que se puede configurar estableciendo su valor mediante su parámetro. Por defecto su valor es `0`. De esta forma, si no se añade ningún valor al parámetro, su estado inicial será `0`

# Circuito real

El valor del **estado inicial** tiene un fuerte impacto en el **circuito real** que se sintetiza. Cuando el valor del estado inicial (el del ciclo 0) es **diferente** al valor que llega por su entrada `d`, hay un **cambio de estado**. Debido a esto el **circuito real** es el mismo del diseño. El biestable D se comporta como un Biestable D, almacenando un bit

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/simplificacion-1.svg)  

Sin embargo, cuando el **estado inicial** es IGUAL al valor que lleva por su entrada, sucede que el biestable D **NUNCA CAMBIA DE ESTADO**, y se mantiene constante durante toda la vida del circuito. Aplicando el **principio de simplificación**, sabemos que cuando una señal se mantiene constante durante toda la vida del circuito, el sintentizador la sustituye por un **bit constante**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/simplificacion-2.svg)  

# Evolución del estado

En este circuito se sabe a priori cuál es el **estado inicial**(el valor en el ciclo 0), que está dado por el **parámetro INI**. También sabemos que el siguiente estado (en los ciclos >=1) será `1`. Por tanto, la **evolución del estado** (que coincide con la salida del circuito) se puede describir mediante esta función:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sysdff-ini/evolucion-estado.svg)  

# Recursos

Cuando **INI=0**:

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  2       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

Cuando **INI=1**:

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |

# Conceptos nuevos

* **Parámetro INI**: Valor del Biestable D del sistema en el ciclo 0
* **Principio del estado inicial**: Todo **biestable D** tiene un **estado inicial** que se puede configurar estableciendo su valor mediante su parámetro. Por defecto su valor es `0`. De esta forma, si no se añade ningún valor al parámetro, su estado inicial será `0`

# Enlaces

* [Colección iceK](https://github.com/FPGAwars/iceK/wiki): Colección para Icestudio. Constantes  
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 

