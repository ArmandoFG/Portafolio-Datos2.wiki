# Testing

Es el proceso de ejecutar un programa con la intención de encontrar errores.


TDD o Test-Driven Design (desarrollo dirigido por tests) es una práctica de programación que consiste en escribir primero las pruebas (generalmente unitarias), después escribir el código fuente que pase la prueba satisfactoriamente y, por último, refactorizar el código escrito. Con esta práctica se consigue entre otras cosas: un código más robusto, más seguro, más mantenible y una mayor rapidez en el desarrollo.


Testing dos tipos

De caja negra: 

Son pruebas funcionales. Se parte de los requisitos funcionales, a muy alto nivel, para diseñar pruebas que se aplican sobre el sistema sin necesidad de conocer como está construido por dentro.

![](https://lh3.googleusercontent.com/proxy/LSMKV1PGryPJyh73Sq2gW7RSs_n6IO3wWhsjACn5vT8jko1zKEWGYFquh77APE5knAUgqDUX76TcSc_BTfNtmcWjZqPIFDcLuQIWIcUe_aplZDcD3G8SCw9RVIeVr4IphZKMQjuRI36CyZJYVGe8Y_y_x62TW38)

De caja blanca:

Son pruebas estructurales. Conociendo el código y siguiendo su estructura lógica, se pueden diseñar pruebas destinadas a comprobar que el código hace correctamente lo que el diseño de bajo nivel indica y otras que demuestren que no se comporta adecuadamente ante determinadas situaciones.

![](https://www.xenonstack.com/images/insights/xenonstack-what-is-white-box-testing.png)


Tipos de tests:

Instalación
Compatibilidad
Regreción
Aceptación
Alpha 
Beta
Funcional
Accesibilidad
Seeguridad

Hay diferentes niveles de testing:

Unit testing:
Es testing de caja blanca, trata de testear los diferentes modulos.

Características: 
Que se automatice 
Fácil de implementar
Cualquiera debe ser capaz de correrla
Debe Correr rápido
(xUnit)

Integration testing:


Component interface testing:

System testing:


# Caracteristicas para saber si el software apesta:

Rigidez: Tendencia de un software a ser dificil de cambiar.
Fragilidad: Tendencia de un programa a romperse.
Inmovilidad: Partes del sistema que se pueden reutilizar pero pueden ser dificiles y riesgosos de cambiar.
Viscosidad: 
Complejidad innecesaria: Contiene elementos que no son utiles.
Repetición innecesaria: Estructuras repetidas que pueden ser una sola.
Opacidad: Es difícil de entender. 

# Como evitar que el software apeste
