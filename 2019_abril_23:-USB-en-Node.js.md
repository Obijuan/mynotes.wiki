# Introducción

  Sería genial poder descargar un bitstream en la FPGA usando apliaciones en Node.js. Pero para ello hay que ver primero si es posible acceder al USB desde node, y probar las opcioens que haya

# Log

## 2019-Abril-23

Haciendo una búsqueda en google encuentro esto lo primero:

https://github.com/tessel/node-usb

Siguiendo las instrucciones, lo instalo con:

```
npm install usb
```

Ok. Ya tengo el ejemplo test1 que devuelve el identificador del USB conectado

Tengo que descubrir cómo leer la cadena de identificación del dispositivo

Listo! ya está! Mola!!!

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/research/test-1$ node test1.js 
Testing usb...
Waiting for attaching or dettaching...
Dispositivo conectado!
Bus 2 Device 33: ID 403:6010
Manufacturer: Mareldem
Product: Alhambra II v1.0 - P01-004
DESCONECTADO!
```

### FTDI

Para poder grabar el bitstream necesitamos acceder al FTDI FT2232C. He encontrado esto:

https://github.com/thomaschaaf/node-ftdi

Este paquete me da error al instalarlo con npm install ftdi. Viendo la documentación he visto que en realidad es para el driver privativo FTD2XX (https://elinux.org/Libftdi_vs_FTD2XX). La versión libre es el ftdi. He buscado más información y he encontrado esto:

https://github.com/pmgration/node-libftdi

También da un error al instalar...

Parece que es una versión muy antigua, que no vale para Node 10...

Tengo que seguir probando...

## 2019-Abril-24

La libftdi se instala así:  

```
npm install libftdi
```
El error que sale es:

```
../src/ftdi_context_wrapper.cc:40:46: error: no matching function for call to ‘v8::Function::NewInstance()’

```

Debe ser sencillo de arreglar. Seguramente será un tema de versiones, ya que este libftdi es de hace 4 años. Hay mucha documentación, que hay que procesar:

https://nodejs.org/api/addons.html

Parece que la función NewInstance está deprecated: https://github.com/phusion/node-sha3/issues/29
Tengo que ver las alternativas...

no veo otra que hacer un wrapper desde cero de la libftdi... pero primero tengo que aprender...

En esta página hay muchos ejemplos para aprender:

https://github.com/nodejs/node-addon-examples

bueno, parece que es un proceso largo y complejo. voy a hacer lo siguiente:

1. Poner en marcha iceprog nativo. Volver a compilar y ver que está todo ok
2. Reducir al mínimo para obtener un programa mínimo que acceda al FTDI para hacer algo simple
3. Aprender a hacer addons
4. Usarlo con el hola mundo mínimo

Otra opción para empezar es simplemente portando los ejemplos de la propioa libftdi: find_all y otros:

https://github.com/FPGAwars/libftdi-cross-builder/wiki

Tal vez eso tenga más sentido...

OK. Voy a empezar migrando el ejemplo simple.c. Además existe una versión en python que me permite entender mejor la api

https://github.com/lipro/libftdi/blob/master/python/examples/simple.py

Voy a usar la libftdi que está en este github:

https://github.com/lipro/libftdi

1. Compilar
2. Probar el ejemplo simple.c
3. Prabar el ejemplo simple.py
4. Estudiar los addons

He decidio otro enfoque. Ya tengo iceprog compilado, y he sacado una versión mínima que simplemente lee el identificador de la flash:

```
obijuan@Dagobah:~/develop/icestorm/iceprog$ ./icemin 
init..
cdone: high
reset..
cdone: low
flash ID: 0xEF 0x40 0x16 0x00
cdone: high
Bye.
```
La primera intrucción del ftdi que se ejecuta es:

```
ftdi_init(&mpsse_ftdic);
```

donde mpsse_ftdic es el contexto del ftdi (tipo struct ftdi_context). 

Por tanto, lo primero es leer este contexto!!!

He conseguido que compile!! Pero no funciona, porque tengo que prestar más atención a los detalles... pero algo es algo!!!

Para compilar he usado:

```
node-gyp build
```

Y luego desde no ejecuto:

```
var libftdi = require('./build/Release/libftdi')
```

Ahora desde node ejecuto:

> var ctx = libftdi.create_context();
node: symbol lookup error: /home/obijuan/develop/node-libftdi/build/Release/libftdi.node: undefined symbol: _ZN4demo18FtdiContextWrapper11NewInstanceERKN2v820FunctionCallbackInfoINS1_5ValueEEE

Y me sale ese mensaje de error, que tendré que mirar con más calma mañana

## 2019-Abril-25

Voy a focalizar ideas. Lo primero es conseguir crear el contexto, y que no salga este error. Lo voy a empezar a hacer desde un ejemplo hola mundo desde cero

Hay que poner en marcha esto:

```js

var libftdi = require('libftdi');
var ctx = libftdi.create_context();
```
Una vez que se tiene el contexto ya se puede llamar al resto de funciones. La siguiente será establecer el interfaz del FTDI a usar:  libftdi.set_interface(ctx, ifnum)

Desde el punto de vista de la libftdi, la operación de crear el contexto significa definir una estructura ftdi_context e invocar a la función ftdi_init(&mpsse_ftdic);

int ftdi_init(struct ftdi_context *ftdi);

La información de esta función se encuentra localmente aquí: file:///usr/share/doc/libftdi-dev/html/group__libftdi.html#ga21e2ed53cad4fa8242022afe1e12d2ee  Devuelve 0 si todo ha ido bien, y -1 si ha ocurrido algún problema

Empiezo creando la carpeta ftdimin-01 donde iré poniendo este primer hola mundo. De momento haremos que create_context() devuelva una cadena, para comprobar que todo está ok.

Bueno, mejor añadiremos la función hello para devolver la cadena. Vamos, el hola mundo de la documentación, para entender todo bien

Este es el fichero ftdimin01.cc

```cc
#include <node.h>

namespace demo {

using v8::FunctionCallbackInfo;
using v8::Isolate;
using v8::Local;
using v8::NewStringType;
using v8::Object;
using v8::String;
using v8::Value;

void Method(const FunctionCallbackInfo<Value>& args) {
  Isolate* isolate = args.GetIsolate();

  //-- Establecer el valor de retorno: Cadena "Hola!"
  args.GetReturnValue().Set(String::NewFromUtf8(
      isolate, "Hola!", NewStringType::kNormal).ToLocalChecked());
}

//-- Funcion de inicializacion
void Initialize(Local<Object> exports) {
  NODE_SET_METHOD(exports, "hello", Method);
}

//-- NODE_GYP_MODULE_NAME es el nombre del modulo
//-- Es el nombre del fichero .node
//-- node-gyp de encarga de ello
NODE_MODULE(NODE_GYP_MODULE_NAME, Initialize)

}
```

y este el fichero de construcción: binding.gyp

```json
{
  "targets": [
    {
      "target_name": "ftdimin01",
      "sources": [ "ftdimin01.cc" ]
    }
  ]
}
```

Creamos el proyecto:

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/ftdimin-01$ node-gyp configure
```

y ahora compilamos:

```
$ node-gyp build
gyp info it worked if it ends with ok
gyp info using node-gyp@4.0.0
gyp info using node@10.15.3 | linux | x64
gyp info spawn make
gyp info spawn args [ 'BUILDTYPE=Release', '-C', 'build' ]
make: Entering directory '/home/obijuan/develop/mynotes/wiki/2018-04-23-USB-node/ftdimin-01/build'
  CXX(target) Release/obj.target/ftdimin01/ftdimin01.o
  SOLINK_MODULE(target) Release/obj.target/ftdimin01.node
  COPY Release/ftdimin01.node
make: Leaving directory '/home/obijuan/develop/mynotes/wiki/2018-04-23-USB-node/ftdimin-01/build'
gyp info ok 
```

Se ha generado el fichero ./build/Release/ftdimin01.node  
Es el "ejecutable" para importar desde node

El fichero de pruebas en node es:  ***ftdimin-01.js**

```js
var libftdi = require('./build/Release/ftdimin01')
var msg = libftdi.hello();

console.log("Llamando a libftdi.hello()");
console.log(msg)
```

Lo ejecutamos:

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/ftdimin-01$ node ftdimin-01.js 
Llamando a libftdi.hello()
Hola!

```

¡Nuestro primero hola mundo desde 0 funciona!!

### ftdimin-02

Vamos ahora a por el contexto!

vaya! lo tengo ya hecho... iba muy bien... compilando todo... pero ahora me da un segmentation fault... :-(  Eso es lo peor, porque no tengo información de nada...

```
$ node ftdimin-02.js 
Llamando a libftdi.hello()
Hola!
Creando contexto
Segmentation fault (core dumped)
```

He quitado las referencias a ftdi_init() y sigue petando. Son buenas noticias, porque no está relacionado con la libftdi, sino con algo que no estoy haciendo bien en el wrapper.... Por tanto... voy a poner en marcha primero el ejemplo hola mundo de creación de un objeto... y sobre ese añado la llamada a la libftdi

### ftdimin-03

Voy a hacer [este ejemplo de la documentación de node](https://nodejs.org/api/addons.html#addons_wrapping_c_objects). El problema puede ser por algo que haya puesto mal, o que esté utilizando algo que es para una versión diferente de node.... vete tu a saber... así que quiero empezar por un ejemplo de creación de objetos de confianza

¡Perfecto! El ejemplo funciona bien (como era de esperar)

Sobre este ejemplo que funciona, voy a ir añadiendo las llamadas a la libftdi para crear el contexto

### ftdimin-04

¡Listo! ya está y parece que funciona! No peta... En realidad todavía no se si está accediendo a la libftdi..

Este es el programa de pruebas:

```js
var libftdi = require('./build/Release/ftdimin04')
var msg = libftdi.hello();

console.log("Llamando a libftdi.hello()");
console.log(msg)

console.log("Creando contexto")
var ctx = libftdi.create_context();

console.log("Otras pruebas")

const obj = libftdi.FtdiContextWrapper(10);
console.log(obj.plusOne());
// Prints: 11
console.log(obj.plusOne());
// Prints: 12
console.log(obj.plusOne());
// Prints: 13
```
Y esto es lo obtenido al ejecutarlo

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/ftdimin-04$ node test.js 
Llamando a libftdi.hello()
Hola!
Creando contexto
Otras pruebas
11
12
13
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/ftdimin-04$
```
El ejecutable está linkado con la libftdi y la libusb

```
$ ldd build/Release/ftdimin04.node 
	linux-vdso.so.1 (0x00007ffcac741000)
	libftdi.so.1 => /usr/lib/x86_64-linux-gnu/libftdi.so.1 (0x00007f4137a05000)
	libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007f413767c000)
	libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f413745d000)
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f413706c000)
	libusb-0.1.so.4 => /lib/x86_64-linux-gnu/libusb-0.1.so.4 (0x00007f4136e63000)
	libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f4136ac5000)
	/lib64/ld-linux-x86-64.so.2 (0x00007f4137e12000)
	libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007f41368ad000)
``` 

¡Listos para llamar a la siguiente función del ftdi!!!

### ftdimin-05

Vamos con la prueba de fuego! La implementación de ftdi_usb_open_desc() y ftdi_get_error_string()

¡¡¡SIIIIIIIIIIII!! :-)  ¡¡¡Funciona!!!!

El programa de prueba es el anterior pero ampliado:

```js
var libftdi = require('./build/Release/ftdimin05')
var msg = libftdi.hello();

console.log("Llamando a libftdi.hello()");
console.log(msg)

console.log("Otras pruebas")

const obj = libftdi.FtdiContextWrapper(10);
console.log(obj.plusOne());
// Prints: 11
console.log(obj.plusOne());
// Prints: 12
console.log(obj.plusOne());
// Prints: 13

var usbVendor = 0x0403;
var usbProduct = 0x6010;

console.log("Creando contexto")
var ctx = libftdi.create_context();

console.log("Abriendo dispositivo!")
libftdi.ftdi_usb_open_desc(ctx, usbVendor, usbProduct, null, null);
console.log(libftdi.ftdi_get_error_string(ctx));
```

Al ejecutarlo con la Alhambra II conectada obtenemos lo siguiente:

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/ftdmin-05$ node test.js 
Llamando a libftdi.hello()
Hola!
Otras pruebas
11
12
13
Creando contexto
Abriendo dispositivo!
all fine
```

Ese mensaje de "all fine" es la cadena que devuelve ftdi_get_error_string() cuando detecta la placa. Si ahora la desconectamos sale el mensaje: "device not found"

La función también devuelve un código de retorno, que se puede ver fácilmente desde la consola de node:

```
> libftdi.ftdi_usb_open_desc(ctx, usbVendor, usbProduct, null, null);
0
> libftdi.ftdi_usb_open_desc(ctx, usbVendor, usbProduct, null, null);
-3
> 
```

El código 0 indica que está conectada, mientras que el -3 significa que no se ha encontrado

### ftdimin-06

La siguiente función a implementar (siguiendo el orden de iceprog para poder leer el identificador de la flash), es la de establecimiento del interfaz:

int ftdi_set_interface(struct ftdi_context *ftdi, enum ftdi_interface interface);

Los valores usados para las interfaces son:

enum ftdi_interface
{
    INTERFACE_ANY = 0,
    INTERFACE_A   = 1,
    INTERFACE_B   = 2,
    INTERFACE_C   = 3,
    INTERFACE_D   = 4
};

El que hay que usar para la Alhambra es el INTERFACE_A

Los valores devueltos son:
```
Return values
    0	all fine
    -1	unknown interface
    -2	USB device unavailable 
```

Obtendo este error:

```
/ftdimin06.cc:77:56: error: invalid conversion from ‘int’ to ‘ftdi_interface’ [-fpermissive]
```

He asumido que el argumento era un valor entero, pero es de tipo ftdi_interface. Tengo que ver cómo solucionar esto...

Listo! sólo hay que hacer un cast:

```
ftdi_interface ifnum = static_cast<ftdi_interface>(ftdi_ifnum);
```
Funciona!. Ya tengo ftdi_set_interface funcionando

He ampliado con ftdi_usb_open(). Ya funciona

### ftdimin-07

Voy a hacer pruebas para comprobar si podemos leer algo del chip. Lo que se ha leido hasta ahora lo proporcionaba la bibliotca libftdi.

Una posibilidad es leer el tipo de chip ftdi, llamando a la función

```c
int ftdi_read_chipid (struct ftdi_context *ftdi, unsigned int *chipid) 
```

Lo he probado primero desde el programa icemin, y el resultado que obtendo al leer el identificador del chip es: 0xA5F0F7D1

¡Ya lo tengo! ¡Funciona!

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/ftdimin-07$ node test.js 
Creando contexto
Estableciendo interfaz A
Abriendo dispositivo!
all fine
Operation code: 0
Code: a5f0f7d1
```
El identificador del chip se lee así:

```js
code = libftdi.ftdi_read_chipid(ctx)
console.log("Code: " + code.toString(16))
```
El único problema es que lo devuelvo en el return. No sé cómo hacerlo de otra forma, de momento.
Es un hito muy importante porque significa que he hecho la primera lectura del chip real desde node!

Lo que sería genial es poder leer la memoria eeprom interna del FTDI!

He hecho una prueba desde icemin para leer el tamaño de la eeprom llamando a la función ftdi_read_eeprom_getsize(). El valor devuelto es 256! Eso cuadra!!!

```
obijuan@Dagobah:~/develop/icestorm/iceprog$ ./icemin 
init..
Chip ID! a5f0f7d1
Size: 256
cdone: high
reset..
cdone: low
flash ID: 0xEF 0x40 0x16 0x00
cdone: high
Bye.
```

Desde icemin consigo leer la eeprom. El resultado es este:

```
obijuan@Dagobah:~/develop/icestorm/iceprog$ ./icemin 
init..
Chip ID! a5f0f7d1
Size: 256
0x000: 01 08 03 04 10 60 00 07  80 fa 00 00 11 11 9a 12 .....`.. ........
0x010: ac 36 00 00 00 00 00 00  56 00 00 00 00 00 00 00 .6...... V.......
0x020: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 ........ ........
0x030: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 ........ ........
0x040: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 ........ ........
0x050: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 ........ ........
0x060: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 ........ ........
0x070: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 ........ ........
0x080: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 ........ ........
0x090: 00 00 00 00 00 00 00 00  00 00 12 03 4d 00 61 00 ........ ....M.a.
0x0a0: 72 00 65 00 6c 00 64 00  65 00 6d 00 36 03 41 00 r.e.l.d. e.m.6.A.
0x0b0: 6c 00 68 00 61 00 6d 00  62 00 72 00 61 00 20 00 l.h.a.m. b.r.a. .
0x0c0: 49 00 49 00 20 00 76 00  31 00 2e 00 30 00 20 00 I.I. .v. 1...0. .
0x0d0: 2d 00 20 00 50 00 30 00  31 00 2d 00 30 00 30 00 -. .P.0. 1.-.0.0.
0x0e0: 34 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 4....... ........
0x0f0: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 fc 28 ........ .......(
cdone: high
reset..
cdone: low
flash ID: 0xEF 0x40 0x16 0x00
cdone: high
Bye.

```

Ahora tengo que ver cómo hacerlo desde node...

Listo! Ya funciona! El buffer lo pasamos directamente todo a dígitos hexadecimales y lo imprimimos. El programa de test es:

```js
var libftdi = require('./build/Release/ftdimin07')

// FTDI USB identifiers
var usbVendor = 0x0403;
var usbProduct = 0x6010;

console.log("Creando contexto")
var ctx = libftdi.create_context();

console.log("Estableciendo interfaz A");
libftdi.ftdi_set_interface(ctx, 1);

console.log("Abriendo dispositivo!")
ret = libftdi.ftdi_usb_open(ctx, usbVendor, usbProduct);
console.log(libftdi.ftdi_get_error_string(ctx));
console.log("Operation code: " + ret)

code = libftdi.ftdi_read_chipid(ctx)
console.log("Code: " + code.toString(16))

// Buffer
var buf = new Buffer.alloc(256);

// Read eeprom
var size = libftdi.ftdi_read_eeprom_getsize(ctx, buf)
console.log(libftdi.ftdi_get_error_string(ctx));
console.log('Byte count: ' + size);
console.log(buf.length)
console.log(buf.toString('hex'));
```

Y el resultado obtenido es:

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/ftdimin-07$ node test.js 
Creando contexto
Estableciendo interfaz A
Abriendo dispositivo!
all fine
Operation code: 0
Code: a5f0f7d1
all fine
Byte count: 256
256
010803041060000780fa000011119a12ac36000000000000560000000000000000000000000000000000
000000000000000000000000000000000000000000000000000000000000000000000000000000000000
000000000000000000000000000000000000000000000000000000000000000000000000000000000000
0000000000000000000000000000000000000000000000000000000012034d006100720065006c006400
65006d00360341006c00680061006d006200720061002000490049002000760031002e00300020002d00
20005000300031002d003000300034000000000000000000000000000000000000000000000000000000
0000fc28
```

Si se examinan los bytes se ve que son los mismos que hemos obtenido en el ejemplo de icemin

## 2019-Mayo-02

### icenode

A partir del ftdimin-0 comienzo con el icenode, que será el que permite grabar el bitstream en la FPGA. Vamos a comenzar implementando las funciones necesarias para leer el identificador el chip de la flash 

Desde el iceprog leemos el identificador de esta forma

```
obijuan@Dagobah:~/develop/icestorm/iceprog$ ./iceprog -t
init..
cdone: high
reset..
cdone: low
flash ID: 0xEF 0x40 0x16 0x00
cdone: high
Bye.

```

El objetivo es implementar todas las funciones necesarias para lograr leer ese mismo indentificador desde node. Una vez conseguido, empezamos con la implementación de la grabación del bitstream

La secuencia para esa lectura es la siguiente, donde test_mode se pone a true cuando se le pasa el flag -t a iceprog:

```c
        // ---------------------------------------------------------
	// Initialize USB connection to FT2232H
	// ---------------------------------------------------------

	fprintf(stderr, "init..\n");

	mpsse_init(ifnum, devstr, slow_clock);

	fprintf(stderr, "cdone: %s\n", get_cdone() ? "high" : "low");

	flash_release_reset();
	usleep(100000);

	if (test_mode)
	{
		fprintf(stderr, "reset..\n");

		flash_chip_deselect();
		usleep(250000);

		fprintf(stderr, "cdone: %s\n", get_cdone() ? "high" : "low");

		flash_reset();
		flash_power_up();

		flash_read_id();

		flash_power_down();

		flash_release_reset();
		usleep(250000);

		fprintf(stderr, "cdone: %s\n", get_cdone() ? "high" : "low");
	}
```

La primera función que hay que tener lista es mpsee_init():

```c
void mpsse_init(int ifnum, const char *devstr, bool slow_clock)
{
	enum ftdi_interface ftdi_ifnum = INTERFACE_A;

	switch (ifnum) {
		case 0:
			ftdi_ifnum = INTERFACE_A;
			break;
		case 1:
			ftdi_ifnum = INTERFACE_B;
			break;
		case 2:
			ftdi_ifnum = INTERFACE_C;
			break;
		case 3:
			ftdi_ifnum = INTERFACE_D;
			break;
		default:
			ftdi_ifnum = INTERFACE_A;
			break;
	}

	ftdi_init(&mpsse_ftdic);
	ftdi_set_interface(&mpsse_ftdic, ftdi_ifnum);

	if (devstr != NULL) {
		if (ftdi_usb_open_string(&mpsse_ftdic, devstr)) {
			fprintf(stderr, "Can't find iCE FTDI USB device (device string %s).\n", devstr);
			mpsse_error(2);
		}
	} else {
		if (ftdi_usb_open(&mpsse_ftdic, 0x0403, 0x6010) && ftdi_usb_open(&mpsse_ftdic, 0x0403, 0x6014)) {
			fprintf(stderr, "Can't find iCE FTDI USB device (vendor_id 0x0403, device_id 0x6010 or 0x6014).\n");
			mpsse_error(2);
		}
	}

	mpsse_ftdic_open = true;

	if (ftdi_usb_reset(&mpsse_ftdic)) {
		fprintf(stderr, "Failed to reset iCE FTDI USB device.\n");
		mpsse_error(2);
	}

	if (ftdi_usb_purge_buffers(&mpsse_ftdic)) {
		fprintf(stderr, "Failed to purge buffers on iCE FTDI USB device.\n");
		mpsse_error(2);
	}

	if (ftdi_get_latency_timer(&mpsse_ftdic, &mpsse_ftdi_latency) < 0) {
		fprintf(stderr, "Failed to get latency timer (%s).\n", ftdi_get_error_string(&mpsse_ftdic));
		mpsse_error(2);
	}

	/* 1 is the fastest polling, it means 1 kHz polling */
	if (ftdi_set_latency_timer(&mpsse_ftdic, 1) < 0) {
		fprintf(stderr, "Failed to set latency timer (%s).\n", ftdi_get_error_string(&mpsse_ftdic));
		mpsse_error(2);
	}

	mpsse_ftdic_latency_set = true;

	/* Enter MPSSE (Multi-Protocol Synchronous Serial Engine) mode. Set all pins to output. */
	if (ftdi_set_bitmode(&mpsse_ftdic, 0xff, BITMODE_MPSSE) < 0) {
		fprintf(stderr, "Failed to set BITMODE_MPSSE on iCE FTDI USB device.\n");
		mpsse_error(2);
	}

	// enable clock divide by 5
	mpsse_send_byte(MC_TCK_D5);

	if (slow_clock) {
		// set 50 kHz clock
		mpsse_send_byte(MC_SET_CLK_DIV);
		mpsse_send_byte(119);
		mpsse_send_byte(0x00);
	} else {
		// set 6 MHz clock
		mpsse_send_byte(MC_SET_CLK_DIV);
		mpsse_send_byte(0x00);
		mpsse_send_byte(0x00);
	}
}
```

Ya tengo implementadas las funciones:

* ftdi_usb_reset()
* ftdi_usb_purge_buffers()
* ftdi_get_latency_timer()
* ftdi_set_latency_timer()
* ftdi_set_bitmode()
* ftdi_write_data()
* mpsse_send_byte()
* ftdi_read_data()
* mpsse_recv_byte()
* mpsse_readb_low()
* get_cdone()
* mpsse_xfer_spi_bits()
* flash_chip_select()

Todavía no tengo la funcionalidad para leeer la flash pero.... ya se enciende el led de CFG y por lo menos se ve actividad. En la consola se obtiene esto:

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/icenode$ node test.jsinit..
latency: 16
Cdone: high
reset..
cdone: low
Code: a5f0f7d1
```
## 2019-Mayo-03

OK! Ya tengo una vesión que lee correctamente el flash ID!!! Esta es la salida de la consola:

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/icenode$ node test.js 
init..
latency: 16
FTDI ID Code: a5f0f7d1
Cdone: high
---> TEST MODE
reset..
cdone: low
read flash ID..
flash ID:  0xef 0x40 0x16 0x0
cdone: low
```

El siguiente paso es grabar un bitstream. Esto es lo que se obtiene cuando se hace con iceprog (la versión que tengo modificada para sacar más info):

```
obijuan@Dagobah:~/develop/icestorm/iceprog$ ./iceprog  test.bin
init..
Latency: 1
Slow clock: 0
cdone: high
reset..
cdone: low
flash ID: 0xEF 0x40 0x16 0x00
file size: 135100
erase 64kB sector at 0x000000..
erase 64kB sector at 0x010000..
erase 64kB sector at 0x020000..
programming..
reading..
VERIFY OK
cdone: high
Bye.
obijuan@Dagobah:~/develop/icestorm/iceprog$
```

Para hacer pruebas de grabación lo primero es pasar al modo verboso y guardar la información en un log:

```
obijuan@Dagobah:~/develop/icestorm/iceprog$ ./iceprog  -v test.bin 2> log.txt
```
Una de las primeras cosas que se hace es leer el registro de status de la flash. La información que muestra iceprog es:

```
status before enable:
SR1: 0x00
 - SPRL: unlocked
 -  SPM: Byte/Page Prog Mode
 -  EPE: Erase/Prog success
-  SPM: ~WP asserted
 -  SWP: All sectors unprotected
 -  WEL: Not write enabled
 - ~RDY: Ready
```
La que obtenemos mediante icenode es la misma. La función de lectura del status funciona:

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/icenode$ node test.js 
init..
latency: 1
FTDI ID Code: a5f0f7d1
Cdone: low
Filename: test.bin
Length: 135100
<Buffer ff 00 00 ff 7e aa 99 7e 51 00 01 05 92 00 20 62 03 67 72 01 10 82 00 00 11 00 01 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ... >
reset..
cdone: low
read flash ID..
flash ID:  0xef 0x40 0x16 0x0
Length: 135100
Status: 0
SR1: 0x0
 - SPRL: unlocked
 -  SPM: Byte/Page Prog Mode
 -  EPE: Erase/Prog success
-  SPM: ~WP asserted
 -  SWP: All sectors unprotected
 -  WEL: Not write enabled
 - ~RDY: Ready
```

¡Acabo de grabar el primer bitstream desde node!!!! uuuuuueeeeeeeeeee  :-)

Ahora toca implementar la verificación, para comprobar que todo ha ido bien

LISTO!!!!!!! la verificación funciona!!!!!!!!!!!!!!  :-)

## Icelectron

Voy a empezar a combinar icenode con electron para tener interfaces web que permitan acceder a la FPGA para la descarga de bitstreams

Empezamos por el hola-mundo en electron....

## 2019-Mayo-04

Ya tengo la mini electron app funcionando. Es el momento de aprender Bootstrap

Voy a echar un vistazo aquí:

https://www.w3schools.com/bootstrap4/bootstrap_get_started.asp

Voy a empezar por mezclar esto con el bajo nivel. Empezamos por la detección de dispositivos conectados por el USB

Al importar el módulo del USB me sale un error diciendo que los binarios de electron están compilados para una versió anterior de node. La solución la he encontrao aquí:

https://stackoverflow.com/questions/46384591/node-was-compiled-against-a-different-node-js-version-using-node-module-versio

He seguido estos pasos:
* Añadir require('usb') en el main.js de electron. Parece que esto es para que detecte las dependencias y lo compile todo ok (aunque en el main.js no se usa el usb)
* npm i -D electron-rebuild  (Esto instala el paquete electron-rebuild)
* Borrar el directorio node-modules y el package-lock.json
* npm i para instalarlo todo
* ./node_modules/.bin/electron-rebuild 

Y con eso me ha funcionado!!! :-)

He reutilizado el código del usb del test1 y ya me imprime en la consola de la app de electron cuándo se ha conectado y desconectado un USB!!!! Mola!!!! Ahora vamos a hacerlo pero con la interfaz web!

Listo! Como mola!

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-04-23-USB-node/icelectron-01.gif)

Ya tengo una nueva versión, que sólo detecta las placas de FPGA con el chip FTDI. El resto de dispositivos USB conectados se ignora. Se han utilizado elementos de bootstrap para mostrar la información del fabricante y la descripción de la placa

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-04-23-USB-node/icelectron-02.gif)

Nueva versión. Ahora se muestran dos imágenes, una al conectar la placa y otra al desconectarla

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-04-23-USB-node/icelectron-03.gif)

El siguiente paso es añadir la parte del ftdi para grabar el primer bitstream desde electron. La idea es que cuando esté conectada la placa (A2), mediante un botón se descargue el bitstream del circuito hola mundo

## 2019-Mayo-06

* Añadido un botón que imprime un mensaje en la consola algo en la consola al apretarlo
Al incluir el require('./icenode'), con el ficero icenode.node copiado en app, al mismo nivel que index.js, se obtiene el error que pasaba con el módulo del usb:

```
Uncaught Error: The module '/home/obijuan/develop/mynotes/wiki/2018-04-23-USB-node/icelectron/app/icenode.node'
was compiled against a different Node.js version using
NODE_MODULE_VERSION 64. This version of Node.js requires
NODE_MODULE_VERSION 70. Please try re-compiling or re-installing
the module (for instance, using `npm rebuild` or `npm install`)
```

La versión de node que tengo es la última estable: 10.15.3. Se comprueba en la consola:

```
$ node --version
v10.15.3
```

En esta página se puede ver la versión de la ABI (Application binary interface) que le corresponde a cada node. Solo son compatibles los ejecutables que tienen este mismo número:

https://nodejs.org/es/download/releases/

Para la versión de mi node, tengo que NODE_MODULE_VERSION=64

Hay que recompilar... Pero tengo que ver cómo hacer para que se recompile icenode, porque no está paquetizado

La raiz del problema es que electron y node usan módulos nativos diferentes. He encontrado información en este enlace:

https://electronjs.org/docs/tutorial/using-native-node-modules

(Tengo que procesarlo...)

Es complicado...

Parece que hay que recompilar el módulo con electron-rebuild. Lo voy a intentar primero con icenode. Sigo las instrucciones que indican aquí:

https://github.com/electron/electron-rebuild

Ejecuto el comando:

```
npm install --save-dev electron-rebuild
```
Para compilarlo ejecuto este comando:

```
$(npm bin)/electron-rebuild --version 5.0.0 --module-dir .
```

Sin embargo sale un error porque me pide el package.json... Tengo que aprender a crear el package.json para los módulos. Ahora lo estaba compilando a pelo con node-gyp

Desde node se puede saber la versión con el siguiente comando:

```
console.log(process.version)
```

Lo voy a probar desde icelectron, a ver qué sale

```
Test1!!
v12.0.0
```

Ya tengo icenode con su package.json. Si partimos del proyecto icenode sin las carpetas build y node_modules, para probarlo hay que hacer lo siguiente:

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/icenode$ npm install
(...)
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/icenode$ npm start
(...)
```

Se compila automáticamente todo y se ejecuta el test.js. Funciona todo bien.

Sin embargo, si ahora lo compila para electron, sale un error

```
$(npm bin)/electron-rebuild --version 5.0.0 --module-dir .
```
Es un error de estos super-mortal y largo....

Joder!! Era un error en Sleep!!!!!!!!!

He editado el fichero module_init.cc:

```
gedit /home/obijuan/develop/mynotes/wiki/2018-04-23-USB-node/icenode/node_modules/sleep/module_init.cc 
```

Y he comentado la cuarta línea para eliminar v8::Handle;

```
//using v8::Handle;
```

Y ahora ejecuto:

```
$(npm bin)/electron-rebuild --version 5.0.0 --module-dir .
✔ Rebuild Complete
```
¡Y se ha generado el nuevo icenode.node!. Lo he copiado en el directorio de icelectron y se ha cargado la biblioteca correctamente con el require!!!!!! :-)  ¡Increible!!

He invocado a la función para leer el contexto en la libftdi... y ha ido bien.
¡¡¡IMPORTANTE!! He tenido que comentar esta línea en el main.js:
//const libftdi = require('./icenode')
Si no lo comento peta.  El requiere no se puede hacer dos veces (ya se hace en index.js). Tiene sentido

Ahora intalamos el sleep para comprobar si funcioa:

```
npm install --save sleep
```

Pero como era de esperar, al hacer el require me da el error del NODE_MODULE. Hay que hacer un electron-rebuild:

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/icelectron$ ./node_modules/.bin/electron-rebuild
```
 
Y me sale el error de antes, del v8:Handle... Comento la linea que está en ./node_modules/sleep/module_init.cc.... y ¡Ahora ya sí compila!

```
obijuan@Dagobah:~/develop/mynotes/wiki/2018-04-23-USB-node/icelectron$ ./node_modules/.bin/electron-rebuild
✔ Rebuild Complete
```

Ahora ya se ejcuta el sleep... pero mierda! se me cuelga después del sleep.... joder.... 
NO es por el sleep. Es por el libftdi.create_context()....

Mierda... lo he medito en la función principal... para que se ejecute nada más cargar la ventana principal... y al cabo de unos segundos se rompe...



SIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

JODER SIIII!!!! Ya está funcionando!!! El contexto lo he situado al comienzo de index.js y ya va bien!!! Debe ser que al tenerlo dentro de una función el recolector de basura se lo cepillaba, o algo así...

Tengo ya una versión con una primera barra de progreso, y dos botones de test, para cargar 2 bitstreams diferentes. Esto es una pasada :-)

Todo:

* Primero que funcione con la A2. Luego implementarlo para la A1. Hay que distinguir las placas con su cadena y generar diferentes bitstream
* Refactorizar la GUI para que quede más minimalista

## Creditos

* Tick, By Nobbler 76 - Own work, Public Domain, https://commons.wikimedia.org/w/index.php?curid=3926756