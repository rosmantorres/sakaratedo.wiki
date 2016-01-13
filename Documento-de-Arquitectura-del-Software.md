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