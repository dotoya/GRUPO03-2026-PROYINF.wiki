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

el cambio fue hecho para mejorar la usabilidad y seguridad, ya que el frontend ahora debe ser capaz de detectar proactivamente si el token JWT expiró e informar al usuario de manera amigable y, idealmente, permitirle reautenticarse sin perder los datos que ya había cargado en la memoria del cliente (React).

---

# Tolerancia a Fallos en Servicios Externos de Azure

