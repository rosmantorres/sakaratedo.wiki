Casos de uso del Carrito de compra de SAKARATE.



{|
!Caso de Uso
|SAK_CU_16_01: Agregar Producto 
|-
!Precondición
|PRECONDICION: Tener el producto listado en el menú de inventario y tener sesión iniciada.  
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
