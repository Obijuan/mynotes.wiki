# Práctica 2: Llamadas al sistema

* Ir Aula virtual
* Abrir guión Práctica 2
* Abrir mars
* Explicación inicial: llamadas al sistema
  * Servicios que proporciona el Sistema Operativo

## Comenzamos!!

### Programa A: Suma de dos números con datos leidos de consola (Tiempo de ejecución)

* Comenzamos haciendo el ProgramaA: Creamos un documento nuevo: ProgA.asm
* ¡¡Leer qué nos piden!! Lo escribimos en los comentarios
```asm
# -- Leer dos números del usuario
# -- Hacer la suma
# -- Imprimir el resultado
# -- Salir del programa
```

* **¡¡Incidir en los mensajes de error!!**

* Vamos rellenando poco a poco las diferentes partes, accediendo al manual

```assembly
	.text
	
	## -- Leer primer numero
	li $v0, 5
	syscall
	
	move $t1, $v0
	
	## -- Leer segundo numero
	li $v0, 5
	syscall
	
	move $t2, $v0
	
	## -- Realizar la suma
	add $t3, $t1, $t2
	
	## -- Sacar resultado por la consola
	move $a0, $t3
	li $v0, 1
	syscall
	
	## -- Fin
	li $v0, 10
	syscall
```

## Sumando desde variables

### Dos palabras: .word

```asm
	.data
	
num1:	.word 200
num2:   .word 300


	.text
	
	# -- Leer dos números del usuario
	
	 la $t0, num1
	 lw $s1, 0($t0)
	 
	 la $t0, num2
	 lw $s2, 0($t0)
```

### Dos medias palabras .half

```asm
num1:	.half 200
num2:   .half 300
#.....
        lh ...
```

### Dos bytes: .byte

```asm
num1:	.byte 200
num2:   .byte 300

         lb ...
```

### Suma de palaba y media palabra

```asm
	.data
	
num1:	.half 200
num2:   .word 300


	.text
	
	# -- Leer dos números del usuario
	
	 la $t0, num1
	 lh $s1, 0($t0)
	 
	 la $t0, num2
	 lw $s2, 0($t0)

```


### Directiva .space. Suma de palabra y media palabra ¡¡Error!!

```asm
num1:	.space 2
num2:   .space 4


	.text
	
	# -- Leer dos números del usuario
	
	 la $t0, num1
	 lh $s1, 0($t0)
	 
	 la $t0, num2
	 lw $s2, 0($t0)
```
