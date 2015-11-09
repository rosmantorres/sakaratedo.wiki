###Introducción
====
El documento de arquitectura del software para el Sistema informático que apoya el seguimiento y control de la gestión de los procesos administrativos cotidianos de SA-KARATEDO, muestra el diseño arquitectónico del proyecto y el conjunto de partes en las que el sistema se dividió para asegurar un sistema más robusto, entendible y escalable, teniendo que cada división va destinado a un grupo de requerimientos funcionales que se deben cumplir. El documento sirve de marco de referencia para guiar la construcción del software y estableciendo la estructura, funcionamiento e interacción entre las partes.

###Propósito
====
Esta documentación por medio del Wiki tiene como propósito dar a conocer y documentar cada una de las funcionalidades, requerimientos y requisitos del producto informático SA-KARATEDO. La documentación esta especialmente elaborada para los desarrolladores del sistema de Software **Sa-karatedo**, además de alguien más que presente algún interés por el mismo.

###Alcance
====
El sistema de este proyecto de software tiene como nombre **SA-KARATEDO**, el cual esta enfocado a automatizar los procesos necesarios para los Dojos, los cuales se pueden determinar por a gestión de las planillas, inventarios , matriculas, entre otras más. La gestión de compra en el sistema permitirá que sea solicitada por cada Entrenador o Atleta que este en un Dojo en específico el cuál podrá generar cada pago a eventos, matriculas, implementos deportivos, entre otros.El producto informático también permitirá consultar reportes necesarios para que el usuario (Atleta o Entrenador)este al tanto de cierta información que solicite. Los procesos contables de cada Dojo también serán registrados para llevar un histórico de las ganancias y pérdidas que se estén realizando y poder así llevar un control de la empresa. La asistencia de los atletas o entrenadores a los eventos que se estén efectuando forman parte para llevar el control de la participación de los miembros, como también se gestionará los tipos de eventos que se puedan aplicar para cada Dojo. En la participación de los atletas también es importante de llevar un histórico de las cintas que están obteniendo con sus respectivas restricciones, a medida del tiempo.

 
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


**ERS(Especificación de Requisitos de Software):** Es un conjunto de recomendaciones para la especificación de los requerimiento o requisitos de software el cuál tiene como producto final la documentación de los acuerdos entre el cliente y el grupo de desarrollo para así cumplir con la totalidad de exigencias estipuladas.

**Proyecto:** Es una planificación que consiste en un conjunto de actividades que se encuentran interrelacionadas y coordinadas.

**Minuta:** Apuntación que por escrito se hace de algo para tenerlo presente.

**Caso de uso:** Es una descripción de los pasos o las actividades que deberán realizarse para llevar a cabo algún proceso.

**Requerimiento Funcional:** Describen la interacción entre el sistema y su ambiente independientemente de su implementación.

**Requerimiento no Funcional:** Describen aspectos del sistema que son visibles por el usuario que no incluyen una relación directa con el comportamiento funcional del sistema. Los requerimientos no funcionales incluyen restricciones como el tiempo de respuesta (desempeño), la precisión, recursos consumidos, seguridad, etc.

**BD (Base de Datos):** Es un conjunto de datos relacionados entre sí y almacenados sistemáticamente para su posterior uso.

**Gestión o Gestionar:** En este sistema específico se refiere a las operaciones CRUD es decir Agregar, Consultar, Modificar, Eliminar y dependiendo del caso Activar e Inactivar.


###Resumen
=====
La documentación que se presenta en el Wiki, se detalla la descripción del producto informático, perspectiva del producto, funcionalidades del aplicativo, caracteristicas que tienen los usuarios que interactuan con el sistema, sus restricciones, asunciones y dependencias. Así como también los requerimientos funcionales y no funcionales, casos de uso y diagramas de casos de uso que caraterizan el sistema SA-KARATEDO, el cual esta organizado y dividido por módulos.

 