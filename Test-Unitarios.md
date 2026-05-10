# Documentación de Pruebas Unitarias - Hito 3

En esta sección se documenta el diseño y los resultados de las pruebas unitarias implementadas en Python utilizando el framework `unittest`.  
Para la definición de los casos de prueba se aplicaron técnicas de:

- Clases de equivalencia
- Valores frontera

Todos los tests hacen uso de los métodos:

- `setUpClass()`
- `tearDownClass()`

para la preparación y limpieza de los datos de prueba.

---

# Endpoint 1: `/api/simulacion`

## Historia de Usuario

**Probabilidad de aceptación de crédito (5 Pts).**

### Objetivo

Informar al usuario la probabilidad de que su crédito sea aceptado antes de realizar la solicitud formal.

---

## Casos de Prueba Diseñados

| Caso de Prueba | Inputs (Entradas) | Salida Esperada | Contexto de Ejecución |
|---|---|---|---|
| **CP01: Datos válidos (Clase de equivalencia)** | `monto: 5000000`, `plazo: 24`, `ingreso_mensual: 800000`, `deudas: 100000` | Código HTTP `200`, JSON con el campo numérico `"probabilidad"` (`0-100`). | Datos completos de un usuario con buen perfil financiero. |
| **CP02: Datos inválidos (Expected Exception / Valor Frontera)** | `monto: -1000`, `plazo: ""`, `ingreso_mensual: null` | Código HTTP `400` o `422`, JSON con mensaje de error solicitando corrección. | Envío de payload con campos numéricos negativos, vacíos o nulos. |

---

## Resultados y Análisis de Errores (Fallo Exitoso)

Al ejecutar las pruebas para este endpoint, ambos casos fallaron, lo que permitió detectar defectos importantes en la implementación actual.

### Fallo en CP01

```txt
AssertionError: 'probabilidad' not found
```

El endpoint responde correctamente con un código HTTP `200` y retorna un JSON similar a:

```json
{
  "message": "Simulación procesada",
  "result": {
    ...
  }
}
```

Sin embargo, la respuesta no contiene el campo `"probabilidad"` esperado.  
Actualmente el sistema solo devuelve datos relacionados con cuotas y CAE.

**Problema detectado:**  
Falta integrar la lógica de cálculo de probabilidad dentro de la respuesta del endpoint.

---

### Fallo en CP02

```txt
AssertionError: 200 not found in [400, 422]
```

El sistema no está realizando validaciones sobre los datos de entrada.  
A pesar de enviar:

- monto negativo (`-1000`)
- campos vacíos
- valores `null`

el endpoint procesó la solicitud y devolvió un código HTTP `200`.

**Problema detectado:**  
No existen validaciones de input ni manejo adecuado de excepciones para datos inválidos.

---

# Endpoint 2: `/api/verify`

## Historia de Usuario

**Captura automática de datos desde documentos (5 Pts).**

### Objetivo

Leer el carnet de identidad subido por el cliente y extraer automáticamente la información necesaria.

---

## Casos de Prueba Diseñados

| Caso de Prueba | Inputs (Entradas) | Salida Esperada | Contexto de Ejecución |
|---|---|---|---|
| **CP03: Documento válido (Clase de equivalencia)** | Archivo `.pdf` con cabecera y estructura válida. | Código HTTP `200/201`, JSON con al menos un campo de datos extraídos. | El cliente sube un documento procesable al sistema. |
| **CP04: Archivo inválido (Expected Exception)** | Archivo `.txt` con texto irreconocible o corrupto. | Código HTTP `400`, `415` o `422`, JSON indicando el error. | El sistema no puede extraer datos e insta al ingreso manual. |

---

## Resultados y Análisis de Errores (Fallo Exitoso)

La ejecución de las pruebas para el endpoint de captura de documentos resultó en el fallo de ambos casos por la misma razón fundamental.

### Fallo en CP03 y CP04

```txt
AssertionError: 404 not found
```

En ambos casos el servidor devolvió un código HTTP `404 (Not Found)`.

Esto significa que la ruta:

```txt
/api/verify
```

no existe o no está correctamente levantada en el entorno de pruebas (`localhost:3001`).

**Problema detectado:**  

- El enrutamiento del controlador no ha sido configurado correctamente.
- El servicio de captura de documentos no fue expuesto en la API.

---

# Conclusión de las Pruebas

De acuerdo con los objetivos del hito, la batería de pruebas fue considerada exitosa, ya que permitió evidenciar defectos importantes en el sistema.

Los principales problemas detectados fueron:

- Ausencia de validaciones de input en el simulador de crédito.
- Falta del campo `"probabilidad"` en la respuesta del endpoint.
- Problemas de enrutamiento en el módulo de captura de documentos.
- Endpoint `/api/verify` no disponible en el entorno de pruebas.

# Resolución de los tests

<img width="1896" height="838" alt="image" src="https://github.com/user-attachments/assets/d3c78ff4-c53e-4437-b2a2-27e9facd890e" />
<img width="1890" height="488" alt="image" src="https://github.com/user-attachments/assets/aff3623f-895f-4e8e-9cc4-4b333c9094b6" />

