# User Story   
**Descripción:** Como supervisor puedo consultar turnos para poder verificar que puedo registrar una orden de trabajo para un cliente.   

Tipo de user story: feature
Esfuerzo estimado: 5  
Tamaño: S  
Prioridad: Baja   

***

# UAT planificadas  

>Test id:01  
>PRE-01: Existe al menos un turno registrado en la fecha 20/10/2020  
>entrada: [fecha: 20/10/2020]  
>respuesta esperada: El sistema presenta un listado con los turnos planificados para la fecha.   

>Test id:02  
>PRE-01: No existen turnos registrados en la fecha 20/11/2020  
>entrada: [fecha: 20/11/2020]  
>respuesta esperada: El sistema no presenta un listado de turnos planificados para la fecha.  

>Test id:03  
>PRE-01: Existe un cliente registrado con dni 55999999 que posee un turno en la fecha 20/12/2020  
>entrada: [dni: 55999999]  
>respuesta esperada: El sistema presenta el turno planificado del cliente.   

>Test id:04  
>PRE-01: Existe un cliente registrado con dni 55999991 y no posee un turno en la fecha 20/12/2020  
>entrada: [dni: 55999991]  
>respuesta esperada: El sistema no presenta un turno planificado del cliente para la fecha.

# Criterios de aceptación   

Se considerará la historia de usuario como finalizada en el caso de que las UAT planificadas pasen de forma exitosa.