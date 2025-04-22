🚧 TODO 🚧

- [ ] 004-input
  * Conexión directa de un pin de entrada con otro de salida
  * Es el primer circuito en leer información del exterior
  * Es el primer circuito NO determinista (Su salida no es conocida a priori. Depende de la entrada)
  * Implementación del circuito LEDBTN
  * El botón determina el estado del LED. Lógica positiva
- [ ] 005-label
- [ ] 006-paralell
- [ ] 007-Dup
- [ ] 008-Label2: Etiqueta con duplicación (2 puntos de salida)
  * Regla: Solo una etiqueta de entrada por cable. Pero todas las etiquetas de salida que se quieran (con mismo nombre)
- [ ] 009-ax-not: Puerta not con pin de entrada en boton. Salida LED. En comentarios hablar sobre casos particulares: 0->not, 1->not
- [ ] 010-not0: Un bit0 que atraviesa una Not. Usarlo para explicar LA SIMPLIFICACION!
- [ ] 011-ax-and: Usar dos pulsadores y un LED
- [ ] 012-enable: Principio de enable. Una entrada boton. La otra un bitk con parametro ENABLE
- [ ] 013-ax-or: Dos pulsadores y un LED
- [ ] 014-clk: Señal de reloj conectada a LED. Principio del reloj. Se introduce el concepto ciclos. ¿Introducimos las mediciones con osciloscopio?
- [ ] 015-ax-sysdff: Introducción del biestable del sistema. (MUY IMPORTANTE!). Cantidad de conceptos nuevos. El circuito que implementa es ESCALON0 (un escalon en ciclo 0). Primera señal variable. Concepto del tiempo. Dos instantes: ciclo 0 y ciclo 1. Funcionamiento sys-dff: captura muy rápido... todo el rato. Este circuito es también un contador unario, que solo cuenta hasta 1... igual se puede menciar despues...
- [ ] 016-tic0_not. Si añadimos not a ax-sysdff obtenemos un pulso unitario: tic, que comienza en ciclo 0. NO tengo claro si presentar ese circuito ahí o bien tirar hacia los contadores unarios...
- [ ] 017-tic0. Otra implementacion de tic0, pero el parámetro del biestable sys-DFF. Esta será la implementacion canónica
- [ ] 018-tic0_encaps. Principio de encapsulacion. Bloque tic-ini que genera un pulso inicial en el ciclo 0
- [ ] 019-delay. Principio de retardo. Implementación con tic-ini
- [ ] 020-delay_primitiv. Mimos circuito delay, pero implementado solo con elementos primitivos (des-encapsulacion)