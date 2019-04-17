## Introducción

  Tengo esta [matriz de 8x8 leds](https://tienda.bricogeek.com/diodos-led/632-mini-matriz-de-led-8x8-i2c-rojo.html?search_query=leds&results=35), de bricogeek. Viene con un chip para controlarla a través del bus I2C... pero antes voy a aprender a hacer mi propio controlador de LEDs  

Sería genial hacer luego un controlador I2C, serie o SPI para la matriz

## Log

### 17-Abril-2019

Aquí está la [documentación en Adafruit](https://learn.adafruit.com/adafruit-led-backpack/1-2-8x8-matrix)

El LED es cuadrado, pero para entender el patillaje hay que poner los pines en vertical, igual que en los chipts ttl. La numeración es la misma. El pin 1 es el de la izquina superior izquierda. El que tiene en frente en la derecha es el último: 16

Empezamos con la primera prueba: Encender un LED. Conectamos el pin 1 a GND y el pin 5 a la D0: led-aislado-1.ice. OK! Se enciende! Es el LED de la esquina superior izquierda: fila 1, columna 1  

Conectamos un pulsador para controlarlo manualmente: led-aislado-2.ice

Ahora conectamos el LED a dos pines de la alhambra. El pin D0 es para la fila 1 y el pin D4 para la fila 1: led-aislado-3.ice. Por la fila-1 sacamos un 0. Y por la columna 1 un 1

Hacemos lo mismo, pero colocando un 0 en la fila 1 y un pulsador en la columna 1: led-aislado-4.ice. Al apretar se enciende

Vamos a por 2 LEDs, situados en la misma fila: led2-fila1-1.ice. Siempre hay un 1 led encendido. Con un demux conectado al pulsador decidimos si el que se enciende es el de la col1 ó col2

pfff qué barbaridad. Ya está funcionado la matrix de 8x8. He hecho los mismos ejemplos que en el cuaderno técnico de la VGA... es tremendamente parecido! 






