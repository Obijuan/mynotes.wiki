## Log

A raiz de [esta issue](https://github.com/cliffordwolf/picorv32/issues/92) en el repo de picorv32 de clifford (que el propio clifford ha puesto en twitter), voy a intentar poner en march el picorv.  Primero probaré bien en la tinyfpga o la lattice breakout y cuando funcione probaré en la Alhambra II

* **Punto de partida**: Readme del repo de clifford del picorv32: https://github.com/cliffordwolf/picorv32/blob/master/README.md

Lo primero es tener la toolchain (software) compilada y lista. Las instrucciones están aquí: https://github.com/cliffordwolf/picorv32/blob/master/README.md#building-a-pure-rv32i-toolchain

He hecho un clon del repositorio del picorv32 y desde su directorio raiz estoy probando el primer comando (que está tardando muchísimo!!!!)

```
$ make download-tools
```
**OK**: ha terminado y parece que va. Siguiente paso:

```
$ make -j$(nproc) build-tools
```


