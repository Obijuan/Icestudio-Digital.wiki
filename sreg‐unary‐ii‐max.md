# Circuito 040-sreg-unary-ii-max
| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90max) | Navegar por los circuitos | [Next ➡️](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90bmax) |
|----|----|---| 

# Contenido

* [Ficha: Registro de desplazamiento de 2 bits](#ficha-registro-de-desplazamiento-de-2-bits)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de encapsulación](#principio-de-encapsulaci%C3%B3n)  
* [Componente 02-sys-SR-basic: Registro-de-desplazamiento-del-sistema-de-2-bits](#componente-02-sys-sr-basic-registro-de-desplazamiento-del-sistema-de-2-bits)  


🚧 TODO 🚧

# Ficha: Registro de desplazamiento de 2 bits

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/sreg-unary-ii-max.svg)  

# Descargas

* **Circuito Icestudio**: [sreg-unary-ii-max.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/sreg-unary-ii-max.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/sreg-unary-ii-max.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/sreg-unary-ii-max.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/sreg-unary-ii-max/sreg-unary-ii-max.png?raw=true))  

# Descripción

Se implementa el mismo circuito que [unary-ii-max](https://github.com/Obijuan/Icestudio-Digital/wiki/unary%E2%80%90ii%E2%80%90max): es un **contador unario de 2 marcas** que activa la **señal MAX** (y enciende el LED) cuándo se alcanza el valor máximo de la cuenta: 🟢🟢

En este circuito se aplica el **principio de encapsulación** para crear un **bloque nuevo** denominado **02-Sys-SR-basic**, que se encuentra en la colección [iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki). Se trata de un **registro de desplazamiento del sistema de 2 bits**, que se construye mediante la conexión serie de dos biestables del sistema. Por su **entrada serie** se introduce el valor constante `1` y por su **salida serie** se recibe ese mismo `1` dos ciclos después

Lo importante es que tenemos un **nuevo componente** que hace una función muy específica: retrasar su entrada 2 ciclos. Nos da igual cómo está implementado

Este principio es una de las grandes **herramientas intelectuales** que tenemos en la Ingeniería y las Ciencias: **la abstracción**

# Principio de encapsulación

Dado un circuito con una **funcionalidad específica**, creado a partir de **N elementos**, podemos construir un **bloque nuevo**, que contenga en su interior el circuito anterior. La funcionalidad de este nuevo bloque es la misma, pero su complejidad está "encapsulada". Esto nos permite usar el nuevo bloque para construir nuevos circuitos más complejos, sin necesidad de conocer los detalles internos. Hemos hecho **abstracción** de ellos y nos quedamos con lo esencial

Así, al usar el bloque **02-Sys-SR-basic** sabemos qué es lo que hace: Es un registro de desplazamiento de 2 bits hacia la derecha. Es decir, que es la conexión serie de 2 biestables del sistema. Podemos considerar este nuevo bloque como un componente primitivo, con el que poder construir otros circuitos. A partir de ahora, además de las puertas lógicas y el biestable DFF del sistema, contamos con **los registros de desplazamiento del sistema**

# Componente 02-Sys-SR-basic

El **componente 02-Sys-SR-basic** es el primero que hemos construido mediante **encapsulación** (abstracción). Se encuentra en la [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki), a partir de la versión 0.1.1. Por eso lo denominamos como **iceSRegs.02-Sys-SR-basic**

Se trata de un registro de desplazamiento del sistema de 2 bits

🚧 TODO 🚧

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/iceheart-sysdiv2-1.svg)  

En esta figura se muestra el significado de todos los iconos situados dentro del bloque sysdiv2

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/iceheart-sysdiv2-2.svg)  

* **Icono corazón**: El corazón ❤️ se usa para indicar un **bombeo de bits**. Es decir, que el componente es un generador que expulsa bits a un ritmo constante. En el caso de sysdiv2 el bombeo es: 0-1-0-1-0-1-0-..., generándose un bit en cada ciclo de reloj del sistema

* **Reloj del sistema**: El texto **sys** indica que este componente **es del sistema**. Es decir, que funciona a la velocidad del reloj del sistema. Esto significa que en cada ciclo hay un cambio de estado. Esto lo vemos en el bombeo de los bits: se genera un nuevo bit por ciclo

* **Salida de tics**: Significa que los instantes en los que la señal se pone a `1`, sólo duran 1 ciclo. Los instantes a `0` podrían durar más, aunque en este caso también duran 1 ciclo. El componente se puede ver como un **bombeo de tics**

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/iceheart-sysdiv2-3.svg)

* **Arranque de la señal**: La señal se genera desde el **ciclo 0**. Es decir, en cuanto se alimenta el circuito empiza a generarse esta señal. El valor inicial de arranque es el indicado por su **parámetro**, que por defecto es 0. En el momento de **Bit Bang** arranca la señal con el valor 0

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/iceheart-sysdiv2-4.svg)  

Si pensamos en el componente **sysdiv2** como un generador de `tics`, es el de mayor frecuencia: genera un tic cada dos ciclos

🚧 TODO 🚧
* Se considera básico porque no se tiene acceso a los biestables internos, sólo al de la derecha (su salida). Y tambpoco se pueden establecer sus valores iniciales: Se supone que valen 0

# Implementación de sysdiv2

🚧 TODO 🚧

El componente **sysdiv2** lo usamos como una **caja negra**. Sabemos lo que hace de puertas para fuera, pero puede tener diferentes implementaciones

Desde **Icestudio**, pinchando en el componente accedemos a su interior, y podemos ver la implementación, que en este caso es el circuito [sysdiv2-ini](https://github.com/Obijuan/Icestudio-Digital/wiki/sysdiv2%E2%80%90ini)  

Esta es su implementación:

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/Fichas/heart-sysdiv2/implementacion-1.png)  

Los pines del bloque se muestran en la izquierda y la derecha como etiquetas oscuras sin nombre (porque no se han asignado nombres a los pines). Estos pines se conectan a los componentes de la implementación mediante etiquetas (pero se podrían conectar directamente)

En la implementación en Icestudio, la señal de reloj es **un pin más**, y hay que conectarlo explícitamente a la entrada de reloj de los componentes usados en la implementación. En este caso sólo al biestable del sistema

🚧 TODO 🚧

*  [Colección iceSRegs](https://github.com/FPGAwars/iceSRegs/wiki)