## User Story   

**Descripción:** Como Supervisor puedo registrar la entrega de vehículo de taller

Tipo de User Story: feature   
Esfuerzo estimado: 8 hrs   
Prioridad: Alta   

***

## Requerimientos asociados
**REQ-INF:30** Registro entrega de vehículos

**REQ-UI:01** El sistema permitirá al supervisor buscar por DNI, los vehículos listos para entregar.    
**REQ-UI:02** El sistema permitirá al supervisor ver, en una tabla, los vehículos listos para entregar.    
**REQ-UI:03** Información a mostrar en la tabla : ID, DNI, NOMBRE Y APELLIDO, MARCA DE AUTO, MODELO DE AUTO, COLOR, PATENTE.   
    
***

## Criterios de aceptación
1. Se genera una entrega de vehículo cuando la orden de trabajo tenga sus facturas PAGA y sus presupuestos en estado FINALIZADO. 
2. Se considerará como aceptada la historia de usuario si se cumplen con los requisitos **REQ-INF:06**, **REQ-UI:01** y **REQ-UI:02**.

### Pruebas de aceptación de usuario
>Test ID: 01    
Descripción: El Supervisor completa el campo de DNI y busca.    
Input: Número de DNI.    
Output: Se muestra la información del vehículo listo para retirar.   

**Input** 
* DNI: 33000000