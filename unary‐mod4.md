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
* [Visualización en los LEDs](#visualizaci%C3%B3n-en-los-leds)  
* [Recursos](#recursos)  
* [Conceptos nuevos](#conceptos-nuevos)  
* [Enlaces](#enlaces)  
* [Autor](#autor)  
* [Licencia](#licencia) 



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

Al ser un contador módulo 4, el periodo es 4. El ciclo de trabajo de las diferentes señales es de 3/4, 2/4 y 1/4. Que se corresponde con los porcentajes 75%, 50% y 25%

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod4/ciclo-trabajo-01.svg)  

# Visualización en los LEDs

🚧 TODO 🚧

Cuando se prueba el circuito, y dado que las señales `b1` y `b0` son "muy rápidas", nuestro ojo lo que ve es que los dos LEDs están encendidos. PERO, la señal `b1` transmite más energía al LED que la `b0` dado que su ciclo de trabajo es mayor (66.6% frente al 33.3%)

Debido a esto ambas señales no se ven iguales en los leds, sino que `b1` luce con un poco más de intensidad. Esta diferencia depende del LED utilizado. En los leds de la placa AP-LED8-THT, esta diferencia se aprecia muy poco porque se han usado leds de alta intensidad, que son muy eficientes, y con muy poca energía lucen mucho. Por ello no se aprecia bien la diferencia

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/resultado.svg)  

Sin embargo, si se usan otros LEDs sí se aprecia mejor. Por ejemplo, si usamos los LEDs integrados en la placa Alhambra-II, por ejemplo LED0 y LED1, se aprecia un poco más esta diferencia de intensidad (aunque en la foto no se aprecia demasiado)

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/unary-mod3/resultado-2.svg)  

# Recursos

| Recurso  | Cantidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  4       |  7680  | Celdas lógicas |
|  IO      |  3       |  256   | Bloques de E/S |

# Conceptos nuevos

* **Señal de Feedback** (Realimentación): Es una señal generada en la ruta de datos que se vuelve a inyectar en el propio circuito, bien directamente o bien modificándola. Permite usar señales del circuito para controlar su comportamiento
* **Este es el primer circuito en usar una señal de feedback**
* **Repeticiones**: Cuando el circuito vuelve a su estado inicial y comienza a funcionar como si acabase de arrancar
* **Este es el primer circuito que realiza repeticiones automáticamente**. Estas repeticiones se realizan gracias a la señal de Feedback
* **Señal periódica**: Es aquella que tiene un patrón que se repite transcurrido un tiempo fijo denominado **periodo** (que lo medimos en ciclos)
* **Este es el primer circuito en generar una señal periódica**. Es debido a que su estado se repite
* Este circuito resuelve el problema de la **cuenta única**. Ahora la cuenta de 0 a 2 (en unario) se repite todo el rato
* **Periodo**: Son los ciclos que tarda una señal en repetirse
* **Ciclo de trabajo**: Es la división entre el número de ciclos que la señal está a `1` (en un periodo) dividido entre el periodo. Nos da información sobre la cantidad de energía que tiene la señal periódica (en cada periodo)
* **Contador módulo N**: Es un contador que tiene N estados que se repiten. Cuando la cuenta alcanza su valor máximo, vuelve de nuevo al estado inicial

# Importancia del circuito

Este circuito ha resuelto el **problema de la cuenta única**, lo que nos permite generar un contador **que NO se detiene nunca**, y que repite su cuenta indefinidamente. Esta característica nos permite generar **señales periódicas**, que son la clave para la **temporización**

# Enlaces

* [iceGates](https://github.com/FPGAwars/iceGates/wiki): Colección de Icestudio con puertas lógicas
* [Colección iceFF](https://github.com/FPGAwars/iceFF/wiki): Colección para Icestudio. Biestables  
* [Cuaderno ténico CT18 de FPGAs Libres: Fundamentos. Sistema unario](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT18:-Fundamentos.-Sistema-Unario)  

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 



🚧 TODO 🚧
* Efecto visual en los LEDs!!






🚧 TODO 🚧




