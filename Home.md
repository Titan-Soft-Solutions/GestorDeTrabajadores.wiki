# Gestor de Trabajadores
Gestor de Trabajadores es el proyecto de una aplicación creada a medida para Grupo Eulen, que les permitirá gestionar su plantilla de trabajadores de manera informatizada.

## Captura inicial de requisitos
El cliente en una serie de reuniones ha pedido cuatro funcionalidades básicas. La aplicación debe poder añadir información sobre nuevos trabajadores. Del mismo modo, desea que ésta pueda buscar dichos trabajadores para poder visualizar sus datos, y en caso de necesitar modificación, que se pueda realizar. También ha pedido que se pueda borrar toda información referente a un trabajador concreto.

Con estos datos se ha elaborado una lista de requisitos que cumplan todo lo hablado con el cliente.

RF.1 La aplicación gestora de trabajadores tiene que poder añadir información sobre un nuevo trabajador.  
RF.2 La aplicación gestora de trabajadores tiene que poder borrar toda información sobre un trabajador.  
RF.3 La aplicación gestora de trabajadores tiene que poder modificar información sobre un trabajador.  
RF.4 La aplicación gestora de trabajadores tiene que poder buscar información sobre un trabajador.  

## Especificación inicial y priorización de los casos de uso

A partir de los requisitos obtenidos en la primera reunión con el cliente, se ha decidido crear un caso de uso para cumplir con cada requisito funcional:
![](https://github.com/Titan-Soft-Solutions/GestorDeTrabajadores/blob/master/Recursos/CDU%20General.jpg)

Caso de uso 1: Añadir trabajador. Cumple Requisito Funcional 1   
Caso de uso 2: Borrar trabajador. Cumple Requisito Funcional 2   
Caso de uso 3: Modificar trabajador. Cumple Requisito Funcional 3   
Caso de uso 4: Buscar trabajador. Cumple Requisito Funcional 4  

Estos casos de uso se priorizarán teniendo en cuenta el valor de negocio de cada uno de ellos y los riesgos y dependencias que pueda haber entre ellos:

* Caso de uso 1: Añadir trabajador
  * Se le asigna prioridad 1, puesto que el poder agregar trabajadores a la base de datos supone un mayor interés para el cliente que cualquier otra funcionalidad. Además, el resto de casos de uso dependen de que haya trabajadores insertados en el sistema.
* Casos de uso 2 y 4: Borrar trabajador y Buscar trabajador.
  * Se les asigna prioridad 2, puesto que suponen el mismo valor de negocio al cliente, aportando menor valor que el caso de uso 1 y mayor valor que el caso de uso 3.
* Caso de uso 3: Modificar trabajador
  * Se le asigna prioridad 3, ya que el valor aportado es el menor de todos los casos de uso, y por tanto el que menos urge implementar.


## Planificación
El resultado de la planificación del proyecto es el siguiente.

| Iteración | Etapa | Fecha Inicio | Fecha Fin | Trabajo | Costo
| :--------:|:-----:| :-----------:| :--------:| :------:| :---:
|0	|Inicio	        |02/12/15	|02/12/15	|7h	|70€
|1	|Elaboración	|03/12/15	|04/12/15	|10h	|265€
|2	|Construcción	|03/04/15	|04/12/15	|7h	|175€
|3	|Construcción	|04/12/15	|05/12/15	|6h	|160€
|4	|Construcción	|04/12/15	|05/12/15	|6h	|105€
|5	|Transición	|05/12/15	|07/12/15	|6h	|135€
| 	| 	 	|               |TOTAL	        |42h	|910€

Para obtener el coste total que supondría a nuestra empresa  la realización de este proyecto, habría que agregar una serie de costes de producción, prorrateados entre los distintos proyectos que se están llevando a cabo, por lo que el total ascendería a 933,32€.

Puede acceder a una descripción más detallada de la misma en [este enlace](https://github.com/Titan-Soft-Solutions/GestorDeTrabajadores/wiki/Planificaci%C3%B3n).
## Actas 
Aquí se enlaza a todas las actas de reunión de la empresa, no sólo las relacionadas con el proyecto.

* [2015-09-29](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-09-29.pdf)
* [2015-10-07](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-10-07.pdf)
* [2015-10-13](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-10-13.pdf)
* [2015-10-14](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-10-14.pdf)
* [2015-11-05](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-11-05.pdf)
* [2015-11-10](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-11-10.pdf)
* [2015-11-12](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-11-12.pdf)
* [2015-11-13](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-11-13.pdf)
* [2015-11-16](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-11-16.pdf)
* [2015-11-17](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-11-17.pdf)
* [2015-11-30](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-11-30.pdf)
* [2015-12-01](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta2015-12-01.pdf)
* [2015-12-02-Mañana](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-12-02%20-%20Ma%C3%B1ana.pdf)
* [2015-12-02-Tarde](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta2015-12-02-Tarde.pdf)
* [2015-12-03](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta2015-12-03.pdf)
* [2015-12-04 Y 2015-12-05](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta2015-12-04yActa2015-12-05.pdf)
* [2015-12-07](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta2015-12-07.pdf)
* [2015-12-09](https://github.com/Titan-Soft-Solutions/Wiki/blob/master/Actas/Acta%202015-09-29.pdf)

