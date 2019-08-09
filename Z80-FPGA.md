# Z80 en verilog

* [Z80 en Verilog, en github](https://github.com/hoglet67/Ice40CPMZ80). Usado en la Blackice
* [IceZ0mbie](https://github.com/abnoname/iceZ0mb1e)


# DEZ80

Curso de programación de videojuegos con Z80, en un amstrad cpc

## DEZ80 Nivel 1
* [Video](https://www.youtube.com/playlist?list=PLmxqg54iaXrhybiaiiRlh2s6IqFp6s3vY): Teoría. Nivel 1
* Procesador: Z80
* Memoria en el CPC: 64Kb en total
* Bus de datos: 8 bits
* Bus de direcciones de 16 bits
* Registro: PC (16 bits)
* Registro: AF (A y flags)(16 bits)
* IR: 8 bits
* Registro BR: Buffer register
* Parece que tiene 48K ram y 16 ROM. El primer bloque (0 - 3fff) es ROM. La ram comienza en 4000. La memoria de video comienza a partir de la direccion (C000). Ultimo bloque de 16K
* Instrucción LD A, ## --> 3E ##  (Carga inmediato) (3Eh)
* Instrucción LD (%%##), A --> Almacenar A en la direccion de memoria indicada (32h)
* Instrucción JR ## --> Salto relativo (18h)
* ld hl, FF00
* ld (FF00), hl
* Ejemplo de programa: 3E 88 ---- 32 00 C0 --- 18 FE

* [Instrucciones Z80](http://www.clrhome.org/table/)

## DEZ80 1.P03. Ejemplo: Reto 1.1

* Un pixel rojo

```
3E 88 32 00 C0 18 FE
```

## DEZ80 1.P06. Reto: Utiliza los colores

* Un pixel rojo

```
3E 88 32 00 C0 18 FE
```

* Un pixel amarillo
```
3E 80 32 00 C0 18 FE
```

* Un pixel cyan

```
3E 08 32 00 C0 18 FE
```
* Un pixel azul fondo

```
3E 00 32 00 C0 18 FE
```