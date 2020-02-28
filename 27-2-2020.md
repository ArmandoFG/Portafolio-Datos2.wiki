# UML, patrones, calidad

UML: 
Es un lenguaje de modelado.

Formas de hacer nuestro trabajo:
1. Metodologías de desarrollo.
2.Herramientas.
3. Mejores prácticas.

# Paradigma orientada a objetos

Un objeto empaqueta datos y procesos.
Estos procesos son llamados métodos.
Los datos son llamados atributos.

Encapsulacion: el estado interno de un objeto se encapsulado, este no puede ser accedido directamente.

Un nombre de un método, parámetros y valores de retornos son llamados signature de un método.

Firma del metodo, ejemplo:
String setname(string name);

Un objeto tiene una clase, la clase define la implementación de un objeto.

Los objetos son creados por instanciar una clase.

Cuando uno instancia es creada, es alojado en la memoria de un objeto y asociadas a los métodos de la memoria.

¿Que es herencia?

Es una forma de crear una nueva clase en base a una clase existente.
Una subclase puede acceder a la mayoría de datos y operaciones definidas por el padre.

¿Que es una clase abstracta?
Es una clase donde no se debe crear instancias.
La subclase de una clase abstracta es llamada clase concreta.
Una clase abstracta puede implementar algunas operaciones o no, los no implementados son llamados métodos abstractos.

Sobrecarga y sobre escrita:
Sobrecarga: Tener dos funciones con el mismo nombre pero se diferencian por sus parametros.
Sobre escritura: cambiar los parámetros de un método.

Polimorfismo:

Extender una clase o aplicarle sobre escritura.
Dynamic binding sustituir objetos que tienen interfaces idénticas en el tiempo de ejecución.

Se puede reutilizar código con:
1.Herencias
2.Composición

En herencia se puede definir un objeto en términos de otro.

En composición, se puede reusar funcionalidades por assembling.

Acoplamiento y cohesión 

Acoplamiento:
Es el grado de dependencia entre módulos o clases

Cohesión:
Es el grado de relación que tienen los elementos a lo interno de cada modulo.


# UML

Una forma estándar para crear planos.

Porqué modelamos:
Construir modelos para comunicar la estructura de un sistema.
Construir modelos de visualisacion y control.
Para entender mejor un sistema.

Que es un modelo?
Es una simplificación de algo en la vida real.

UML esta compuesto por tres tipos de modelo:
Modelo funcional
Objeto funcional
Dinámico

# Diagrama de casos de uso:

Capturar el comportamiento de un sistema, subsistema, clases o componente.
Un caso de uso es una coherente unidad de expresar funcionalidades en términos de mensaje. 

![](https://i.pinimg.com/originals/d1/50/50/d15050517c2634bd424d1e7c2db0979e.png)

![](https://www.ecured.cu/images/c/cd/Notacion_de_caso_uso.jpeg)

# Diagrama de clases

Es una vista estática, captura la estructura de un objeto, incluye todos los datos de estructura y las operaciones.

![](https://diagramasuml.com/wp-content/uploads/2018/08/clases6.png)

MULTIPLICIDAD






