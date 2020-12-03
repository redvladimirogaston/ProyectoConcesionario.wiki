# User Story   
**Descripción:** Como Gerente puedo registrar desde un archivo lote de vehículos para que después se puede reflejar para la venta   

Tipo de User Story: feature   
Esfuerzo estimado: 20  
Prioridad: Alta   

## Requerimientos asociados
**REQ-INF:44** Como gerente puedo registrar un lote de vehículos nuevos para la venta

**REQ-UI:01** El sistema permitirá al gerente cargar un archivo que contenga los lotes de vehículos.   
**REQ-UI:02** El sistema debe mostrar la información de los vehículos disponibles para la venta.     
**REQ-UI:03** El sistema permitirá buscar información de los vehículos disponibles para la venta mediante filtros: Marca.    

***

## Criterios de aceptación
1. Se considerará como aceptada la historia de usuario si se cumplen con los requisitos **REQ-INF:44**, **REQ-UI:01**, **REQ-UI:02** y **REQ-UI:03**.    

### Pruebas de aceptación de usuario
>Test ID: 01    
Descripción: El Gerente busca todos los vehículos disponibles para la venta.    
Input: El usuario presiona botón para buscar todos los vehículos.       
Output: El sistema retorna la información de todos los vehículos.   

>Test ID: 02    
Descripción: El Gerente busca todos los vehículos disponibles para la venta de cierta Marca.    
Input: El usuario selecciona una Marca de vehículo presiona botón para buscar todos los vehículos.       
Output: El sistema retorna la información de todos los vehículos de esa Marca.   
