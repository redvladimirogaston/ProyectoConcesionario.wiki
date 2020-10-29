# User Story   
**Descripción:** Como Logger puedo autenticarme para poder iniciar sesión para operar las funcionalidades del sistema.   

Tipo de user story: feature
Esfuerzo estimado: 5  
Tamaño: S  
Prioridad: Baja   

***

### **Requisitos asociados**   

REQ-INF01: El nombre de usuario debe ser un email con una longitud de no más de 50 caracteres.  
REQ-INF02: El nombre de usuario debe estar en minuscula.  
REQ-INF03: El password de usuario debe ser una cadena de caracteres que posea al menos un dígito y un caracter especial.
REQ-INF04: El password de usuario debe poseer una longitud de no menos de seis y no mas de ocho caracteres ambos inclusive.  
REQ-INF05: Tanto el nombre de usuario como el password no puede tener caracteres vacíos.   

# UAT planificadas  

>Test id:01  
>PRE-01: Los datos en cuenta de usuario, con usuario y password corresponden a un usuario registrado activo.  
>entrada: [email: johndoe@mail.com][password:vigote1.]
>respuesta esperada: El sistema autentica los datos y le permite el acceso.   

>Test id:02  
>PRE-01: Los datos en cuenta de usuario, con usuario y password corresponden a un usuario registrado inactivo.  
>entrada: [email: johndoe2@mail.com][password:vigote2.]
>respuesta esperada: El sistema autentica los datos y no le permite el acceso.   

>Test id:03  
>PRE-01: Los datos en cuenta de usuario, con usuario y password corresponden a un usuario no registrado.  
>entrada: [email: johndoe3@mail.com][password:vigote3.]
>respuesta esperada: El sistema no autentica los datos y no le permite el acceso.   

>Test id:04  
>PRE-01: Los datos en cuenta de usuario, con usuario y password corresponden a un usuario registrado activo.  
>entrada: [email: johndoe@mail.com][password:vigote1.]
>respuesta esperada: El sistema autentica los datos y le permite el acceso.   

>Test id:05  
>PRE-01: Los datos ingresados usuario o password no cumplen con REQ-INF[01-05].  
>entrada: [email: johndoemail.com][password:vigote123.]
>respuesta esperada: El sistema verifica que los datos ingresados no son válidos y no permite el acceso.   

# Criterios de aceptación   

Se considerará la historia de usuario como finalizada en el caso de que las UAT planificadas pasen de forma exitosa.