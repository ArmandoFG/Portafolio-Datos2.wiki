-Gestión de memoria

-Como se gestiona la memoria de un programa

Un programa en ejecución  tiene una estructura bien definida.

Memory layout

![](https://doafco.com/wp/wp-content/uploads/2019/08/image-4.png)

# Stack

Es una estructura de datos que funciona en LIFO 
Esta compuesto por stack frames, cada uno de estos es una función de llamada.
Cuando se llama una nueva función, un nuevo stack frame es insertado en el stack.
Cuando se retorna la función, el stack frame es removido.
Cada stack frame debe tener una linea de retorno, parámetros llamados en la función, variables de una nueva función llamada.
Es auto gestionable.
Al liberar un stack frame el almacenamiento donde este estaba se libera.
Se interactua indirectamente con el stack, con el llamado a funciones.

# Heap
El programador interactua directamente con el heap, ya se almacenando, liberando o cambiando el tamaño de los bloques asignados en memoria

Operaciones en c
malloc asignar memoria
calloc asignar memoria
realloc cambiar tamaño de memoria
free liberar memoria

Cuando no se libera una parte de la memoria, esto ocasionara perdida de memoria.

Compactar la memoria es agrupar espacios disponibles por fragmentacion de memoria, esto tiene un alto costo.

Cuando usar el heap o el stack

Usar heap cuando se ocupe asignar grandes bloques de memoria

Si tengo estructuras que van a crecer dinamicamente deben estar en el heap.

Usar stack cuando se usan variables conocidas, que no van a crecer dinamicamente.


# Gestión de memoria en C++

Es una de las caracteristicas mas poderosas de C.
Uno no almacena el valor directamente, solo una referencia en memoria.
Un puntero es un tipo especial de dato.
Cualquier variable puntero toma la misma cantidad de espacio, un integer.
Para asignar valor un puntero se debe usar el &
Para obtener el valor del puntero se usa * 

Tarea
Como manejar llamadas recursivas en el stack.
Diferencia entre calloc y malloc.


Para obtener multiprogramacion se pueden usar hilos, intercambio.
