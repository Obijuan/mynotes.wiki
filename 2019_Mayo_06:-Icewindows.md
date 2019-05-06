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


 