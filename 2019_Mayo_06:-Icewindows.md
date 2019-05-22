## Introducción
 
La descarga de los bitstreams en las FPGAs libres, usando iceprog, funciona muy bien en máquinas Linux y Mac, pero en Windows da muchos problemas. En algunos USBs funciona, en otros no. En algunos ordenadores hay que poner un hub usb 2.0... La razón es desconocida...

Voy a recabar toda la información que pueda sobre el asunto, a ver si consigo sacar algo en claro. Sería genial si se pudiese solucionar

## Lunes, 6-Mayo-2019

He hecho un descubrimiento, que hay que probar. Hay varias versiones de la libftdi. La que se usa en iceprog es una muy antigua, aunque muy estable: la libftdi-0.20. Tanto en Linux como en Windows funciona muy bien.

Sin embargo, he visto que hay versiones más modernas. La última es la libftdi-1.4. Muy posiblemente estas versiones funcionen bien con Windows, sin embargo son incopatibles con iceprog: su api ha cambiado, por lo que habría que rehacer iceprog.

Antes de re-hacer nada, voy a hacer experimentos para comprobar si con la libftdi 1.4 se solucionan los problemas. Si así fuera, sería el momomento de migrar iceprog a la 1.4

El Roadmap es el siguiente:

1. Recopilar información
2. Reproducir el error en una máquina windows. Necesito tener acceso a una máquina windows para poder reproducir el error actual. Es fundamental.  Haré pruebas con el iceprog actual para localizar en qué USBs va bien y en cuáles no
3. Generar un ejecutable mínimo que simplemente llame a la función open (libftdi 0.20) para lograr que salga el error  
4. Hacer ese mismo programa con la libftdi-1.4 y comprobar si sale o no el error

### Recopilación de información

* libusb 1.0: https://libusb.info/
* libusb: Github: https://github.com/libusb/libusb
* Este ejemplo tiene buena pinta: https://github.com/libusb/libusb/blob/master/examples/testlibusb.c
* Crosscompilación de la libusb: https://github.com/FPGAwars/libusb-cross-builder/wiki

### Compilación en Linux

Siguiendo lo que se usa en el scritp: https://github.com/FPGAwars/libusb-cross-builder/blob/master/build-linux_i686.sh  he compilado para linux la libusb. Luego he compilado (make) los ejemplos del directorio examples

```
obijuan@Dagobah:~/develop/FPGAwars/libusb-cross-builder/libusb/examples$ ./listdevs 
8087:8001 (bus 1, device 2) path: 1
1d6b:0002 (bus 1, device 1)
1d6b:0003 (bus 3, device 1)
1e4e:0110 (bus 2, device 5) path: 8
8087:07dc (bus 2, device 3) path: 5
0c45:6341 (bus 2, device 4) path: 2.4
046d:c52f (bus 2, device 8) path: 2.1
05e3:0610 (bus 2, device 2) path: 2
0403:6010 (bus 2, device 11) path: 1
1d6b:0002 (bus 2, device 1)
```
Esta utilidad me gusta más, porque abre el propio dispositivo. ¡Es la que hay que probar en Windows!

```
obijuan@Dagobah:~/develop/FPGAwars/libusb-cross-builder/libusb/examples$ ./testlibusb
Dev (bus 1, device 2): 8087 - 8001
Dev (bus 1, device 1): 1D6B - 0002
Dev (bus 3, device 1): 1D6B - 0003
Dev (bus 2, device 5): 1E4E - 0110
Dev (bus 2, device 3): 8087 - 07DC
Dev (bus 2, device 4): 0C45 - 6341
Dev (bus 2, device 8): 046D - C52F
Dev (bus 2, device 2): 05E3 - 0610
Dev (bus 2, device 11): Mareldem - Alhambra II v1.0 - P01-004
Dev (bus 2, device 1): 1D6B - 0002
```
 Si se ejecuta con -v sale muchísima más información

### Cross-compilación para windows

La cross-compilación es windows es fácil. Basta con ejecutar este script:

obijuan@Dagobah:~/develop/FPGAwars/libusb-cross-builder$ bash build-windows_x86_64.sh

El ejemplo listdevs.exe lo he compilado entrado en el directorio de examples y ejecutado este comando:

```
x86_64-w64-mingw32-gcc -o listdevs.exe listdevs.c -I . -L /home/obijuan/.windows_x86_64/lib/ -static -lusb-1.0
```

(he copiado previamente el libusb.h al directorio de las fuentes)

Y el testlibusb se compila igual:

$ x86_64-w64-mingw32-gcc -o testlibusb.exe testlibusb.c -I . -L /home/obijuan/.windows_x86_64/lib/ -static -lusb-1.0

¡Ya tengo ejecutables de la libusb para hacer una primera prueba!!!!!!!

## Lunes, 7-Mayo-2019

Estoy en la **máquina windows**. Lo primero es obtener información. Nos vamos Configuración (engranaje)/sistema/acerca de:

* Windows 10 home
* Version 1803
* Version sistema operativo: 17134.407

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-01.png)

Sin embargo tengo actualizaciones pendientes, así que las voy a poner, para estar en lo último para las pruebas

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-02.png)

Listo! La nueva versión es la 17134.706

Voy a hacer pruebas con apio. La versión instalada es la última: 0.4

```
C:\Users\obijuan>apio --version
apio, version 0.4.0
```
Conecto la alhambra al usb inferior del monitor (tengo 2). El monitor hace de hub, y provee dos salidas usb. Toma la que está en la parte inferior izquierda

Instalado el driver con apio:

```
C:\Users\obijuan>apio drivers --ftdi-enable
```

Se lanza el zadig:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-03.png)

La **versión de zadig** usada es: 2.2.689

Se instala el driver libusk (v3.0.7.0). Esta versión del driver, en principio, es la última

La web de la libusk es esta: http://libusbk.sourceforge.net/UsbK3/index.html

Aquí se encuentra esta última versión (del 2014): https://sourceforge.net/projects/libusbk/files/

Con esta información, probamos el acceso con APIO:

```
C:\Users\obijuan>apio system --lsftdi
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: Mareldem, Description: IceZUM Alhambra v1.1 - B02-059
```

Si desconectamos la placa, lo que obtenemos es esto:

```
C:\Users\obijuan>apio system --lsftdi
Number of FTDI devices found: 0
```

Funciona perfecto. Una cosa que ya había comprobado, es que si se consigue leer la descripción, entonces la carga funcionará sin problemas. Esto es importante, porque para los "hola mundo" de prueba sólo hace falta usar lo mínimo, para detectar si funciona o no

Ahora **cambiamos al USB** del monitor que está encima: superior-izquierdo

Si probamos, nos sale el error:

```
C:\Users\obijuan>apio system --lsftdi
Number of FTDI devices found: 2ftdi_usb_get_strings failed: -4 (libusb_open() failed)
Checking device: 0
```

Luego lo analizamos. Pero es normal: el driver no está instalado. Al abrir zadig nos aparece esto: el driver instalado es el FTDIBUS v2.12.28.0

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-04.png)

Lo cambiamos por el libusk y reinstalamos. Volvemos a probar con apio y sale el mismo error!!. Esto es muy importante, porque consigo reproducir el error. Voy a intentar encontrar las diferencias

Llevo media hora haciendo pruebas,buscando patrones.... ¡Y he encontrado uno!!!!!!!!. En la máquina windows que tengo hay en total 7 USB. De todos ellos sólo en 1 me ha fallado, en el resto se ha instalado sin problemas. La diferencia que he encontrado es la siguiente. Si mostramos los dispositivos usb sale esto:

```
C:\Users\obijuan>apio system --lsusb
8086:a2af (bus 1, device 1)
1c4f:0002 (bus 1, device 5) path: 3.4
0403:6010 (bus 1, device 41) path: 3.2
0403:6010 (bus 1, device 41) path: 3.2
0424:2744 (bus 1, device 3) path: 3
0930:6545 (bus 1, device 42) path: 9
192f:0916 (bus 1, device 4) path: 4
0424:5744 (bus 1, device 2) path: 22
```

Observamos que SALEN 2 dispositivos 0403:6010 IGUALES!! bus 1, devide 41, path:3.2. Por eso, al probar el ftdi lo que ocurre es que nos dice que hay 2 dispositivos, cuando en realidad hay 1!!:

```
C:\Users\obijuan>apio system --lsftdi
Number of FTDI devices found: 2ftdi_usb_get_strings failed: -4 (libusb_open() failed)
```

En el resto de USB sólo aparece 1 dispositivo, y funciona. En este que **aparecen 2**, NO funciona. Esta duplicación de dispositivos parece que es debido a un **bug en la libusb**

¡¡SIIIIII!!! He compilado el listdevs, un programa de prueba de la libusb para listar los usbs, y ahora NO aparece duplicado. Con la versión de apio sí:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-05.png)

Además, esta nueva versión de listdevs accede al dispositivo para leer su cadena, así que parece que una vez que se resuelva la duplicación, el acceso al ftdi debería ir bien

Esto lo tengo que confirmar, pero parece que voy bien orientado. El siguiente paso es compilar las herramientas lsusb, lsftdi para windows, pero con la nueva versión de la USB. Es probable que la libftdi no sea compatible con esta nueva version y haya que actualizar todo... pero vamos a probar

Voy a empezar a hacerlo todo manualmente, para generar ficheros para windows para hacer pruebas

### libusb-1.0.20-windows

La libusb que estamos usando ahora, y que ES DEFECTUOSA es la que se encuentra aquí:

https://github.com/libusb/libusb/releases/tag/v1.0.20

La voy a compilar manualmente para generar las bibliotecas y el ejecutable que no funciona bien. Esto será necesario para compilar la libftdi antigua (y comparar con la nueva)

Descomprimo el fichero de la release en el direcotrio ~/develop/mynotes/wiki/2019-05-06-icewindows/research/

Desde el directorio obijuan@Dagobah:~/develop/mynotes/wiki/2019-05-06-icewindows/research/libusb-1.0.20$ ejecuto los siguientes comandos para compilar la libusb:

```
./configure --build=x86-unknown-linux-gnu --host=x86_64-w64-mingw32 --target=x86_64-w64-mingw32 --prefix=$HOME/libusb-1.0.20

make

make install

cd examples

x86_64-w64-mingw32-gcc -o listdevs.exe listdevs.c -I $HOME/libusb-1.0.20/include/libusb-1.0 -L $HOME/libusb-1.0.20/lib -static -lusb-1.0

cp listdevs.exe /home/obijuan/libusb-1.0.20/lsusb.exe
```
El ejemplo listdevs.exe se ha renombrado a lsusb.exe

Comprueba cómo en el directorio ~/libusb-1.0.20 están las bibliotecas y el ejemplo 

```
obijuan@Dagobah:~/libusb-1.0.20$ ls
bin  include  lib  lsusb.exe
```

Con un pen-drive me lo llevo al ordenador windows, donde tengo conectada la icezum Alhambra en el USB que NO funciona y lo probamos. Efectivamente sale el dipositivo DUPLICADO. Era lo esperado

```
C:\Users\obijuan\test1>lsusb.exe
8086:a2af (bus 1, device 1)
1c4f:0002 (bus 1, device 5) path: 3.4
0403:6010 (bus 1, device 41) path: 3.2
0403:6010 (bus 1, device 41) path: 3.2
0424:2744 (bus 1, device 3) path: 3
0930:6545 (bus 1, device 46) path: 9
192f:0916 (bus 1, device 4) path: 4
0424:5744 (bus 1, device 2) path: 22
```

Los ejecutables los he subido al github, para hacer pruebas: https://github.com/Obijuan/mynotes/tree/master/wiki/2019-05-06-icewindows/downloads/win-libusb-1.0.20

Le he mandado ese programa Eladio, para que lo pruebe en un USB que NO le iba. Este es el resultado:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-06.png)

¡Hay dos dispositivos duplicados también!!!!!  ¡¡¡Y además NO están en orden!!!!! Cada vez veo más claro que ESE es el problema

### libusb-dev-windows

Ahora hago lo mismo pero con la última versión de la libusb. Como referencia, es la versión cuyo último commit fue el 10-Abril-2019. Lo clono en la carpeta libusb-dev (para indicar que es la más nueva) 

Los comandos para compilar son:

```
autoconf.sh
./configure --build=x86-unknown-linux-gnu --host=x86_64-w64-mingw32 --target=x86_64-w64-mingw32 --prefix=$HOME/libusb-dev
make
make install
cd examples
x86_64-w64-mingw32-gcc -o lsusb-2.exe listdevs.c -I $HOME/libusb-dev/include/libusb-1.0 -L $HOME/libusb-dev/lib -static -lusb-1.0
x86_64-w64-mingw32-gcc -o lsusb-3.exe testlibusb.c -I $HOME/libusb-dev/include/libusb-1.0 -L $HOME/libusb-dev/lib -static -lusb-1.0
cp lsusb-2.exe /home/obijuan/libusb-dev
cp lsusb-3.exe /home/obijuan/libusb-dev
```
Hay que tener cuidado, porque la biblioteca tiene el mismo nombre (-lusb-1.0), pero es la nueva.

Los probamos en windows, y efectivamente el problema no está:

```
C:\Users\obijuan\github\mynotes\wiki\2019-05-06-icewindows\downloads\win-libusb-dev>lsusb-2.exe
8086:a2af (bus 1, device 0)
1c4f:0002 (bus 1, device 4) path: 3.4
0403:6010 (bus 1, device 40) path: 3.2
0424:2744 (bus 1, device 2) path: 3
0930:6545 (bus 1, device 46) path: 9
192f:0916 (bus 1, device 3) path: 4
0424:5744 (bus 1, device 1) path: 22
```

y con el lsusb-3

```
C:\Users\obijuan\github\mynotes\wiki\2019-05-06-icewindows\downloads\win-libusb-dev>lsusb-3.exe
Dev (bus 1, device 0): 8086 - A2AF
Dev (bus 1, device 4): SIGMACHIP - USB Keyboard
Dev (bus 1, device 40): Mareldem - IceZUM Alhambra v1.1 - B02-059
Dev (bus 1, device 2): 0424 - 2744
Dev (bus 1, device 46): 0930 - 6545
Dev (bus 1, device 3): 192F - USB Optical Mouse
Dev (bus 1, device 1): 0424 - 5744
```

¡SIN DUPLICADOS!

Eladio lo ha probado... y la confirmación es positiva. ¡No le salen duplicados!

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-07.jpg)

### libusb-1.0.22

Vamos a probar con la versión 1.0.22, que es estable, a ver si hay suerte y funciona

https://github.com/libusb/libusb/releases/tag/v1.0.22

```
./configure --build=x86-unknown-linux-gnu --host=x86_64-w64-mingw32 --target=x86_64-w64-mingw32 --prefix=$HOME/libusb-1.0.22
make
make install
$ x86_64-w64-mingw32-gcc -o lsusb-2.exe listdevs.c -I $HOME/libusb-1.0.22/include/libusb-1.0 -L $HOME/libusb-1.0.22/lib -static -lusb-1.0
cp lsusb-2.exe /home/obijuan/libusb-1.0.22
cp lsusb-3.exe /home/obijuan/libusb-1.0.22
```

OK. Con esta función TAMBIÉN FUNCIONA. En principio no la usaremos, pero es por si necesitásemos una release estable de libftdi

### libftdi-0.20

Ahora viene la parte más crítica. Primero vamos a ver si podemos compilar la versión antigua de la libftdi contra la versión antigua de libusb

La versión que usa iceprog es la 0.20:

https://www.intra2net.com/en/developer/libftdi/download/libftdi-0.20.tar.gz

Vamos a compilarla:

OK... no consigo compilarlar... pero estoy viendo que la que usábamos nosotros era la 1.2, que es la que está en el script de tool-systems, que es lo que usa apio, por lo tanto es la que hay que generar. Voy a analizar ese script

### libftdi-1.2

El paquete a compilar es este: https://www.intra2net.com/en/developer/libftdi/download/libftdi1-1.2.tar.bz2

Lo descargo y lo descomprimo en /2019-05-06-icewindows/research/libftdi1-1.2

Lo estoy cross-compilando con el script


Joder.... no se compila. Hablando con Jesus hemos visto que es debido a la versión del gcc. 

OK!!! JEsus ha conseguido compilarlo en ubuntu 16.04!!! (en 18.04 el gcc da problemas)

Me ha mandado el ejecutable, y lo he probado... ¡FUNCIONA!

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-07.png)

Primero prueba con apio, que peta. Luego con el nuevo lsftdi... y ¡funciona!!!

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-07.png)

Y también ha conseguido compilar el iceprog... y .... FUNCIONA!!!!!!!

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-08.png)

El nuevo iceprog devuelve la identificación. También he probado a decargar un bitstream y todo ok!!! Joder... qué subidón!!!!

### pruebas...

Es el momento de hacer muchas prueas, y sin prisas. Ya he enviado un correo a la lista para que envíen sus prueabas y pantallazo... necesitamos que lo pruebe la mayor cantidad posible de gente

Eladio ha hecho esta prueba con el lsftdi. ¡Funciona!!

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-09.jpg)

y también iceprog! :-)

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-11.jpg)  
![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/icewin-10.jpg)  


Al margen de las prueabas, no he podido compilar la versión libftdi1.2 con la libusb1.0.20 usando la herramienta de tools-systems. En ubuntu 16.04 funciona bien, el gcc que hay es el: 

```
$ x86_64-w64-mingw32-gcc --version
x86_64-w64-mingw32-gcc (GCC) 5.3.1 20160211
```
Mientras que en Ubuntu 18.04 tenemos:

```
$ x86_64-w64-mingw32-gcc --version
x86_64-w64-mingw32-gcc (GCC) 7.3-win32 20180312
```
Es mucho más moderno... Así que la otra solución es usar la última versión del ftdi. Creo que la última es la 1.4. Seguro que compila bien... tiene el inconveniente de que hay que migrar iceprog... pero yo creo que merece la pena

## Jueves, 9-Mayo-2019

Para realizar más pruebas, lancé este [hilo en el grupo de FPGAwars](https://groups.google.com/forum/#!msg/fpga-wars-explorando-el-lado-libre/iQX92M-nKf8/0pJXhkABAgAJ)

### Resultado prueba 1

El objetivo es comprobar la aparición de duplicados en los USBs donde da el fallo al cargar y verificar que con la nueva versión de la libusb se soluciona. Se envían las utilidades lsusb.exe y lsusb-2.exe para que lo prueben

* **Pruebas de Carlos (charli)**

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-01.png)

 Ordenador portatil Lenovo Legion core i7, con 3 usbs 3.0, en Windows 10. En dos usbs funciona bien. En uno aparecen los duplicados, y con lsusb-2.exe ya no

* **Demócrito**

  * windows 10, 64 bits.
  * Portátil de marca Asus.
  * Sólo tiene dos puertos USB, uno es 2.0 y el otro 3.0

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-2.png)

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-03.png)

Pruebas ok! Aparecen duplicados y con lsusb-2.exe ya no

* **Ximo Catala**

  * Ordenador windows 7 64 bit de sobremesa. Puertos USB2.0 y 3.0. En todos funciona
  * Windows 10 portátil:
    *  1 puertos USB 2.0 y 1 puerto USB 3.0, funcionan OK
    * 1 puerto USB 3.0: aparecen duplicados 

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-04.jpg)

Con lsusb-2 se soluciona

### Prueba 2

¡Lanzada la prueba 2 a la lista de FPGAwars!
¡Lanzada la prueba 3 también!  

* **Charli**

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-05.png)  
![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-06.png)

Todo ok! :-)

* **Ximo Catala**

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-07.jpg)  
![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-08.jpg)  

Todo ok! :-)

### System-tools

Charli ha enviado un pull-req de las system-tools, con la libftdi1-4 y la libusb-1.0.22:

https://github.com/FPGAwars/tools-system/pull/1

Voy a probarlo. Primero genero los binarios para linux-64:

```
bash build.sh linux_x86_64
```

OK! Se han genenrado bien (En el directorio _packages/build_linux_x86_64/tools-system/bin/). Ningún problema desde mi ubuntu 18.04

Probado el lsusb y lsftdi en Linux. ¡Funcionan bien! :-)  Para la eeprom estoy esperando a que Eladio me envíe el fichero de configuración exacto

Ahora voy a generar los ficheros para windows:

```
bash build.sh windows_amd64
....

Testing examples/lsusb.exe file
------------------------------
examples/lsusb.exe: cannot open `examples/lsusb.exe' (No such file or directory)
------------------------------
- 1. File exists [FAILED]
```

El fichero lsusb.exe no se genera. En el log no veo errores de compilación, simplemente que parece que no se ha compilado el ejemplo. Lo voy a poner en los comentarios del pull-req a ver que ha pasado

El log está generado así:

```
bash build.sh windows_amd64 &> log-win.txt
```
### Toolchain-icestorm

Charli tiene ya listas las toolchain-icestorm, con la nueva ftdi y libusb:

https://github.com/cavearr/toolchain-icestorm

Clono su fork y lo pruebo:

```
bash build.sh linux_x86_64
```

Para linux ha compilado perfecto

## Viernes, 10-Mayo-2019

Hay más pruebas que ha enviado la gente a la lista de FPGAwars

* **anunez**. El dispositivo duplicado es el 1bcf:0005, no es una placa de la fpga, pero es una muestra de que efectivamente el bug está en la libusb, y afecta a todos los dispositivos usb, no sólo a los FTDI

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-09.png)  
![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-10.png)  

* **Demócrito**:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-11.png)  

### tools-systems

La compilación en linux va muy bien. La compilación cruzada para windows todavia no funciona

Voy a probar la eeprom. Para leerla se necesita un fichero de configuración. He tomado el que viene de ejemplo y simplemente he cambiado el product id a 0x6010:

```
vendor_id=0x0403	# Vendor ID
product_id=0x6010 	# Product ID
max_power=0		# Max. power consumption: value * 2 mA. Use 0 if self_powered = true.

###########
# Strings #
########### 
manufacturer="ACME Inc"			# Manufacturer
product="USB Serial Converter"		# Product
serial="08-15"				# Serial

###########
# Options #
###########
self_powered=true	# Turn this off for bus powered
remote_wakeup=false	# Turn this on for remote wakeup feature
use_serial=true		# Use the serial number string

# Normally out don't have to change one of these flags
in_is_isochronous=false		# In Endpoint is Isochronous
out_is_isochronous=false	# Out Endpoint is Isochronous
suspend_pull_downs=false	# Enable suspend pull downs for lower power
change_usb_version=false	# Change USB Version
usb_version=0x0200		# Only used when change_usb_version is enabled

# Only used on FT-R chips (when omitted, use chip defaults)
# Possible values correspond to enum ftdi_cbus_func.
cbus0=TXLED
cbus1=RXLED
cbus2=TXDEN
cbus3=PWREN
cbus4=SLEEP

# Only used on FT232H chips (when omitted, use chip defaults)
# Possible values correspond to enum ftdi_cbush_func.
cbush0=TRISTATE
cbush1=TRISTATE
cbush2=TRISTATE
cbush3=TRISTATE
cbush4=TRISTATE
cbush5=TRISTATE
cbush6=TRISTATE
cbush7=TRISTATE
cbush8=TRISTATE
cbush9=TRISTATE

# Only used on FT230X chips (when omitted, use chip defaults)
# Possible values correspond to enum ftdi_cbusx_func.
cbusx0=TXDEN
cbusx1=RXLED
cbusx2=TXLED
cbusx3=SLEEP

########
# Misc #
########

filename="eeprom.new"	# Filename, leave empty to skip file writing
```

Este fichero se guarda en ftdi.conf. Para leer la eeprom hacemos:

```
./ftdi_eeprom --read-eeprom ftdi.conf

FTDI eeprom generator v0.17
(c) Intra2net AG and the libftdi developers <opensource@intra2net.com>
FTDI read eeprom: 0
EEPROM size: 256
FTDI close: 0
```

Esto genera el fichero **eeprom.new** (este nombre está especificado en el fichero de configuración). Para verlo hacemos:

```
hd -v eeprom.new
00000000  01 08 03 04 10 60 00 07  80 fa 00 00 11 11 9a 12  |.....`..........|
00000010  ac 36 00 00 00 00 00 00  56 00 00 00 00 00 00 00  |.6......V.......|
00000020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000030  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000040  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000050  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000060  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000070  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000080  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000090  00 00 00 00 00 00 00 00  00 00 12 03 4d 00 61 00  |............M.a.|
000000a0  72 00 65 00 6c 00 64 00  65 00 6d 00 36 03 41 00  |r.e.l.d.e.m.6.A.|
000000b0  6c 00 68 00 61 00 6d 00  62 00 72 00 61 00 20 00  |l.h.a.m.b.r.a. .|
000000c0  49 00 49 00 20 00 76 00  31 00 2e 00 30 00 20 00  |I.I. .v.1...0. .|
000000d0  2d 00 20 00 50 00 30 00  31 00 2d 00 30 00 30 00  |-. .P.0.1.-.0.0.|
000000e0  34 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |4...............|
000000f0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 fc 28  |...............(|
00000100
```

Voy a hacer pruebas de grabación de la eeprom, pero con una placa difereten te a la Alhambra, por si me la cargo  

En el directorio ~/develop/charliva/tools-system/_builds/build_linux_x86_64/libftdi1-1.4/ftdi_eeprom he dejado todos los .h y los .a para compilar la utilidad de la eeprom. Se compila con este comando:

```
gcc main.c -I . -L . -lpthread -lconfuse -lusb-1.0 -lftdi1 -o ftdi-eeprom
```

Conecto una Zum:

```
obijuan@Dagobah:~/develop/charliva/tools-system/_builds/build_linux_x86_64/libftdi1-1.4/ftdi_eeprom$ ./lsusb
8087:07dc (bus 2, device 3) path: 5
046d:c52f (bus 2, device 5) path: 2
8087:8001 (bus 1, device 2) path: 1
1e4e:0110 (bus 2, device 4) path: 8
1d6b:0002 (bus 1, device 1)
0403:6001 (bus 2, device 7) path: 1
1d6b:0002 (bus 2, device 1)
1d6b:0003 (bus 3, device 1)
```

Leemos la eeprom:

```
obijuan@Dagobah:~/develop/charliva/tools-system/_builds/build_linux_x86_64/libftdi1-1.4/ftdi_eeprom$ ./ftdi-eeprom --read-eeprom ftdi.conf

FTDI eeprom generator v0.17
(c) Intra2net AG and the libftdi developers <opensource@intra2net.com>
FTDI read eeprom: 0
EEPROM size: 128
FTDI close: 0

$ hd -v eeprom.new 
00000000  00 40 03 04 01 60 00 00  a0 2d 08 00 00 00 98 0a  |.@...`...-......|
00000010  a2 20 c2 12 23 10 05 00  0a 03 46 00 54 00 44 00  |. ..#.....F.T.D.|
00000020  49 00 20 03 46 00 54 00  32 00 33 00 32 00 52 00  |I. .F.T.2.3.2.R.|
00000030  20 00 55 00 53 00 42 00  20 00 55 00 41 00 52 00  | .U.S.B. .U.A.R.|
00000040  54 00 12 03 41 00 34 00  30 00 32 00 50 00 49 00  |T...A.4.0.2.P.I.|
00000050  30 00 34 00 1b 2f b1 40  00 00 00 00 00 00 00 00  |0.4../.@........|
00000060  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000070  00 00 00 00 00 00 00 00  00 00 00 00 00 00 c1 00  |................|
00000080
```

El contenido de la eeprom lo llevamos a **eeprom_zum.bin**. Comprobamos qué aparece cuando ejecutamos lsftdi, para compararlo con los cambios futuros

```
$ ./lsftdi 
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: FTDI, Description: FT232R USB UART
```

He probado a cargar un programa en la zum para verificar que funciona, antes de hacer cambios en el ftdi (el modelo de placa es Arduino BT)

Ahora vamos a borrar la eeprom. Uso un archivo de configuración mínimo:

```
vendor_id=0x0403	# Vendor ID
product_id=0x6001 	# Product ID
filename="eeprom.bin"	# Filename, leave empty to skip file writing
```
Ahora borramos:

```
$ ./ftdi-eeprom --erase-eeprom conf1.conf

FTDI eeprom generator v0.17
(c) Intra2net AG and the libftdi developers <opensource@intra2net.com>
FTDI read eeprom: 0
EEPROM size: 128
FTDI erase eeprom: 0
Used eeprom space: 100 bytes
Writing to file: eeprom.bin
FTDI close: 0
```

Este comando no borra la flash real, sino que actualiza el fichero eeprom.bin:

```
00000000  00 40 03 04 01 60 00 06  e0 00 00 00 00 00 98 14  |.@...`..........|
00000010  ac 2a d6 0c 23 10 05 00  14 03 41 00 63 00 6d 00  |.*..#.....A.c.m.|
00000020  65 00 20 00 49 00 6e 00  63 00 2e 00 2a 03 55 00  |e. .I.n.c...*.U.|
00000030  53 00 42 00 20 00 53 00  65 00 72 00 69 00 61 00  |S.B. .S.e.r.i.a.|
00000040  6c 00 20 00 43 00 6f 00  6e 00 76 00 65 00 72 00  |l. .C.o.n.v.e.r.|
00000050  74 00 65 00 72 00 0c 03  30 00 38 00 2d 00 31 00  |t.e.r...0.8.-.1.|
00000060  35 00 02 03 00 00 00 00  00 00 00 00 00 00 00 00  |5...............|
00000070  00 00 00 00 00 00 00 00  00 00 00 00 00 00 fd 39  |...............9|
00000080
```

Y ahora lo flasheamos en la placa:

```
./ftdi-eeprom --flash-eeprom conf1.conf

FTDI eeprom generator v0.17
(c) Intra2net AG and the libftdi developers <opensource@intra2net.com>
FTDI read eeprom: 0
EEPROM size: 128
Used eeprom space: 100 bytes
FTDI write eeprom: 0
Writing to file: eeprom.bin
FTDI close: 0
```
Ahora, al listar el dispositivo nos aparece con el nuevo nombre:

```
$ ./lsftdi 
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: Acme Inc., Description: USB Serial Converter
```

Lo curioso es que se puede descargar desde arduino. En el caso del FT232R los valores por defecto hacen que el chip funcione bien. No es el caso de FT2232 de la FPGA

### EEprom en la Icezum Alhambra

Primero cargamos un bitstream de prueba, desde icestudio, que haga parpadear el LED0, y sacamos la salida de la consola:

```
iceprog -d i:0x0403:0x6010:0 hardware.bin
init..
cdone: high
reset..
cdone: low
flash ID: 0x20 0xBA 0x16 0x10 0x00 0x00 0x23 0x54 0x82 0x46 0x13 0x00 0x47 0x00 0x08 0x19 0x01 0x16 0xA5 0xC9
file size: 32220
erase 64kB sector at 0x000000..
programming..
reading..
VERIFY OK
cdone: high
Bye.
```

Partimos de un fichero de configuración mínimo (Alhambra1.conf):

```
vendor_id=0x0403	
product_id=0x6010 	
filename="eeprom_A1.bin"
```

Ahora hacemos un backup de la eeprom.

```
$ ./ftdi-eeprom --read-eeprom Alhambra1.conf 

FTDI eeprom generator v0.17
(c) Intra2net AG and the libftdi developers <opensource@intra2net.com>
FTDI read eeprom: 0
EEPROM size: 256
FTDI close: 0
```

Y vemos el fichero leido:

```
$ hd -v eeprom_A1.bin 
00000000  01 08 03 04 10 60 00 07  80 fa 00 00 11 11 9a 12  |.....`..........|
00000010  ac 3e 00 00 00 00 00 00  56 00 00 00 00 00 00 00  |.>......V.......|
00000020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000030  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000040  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000050  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000060  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000070  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000080  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000090  00 00 00 00 00 00 00 00  00 00 12 03 4d 00 61 00  |............M.a.|
000000a0  72 00 65 00 6c 00 64 00  65 00 6d 00 3e 03 49 00  |r.e.l.d.e.m.>.I.|
000000b0  63 00 65 00 5a 00 55 00  4d 00 20 00 41 00 6c 00  |c.e.Z.U.M. .A.l.|
000000c0  68 00 61 00 6d 00 62 00  72 00 61 00 20 00 76 00  |h.a.m.b.r.a. .v.|
000000d0  31 00 2e 00 31 00 20 00  2d 00 20 00 42 00 30 00  |1...1. .-. .B.0.|
000000e0  32 00 2d 00 30 00 35 00  39 00 00 00 00 00 00 00  |2.-.0.5.9.......|
000000f0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 69 da  |..............i.|
```

Este fichero lo guardamos en **eeprom_A1-orig.bin** para no perderlo

Ahora viene la prueba de fuego, vamos a borrar el fichero de la eeprom:

```
$ ./ftdi-eeprom  --erase-eeprom Alhambra1.conf 

FTDI eeprom generator v0.17
(c) Intra2net AG and the libftdi developers <opensource@intra2net.com>
FTDI read eeprom: 0
EEPROM size: 256
FTDI erase eeprom: 0
Used eeprom space: 238 bytes
Writing to file: eeprom_A1.bin
FTDI close: 0
```

Si comparamos los dos fichero, vemos que hay 55 diferencias:

```
$ cmp -l eeprom_A1.bin eeprom_A1-orig.bin | wc -l
55
```

Ahora vamos a flashear con la nueva eeprom (esta sí que es la prueba de fuego)

```
$ ./ftdi-eeprom --flash-eeprom Alhambra1.conf 

FTDI eeprom generator v0.17
(c) Intra2net AG and the libftdi developers <opensource@intra2net.com>
FTDI read eeprom: 0
EEPROM size: 256
Used eeprom space: 238 bytes
FTDI write eeprom: 0
Writing to file: eeprom_A1.bin
FTDI close: 0
```
Con apio comprobamos que efectivamente el dispositivo se ha modificado:

```
$ apio system --lsftdi
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: Acme Inc., Description: USB Serial Converter
```

Los dos dispositivos /dev/ttyUSB0 y /dev/ttyUSB1 aparecen

Ahora cargamos un bitstream:

```
$ apio raw "iceprog A1-test.bin"
init..
cdone: high
reset..
cdone: low
flash ID: 0x20 0xBA 0x16 0x10 0x00 0x00 0x23 0x54 0x82 0x46 0x13 0x00 0x47 0x00 0x08 0x19 0x01 0x16 0xA5 0xC9
file size: 32220
erase 64kB sector at 0x000000..
programming..
reading..
VERIFY OK
cdone: high
Bye.
```

¡Funciona! Posiblemente porque al borrar, en realidad, se lee lo que ya hay y se borra la eeprom de usuario, pero el resto de configuración sigue igual. Habría que probar con un chip que viene directamente de fábrica

En cualquier caso, lo que sería muy interesa es conseguir obtener el fichero original a partir del de configuración

Desde Icestudio no se puede grabar, porque dice que "IceZum Alhambra NO conectada". Claro, al haber cambiado la cadena no la detecta. La volvemos a su estado original grabando la imagen original. Para ello hay que usar el parámetro flash_raw=true en el fichero de configuración:

```
vendor_id=0x0403	# Vendor ID
product_id=0x6010 	# Product ID
flash_raw=true
filename="eeprom_A1-orig.bin"
```

Y ahora grabamos:

```
$ ./ftdi-eeprom --flash-eeprom Alhambra1.conf 

FTDI eeprom generator v0.17
(c) Intra2net AG and the libftdi developers <opensource@intra2net.com>
FTDI read eeprom: 0
EEPROM size: 256
Used eeprom space: 238 bytes
Flashing raw eeprom from file eeprom_A1-orig.bin (256 bytes)
FTDI write eeprom: 0
FTDI close: 0
```

Y repueramos el estado original:

```
$ apio system --lsftdi
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: Mareldem, Description: IceZUM Alhambra v1.1 - B02-059
```

Ahora desde icestudio ya graba bien :-)

He estado haciendo Ingeniería inversa y el fichero de configuración que obtengo para la Icezum Alhambra es:

```
vendor_id=0x0403
product_id=0x6010
self_powered=false
remote_wakeup=false
in_is_isochronous=false
out_is_isochronous=false
suspend_pull_downs=false
use_serial=false
change_usb_version=false
usb_version=4369
max_power=500
manufacturer="Mareldem"
product="IceZUM Alhambra v1.1 - B02-059"
serial="test"
eeprom_type=0x0056
high_current=false
invert_rxd=false
invert_txd=false
invert_rts=false
invert_cts=false
invert_dtr=false
invert_dsr=false
invert_dcd=false
invert_ri=false
cha_type=FIFO
chb_type=UART
cha_vcp=false
chb_vcp=true
chc_vcp=false
chd_vcp=false
cha_rs485=false
chb_rs485=false
chc_rs485=false
chd_rs485=false
```

## Sábado 11-Mayo-2019

### FTDI-eeprom

Ya lo tengo documentado en el repo de la icezum Alhambra:

https://github.com/FPGAwars/icezum/tree/master/ftdi-eeprom

Y también en el de la Alhambra 2:

https://github.com/FPGAwars/Alhambra-II-FPGA/tree/master/ftdi-eeprom

En la carpeta de icewin, en este repo, he dejado la versión modificada del ftdi-eeprom para obtener los valores del fichero de configuración, por si en el futuro se quieren hacer más pruebas. De momento el tema de la eeprom se queda cerrado

### System-tools

Seguimos con las systems tools. El objetivo es hacer una ñapa para conseguir compilar las bibliotecas para windows

Borramos y comenzamos de nuevo...

```
$ bash clean.sh windows_amd64
$ bash build.sh windows_amd64
```

Sale el error.... Voy a mirar en el directorio de buils a ver qué ha generado...

Perfecto, ahí está el ejecutable: ~/develop/charliva/tools-system/_builds/build_windows_amd64/libusb-1.0.22/examples$

No tiene extensión .exe y el error se produce porque no lo encuentra con extensión

La ñapa la he hecho en el compile_lsusb.sh, al final:

Cambio:

```
cp examples/lsusb$EXE $PACKAGE_DIR/$NAME/bin/lsusb$EXE
```

por

```
cp examples/lsusb$EXE $PACKAGE_DIR/$NAME/bin/lsusb$EXE
```

Bueno, he tenido que tocar algunas cosas más, pero el lsusb.exe ya lo genera bien. Ahora da el error con el lsftdi.exe:

```
Testing examples/lsftdi.exe file
------------------------------
examples/lsftdi.exe: cannot open `examples/lsftdi.exe' (No such file or directory)
------------------------------
- 1. File exists [FAILED]
```

Este problema es más complejo... El fallo no es por el lsftdi, sino que hay errores de compilación previos. Parece que la nueva libftdi con el gcc 7 de windows da guerra....

Otra opción sería instalar el gcc-8 y probar:

https://askubuntu.com/questions/1028601/install-gcc-8-only-on-ubuntu-18-04

## Lunes 13-Mayo-2019

### System tools

Jesús ha sacado la release 1.1.1-beta de las system tools: https://github.com/FPGAwars/tools-system/releases/tag/v1.1.1-beta

Voy a hacer la prueba para Linux:

OK. lsftdi va perfecto. También ftdi_eeprom. He creado un archivo de configuración genérico para leer cualquier ftdi: icestick, Alhambras, etc...

```
$ ./ftdi_eeprom --read-eeprom ftdi.conf

FTDI eeprom generator v0.17
(c) Intra2net AG and the libftdi developers <opensource@intra2net.com>
FTDI read eeprom: 0
EEPROM size: 256
FTDI close: 0

$ ./lsftdi 
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: Mareldem, Description: Alhambra II v1.0 - P01-004
```

Vamos a por windows! FUNCIONA!!!!

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-12.png)

Pruebas de Carlos en MAC: ¡¡FUNCIONA!!

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-13.png)

Faltan las pruebas de la gente de la lista, pero por mi parte ya se podría sacar una versión estable de system-tools para usarla desde apio

## Martes 14-Mayo-2019

Pruebas de la gente. Ximo, demócrito y Jose Pico: todo ok. Herramienta validada

* Ximo

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-14.jpg)

* Demócrito

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-15.png)

* Jose Pico

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-16.png)

* Eladio: 

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-18.jpg)

* Leo: Le sale un error

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-17.png)

ftdi_usb_get_strings failed: -7 (libusb_get_string_descriptor_ascii() failed)

El error -7 de la función libusb_get_string_descriptor_ascii() se puede ver aquí:

https://www.intra2net.com/en/developer/libftdi/documentation/group__libftdi.html#ga17e8eae09e58bd3bfeeab8decfce7fd9

```
-7	get product manufacturer failed 
```

No es el error que daba antes. El dispositivo lo ha abierto correctamente, sin embargo no ha sido capaz de obtener su cadena de identficación. Este bug no está relacionado con los duplicados. Además dice que el número de dispositivos encontrados es 1. Es otro bug diferente. Hay que investigarlo y saber maś del contexto

## Martes 15-Mayo-2019

Jesús acaba de liberar la versión de las system tools 1.1.1 de apio! Vamos a probarlo:

* Actualización:

```
$ apio install system
Installing system package:
Download tools-system-linux_x86_64-1.1.1.tar.gz
Downloading  [####################################]  100%
Unpacking  [####################################]  100%
Package 'system' has been successfully installed!

$ apio system --lsftdi
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: Mareldem, Description: Alhambra II v1.0 - P01-005

$ apio raw "ftdi_eeprom --read-eeprom Alhambra2.conf"

FTDI eeprom generator v0.17
(c) Intra2net AG and the libftdi developers <opensource@intra2net.com>
FTDI read eeprom: 0
EEPROM size: 256
FTDI close: 0
```

Tengo pendiente probarlo en Windows (hoy no estoy en la uni y no tengo aquí el ordenador)

He actualizado las instrucciones de la Alhambra-II, usando el ftdi_eeprom de apio:

https://github.com/FPGAwars/Alhambra-II-FPGA/tree/master/ftdi-eeprom
https://github.com/FPGAwars/icezum/tree/master/ftdi-eeprom

Correo enviado a la lista solicitando más pruebas. Estas son las mías en Linux:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-19.png)

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-20.png)

### Toolchain-icestorm

Carlos acaba de preparar una versión nueva de los scripts de compilación:

https://github.com/cavearr/toolchain-icestorm

¡Vamos a probarlos!

#### Linux-64

```
obijuan@Dagobah:~/develop/charliva/toolchain-icestorm$ bash build.sh linux_x86_64
...
```
OK! Ha compilado todo bien. Algunas pruebas:

* Leer el identificador del chip de la A1:
```
obijuan@Dagobah:~/develop/charliva/toolchain-icestorm/_packages/build_linux_x86_64/toolchain-icestorm/bin$ ./iceprog -t
init..
cdone: high
reset..
cdone: low
flash ID: 0x20 0xBA 0x16 0x10 0x00 0x00 0x23 0x54 0x82 0x46 0x13 0x00 0x47 0x00 0x08 0x19 0x01 0x16 0xA5 0xC9
cdone: high
Bye.
```

* Leer el id del chip de la A2:

```
obijuan@Dagobah:~/develop/charliva/toolchain-icestorm/_packages/build_linux_x86_64/toolchain-icestorm/bin$ ./iceprog -t
init..
cdone: high
reset..
cdone: low
flash ID: 0xEF 0x40 0x16 0x00
cdone: high
Bye.
```

* Carga de un bitstream:

```
$ ./iceprog A2-user-test.bin 
init..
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
```

* Versión de Yosys:

```
Yosys 0.8 (Apio build) (git sha1 39aed10, gcc 7.4.0-1ubuntu1~18.04 -fPIC -Os)
```

La que había antes era:

```
Yosys 0.8 (Apio build) (git sha1 40e220b, gcc 4.8.4-2ubuntu1~14.04.3 -fPIC -Os)
```

* Arachne:

```
obijuan@Dagobah:~/develop/charliva/toolchain-icestorm/_packages/build_linux_x86_64/toolchain-icestorm/bin$ ./arachne-pnr -v
arachne-pnr 0.1+ (git sha1 39aed10, g++ 7.4.0-1ubuntu1~18.04 -O2)
```

obijuan@Dagobah:~/develop/charliva/toolchain-icestorm/_packages/build_linux_x86_64/toolchain-icestorm/bin$ apio raw "arachne-pnr -v"
arachne-pnr 0.1+ (git sha1 40e220b, g++ 4.8.4-2ubuntu1~14.04.3 -O2)

Para probar a sintetizar con la nueva versión, he copiado todos los ejecutables en .apio/packages/toolchain-icestorm. Al ejecutar apio toma esas nuevas versiones:

```
$ apio raw yosys
Yosys 0.8 (Apio build) (git sha1 39aed10, gcc 7.4.0-1ubuntu1~18.04 -fPIC -Os)
```

Mejora para las pruebas lo he copiado directamente en la carpeta de icestudio:

```
/home/obijuan/.icestudio/apio/packages/toolchain-icestorm
```
He sintetizado y cargado un par de diseños y todo ok

#### Windows-64

Cross-compilando para windows:

```
obijuan@Dagobah:~/develop/charliva/toolchain-icestorm$ bash build.sh windows_amd64
...
```
OK! Todos los paquetes se han generado correctamente. No los puedo probar hoy porque no tengo máquina windows aquí

#### Resto de plataformas

```
obijuan@Dagobah:~/develop/charliva/toolchain-icestorm$ bash build.sh linux_i686
...
```
OK!

```
obijuan@Dagobah:~/develop/charliva/toolchain-icestorm$ bash build.sh linux_armv7l
...
```
OK!

```
obijuan@Dagobah:~/develop/charliva/toolchain-icestorm$ bash build.sh linux_aarch64
...
```
OK!

```
obijuan@Dagobah:~/develop/charliva/toolchain-icestorm$ bash build.sh windows_x86
...
```
OK!

## Martes 16-Mayo-2019

### System-tools

* **Demócrito**:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-21.png)

Tiene las system-tools de apio funcionando al 100% en su windows!.  ¡¡¡uuuuueeeeee!!

* Jose Picó:

Las pruebas importantes le función. La eeprom no porque no le reconoce apio raw

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-22.png)  
![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-23.png)
 
No aporta información sobre la versión de apio, pero el problema casi seguro es que no se ha actualizado a la última versión

Hoy he podido hacer pruebas en el ordenador Windows de la Uni:

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-05-06-icewindows/test-24.png)

Todo OK! :-)

### Toolchain-icestorm

Acabo de probar el iceprog en windows, en el usb que no funcionab, y ha cargado. Lo único es que, joder, va mucho más lento que en windows.... en fin... Al menos funciona

## Martes 22-Mayo-2019

Ayer ya se sacó la versión final de las toolchain-icestorm. Para que funcione en Icestudio simplemente hay que actualizar la toolchain. Eladio lo ha probado desde Windows, y le ha funcionado perfectamente!!!

En la lista han reportado que funciona bien Demócrito y Jose Picó.  A Eladio también le ha funcionado perfectamente

¡Bien! Lo he probado en el windows de la uni y todo OK!!!!  :-)

Esto log, lo damos por terminado, salvo que aparezcan problemas. Ya por fin, tenemos icestudio funcionando al 100% en las máquinas windows. Esto es un gran avance!!

## Créditos y agradecimientos

* **Jesús Arroyo**: Generación de lsusb, lsftdi y iceprog con libftdi-1.2 y libusb-1.0.23-rc para realizar las pruebas. ¡Gracias!
* **Eladio Delagado**: Pruebas en máquinas windows. ¡Gracias!
* **Carlos (charli)**: Pruebas en windows 10 y actualización de la toolchain a libtfi-1.4 y libusb-1.0.22. ¡Gracias! :-)
* **Demócrito**: Pruebas en Windows 10. ¡Gracias!
* **Ximo Catala**: Pruebas en Windows 7 y Windows 10. ¡Gracias!
* **Anunez**: Pruebas en windows 10. ¡Gracias!
* **Leo**: Pruebas en winwos 10. ¡Gracias!