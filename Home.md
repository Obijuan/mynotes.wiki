# Mis notas

## TODO

* Electron serial port: https://github.com/nodebots/electron-serialport

## Analizador Lógico USB saleae

* 8 Canales
* 24Mhz
* Comprado en: [AlieExpress](https://es.aliexpress.com/item/1set-New-Arrival-USB-Logic-Analyze-24M-8CH-MCU-ARM-FPGA-DSP-debug-tool/1971933314.html?spm=2114.13010608.0.0.mFIXDj) el 10-Enero-2017
* La web oficial es esta: https://www.saleae.com/ Pero aquí son caros. En ali express salen a $7 !!!!
* Se pueden usar con software libre: sigrok: https://sigrok.org/
* Canal OpenTechLab: Usado con software libre: https://opentechlab.org.uk/start

* Para instalar pulseview (y todas las dependencias) he seguido este enlace: https://sigrok.org/wiki/Linux

Al compilar pulseview se obtenía este mensaje de error:

```
$ cmake . 
CMake Error at CMakeLists.txt:73 (find_package):
  By not providing "FindQt5.cmake" in CMAKE_MODULE_PATH this project has
  asked CMake to find a package configuration file provided by "Qt5", but
  CMake did not find one.

  Could not find a package configuration file provided by "Qt5" with any of
  the following names:

    Qt5Config.cmake
    qt5-config.cmake

  Add the installation prefix of "Qt5" to CMAKE_PREFIX_PATH or set "Qt5_DIR"
  to a directory containing one of the above files.  If "Qt5" provides a
  separate development package or SDK, be sure it has been installed.

```

Lo he solucionado instalando estas dependencias:

```bash
$ sudo apt install qt5-qmake qttools5-dev-tools qt5-default libqt5svg5-dev qt5-image-formats-plugins
```

Listo! Tengo operativa la versión **0.4.0-git-8b9056d**


## 2017-02-10: Probando GHDL con yosys para sintetizar VHDL

* Repositorio de GHDL para síntesis: https://github.com/tgingold/ghdlsynth-beta

## 2017-04-09: Pruebas del i2c en FPGA con la Icezum Alhambra

* Info sobre i2c: https://learn.sparkfun.com/tutorials/i2c
* El conversor A/D de la icezum es el ADS7924
* Su dirección es: 0x48: 7'b1001000
* [Datasheet ADS7924](http://www.ti.com/lit/ds/symlink/ads7924.pdf)


