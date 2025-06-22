## AuthController

| Método | Endpoint             | Descripción                                 | Auth |
| ------ | -------------------- | ------------------------------------------- | ---- |
| POST   | `/api/auth/register` | Registro de usuario. Devuelve un token JWT. | ❌    |
| POST   | `/api/auth/login`    | Login de usuario. Devuelve un token JWT.    | ❌    |

---

## UserController

| Método | Endpoint            | Descripción                                  | Auth |
| ------ | ------------------- | -------------------------------------------- | ---- |
| GET    | `/api/user/profile` | Obtiene el perfil del usuario autenticado.   | ✅    |
| PUT    | `/api/user/profile` | Actualiza el perfil del usuario autenticado. | ✅    |

---

## ConstantsController

| Método | Endpoint                      | Descripción                                | Auth |
| ------ | ----------------------------- | ------------------------------------------ | ---- |
| GET    | `/api/constants/space-types`  | Lista los tipos de espacio permitidos.     | ❌    |
| GET    | `/api/constants/animal-types` | Lista las especies de animales permitidas. | ❌    |
| GET    | `/api/constants/breeds`       | Lista de razas permitidas por especie.     | ❌    |

---

## SpaceController

| Método | Endpoint          | Descripción                                        | Auth |
| ------ | ----------------- | -------------------------------------------------- | ---- |
| GET    | `/api/space`      | Lista los espacios del usuario autenticado.        | ✅    |
| GET    | `/api/space/{id}` | Obtiene los detalles de un espacio por su ID.      | ✅    |
| POST   | `/api/space`      | Crea un nuevo espacio para el usuario autenticado. | ✅    |
| PUT    | `/api/space/{id}` | Actualiza un espacio existente del usuario.        | ✅    |
| DELETE | `/api/space/{id}` | Elimina un espacio del usuario autenticado.        | ✅    |

---

## AnimalController

| Método | Endpoint                                    | Descripción                                   | Auth |
| ------ | ------------------------------------------- | --------------------------------------------- | ---- |
| POST   | `/api/animals/{spaceId}`                    | Agrega animales a un espacio.                 | ✅    |
| GET    | `/api/animals`                              | Lista todos los animales del usuario.         | ✅    |
| GET    | `/api/animals/{animalId}`                   | Obtiene detalles de un animal específico.     | ✅    |
| PUT    | `/api/animals/{animalId}`                   | Actualiza un animal.                          | ✅    |
| DELETE | `/api/animals/{animalId}`                   | Elimina un animal.                            | ✅    |
| PUT    | `/api/animals/{animalId}/breed`             | Actualiza el nombre de una raza de un animal. | ✅    |
| DELETE | `/api/animals/{animalId}/breed/{breedName}` | Elimina una raza específica de un animal.     | ✅    |

---

## SpaceConditionController

| Método | Endpoint                                           | Descripción                                                                           | Auth |
| ------ | -------------------------------------------------- | ------------------------------------------------------------------------------------- | ---- |
| GET    | `/api/space-conditions/{spaceId}/history?days={n}` | Obtiene el historial de condiciones del espacio en los últimos `n` días (default: 7). | ✅    |

---

## WellbeingController

| Método | Endpoint                   | Descripción                                       | Auth |
| ------ | -------------------------- | ------------------------------------------------- | ---- |
| GET    | `/api/wellbeing/{spaceId}` | Obtiene el nivel de bienestar actual del espacio. | ✅    |

---

## ConditionCheckController

| Método | Endpoint                         | Descripción                                                                                                                                    | Auth |
| ------ | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| POST   | `/api/condition-check/{spaceId}` | Evalúa las condiciones actuales de un espacio y devuelve score de bienestar y alertas. Requiere datos en el body (temperatura, humedad, etc.). | ✅    |

---

## ReportController

| Método | Endpoint                                 | Descripción                                                                                           | Auth |
| ------ | ---------------------------------------- | ----------------------------------------------------------------------------------------------------- | ---- |
| GET    | `/api/reports/{spaceId}?period={period}` | Devuelve un reporte del espacio por período (`day`, `week`, `fortnight`, `month`, `6months`, `year`). | ✅    |

---

## AlertController

| Método | Endpoint                | Descripción                                    | Auth |
| ------ | ----------------------- | ---------------------------------------------- | ---- |
| GET    | `/api/alerts/{spaceId}` | Devuelve las alertas actuales para un espacio. | ✅    |

---

## ConditionSettingsController

| Método | Endpoint                       | Descripción                                                                   | Auth |
| ------ | ------------------------------ | ----------------------------------------------------------------------------- | ---- |
| GET    | `/api/condition-settings`      | Lista la configuración de condiciones por tipo y/o raza (filtros opcionales). | ✅    |
| POST   | `/api/condition-settings`      | Crea una nueva configuración de condiciones.                                  | ✅    |
| PUT    | `/api/condition-settings/{id}` | Actualiza una configuración de condiciones existente.                         | ✅    |
| DELETE | `/api/condition-settings/{id}` | Elimina una configuración de condiciones.                                     | ✅    |

---

### Notas

* **Auth:** ✅ requiere autenticación JWT, ❌ acceso público.
* Los endpoints aceptan y devuelven generalmente datos en JSON.
* La mayoría de los recursos (espacios, animales, reportes) están ligados al usuario autenticado y no permiten acceso cruzado.

