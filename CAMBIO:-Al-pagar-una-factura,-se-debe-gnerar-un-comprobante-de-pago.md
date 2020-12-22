## User Story   

**Descripción:** CAMBIO: Al pagar una factura, se debe gnerar un comprobante de pago

Tipo de User Story: feature   
Esfuerzo estimado: 4 hrs   
Prioridad: Media   

***

## Requerimientos asociados

**REQ-UI:01** El sistema genera un ticket que sirve como comprobante, queda registrado en sistema.    
**REQ-UI:02** Los tickets se guardan en sistema.    
    
***

## Criterios de aceptación
1. Se genera el ticket , a la vez que se genera un ingreso para la concesionaria. 
2. El comprobante esta vinculado a una sola factura.

### Pruebas de aceptación de usuario
>Test ID: 01    
Descripción: Se paga una factura.    
Input: Factura IMPAGA.    
Output: Se muestra Ticket.   

**Input** 
* DNI: Factura impaga