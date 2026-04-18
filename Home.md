> **Actualización**
> 
> Se han realizado actualizaciones en la página principal del sistema con el objetivo de informar de manera clara a los usuarios sobre los cambios recientes del proyecto.
> 
> Para más detalles, dirigirse a la página **“Actualización del Proyecto”**, donde se encuentra la justificación completa de los cambios realizados.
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


##Servicios

### 1. Registrar Usuario

**Endpoint:**  
`POST /api/auth/register`

**Descripción:**  
Crea una nueva cuenta de usuario en el sistema.

**Request Body (JSON):**
```json
{
  "email": "usuario@ejemplo.com",
  "password": "miPasswordSegura123",
  "rut": "12345678-9",
  "birthdate": "YYYY-MM-DD"
}
```

**Validaciones:**
- Los campos `email`, `password`, `rut` y `birthdate` son obligatorios.  
- La contraseña debe tener al menos 6 caracteres.  
- El RUT debe tener el formato `12345678-9` (sin puntos, con guion).

**Respuestas:**
- **201 Created:** Usuario registrado con éxito.  
- **400 Bad Request:** Faltan campos, la contraseña es muy corta o el formato del RUT es incorrecto.  
- **409 Conflict:** El email proporcionado ya está en uso.  
- **500 Internal Server Error:** Error en el servidor.

---

### 2. Iniciar Sesión

**Endpoint:**  
`POST /api/auth/login`

**Descripción:**  
Autentica a un usuario y devuelve un token JWT con una validez de 1 hora.

**Request Body (JSON):**
```json
{
  "email": "usuario@ejemplo.com",
  "password": "miPasswordSegura123"
}
```

**Respuestas:**
- **200 OK:** Inicio de sesión exitoso.  
- **400 Bad Request:** Faltan email o password.  
- **401 Unauthorized:** Credenciales inválidas (email no encontrado o contraseña incorrecta).  
- **500 Internal Server Error:** Error en el servidor.

---

## MÓDULO DE SIMULACIÓN (/api/simulacion)

Este módulo proporciona los cálculos para simulaciones de crédito.

---

### 1. Realizar Simulación

**Endpoint:**  
`POST /api/simulacion`

**Descripción:**  
Procesa una solicitud de simulación de crédito.  
**Nota:** Este endpoint no requiere autenticación.

**Request Body (JSON):**
```json
{
  "rut": "12345678-9",
  "edad": 30,
  "monto": 1000000,
  "renta": 500000,
  "cuotas": 24
}
```

**Respuestas:**
- **200 OK:** Simulación procesada con éxito.  
- **400 Bad Request:** La edad debe ser mayor o igual a 18 años.  
- **500 Internal Server Error:** Error en el servidor durante el cálculo.

---

### Lógica de Negocio (Cálculo de Simulación)

El cálculo de la tasa de interés se basa en varios factores de riesgo:

1. **Tasa Base:** Inicia con una tasa mensual de 0.015 (1.5%).  
2. **Factor Renta:**  
   - Si la carga (monto/renta) es mayor a 5, el factor es 1.5.  
   - Si la carga es mayor a 2, el factor es 1.2.  
3. **Factor Plazo:**  
   - Si las cuotas son mayores a 36, el factor es 1.4.  
   - Si las cuotas son mayores a 12, el factor es 1.15.  
4. **Factor Edad:**  
   - Si la edad es menor a 25 o mayor a 60, el factor es 1.1.  
5. **Tasa Final:**  
   - Tasa Base × Factor Renta × Factor Plazo × Factor Edad.  
   - Tasa máxima mensual: 0.035 (3.5%).

---

## ESQUEMA DE BASE DE DATOS (Tabla users)

La tabla `users` se define en PostgreSQL con la siguiente estructura:

| Columna        | Tipo          | Restricciones                | Descripción                           |
|----------------|---------------|-------------------------------|---------------------------------------|
| `id`           | SERIAL        | PRIMARY KEY                  | Identificador único del usuario.      |
| `email`        | VARCHAR(255)  | UNIQUE NOT NULL              | Email del usuario.                    |
| `password_hash`| VARCHAR(255)  | NOT NULL                     | Contraseña hasheada (bcrypt).         |
| `rut`          | VARCHAR(32)   | Nullable                     | RUT del usuario.                      |
| `birthdate`    | DATE          | Nullable                     | Fecha de nacimiento.                  |
| `created_at`   | TIMESTAMP     | DEFAULT CURRENT_TIMESTAMP     | Fecha de creación del registro.       |

---


## MÓDULO DE VERIFICACIÓN (/api/verify)

Este módulo ofrece funcionalidad para extraer datos de un carnet de identidad y realizar verificación biométrica (comparar la foto del carnet con una selfie). El módulo se apoya en servicios de Azure (Document Analysis / Form Recognizer y Face API).

### Paquetes utilizados
- `@azure/ai-form-recognizer` (DocumentAnalysisClient)
- `@azure/cognitiveservices-face` (FaceClient)
- `@azure/core-auth` (AzureKeyCredential)
- `multer` (subida de archivos en memoria)

### Variables de entorno necesarias
Configurar las credenciales y endpoints de Azure en las variables de entorno del servidor (no subir estas claves al control de versiones):

- `AZURE_DOC_ENDPOINT` - Endpoint del servicio de Document Analysis / Form Recognizer.
- `AZURE_DOC_KEY` - Key para Document Analysis.
- `AZURE_FACE_ENDPOINT` - Endpoint del Face API.
- `AZURE_FACE_KEY` - Key para Face API.

---

### 1. Escanear Carnet

**Endpoint:**
`POST /api/verify/escanear-carnet`

**Descripción:**
Recibe una imagen del carnet (campo `fotoCarnet`) y usa el modelo pre-entrenado `prebuilt-idDocument` de Azure para extraer campos como nombre, apellidos, número de documento (RUT) y fecha de nacimiento.

**Tipo de petición:** multipart/form-data

**Campos esperados:**
- `fotoCarnet` (file) — imagen del carnet.

**Respuesta (ejemplo, éxito):**
```json
{
   "message": "Datos extraídos con éxito",
   "data": {
      "nombre": "Juan",
      "apellidos": "Pérez",
      "rut": "12345678-9",
      "fechaNacimiento": "1990-01-01"
   }
}
```

**Códigos de respuesta importantes:**
- **200 OK:** Datos extraídos correctamente.
- **400 Bad Request:** No se recibió archivo o no se pudo analizar el documento.
- **500 Internal Server Error:** Error durante la comunicación con los servicios de Azure o error interno.

---

### 2. Verificar Rostro

**Endpoint:**
`POST /api/verify/verificar-rostro`

**Descripción:**
Recibe dos imágenes: la del carnet (`fotoCarnet`) y una selfie (`fotoSelfie`). Detecta las caras en ambas imágenes con Face API y realiza una verificación (compare/verify) entre los faceId obtenidos.

**Tipo de petición:** multipart/form-data

**Campos esperados:**
- `fotoCarnet` (file) — imagen del carnet.
- `fotoSelfie` (file) — imagen del usuario (selfie).

**Respuesta (ejemplo, verificación exitosa):**
```json
{
   "message": "Verificación exitosa.",
   "isIdentical": true,
   "confidence": 0.87
}
```

**Respuesta (ejemplo, caras no coinciden):**
```json
{
   "message": "Las caras no coinciden.",
   "isIdentical": false,
   "confidence": 0.22
}
```

**Códigos de respuesta importantes:**
- **200 OK:** Verificación exitosa (cuando `isIdentical` es true).
- **400 Bad Request:** Faltan archivos, no se detectó rostro en alguna de las imágenes, o las caras no coinciden (el controlador actual devuelve 400 si las caras no coinciden).
- **500 Internal Server Error:** Error en la comunicación con Azure o error interno.

---

### Notas de implementación y seguridad

- El módulo usa `multer` con `memoryStorage()` por lo que los archivos se reciben en memoria (`req.file.buffer` o `req.files[..].buffer`) y no se escriben en disco.
- Las claves/credentials de Azure deben ser almacenadas en variables de entorno y nunca subirlas al repositorio.
- En producción conviene proteger estos endpoints (por ejemplo, requerir autenticación, límites de tamaño de archivo, validación adicional y registro de auditoría).
- Revisar los límites y costos del servicio Azure Face y Form Recognizer al activar las APIs.

--- 
# Resultado Final

### Logrado
- **H1 Simulador de Crédito:** Se implementó exitosamente una historia de usuario que permite simular un crédito. El sistema utiliza un algoritmo de *scoring* simplificado para calcular las condiciones del préstamo en tiempo real.
- **H2 Sistema de Seguridad y Verificación:** Se integró un flujo de validación de identidad. Al enviar la solicitud, el sistema solicita una fotografía del carnet de identidad para validar los datos. (Nota: La validación biométrica facial se encuentra en espera de la aprobación de permisos en Azure para su integración total).
- **H3 Optimización de Datos (UX):** Se mejoró la experiencia de usuario mediante la persistencia de datos de sesión. El sistema precarga automáticamente la información conocida (nombre, email, etc.), evitando que el cliente tenga que reingresar datos redundantes.

### Pendientes
- **H4 Sistema de Pago:** El módulo de transacciones y desembolso no fue implementado en esta etapa, ya que está planificado para la fase final del desarrollo.
- **H5 Automatización del Análisis de Riesgo:** Aunque la automatización total está pendiente, se logró implementar una vista que muestra los datos extraídos del cliente y el estado final de la solicitud (aceptado o rechazado) basado en dicha información.
- **H6 Refinamiento de Interfaz (Frontend):** Se desarrolló una interfaz gráfica funcional y operativa para el proyecto. Las mejoras estéticas y de diseño visual avanzado quedaron pospuestas para futuras iteraciones.

### ¿Se lograron cumplir los objetivos planteados inicialmente?

- Se logro completar el primer objetivo en su completitud 
- se logro completar el segundo objetivo en su completitud
- si se pudo completar el tercer objetivo en su completitud
- si se pudo completar el cuarto objetivo en su completitud
- no se puede saber, dado que se tendría que supervisar como evoluciona el banco con las nuevas herramientas dadas y como estas evolucionan

- **En conclusión** a lo anterior se puede entender que el proyecto fue un éxito, no solo para el cliente sino como grupo. Lo anterior dado que el proyecto nos obligo a investigar, entender y aplicar materia vista en clase y conocimientos buscados por nuestra cuenta para poder desarrollar dicho proyecto, aunque el resultado en algunas áreas, como lo puede ser el visual donde hay un margen de mejora y no pudimos completar todas la historias de usuario, igualmente se puede rescatar los objetivos logrados y aplicados en este proyecto. Los motivos del logro del proyecto se le puede atribuir al esfuerzo en conjunto del grupo y que cada uno pudo desenvolverse en sus áreas respectivas, aunque hubieron tropiezos que atrasaron el desarrollo significativo del proyecto, como lo puede ser la actualización de la versión del react o el choque de avances no coordinados, igualmente estas experiencias ayudaron a aprender a poder enfrentar estos problemas de mejor manera para futuros proyectos o directamente evitar dichas problemáticas.
