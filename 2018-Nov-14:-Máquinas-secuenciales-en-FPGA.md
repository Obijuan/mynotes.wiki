## Introducción

Notas sobre el desarrollo de la teroría de máquinas secuenciales en FPGA

* **Retraso** (D): Parámetro definido como el número de tics desde que una máquina arranca hasta que aparece el tic de done. Como referencia: el retraso de un biestable D del sistema es 1. El retraso de un circuito combinacional es 0. El retraso de 2 biestables D encadenados es 2. El retraso de dos circuitos combinacionales encadenados es 0

## Componentes fundamentales

### Detector de flancos de subida

* **Descripción**: Produce un "tic" cuando llega un flanco de subida
* **Retraso**: 0.  Sorprendentemente. En realidad, el flanco de baja sí está retraso, pero el flanco de subida de la salida llega exactamente a la vez que el de entrada 

#### Diagrama de bloques

Este componente está creado a partir de un **biestable D** del sistema y **puertas lógicas**. Vemos que existe un **camino de retraso 0** desde la entrada a la salida, por lo que su **retraso es 0**

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/rising-edge-tic-05.png)

#### Recursos gastados

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/rising-edge-tic-06.png)

* **Flip-flips**: 1
* **LUTs**: 2
* **PLBs**: 1
* **BRAMs**: 0

#### Medida 1

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/rising-edge-tic-02.png)
![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/rising-edge-tic-01.png)

#### Medida 2

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/rising-edge-tic-03.png)
![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/rising-edge-tic-04.png)

## Máquinas

Definimos una **máquina** como un circuito que es capaz de ejecutar una **serie de acciones** de manera **secuencial**: secuencia de luces, notas, instrucciones, etc... Todas las máquinas tienen **dos estados**: **Apagadas** o **funcionando**. Tienen una **entrada de start** para arrancar, ejecutar sus instrucciones y emitir un **tic de done** al terminar. El estado de la máquina (apagada/funcionando) también es accesible a través de su salida **Busy**

Si la máquina **ejecuta** instrucciones, es un **procesador**. Si toca **notas**, es un **reproductor**. Si muestra una secuencia en los leds es un **secuenciador**. Si muestra caracteres en un display es un **controlador**. Pero la esencia de todas esas máquinas es la misma: circuitos que ejecutan acciones de forma **secuencial*

### Clasificación de máquinas

Las máquinas se pueden clasificar de infinitas formas. Empezaremos clasificándolas por el número de acciones internas que realiza

#### Acciones realizadas

En general, una máquia que arranca realizará **N acciones** secuenciales, una detrás de otra, y finalizará. Pero puede ocurrir que sólo realice **una única acciónn**: en ese caso se trata de una **máquina básica**. Por ejemplo un temporizador. Lo único que hace es esperar: Se arranca y se espera hasta que termine. No hace nada más.

Las **máquinas básicas** tienen **una entrada**: start, y **dos salidas**: done (tic) y busy


### Operaciones con máquinas

Las máquinas se combinan entre ellas mediante tres operaciones


# Créditos

* Dibujo engranajes. By GitHub - https://github.com/github/octicons, MIT, https://commons.wikimedia.org/w/index.php?curid=33440388
