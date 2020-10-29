## User Story   

**Descripción:** Como Supervisor quiero registrar turnos para brindar servicio de taller

Tipo de User Story: feature   
Esfuerzo estimado: 10 hrs   
Prioridad: Alta   

***

## Requerimientos asociados
**REQ-INF:06** Registro de turnos del taller

**Datos personales**
* Nombre
* Apellido
* DNI
* Numero de teléfono
* Correo electrónico

**Información del turno**
* Fecha del turno

**REQ-UI:01** El sistema permitirá al supervisor escoger desde un calendario la fecha del turno.    
**REQ-UI:02** El sistema debe mostrar que datos son obligatorios para el formulario.    

***

## Criterios de aceptación
1. Se solicitan datos mínimos para el formulario: Nombre, Apellido, DNI y Fecha del turno.
2. Se considerará como aceptada la historia de usuario si se cumplen con los requisitos **REQ-INF:06**, **REQ-UI:01** y **REQ-UI:02**.

### Pruebas de aceptación de usuario
>Test ID: 01    
Descripción: El Supervisor completa los campos obligatorios del formulario y la operación se ejecuta con éxito.    
Input: El usuario introduce el siguiente juego de datos (ver Input)    
Output: El sistema retorna un mensaje notificando el estado de la operación.   

**Input** 
* Nombre: Usuario
* Apellido: Usuario
* DNI: 01234567
* Numero de teléfono: 1155555555
* Correo electrónico: ejemplo@dominio.com

**Información del turno**
* Fecha del turno: 01-01-1999
