# Punteros

¿Cual es el valor de defecto de un puntero?

Un puntero es inicializado con un bad value.
Un puntero puede ser asignado con el valor especial null.
Null es igual a 0.
Al iniciar con null esto causa error en el tiempo de ejecución.
Derreferenciar obtener el valor de la variable el cual esta referenciando

Maneras de setear el valor de un puntero

El mas común es &

Manera de obtener el valor que referencia un puntero

Con el operador *

Propiedad de punteros:

Sharing:
Cuando hay varios punteros apuntado la misma dirección en memoria.
Esta se puede dividir en 

Shallow copy:
Tener dos punteros refenciando lo mismo en memoria.

Deep copy:
Se hace una copia del dato y se hace un nuevo espacio en memoria con el mismo valor, asi ya varios punteros no refencian el mismo espacio en memoria.
Comandos de deep copy:

memcpy, strcpy

# Maneras de declarar un arreglo:

