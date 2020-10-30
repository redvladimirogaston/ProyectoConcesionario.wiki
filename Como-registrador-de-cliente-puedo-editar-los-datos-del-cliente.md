# User Story   
**Descripción:** Como registrador puedo editar la información de un cliente para mantenerla actualizada.   

Tipo de user story: feature
Esfuerzo estimado: 4  
Tamaño: B  
Prioridad: Baja   
### Requisitos asociados
***
 

**REQ-INF:01** El sistema deberá con posterioridad de la ejecución de una solicitud de registro de cliente persistir en el repositorio los siguientes datos.  

Datos personales

* Nombre y Apellido
* DNI
* Teléfono
* Email
* Calle
* Atura
* Piso
* Departamento
* Localidad  

**REQ-INF02:** Nombre solo debe incluir letras y espacios.  
**REQ-INF03:** DNI solo debe incluir números.  
**REQ-INF04:** Teléfono solo debe incluir números, espacios y signos + y -.  
**REQ-INF05:** Formato de email válido: usuario@origen.dominio.  
**REQ-INF06:** Calle solo debe incluir letras, espacios y números.  
**REQ-INF07:** Altura solo debe incluir números.  
**REQ-INF08:** Piso solo debe incluir números.  
**REQ-INF09:** Departamento solo debe incluir letras y números.  
**REQ-UI01:** La localidad debe poder seleccionarse desde una lista desplegable.  
**REQ-UI02:** Se deben mostrar los datos actuales del cliente.

# Pruebas de aceptación de usuario:
> Test id: 01  
descripción: El admin completa los campos obligatorios del formulario y la operación se ejecuta con éxito.  
input: El usuario introduce el siguiente juego de datos ( * ) output: El sistema que los datos del cliente fueron actualizados correctamente.  

( * )  

|  |input  |
|--|--|
| Nombre y Apellido | una001 |
|DNI|12345678|
| Teléfono| 11-1111-1111 |
| Email| uap@mail.com |
| Calle| str001 |
| Atura| 1010 |
| Piso| 1 |
| Departamento| a |
| Localidad| loc001 |

> Test id: 02  
descripción: El admin completa los campos obligatorios del formulario y la operación falla.  
input: El usuario introduce el siguiente juego de datos ( * ) output: El sistema muestra un mensaje de error. 

( * )  

|input |#01|#02|#03|#04|#05|#06|#07|#09|
|--|--|--|--|--|--|--|--|--
|Nombre y Apellido|una002!|una001|una001|una001|una001|una001|una001|una001|
|DNI|12345678|123465678?|12345678|12345678|12345678|12345678|12345678|12345678|
| Teléfono|11-1111-1111|11-1111-1111|11-1111-111@|11-1111-1111|11-1111-1111|11-1111-1111|11-1111-1111|11-1111-1111
| Email|uap@mail.com|uap@mail.com|uap@mail.com|uapmail.com|uap@mail.com|uap@mail.com|uap@mail.com |uap@mail.com |
| Calle| str001 | str001 | str001 | str001 | str00? | str001 | str001 | str001 |
| Atura| 1010 | 1010 | 1010 | 1010 | 1010 | 101a | 1010 | 1010 |
| Piso| 1 | 1 | 1 | 1 | 1 | 1 | p | 1 |
| Departamento| d1 | d1 | d1 | d1 | d1 | d1 | d1 | d?|
| Localidad| loc001 |loc001 |loc001 |loc001 |loc001 |loc001 |loc001 | loc001 |

# Criterios de aceptación   

Se considerará la historia de usuario como finalizada en el caso de que las UAT planificadas pasen de forma exitosa.