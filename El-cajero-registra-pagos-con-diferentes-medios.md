## User Story   

**Descripción:** Como Cajero puedo registrar el pago de facturas de todo tipo pertenecientes al sistema de la concesionaria.

Tipo de User Story: feature   
Esfuerzo estimado: 8 hrs   
Prioridad: Alta   

***

## Requerimientos asociados
**REQ-INF:31** Vista de Cajero

**REQ-UI:01** El sistema permitirá al cajero buscar por ID, facturas.    
**REQ-UI:02** El sistema permitirá al cajero ver, en una tabla, una lista de facturas.    
**REQ-UI:03** El cajero seleccionara una factura y la pagara con uno de los distintos medios de pagos dichos en el enunciado del TP.   
    
***

## Criterios de aceptación
1. La factura seleccionada pasara por un cambio de estado  de IMPAGA a PAGA. 
2. El pago generara un ingreso al sistema.

### Pruebas de aceptación de usuario
>Test ID: 01    
Descripción: El cajero completa un pago.    
Input: Número de ID factura.    
Output: Se muestra la información del cambio de estado  de la factura.   
