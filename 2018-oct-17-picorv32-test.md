## Log

A raiz de [esta issue](https://github.com/cliffordwolf/picorv32/issues/92) en el repo de picorv32 de clifford (que el propio clifford ha puesto en twitter), voy a intentar poner en march el picorv.  Primero probaré bien en la tinyfpga o la lattice breakout y cuando funcione probaré en la Alhambra II

* **Punto de partida**: Readme del repo de clifford del picorv32: https://github.com/cliffordwolf/picorv32/blob/master/README.md

### Toolchain de Riscv

Lo primero es tener la toolchain (software) compilada y lista. Las instrucciones están aquí: https://github.com/cliffordwolf/picorv32/blob/master/README.md#building-a-pure-rv32i-toolchain

He hecho un clon del repositorio del picorv32 y desde su directorio raiz estoy probando el primer comando (que está tardando muchísimo!!!!)

```
$ make download-tools
```
**OK**: ha terminado y parece que va. Siguiente paso:

```
$ make -j$(nproc) build-tools
```
Ha dado un mensaje de error, pero no está claro qué ha fallado...

```
make[5]: Leaving directory '/home/obijuan/develop/picorv32/riscv-gnu-toolchain-riscv32i/build/build-binutils-newlib/readline'
config.status: executing libtool commands
config.status: executing default-1 commands
config.status: creating po/POTFILES
config.status: creating po/Makefile
make[4]: Leaving directory '/home/obijuan/develop/picorv32/riscv-gnu-toolchain-riscv32i/build/build-binutils-newlib'
Makefile:848: recipe for target 'all' failed
make[3]: *** [all] Error 2
make[3]: Leaving directory '/home/obijuan/develop/picorv32/riscv-gnu-toolchain-riscv32i/build/build-binutils-newlib'
Makefile:375: recipe for target 'stamps/build-binutils-newlib' failed
make[2]: *** [stamps/build-binutils-newlib] Error 2
make[2]: Leaving directory '/home/obijuan/develop/picorv32/riscv-gnu-toolchain-riscv32i/build'
Makefile:154: recipe for target 'build-riscv32i-tools-bh' failed
make[1]: *** [build-riscv32i-tools-bh] Error 2
make[1]: Leaving directory '/home/obijuan/develop/picorv32'
Makefile:160: recipe for target 'build-tools' failed
make: *** [build-tools] Error 2
```

Ha compilado y creado cosas... pero ha dado ese fallo... yo sigo adelante a ver qué pasa...

```
sudo apt-get install autoconf automake autotools-dev curl libmpc-dev \
        libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo \
        gperf libtool patchutils bc zlib1g-dev git libexpat1-dev
```
**OK**.

```
# Ubuntu packages needed:
sudo apt-get install autoconf automake autotools-dev curl libmpc-dev \
        libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo \
    gperf libtool patchutils bc zlib1g-dev git libexpat1-dev

sudo mkdir /opt/riscv32i
sudo chown $USER /opt/riscv32i

git clone https://github.com/riscv/riscv-gnu-toolchain riscv-gnu-toolchain-rv32i
cd riscv-gnu-toolchain-rv32i
git checkout c3ad555
```
Todo **ok**...

```
git submodule update --init --recursive
```
...Esto está tardando media vida...

**OK** ¡Madre mía....! ¡Media vida!

```
mkdir build; cd build
../configure --with-arch=rv32i --prefix=/opt/riscv32i
make -j$(nproc)
```

**FIN!**. Madre mía... pero parece que todo ha ido ok. Ahora voy a intentar compilar el firmware de ejemplo

### Instalación de icestorm

Puedo usar apio... pero voy a compilar las herramientas de icestorm primero. Sigo las instrucciones de aquí: http://www.clifford.at/icestorm/

* Prerrequisitos:

```
sudo apt-get install build-essential clang bison flex libreadline-dev gawk tcl-dev libffi-dev git mercurial graphviz                        xdot pkg-config python python3 libftdi-dev
```
**OK**

* Icestorm:
```
git clone https://github.com/cliffordwolf/icestorm.git icestorm
cd icestorm
make -j$(nproc)
sudo make install
```

**OK**

* Arachne:

```
git clone https://github.com/cseed/arachne-pnr.git arachne-pnr
cd arachne-pnr
make -j$(nproc)
sudo make install
```
**OK**

* Yosys:

```
git clone https://github.com/cliffordwolf/yosys.git yosys
cd yosys
make -j$(nproc)
sudo make install
```

**ok**

### Compilación del firmaware

Vamos a por la compilación del firmaware. Hay instrucciones en el readme de aqui: https://github.com/cliffordwolf/picorv32/tree/master/picosoc

Desde el directorio: picorv32/picosoc ejecuto:

```
make hx8kdemo_fw.elf
riscv32-unknown-elf-gcc -DHX8KDEMO -march=rv32imc -Wl,-Bstatic,-T,sections.lds,--strip-debug -ffreestanding -nostdlib -o hx8kdemo_fw.elf start.s firmware.c
make: riscv32-unknown-elf-gcc: Command not found
Makefile:37: recipe for target 'hx8kdemo_fw.elf' failed
make: *** [hx8kdemo_fw.elf] Error 127
```
El error es debido a que la toolchain NO está en el path...

Si ejecuto la salida del make directamente desde consola, añadiendo el path, parece que sí va...

```
/opt/riscv32i/bin/riscv32-unknown-elf-gcc -DHX8KDEMO -march=rv32imc -Wl,-Bstatic,-T,sections.lds,--strip-debug -ffreestanding -nostdlib -o hx8kdemo_fw.elf start.s firmware.c
```
**OK**! Se me ha generado el hx8kdemo_fw.elf!!!!

* Lo añadimos al path con esto:

```
export PATH=$PATH:/opt/riscv32i/bin/
```

Y si ahora se hace el make ya funciona bien:

```
make hx8kdemo_fw.elf
```

**OK**!!

Ahora ya puedo hacer el proceso completo, que según indican en el readme es el objetivo **hx8kprog**

```
$ make hx8kprog
yosys -ql hx8kdemo.log -p 'synth_ice40 -top hx8kdemo -blif hx8kdemo.blif' hx8kdemo.v spimemio.v simpleuart.v picosoc.v ../picorv32.v
arachne-pnr -d 8k -o hx8kdemo.asc -p hx8kdemo.pcf hx8kdemo.blif
...
...
...
iceprog hx8kdemo.bin
init..
Can't find iCE FTDI USB device (vendor_id 0x0403, device_id 0x6010 or 0x6014).
ABORT.
Makefile:30: recipe for target 'hx8kprog' failed
make: *** [hx8kprog] Error 2
```
Falla al final porque.... **Aquí no tengo la placa!!!!!****

**PENDIENTE**

### Probando picosoc en la TinyFPGA

Las indicaciones de Luke están aquí:

https://discourse.tinyfpga.com/t/riscv-example-project-on-tinyfpga-bx/451

Voy al directorio: TinyFPGA-BX/examples/picosoc, conecto la TinyFPGA y ejecuto:

```
$ make upload
yosys -ql hardware.log -p 'synth_ice40 -top hardware -blif hardware.blif' hardware.v spimemio.v simpleuart.v picosoc.v picorv32.v
arachne-pnr -d 8k -P cm81 -o hardware.asc -p hardware.pcf hardware.blif
...
...
...
fatal error: failed to route
Makefile:10: recipe for target 'hardware.asc' failed
make: *** [hardware.asc] Error 1
```
**FALLA!!!**
¡Mierda! Ha fallado el rutado!!!!! what!!!!!!

Prueba con el firmware. No olvidar el path:

```
export PATH=$PATH:/opt/riscv32i/bin/
```

```
$ make firmware.bin
```

**OK**. El firmware sin problemas...

***CONSEGUIDO!!!!!!*****  Lo he conseguido con apio!!!!!!!!! la hostia!!!!!!!!!!!!!!!!

# Jueves, Oct-18-2018

Ya tengo lo **breakboard**! La he puesto en marcha con Icestudio: OK! (**NOTA**: Creo que los LEDs están con los pesos cambiados. Lo confirmaré más adelante...)

## Probando en la breakboard

* Voy a bajar el proyecto picosoc de nuevo, desde 0: **OK**. He borrado los ficheros relacionados con la icebreaker
* Limpiamos el proyecto:

```
obijuan@Dagobah:~/develop/picorv32/picosoc$ make clean
rm -f testbench.vvp testbench.vcd spiflash_tb.vvp spiflash_tb.vcd
rm -f hx8kdemo_fw.elf hx8kdemo_fw.hex hx8kdemo_fw.bin cmos.log
rm -f icebreaker_fw.elf icebreaker_fw.hex icebreaker_fw.bin
rm -f hx8kdemo.blif hx8kdemo.log hx8kdemo.asc hx8kdemo.rpt hx8kdemo.bin
rm -f hx8kdemo_syn.v hx8kdemo_syn_tb.vvp hx8kdemo_tb.vvp
rm -f icebreaker.json icebreaker.log icebreaker.asc icebreaker.rpt icebreaker.bin
rm -f icebreaker_syn.v icebreaker_syn_tb.vvp icebreaker_tb.vvp
```

* He hecho un poco más simple el makefile, eliminado lo que no se necesita:

```makefile
# ---- iCE40 HX8K Breakout Board ----

hx8kdemo.blif: hx8kdemo.v spimemio.v simpleuart.v picosoc.v ../picorv32.v
	yosys -ql hx8kdemo.log -p 'synth_ice40 -top hx8kdemo -blif hx8kdemo.blif' $^

hx8kdemo.asc: hx8kdemo.pcf hx8kdemo.blif
	arachne-pnr -d 8k -o hx8kdemo.asc -p hx8kdemo.pcf hx8kdemo.blif

hx8kdemo.bin: hx8kdemo.asc
	icetime -d hx8k -c 12 -mtr hx8kdemo.rpt hx8kdemo.asc
	icepack hx8kdemo.asc hx8kdemo.bin

hx8kprog: hx8kdemo.bin hx8kdemo_fw.bin
	iceprog hx8kdemo.bin
	iceprog -o 1M hx8kdemo_fw.bin

hx8kprog_fw: hx8kdemo_fw.bin
	iceprog -o 1M hx8kdemo_fw.bin

hx8kdemo_fw.elf: sections.lds start.s firmware.c
	riscv32-unknown-elf-gcc -DHX8KDEMO -march=rv32imc -Wl,-Bstatic,-T,sections.lds,--strip-debug -ffreestanding -nostdlib -o hx8kdemo_fw.elf start.s firmware.c

hx8kdemo_fw.hex: hx8kdemo_fw.elf
	riscv32-unknown-elf-objcopy -O verilog hx8kdemo_fw.elf hx8kdemo_fw.hex

hx8kdemo_fw.bin: hx8kdemo_fw.elf
	riscv32-unknown-elf-objcopy -O binary hx8kdemo_fw.elf hx8kdemo_fw.bin

# ---- Clean ----

clean:
	rm -f testbench.vvp testbench.vcd spiflash_tb.vvp spiflash_tb.vcd
	rm -f hx8kdemo_fw.elf hx8kdemo_fw.hex hx8kdemo_fw.bin cmos.log
	rm -f icebreaker_fw.elf icebreaker_fw.hex icebreaker_fw.bin
	rm -f hx8kdemo.blif hx8kdemo.log hx8kdemo.asc hx8kdemo.rpt hx8kdemo.bin
	rm -f hx8kdemo_syn.v hx8kdemo_syn_tb.vvp hx8kdemo_tb.vvp
	rm -f icebreaker.json icebreaker.log icebreaker.asc icebreaker.rpt icebreaker.bin
	rm -f icebreaker_syn.v icebreaker_syn_tb.vvp icebreaker_tb.vvp

.PHONY: spiflash_tb clean
.PHONY: hx8kprog hx8kprog_fw hx8ksim hx8ksynsim
.PHONY: icebprog icebprog_fw icebsim icebsynsim
```

* **Añadimos el path** con la toolchain del riscv: 

```bash
export PATH=$PATH:/opt/riscv32i/bin/
```

* **Sintetizamos** el proyecto:

```
$ make hx8kdemo.bin
...
...
...
write_txt hx8kdemo.asc...
icetime -d hx8k -c 12 -mtr hx8kdemo.rpt hx8kdemo.asc
// Reading input .asc file..
// Reading 8k chipdb file..
// Creating timing netlist..
// Timing estimate: 33.19 ns (30.13 MHz)
// Checking 83.33 ns (12.00 MHz) clock constraint: PASSED.
icepack hx8kdemo.asc hx8kdemo.bin
```
* **ok!!**. Todo sintetizado!!!!!!!
* Compilamos el firmware:

```
make hx8kdemo_fw.bin
```
* Ahora lo cargamos todos en la Breakout:

```
$ make hx8kprog
iceprog hx8kdemo.bin
init..
cdone: high
reset..
cdone: low
flash ID: 0x20 0xBA 0x16 0x10 0x00 0x00 0x23 0x12 0x42 0x18 0x14 0x00 0x58 0x00 0x18 0x03 0x11 0x11 0xA3 0xF8
file size: 135100
erase 64kB sector at 0x000000..
erase 64kB sector at 0x010000..
erase 64kB sector at 0x020000..
programming..
reading..
VERIFY OK
cdone: high
Bye.
iceprog -o 1M hx8kdemo_fw.bin
init..
cdone: high
reset..
cdone: low
flash ID: 0x20 0xBA 0x16 0x10 0x00 0x00 0x23 0x12 0x42 0x18 0x14 0x00 0x58 0x00 0x18 0x03 0x11 0x11 0xA3 0xF8
file size: 5656
erase 64kB sector at 0x100000..
programming..
reading..
VERIFY OK
cdone: high
Bye.
```

*  **¡¡Ha cargado!!**. Todos los LEDs se ponen a parpadear a frecuencia baja (periodo mayor a 1seg).
* Voy a poner en marcha las comunicaciones serie... Parece que el dispositivo serie es **/dev/ttyUSB1**... SIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII. Velocidad: 115200 Baudios!
* JODER!!! **FUNCIONA!!!!!** DIOS!!!!!!. Veo la información en la terminal!!!!!

* Voy a probar a quitar los pines de debug... para simplificar el fichero **hx8kdemo.v**, y lo volvemos a sintetizar:

```
$ time make hx8kdemo.bin
// Timing estimate: 36.45 ns (27.43 MHz)
// Checking 83.33 ns (12.00 MHz) clock constraint: PASSED.
icepack hx8kdemo.asc hx8kdemo.bin

real	2m24,277s
user	2m23,519s
sys	0m0,680s
```
* Grabamos y probamos...

```
$ make hx8kprog
```
**OK!!!!!!**

### Simplificando en la breakboard

Voy a intentar eliminar todos los cables de la flash no usados, para dejar lo mínimo, y comprobar si funciona...

* Ha fallado:

```
fatal error: failed to route
Makefile:11: recipe for target 'hx8kdemo.asc' failed
make: *** [hx8kdemo.asc] Error 1
```

Tengo que averiguar por qué pasa esto... Al sintetizar aparece un warning... que tal vez esté relacionado:

```
Warning: Wire hx8kdemo.\soc.spimemio.xfer.flash_io3_di is used but has no driver.
Warning: Wire hx8kdemo.\soc.spimemio.xfer.flash_io2_di is used but has no driver
```
* Joder.... ahora sí ha pasado.... creo que es un poco aleatorio... bueno... voy a seguir simplificando....
* Acabo de eliminar los pines **flash_io2** y **flash_io3** de todos los verilog... y vuelvo a sintetizar... a ver si hay suerte...

**SIIIIII!!!!!** Genial!!!!!
* Lo siguiente será migrarlo a la Alhambra II... antes voy a hacer un make clean y sintetizarlo de nuevo a ver si va bien....

```
$ make clean
$ make hx8kprog
```

* **SIIII!!!!** Funciona!!!. Algunos datos para estadísticas:

```
place...
  initial wire length = 113022
  at iteration #50: temp = 12.916, wire length = 101666
  at iteration #100: temp = 7.34662, wire length = 75944
  at iteration #150: temp = 3.96982, wire length = 50800
  at iteration #200: temp = 1.74722, wire length = 35111
  at iteration #250: temp = 0.120383, wire length = 26272
  at iteration #300: temp = 2.68463e-06, wire length = 25715
  final wire length = 25690

After placement:
PIOs       17 / 206
PLBs       869 / 960
BRAMs      6 / 32
```

## Probando picosoc en la Alhambra II

* Copio el proyecto anterior en este directorio: ~/develop/FPGAwars/Alhambra-II-FPGA/examples/picorv32/picosoc$
* Elimino ficheros que no son necesarios. Los ficheros que tenemos son:

```
$ ls -l
total 168
-rw-r--r-- 1 obijuan obijuan 14358 oct 17 15:44 firmware.c
-rw-r--r-- 1 obijuan obijuan   836 oct 17 15:44 hx8kdemo.pcf
-rw-r--r-- 1 obijuan obijuan  3232 oct 18 08:32 hx8kdemo.v
-rw-r--r-- 1 obijuan obijuan  1608 oct 18 08:39 Makefile
-rw-r--r-- 1 obijuan obijuan 92469 oct 18 08:01 picorv32.v
-rw-r--r-- 1 obijuan obijuan  6623 oct 18 08:42 picosoc.v
-rw-r--r-- 1 obijuan obijuan  2410 oct 17 15:44 sections.lds
-rw-r--r-- 1 obijuan obijuan  3514 oct 17 15:44 simpleuart.v
-rw-r--r-- 1 obijuan obijuan  8548 oct 18 08:00 spiflash.v
-rw-r--r-- 1 obijuan obijuan 13476 oct 18 08:50 spimemio.v
-rw-r--r-- 1 obijuan obijuan  2431 oct 17 15:44 start.s

```

* Antes de hacerlo con apio, voy a intentar hacer con el mismo makefile... necesito saber los parámetros que se le pasan a la A2. Los voy a leer desde icestudio con la nueva opción de view output:

```
yosys -p "synth_ice40 -blif hardware.blif" -q main.v
Warning: Wire main.\vce1443.vbd6086.rst is used but has no driver.
arachne-pnr -d 8k -P tq144:4k -p main.pcf -o hardware.asc -q hardware.blif
```

Lo voy a poner en el makefile...

OK. He modificado el makefile y el fichero de restricciones... Sintetizamos!

```
$make hx8kdemo.bin
...
...
  pass 17, 1 shared.
  pass 18, 0 shared.

After routing:
span_4     12512 / 29696
span_12    2209 / 5632

  route time 41.25s
write_txt hx8kdemo.asc...
icetime -d hx8k -c 12 -mtr hx8kdemo.rpt hx8kdemo.asc
// Reading input .asc file..
// Reading 8k chipdb file..
// Creating timing netlist..
// Timing estimate: 33.53 ns (29.82 MHz)
// Checking 83.33 ns (12.00 MHz) clock constraint: PASSED.
icepack hx8kdemo.asc hx8kdemo.bin
```

* **SIII!!!!** Joder... ha sintetizado!!!!!!
* Joder... mierda... no ha ido.... el led de cfg se queda encendido... y ningún led se enciende... tampoco sale nada por el puerto serie.... Algo no está bien... me cago en to.....
* La síntesis, firmware y carga con **make hx8kprog** va bien... pero nero no ejecuta.... joder!
* ¡¡¡¡¡¡FUNCIONA!!!!!!! sIIIIIIIIIIIIIIIIIIIIIIIIIII!!!! Joder!!! El miso y mosi están cambiados!!!!!!!!!
* Subida la configuración actual a github: https://github.com/FPGAwars/Alhambra-II-FPGA/tree/master/examples/picorv32/picosoc

### Alhambra-II y Apio

El siguiente paso es lograr sintetizarlo todo con apio... vamos a ellos!!!

* He añadido el prefijo **/opt/riscv32i/bin/** a las llamadas al gcc en el makefile, para no tener que estar exportando el path... ¡Funciona!
* Invocamos apio con el comando:

```
$ apio build -v
...
...
After routing:
span_4     12777 / 29696
span_12    2228 / 5632

route time 37.72s
write_txt hardware.asc...
icepack hardware.asc hardware.bin
======================== [SUCCESS] Took 145.31 seconds
```

* **¡Ha sintetizado!!!**.  Tengo generado el hardware.bin!!!!.... Lo cargamos a ver....

```
$ apio upload -v
```
* ¡¡Funciona!!!!!!!! Como ya estaba cargado el firmware... va bien... Ahora tengo que cargar el firmaware de manera independiente...

```
$ make hx8kprog_fw
```
* **Perfecto!!!!!!** :-)

* He modificado el .pcf para usar solo lo que tiene el picosoc, y focalizarse en las conexiones. **OK**... ¡¡Funciona!!!











