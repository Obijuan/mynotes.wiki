## Log

### Sábado, 2019-oct-19

Las máquinas Forth me resultan muy interesantes. Quiero estudiar a fondo cómo funciona la máquina J1, implementada en FPGAs libres del [proyecto swapforth](https://github.com/jamesbowman/swapforth)

La CPU es diferente a lo usual. Hay una memoria con el programa, y dos pilas. Las instrucciones son palabras de 16-bits. El código máquina es muy cercano al propio lenguaje Forth

A partir de esa cpu , se construye el nucleo del lenguaje Forth, que está estandarizado

Quiero desentrañar las tripas e ir poco a poco aprendiendo

Un programa forth "hola mundo" sería el siguiente:

```
255 4 _io!
```

Lo que hace es encender todos los LEDs situados en el puerto 4. Quiero entender cuál es el código máquina de esto, que en principio son 3 palabras. El propio intérprete de forth está construido desde 0 usando las palabras básicas. Quiero aprender el flujo de trabajo básico que permita crear la CPU con un programa forth y que se ejecute 

El primer paso es entender cómo funciona la pila de datos del swapforth, y crear una básica, a la que se le pueda añadir un elemento. Estaría genial mostrar siempre la cima de la pila en los LEDs

Ese será el primer objetivo: crear una pila en icestudio, inicialmente con espacio para 2 palabras de 8 bytes inicialmente

Analizamos el fichero /home/obijuan/develop/swapforth/j1a/verilog/stack2.v, que contiene la pila

* **Entradas**:
  * we
  * wd[15:0]
  * delta[1:0]
* **Salida**:
  * rd[15:0]
  
### Sábado, 2019-oct-20

Para comprender el funcionnamiento de la pila implementada, voy hacer ejemplos en Icestudio




