

###  <u> **¿Que Servicios tenemos?** </u>

Actualmente nuestro proyecto cuenta con un conjunto de servicios **RESTful** enfocados prácticamente en su totalidad en la lectura de datos (operaciones GET), siendo estos:
 
1.  **Servicio de información del Estudiante (GET /api/estudiantes/:id)**:
- **Que hace**: Retorna los datos básicos y de perfil del estudiante, incluyendo el estado de su curso EAA
2.  **Servicio de postulaciones (GET /api/estudiantes/:id/postulaciones)**:
- **Que hace**: Retorna el historial de solicitudes activas de un estudiante para poder mostrar un seguimiento de sus estados.
3.  **Servicio de Avance curricular (GET /api/estudiantes/:id/avance)**:
- **Que hace**: Devuelve los datos de las asignaturas aprobadas por el estudiante para permitirle realizar una revisión de sus cumplimientos de requisitos mucho más cómoda.
4.  **Servicio de Ofertas de ayudantías (GET /api/ayudantías)**: 
- **Que hace**: Obtiene un catálogo global de vacantes de ayudantías disponibles.

### <u> **Como los utilizamos** </u>
En nuestro prototipo, la integración de estos servicios ocurre en el frontend, específicamente en el componente principal de la página, que se encarga de gestionar la forma en que se muestra toda la información. Para esto se ha trabajado por ejemplos con la función nativa ***"fetch"*** de JavaScript, para obtener ciertos datos al cargar la página. Además de esto, también se tiene cierta información solicitada bajo demanda, donde el usuario debe interactuar para ejecutar el ***"fetch"*** al servicio correspondiente.

>  Nota: Actualmente usamos un ***STUDENT_ID*** fijo a modo de prototipo