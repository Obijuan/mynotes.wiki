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






