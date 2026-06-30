## Configuración de SonarQube
El repositorio escanea automáticamente el proyecto y desde ahí trabajamos las issues que nos otorga, las cuales al terminar de trabajar en las issues correspondientes estas cambian automáticamente a solucionada 
---

## Resultados de la Inspección Inicial

### **Issue #1: Hardcoded Secrets (Secretos expuestos en código fuente)**
* **Severidad:** Critical
* **Descripción:** Valores secretos, contraseñas o tokens escritos directamente en el código fuente quedan expuestos de forma permanente en el historial de Git, facilitando su filtración indebida.
* **Screenshots:**
<img width="1599" height="780" alt="image" src="https://github.com/user-attachments/assets/27837c16-33ac-4518-8d76-2bcccd3cc221" />
<img width="1599" height="777" alt="image" src="https://github.com/user-attachments/assets/4a4d3318-dd46-4f0e-b308-33ec8a3a9cd4" />

### **Issue #2: Vulnerabilidad en Configuración Docker (Uso de COPY generalizado)**
* **Severidad:** Blocker
* **Descripción:** El uso de instrucciones como COPY de forma masiva en el Dockerfile copia recursivamente todo el directorio de contexto, arriesgando la inclusión accidental de archivos locales sensibles (como entornos .env, claves privadas o configuraciones de test) dentro de la imagen final del contenedor.
* **Screenshots:**  
<img width="1599" height="779" alt="image" src="https://github.com/user-attachments/assets/1068e69c-c71f-404c-bf8d-1861717be179" />
<img width="1599" height="777" alt="image" src="https://github.com/user-attachments/assets/ca0e1841-b41e-4948-a703-d90082f7bd68" />

---

## Recomendaciones de la Aplicación y Abordaje

### **Issue #1: Hardcoded Secrets (Secretos expuestos en código fuente)**
**Recomendaciones Otorgadas:**
Revocar el secreto (Revoke the secret)
Revoque cualquier secreto filtrado y elimínelo del código fuente de la aplicación.
Antes de revocar el secreto, asegúrese de que ninguna otra aplicación o proceso lo esté utilizando. Otros usos del secreto también se verán afectados cuando este sea revocado.

Analizar el uso reciente del secreto (Analyze recent secret use)
Cuando estén disponibles, analice los registros (logs) de autenticación para identificar cualquier uso no intencionado o malicioso del secreto desde su fecha de exposición. Hacer esto permitirá determinar si un atacante se aprovechó del secreto filtrado y hasta qué punto.
Esta operación debe formar parte de un proceso global de respuesta a incidentes.

Usar una bóveda de secretos (Use a secret vault)
Se debe utilizar una bóveda de secretos para generar y almacenar el nuevo secreto. Esto garantizará la seguridad del secreto y evitará cualquier otra exposición inesperada.
Dependiendo de la plataforma de desarrollo y del tipo de secreto filtrado, actualmente existen múltiples soluciones disponibles.

El siguiente ejemplo de código no cumple con la norma (es vulnerable) porque utiliza un valor secreto hardcodeado.
Ejemplo de código no conforme (Noncompliant code example)

const express = require('express');
const cookieParser = require('cookie-parser');

const app = express();
app.use(cookieParser('s3cr37')); // No conforme (Noncompliant)

Solución conforme / segura (Compliant solution)

const express = require('express');
const cookieParser = require('cookie-parser');

const app = express();
const cookieSecret = process.env.SECRET;
app.use(cookieParser(cookieSecret));

¿Cómo funciona esto? (How does this work?)
Mientras que el ejemplo de código no conforme contiene una contraseña hardcodeada, la solución conforme recupera el valor del secreto desde su entorno. Esto permite tener un valor de secreto dependiente del entorno y evita almacenar la contraseña en el propio código fuente.
Dependiendo de la aplicación y de su infraestructura subyacente, la forma en que el secreto se añade al entorno podría cambiar.

**Como se decidio abordar:**
A base de uso de process.env + validación al inicio del servidor.

**Estado final de la issue:**
Se encuentra corregida la issue (No aplica en controller principal)

### **Issue #2: Vulnerabilidad en Configuración Docker (Uso de COPY generalizado)**
**Recomendaciones Otorgadas:**
Ejemplo de código no conforme (Noncompliant code example)

Copiar el directorio de contexto completo:

FROM ubuntu:22.04
COPY . .  # No conforme (Noncompliant)
CMD /run.sh

Copiar múltiples archivos usando patrones glob (comodines):

FROM ubuntu:22.04
COPY ./example* /  # No conforme (Noncompliant)
COPY ./run.sh /
CMD /run.sh

Solución conforme / segura (Compliant solution)

FROM ubuntu:22.04
COPY ./example1 /example1
COPY ./example2 /example2
COPY ./run.sh /
CMD /run.sh

FROM ubuntu:22.04
COPY ./example1 /example1
COPY ./example2 /example2
COPY ./run.sh /
CMD /run.sh

**Como se decidio abordar:**
Se eliminó COPY . . y se reemplazó por copias explícitas de cada archivo/carpeta necesario.

**Estado final de la issue:**
Se encuentra corregida la issue, sin embargo SonarCloud sigue marcando una advertencia en COPY index.html ./ pero esto es un false positive, dado que se está copiando un archivo específico, no un directorio recursivo con datos sensibles. Ademas el riesgo original fue mitigado correctamente siguiendo el patrón compliant del estándar.


---
