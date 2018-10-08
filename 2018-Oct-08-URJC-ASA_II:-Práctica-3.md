# Ejemplo 1: Comparaciones. Programa para detectar si dos caracteres son iguales

* Instrucciones de salto: Mirar apéndice del libro, o manual
* Hacerlo paso a paso

```asm
	.data
msg1:	.asciiz "Iguales\n"
	
	.text

	## ------Leer números por consola
	
	##-- $s1 contiene numero A
	li $v0, 5
	syscall 
	move $s1, $v0
	
	##-- $s2 contiene numero B
	li $v0, 5
	syscall
	move $s2, $v0
	
	## Si NO son iguales, terminar directamente
	bne $s1, $s2, fin
	
	#--- Son iguales. Imprimir mensaje
	li $v0, 4
	la $a0, msg1
	syscall
	
fin:
	##-- exit!
	li $v0, 10
	syscall
```

* Dejar tiempo para que hagan el ejercicio A: mayor.asm


# Ejemplo 2: Bucles. Imprimir numeros del 1 al 10

* Hacerlo paso a paso

```asm
#-- Imprimir los numeros del 1 al 10

	.text
	
	li $s0,0  #-- Registro indice: i
	
	
next:	
	#-- incrementar indice
	addi $s0, $s0, 1
	
	#-- Imprimir numero actual
	li $v0, 1
	move $a0, $s0
	syscall
	
	#-- Imprimir \n
	li $v0, 11
	li $a0, '\n'
	syscall
	
	#-- Si es 10 terminar
	li $t0, 10
	bne $s0, $t0, next
	
	#-- Exit
	li $v0, 10
	syscall
```

* Dejar tiempo para que hagan ejericicio B. Multiplos.asm

# Ejemplo 3: Lectura de una línea de texto en consola. Recorrer la cadena

* Hacerlo paso a paso




* Tiempo para que haga los palíndromos: palindromo.asm
