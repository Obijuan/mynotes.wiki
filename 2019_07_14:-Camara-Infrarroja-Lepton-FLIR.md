## Log

### 2019-Jul-14

Ya tengo una cámara SPI infrarroja de Flir: Lepton Breakout v1.4

La he conseguido en Digikey: [Lepton 3, Digikey](https://www.digikey.es/en/product-highlight/f/flir/lepton-3-high-resolution-lwir-camera-module?utm_adgroup=General&mkwid=s00WeMxc9&pcrid=268479553808&pkw=&pmt=b&pdv=m&productid=&slid=&gclid=EAIaIQobChMIuvKzrP-k4wIVAkTTCh0u6gEQEAAYAiAAEgKDDfD_BwE)

Recopilación de información:

* [Lepton 3.5. Flir](https://groupgets.com/manufacturers/flir/products/lepton-3-5)
* [Datasheet](https://groupgets-files.s3.amazonaws.com/lepton/3.5/Lepton%20Engineering%20Datasheet%20Rev200.pdf)

El vídeo se obtiene a través del protocolo VoSPI (Voice over SPI). Hay más información sobre VoSPI, para las cámaras de flis, en [este PDF](https://ctl-commerce.com/client_info/CTLCOMMERCE/infoimage/FLIR/80x60%20Lepton%20VoSPI%20Developer%20Guide.pdf)

* La cámara es un esclavo SPI
* Se utiliza el modo 3: CPOL=1, CPHA=1. Por tanto el maestro **captura** lo que llega por miso en el **flanco de subida**, y en el de bajada se deben realizar los desplazamientos para dejar el dato listo para el esclavo
* En el caso de la cámara de Flir, el MOSI NO se usa. El maestro NO envía nada al esclavo, sólo recibe de él
* Los paquetes VoSPI son de 164 Bytes
* Las transferencia siempre debe ser de 164 bytes!
* El CS se usa para separar las lecturas de los paquetes. Hay un tiempo mínimo que debe estar a nivel bajo
* Si la recepción del paquete se deja a la mitad, al menos hay que desactivarlo durante 1 segundo para que el esclavo se recupere

ROADMAP:

- [ ] Leer la cámara desde un Arduino
- [ ] Monitorizar las señales con el saleae, para entender bien el modo 3
- [ ] Implementar un elemento generador de 8 pulsos pero con la polaridad cambiada
- [ ] Modificar el master para que funcione con la nueva polaridad

Creo que tiene mucho sentido hacer un spi especializado en la cámara, aunque estaría bien dejar bloque actual con soporte para el modo 3 también

### 2019-Jul-15

La cámara tiene paquetes con CRC... así que vamos a empezar por aprender cómo calcular el CRC por hardware. Voy a empezar practicando con un CRC-8 

Mirando en https://en.wikipedia.org/wiki/Cyclic_redundancy_check veo que el polinomio para CRC-8 (DVB-S2) es:

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/7c1c3912f0ad9cbfb4d13c9ada78ed6dab733c06)

Mejor voy a empezar por el ejemplo de CRC-16 del libro de Comunicaciones Serie (Joe Campbell). Pag. 100.
El divisor es 0x11021. El mensaje a enviar es: 0xC366F955.  El CRC-16 que sale es de 0xB632. El circuito de ejemplo que lo implementa es el 03-CRC-16-test-1. ¡¡Funciona!!

### Martes, 2019-Jul-16

Si hacemos la purga del registro CRC (ejecutando un ciclo más de 16 pasos Añadiendo 0s), el CRC obtenido es 0xA2BA

Siii! Bien!!! Ya tengo un ejemplo de referencia que funciona tanto en la recepción como en la transmisión.  Para calcular el CRC hay que hacer lo siguiente:

* Mensaje:  0xC366, 0xF955 (Por orden de envío: primero 0xC366)
* A este mensaje hay que añadirle 0x0000 al final para calcular el CRC
* Cálculo del CRC: 0xC366, 0xF955, 0x0000  --> Esto nos da 0xA2BA
* Mensaje que se envía:  0xC366, 0xF955, 0xA2BA

En el receptor, al aplicar el mismo circuito de generación de CRC anterior, tras recibir 0xA2BA se obtiene 0x0000!!!!! :-)

Voy a probar ahora el circuito que no necesita purgado. De esta forma el CRC se debería poder calcular sin necesidad de añadir 0x0000. Vamos a probarlo...

SIIIII!!!! Ahora mucho mejor!!!!! El circuito es el 05-CRC-16-test3.ice. En el display se van viendo los resultados intermedios. Inicialmente está a 0. Al apretar el pulsador se hace el primer desplazamiento de 16 bits y se obtiene: 0x4f67. Es el CRC del mensaje 0xC366. Ahora apretamos otra vez el pulsador. Obtenemos 0xA2BA, que es el CRC del mensaje 0xC366, 0xF955.  ¡¡Mola!!!! :-)

Vamos a simplificar el circuito, agrupando biestables en registros. Es el circuito: **06-CRC-16-test-4.ice**

El polinomio generador del **CRC-16-CCITT** es:

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/bd8dba2898cd0de4ef69e454d9c8f45efdfcedb2)

Se puede probar directamente con esta calculadora:

https://crccalc.com/

El Algoritmo es CRC-16-XMODEM. El valor introducido (HEX) es: C366F955. Hay que pulsar en Calc-CRC-16. Al hacerlo vemos en la línea de CRC-16/XMODEM el resultado de: **0xA2BA**, que es el resultado correcto!

TODO:
* Icono para el bloque CRC
* Separador de 16 a 4x4 bits
* Añadir entrada de reset al CRC-16-CCITT

TODO

https://hackaday.io/project/159615-lepton-35-thermal-imaging-camera/log/149225-vospi



