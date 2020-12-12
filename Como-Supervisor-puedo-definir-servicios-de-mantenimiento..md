# Como Supervisor puedo definir servicios de mantenimiento  
**Descripción:** Como supervisor quiero poder definir servicios de mantenimiento que consisten en una serie de trabajos y repuestos que se utilizan para realizar los mantenimientos de los vehículos de taller.

Tipo de user story: feature  
Esfuerzo estimado: 12  
Tamaño: B  
Prioridad: Alta  
### Requisitos asociados
***
 

**REQ-INF:01** El sistema debe permitir seleccionar repuesto y cantidad para agregar al servicio.  
**REQ-INF:02** El sistema debe ingresar descripción, precio y horas estimadas de trabajo para realizar el servicio.  
**REQ-INF:03** El sistema debe permitir ingresar un nombre para el servicio.  
**REQ-INF:04** El sistema debe permitir ingresar una comentario del servicio.  
**REQ-INF:05:** La cantidad del repuesto seleccionado debe ser un número entero positivo.  
**REQ-INF:06:** El precio del trabajo debe ser un número positivo.  
**REQ-INF:07:** Las horas estimadas de trabajo debe ser un número entero positivo.  
**REQ-UI1:** Los repuestos se deben seleccionar de una tabla.

# Pruebas de aceptación de usuario:
> Test id: 01  
descripción: El admin completa los datos del formulario y la operación se ejecuta con éxito.  
input: El usuario introduce los siguientes datos ( * ) obligatorios. output: El sistema guarda el nuevo servicio de mantenimiento. 

( * )  

* Nombre.  
* Comentario.  
* Selecciona un repuesto de la lista de disponibles.Ingresa una cantidad para el repuesto.  
* Agrega el repuesto a la lista de repuestos para el service.  
* Ingresa descripción, precio y horas estimadas para el trabajo.  
* Agrega el trabajo a lista de trabajos a realizar para el el servicio de mantenimiento.

> Test id: 02  
descripción: El admin completa los campos obligatorios del formulario y la operación falla.  
input: El usuario olvida ingresar alguno de los datos obligatorios output: El sistema muestra un mensaje de error. 

# Criterios de aceptación   

Se considerará la historia de usuario como finalizada en el caso de que las UAT planificadas pasen de forma exitosa.