## Servicios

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
