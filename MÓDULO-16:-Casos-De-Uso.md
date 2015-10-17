Casos de uso del Carrito de compra de SAKARATE.



{|
!Caso de Uso
|SAK_CU_16_01 Agregar Producto 
|-
!Precondición
|Tener el producto listado en el menú de inventario y tener sesión iniciada.  
|-
!Condición Final de Éxito
|Se ha agregado el producto exitosamente al carrito de compras en la sesión del cliente.   
|-
!Condición Final de Fallo
|No se pudo agregar el producto al carrito del cliente.   
|-
!Actor Primario
|*Usuario
*Atleta 
*Entrenador
|-
!Disparador 
|El actor selecciona el botón de -> “Agregar al Carrito” en la lista de productos de compra.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El actor presiona el botón de agregar al carrito en el sistema de compra de los productos.
# El sistema registra el producto para asociarlo al carrito de compras.
# El sistema mostrará un mensaje de éxito de que el producto fue registrado. El Caso de Uso termina.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
2-A. El sistema no pudo registrar exitosamente el producto. 
:A1. El sistema mostrara un mensaje de error 
:A2. El caso de uso termina. 
|-
|}






{|
!Caso de Uso
|TOT_CU_1_1_1 Iniciar Sesión 
|-
!Precondición
|El usuario o administrador debe estar registrado en el sistema TOTEM
|-
!Condición Final de Éxito
|El usuario o administrador inició la sesión éxitosamente. 
|-
!Condición Final de Fallo
|El usuario o administrador no pudo iniciar sesión. El usuario o administrador no está registrado en el sistema TOTEM.
|-
!Actor Primario
|*Usuario
*Administrador
|-
!Disparador 
|El usuario o administrador ingresa al sistema TOTEM
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El usuario o administrador ingresa al sistema TOTEM.
# El sistema despliega la pantalla de Inicio de Sesión.
# El usuario o administrador ingresa los datos de Nombre de Usuario y Contraseña. 
# El sistema verifica la existencia del usuario en el sistema y permite el ingreso del usuario al sistema.
# El sistema despliega la pantalla principal del sistema TOTEM. El Caso de Uso termina.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
4-A. El usuario o administrador que se ingresó no está registrado en la base de datos.
:A1. El sistema notificará al usuario que debe ingresar un Nombre de Usuario que esté registrado en la base de datos.
:A2. CU_7_1_1_1 Registro de Usuario 
:A3. El caso de Uso Termina. 
4-B. La clave que el usuario o administrador introdujo no concuerda con la almacenada en la base de datos.
:B1. Volver al paso 1.
|-
|}