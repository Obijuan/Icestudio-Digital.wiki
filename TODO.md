🚧 TODO 🚧

- [ ] 007-Dup
- [ ] 008-label-dup: Etiqueta + duplicación
- [ ] 009-3Labels: Etiqueta con 2 puntos de salidad
  * Regla: Solo una etiqueta de entrada por cable. Pero todas las etiquetas de salida que se quieran (con mismo nombre)
- [ ] 010-ax-not: Puerta not con pin de entrada en boton. Salida LED. En comentarios hablar sobre casos particulares: 0->not, 1->not
- [ ] 011-not0: Un bit0 que atraviesa una Not. Usarlo para explicar LA SIMPLIFICACION!
- [ ] 012-ax-and: Usar dos pulsadores y un LED
- [ ] 013-enable: Principio de enable. Una entrada boton. La otra un bitk con parametro ENABLE
- [ ] 014-ax-or: Dos pulsadores y un LED
- [ ] 015-clk: Señal de reloj conectada a LED. Principio del reloj. Se introduce el concepto ciclos. ¿Introducimos las mediciones con osciloscopio?
- [ ] 016-ax-sysdff: Introducción del biestable del sistema. (MUY IMPORTANTE!). Cantidad de conceptos nuevos. El circuito que implementa es ESCALON0 (un escalon en ciclo 0). Primera señal variable. Concepto del tiempo. Dos instantes: ciclo 0 y ciclo 1. Funcionamiento sys-dff: captura muy rápido... todo el rato. Este circuito es también un contador unario, que solo cuenta hasta 1... igual se puede menciar despues...
- [ ] 017-tic0_not. Si añadimos not a ax-sysdff obtenemos un pulso unitario: tic, que comienza en ciclo 0. NO tengo claro si presentar ese circuito ahí o bien tirar hacia los contadores unarios...
- [ ] 018-tic0. Otra implementacion de tic0, pero el parámetro del biestable sys-DFF. Esta será la implementacion canónica
- [ ] 019-tic0_encaps. Principio de encapsulacion. Bloque tic-ini que genera un pulso inicial en el ciclo 0
- [ ] 020-delay. Principio de retardo. Implementación con tic-ini
- [ ] 021-delay_primitiv. Mimos circuito delay, pero implementado solo con elementos primitivos (des-encapsulacion)