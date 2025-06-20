# Refactorización

> **Versión:** v0.0.1  
> **Fecha:** Junio 2025  
> **Repositorio:** [MuukiBackend](https://github.com/erikamc99/MuukiBackend/tree/v0.0.1)

---

## 1. Resumen Ejecutivo

Esta documentación recoge **todos los cambios y decisiones técnicas** de la gran refactorización realizada en el backend de Muuki (rama `v.0.0.1`).  
El objetivo ha sido modernizar, optimizar y desacoplar la lógica de negocio siguiendo los principios SOLID, DRY, KISS y Clean Code, dejando el backend preparado para crecer y para su integración directa con el nuevo frontend.

---

## 2. Cambios estructurales clave

- **Servicios desacoplados por dominio:** Espacios, Animales, Razas, Condiciones, Usuarios.
- **Eliminación de lógica duplicada o ambigua.**
- **Validaciones estrictas en DTOs** usando anotaciones.
- **Internacionalización de errores:** Todos los mensajes en español, formato uniforme.
- **Gestión centralizada de errores con excepciones personalizadas y middleware.**
- **Separación clara de modelos y DTOs.**
- **Endpoints RESTful limpios, parametrizables y sin rutas innecesarias.**
- **Migración de campo `Type` a `Species` en animal.**
- **Swagger actualizado y seguro.**
- **Preparado para extensión y testing automático.**

---

## 3. Seguridad y buenas prácticas implementadas

- Contraseñas con hash seguro (BCrypt).
- JWT con expiración, claims mínimos y secreto desde entorno.
- Endpoints críticos protegidos por `[Authorize]`.
- CORS abierto solo en desarrollo (fácil de restringir en producción).
- Validaciones automáticas de entrada en todos los endpoints.
- No se exponen datos sensibles en respuestas ni tokens.

---

## 4. Gestión de errores y excepciones

- **Excepciones personalizadas** (`NotFoundException`, `BadRequestException`, `UnauthorizedException`...) en la carpeta `/Exceptions`.
- **Middleware global** que transforma cada excepción en su código HTTP adecuado (400, 401, 404, 500...).
- Todos los mensajes unificados en español y sin stacktraces expuestos.

---

## 5. Endpoints principales tras refactor

### Autenticación y usuario
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/user/profile`
- `PUT /api/user/profile`

### Espacios
- `GET /api/space`
- `POST /api/space`
- `GET /api/space/{spaceId}`
- `PUT /api/space/{spaceId}`
- `DELETE /api/space/{spaceId}`

### Animales
- `GET /api/animals`
- `POST /api/animals/{spaceId}`
- `GET /api/animals/{animalId}`
- `PUT /api/animals/{animalId}`
- `DELETE /api/animals/{animalId}`

### Razas (por animal)
- `GET /api/breeds/{spaceId}/animals/{animalId}`
- `POST /api/breeds/{spaceId}/animals/{animalId}`
- `DELETE /api/breeds/{spaceId}/animals/{animalId}/{breedName}`

### Condiciones
- `GET /api/space-conditions/{spaceId}/history?days=N`
- CRUD de settings ideales: `/api/condition-settings`
- Evaluación condiciones: `POST /api/condition-check/{spaceId}`

---

## 6. Validaciones y DTOs

- Todos los DTOs implementan validaciones (`[Required]`, `[StringLength]`, `[EmailAddress]`, `[Range]`).
- Los errores de validación devuelven 400 Bad Request automáticos y explicativos.

---

## 7. Principios y patrones aplicados

- **Inyección de dependencias** para todos los servicios.
- **Separación absoluta de lógica de negocio y controladores**.
- **Interfaces para servicios desacoplados y testables.**
- **Documentación Swagger segura, lista para QA y consumo externo.**
- **Nomenclatura clara, explícita y sin ambigüedad.**
- **Centralización de errores y respuestas homogéneas.**
- **Preparado para paginación y filtros a futuro.**

---

## 8. Migración y compatibilidad

- El backend es retrocompatible con el frontend tras actualizar rutas y nombres de campos (`Type`→`Species`).
- Extensible para nuevos dominios, modelos y lógica.
- Fácil de internacionalizar si se requiere.

---

## 9. Referencia a los commits y rama

Todos los cambios y la historia completa están en:  
[MuukiBackend/tree/v0.0.1](https://github.com/erikamc99/MuukiBackend/tree/v0.0.1)

---

## 10. Cómo contribuir o extender el backend

- Crea nuevos DTOs validados para toda entrada de usuario.
- Añade lógica solo en servicios, nunca en controladores.
- Crea excepciones nuevas si necesitas gestionar errores distintos.
- Sigue la convención de mensajes de error en español y respuestas `{ success, message, data }`.
- Documenta en Swagger cada endpoint nuevo o modificado.
- Añade tests unitarios y de integración para nuevas funcionalidades.

---

## 11. Contacto y soporte

Para dudas, bugs o mejoras, contacta con el equipo técnico o crea una issue en el repositorio.

---

### **¡Backend Muuki listo para crecer, mantener y escalar!**