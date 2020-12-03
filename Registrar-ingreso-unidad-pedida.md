## User Story   

**Descripción:** Como Gerente quiero registrar el ingreso de unidad pedida para después poder efectuar la entrega al cliente.         

Tipo de User Story: feature   
Esfuerzo estimado: 4 hrs   
Prioridad: Alta   

***

## Requerimientos asociados
**REQ-INF:40** Como gerente puedo registrar ingreso unidad pedida

**REQ-UI:01** El sistema permitirá al Gerente seleccionar un pedido de la tabla y registra su ingreso.    
**REQ-UI:02** El sistema debe mostrar un mensaje de ingreso.   

***

## Criterios de aceptación 
1. Se considerará como aceptada la historia de usuario si se cumplen con los requisitos **REQ-INF:40**, **REQ-UI:01** y **REQ-UI:02**.

### Pruebas de aceptación de usuario
>Test ID: 01    
Descripción: El Gerente selecciona un pedido y registra el ingreso.    
Input: El usuario selecciona desde la tabla un pedido y presiona el botón de ingreso de unidad.   
Output: El sistema registra el ingreso, guardando en el pedido, la fecha de ingreso y el usuario. Luego, muestra un mensaje.

>Test ID: 02      
Descripción: El Gerente registra el ingreso sin seleccionar un pedido.    
Input: El usuario presiona el botón de ingreso de unidad.   
Output: El sistema no debe tomar acción.
