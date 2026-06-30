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
Revoke the secret

Revoke any leaked secrets and remove them from the application source code.

Before revoking the secret, ensure that no other applications or processes are using it. Other usages of the secret will also be impacted when the secret is revoked.

Analyze recent secret use

When available, analyze authentication logs to identify any unintended or malicious use of the secret since its disclosure date. Doing this will allow determining if an attacker took advantage of the leaked secret and to what extent.

This operation should be part of a global incident response process.

Use a secret vault

A secret vault should be used to generate and store the new secret. This will ensure the secret’s security and prevent any further unexpected disclosure.

Depending on the development platform and the leaked secret type, multiple solutions are currently available.

The following code example is noncompliant because it uses a hardcoded secret value.
Noncompliant code example

const express = require('express');
const cookieParser = require('cookie-parser');

const app = express();
app.use(cookieParser('s3cr37')); // Noncompliant

Compliant solution

const express = require('express');
const cookieParser = require('cookie-parser');

const app = express();
const cookieSecret = process.env.SECRET;
app.use(cookieParser(cookieSecret));

How does this work?

While the noncompliant code example contains a hard-coded password, the compliant solution retrieves the secret’s value from its environment. This allows to have an environment-dependent secret value and avoids storing the password in the source code itself.

Depending on the application and its underlying infrastructure, how the secret gets added to the environment might change

**Como se decidio abordar:**
A base de uso de process.env + validación al inicio del servidor.

**Estado final de la issue:**
Se encuentra corregida la issue (No aplica en controller principal)

### **Issue #2: Vulnerabilidad en Configuración Docker (Uso de COPY generalizado)**
**Recomendaciones Otorgadas:**
Noncompliant code example

Copying the complete context directory:

FROM ubuntu:22.04
COPY . .  # Noncompliant
CMD /run.sh

Copying multiple files using glob patterns:

FROM ubuntu:22.04
COPY ./example* /  # Noncompliant
COPY ./run.sh /
CMD /run.sh

Compliant solution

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
