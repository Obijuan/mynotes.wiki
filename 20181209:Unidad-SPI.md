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

# Log

## Miércoles, 29-Mayo-2019

Nuevo Roadmap:

Vamos a trabajar con la placa [CAP1188 de Adafruit](https://learn.adafruit.com/adafruit-cap1188-breakout/overview) que es un lector de 8 pulsadores capacitivos por SPI (también por I2C)

* [CAP1188 en Bricogeek](https://tienda.bricogeek.com/sensores-capacitivos/647-sensor-capacitivo-cap1188-i2c-spi.html)
* [Datasheet CAP1188](https://cdn-shop.adafruit.com/datasheets/CAP1188.pdf)
* [Adafruit cap1188 github repo](https://github.com/adafruit/Adafruit_CAP1188_Library)
* [Cableado SPI Arduino](https://www.arduino.cc/en/Reference/SPI)

- [X] Soldar los pines del CAP1188
- [X] Ponerlo en marcha con Arduino
- [X] Realizar mediciones por el SPI mientras funciona
- [X] Hacer un ejemplo hola mundo (Arduino) desde cero para controlar el protocolo
- [ ] Hacer el bloque receptor y comprobar si recibe bien los comandos
- [ ] Meter el bloque transmisor para enviar el estado de los pulsadores de la Alhambra
- [ ] Emular el protocolo completo, pero en la FPGA y con pulsadores externos/internos
- [ ] Lograr que funcione con la biblioteca de Adafruit
- [ ] Ejemplo. Con ese protocolo hacer ejemplo que reciba dato y saque por los LEDs
- [ ] Ejemplo. Que envíe de la alhambra al arduino
- [ ] Ejemplo final que emule el CAP1188

Ya está puesto en marcha con arduino, siguiendo las instrucciones de Adafruit. En la consola lo que aparece es:

```
CAP1188 test!
Product ID: 0x50
Manuf. ID: 0x5D
Revision: 0x83
CAP1188 found!
```
El product ID es super importante... es lo que me servirá en el futuro para hacer pruebas de comprobación de que el máster SPI en la FPGA está funcionando y que está legendo cosas coherentes (también cuando se pruebe con el I2C)

## Jueves 30-Mayo-2019

Ya tengo un programa hola mundo que lee del Product ID del CAP1188 desde Arduino:

```c++
#include <Wire.h>
#include <SPI.h>
#include <Adafruit_CAP1188.h>

// Reset Pin is used for I2C or SPI
#define CAP1188_RESET  9

// CS pin is used for software or hardware SPI
#define CAP1188_CS  10

// These are defined for software SPI, for hardware SPI, check your 
// board's SPI pins in the Arduino documentation
#define CAP1188_MOSI  11
#define CAP1188_MISO  12
#define CAP1188_CLK  13


// Or... Hardware SPI, CS pin & reset pin 
Adafruit_CAP1188 cap = Adafruit_CAP1188(CAP1188_CS, CAP1188_RESET);

uint8_t get_product_id() 
{
  //-- Read Product. id
  digitalWrite(CAP1188_CS, LOW);
  SPI.transfer(0x7D); //-- Set Address
  SPI.transfer(0xFD); //-- Product ID
  digitalWrite(CAP1188_CS, HIGH);
  digitalWrite(CAP1188_CS, LOW);
  SPI.transfer(0x7F); //-- READ
  uint8_t reply = SPI.transfer(0x00); //--- xx


  //-- Desactivar SS
  digitalWrite(CAP1188_CS, HIGH);
  return reply;
}


void setup() {
  Serial.begin(9600);
  Serial.println("CAP1188 test!");

  //-- Inicializar SPI
  SPI.begin();
  SPI.beginTransaction (SPISettings (2000000, MSBFIRST, SPI_MODE0));

  //-- Reset chip
  pinMode(CAP1188_RESET, OUTPUT);
  digitalWrite(CAP1188_RESET, LOW);
  delay(100);
  digitalWrite(CAP1188_RESET, HIGH);
  delay(100);
  digitalWrite(CAP1188_RESET, LOW);
  delay(100);

  uint8_t prodid = get_product_id();
  Serial.print("Product ID: 0x");
  Serial.println(prodid, HEX);
}

void loop() {
   uint8_t prodid = get_product_id();
  //Serial.print("Product ID: 0x");
  //Serial.println(prodid, HEX);
  delay(500);
}

```

He realizado las mediciones con el analizador lógico:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/cap1188-01.png)

Voy a seguir haciendo las pruebas aquí, pero los ejemplos los voy a colocar ya en la carpeta del Cuadernot técnico 5

## Sábado 15-Jun-2019

El esclavo ya está terminado y documentado en el CT5. Voy a empezar a hacer pruebas con el máster

Lo primero que necesitamos es generar una señal de reloj de 2Mhz, para las pruebas. Más adelante lo generalizaremos para hacerlo que sea paramétrico. La polaridad del reloj es en realidad una señal negada o no, según CPOL. Hay información muy buena en [este enlace](http://dlnware.com/theory/SPI-Transfer-Modes)

Para generar una señal de 2Mhz significa un periodo de 6 ticks (porque el reloj del sistema es de 12Mhz: 6 * 2 = 12). Lo que significa que la señal tiene que estar 3 ciclos a nivel bajo y 3 ciclos a nivel alto. Será lo primero que hagamos. Y lo medimos con el analizador

Este es el circuito:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/sclk-01.png)

Y al medirlo con el analizador comprobamos que efectivamente su frecuencia es de 2Mhz

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/sclk-02.png)

¡Ya tenemos reloj para hacer las pruebas del SPI!

He creado un primer componente Heart-2Mhz que está en Varios/SPI/SPI-máster de la colección Jedi. Cada vez que se le envía el tic de start, genera 8 pulsos de reloj (Tanco tics como pulsos cuadrados). Lo he medido con el analizador y funciona perfectamente. Tanto la frecuencia como las señales de busy y done. También pasa correctamente la prueba de la realimentación

Ya tengo hechos los dos bloues spi esclavos de test. Están en Varios/SPI/Spi-slave/spi-slave-test1 y spi-slave-test2. Ambos se han comprobado con arduino. Funcionan perfectamente

Ahora quitamos el arduino y ponemos una Alhambra-II para que haga de máster. Empezamos con las pruebas con el spi-slave-test1, para tener un en el que esté comprobado que el nivel físico funciona

Ya tengo un máster mínimo, que realiza transacciones con el spi esclavo. Las pruebas funciones, pero.... puntualmente he detectado error en la transmisión. En lo que le llega al esclavo a veces hay algo mal. La recepción parece ir muy bien. Tendré que observarlo con más detenimiento. De momento sigo avanzando

Tengo el componente serialize-2 que secuencializa dos valores de 8 bits que le llegan en paralelo. Primero saca uno y luego otro. Lo componemos con el spi-máster y tenemos un circuito que envía comandos con sintáxis: <cmd><val>

Comprobado y funciona! Le enviamos el comando SAP y una direccion. En el esclavo está grabado un circuito que saca la dirección por los leds, para comprobar que está funcionando...


## Lunes, 17-Jun-Jun-2019

Al juntar el máster FPGA con el esclavo FPGA (test1), he detectado que a veces se reciben cosas incorrectas en los LEDs. No tengo claro a qué es debido. Puede ser problema del máster, o tal vez del slave. El roadmap para arreglarlo es el siguiente:

- [ ]  Usar arduino como master. Meter slave-test1 en la FPGA esclava. Hacer un bucle principal que envie todo el rato el mismo valor. Comprobar si el efecto está o no. Probar con el ss siempre a 0
- [ ]  Medir con el analizador en el esclavo, pero los pines mosi y sclk una vez sincronizados
- [ ]  Conectar el master FPGA y repetir el experimentoo. El efecto en principio debería estar
- [ ] Medir con el analizdor en el esclavo, igual que antes
- [ ] Comprobar qué hay de diferente en las mediciones de un caso y otro
- [ ] Modificar el maestro para que el cronograma sea lo más parecido posible al anterior
- [ ] ¿¿Se ha solucioando??
 
Antes de afrontar ese roadmap (aquí no tengo el analizador), he estado haciendo pruebas de lectura del identificador de la flash... ¡Ya lo tengo! :-)

Hay que usar el programa serial-spi-test-flash-memory-01.ice. Desde un terminal que permita enviar en hex, como el script comunicator, se envía primero el comando **0xab** para despertar a la flash. Luego se envía el **0x9f** 0x00 0x00 0x00 0x00 para leer 4 bytes del ID. En el terminal lo vemos correctamente!!!! :-)

## Jueves, 20-Junio-2019

- [x] Realizar una medicion del spi maestro actual. Compararlo con los cronogramas de [SPI transfer modes](http://dlnware.com/theory/SPI-Transfer-Modes)
- [x] Probar el nuevo corazón de 2Mhz, que saca los tics de subida y bajada
- [x] Medirlo con el analizador, para verifcar que todas las señales están bien, y dejarlo documentado
- [x] Modicar el spi máster para que los datos del MOSI se desplacen en el flanco de bajada

## Viernes, 21-Junio-2019

Vamos a realizar mediciones del spi máster. Aunque este spi máster funciona bien con la memoria flash y el display 7seg spi, no va bien con el esclavo en la fpga y es proque estoy violando alguna especificacion. Hay que encontrarlo

En la FPGA esclava cargamos el circuito **spi-slave-test-1.ice** y en la otra el **serial-spi-test1.ice**. Conectamos el analizador

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/master-test-01.png)

Seegún las especificaciones, en el modo 0, los datos deben ser estables cuando el reloj está a 1 y pueden cambiar cuando está a 0. Esto vemos que no se cumple. La señal MOSI cambia cuando sclk es 1. Y en el esclavo también ocurre, aunque por muy poco. El esclavo de momento no lo tocamos, pero el maestro claramente hay que cambiarlo

Para cambiarlo lo primero que necesitamos es el nuevo circuito de reloj, que genere tics tanto en los flancos de subido como en los de bajada, y medirlo

Este es el circuito para probar. Al apretar el pulsador se emiten los 8 pulsos de la señal de reloj

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/master-test-02.png)

Y esta es la medición, donde se comprueba que funciona perfectamente:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/master-test-03.png)

Se ven los 8 pulsos del reloj, los tics correspondientes a los flancos de subida y bajada, la señal de done y la de busy. La frecuencia es exactamente de 2Mhz:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/master-test-04.png)

Ya he modificado el spi-master con el nuevo reloj, y sacando los datos en el flanco de baja. ¡¡Ahora se comunica perfecto con el spi-esclavo en la FPGA!!!!

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-SPI/master-test-05.png)

Tengo que probar que sigue funcionando bien con la flash y el display de 7 segmentos. En el cronograma se ve que el esclavo viola especificaciones. Eso lo solucionaré, pero de momento voy a por el maestro

Comprobado que con el display de 7 segmentos va bien: OK!  
Comprobado que la memoria flash se lee correctamente!

El spi modo 0 lo damos por controlado! (el nivel físico!). Queda por aprender a manejar el modo 1, que es igual pero las capturas se hacen en el flanco de bajada. Lo que lo hace un poco más complicado es que en el flanco de subida es cuando se envía la información. En el primer flanco de todos debe estar disponible el dato (cargado en el registro), pero en los siguientes se debe desplazar....

Se me acaba de ocurrir una forma sencilla de solucionarlo... El modo 1 es importante porque lo usa la cámara SPI. Así que vamos intentar poner en marcha primero la cámara, o por lo menos ser capaces de leer algo de ella, y luego lo implementamos en la FPGA

### Cámara SPI

Esta es la cámara que he comprado: [Arducam 2MP](https://www.robotshop.com/es/es/modulo-protector-mini-camara-arducam-con-2-mp-para-arduino.html)

* Sensor de imagen de 2MP OV2640
* Todos los ejemplos están el [este repo en github](https://github.com/arducam)

Sin conectar la cámara, he configurado las bibliotecas de arducam. En el fichero memorysaver.h he descomentado estas líneas:

#define OV2640_MINI_2MP

#define OV2640_CAM

Todas las demás están comentadas. He cargado el ejemplo examples/arducam/mini/Arducam_mini_lowpoerMode

He configurado el scriptcomunicator a la velocidad custom de 921600 baudios. En la pestaña ascii aparece esto:

ACK CMD SPI interface Error! END

Ahora voy a conectar la cámara a ver si detecta algo. Yo de momento sólo estoy interesado en la comunicación spi de bajo nivel

He cableado la cámara, y ahora obtendo:

```
ACK CMD ArduCAM Start! END
ACK CMD SPI interface OK. END
ACK CMD Can't find OV2640 module! END
```
En cualquier caso, algo sí ha leido bien... me voy a centrar en eso...

Tiene un registro de test. El software escribe primero un valor en él: 0x55 y luego lo leer para ver si es lo mismo. Es una tecnica de comprobación del cableado interesante.

Ya tengo el software mínimo que hace transacciones en el SPI de la camara. Toca realizar mediciones

He hecho las mediciones y el spi está trabajando en el modo 0. La polaridad es la misma que en todos los ejemplos usados hasta ahora. En el código de arduino usan ese mismo modo también (no veo que cambien la fase en ningún momento...). Igual es algo que se puede configurar en la propia cámara...

La frecuencia de la señal de reloj es de 4Mhz. He cambiado a 2Mhz y también funciona claro. He probado desde arduino con el modo1, y ya no lee bien, por lo que es modo0. En el datasheet pone otra cosa, pero debe ser de otro modelo o vete tú a saber....

Todos los periféricos que tengo son modo0. Es el que voy a documentar de momento

Si es modo cero, ya podría probar este mismo registro de TEST con el master en la FPGA....

OK. Con el serial-spi-test4 consigo escribir un valor en el registro de test, y volver a leer desde la FPGA!!!!!!

El cuadérno técnico ya se puede empezar por tanto... sólo voy a usar el modo 0 y una velocidad de 2MHZ. En futuros cuadernos técnicos haremos cosas diferentes (los otros modos), pero de momento solo usaremos el modo 0

Lo siguiente que voy a hacer es arreglar el spi esclavo para que funcione bien, cumpliendo especificaciones

## Sábado, 22-Junio-2019

El esclavo está hecho para trabajar a 2 Mhz. Eso significa que hay 3 pulsos de reloj del sistema hasta que llega el siguiente flanco. Para lograr que se envíen los datos en flanco de bajada, hay que tomar como referencia el flanco de subida y dejar pasar 3 ciclos. 2 de esos ciclos son de sincronizacion

Ya está modificado y ahora ya sí cumple especificaciones. El único inconveniente es que está diseñado para 2Mhz. Por eso he esta versión del esclavo se llama spi-slave-mode0-2mhz

Probado con los ejemplos 1-4 del spi de la colección Jedi. Usando arduino de Maestro: OK!



# Créditos

* Dibujo SVG de la cadena, Por [www.freepik.com](https://www.freepik.com/). Icon licensed by [Creative Commonts BY 3.0](http://creativecommons.org/licenses/by/3.0/) 
* Memoria flash. Basado en el trabajo de Juanma Rico (https://groups.google.com/forum/#!topic/fpga-wars-explorando-el-lado-libre/El39dfgeR08)


