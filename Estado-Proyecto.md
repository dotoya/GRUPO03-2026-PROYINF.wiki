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

- Requirements: Implementar una sesión de priorización sobre las tareas, creando un backlog, en base a las historias de usuarios que tenemos actualmente en GitHub. Documentar y explicar los escenarios clave de uso en el Readme o en la Wiki del proyecto para asegurar que todo el equipo entienda qué se debe entregar y por qué.

- Team: Realizar una reunión de "limpieza técnica" para identificar específicamente esos "errores pasados" y asignar tareas de corrección antes de avanzar con nuevas funcionalidades. Establecer un mecanismo de revisión de pares para asegurar que estos problemas no se repitan y que el proyecto pueda avanzar de manera correcta.

- Opportunity: crear nuevas funcionalidades y/o desarrollar/profundizar en distintas características del proyecto, para poder entregar una iniciativa de acuerdo a las características indicadas por el cliente y los hitos.

## Cumplimiento de los objetivos definidos
- Diseñar e implementar un sistema digital de préstamos de consumo, accesible desde la web, para computadores y celulares
> Se cumplió de manera parcial. El sistema fue efectivamente desarrollado y accesible vía web, cumpliendo con la funcionalidad principal. Sin embargo, existen aspectos mejorables en la interfaz visual y experiencia de usuario, lo que indica que la implementación no fue completamente pulida.
- Automatizar y simplificar el proceso de solicitud de crédito, reduciendo el tiempo de aprobación de 1 semana a menos de 24 horas.
> Se cumplió en gran medida. El proyecto logró automatizar el proceso, eliminando varias tareas manuales.
- Ampliar la cobertura del servicio para llegar a un público más amplio, mejorando la experiencia del cliente.
> Se cumplió parcialmente. El acceso digital permite llegar a más usuarios, pero la experiencia del cliente aún tiene margen de mejora, especialmente en el aspecto visual y en funcionalidades no completadas (historias de usuario pendientes).
- Aumentar la eficiencia operativa de la institución financiera, disminuyendo costos y errores asociados al proceso manual.
> Se cumplió. La automatización del sistema contribuye directamente a reducir errores humanos y tareas manuales, lo que mejora la eficiencia
- Posicionar a la institución como un referente en innovación financiera digital.
> Se cumplió parcialmente. El proyecto representa un avance hacia la digitalización e innovación, pero debido a limitaciones en el desarrollo, aún no alcanza un nivel competitivo en el mercado

## Escala Story Points
> la escala que se va utilizar para definir la prioridad de la tareas va a ser una del 1 al 8 donde se definen tal que:
- 1 punto: impacto mínimo, mejora cosmética o interna
- 2 puntos: mejora menor, no afecta funcionalidad crítica
- 3 puntos: funcionalidad útil pero no esencial
- 5 puntos: importante para el flujo principal del sistema
- 8 puntos: crítica para el negocio o bloqueante (sin esto, el sistema pierde valor clave)

## Tablero de alcance de sistemas de información
> [Link al tablero](https://tablero-digital.dcc.uchile.cl/invite/board/165/0910b951d25ac7de)


