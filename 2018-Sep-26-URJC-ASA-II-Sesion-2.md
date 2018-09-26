TODO

* Ir Aula virtual
* Bajar guión práctica

## Hola mundo

* Cargar el hola mundo
* Ejecutarlo para comprobar que todo funciona
* Comentarios con el carácter '#'. COMO EN PYTHON!
* Abrir python en una terminal y probar!!!!
* Comentar programa entero y ensamblar: NO HAY CÓDIGO MÁQUINA
* Descomentar **.data**. ENSAMBLAR: NO HAY CODIGO MAQUINA! .data es una **directiva del ensamblador**
* ¿Me tengo que saber todas las instrucciones, directivas, etc... para programar el MIPS?? NOOOOO ---> Hay que saber usarlas y entenderlas... pero tenemos el MANUAL:  F1
* **BUSCAR** todas las directivas
* EXAMEN LABORATORIO: No podéis usar vuestras prácticas... pero sí podéis usar el manual del MARS. Problema: está en inglés... la vida es dura...
* **Dibujo** mapa de memoria: con Datos y Código. 
  * Direccion inicial: 0x00000000 (ooooooooo), Dirección final: 0xFFFFFFFF  (pffffffffff)
  * ¿Quién controla la memoria? El SO. En esta asignatura programaremos por encima del sistema operativo
  * Dibujar segmento de datos y código
* MAYÚSCULAS/MINÚSCULAS: Cambiar .data por .DATA o por .Data
* ERROR DE SINTAXIS: Cambiar por .dat. Aparece un warning... CUIDADO!
* Descomentar siguiente instrucción:  **srt:**. **ETIQUETA**
* Las etiquetas representan direcciones. Pero nosotros no nos preocupamos de qué direcciones usar. Eso lo hace el SO.
* Activar la vista de las etiquetas: Settings/Show label windows
* En Dibujo: Assignar valor a la etiqueta str: 10010000. Este es un número confuso!!!!!
* En esta asignatura, por defecto, trabajaremos en **hexadecimal**. Y tiene su gracia, porque podemos usar números que se pronuncian como letras:
  * 0xCAFE (Media palabra)
  * 0xBACA (Media palabra)
  * Ejemplo de palabras: Diccionario lengua castellano-hexadecimal. ¿Cómo podríamos decir este café es malísimo?.        0xCAFECACA
  * Ejemplo palabra: ¿Cómo díriamos café con leche?: 0xCAFEBACA
  * Ejemplo "frase" de dos palabras: Este café con leche está malísimo:  0xCAFEBACA, 0xCAFECACA
  * ¿Cómo se dice café solo?: 0xCAFECAFE
  * Probar en el **intérprete de python**
* Descomentar **.asciiz** y ensamblar. ¡¡ES OTRA DIRECTIVA!!
* La cadena se escribe al estilo C:  \n, etc...
* Ensamblar y buscar la cadena en memoria
* Siguiente instrucción: .text (¿Qué es?) ---> Directiva!!!
* Descomentar siguiente instrucción:  main: la $a0, str
  * main: Es una etiqueta. ¿Qué dirección se le asigna? ¿Por qué una dirección del segmento de texto?
  * PSEUDO INSTRUCCIONES!!!!!
  * Ya por fin hay código máquina!!!!!!!!
  * LONGITUD INSTRUCCIONES: 32 bits (1 palabra) Obvio
* Descomentamos el código completo. ¿Cuantas instrucciones en código máquina hay?
* El programa en **código máquina** en hexadecimal es:

```
3c011001
34240000
24020004
0000000c
2402000a
0000000c
```
El mapa de memoria del ***segmento de código** (text) queda así:

| Dirección  | Byte 3 | Byte 2 | Byte 1 | Byte 0 |
|------------|--------|--------|--------|--------|
| 0x00400014 | 00     | 00     |  00    |   0c   |
| 0x00400010 | 24     | 02     |  00    |   0a   |
| 0x0040000C | 00     | 00     |  00    |   0c   |
| 0x00400008 | 24     | 02     |  00    |   04   |
| 0x00400004 | 34     | 24     |  00    |   00   |
| 0x00400000 | 3c     | 01     |  10    |   01   |




