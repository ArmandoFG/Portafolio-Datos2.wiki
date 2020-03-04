-Entrega de quiz1

# Diagrama de clase:

# Realización: 

![](https://slideplayer.es/slide/8141323/25/images/23/Diagrama+de+clases+de+UML%3A+La+Realizaci%C3%B3n.jpg)


# Diagrama de componentes:

Es un diagrama de módulos 
![](https://diagramasuml.com/wp-content/uploads/2018/08/comp9.png)

# Deployment Diagram:

# Diagrama de secuencia (modelo dinámico):
Se usa para formalizar los pasos y la comunicación entre objetos para realizar un proceso.


# Patrones de diseño

Es una regularidad discernible en el mundo o hecho por el hombre. 

Es una solución general re utilizable a problemas comunes.

Cada patrón tendrá:
Nombre
Problema
Solución
Consecuencias

Los patrones tienes dos categorías:

Propósito: Refleja lo que el patrón va a hacer.
Alcance: Especifica si el patrón aplica para clases o objetos.

Creacionales: Permite abstraer el proceso de instaciaciòn.

Encapsula los conocimientos sobre el uso de clases concretas.

Builder: 
Separa la construcción de un objeto complejo.

Aplica para crear objetos complejos y que deberían ser independientes de las partes que la construyen.

Consecuencias:
El builder esconde la estructura interna del producto.
Esconde como el producto obtiene e ensamblaje 
Clientes no necesita saber nada sobre las clases que definen el producto.
Diferentes directores pueden reutilizar builders.
El director devuelve el producto hasta que este finalizado.


Estructural: Estan relacionados con la Composición de clases y objetos,  describe formas de composicion de objetos.

Facade:
Proveer una interfaz unificada. Define una interfaz de alto nivel. 

Aplicaciòn

Consecuencias:
Protege al cliente de los componentes del subsistema, haciendo al subsistema facil de usar.

Adapter: Convierte una clase para que sea compatible con otra clase.

Coolaborations:
Los clientes llaman operaciones desde el adapter.

Aplica cuando:
Cuando se quiere usar una clase existente.

Consecuencias en class adapter:
No trabaja cuando se quiere adaptar una clase y a todas las subclases.

Consecuencias de un object adapter:
Puede agregar funcionalidades a todos los adaptados.
Es mas difícil de sobre escribir un comportamiento de un adaptado:

Comportamiento: 
Forma en la que deben interactuar clases y objetos.

Observer:
Define una dependencia de uno a muchos, para cuando un objeto sufre un cambio sea notificado a muchos.

Colaboraciones:
ConcreteSubject notifica a los observadores cuando un cambio ocurre.

Aplicar cuando:
Cuando la abtraccion tiene dos aspectps

Cuando un cambio de un objeto requiere cambiar otros

Consecuencias

Desacopla al subject del observador.
Soporta comunicacion masiva.
Es dificil para los observadores saber que cambio

Cadena de responsabilidad:

evitar el acomplamiento del que envia una solicitud y del que la recibe.

Colaboraciones:









