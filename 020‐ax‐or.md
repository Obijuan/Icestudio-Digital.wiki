| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/019%E2%80%90andk) | Navegar por los circuitos | 🔵 |
|----|----|---| 

# Contenido

* [Ficha: Elemento primitivo OR](#ficha-elemento-primitivo-or)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [La puerta OR](#la-puerta-or)  
* [Puerta OR en Icestudio](#puerta-or-en-icestudio)  
* [Circuito LEDOR2BTN](#circuito-ledor2btn)  

# Ficha: Elemento primitivo OR

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/014-ax-and/ax-and.svg)  

# Descargas

* **Circuito Icestudio**: [ax-or.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/020-ax-or/ax-or.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/020-ax-or/ax-or.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/020-ax-or/ax-or.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/020-ax-or/ax-or.png))  

# Descripción

Se introduce el funcionamiento de la **puerta OR**. Es un **elemento primitivo** que permite **combinar** dos bits en uno. En este circuito se hace una **prueba MANUAL**. Las dos entradas de la puerta OR, denotadas como `a` y `b` se conectan a los **dos pulsadores** de la placa Alhambra-II. La salida de la AND, `x`, se conecta al **LED** del pin `D0`

El circuito, cuando NO está apretado ningún pulsador, mantiene el **LED apagado**. En el resto de casos, el **LED se enciende**. Es decir, si apretamos el pulsador `SW1`, o el `SW2` o ambos, el LED se enciende


# La puerta OR

La puerta OR es un **componente combinacional**. Tiene 2 entradas y una salida. Ambas entradas se combinan para generar su salida. Como es combinacional, el resultado depende únicamente del valor de sus entradas

El **comportamiento** de la OR lo definimos indicando **todos sus casos posibles** de las entradas:

* or(0,0) = 0
* or(0,1) = 1
* or(1,0) = 1
* or(1,1) = 1

En el mundo de **la lógica matemática**, esta operación se representa mediante el **símbolo ⋁**. Si `a` y `b` son las variables booleanas que denotan las entradas de la OR, su salida se representa mediante $a⋁b$:

* 0 ⋁ 0 = 0
* 0 ⋁ 1 = 1
* 1 ⋁ 0 = 1
* 1 ⋁ 1 = 1

PERO en la **lógica Booleana** de los circuitos la notación que utilizamos es $a+b$, y denominamos a esta operación como **suma** (booleana)  

* 0+0 = 0
* 0+1 = 1
* 1+0 = 1
* 1+1 = 1

Si bien la **operación OR** se aplica a **variables booleanas**, la llamamos **suma** porque se comporta exactamente igual que la **suma de números enteros** (Pero ¡OJO!, NO ES UNA OPERACIÓN DE SUMA!). Como regla nemotécnica es muy útil, porque la operación suma estándar la conocemos muy bien. Podemos decir que "Uno más algo es uno". "Cero más cero es cero". Con esas dos frases tenemos definido totalmente el comportamiento de OR

# Puerta OR en Icestudio

En **Icestudio** la puerta OR se encuentra en la colección [iceGates](https://github.com/FPGAwars/iceGates/wiki). Como tiene 2 entradas, lo denotamos como `icegates.or2`

# Circuito LEDOR2BTN

El circuito abstracto **LEDOR2BTN** tiene dos entradas y una salida. Sus dos entradas están conectadas a pulsadores, y la salida a un LED. El comportamiento es el mismo descrito en esta ficha: Sólo se apaga el LED cuando ningún pulsador está apretado. En cuanto haya al menos uno apretado, permanece apagado

En esta figura se muestra gráficamente su funcionamiento:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/020-ax-or/ledor2btn.svg)  

El circuito **ax-or** es la **una implementación** de LEDOR2BTN

🚧 TODO 🚧

