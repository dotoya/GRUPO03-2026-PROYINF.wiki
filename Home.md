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
<img width="1020" height="550" alt="image" src="https://github.com/user-attachments/assets/ca10b6c1-5f9a-4f0d-83b2-3aa4a9586125" />

## Diagramas de secuencia
1. SEGURIDAD

<img width="788" height="411" alt="image" src="https://github.com/user-attachments/assets/bf5859db-fe31-4f13-ba48-d0030486ee7d" />

2. SIMULADOR DE CREDITO

<img width="1335" height="567" alt="image" src="https://github.com/user-attachments/assets/980af309-88b8-4964-8738-c27ba452d3e1" />

3.Automatización del crédito

<img width="3600" height="1540" alt="Diagrama en blanco - Página 3 (1)" src="https://github.com/user-attachments/assets/35a2992f-4c98-45d9-b326-0900c602ca21" />










