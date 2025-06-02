| [⬅️ Prev](https://github.com/Obijuan/Icestudio-Digital/wiki/005%E2%80%90label) | Navegar por los circuitos | 🔵  |
|----|----|---| 

# Contenido

* [Ficha: Paralelismo](#ficha-paralelismo)  
* [Descargas](#descargas)  
* [Descripción](#descripci%C3%B3n)  
* [Principio de superposición o paralelismo](#principio-de-superposici%C3%B3n-o-paralelismo)  

# Ficha: Paralelismo

![](https://github.com/Obijuan/Icestudio-Digital/blob/main/006-paralell/paralell.svg)  

# Descargas

* **Circuito Icestudio**: [label.ice](https://github.com/Obijuan/Icestudio-Digital/blob/main/006-paralell/paralell.ice?raw=true)  
* **Ficha circuito**: ([SVG](https://github.com/Obijuan/Icestudio-Digital/blob/main/006-paralell/paralell.svg?raw=true)) ([PDF](https://github.com/Obijuan/Icestudio-Digital/blob/main/005-label/label.pdf?raw=true)) ([PNG](https://github.com/Obijuan/Icestudio-Digital/blob/main/006-paralell/paralell.png?raw=true))  

# Descripción

Este circuito mantiene encendidos **dos LEDs** indefinidamente, mientras el circuito esté alimentado. Es el primer circuito que incluye **2 pines de salida**

Se utiliza el **principio de superposición** o **paralelismo** para construir este circuito. Este principio nos permite crear un **circuito nuevo** a partir de **dos circuitos independientes** que funcionan por separado. Basta con meter ambos circuitos independientes en la misma **FPGA**. El nuevo circuito será válido siempre y cuando **los pines sean diferentes**

El circuito **paralell** se construye mediante **dos circuitos** [ax-bit1](https://github.com/Obijuan/Icestudio-Digital/wiki/001%E2%80%90ax%E2%80%90bit1) puestos en paralelo, con los pines de salida diferentes. Como sabemos que cada circuito [ax-bit1](https://github.com/Obijuan/Icestudio-Digital/wiki/001%E2%80%90ax%E2%80%90bit1) funciona de manera aislada, el principio de superposición nos garantiza que seguirán funcionando al meterlos en la misma FPGA

# Principio de superposición (o paralelismo)

* 🚧 TODO 🚧: ¿Demostración?  
  1. ax-bit es un circuito válido
  2. ax-bit es un circuito válido
  3. Pines diferentes
  4. Conclusión: El circuito ax-bit1 // ax-bit es válido (Donde // significa que están los dos circuitos en paralelo)  

# Cronograma



# Recursos

| Recurso  | Candidad | Máximo | Descripcioin |
|----------|----------|--------|--------------|
|  LC      |  1       |  7680  | Celdas lógicas |
|  IO      |  2       |  256   | Bloques de E/S |



# Conceptos nuevos

Conceptos nuevos que no estaban en los circuitos anteriores:


# Enlaces

* Ninguno a destacar

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en) 


