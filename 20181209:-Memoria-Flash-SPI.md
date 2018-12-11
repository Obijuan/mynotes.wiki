# Micron Serial NOR Flash Memory (N25Q032A)

* [Datasheet I](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-Flash-memory-SPI/datasheet/n25q_32mb_3v_65nm.pdf) (Micron)
* [Datasheet II](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-Flash-memory-SPI/datasheet/S25FL064L_64-Mbit_8-Mbyte_3.0_V_FL-L_SPI_Flash_Memory.pdf) (Cypress). Este datasheet es mucho más claro. Los cronogramas son infinitamente mejores

* SS es activa a nivel bajo
* Transmite primero el bit MSB

* Soporta los modos 00 y 11 (polaridad de reloj 0 ó 1. Siempre se captura en flanco de subida)

* ¿En qué modo está configurado por defecto? ¿Cómo se cambia?

* Comando Read ID: 9Fh (pag 35 datasheet Micron)
  * Primero se pone SS a 0
  * El primer byte devuelto es 20h
  * Cronograma en pág. 36 y 62 (Micron)


## Datasheet Cypress

Este datasheet es infinitamente mejor  
El modo que voy a utilizar es el SDR (Single data Rate)... que es el SPI de toda la vida  

* Cronograma general: Página 16. La señal SS se tiene qe bajar antes de empezar occon los flancos del reloj...
* Más informacción: Página 19
* Comandos. Página 58
* Comando RDID: Read ID (JEDEC Manufacturer ID). Instrucción: 9F. Página 60
  * Cronograma: Página 64
* Joder... no saco nada en claro... Voy a intentar medir de algun diseño que ya esté funcionando...

HAY UN ERROR EN EL MISO Y MOSI DE ICESTUDIO EN LA ICEZUM ALHAMBRA!!!!!!!!!!

Subo un pull-request y vuelvo a realizar las pruebas en Icestudio, con la versión de development

FUNCIONA!!!!!!!!!!!!!!!!!!!!!!!  :-)

Ya he conseguido leer la identificación!!!!!! uuuuueeeeeeeeeeee

Lecture de Memoria: OK. Comando 03 seguido de una dirección de 3 bytes.

La memoria es de 4MB. El bitstream ocupa 32KB (Un poco menos, desde la dirección 0 hasta la 0x7DDB)

Comprobado que lo que se lee en la flash es lo mismo que hay en el fichero .bin

Ya tengo circuito que lee secuencialmente la memoria flash, con cada pulsación del botón y lo muestra en los LEDs y por el puerto serie.... ¡¡Mola!!! (spi-write-test-9)
