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