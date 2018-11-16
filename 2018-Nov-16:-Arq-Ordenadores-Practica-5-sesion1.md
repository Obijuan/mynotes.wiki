# Contenido
# Reserva dinámica de memoria
## Parte I: Heap
* Mapa de memoria completo (Dibujo)
* Montículo: memoria dinámica gestionada por el sistema operativo
* **¡OJO!!** en este simulador no tenemos un servicio para liberar memoria, pero en la realidad lo haríamos
* ¿Por qué memoria dinámica? --> Para usar justo la memoria que necesitamos. Ni más ni menos
* ¿Cómo pedimos memoria al sistema operativo? --> Syscall **sbrk**. $a0: Número de **Bytes** requeridos. $v0: Puntero a la memoria reservada

## Parte II: Algoritmo de Ordenación Treesort

* Para practicar la reserva de memoria dinámica, haremos un programa que ordene los números que introduce el usuario por teclado. Usaremos el **0** como **centinela**: para indicar el fin de los datos
* Ejemplo: 8, 3, 15, -1, 5
* Dibujar árbol.  Num árbol Izquierdo < Num < Num árbol derecho
* Ejemplo: creación del árbol
* Ejemplo: Recorrido del árbol

## Parte III: Especificaciones

* Estructura de datos para el nodo:

```C
typedef struct _tree_t {
   int val;                // Número almacenado en el nodo
   struct _tree_t *left;   //-- Puntero al arbol izquierdo
   struct _tree_t *right;  //-- Puntero al arbol derecho
} tree_t;
```

* Cada nodo tiene 3 palabras: El número almacenado en el nodo, El puntero al árbol izquierdo, y el puntero al árbol derecho: **Total: 12 Bytes**

* Ejemplo de acceso al nodo

```asm
lw $s0, 0($t1)  #-- Lectura del valor
lw $s1, 4($t1)  #-- Lectura del puntero al árbol izquierdo
lw $s2, 8($t1)  #-- Lectura dle puntero al árbol derecho

sw $s0, 0($t1)  #-- Escritura del valor
sw $s1, 4($t1)  #-- Escritura puntero al árbol izquierdo
sw $s2, 8($t1)  #-- Escritura puntero al árbol derecho
```

### Pseudo código:

#### Programa principal

```asm
# Sugerencia de utilización de los registros
# $s0 – Nodo raíz del árbol
# $s1 – Siguiente número introducido por el usuario
# $s2 – Valor centinela (número 0)
main:
  ...
  # Paso 1: crear el nodo raíz
  # root = tree_node_create ($s2, 0, 0);
  ......
  jal tree_node_create
  ...

  # Paso 2: leer números e insertarlos en el árbol hasta leer el 0
  in_loop:
    ...
    jal tree_insert # tree_insert (number, root);
    ...
  end_in:

  # Paso 3: imprimir los subárboles izquierdo y derecho
  ...
  jal tree_print # tree_print(left_tree);
  ...
  jal tree_print # tree_print(right_tree);
  ...
# end main
```

