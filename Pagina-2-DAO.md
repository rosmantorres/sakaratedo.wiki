###Metas de la Arquitectura y Restricciones 
==== 

La arquitectura se escogió de esta manera para tener un mejor control y orden de código, además de poder distinguir y distribuir las responsabilidades del sistema, también al hacer el proyecto de esta manera garantizamos escalabilidad, usando un código que es fácil de entender y fácil de agregar nuevas funcionalidades y también se consigue un código que es fácil de mantener. Con la delimitación de las responsabilidades conseguimos un proyecto con alta cohesión y bajo acoplamiento. 


###Metas 
==== 
La meta principal por la cual se estructuró el proyecto de esta manera es la de conseguir un diseño modular que dividiera las responsabilidades del proyecto en diferentes capas de tal manera que la capa de Interfaz solo conozca la capa Lógica, la capa Lógica conoce la capa de Datos solamente, y la capa de Datos se conecta con la base de datos. 



###Restricciones 
==== 
Las restricciones que este tipo de diseño implica es la inhabilidad de poder comunicar dos capas que no corresponden, por ejemplo: la capa lógica no debería conocer la capa de interfaz y la capa de interfaz no debería conocer la capa de datos ni viceversa, lo cual implica que en algunos casos se tenga que extender el tiempo necesario para realizar algunas funcionalidad, lo cual lo contrarresta el hecho de que la arquitectura ofrece una capacidad para la reutilización de código, lo cual al final puede disminuir el tiempo necesario para realizar las funciones.





