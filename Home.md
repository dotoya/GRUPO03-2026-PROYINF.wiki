# Objetivos y criterios de éxito

## Objetivos del proyecto
- Diseñar e implementar un sistema digital de préstamos de consumo, accesible desde la web, para computadores y celulares
- Automatizar y simplificar el proceso de solicitud de crédito, reduciendo el tiempo de aprobación de 1 semana a menos de 24 horas.
- Ampliar la cobertura del servicio para llegar a un público más amplio, mejorando la experiencia del cliente.
- Aumentar la eficiencia operativa de la institución financiera, disminuyendo costos y errores asociados al proceso manual.
- Posicionar a la institución como un referente en innovación financiera digital.


## Criterios de éxito
1 Automatización del sistema de crédito
- El sistema debe procesar automáticamente las solicitudes de crédito y entregar un resultado claro (aprobado/rechazado).  
- La mayoría de las solicitudes deben resolverse sin intervención manual.  

2 Seguridad y confiabilidad
- El sistema debe autenticar correctamente a los usuarios utilizando Clave Única y biometría facial.  
- Todos los intentos de acceso con credenciales incorrectas deben ser rechazados.  
- La información del historial de créditos de los clientes debe ser inmutable para usuarios sin permisos administrativos.  

3 Integración con sistemas externos
- El sistema debe conectarse correctamente con portales de pago como WebPay en pruebas simuladas.  
- Debe consultar información de antecedentes en Dicom/CCS y mostrar los resultados de manera clara en la solicitud de crédito.  
- Los certificados de aprobación de crédito deben ser verificables mediante la entidad certificadora eCert Chile.  

4 Registro y trazabilidad
- Cada solicitud de crédito debe registrarse con fecha, hora, cliente y estado final.  
- Los administradores deben poder consultar el historial de transacciones y filtrarlo por cliente o fecha.

Indicador de éxito 
1. Los usuarios pueden completar todo el proceso de solicitud de crédito completamente en línea.  
2. La autenticación se realiza mediante Clave Única, biometría facial y firma digital avalada por la ley.  
3. La plataforma funciona correctamente en computadoras.
4. El sistema se conecta con portales de pago y consulta antecedentes de manera clara y segura.  
5. Todas las solicitudes quedan registradas y los administradores pueden consultar el historial de transacciones.

## Actores relevantes
- Cliente. Solicitante de un crédito.
- Sistema de identificación. sistema de seguridad para hacer la solicitud al banco. 
- Sistema de evaluación. sistema ve el historial crediticio del cliente para aceptar o rechazar solicitud.   
- Firma del contrato. sistema que firma de forma electrónica el contrato del crédito.
- Sistema de pago. sistema para pagar de diferentes forma la cuota del crédito.
- Banco. Banco depositara el dinero solicitado si se aprueba la solicitud.


## Diagrama de contexto
<img width="1050" height="713" alt="image" src="https://github.com/user-attachments/assets/fa78795c-35f7-400f-8382-ea2a35913ad3" />


## Modelo de dominio
<img width="993" height="479" alt="image" src="https://github.com/user-attachments/assets/ac90786a-76c8-4c7b-a532-cd394dc679e6" />



## Diagramas de secuencia
1. Sistema de identificación y seguridad

<img width="1092" height="771" alt="image" src="https://github.com/user-attachments/assets/f024ab82-63cb-40f0-a905-bb08c8b0f4e0" />


2. Simulador de crédito

<img width="979" height="542" alt="image" src="https://github.com/user-attachments/assets/7eea8a09-26a4-4145-b2e7-3260722fa7f8" />

3.Automatización del crédito

<img width="1392" height="618" alt="image" src="https://github.com/user-attachments/assets/9eb51d65-da4c-456b-832a-706eb124a9ff" />


4. Sistema de pago

<img width="1431" height="764" alt="image" src="https://github.com/user-attachments/assets/d7d14c2f-738a-4e9b-a6ed-9a98fc858113" />














