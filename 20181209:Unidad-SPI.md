# Unidad de comunicaciones SPI

* **Objetivo**: Desarrollar una unidad de comunidaciones por el SPI (Maestro y esclavo)

## Roadmap:

- [ ] SPI esclavo, controlado por Arduino
- [ ] SPI Maestro, que se comunique con Arduino
- [ ] SPI Maestro, que se comunique bien con el esclavo en la FPGA
- [ ] Adaptar el maestro para trabajar con la flash de la Alhambra

## SPI esclavo

### Prueba 1: SPI-slave-01

* [Info sobre SPI en Arduino](https://www.arduino.cc/en/Reference/SPI)
* Arduino D11: Mosi (out)
* Arduino D13: SCK (out)
* Arduino D10: SS (out)

#### Conexionado

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/slave-01.png)

| Pin Arduino  |  Pin Alhambra | Descripción  |
|--------------|---------------|--------------|
|  D11 (MOSI)  |   D11         | Arduino->FPGA |
|  D13 (SCK)   |   D13         | Reloj. sck    |
|  D10 (SS)    |   D10         | Slave select (SS). Arduino ->FPGA |
|  GND         |   GND         | Masa         |

#### Circuito de pruebas

Este circuito **captura el dato** recibido por el **SPI** en un registro de datos, y lo saca por los 8 **LEDs** de la Icezum Alhambra

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/slave-1-02.png)

#### Software arduino

(TODO)

#### Mediciones

(pulseview)






