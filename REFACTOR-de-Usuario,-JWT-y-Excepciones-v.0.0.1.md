## Objetivo y alcance

Este refactor está centrado exclusivamente en la lógica de autenticación, gestión de usuario y seguridad, modernizando y corrigiendo el backend para dejarlo alineado con buenas prácticas y facilitar su integración, testing y evolución.

---

## Cambios aplicados

### 1. **Flujo de Login, Registro y Perfil**

- **Validación estricta de datos de entrada:**  
  Todos los DTOs (`RegisterDto`, `LoginDto`, `UpdateProfileDto`) usan atributos `[Required]`, `[EmailAddress]`, `[StringLength]` y el modificador `required`.  
  Los endpoints de registro y login solo aceptan datos válidos, devolviendo un error 400 si falta o es incorrecto cualquier campo.

- **Registro de usuario:**  
  - Verifica si el email ya está registrado.
  - Si no existe, crea un usuario nuevo hasheando la contraseña (BCrypt).
  - Devuelve un JWT válido al registrarse correctamente.

- **Login de usuario:**  
  - Busca usuario por email.
  - Comprueba la contraseña con BCrypt.
  - Devuelve JWT solo si es válido, o error 401 si las credenciales no son correctas.

- **Obtención de perfil (`/api/user/profile`):**  
  - El endpoint requiere autenticación.
  - Extrae siempre el userId del claim `"id"` del token JWT.
  - Devuelve el usuario autenticado (sin exponer el hash de la contraseña).

---

### 2. **Refactor y robustecimiento del JWT**

- **Nueva clase JwtUtils:**  
  - Genera el JWT incluyendo el claim `"id"`, además de `"username"` y `"email"`, permitiendo a todos los controladores recuperar el identificador del usuario de manera homogénea.
  - El secreto se obtiene siempre de variable de entorno (`JwtKey`), nunca hardcodeado.
  - Expiración por defecto de 7 días, configurable.

- **Validación y configuración global:**  
  - El backend valida todos los JWT usando el mismo secreto y parámetros de seguridad.
  - Middleware configurado para usar el esquema Bearer.

---

### 3. **Gestión global de errores y excepciones**

- **Excepciones personalizadas:**  
  - Se crearon `BadRequestException`, `UnauthorizedException`, `NotFoundException`, para controlar errores de dominio y validación.
  - Los servicios y controladores lanzan estas excepciones según corresponda.

- **Middleware de error global:**  
  - Todas las excepciones no controladas son interceptadas y devueltas en formato uniforme:  
    `{ success: false, message: "...", data: null }`
  - El middleware asigna automáticamente el código HTTP correcto según la excepción lanzada (400, 401, 404, 500).

- **Mensajes homogéneos y en español:**  
  - Todos los errores devuelven mensajes claros, amigables y en español, para facilitar el trabajo de front y QA.

---

### 4. **Mejoras de buenas prácticas y extensibilidad**

- **Inyección de dependencias (DI):**  
  Servicios y utilidades usan DI, facilitando los tests y futuras ampliaciones.
- **Preparación para nuevos flujos (ej: refresh tokens):**  
  La base es ahora fácilmente ampliable para futuras mejoras.

---

## Ejemplo de flujo tras el refactor

1. **Registro de usuario:**
    ```json
    POST /api/auth/register
    {
      "username": "muukiuser",
      "name": "Nombre Ejemplo",
      "email": "test@muuki.com",
      "password": "Password123"
    }
    // Respuesta: { "token": "eyJhbGciOiJIUzI1NiIsIn..." }
    ```

2. **Login:**
    ```json
    POST /api/auth/login
    {
      "email": "test@muuki.com",
      "password": "Password123"
    }
    // Respuesta: { "token": "eyJhbGciOiJIUzI1NiIsIn..." }
    ```

3. **Obtener perfil:**
    ```http
    GET /api/user/profile
    Authorization: Bearer <token>
    // Respuesta: { "id": "...", "username": "...", "name": "...", "email": "...", ... }
    ```

- Si cualquier dato es inválido, el backend responde 400.
- Si el token es inválido o falta, responde 401.
- Todos los mensajes de error son claros y uniformes.

---

## Resumen final

- El backend es ahora seguro, robusto y profesional en toda la gestión de login, registro y perfil.
- El JWT se usa correctamente, permitiendo flujos protegidos sin ambigüedad.
- La gestión de errores y validaciones es homogénea y fácil de mantener.
- El sistema está listo para testeo automático, ampliaciones y despliegues reales.
