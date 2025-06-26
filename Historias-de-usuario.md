👤 Gestión de Usuarios

🆔 HU01 — Registro de usuario

Como usuario,
quiero poder registrarme en la app,
para acceder a mis espacios de granja.

Feature: Registro de usuarios
  Scenario: Usuario se registra exitosamente
    **Given** que soy un nuevo usuario
    **When** ingreso mis datos válidos en el formulario de registro
    And presiono el botón de registrarse
    **Then** debería ser redirigido a la pantalla principal con mi sesión iniciada


⸻

🆔 HU02 — Inicio de sesión

Como usuario,
quiero iniciar sesión con mis credenciales,
para acceder a la información de mi granja.

Feature: Inicio de sesión
  Scenario: Usuario inicia sesión exitosamente
    **Given** que soy un usuario registrado
    **When** ingreso mis credenciales correctas
    And presiono el botón de iniciar sesión
    **Then** debería acceder a la aplicación y ver la pantalla de inicio


⸻

🆔 HU03 — Cierre de sesión

Como usuario,
quiero cerrar sesión,
para proteger mi información personal.

Feature: Cierre de sesión
  Scenario: Usuario cierra sesión
    **Given** que tengo una sesión activa
    **When** presiono el botón de cerrar sesión
    **Then** debería volver a la pantalla de login


⸻

🐓 Espacios y Animales

🆔 HU04 — Crear nuevo espacio

Como usuario,
quiero poder añadir un nuevo espacio de granja,
para gestionar diferentes ubicaciones.

Feature: Añadir espacio
  Scenario: Usuario añade un nuevo espacio
    Given que estoy en la pantalla de inicio
    When presiono el botón '+'
    And lleno los campos requeridos
    Then debería ver el nuevo espacio en el menú de espacios


⸻

🆔 HU05 — Añadir animales

Como usuario,
quiero poder añadir animales a un espacio,
para llevar un control detallado por especie, raza y cantidad.

Feature: Añadir animales
  Scenario: Usuario añade animales a un espacio
    Given que estoy en la sección de gestión de animales
    When selecciono especie, raza y cantidad
    And confirmo el registro
    Then debería ver los nuevos animales listados


⸻

🆔 HU06 — Gestión de animales

Como usuario,
quiero visualizar y gestionar los animales por especie,
para poder editarlos o eliminarlos si es necesario.

Feature: Gestión de animales
  Scenario: Usuario visualiza y modifica animales
    Given que estoy en la sección de gestión de animales
    When selecciono una tarjeta de especie
    Then debería poder ver, editar o eliminar las razas asociadas


⸻

🌡️ Monitoreo Ambiental

🆔 HU07 — Ver condiciones actuales

Como usuario,
quiero ver las condiciones actuales de mi espacio,
para saber si el entorno es adecuado.

Feature: Condiciones actuales
  Scenario: Usuario consulta condiciones del espacio
    Given que estoy en la pantalla de inicio
    Then debería ver la temperatura, humedad y nivel de contaminación actuales


⸻

🆔 HU08 — Ver estadísticas históricas

Como usuario,
quiero visualizar estadísticas ambientales históricas por día,
para evaluar tendencias y tomar decisiones.

Feature: Estadísticas ambientales
  Scenario: Usuario visualiza estadísticas históricas
    Given que estoy en la sección de estadísticas
    When selecciono un período de tiempo
    Then debería ver las gráficas de temperatura, humedad y otros indicadores


⸻

🆔 HU09 — Ver indicador de bienestar animal

Como usuario,
quiero ver un indicador visual de bienestar animal,
para saber si mis animales están en condiciones óptimas.

Feature: Bienestar animal
  Scenario: Usuario consulta nivel de bienestar
    Given que estoy en la pantalla de inicio
    Then debería ver el medidor de bienestar con un valor actual


⸻

🔔 Notificaciones y Ayuda

🆔 HU10 — Consultar notificaciones

Como usuario,
quiero ver las notificaciones pasadas de mis espacios,
para mantenerme informado de eventos importantes.

Feature: Notificaciones
  Scenario: Usuario consulta notificaciones
    Given que estoy en la pantalla de notificaciones
    Then debería ver la lista de alertas pasadas


⸻

🆔 HU11 — Ver ayuda contextual

Como usuario,
quiero acceder a una guía interactiva por sección,
para aprender a usar la app sin ayuda externa.

Feature: Guía interactiva
  Scenario: Usuario accede a ayuda contextual
    Given que estoy en cualquier sección de la app
    When presiono el ícono de ayuda
    Then debería ver los mensajes de guía paso a paso


⸻

🧑 Perfil

🆔 HU12 — Editar perfil

Como usuario,
quiero acceder a mi perfil y editar mis datos personales,
para mantener mi información actualizada.

Feature: Perfil de usuario
  Scenario: Usuario edita su perfil
    Given que estoy en la pantalla de perfil
    When presiono el botón de editar
    Then debería poder modificar mis datos personales