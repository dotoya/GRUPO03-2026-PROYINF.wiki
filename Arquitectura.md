# Evaluación de Arquitectura — Hito 4

## Contexto General del Sistema

La plataforma es un sistema de verificación de identidad digital para solicitudes de crédito, que combina reconocimiento óptico de documentos y verificación facial mediante inteligencia artificial de Azure.

| Componente | Tecnología | Detalle |
|---|---|---|
| Frontend | React 19 + Vite 7 | Docker, puerto 5173 |
| Backend | Node.js 20 + Express | Módulos: `auth`, `verify`, `simulacion`, puerto 3000 |
| Base de datos | PostgreSQL | Driver `pg` con pool de conexiones |
| Despliegue | Docker Compose + Azure | Contenedores independientes por servicio |
| Autenticación | JWT + bcryptjs | Tokens con expiración + hashing de contraseñas |
| Archivos | multer | Procesamiento de imágenes y documentos |
| IA externa | Azure Form Recognizer + Azure Face API | OCR de documentos e identificación facial |

---

## Evaluación ATAM — Concerns del Cliente

El análisis se realizó siguiendo la metodología ATAM (Architecture Tradeoff Analysis Method), identificando los tres concerns más relevantes del cliente y su impacto en los atributos de calidad.

### Concern 1 — Seguridad en la Verificación de Identidad

**Atributo de calidad:** Seguridad (confidencialidad, integridad, no repudio)

El sistema procesa datos sensibles: fotografías, documentos de identidad y credenciales. Las decisiones actuales incluyen JWT en rutas protegidas, bcryptjs para contraseñas y delegación del procesamiento biométrico a Azure. Sin embargo, se identificaron brechas: CORS sin lista blanca de dominios, sin rate limiting en endpoints de autenticación y sin validación de esquemas JSON en las rutas.

### Concern 2 — Disponibilidad y Confiabilidad del Servicio

**Atributo de calidad:** Disponibilidad, Confiabilidad

El cliente requiere disponibilidad continua, ya que una falla durante la verificación impacta directamente la experiencia del usuario. La arquitectura aprovecha Docker y el SLA de Azure (99.9%), pero no implementa mecanismos propios de resiliencia: no hay retry, ni circuit breaker, ni endpoint `/health`, y un error no manejado en un módulo puede tumbar el proceso Node.js completo.

### Concern 3 — Escalabilidad y Modificabilidad del Sistema

**Atributo de calidad:** Modificabilidad, Escalabilidad

Se proyecta crecimiento de usuarios y nuevas funcionalidades. La separación en módulos y contenedores es un buen punto de partida, pero la lógica de negocio está acoplada directamente en los controladores, sin capa de servicios ni repositorio, lo que dificulta el testing y la evolución del sistema.

---

## Trade-offs y Riesgos

| Trade-off | Decisión adoptada |
|---|---|
| Seguridad vs. Latencia | Seguridad priorizada; Azure AI agrega latencia aceptada |
| Disponibilidad vs. Costo operacional | Se acepta el costo de Azure por su SLA. Riesgo: dependencia total del proveedor |
| Modificabilidad vs. Simplicidad | Modularidad parcial adoptada; se recomienda introducir capa de servicios |

| ID | Nivel | Descripción |
|---|---|---|
| R1 | Critico | Dependencia total de Azure AI sin fallback: si Azure cae, toda la verificación queda bloqueada |
| R2 | Alto | CORS abierto sin restricción de origen |
| R3 | Medio | Sin pruebas de integración: cambios pueden introducir regresiones silenciosas |
| R4 | Medio | Secretos en `.env`: si se sube al repositorio, la infraestructura queda expuesta |
| R5 | Bajo | Costos variables de Azure sin límites de cuota ni monitoreo |

---

## Cambios Arquitectónicos Implementados

### Cambio 1 — Manejo de Sesiones y Expiración de Tokens JWT

**Contexto:** El token JWT puede expirar mientras el usuario completa el formulario o sube sus documentos. En la arquitectura inicial esto devolvía un error 401 y el usuario perdía todo su progreso.

**Motivo:** Mejorar la usabilidad sin sacrificar seguridad. El frontend ahora detecta proactivamente la expiración del token e informa al usuario, permitiéndole reautenticarse sin perder los datos ya ingresados en el estado de React.

**HU afectada:**

**HU #8 — Simplificación del proceso de solicitud de crédito** — Modificada

Criterio de aceptación agregado (CA3):

> DADO que el cliente presiona "Solicitar crédito",
> CUANDO su sesión haya expirado o el token JWT sea inválido,
> ENTONCES el sistema debe redirigirlo al login con un mensaje claro, sin perder los datos de la simulación ya realizada, los cuales se recuperan tras reautenticarse.

*Justificación:* El CA2 existente promete no pedir datos redundantes, lo que solo funciona con sesión activa. Sin este criterio el flujo simplificado se rompe silenciosamente al expirar el JWT. Trazable al riesgo R1 y al Concern 1.

---

### Cambio 2 — Tolerancia a Fallos en Servicios Externos de Azure

**Contexto:** El backend estaba acoplado directamente a Azure sin ningún mecanismo de protección. Si Azure experimentaba latencia o caídas, el backend se quedaba esperando indefinidamente o devolvía un error 500 sin información útil.

**Motivo:** Mejorar la disponibilidad y confiabilidad. El backend ahora implementa timeouts explícitos en las llamadas a Azure. Si el servicio no responde en el tiempo definido, el sistema corta la conexión de forma segura y entrega al usuario un mensaje claro, en lugar de congelar la aplicación.

**HUs afectadas:**

**HU #2 — Sistema de identificación y seguridad** — Modificada

Criterios de aceptación agregados:

CA3 — Fallo en verificación de documento:
> DADO que el usuario sube su cédula de identidad,
> CUANDO Azure Form Recognizer no esté disponible o supere el timeout,
> ENTONCES el sistema muestra un mensaje descriptivo y permite reintentar sin perder el progreso anterior.

CA4 — Fallo en verificación facial:
> DADO que el usuario realiza la captura de su rostro,
> CUANDO Azure Face API falle o no responda dentro del timeout,
> ENTONCES el sistema notifica al usuario y ofrece la opción de reintentar, preservando los pasos anteriores ya completados.

*Justificación:* La HU original describía solo el flujo exitoso. El riesgo R1 evidenció que sin estos criterios el sistema es frágil ante interrupciones de servicios externos. Trazable al Concern 2.

**HU #17 — Captura automática de datos desde documentos** — Modificada

Criterio de aceptación agregado:

CA3 — Timeout en extracción de datos:
> DADO que el sistema envía el documento a Azure Form Recognizer,
> CUANDO el servicio no retorne respuesta dentro de los 15 segundos definidos,
> ENTONCES el backend corta la conexión, registra el evento en logs y habilita el ingreso manual de datos (flujo cubierto por el CA2 existente).

*Justificación:* Complementa el CA2 existente cubriendo el escenario de timeout parcial, no solo el fallo total. Trazable al Concern 2 y al riesgo R1.

---

### Cambio 3 — Validación de Archivos y Mitigación de Baja Confianza en OCR

**Contexto:** El sistema enviaba cualquier archivo a Azure sin validación previa, consumiendo cuota innecesariamente. Además, asumía que la extracción de Azure era siempre correcta, sin contemplar que documentos en mal estado producen resultados con bajo índice de confianza.

**Motivo:** Validar formato y tamaño en el cliente antes de cualquier llamada de red, y habilitar corrección manual cuando la confianza del OCR sea baja, garantizando la integridad de los datos almacenados en PostgreSQL.

**HUs afectadas:**

**HU #2 — Sistema de identificación y seguridad** — Modificada

CA5 — Validación de formato y tamaño:
> DADO que el usuario intenta subir un archivo para verificación,
> CUANDO el archivo no sea JPG, PNG o PDF, o supere los 5 MB,
> ENTONCES el sistema lo rechaza en el frontend con un mensaje descriptivo, sin realizar ninguna llamada al backend ni a Azure.

*Justificación:* Reduce el consumo innecesario de cuota de Azure y mejora la experiencia del usuario con feedback inmediato. Trazable al riesgo R5 y al Concern 1.

**HU #17 — Captura automática de datos desde documentos** — Modificada

CA4 — Baja confianza en datos extraídos:
> DADO que Azure Form Recognizer retorna los datos del documento,
> CUANDO el nivel de confianza de algún campo sea inferior al 80%,
> ENTONCES el sistema marca ese campo como "requiere revisión" en el frontend, permitiendo al usuario corregirlo manualmente antes de confirmar.

*Justificación:* Sin este criterio, datos incorrectos producto de una lectura errónea de la IA podrían almacenarse directamente en la base de datos. Trazable al Concern 2 (integridad) y al riesgo R3.

---

## Resumen de Historias de Usuario

| HU | Decision | Cambios incorporados |
|---|---|---|
| #2 Sistema de identificación y seguridad | Modificada | CA3: fallo Azure Form Recognizer · CA4: fallo Azure Face API · CA5: validación de archivo en cliente |
| #17 Captura automática de datos desde documentos | Modificada | CA3: timeout ante no-respuesta de Azure · CA4: baja confianza en OCR |
| #8 Simplificación del proceso de solicitud de crédito | Modificada | CA3: manejo de sesión expirada sin pérdida de datos |
| #1 Simulador de crédito | Mantenida | Sin brechas arquitectónicas que la afecten |
| #3, #7, #9, #14, #15, #16, #18 | Mantenidas | Sin impacto directo de los concerns identificados |

---
