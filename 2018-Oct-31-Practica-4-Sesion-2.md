## Calculo del Factorial

### fact.asm: Sin optimización

* Partimos del ejemplo de **cálculo del factorial**

```asm
	.data
msg:	.asciiz "El factorial es: "

	.text
	
	#--- Imprimir cadena antes del calculo
main:	la $a0, msg
	li $v0, 4
	syscall
	
	#-- Calcular el factorial de 3
	li $a0, 5
	jal fact
	
	#-- Imprimir el resultado
	move $a0, $v0
	li $v0, 1
	syscall
	
	#-- Terminar
	li $v0, 10
	syscall
	
	#-- Subrutina: Calcular el Factorial
fact:	subu $sp, $sp, 32
	sw $ra, 20($sp)
	sw $fp, 16($sp)
	addiu $fp, $sp, 28
	sw $a0, 0($fp)
	
	lw $v0, 0($fp)
	bgtz $v0, fact_recur
	li $v0, 1
	b return_fact
	
fact_recur:
	lw $v1, 0($fp)
	subu $v0, $v1, 1
	move $a0, $v0
	jal fact

	lw $v1, 0($fp)
	mul $v0, $v0, $v1
	
return_fact:
	lw $ra, 20($sp)
	lw $fp, 16($sp)
	addiu $sp, $sp, 32
	jr $ra
```

* Nos aseguramos que este **programa funciona bien**, calculando diferentes factoriales
* Podemos comprobar los resultados desde la **terminal de python**

```python
>>> import math
>>> math.factorial(5)
120
>>> math.factorial(3)
6
>>> 
```

* Podemos comprobar las instrucciones necesarias para diferentes factoriales. Desde la opción: **Tools/instruction counter**
* Le damos a **Connect** y ejecutamos el programa
* Obtenemos datos para diferentes factoriales y los ponemos en una tabla de referencia

| n  | Factorial  | Instrucciones | R   | I   | J  |
|----|------------|---------------|-----|-----|----|
| 3  |         6  |   89          | 23% | 71% | 4% |

### fact1.asm: Optimización 1: Terminar cuando n=1

* Primera optimización: Eliminar el cálculo de fact(1)
* Ej. fact(3) --> fact(2) --> fact(1) --> fact(0)
* fact(0) = 1, fact(1) = 1. Nos podemos ahorrar una llamada

```asm
```
| n  | Factorial  | Instrucciones | R   | I   | J  | Mejora |
|----|------------|---------------|-----|-----|----|--------|
| 3  |         6  |   74          | 25% | 70% | 4% |  15    |

