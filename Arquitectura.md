# Evaluación de Arquitectura - Hito 4

En esta sección se documenta las decisiones de la arquitectura.  
Para contextualizar nuestra arquitectura consta de:

- Frontend: React 19 + Vite 7, empaquetado en Docker y servido en puerto 5173.
- Backend: Node.js 20 + Express, organizado en módulos (auth, verify, simulacion), servido en puerto 3000.
- Base de datos: PostgreSQL, gestionada mediante el driver pg con pool de conexiones.
- Plataforma de despliegue: Docker Compose + Microsoft Azure.
- Autenticación: JWT (jsonwebtoken) + hashing de contraseñas con bcryptjs.
- Carga de archivos: multer para el procesamiento de imágenes y documentos.

---

# Manejo de Sesiones y Expiración de Tokens JWT

## Contexto del problema

El problema en la arquitectura actual es que el sistema utiliza JSON Web Tokens (JWT) para la seguridad, sin embargo, los tokens tienen un tiempo de expiración por seguridad, por lo que si un usuario se demora rellenando el formulario o subiendo sus fotos, el token puede expirar durante el proceso, esto en la arquitectura inicial, esto provocaría un error de "No autorizado" (401) del backend, haciendo que el usuario pierda todo su progreso y la simulación quede incompleta.

---
## Motivo del cambio

El cambio fue hecho para mejorar la usabilidad y seguridad, ya que el frontend ahora debe ser capaz de detectar proactivamente si el token JWT expiró e informar al usuario de manera amigable y, idealmente, permitirle reautenticarse sin perder los datos que ya había cargado en la memoria del cliente (React).

---

# Tolerancia a Fallos en Servicios Externos de Azure

## Contexto del problema

El problema en la arquitectura actual es que el backend está acoplado directamente a las APIs de Azure, por lo que el informe advierte un riesgo crítico: "Sin manejo de errores ante fallos de Azure AI" y "Sin circuit breaker", ademas si Azure experimenta alta latencia, caídas de servicio o se agota la cuota del plan, el backend se quedaría esperando o fallaría estrepitosamente devolviendo un error 500 al cliente.

---
## Motivo del cambio

El cambio fue hecho para mejorar la disponibilidad y confiabilidad, dado que los nuevos criterios exigen que el backend implemente timeouts, ademas si Azure no responde en un tiempo razonable, el sistema corta la conexión de manera segura, no se congela y le entrega un mensaje claro al usuario indicando que el servicio externo no está disponible, en lugar de romper la aplicación entera.

---
# Cambio 3: Validación de Archivos y Mitigación de Baja Confianza en OCR
## Contexto del problema

El problema en la arquitectura actual, es que falta de validación en la frontera, dado que si el usuario sube un archivo corrupto, un PDF gigante o un formato de imagen no soportado, el backend lo procesa con multer y se lo envía a Azure, gastando cómputo, ancho de banda y dinero innecesariamente antes de recibir un error de la IA, tambien hay infalibilidad de la IA, es decir el sistema asumía que lo que extraía Azure Form Recognizer era 100% correcto, en la realidad, si una identificación está borrosa, la IA devuelve los datos con un "índice de confianza bajo".

---
## Motivo del cambio

El cambio fue hecho para mejorar la eficiencia y seguridad, es decir Validar el tamaño y extensión del archivo directamente en el cliente antes de realizar el flujo de red hacia el Backend y Azure, tambien fue hecho para mejorar la Modificabilidad y Robustez, es decir al recibir la respuesta de Azure, la arquitectura ya no es rígida, por lo que si el backend detecta que la confianza del OCR es baja, el sistema habilita una interfaz en el Frontend para que el usuario pueda corregir manualmente los datos que la IA leyó mal (por ejemplo, una letra mal traducida de su nombre), garantizando que los datos que finalmente se guarden en PostgreSQL sean correctos.
