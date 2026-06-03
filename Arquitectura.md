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

# Concern 1: Seguridad en la Verificación de Identidad
---

## Contexto del concern


Es necesario el 
---

## 

---