###Introducción
==== 
El documento de arquitectura del software para el Sistema de gestión de documentos de análisis SA-KARATEDO, muestra el diseño arquitectónico del proyecto y el conjunto de partes en las que el sistema se dividió para asegurar un sistema más robusto, entendible y escalable, teniendo que cada división va destinado a un grupo de requerimientos funcionales que se deben de cumplir para la completitud del proyecto. El documento sirve de marco de referencia para guiar la construcción del software y estableciendo la estructura, funcionamiento e interacción entre las partes. 

###Propósito
====
El propósito de este documento es mostrar una visión global de la arquitectura usada para el desarrollo del software, así como las diferentes capas de: Datos, Lógica, Dominio, Excepciones, Interfaz y Pruebas Unitarias, así como también las herramientas seleccionadas y estándares. 


###Alcance 
====
El alcance va vinculado al documento de especificación de requerimientos que describe los requerimientos del sistema y con ello se proporciona una vista arquitectónica que cumpla con todos los requerimientos del documento anterior.


###Definiciones, acrónimos y abreviaturas
====
Nombre	Descripción
ERS	Especificación de Requerimientos de Software 
DAS	Documento de Arquitectura de Software 
Usuario	El usuario es empleado de SA-KARATEDO y tiene cierto rol en la empresa de desarrollo 
Administrador	El administrador es un empleado de SA-KARATEDO y tiene un rol de administrador del sistema 
Vista	Es una representación de un área de interés o perspectiva del sistema en alto nivel. 


###Referencias
====
Referencia	Título	Ruta	Autor
IEEE	Standard IEEE 830 - 1998 	
http://ayudantiasubb.files.wordpress.com/2008/06/ieee.pdf 	IEEE 
ERS	Especificación de Requerimientos del Software 
https://github.com/rosmantorres/sakaratedo 	Grupo de Desarrollo SA-KARATEDO 
Programación en capas	Arquitectura de N Capas 	
http://jtentor.com.ar/post/Arquitectura-de-N-Capas-y-N-Niveles.aspx 	Julio Tentor 
W3C	Estándares Webs 	
http://www.w3c.es/estandares/ 	W3C 


###Resumen
====
Este documento explica la arquitectura del software utilizada para el desarrollo del sistema de documentación de software SA-KARATEDO. Describiendo las vistas bajo las cuales el sistema se ha implementado, utilizando diagramas de casos de uso, diagramas de secuencia y cualquier artefacto que facilite dicha descripción. Explicando también como las vistas soportan los requerimientos funcionales y no funcionales que tienen alto impacto en las decisiones de la arquitectura del software. 

###Representación Arquitectónica
====
El sistema fue diseño usando una arquitectura de “n” capas, en este caso fueron una capa de Datos, una capa de Lógica de Negocios, una capa de Interfaz, una capa de Dominio, una capa de Excepciones y una capa de Pruebas Unitarias, aunque esta última funciona como un proyecto aparte que prueba el código del sistema principal, no como una capa funcional del sistema. 

La capa de Datos es aquella que está encargada de buscar información en la base de datos, cada módulo definió su propia clase para implementar métodos que construían el query para buscar la información necesaria de la base de datos, se estableció una clase que era la encargada de manejar la conexión y de ejecutar los métodos, también se establecieron las clases Parámetro y Respuesta para el manejo de los parámetros de los query y respuesta para almacenar la información extraída de la base de datos. 

La capa de Lógica de Negocio, es la encargada de manejar la lógica de la aplicación, es la que hacia las llamadas a las clases en la capa de Datos y es la que usaba esa información para realizar las operaciones necesarias de la aplicación, métodos como los de Encriptar, Desencriptar y Enviar Correo se encuentran en esta capa. Al igual que la capa Datos, la capa Lógica estaba separada por módulos, de tal manera que cada módulo tiene al menos una clase en la capa lógica. 

La capa de la interfaz es la encarga de mostrar la información a través de una interfaz de usuario, en este caso en una página web, y es la encargada de comunicarse con la capa de Lógica. La capa de interfaz debía tener la menor cantidad de código posible, ya que cualquier operación que quiera hacer se debería hacer desde la capa lógica. 

Las capas de Dominio y de Excepciones, son conocidas por todo el proyecto, de manera que tanto la Interfaz, como la capa Lógica y la capa de Datos conocen de ambas, ya que en las 3 capas se implementa el manejo de objetos del Dominio y el manejo de excepciones. 

En la capa de Dominio se definen todas las clases, con sus atributos y métodos que cubren los requerimientos del proyecto. En la capa de Excepciones, también separada por modulo, se consiguen las Excepciones de Lógica del proyecto con los posibles errores que podrían ocurrir en tiempo de ejecución y así capturarlos y controlar lo que sucede luego con el sistema. 




