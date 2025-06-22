### ¿Cómo funciona el archivo?

* **Incluye ejemplos para todos los endpoints**.
* Usa una **variable de entorno `{{base_url}}`** (puedes poner ahí la URL de tu backend, ejemplo: `http://localhost:5098`).
* El **token JWT** se pone en la variable de entorno `jwt_token`, y se autoinserta en los headers.
* Cada request tiene un ejemplo de body (donde aplica).

---

### Cómo importar y usarlo:

1. Descarga el archivo `.json`.
2. En Postman, ve a **Importar** > selecciona el archivo.
3. Ve a la sección de **Variables de entorno** y configura:
   * `base_url` con la URL de tu backend.
   * `jwt_token` con el valor devuelto al hacer login o registro.
4. Haz click en cualquier request de la colección, edita los datos si lo necesitas, y presiona **Send**.

[Descargar colección de Postman](https://drive.google.com/file/d/1TTThlo6nt_GVlCmP54DidzWjNL5VUXSB/view?usp=sharing)
