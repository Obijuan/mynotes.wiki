# Convenio de llamada a subrutina

## Contenido
* [Subrutinas. Profundidad 1](#subrutinas-profundidad-1)
* [Subrutinas. Profundidades mayores](#subrutinas-profundidades-mayores)
* [La pila](#pila)
* [Convenio de uso de registros](#convenio-de-uso-de-registros)
* [Subrutinas y parámetros: Convenio de paso de parámetros](#subrutinas-y-par%C3%A1metros-convenio-de-paso-de-par%C3%A1metros)
* [Recursividad. Calculo del factorial](#recursividad-c%C3%A1lculo-del-factorial)


## Subrutinas. Profundidad 1

* Nos permiten implementar procedimientos y funciones
* Importante: **Reutilización** de código. **Estructuración** del código
* Partimos del programa principal que imprime una cadena en la consola

```asm
## Ejemplo de llamada a subrutina. Profundidad 1
## Parte 1: programa que nos saluda

	.data
cad:	.asciiz "Saludos...\n"

	.text
	
	
	la $a0, cad
	li $v0, 4
	syscall
	
	#-- Terminar
	li $v0, 10
	syscall
```
* ¿Cómo hacemos para que nos salude varias veces?: Haríamos copy&paste.... cutre
* En informática encapsulamos el código en funciones/procedimientos

```asm
## Ejemplo de llamada a subrutina. Profundidad 1

	.data
cad:	.asciiz "Saludos...\n"

	.text
	
	
	#--- Llamar a la subrutina
	jal saludo1
	
	jal saludo1
	
	jal saludo1
	
	
	#-- Terminar
	li $v0, 10
	syscall
	
	
	#-- Subrutina de saludo (Función de saludo)
	#-- Imprimir por la consola 1 saludo
saludo1:

	la $a0, cad
	li $v0, 4
	syscall
	
	jr $ra
```
* Al llamar con jal: se modifica el PC para saltar. Se guarda en $ra la dirección de retorno: dirección de la siguiente instrucción
* Hacer la simulación en la pizarra
* Esto lo hace la CPU por nosotros, para dar soporte a subrutinas, PERO de solo 1 nivel

## Subrutinas. Profundidades mayores

* Vamos a hacer que desde una subrutina se llame a otra subrutina: profundidad 2. ¿Qué ocurre?

```asm
## Ejemplo de llamada a subrutina. Profundidad 2
## NO FUNCIONA!!! Se queda en un bucle infinito al imprimir el tercer mensaje...


	.data
cad:	.asciiz "Saludos...\n"

	.text
	
	
	#--- Llamar a la subrutina
	jal saludo3
	
	
	#-- Terminar
	li $v0, 10
	syscall
	

	#-- Subrutina para que me salude 3 veces
saludo3:	
		
	jal saludo1
	
	jal saludo1
	
	jal saludo1
	
	#-- Bucle infinito. $ra NO contiene la dirección de retorno del programa principal...
	jr $ra
				
												
	#-- Subrutina de saludo (Función de saludo)
	#-- Imprimir por la consola 1 saludo
saludo1:

	la $a0, cad
	li $v0, 4
	syscall
	
	jr $ra
```
* ¡¡¡Se queda en bucle infinito!!!!!!!!!
* **Problema**: El procesador NO nos da soporte para profundidades mayores de 1.... Tenemos que gestionar nosotros los mecanismos para aumentar la profundidad!!!!
* **Contexto**: Valores de todos los registros que hace referencia la función
* Contexto de la función saludo1: $ra
* Contexto de la función saludo3: $ra
* Antes de invocar a saludos3 hay que guardar el contexto: TODOS LOS REGISTROS USADOS. En este caso sólo el registro ra
* Solución general: Uso de la Pila: zona de memoria donde guardar el contexto de las funciones

## Pila
* **Pila**: zona de memoria usada para salvar y restaurar este contexto
* Implementación de la pila: De muchas formas!!! Pero usaremos el convenio
* Puntero de pila: $sp (Stack Pointer). Registro que apunta a la dirección dispoinible
* La pila crece hacia abajo
* Para cada función creamos su **marco de pila**: la zona de la pila que usará nuestra función. Y sólo nuestra función!!!!
* Nosotros usaremos marcos de pila de 32 bytes (8 palabras: nos permite almacenar 8 registros)
* **Dibujo del marco de pila**
* Para movernos por el marco de pila... usamos el **registro fp** (Frame pointer). **Puntero de marco de pila**

```asm
## Ejemplo de llamada a subrutina. Profundidad 2
## NO FUNCIONA!!! Se queda en un bucle infinito al imprimir el tercer mensaje...


	.data
cad:	.asciiz "Saludos...\n"

	.text
	
	
	#--- Llamar a la subrutina
	jal saludo3
	
	
	#-- Terminar
	li $v0, 10
	syscall
	

	#-- Subrutina para que me salude 3 veces
saludo3:	
		
	#-- Guardar el contexto en la pila
	
	#-- Dejar espacio para el marco de pila: 32 bytes: espacio para 8 registros!!!
	subu $sp, $sp, 32
	
	#-- Guardamos la dirección de retorno (Por ejemplo el offset 20)
	sw $ra, 20($sp)
	
	#-- Guardamos el puntero del marco de pila
	sw $fp, 16($sp)
	
	#-- Situar el puntero del marco en la cima
	addiu $fp, $sp, 28
			
		
	jal saludo1
	
	jal saludo1
	
	jal saludo1
	
	
	#-- Recuperar el contexto
	lw $ra, 20($sp)
	lw $fp, 16($sp)
	addiu $sp, $sp, 32
	
	#-- Terminar
	jr $ra
				
												
	#-- Subrutina de saludo (Función de saludo)
	#-- Imprimir por la consola 1 saludo
saludo1:

	la $a0, cad
	li $v0, 4
	syscall
	
	jr $ra
	  
```

## Convenio de uso de registros


* Ahora en el ejemplo anterior usamos el registro a0 desde el programa principal, para guardar un valor importante...
* Y despues de llamar a saludo3 usamos ese valor... ERROR!!!!!!! La subrutina saludo3 nos ha modificado a0


```asm
	.text
	
	
	#.... se usa el registro a0 para almacenar un valor importante
	li $a0, 6
	
	#--- Llamar a la subrutina
	jal saludo3
	
	
	#-- Ahora se imprime usa o imprime $a0
	#-- ERROR!!!!!!! El registro a0 se ha modificado en la subrutina3!!!!!!!!
	
	#-- Terminar
	li $v0, 10
	syscall
```
* ¿Significa eso que tengo que saber los registros que usa cada subrutina? ¿Y si no la he escrito yo? ¿Y si tengo 200 subrutinas???
* **Solución**: Convenio para el uso de registros
* a0-a3, t0-t9: Registros temporales. **No garantizado su cambio**
* s0-s7: Registros estáticos. Se debe mantener siempre su valor!!!
* En el programa anterior, se soluciona el problema si almacenamos el valor importante en cualquiera de los registros estáticos S0-S7

```asm
	.text
	
	
	#.... se usa el registro s0 para almacenar un valor importante
	li $s0, 6
	
	#--- Llamar a la subrutina
	jal saludo3
	
	
	#-- Ahora se imprime usa o imprime $s0
	#-- Es correcto!!! Porque ninguna subrutina debe mofidicar su valor
	
	#-- Terminar
	li $v0, 10
	syscall
```

* **¡¡OJO CON LAS VILACIONES DEL CONVENIO!!**
* **CONCLUSIÓN IMPORTANTE**:
  * Nunca almacenar información importante en los registros temporales. Y si se hace, hay que salvarla en la pila y luego recuperarla
  * Las subrutinas DEBEN SALVAR EN LA PILA los registros estáticos si los usan!!!! 

## Subrutinas y parámetros: Convenio de paso de parámetros

* Las funciones debe devolver el valor retornado por $v0
* Los parámetros de la función se pasan por los registros $a0, $a1, $a2, $a3. Si hay más parámetros se pasarían por la pila
* Ejemplo:  Implementación de la función   int mult2(int n);
* Hace la operación: n * 2 y devuelve el resultado

```asm
#   int mult2 (int n);
#
#  Tenemos 1 parámetro (n) y devolvemos un valor


	.text
	
	#-- Programa principal
	
	
	#-- El parametro lo pasamos por a0 (CONVENIO)
	
	li $a0, 4
	jal mult2
	
	#-- El resultado está en $v0 (CONVENIO)
	
	#-- Imprimir el resultado
	move $a0, $v0
	li $v0,1
	syscall
	
	#-- Terminar
	li $v0, 10
	syscall	
	
	#-- Subrutina de multiplicación
	#-- Parametro entrada: a0: múmero a multiplicar
	#-- Salida: V0: resultado
mult2:

	#-- En el registro temporal t0 metemos un 2
	#-- Lo podemos hacer. El valor de los registros t puede cambiar en cualquier momento
	li $t0, 2

	#-- Multiplicar a0 * 2 y dejar resultado en V0
	mul $v0, $a0, $t0

	jr $ra

```
## Recursividad. Cálculo del factorial

* Programa del factorial
* Ejemplo de profundidad n

```asm
	.data
msg:	.asciiz "El factorial de 5 es: "

	.text
	
	#--- Imprimir cadena antes del calculo
main:	la $a0, msg
	li $v0, 4
	syscall
	
	#-- Calcular el factorial de 3
	li $a0, 3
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
* Simulación en la pizarra
* Ejercicios: Optimización! (próximo día)

