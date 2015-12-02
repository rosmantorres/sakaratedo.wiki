###Introducción
====
El documento de arquitectura del software para el Sistema informático que apoya el seguimiento y control de la gestión de los procesos administrativos cotidianos de  **SA-KARATEDO**, muestra el diseño arquitectónico del proyecto y el conjunto de partes en las que el sistema se dividió para asegurar un sistema más robusto, entendible y escalable, teniendo que cada división va destinado a un grupo de requerimientos funcionales que se deben cumplir. El documento sirve como marco de referencia para guiar la construcción del software y establecer la estructura, funcionamiento e interacción entre las partes.

###Propósito
====
El propósito de este documento es mostrar una visión global de la arquitectura usada para el desarrollo del software, así como las diferentes capas de: Datos, Lógica, Dominio, Excepciones, Interfaz y Pruebas Unitarias, así como también las herramientas seleccionadas y estándares.

###Alcance
====
El sistema de este proyecto de software tiene como nombre **SA-KARATEDO**, el cual esta enfocado en la automatización de los procesos necesarios para los Dojos, los cuales se pueden determinar por la gestión de las planillas, inventarios , matriculas, entre otras. La gestión de compra en el sistema permitirá que sea solicitada por cada Entrenador o Atleta que este en un Dojo específico, el cuál podrá generar cada pago a eventos, matriculas e implementos deportivos. El producto informático también permitirá consultar reportes necesarios para que el usuario (Atleta o Entrenador)este al tanto de cierta información que solicite. Los procesos contables de cada Dojo también serán registrados para llevar un histórico de las ganancias y pérdidas que se estén realizando y poder así llevar un control de la empresa. La asistencia de los atletas o entrenadores a los eventos que se estén efectuando forman parte para llevar el control de la participación de los miembros, como también se gestionará los tipos de eventos que se puedan aplicar para cada Dojo. En la participación de los atletas también es importante llevar un histórico de las cintas que están obteniendo con sus respectivas restricciones, a medida del tiempo.

 
 **SA-KARATEDO** se aplicará en: los Dojos a distancia destinada para cualquier centro de karate, proporcionando una nueva alternativa  de automatizar el sistema.  



###Personal Involucrado
====


#### Entrega 1
| Nombre        | Responsabilidad           | Modulo  |
| ------------- |:-------------:| -----:|
| Christian Vidal | Módulo de Ingreso y Recuperacón de Contraseña - Módulo de Gestión de Roles y Seguridad  | 1 - 2 |
| Rafael Perdomo | Módulo de Ingreso y Recuperacón de Contraseña - Módulo de Gestión de Roles y Seguridad  | 1 - 2 |
| Manuel Goncalves | Módulo de Ingreso y Recuperacón de Contraseña - Módulo de Gestión de Roles y Seguridad  | 1 - 2 |
| Jose Angel Soto | Módulo de Gestión de Organizaciones - Módulo de Gestión de Cintas  | 3 - 5 |
| Diana Moreno | Módulo de Gestión de Organizaciones - Módulo de Gestión de Cintas  | 3 - 5 |
| Yuneth Molina | Módulo de Gestión de Organizaciones - Módulo de Gestión de Cintas  | 3 - 5 |
| Jessika Daboin | Módulo de Gestión de Dojos     | 4 |
| José García | Módulo de Gestión de Dojos     | 4 |
| Javier Medina | Módulo de Gestión de Dojos     | 4 |
| Roysbert Salinas | Módulo de Gestión de Usuarios     | 6 |
| Roulo Rodriguez | Módulo de Gestión de Usuarios     | 6 |
| Maria G. Rodriguez | Módulo de Gestión de Usuarios     | 6 |
| Adriana Da Rocha | Módulo de Consulta de Atletas     | 7 |
| Melanie Godoy | Módulo de Consulta de Atletas      | 7 |
| Pedro Villarreal | Módulo de Consulta de Atletas      | 7 |
| Leopoldo Mirabal| Módulo de reportes      | 13 |
|Eduardo Pacheco| Módulo de reportes |13 |
|Rose Gómez| Módulo de reportes     | 13 |
|Maria Vargas| Módulo de Gestión de planillas  | 14 |
| Scheryl Palencia  | Módulo de Gestión de planillas    | 14 |
| Alberto Da Silva | Módulo de Gestión de planillas      | 14 |
|Alejandro Garcia | Módulo de Gestión de Compentencias | 12 |
|Enrique Nichols| Módulo de Gestión de Compentencias | 12 |
|Robert Galeano| Módulo de Gestión de Compentencias | 12 |
|Boris Treccani| Gestion de restricciones de cintas y eventos   |  8  |
|Istvan Bokor| Gestion de restricciones de cintas y eventos   |  8  |
|Cesar Rodriguez| Gestion de restricciones de cintas y eventos   |  8  |
|German Pérez |   Gestión de Tipos de eventos y Horarios  |  9   |
| Miguel Graterol | Gestión de Tipos de eventos y Horarios  |  9   |
|Jorge Gómez   | Gestión de Asistencia a Eventos - Gestión de Resultados de Competencias | 10 - 11 |
|Andreina Betancourt| Gestión de Asistencia a Eventos - Gestión de Resultados de Competencias | 10 - 11 |
| Armando Hernández| Gestión de inventario    |  15   |
|Alexandra Pérez  | Gestión de inventario  | 15 |
|Jose Andara | Gestión de inventario    |  15  |
|Minerva Verdugo| Gestión de compra    |  16| 
|Sandra Villamizar| Gestión de compra      |     16|
|Teddy Sears | Gestión de compra  |  16| 


###Definiciones, Acrónimos y Abreviaciones
=====
**Administrador:** El administrador es un empleado de Sa-karatedo y tiene un rol de administrador en el sistema.

**Atleta:** Es una persona que participa en el Dojo para la práctica de karate.

**Entrenador:** Es una persona que participa en el Dojo para dar clases de karate.

**DAS:** Es el Documento de Arquitectura de Software.

**Proyecto:** Es una planificación que consiste en un conjunto de actividades que se encuentran interrelacionadas y coordinadas.

**Caso de uso:** Es una descripción de los pasos o las actividades que deberán realizarse para llevar a cabo algún proceso.

**Requerimiento Funcional:** Describen la interacción entre el sistema y su ambiente independientemente de su implementación.

**Requerimiento no Funcional:** Describen aspectos del sistema que son visibles por el usuario que no incluyen una relación directa con el comportamiento funcional del sistema. Los requerimientos no funcionales incluyen restricciones como el tiempo de respuesta (desempeño), la precisión, recursos consumidos, seguridad, etc.

**BD (Base de Datos):** Es un conjunto de datos relacionados entre sí y almacenados sistemáticamente para su posterior uso.

**Gestión o Gestionar:** En este sistema específico se refiere a las operaciones CRUD es decir Agregar, Consultar, Modificar, Eliminar y dependiendo del caso Activar e Inactivar.

###Referencias
=====
**IEEE Standard IEEE 830 - 1998:**  http://ayudantiasubb.files.wordpress.com/2008/06/ieee.pdf IEEE

**DAS:** https://github.com/rosmantorres/sakaratedo/wiki

**Estándares Webs:** http://www.w3c.es/estandares/

###Resumen
=====
Este documento explica la arquitectura del software utilizada para el desarrollo del sistema de gestión de los procesos administrativos SA-KARATEDO . Describiendo las vistas bajo las cuales el sistema se ha implementado, utilizando diagramas de casos de uso, diagramas de secuencia y cualquier artefacto que facilite dicha descripción. Explicando también como las vistas soportan los requerimientos funcionales y no funcionales que tienen alto impacto en las decisiones de la arquitectura del software.

 