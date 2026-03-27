## Estado de Requisitos

La siguiente tabla presenta el estado de las historias de usuario al momento de finalizar el proyecto en el semestre 2025-2, indicando cuáles fueron completamente implementadas, cuáles quedaron parcialmente desarrolladas y cuáles no alcanzaron a ser implementadas.


| ID | Requisito (HU) | Estado actual | Evidencia | Comentario |
|----|---------------|---------------|-----------|------------|
| RF1 | Como usuario del banco, quiero ver una página web visualmente atractiva e interactiva para sentirme motivado a explorar, usar el simulador y crear una cuenta |  Parcial | Funcionalidad visible en el sistema | Falta mejorar la interactividad de la página |
| RF2 | Como usuario, quiero simular un crédito para tener información de cómo sería en el futuro |  Implementado | Módulo implementado en el código | Incluye valor de cuotas, costo total, interés y CAE |
| RF3 | Como cliente, quiero identificar a quien hace la postulación del crédito mediante biometría y carnet para no arriesgarme a estafas ni problemas judiciales |  Parcial | Módulo implementado en el código | Reconocimiento facial funciona localmente, pero requiere autorización de Microsoft para usar la API al 100% en producción |
| RF4 | Como usuario del banco, quiero automatizar la aprobación de créditos usando información externa y del propio banco para tomar decisiones rápidas y seguras |  Parcial | Módulo implementado en el código | Falta que la solicitud se guarde correctamente y que el usuario pueda ver el estado de avance de su solicitud |
| RF5 | Como usuario del banco, quiero firmar digitalmente el contrato de mi crédito aprobado y recibir la transferencia del dinero para finalizar el proceso y disponer del crédito de inmediato |  Parcial | Módulo implementado en el código | Implementado pero el sistema de firma digital es básico, requiere mejoras a futuro |
| RF6 | Como usuario del banco, quiero revisar mis préstamos a pagar con fecha y monto incluido para planificar cuánto dinero debo pagar a lo largo del plazo |  No implementado | Historia de usuario en el backlog | Funcionalidad no desarrollada durante el semestre |
| RF7 | Como cliente del banco, quiero que la solicitud de crédito sea lo más simple y directa posible para poder pedir el crédito sin mayores complicaciones y de forma rápida |  Implementado | Módulo implementado en el código | El sistema inicia la solicitud automáticamente y reutiliza datos ya existentes del usuario |

## Autoevaluación de Alphas basada en SEMAT
> [SEMAT GRUPO 03.pdf](https://github.com/user-attachments/files/26315902/SEMAT.GRUPO.03.pdf)

## Selección de Alphas prioritarias
> Las 3 Alphas que elegimos y sus medidas concretas son:

- Requirements: Implementar una sesión de priorización utilizando la metodología MoSCoW (Must have, Should have, Could have, Won't have) sobre el backlog actual en GitHub.Documentar y explicar los escenarios clave de uso en el Readme o en la Wiki del proyecto para asegurar que todo el equipo entienda qué se debe entregar y por qué.

- Team: Realizar una reunión de "limpieza técnica" para identificar específicamente esos "errores pasados" y asignar tareas de refactorización o corrección antes de avanzar con nuevas funcionalidades.Establecer un mecanismo de revisión de pares (Pull Requests) más estricto para asegurar que estos problemas no se repitan y que el proyecto pueda avanzar de manera correcta.

- Opportunity: Realizar un análisis de riesgos detallado para identificar qué impedimentos técnicos podrían frenar el cumplimiento de otros SEMAT si no es trabajado a mayor escala. Actualizar el esquema de la solución (arquitectura y funcionalidades) para asegurar que el desarrollo restante sea posible dentro de las restricciones de tiempo del semestre.
