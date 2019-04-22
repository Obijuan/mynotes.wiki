## Introducción

Los paneles con múltiples LEDs y las señales de vídeo se controlan a bajo nivel con el principio de sólo un led/pixel encendido cada vez. En vez de controlar todos los elementos en paralelo, que requerirían de muchos pines y cables, la idea es controlarlos en serie: un led cada vez, pero muy rápidamente.

Aprenderemos los fundamentos de esta ténica de multiplexado, que nos servirá más adelante para aprenter más sobre vídeo y VGA, y para manejar matrices de LEDs

En este tutorial empezaremos a manejar de forma práctica los fundamentos. Para ello utilizaremos una tira de 8 LEDs externa o bien los 8 leds incorporados en la placa Alhambra II (o icezum Alhambra)

## Log

### 2019-Abril-22

Principios de funcionamiento:

* Se procesa un LED cada vez. Cada led tiene un estado encendido u apagado según lo que se quiera representar. Este esta se va estableciendo en serie: se empieza por el led0, luego se pasa al led1, luego al 2... hasta llegar al y vuelta a empezar. De esta forma, siempre hay un LED seleccionado, al que se le aplica su estado. Esta selección va se va moviendo hacia los siguientes LEDs

* La frecuencia de parpadeo de cada led tiene que ser mayor de 30Hz. A partir de 30Hz nuestro ojo no aprecia este parpadeo. Los experimentos sobre esto ya se mostraron en el Cuaderno técnica 1, sobre PWM

Para cumplir con el principio 1, utilizaremos un decodificador de 3 a 8. A su salida sólo hay un led encendido. El circuito básico es el siguiente:  multiplexado-01.ice

