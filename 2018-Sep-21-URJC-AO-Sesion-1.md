# Notas. Sesión 1. Arquitectura de ordeandores. Viernes, 21-Sep-2018

* Ir [Aula virtual](https://www.aulavirtual.urjc.es/moodle/)
* Bajar Transparencias
* [Github: Wiki sobre Simulador MARS](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/wiki/Simulador-MARS)

## Introducción

* Quién soy.
* Mundo friki: piezas impresas

## Simulador MARS. Hola Mundo

* Arrancar simulador en laboratorio:
  * Abrir terminal y ejecutar: "mars"
  * "Ojo!" La versión del laboratorio es la 4.2 (Decir a Antonio que actualice a la Mars 4.5)
* Ejecutar la **versión 4.5**:  Bajar jar, cambiar permisos y arrancar
* Cargar el "Hola mundo" y simularlo. Explicar lo básico del mars
* **Reto**: Que cambien la cadena para que aparezca otro mensaje

## Ensamblador. Hola Mundo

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
* ....

## Ejemplo 2: Fibonacci

* Ejecución completa
* Ejecución paso a paso

## Otros
* Libro de referencia: "Computer Organization and Design". Hennessy y Patterson
* Apéndice: http://www.cs.wisc.edu/~larus/HP_AppA.pdf