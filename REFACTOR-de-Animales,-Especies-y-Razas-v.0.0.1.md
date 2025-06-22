## Objetivo de los cambios

El objetivo de esta refactorización ha sido:
- Limpiar y estructurar la lógica de gestión de animales y razas.
- Eliminar acoplamientos y errores conceptuales en breeds y especies.
- Unificar la validación de especies y razas en un único punto.
- Preparar el backend para ampliaciones futuras (más especies, razas, sensores...).
- Mejorar la mantenibilidad y trazabilidad, facilitando la integración con frontend y testeo.

---

## Refactor general realizado

- **Modelo animal-breed escalable**:  
  El modelo `Animal` ahora representa una especie y contiene un array de breeds. Cada breed tiene un nombre y una cantidad (`quantity`).  
  Las breeds ya no existen como entidad global ni están asociadas a un animalId específico.

- **Centralización de validaciones**:  
  Todas las especies y razas permitidas se encuentran en `Constants.cs`, lo que facilita su control y edición.

- **DTOs y respuestas alineadas**:  
  Se han definido DTOs claros para crear, actualizar y consultar animales, breeds y cantidades.  
  El endpoint GET de animales devuelve también el total sumado de cada especie.

- **CRUD limpio y atómico**:  
  Ahora es posible añadir, actualizar o eliminar tanto animales (especie) como breeds (raza/cantidad) de manera independiente y validada.

- **Eliminación de servicios/controles innecesarios**:  
  Toda la lógica de breeds independientes ha sido eliminada, centralizando la gestión en el servicio de animales (`AnimalService`).

---

## Funcionalidad añadida o mejorada

- **Gestión correcta de breeds y cantidades**:  
  Cada breed puede ser añadida, editada o eliminada por especie, y su cantidad se actualiza de manera atómica.

- **Actualización del nombre de breed con validación**:  
  Es posible actualizar el nombre de una breed, solo si es válida para la especie.

- **Cálculo automático de totales**:  
  El total de animales por especie se calcula sumando las quantities de todas sus breeds y se devuelve en la API.

- **Errores y validaciones homogéneas**:  
  Toda entrada es validada antes de ejecutarse y los errores se gestionan de forma global.

- **Preparación para ampliaciones**:  
  El backend está preparado para aceptar más especies, razas o atributos extra en breeds (por ejemplo, para futuros sensores).

---

## Cambios concretos en la arquitectura

- **Controladores refactorizados**:  
  Se ha limpiado la lógica en controllers. Ahora todo acceso a animales y breeds pasa por `AnimalController` y el service asociado.

- **Constantes centralizadas**:  
  Las especies, razas permitidas y tipos de espacio se exponen por endpoint (`ConstantsController`) y se controlan en un único archivo.

- **Modelos y DTOs claros**:  
  Los modelos de base y los DTOs de la API son consistentes y reflejan la realidad del dominio.

- **Servicios desacoplados**:  
  Ya no existen servicios ni controladores de breeds independientes.  
  Toda la lógica está en `AnimalService`.

- **Estructura de respuesta enriquecida**:  
  El GET de animales devuelve para cada especie:
  - El nombre de la especie
  - Las breeds asociadas y sus cantidades
  - El total de animales de esa especie

---

## Resultado

- Lógica clara y desacoplada, alineada al dominio real del proyecto.
- Facilita la mantenibilidad, el testing y la ampliación.
- Permite evolucionar el backend y frontend sin romper la lógica central.
- Todas las respuestas y errores están unificados, facilitando la integración continua y el trabajo en equipo.

---

## Ejemplo de estructura de respuesta de animales

```json
[
  {
    "species": "Gallo",
    "breeds": [
      { "breed": "Común", "quantity": 5 },
      { "breed": "Pita Pinta Asturiana", "quantity": 2 }
    ],
    "total": 7
  },
  {
    "species": "Gallina",
    "breeds": [
      { "breed": "Común", "quantity": 10 },
      { "breed": "Pita Pinta Asturiana", "quantity": 20 }
    ],
    "total": 30
  }
]
```

---

## Resumen final

La lógica de gestión de animales y breeds es ahora:

- Escalable y lista para crecer con nuevas especies, razas y futuros sensores.
- Totalmente alineada con las necesidades del dominio Muuki.
- Fácil de mantener, testear y extender por cualquier miembro del equipo.
- Homogénea en sus respuestas y validaciones, facilitando el trabajo con frontend y futuras integraciones.
