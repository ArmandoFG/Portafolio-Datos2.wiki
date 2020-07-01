Estructuras de almacenamiento externo

Es un conjunto de discos que funcionan en conjunto formando una sola unidad lógica.

Mirroring:
Es cuando diversos discos tienen repetida información a través de ellos.

Striping:
En esta forma de configuración, se tienen secuencias de bloques guardados a través de los distintos discos que componen el RAID.

Bit de paridad:
indica si el número de bits con un valor de 1 en un conjunto de bits es par o impar.

Diferentes tipos de raid:

Raid 0: 
No tiene tolerancia a fallos, si un disco falla, fallan los demas discos.
Permite el acceso en paralelo.
Necesita minimo dos discos

Raid 1:
Funciona con mirroring.
No hay paridad.
Hay redundancia
Necesita mínimo dos discos.

Raid 2:
No es muy usado.
Striping a nivel de bit.
Raid 3:
Paridad dedicada.
Los discos rotan sincronizados
Raid 4:
Striping a nivel de bloque
Todo el dato de paridad se almacena en un disco.
Cada disco opera de forma independiente.
Se pueden resolver operaciones de forma en paralelo

Raid 5:

Striping a nivel de bloque.
Paridad distribuida en todos los discos.
Tolerancia a fallos.
No falla si se pierde un disco.
Requiere al menos dos discos.
Tiene buena redundancia.
Se hacen lecturas rápidas y escrituras lentas. Debido a la paridad.

Usa xor para reconstruir datos.

Raid 6:
Striping a nivel de bloque.
Doble paridad.

Raid 1 + 0, 0 + 1:
Tiene mirroring.
Tiene striping.
Los discos primarios hace mirroring en los discos secundarios.
Es la mejor opcion para aplicaciones criticas.
Minimo 4 discos.
Excelente redundancia.


