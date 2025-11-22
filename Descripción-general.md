## 2.1 Perspectiva del producto

El sistema es una plataforma digital diseñada para gestionar la inscripción de cursos universitarios. Permitirá que los estudiantes consulten la oferta académica, revisen horarios, verifiquen la disponibilidad de cupos e inscriban asignaturas de manera simple y organizada desde dispositivos móviles o equipos de escritorio. La interfaz será clara y fácil de usar para facilitar el proceso académico.

Los usuarios podrán crear una cuenta, iniciar sesión y seleccionar los cursos disponibles según su programa académico. Cada inscripción quedará registrada en la base de datos central de la universidad, garantizando orden y trazabilidad en los procesos administrativos. La plataforma incluirá además la gestión de docentes y la administración de cursos por parte del personal autorizado.

El objetivo principal del sistema es reducir el tiempo de los procesos administrativos, disminuir errores en las inscripciones y agilizar la gestión académica. Con esto se busca ofrecer una experiencia más eficiente tanto para los estudiantes como para los funcionarios universitarios.

Diagrama de contexto:

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/28570182-73fe-4ffd-915d-0386aef88e85" />

## 2.2 Funciones del producto

Diagrama de clases UML:

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/82c16dfa-fcd9-4be8-bc1c-8e8ef59bb2fb" />


## 2.3 Características de los usuarios

A continuación, se describen las clases de usuarios que se anticipa utilizarán este producto. Cada clase se diferencia por la frecuencia de uso, el nivel de privilegios de acceso y el conjunto de funciones del sistema que emplean.

### 1. Estudiantes

•	Frecuencia de uso: Alta (especialmente durante los periodos de inscripción).

•	Funciones utilizadas: Consulta de cursos, inscripción, pago de matrícula y verificación de confirmación.

•	Nivel técnico: Básico; los usuarios deben poder navegar por interfaces web y realizar operaciones comunes en línea.

•	Nivel de seguridad o privilegio: Limitado; solo pueden acceder a su información personal y a los cursos disponibles.

•	Nivel educativo: Estudiantes universitarios.

•	Experiencia: Variable, dependiendo de su familiaridad con plataformas académicas.

•	Descripción: Es la clase de usuario más importante del sistema, ya que la plataforma está diseñada principalmente para facilitar el proceso de inscripción y consulta académica.

### 2. Administradores Académicos

•	Frecuencia de uso: Media a alta (principalmente antes y durante el inicio de los periodos académicos).

•	Funciones utilizadas: Creación, edición y eliminación de cursos; gestión de docentes, horarios y cupos; generación de reportes académicos y financieros.

•	Nivel técnico: Intermedio a alto; los usuarios deben conocer el sistema de gestión académica.

•	Nivel de seguridad o privilegio: Alto; tienen acceso total a la información de cursos, docentes e inscripciones.

•	Nivel educativo: Personal administrativo o coordinadores de programa.

•	Experiencia: Amplia experiencia en manejo de datos académicos y procesos institucionales.

•	Descripción: Clase esencial para garantizar la actualización y exactitud de la información dentro del sistema.

### 3. Docentes
•	Frecuencia de uso: Baja a media.

•	Funciones utilizadas: Visualización de cursos asignados, lista de estudiantes e información de horarios.

•	Nivel técnico: Básico a intermedio; deben manejar herramientas digitales para la gestión académica.

•	Nivel de seguridad o privilegio: Medio; acceso restringido a los datos de sus cursos asignados.

•	Nivel educativo: Profesores universitarios.

•	Experiencia: Habituales en el uso de plataformas académicas para registro y seguimiento de estudiantes.

•	Descripción: Clase relevante para el seguimiento académico, aunque con menor interacción que estudiantes y administradores.


### Clases de usuarios más importantes:
1.	Estudiantes, por ser los principales beneficiarios del sistema.

2.	Administradores Académicos, responsables de la correcta operación y gestión de datos.

Docentes se consideran una clase secundaria con requerimientos específicos y menos críticos para el funcionamiento general.
Cada clase de usuario tendrá una interfaz personalizada según su rol y nivel de acceso.


## 2.4 Ambiente de Operación


El sistema funcionará como una plataforma virtual para la inscripción de cursos universitarios y operará dentro del siguiente entorno tecnológico:


### Infraestructura tecnológica


* Computadores de escritorio y portátiles utilizados por estudiantes, docentes y personal administrativo.

Dispositivos móviles como teléfonos y tabletas utilizados por los estudiantes para consultar horarios, cupos y realizar inscripciones.

Servidores institucionales encargados de almacenar cursos, horarios, información académica y registros de pago.

Conectividad

Conexión a Internet estable para garantizar el acceso desde cualquier lugar.

Sincronización en tiempo real entre la base de datos académica y las operaciones de inscripción, asignación de cupos y pagos.

Interacción con hardware

Equipos administrativos del área académica para gestión de cursos y profesores.

No requiere dispositivos físicos especializados salvo lo tradicional en oficinas (impresoras para reportes o certificados si se necesitan).

Condiciones ambientales

Uso en entornos administrativos de la universidad y en espacios personales de los estudiantes.

Funcionamiento continuo bajo condiciones estándar de temperatura e iluminación.

Software operativo

Plataforma accesible por navegadores modernos.

Aplicación móvil para acceso rápido a horarios, cupos e inscripciones.

Integración con un servicio de correo electrónico para enviar confirmaciones automáticas.

Integración con pasarelas de pago en línea para los cursos de extensión.

Guía de uso

Instrucciones sobre registro, inicio de sesión, búsqueda de cursos y selección de horarios.

Pasos para inscribirse y verificar cupos disponibles en tiempo real.

Indicaciones para realizar pagos en línea cuando el curso lo requiera.

Pasos para recibir y revisar la confirmación enviada al correo institucional o personal.



