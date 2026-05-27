# Modelo Relacional del Sistema de Gestión de Horarios

Este modelo relacional representa la estructura de datos de un sistema orientado a la administración y control de horarios de formación. Su propósito es organizar de manera clara la información relacionada con los salones, los instructores, los grupos de formación, los bloques de horario y las observaciones asociadas a cada programación.

La base del sistema está compuesta por varias entidades que se relacionan entre sí para permitir una gestión ordenada de las sesiones programadas. Cada tabla cumple una función específica dentro del modelo, garantizando la integridad de los datos y facilitando el seguimiento de la información.

---

## 1. Tabla `class_room`

La tabla `class_room` almacena la información de los salones o aulas disponibles dentro de la institución. Esta entidad permite registrar las características básicas del espacio físico donde se desarrollan las actividades de formación.

### Campos
- `id_classroom`: identificador único del salón. Es la clave primaria de la tabla.
- `name`: nombre o referencia del salón.
- `capacity`: capacidad máxima de personas permitidas en el salón.
- `equipment_items`: equipos, herramientas o recursos disponibles en el aula.

### Función en el sistema
Esta tabla permite saber qué salones existen, cuántas personas pueden ingresar y qué recursos tienen disponibles para la actividad académica. Es fundamental para asignar correctamente un espacio según las necesidades del grupo y del instructor.

---

## 2. Tabla `instructor`

La tabla `instructor` contiene los datos de los instructores o docentes encargados de dirigir los procesos de formación. Esta entidad permite identificar y registrar la información personal y de contacto de cada instructor.

### Campos
- `id_instructor`: identificador único del instructor. Es la clave primaria de la tabla.
- `first_name`: nombre del instructor.
- `last_name`: apellido del instructor.
- `email`: correo electrónico de contacto.
- `phone`: número telefónico.

### Función en el sistema
Esta tabla es importante porque permite asignar un responsable académico a cada bloque horario. Gracias a esta información, el sistema puede llevar control de quién dicta cada sesión o actividad programada.

---

## 3. Tabla `training_group`

La tabla `training_group` almacena la información de los grupos de formación o grupos de estudiantes. Esta entidad representa a los aprendices que participan en las diferentes sesiones.

### Campos
- `id_training_group`: identificador único del grupo. Es la clave primaria de la tabla.
- `name`: nombre del grupo.
- `student_count`: cantidad de estudiantes pertenecientes al grupo.
- `code`: código o referencia del grupo.

### Función en el sistema
Esta tabla permite organizar a los estudiantes por grupos y relacionarlos con los horarios correspondientes. De esta manera, el sistema puede identificar fácilmente qué grupo asiste a determinada sesión de formación.

---

## 4. Tabla `schedule_block`

La tabla `schedule_block` es el núcleo principal del modelo, ya que registra cada bloque de horario programado. En esta tabla se concentran las relaciones entre el salón, el instructor y el grupo de formación.

### Campos
- `id_schedule_block`: identificador único del bloque horario. Es la clave primaria de la tabla.
- `id_room`: referencia al salón asignado.
- `id_training_group`: referencia al grupo de formación asignado.
- `id_instructor`: referencia al instructor encargado.
- `start_time`: hora de inicio del bloque.
- `end_time`: hora de finalización del bloque.
- `status`: estado actual del bloque horario, por ejemplo: programado, activo, finalizado o cancelado.

### Función en el sistema
Esta tabla permite registrar la programación de las actividades académicas. Aquí se define qué salón se utilizará, qué grupo asistirá, qué instructor estará a cargo y en qué horario se realizará la sesión. Por esta razón, es la tabla más importante del modelo, ya que conecta las demás entidades y permite el funcionamiento general del sistema.

---

## 5. Tabla `observation`

La tabla `observation` almacena comentarios, novedades o incidencias relacionadas con un bloque horario específico. Esta tabla funciona como un registro de seguimiento o control sobre cada programación realizada.

### Campos
- `id_observation`: identificador único de la observación. Es la clave primaria de la tabla.
- `id_schedule_block`: referencia al bloque horario al que pertenece la observación.
- `author`: autor o responsable de la observación.
- `text`: descripción del comentario, novedad o incidencia.
- `severity`: nivel de severidad o importancia de la observación.

### Función en el sistema
Esta tabla permite dejar constancia de cualquier situación relevante ocurrida durante un bloque horario. Por ejemplo, puede usarse para registrar problemas con el salón, ausencia del instructor, retrasos, inconvenientes técnicos o cualquier otra novedad importante.

---

# Relaciones entre las tablas

El modelo establece relaciones de uno a muchos entre varias entidades:

## Relación entre `class_room` y `schedule_block`
Un salón puede estar asociado a muchos bloques horarios, pero cada bloque horario solo se desarrolla en un salón específico.

## Relación entre `training_group` y `schedule_block`
Un grupo de formación puede tener varios bloques horarios, pero cada bloque horario corresponde a un solo grupo.

## Relación entre `instructor` y `schedule_block`
Un instructor puede participar en varios bloques horarios, pero cada bloque horario tiene un único instructor asignado.

## Relación entre `schedule_block` y `observation`
Un bloque horario puede tener múltiples observaciones, pero cada observación pertenece únicamente a un bloque específico.

---

# Descripción general del funcionamiento

El sistema inicia con el registro de los salones, instructores y grupos de formación. Posteriormente, se crean los bloques horarios, donde se asigna cada grupo a un salón y se relaciona con un instructor en un horario determinado. Finalmente, si ocurre alguna situación especial durante la ejecución de una sesión, esta puede quedar registrada en la tabla `observation`.

Este diseño permite llevar un control claro, organizado y escalable de la programación académica. Además, facilita la consulta de información, la asignación de recursos y el seguimiento de novedades dentro del proceso de formación.

---

# Importancia del modelo

Este modelo relacional es útil porque:

- Organiza la información de forma lógica y estructurada.
- Evita la duplicidad de datos.
- Permite relacionar correctamente salones, instructores, grupos y horarios.
- Facilita el control de incidencias mediante observaciones.
- Mejora la administración y seguimiento de las sesiones programadas.

---

# Conclusión

En conclusión, este modelo relacional brinda una base sólida para desarrollar un sistema de gestión de horarios eficiente. Cada tabla cumple una función específica dentro del proceso y, al relacionarse entre sí, permiten mantener la información ordenada, coherente y fácilmente administrable. Gracias a esta estructura, el sistema puede crecer y adaptarse a nuevas necesidades sin perder consistencia en sus datos.
