## Contenido
* [Cálculo del factorial](#calculo-del-factorial)
  * [Fact.asm: sin optimización](#factasm-sin-optimizaci%C3%B3n)
  * [Fact1.asm: Optimización 1](#fact1asm-optimizaci%C3%B3n-1-terminar-cuando-n1)
  * [Fact2.asm: Optimización 2](#fact2asm-optimizaci%C3%B3n-2-eliminar-creaci%C3%B3n-marco-pila-al-calcular-fact1)
  * [Fact3.asm: Optimización 3](#fact3asm-optimizacion-3-mejor-uso-de-los-registros)
* [Secuencia de fibonacci recursiva](#secuencia-de-fibonacci-recursiva)
* [Secuencia de fibonacci iterativa](#secuencia-de-fibonacci-iterativa)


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
#-- Factorial. Optimización 1
#-- Solo se muetra la funcion fact
	
	#-- Subrutina: Calcular el Factorial
fact:	subu $sp, $sp, 32
	sw $ra, 20($sp)
	sw $fp, 16($sp)
	addiu $fp, $sp, 28
	sw $a0, 0($fp)
	
	lw $v0, 0($fp)
	bgt $v0, 1, fact_recur  #-- Si n > 1 calcular el factorial
	li $v0, 1 #-- n<=1, retornar 1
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

* Sólo hemos cambiado **una instrucción**, pero en la ejecición ahorramos 15 instrucciones

| n  | Factorial  | Instrucciones | R   | I   | J  | Mejora |
|----|------------|---------------|-----|-----|----|--------|
| 3  |         6  |   74          | 25% | 70% | 4% |  15    |

### fact2.asm: Optimización 2: Eliminar creación marco pila al calcular fact(1)

* Cuando estamos en la máxima profundidad (calculo de factorial de 1), no hace falta crear el marco de pila porque ya no se van a llamar a más funciones
* De esta forma ahorramos 

```asm

act:
	#---- Subrutina: Calcular el Factorial
	#-- Primero evaluamos el retorno
	#-- Si a0 es mayor que 1, calculamos factorial
	#-- en caso contrario, retornamos 1 directamente
	bgt $a0, 1, fact_recur
	li $v0, 1  #-- Devolver 1 y retornar
	jr $ra
	
fact_recur:
	#-- Crear marco de pila
	subu $sp, $sp, 32
	sw $ra, 20($sp)
	sw $fp, 16($sp)
	addiu $fp, $sp, 28
	sw $a0, 0($fp)    #-- Guardar a0 (n) en la pila
	
	#-- Esto se deja como antes (se puede optimizar mas)
	lw $v0, 0($fp)
	lw $v1, 0($fp)
	subu $v0, $v1, 1
	move $a0, $v0
	jal fact

	lw $v1, 0($fp)
	mul $v0, $v0, $v1
	
	#-- Recuperar marco de pila
	lw $ra, 20($sp)
	lw $fp, 16($sp)
	addiu $sp, $sp, 32
	
	#-- Retornar
	jr $ra
```

| n  | Factorial  | Instrucciones | R   | I   | J  | Mejora |
|----|------------|---------------|-----|-----|----|--------|
| 3  |         6  |   62          | 29% | 66% | 4% |  12    |

### fact3.asm: Optimizacion 3: mejor uso de los registros

* Hacemos un mejor uso de los registros

```asm
fact:
	#---- Subrutina: Calcular el Factorial
	#-- Primero evaluamos el retorno
	#-- Si a0 es mayor que 1, calculamos factorial
	#-- en caso contrario, retornamos 1 directamente
	bgt $a0, 1, fact_recur
	li $v0, 1  #-- Devolver 1 y retornar
	jr $ra
	
fact_recur:
	#-- Crear marco de pila
	subu $sp, $sp, 32
	sw $ra, 20($sp)
	sw $fp, 16($sp)
	addiu $fp, $sp, 28
	sw $a0, 0($fp)    #-- Guardar a0 (n) en la pila
	
	#-- Esto se deja como antes (se puede optimizar mas)
	subu $a0, $a0, 1  #-- calcular fact(n-1)
	jal fact

	lw $v1, 0($fp)  #-- Recuperar n
	mul $v0, $v0, $v1 #-- n * fact(n-1)
	
	#-- Recuperar marco de pila
	lw $ra, 20($sp)
	lw $fp, 16($sp)
	addiu $sp, $sp, 32
	
	#-- Retornar
	jr $ra
```

| n  | Factorial  | Instrucciones | R   | I   | J  | Mejora |
|----|------------|---------------|-----|-----|----|--------|
| 3  |         6  |   56          | 28% | 66% | 5% |  6    |


* Esta versión **mejora en 33 instrucciones** la primera (para el factorial de 3)

## Secuencia de fibonacci recursiva

* Tiempo para pensar y hacer el programa de fibonacci de manera recursiva
* **Solución**:

```asm
	#-- calculo de la secuencia de fibonacci (Con algoritmo recursivo)
	#-- F(n):
	#--
	#--   Si n<=2, F(n) = 1
	#--   F(n) = F(n-1) + F(n-2)
	#-- 
	#-- n:   1  2  3  4  5  6  7  8  9 10
	#--------------------------------------
	#-- F(n) 1  1  2  3  5  8 13 21 34 55
	
	.data
msg1:	.asciiz "Termino n de Fibonnaci: "
	
	
	.text
	#-- Programa principal: main
	
	#-- Imprimir mensaje:
	li $v0, 4
	la $a0, msg1
	syscall
	
	#-- Calcular F(n)
	li $a0, 10
	jal fibonacci
	
	#-- Imprimir resultado
	move $a0, $v0
	li $v0, 1
	syscall
	
	#-- Terminar
	li $v0, 10
	syscall 
	
	
fibonacci:

	#-- Condicion de terminacion
	#-- Si n>2, se calcula fibonnaci
	#-- Si n<=2, se devuelve 1

	bgt $a0, 2, fibo_recur
	
	#-- Devolver 1 y terminar
	li $v0, 1
	jr $ra
	
fibo_recur:

	#-- Crear marco de pila
	subu $sp, $sp, 32
	sw $ra, 20($sp)
	sw $fp, 16($sp)
	addiu $fp, $sp, 28
	
	#-- Guardar n en la pila
	sw $a0, 0($fp)
	
	#-- Calcular F(n-1)
	subi $a0, $a0, 1
	jal fibonacci
	
	#-- Guardar en la pila F(n-1)
	sw $v0, -4($fp)
	
	#-- Calcular F(n-2)
	#-- Recuperar n
	lw $a0, 0($fp)    #-- Recuperar n
	subi $a0, $a0, 2  #-- Calcular n-2
	jal fibonacci     #-- Calcular F(n-2)
	
	#-- Recuperar F(n-1)
	lw $v1, -4($fp)
	add $v0, $v0, $v1  #-- Calcular F(n-1) + F(n-2)
	
	#-- Recuperar marco pila
	lw $ra, 20($sp)
	lw $fp, 16($sp)
	addiu $sp, $sp, 32
	jr $ra
```

| n  | Fib   | Instrucciones | R   | I   | J  | 
|----|-------|---------------|-----|-----|----|
| 10 |  55   |  1582         | 27% | 65% | 6% |
| 13 |  233  |  6744         | 27% | 65% | 6% |


## Secuencia de fibonacci iterativa

* Mismo programa pero calculando fibonacci de forma iterativa

```asm
	#-- Calculo de la secuencia de fibonacci de forma iterativa
	
	.text
	
	#-- n:   1  2  3  4  5  6  7  8  9 10  11  12   13
	#---------------------------------------------------
	#-- F(n) 1  1  2  3  5  8 13 21 34 55  89  144 233
	
	.data
msg1:	.asciiz "Termino n de Fibonnaci: "
	
	
	.text
	#-- Programa principal: main
	
	#-- Imprimir mensaje:
	li $v0, 4
	la $a0, msg1
	syscall
	
	#-- Calcular F(n)
	li $a0, 13
	jal fibonacci
	
	#-- Imprimir resultado
	move $a0, $v0
	li $v0, 1
	syscall
	
	#-- Terminar
	li $v0, 10
	syscall 
	
	
fibonacci:

	#-- Cuando n<=2, se devuelve 1 siempre
	bgt $a0, 2, fibo_main
	
	#-- Devolver 1
	li $v0, 1
	jr $ra
	
fibo_main:

	#-- Ya conocemos el valor de los términos 1 y 2. Empezamos por el 3
	subi $a0, $a0, 2
	
	li $t0, 1  #-- t0: Termino n-2
	li $t1, 1  #-- t1: Termino n-1
	
bucle:  
	#-- Sumar los terminos n-1 y n-2
	add $v0, $t0, $t1
	
	#-- Actualizar los terminos anteriores
	move $t0, $t1
	move $t1, $v0
	
	#-- Una vuelta menos
	subi $a0, $a0, 1
	bgtz $a0, bucle
	
	jr $ra
	
```

| n  | Fib   | Instrucciones | R   | I   | J  | 
|----|-------|---------------|-----|-----|----|
| 10 |  55   |  67           | 58% | 40% | 1% |
| 13 |  233  |  85           | 60% | 38% | 1% |
