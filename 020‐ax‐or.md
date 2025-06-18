| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/019%E2%80%90andk) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Elemento primitivo OR](#ficha-elemento-primitivo-or)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n) 

# Ficha: Elemento primitivo OR

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/014-ax-and/ax-and.svg)  

# Descargas

* **Circuito Icestudio**: [ax-or.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/020-ax-or/ax-or.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/020-ax-or/ax-or.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/020-ax-or/ax-or.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/020-ax-or/ax-or.png))  

# Descripción

Se introduce el funcionamiento de la **puerta OR**. Es un **elemento primitivo** que permite **combinar** dos bits en uno. En este circuito se hace una **prueba MANUAL**. Las dos entradas de la puerta OR, denotadas como `a` y `b` se conectan a los **dos pulsadores** de la placa Alhambra-II. La salida de la AND, `x`, se conecta al **LED** del pin `D0`

El circuito, cuando NO está apretado ningún pulsador, mantiene el **LED apagado**. En el resto de casos, el **LED se enciende**. Es decir, si apretamos el pulsador `SW1`, o el `SW2` o ambos, el LED se enciende


# La puerta OR

La puerta AND es un **componente combinacional**. Es el primer componente que tiene 2 entradas y una salida. Ambas entradas se combinan para generar su salida. Como es combinacional, el resultado depende únicamente del valor de sus entradas

El **comportamiento** de la AND lo definimos indicando **todos sus casos posibles** de las entradas:

* and(0,0) = 0
* and(0,1) = 0
* and(1,0) = 0
* and(1,1) = 1

En el mundo de **la lógica matemática**, esta operación se representa mediante el **símbolo ∧**. Si `a` y `b` son las variables booleanas que denotan las entradas de la AND, su salida se representa mediante $a∧b$:

* 0 ∧ 0 = 0
* 0 ∧ 1 = 0
* 1 ∧ 0 = 0
* 1 ∧ 1 = 1

PERO en la **lógica Booleana** de los circuitos la notación que utilizamos es $a.b$, y denominamos a esta operación como **producto** (booleano)  

* 0.0 = 0
* 0.1 = 0
* 1.0 = 0
* 1.1 = 1

Si bien la **operación AND** se aplica a **variables booleanas**, la llamamos **producto** porque se comporta exactamente igual que el **producto de números enteros** (Pero ¡OJO!, NO ES UNA OPERACIÓN DE MULTIPLICACIÓN!). Como regla nemotécnica es muy útil, porque la operación producto estándar la conocemos muy bien. Podemos decir que "Algo por cero es cero". "Uno por uno es uno". Con esas dos frases tenemos definido totalmente el comportamiento de AND
🚧 TODO 🚧

