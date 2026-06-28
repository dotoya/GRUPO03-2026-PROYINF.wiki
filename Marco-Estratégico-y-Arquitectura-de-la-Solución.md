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

5 Personalización y certeza
- Generación de **recomendaciones personalizadas** de monto y número de cuotas.
- Entrega de una **mayor certeza en la probabilidad de aprobación del crédito**, permitiendo al usuario tomar decisiones informadas antes de realizar la solicitud.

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
<img width="1200" height="796" alt="imagen diagram1" src="https://github.com/user-attachments/assets/514376af-6336-44b4-b6d3-ec464d37b050" />



## Modelo de dominio
<img width="1486" height="749" alt="image" src="https://github.com/user-attachments/assets/62448a84-c5df-48b4-9916-07c9698e4f01" />



## Diagramas de secuencia
1. Sistema de identificación y seguridad

<img width="1092" height="771" alt="image" src="https://github.com/user-attachments/assets/f024ab82-63cb-40f0-a905-bb08c8b0f4e0" />


2. Simulador de crédito

<img width="1287" height="760" alt="image" src="https://github.com/user-attachments/assets/82ebe3df-963a-492d-8dc1-e9c2871b9b80" />

3.Automatización del crédito

<img width="1392" height="618" alt="image" src="https://github.com/user-attachments/assets/9eb51d65-da4c-456b-832a-706eb124a9ff" />


4. Sistema de pago

<img width="1431" height="764" alt="image" src="https://github.com/user-attachments/assets/d7d14c2f-738a-4e9b-a6ed-9a98fc858113" />
