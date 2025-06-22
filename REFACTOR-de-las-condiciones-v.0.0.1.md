## Objetivo de los cambios

El objetivo de esta refactorización ha sido:
- Limpiar, estructurar y escalar la lógica del módulo de condiciones.
- Unificar criterios de validación, respuestas y DTOs.
- Permitir el cálculo de bienestar y alertas.
- Mejorar el registro histórico y la consulta agregada de datos.
- Facilitar la integración futura con notificaciones y ampliaciones de negocio.

---

## Refactor general realizado

- **Separación total de modelos y DTOs:**  
  Se ha creado una estructura clara de DTOs de entrada y salida para todas las operaciones relacionadas con condiciones, evitando exponer modelos internos en la API.

- **Centralización de la lógica de evaluación:**  
  Toda la lógica de chequeo, comparación con settings ideales, generación de alertas y cálculo de bienestar se ha trasladado a un servicio evaluador central (`ConditionEvaluatorService`).  
  Esto facilita la mantenibilidad, los tests y futuras ampliaciones.

- **Homogeneización de las respuestas:**  
  Ahora todos los endpoints relacionados con condiciones, alertas, bienestar e histórico responden en un formato uniforme:  
  `{ success, message, data }`

- **Eliminación de duplicidad y magic numbers:**  
  Los valores umbral y criterios se definen por constantes privadas, evitando números “mágicos” dispersos en el código.

- **Validaciones robustas:**  
  Todas las entradas se validan usando atributos y lógica en los DTOs, y los errores se gestionan por middleware de error global.

---

## Funcionalidad añadida o mejorada

- **Evaluación en tiempo real y registro de condiciones:**  
  Cada vez que se registran condiciones de un espacio, el sistema:
    - Calcula si cada parámetro está dentro del rango ideal,
    - Genera una lista de alertas personalizadas,
    - Calcula el porcentaje de bienestar,
    - Almacena todo el registro, score y alertas en el histórico.

- **Consultas enriquecidas:**  
  Se han añadido endpoints para:
    - Consultar histórico por días,
    - Consultar alertas actuales (último registro),
    - Consultar nivel de bienestar actual,
    - Obtener reportes agregados (medias, totales, alertas más comunes) por periodo configurable.

- **Criterios de periodos normalizados:**  
  Los informes agregados soportan los periodos de día, semana, quincena, mes, 6 meses y año, facilitando la explotación estadística desde el front.

- **Preparación para ampliaciones:**  
  La nueva estructura está lista para integrar futuras ampliaciones como notificaciones en tiempo real o informes avanzados, sin afectar la lógica core.

---

## Cambios concretos en la arquitectura

- **Controladores refactorizados:**  
  Se ha limpiado y unificado el código de los controladores, eliminando lógica de negocio directa y utilizando siempre los servicios y DTOs definidos.

- **Modelos históricos ampliados:**  
  El modelo de histórico de condiciones (`SpaceConditionEntry`) ahora guarda todos los parámetros, las alertas generadas y el nivel de bienestar para cada registro.

- **Consistencia y naming:**  
  Todos los nombres y rutas de endpoints se han alineado con el dominio y las convenciones del proyecto.

- **Documentación y pruebas:**  
  Se han actualizado ejemplos para Postman, bodies de request y respuestas esperadas, asegurando la trazabilidad y facilidad de pruebas en el equipo.

---

## Resultado

La lógica de condiciones es ahora:
- Clara y desacoplada,
- Fácil de mantener y extender,
- Uniforme en sus respuestas,
- Lista para cubrir tanto la demo actual como necesidades futuras de monitorización real.
