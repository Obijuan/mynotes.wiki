# Unidad de comunicaciones SPI

* **Objetivo**: Desarrollar una unidad de comunidaciones por el SPI (Maestro y esclavo)

## Roadmap:

- [ ] SPI esclavo, controlado por Arduino
- [ ] SPI Maestro, que se comunique con Arduino
- [ ] SPI Maestro, que se comunique bien con el esclavo en la FPGA
- [ ] Adaptar el maestro para trabajar con la flash de la Alhambra

## SPI esclavo


### Roadmap
- [x] Poner en marcha otra vez los [ejemplos de comunicación síncrona entre Arduino y FPGA](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-29:-Registros-y-comparadores#comunicando-la-fpga-con-un-arduino). Escritura en los LEDs: puerto de salida
- [ ] Adaptar [Estos ejemplos del tutorial](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-29:-Registros-y-comparadores#comunicando-la-fpga-con-un-arduino) para que funcionen mediante SPI en vez de Software. Puerto de salida por SPI

### Prueba 1: SPI-slave-01

* [Info sobre SPI en Arduino](https://www.arduino.cc/en/Reference/SPI)
* Arduino D11: Mosi (out)
* Arduino D13: SCK (out)
* Arduino D10: SS (out)

#### Conexionado

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/slave-01.png)

#### Circuito de pruebas

(circuito icestudio)

#### Software arduino

(TODO)

#### Mediciones

(pulseview)






