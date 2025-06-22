> **Nota:** Para los endpoints protegidos necesitas un **token JWT**. Primero deberás obtenerlo usando el endpoint de login o registro, y luego incluirlo en la pestaña **Authorization** de Postman usando el tipo `Bearer Token`.

---

## 1. **Registro de Usuario**

**Endpoint:**
`POST /api/auth/register`

**Body (JSON):**

```json
{
  "name": "Juan Pérez",
  "email": "juan@example.com",
  "password": "12345678"
}
```

**Explicación:**
Envía los datos para crear un usuario.
**Respuesta esperada:**

```json
{
  "token": "<JWT_TOKEN>"
}
```

---

## 2. **Login de Usuario**

**Endpoint:**
`POST /api/auth/login`

**Body (JSON):**

```json
{
  "email": "juan@example.com",
  "password": "12345678"
}
```

**Explicación:**
Envía email y password para obtener el token JWT de acceso.
**Respuesta esperada:**

```json
{
  "token": "<JWT_TOKEN>"
}
```

---

## 3. **Obtener Perfil de Usuario**

**Endpoint:**
`GET /api/user/profile`

**Headers:**

* `Authorization: Bearer <JWT_TOKEN>`

**Explicación:**
Obtiene los datos del usuario autenticado.
**Respuesta esperada:**

```json
{
  "id": "...",
  "name": "Juan Pérez",
  "email": "juan@example.com",
  // otros campos
}
```

---

## 4. **Crear Espacio**

**Endpoint:**
`POST /api/space`

**Headers:**

* `Authorization: Bearer <JWT_TOKEN>`

**Body (JSON):**

```json
{
  "name": "Corral de Vacas",
  "type": "Corral",
  "description": "Corral para vacas adultas"
}
```

**Explicación:**
Crea un espacio nuevo para el usuario autenticado.
**Respuesta esperada:**

```json
{
  "id": "...",
  "name": "Corral de Vacas",
  "type": "Corral",
  "description": "Corral para vacas adultas",
  // otros campos
}
```

---

## 5. **Agregar Animales a un Espacio**

**Endpoint:**
`POST /api/animals/{spaceId}`

**Headers:**

* `Authorization: Bearer <JWT_TOKEN>`

**Body (JSON):**

```json
{
  "species": "Bovino",
  "breeds": [
    { "breed": "Holstein", "quantity": 10 },
    { "breed": "Jersey", "quantity": 5 }
  ]
}
```

**Explicación:**
Agrega animales a un espacio específico (usa el ID del espacio en `{spaceId}`).
**Respuesta esperada:**

```json
[
  {
    "species": "Bovino",
    "breeds": [
      { "breed": "Holstein", "quantity": 10 },
      { "breed": "Jersey", "quantity": 5 }
    ]
  }
]
```

---

## 6. **Historial de Condiciones de un Espacio**

**Endpoint:**
`GET /api/space-conditions/{spaceId}/history?days=7`

**Headers:**

* `Authorization: Bearer <JWT_TOKEN>`

**Explicación:**
Obtiene el historial de condiciones del espacio en los últimos 7 días.

**Respuesta esperada:**

```json
{
  "success": true,
  "message": "Histórico de condiciones del espacio",
  "data": [
    {
      "timestamp": "2024-06-21T10:00:00Z",
      "humidity": 60,
      "temperature": 25,
      "pollution": 1,
      // ...
    }
    // ...
  ]
}
```

---

## 7. **Evaluar Condiciones y Obtener Score de Bienestar**

**Endpoint:**
`POST /api/condition-check/{spaceId}`

**Headers:**

* `Authorization: Bearer <JWT_TOKEN>`

**Body (JSON):**

```json
{
  "timestamp": "2024-06-22T09:00:00Z",
  "humidity": 55,
  "temperature": 22,
  "pollution": 0.5,
  "foodKg": 20,
  "waterLiters": 200,
  "foodFrequencyDays": 1,
  "waterFrequencyDays": 1
}
```

**Explicación:**
Envía las condiciones actuales para que el sistema las evalúe y te devuelva score y alertas.
**Respuesta esperada:**

```json
{
  "success": true,
  "message": "Condiciones ideales",
  "data": {
    "wellbeingScore": 92,
    "alerts": []
  }
}
```

---

## 8. **Obtener Reporte del Espacio**

**Endpoint:**
`GET /api/reports/{spaceId}?period=week`

**Headers:**

* `Authorization: Bearer <JWT_TOKEN>`

**Explicación:**
Devuelve un resumen de bienestar y alertas del espacio para el periodo indicado.
**Respuesta esperada:**

```json
{
  "success": true,
  "message": "Informe de condiciones para el período",
  "data": {
    "avgWellbeing": 87.5,
    "records": 7,
    "totalAlerts": 2,
    "topAlerts": [
      { "alert": "Temperatura baja", "count": 2 }
    ]
  }
}
```

---

## 9. **Obtener Alertas Actuales**

**Endpoint:**
`GET /api/alerts/{spaceId}`

**Headers:**

* `Authorization: Bearer <JWT_TOKEN>`

**Explicación:**
Muestra las alertas actuales para ese espacio.
**Respuesta esperada:**

```json
{
  "success": true,
  "message": "Alertas actuales del espacio",
  "data": [
    "Poca agua disponible",
    "Temperatura fuera de rango"
  ]
}
```

---

### **¿Cómo hacer pruebas con Postman para los endpoints?**

1. **Selecciona el método HTTP correcto**:

   * `GET` para obtener datos
   * `POST` para crear
   * `PUT` para actualizar
   * `DELETE` para eliminar

2. **Copia el endpoint** tal como aparece en la documentación (usa la ruta exacta y reemplaza los parámetros dinámicos como `{spaceId}` o `{animalId}` por sus valores reales).

3. **Si requiere autenticación**, ve a la pestaña **Authorization** en Postman y elige `Bearer Token`.

   * En el campo **Token**, pega el valor obtenido en el login (`<JWT_TOKEN>`).

4. **Si el endpoint necesita un body** (`POST` y `PUT`), ve a la pestaña **Body** y selecciona **raw**, elige tipo **JSON**, y pega el ejemplo correspondiente.

5. **Presiona Send** y observa la respuesta.

   * Las respuestas en los ejemplos muestran el formato esperado.

---

### **Ejemplos para los diferentes tipos de endpoint**

* **GET**
  Solo necesitas el endpoint y, si requiere auth, el token:

  ```
  GET /api/animals
  Authorization: Bearer <JWT_TOKEN>
  ```

* **POST**
  Especifica body en JSON y el token:

  ```
  POST /api/animals/{spaceId}
  Body: { ... }
  Authorization: Bearer <JWT_TOKEN>
  ```

* **PUT**
  Similar a POST, pero para actualizar:

  ```
  PUT /api/animals/{animalId}
  Body: { ... }
  Authorization: Bearer <JWT_TOKEN>
  ```

* **DELETE**
  No necesitas body, solo endpoint y token:

  ```
  DELETE /api/animals/{animalId}
  Authorization: Bearer <JWT_TOKEN>
  ```

---

### **¿Cómo saber qué poner en el body y qué parámetros usar?**

* **En la documentación anterior**, en la tabla de endpoints, puedes ver para cada ruta:

  * Qué método HTTP usar.
  * Si necesitas pasar parámetros (`{spaceId}`, `{animalId}`, etc.).
  * Si necesitas enviar un JSON (para crear/actualizar).
  * Si necesita autenticación.

* **Si tienes dudas sobre el formato exacto del body**, usa los ejemplos anteriores y cambia solo los valores y los campos necesarios según el endpoint.
