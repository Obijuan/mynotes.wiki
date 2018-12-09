# Unidad de comunicaciones SPI

* **Objetivo**: Desarrollar una unidad de comunidaciones por el SPI (Maestro y esclavo)

## Contenido

* [SPI esclavo](https://github.com/Obijuan/mynotes/wiki/20181209:Unidad-SPI#spi-esclavo)
  * [Prueba 1: spi-slave-01](#prueba-1-spi-slave-01)
  * [Bloque spi-slave](#bloque-spi-slave)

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

```c
// Biblioteca de manejo de SPI
#include <SPI.h>

// El pin 10 se usa para SS
const int slaveSelectPin = 10;

void setup() {   
  pinMode(slaveSelectPin, OUTPUT);
  digitalWrite(slaveSelectPin, HIGH); 

  //-- Inicializar SPI
  SPI.begin();
}

void loop() {

  for (;;) {
    //-- Activar SS
    digitalWrite(slaveSelectPin, LOW);

    //-- Transferir 2 bytes para probar
    //-- En la icezum alhambra solo se verán en los LEDs
    //-- el último
    SPI.transfer(0xf0);
    SPI.transfer(0x0F);

    //-- Desactivar SS
    digitalWrite(slaveSelectPin, HIGH);
    delay(500);  
  }
}

```

#### Mediciones

* Recepción de los dos bytes

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/slave-1-03.png)

* Detalles del envío del primer byte (frec. reloj)

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/slave-1-04.png)

#### Escenario

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/slave-1-05.png)

### Bloque SPI-slave

El **bloque receptor SPI** es el siguiente:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/slave-2-01.png)

Y este es el **ejemplo de uso**:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/slave-2-02.png)

# Créditos

* Dibujo SVG de la cadena, Por [www.freepik.com](https://www.freepik.com/). Icon licensed by [Creative Commonts BY 3.0](http://creativecommons.org/licenses/by/3.0/) 




