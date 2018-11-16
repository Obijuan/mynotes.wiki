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

#### Subrutina Tree_node_create

```asm
  # tree_node_create (val, left, right): crear un nuevo nodo con el valor indicado y
  # con los punteros a los subárboles y izquierdo y derecho indicados

tree_node_create:
  # Crear pila
  # Invocar sbrk syscall
  # Comprobar si queda memoria
  # Liberar pila
  # Retornar
  # end tree_node_create
```

#### Subrutina Tree_insert

```asm
  # tree_insert (val, root): crea un nuevo nodo y lo inserta en el árbol de forma
  # ordenada

tree_insert:
  # Crear pila
  # Crear un nuevo nodo, tree_node_create (val, 0, 0);
  jal tree_node_create
  ...
  # Insertar el nuevo nodo creado implementando el siguiente algoritmo en C
  # for (;;)
  # {
  #   root_val = root->val;
  #   if (val <= root_val) // Recorrer subárbol izquierdo
  #   {
  #      ptr = root->left;
  #      if (ptr != NULL)
  #      {
  #        root = ptr;
  #        continue;
  #      }
  #    else
  #    {
  #      root->left = new_node;
  #      break;
  #    }
  #  }
  #  else // Recorrer subárbol derecho
  # {
  #    // Igual que para el subárbol izquierdo
  # }
  # Liberar pila
  # Retornar
# end tree_insert
```

#### Tree_print

```asm
# tree_print(tree): recorre el árbol de forma inorder imprimiendo el
# valor de cada nodo. Código C equivalente:
# void tree_print (tree_t *tree)
# {
#   if (tree != NULL)
#   {
#     tree_print (tree->left);
#     printf ("%d\n", tree->val);
#     tree_print (tree->right);
#   }
# }

tree_print:
  # Crear pila
  ...
  jal tree_print # Recursivo por la izquierda
  ...
  jal tree_print # Recursivo por la derecha
  ...
  # Liberar pila
  # Retornar
# end tree_print
```


