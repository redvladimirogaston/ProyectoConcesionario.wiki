## User Story   

**Descripción:** Como Gerente quiero registrar pedidos de unidad vendida para luego registrar la entrega   

Tipo de User Story: feature   
Esfuerzo estimado: 12 hrs   
Prioridad: Alta   

***

## Requerimientos asociados
**REQ-INF:41** Como gerente puedo registrar pedido unidad   

**REQ-UI:01** El sistema permitirá al usuario mostrar todos las solicitudes de pedido de unidad.    
**REQ-UI:02** El sistema debe mostrar en una tabla la información del pedido.   
**REQ-UI:03** El sistema debe mostrar información de la unidad.        
**REQ-UI:04** El sistema debe mostrar información del cliente.   

***

## Criterios de aceptación
1. Datos a mostrar del pedido: Nro., Fecha, Precio, Estado.   
2. Se considerará como aceptada la historia de usuario si se cumplen con los requisitos **REQ-INF:41**, **REQ-UI:01**, **REQ-UI:02**, **REQ-UI:03** y **REQ-UI:04**.

### Pruebas de aceptación de usuario
>Test ID: 01    
Descripción: El Gerente quiere ver todas las solicitudes de pedidos.   
Input: El usuario presiona botón para buscar los pedidos.   
Output: El sistema retorna un tabla con información de los pedidos.   

>Test ID: 02    
Descripción: El Gerente quiere ver la información del pedido, y de cliente.   
Input: El usuario presiona botón para buscar los pedidos y selecciona uno.   
Output: El sistema muestra la información de vehículo pedido y del cliente.

>Test ID: 03    
Descripción: El Gerente quiere registrar un pedido.   
Input: El usuario presiona botón para buscar los pedidos y selecciona uno. Posteriormente presiona un botón para registrar el pedido.
Output: El sistema registra el pedido y muestra un mensaje.   