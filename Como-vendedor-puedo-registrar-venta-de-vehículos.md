# User Story   
**Descripción:** Como vendedor puedo registrar venta de vehículos.

Tipo de user story: feature
Esfuerzo estimado: 10   
Prioridad: Alta
### Requisitos asociados
***

**REQ-INF:01** Al momento de hacer el registro de la venta se debe persistir en la base de datos:

* Datos del Cliente al que se le realizó la venta.
* Datos del vehículo vendido.
* La modalidad de pago(Efectivo(*1) o financiado(*2))
* El monto a pagar.
* El Usuario Vendedor que realizó la venta.
* La fecha en que se realizó la venta.

(*1) Datos venta en efectivo:  
* Precio final a pagar por el Cliente con IVA incluido.

(*2) Datos venta financiada:  
* Financiera.
* El monto financiado.
* EL interés de la financiación.  
* Número de cuotas a pagar.  
* El monto de las cuotas.  
* Precio final del vehículo.  

**REQ-UI01:** El cliente se debe poder buscar por DNi (issue#56) o registrar uno nuevo (issue#58).  
**REQ-UI02:** El vehículo se debe poder seleccionar desde una tabla.  

# Pruebas de aceptación de usuario:

# Criterios de aceptación  
> Test id: 01   
1. El vendedor selecciona un cliente.  
2. El vendedor selecciona un vehículo.  
3. El vendedor registra los datos de pago.  
4. El vendedor solicita registrar la venta.  
5. El sistema indica que se registró exitosamente la venta.  

> Test id: 02  
1. El vendedor se saltea alguno de los pasos 1, 2 o 3 del Test 01.
2. El El vendedor solicita registrar la venta.  
3. El sistema informa que debe ingresar los datos faltantes.

# Criterios de aceptación   

Se considerará la historia de usuario como finalizada en el caso de que las UAT planificadas pasen de forma exitosa.