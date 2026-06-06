<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Evaluación de Arquitectura — Hito 4</h1>
<h2>Contexto General del Sistema</h2>
<p>La plataforma es un sistema de verificación de identidad digital para solicitudes de crédito, que combina reconocimiento óptico de documentos y verificación facial mediante inteligencia artificial de Azure.</p>

Componente | Tecnología | Detalle
-- | -- | --
Frontend | React 19 + Vite 7 | Docker, puerto 5173
Backend | Node.js 20 + Express | Módulos: auth, verify, simulacion, puerto 3000
Base de datos | PostgreSQL | Driver pg con pool de conexiones
Despliegue | Docker Compose + Azure | Contenedores independientes por servicio
Autenticación | JWT + bcryptjs | Tokens con expiración + hashing de contraseñas
Archivos | multer | Procesamiento de imágenes y documentos
IA externa | Azure Form Recognizer + Azure Face API | OCR de documentos e identificación facial


<hr>
<p><em>Referencia metodológica: Bellomo, S., Nord, R. L., Ozkaya, I., &amp; Gorton, I. (2015). Toward Agile Architecture: Insights from 15 Years of ATAM Data. IEEE Software, 32(3), 38–45.</em></p></body></html><!--EndFragment-->
</body>
</html>