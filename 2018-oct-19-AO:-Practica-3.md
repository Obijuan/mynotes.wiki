* Anuncios: Charla hacking el 24 de Oct. Aula 322. 15h
```
Esta charla consistirá en explicar como es el mundo del Hacking a nivel profesional e investigación desde el punto de vista de dos consultores de seguridad que trabajan en IOActive, una de las empresas mas importantes del mundo en el sector. Te has preguntando alguna vez, como los Hackers comprometen una pagina web? un sistema operativo?  Un banco? un cajero automático? un coche? o incluso un barco o un avión? Se cubrirán brevemente las principales áreas de la seguridad ofensiva y se mostraran ejemplos prácticos con los que poder comprender como se afrontan estos problemas.
Te gustaría dedicarte a este sector pero no sabes como empezar? Nosotros te contamos como hacerlo bajo nuestras propias experiencias. 
```

* Clase del próximo viernes: muy importante! La pila

## Contenido

* [1. Comparaciones](#1-comparaciones)
  * [Ejemplo 1: Números iguales](#ejemplo-1-n%C3%BAmeros-iguales)
  * [Ejercicio: mayor.asm](#ejercicio-a-mayorasm)
* [2. Bucles](#2-bucles)
  * [Ejemplo 2: Imprimir números del 1 al 10](#ejemplo-2-imprimir-los-n%C3%BAmeros-del-1-al-10)
  * [Ejercicio: multiplos](#ejercicio-imprimir-n-multiplos-del-n%C3%BAmero-a)
* [3. Leer una cadena de texto](#3-leer-una-l%C3%ADnea-de-texto-en-la-consola)
  * [Ejemplo 3: Recorrer la cadena](#ejemplo-3-recorrer-la-cadena)
  * [Ejercicio: palindromo.asm](#ejercicio-pal%C3%ADndromo)
* [4. Conversión de texto a número](#4-conversion-de-texto-a-n%C3%BAmero)
  * [Ejemplo 4: Convertir un número positivo](#ejemplo-4-convertir-un-n%C3%BAmero-positivo)

## 1. Comparaciones
* Instrucciones beq, bne, bgt... Mirar apéndice A-59

### Ejemplo 1: Números iguales
* Indicar si dos números introducidos por la consola son iguales o no

```asm
	.data
cad:	.asciiz "Son iguales\n"
	
	#-- Indicar si dos números introducidos por la consola son iguales

	.text
			
	#-- Pedir operando a --> s1
	li $v0, 5
	syscall
	move $s1, $v0
	
	#-- Pedir operando b --> s2
	li $v0, 5
	syscall
	move $s2, $v0
	
	#-- Si no son iguales terminar
	bne $s1, $s2, fin 
	
	#-- Son iguales: imprimir la cadena
	li $v0, 4
	la $a0, cad
	syscall
	
	#-- No son iguales: terminar
fin:	li $v0, 10
	syscall	
```

### Ejercicio A: mayor.asm
* Realizar en casa

## 2. Bucles
* Ahora que sabemos comparar ya podemos hacer bucles: realizar acciones que se repiten n veces

### Ejemplo 2: Imprimir los números del 1 al 10

```asm	
	#-- Imprimir los números del 1 al 10
	
	.text
	
	#-- Indice: s1
	#-- i = 0
	li $s1, 0
	
	#-- repetir
bucle:
	#--   i = i + 1
	addi $s1, $s1, 1
	
	#--   print i
	li $v0, 1
	move $a0, $s1
	syscall
	
	#-- print \n
	li $v0, 11
	li $a0, '\n'
	syscall
	
	#-- si i es 10, terminar
	li $t1, 10
	beq $s1, $t1, fin
	
	b bucle
	
fin:	li $v0, 10
	syscall
```

### Ejercicio: Imprimir n multiplos del número A
* Se introducen los números A y n y se devuelve:  Ax1, Ax2, ..., Axn

## 3. Leer una línea de texto en la consola
* Aprender a introducir cadenas
* Opción de mars para que aparezca el diálogo de introducción de datos
* Las cadenas terminan en \n

### Ejemplo 3: Recorrer la cadena

```asm
	.data
cad:	.space 1024

	.text
	#-- Leer una cadena introducida por el usuario
	li $v0, 8
	la $a0, cad
	li $a1, 1024
	syscall
	
	#-- Recorrer una cadena 
	#-- s0: puntero al caracter a leer
	la $s0, cad
	
	
bucle:
	#-- Leer caracter apuntado --> s1
	lb $s1, 0($s0)
	
	#-- Imprimir caracter
	move $a0, $s1
	li $v0, 11
	syscall
	
	#-- Imprimir caracter
	li $a0, '\n'
	li $v0, 11
	syscall
	
	
	#-- Si es \n, terminar
	li $t1, '\n'
	beq $s1,$t1, fin
	
	#-- Apuntar al siguiente caracter
	addi $s0, $s0, 1
	b bucle
	
	#-- Imprimir cada uno de los caracteres
	
	#-- Fin
fin:	
	li $v0,10
	syscall
```

### Ejercicio: Palíndromo

* Explicar el algoritmo

## 4. Conversion de texto a número
* Algoritmo de conversión

### Ejemplo 4: Convertir un número positivo

```asm
	.data
cad:	.space 1024


	#-- Convertir una cadena de texto a un numero
	
	.text
	
	#-- Pedir la cadena al usuario
	li $v0, 8
	la $a0, cad
	li $a1, 1024
	syscall
	
	#-- Num: Numero a calcular --> s1
	#-- Puntero a la cadena: --> s0
	#-- Caracter actual: car --> s2
	
	#-- num = 0;
	li $s1, 0
	
	#-- Inicializar puntero
	la $s0, cad
	
	
	#-- Repetir
bucle:

	#-- Leer caracter actual
	lb $s2, 0($s0)
	
	#--si es \n terminar
	li $t0, '\n'
	beq $s2, $t0, fin 

	#--   num = num * 10;
	li $t0, 10
	mult $s1, $t0
	mflo $s1	
	
	#-- Restar '0' para convertirlo a numero
	subi $s2, $s2, '0'
	
	#--   num = num + (car - '0')
	add $s1, $s1, $s2
	
	#-- Apuntar al siguiente caracter
	addi $s0, $s0, 1
	b bucle
	
fin:

	#-- Imprimir número
	li $v0, 1
	move $a0, $s1
	syscall
	
	#-- Fin
	li $v0, 10
	syscall

```

