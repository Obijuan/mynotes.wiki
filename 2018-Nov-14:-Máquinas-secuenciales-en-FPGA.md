## Introducción

Notas sobre el desarrollo de la teoría de máquinas secuenciales en FPGA

* **Retraso** (D): Parámetro definido como el número de tics desde que una máquina arranca hasta que aparece el tic de done. Como referencia: el retraso de un biestable D del sistema es 1. El retraso de un circuito combinacional es 0. El retraso de 2 biestables D encadenados es 2. El retraso de dos circuitos combinacionales encadenados es 0

## Componentes fundamentales

### Detector de flancos de subida

* **Descripción**: Produce un "tic" cuando llega un flanco de subida
* **Retraso**: 0.  Sorprendentemente. En realidad, el flanco de baja sí está retraso, pero el flanco de subida de la salida llega exactamente a la vez que el de entrada 

#### Diagrama de bloques

Este componente está creado a partir de un **biestable D** del sistema y **puertas lógicas**. Vemos que existe un **camino de retraso 0** desde la entrada a la salida, por lo que su **retraso es 0**

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/rising-edge-tic-05.png)

#### Código verilog

```verilog
reg q = 0;

always @(posedge clk)
  q <= i;
  
assign o = (~q & i);  

```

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

### Detector de flancos de bajada

* **Descripción**: Produce un "tic" cuando llega un flanco de bajada
* **Retraso**: 0.  El flanco de subida del tic se produce a la vez que el flanco de bajada de la señal de entrada

#### Diagrama de bloques

Este componente está creado a partir de un **biestable D** del sistema y **puertas lógicas**. Vemos que existe un **camino de retraso 0** desde la entrada a la salida, por lo que su **retraso es 0**

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/Detector-bajada/falling-edge-02.png)

#### Código verilog

```verilog
reg q = 0;

always @(posedge clk)
  q <= i;
  
assign o = (q & ~i); 
```

#### Recursos gastados

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/Detector-bajada/falling-edge-03.png)

| Recurso    | Usado | Total | Descripción |
|------------|-------|-------|-------------|
| FFs        | 1     | 1280  | Biestables  |
| LUTs       | 2     | 1280  | Tablas combinacionales |
| PIOs       | 7     | 96    | Bloques de entrada/salida |
| PLBs       | 1     | 160   | Bloques lógicos |
| BRAMs      | 0     | 16    | Bloques de memoria |

#### Medida 1

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/Detector-bajada/falling-edge-04.png)
![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/Detector-bajada/falling-edge-01.png)

### Detector de flancos

* **Descripción**: Produce un "tics" por las salidas correspondientes cuando llegan flancos (tanto de subida como de bajada)
* **Retraso**: 0

#### Diagrama de bloques

Este componente está creado a partir de un **biestable D** del sistema y **puertas lógicas**. Vemos que existe un **camino de retraso 0** desde la entrada a la salida, por lo que su **retraso es 0**

Este componente tiene la ventaja de que **ocupa menos recursos** que si usamos 2 detectores por separado, ya que se reutiliza el biestable para ambas detecciones

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/Detector-2/detector-01.png)

#### Código verilog

```verilog
reg q = 0;

always @(posedge clk)
  q <= i;
  
assign up = (~q & i);  
assign down = (q & ~i);  
```

#### Recursos gastados

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/Detector-2/detector-02.png)

| Recurso    | Usado | Total | Descripción |
|------------|-------|-------|-------------|
| FFs        | 1     | 1280  | Biestables  |
| LUTs       | 3     | 1280  | Tablas combinacionales |
| PIOs       | 7     | 96    | Bloques de entrada/salida |
| PLBs       | 2     | 160   | Bloques lógicos |
| BRAMs      | 0     | 16    | Bloques de memoria |

Hay un **ahorro** de **1 biestable** y **1 Lut** usando este bloque doble, frente a usar dos aislados. Pero incluso si sólo se usa el bloque doble para detectar un único flanco, se consumen los mismos recursos que usando un detector de un flanco. Esto es debido a que el optimizador elimina la lógica que no está conectada a ninguna salida

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/Detector-2/detector-03.png)

**CONCLUSIÓN**: Siempre usar este bloque para la detección de flancos

#### Medida 1

![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/Detector-2/detector-04.png)
![](https://github.com/Obijuan/mynotes/raw/master/wiki/FPGA-mechines/Detector-2/detector-05.png)

### Biestable de estado de la máquina

TODO

* Componente machine-state en la Jedi-Collection
* Probado: ok
* Falta documentarlo
* Y medirlo: recursos, tiempos, etc...

## Máquinas

Definimos una **máquina** como un circuito que es capaz de ejecutar una **serie de acciones** de manera **secuencial**: secuencia de luces, notas, instrucciones, etc... Todas las máquinas tienen **dos estados**: **Apagadas** o **funcionando**. Tienen una **entrada de start** para arrancar, ejecutar sus instrucciones y emitir un **tic de done** al terminar. El estado de la máquina (apagada/funcionando) también es accesible a través de su salida **Busy**

Si la máquina **ejecuta** instrucciones, es un **procesador**. Si toca **notas**, es un **reproductor**. Si muestra una secuencia en los leds es un **secuenciador**. Si muestra caracteres en un display es un **controlador**. Pero la esencia de todas esas máquinas es la misma: circuitos que ejecutan acciones de forma **secuencial*

### Clasificación de máquinas

Las máquinas se pueden clasificar de infinitas formas. Empezaremos clasificándolas por el número de acciones internas que realiza

#### Máquinas básicas

En general, una máquia que arranca realizará **N acciones** secuenciales, una detrás de otra, y finalizará. Pero puede ocurrir que sólo realice **una única acciónn**: en ese caso se trata de una **máquina básica**

Las **máquinas básicas** tienen **una entrada**: start, y **dos salidas**: done (tic) y busy (además de las específicas para realizar su tarea)

Ejemplos de **máquinas básicas**:

* **Temporizador**: La única acción es la de esperar. Arranca, espera y termina (TODO: Es la wait-machine. Coleccion jedi. Documentar!)
* **Transmisor serie**: Se activa al recibir el tic de transmisor, transmite el dato que hay en su entrada y termina


### Operaciones con máquinas

Las máquinas se **combinan** entre ellas mediante **tres operaciones**

* **Concatenación**. Las máquinas se colocan en serie. Al terminar una, arranca la siguiente
* **Paralelización**. Las máquinas funcionan en paralelo, a la vez
* **Composición**: Es el equivalente a la llamada a una función en software. La máquina ejecuta la acción i y lo comunica por su salida **exec**. Se queda esperando a recibir un tic por su entrada **next** para realizar su siguiente acción (i+1). Como las máquinas básicas sólo realizan 1 acción, no tienen la operación de composición

## Log (sucio...)

### 2019-Jul-04

Voy a hacer una máquina contadora. He llegado a la conclusión de que una máquina fundamental es la máquina contadora. A partir de ella se pueden realizar muchas otras. Es una máquina que cuenta hasta N. En cada etapa i invoca a otra máquina, pera poder crear otras más complejas mediante composición. Al llegar a N termina

Esta máquina es la base para hacer máquinas secuenciales. Nos permite acceder a memoria. Contar. Hay que caracterizarla muy muy bien. Y para ello hay que crear un prototipo inicial y jugar con él

Genial! Ya tengo una máquina de contar! Funciona muy bien!!! Mooola!!!!

### 2019-Agosto-26

 La **máquina contadora** fundamental tiene las entradas start y next. Sin embargo, al hacer el diseño del procesador SAP-1 he visto que es necesario añadir una **entrada de STOP**, para llevar a la máquina a su estado inicial y que termine su operació actual. También la necesito para implementar una máquina de envío secuencial de cadenas de longitud variable, que terminen en el carácter 0


# Créditos

* Dibujo engranajes. By GitHub - https://github.com/github/octicons, MIT, https://commons.wikimedia.org/w/index.php?curid=33440388
