# Micron Serial NOR Flash Memory (N25Q032A)

* [Datasheet](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-Flash-memory-SPI/datasheet/n25q_32mb_3v_65nm.pdf)

* SS es activa a nivel bajo
* Transmite primero el bit MSB

* Soporta los modos 00 y 11 (polaridad de reloj 0 ó 1. Siempre se captura en flanco de subida)

* ¿En qué modo está configurado por defecto? ¿Cómo se cambia?

* Comando Read ID: 9Fh (pag 35 datasheet)
  * Primero se pone SS a 0
  * El primer byte devuelto es 20h
  * Cronograma en pág. 36 y 62





