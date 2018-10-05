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

