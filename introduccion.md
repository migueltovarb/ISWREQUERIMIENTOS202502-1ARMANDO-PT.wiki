1. Introducción
 
Nombre del Proyecto: Plataforma de Inscripción a Cursos Universitarios
Versión: 1.0
Fecha: No definida
Elaborado por: Desarrolladores  de la universidad 
Aprobado por: Dirección Académica de la Universidad Cooperativa de Colombia

La Plataforma de Inscripción a Cursos Universitarios es un sistema web diseñado para optimizar y automatizar el proceso de registro académico dentro de la Universidad Cooperativa de Colombia. Su objetivo es ofrecer a los estudiantes una herramienta accesible para inscribirse en cursos, consultar horarios, verificar disponibilidad de cupos y recibir confirmaciones automáticas por correo. El sistema permitirá a los administradores gestionar cursos, docentes, horarios, cupos y pagos en línea para los cursos de extensión.

## 1.1 propósito

El propósito de este documento es identificar y especificar de forma detallada, clara y verificable los requerimientos funcionales y no funcionales del sistema Plataforma de Inscripción a Cursos Universitarios. El sistema busca optimizar la gestión de inscripciones académicas en línea dentro de la Universidad Cooperativa de Colombia, disminuyendo errores manuales y reduciendo tiempos administrativos. Este documento servirá como la base para el desarrollo, validación y mantenimiento de los requerimientos, organizados con su respectivo numeral y especificación ERS. Su objetivo es asegurar que el producto final cumpla las necesidades de los estudiantes, administradores y demás usuarios involucrados. También funcionará como referencia oficial para todas las etapas del ciclo de vida del software, garantizando una visión común sobre el sistema a construir.

## 1.2 Convenciones del documento

<html>
<body>
<!--StartFragment--><p data-start="187" data-end="433">Nombre del Proyecto: Plataforma de Inscripción a Cursos Universitarios<br data-start="257" data-end="260">
Versión: 1.0<br data-start="272" data-end="275">
Fecha: No definida<br data-start="293" data-end="296">
Elaborado por: Desarrolladores Python, Visual Studio Code<br data-start="353" data-end="356">
Aprobado por: Dirección Académica de la Universidad Cooperativa de Colombia</p>
<p data-start="435" data-end="788"><strong data-start="435" data-end="447">Resumen:</strong><br data-start="447" data-end="450">
La Plataforma de Inscripción a Cursos Universitarios gestionará el registro académico en línea, permitiendo que los estudiantes seleccionen cursos, consulten horarios, verifiquen cupos y reciban confirmaciones automáticas. Los administradores podrán gestionar cursos, docentes, horarios, cupos y pagos en línea de los cursos de extensión.</p>
<p data-start="790" data-end="1020"><strong data-start="790" data-end="811">Formato de texto:</strong><br data-start="811" data-end="814">
• Fuente Arial<br data-start="828" data-end="831">
• Tamaño 11pt, 14pt en negrilla para títulos<br data-start="875" data-end="878">
• Negrilla para títulos, secciones y términos clave<br data-start="929" data-end="932">
• Cursiva para ejemplos u observaciones<br data-start="971" data-end="974">
• Texto monoespaciado para comandos o código</p>
<p data-start="1022" data-end="1054"><strong data-start="1022" data-end="1052">Formato de requerimientos:</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Tipo | Formato | Ejemplo
-- | -- | --
Requerimiento General | REQ-NNN | REQ-001
Requerimiento Funcional | RF-NNN | RF-001
Requerimiento No Funcional | RNF-NNN | RNF-001

</div></div>
<p data-start="1238" data-end="1606"><strong data-start="1238" data-end="1269">Convenciones del documento:</strong><br data-start="1269" data-end="1272">
• Los requerimientos funcionales usan el prefijo <strong data-start="1321" data-end="1327">RF</strong><br data-start="1327" data-end="1330">
• Los requerimientos no funcionales usan el prefijo <strong data-start="1382" data-end="1389">RNF</strong><br data-start="1389" data-end="1392">
• Los nombres de módulos, menús o botones se presentan entre comillas<br data-start="1461" data-end="1464">
• Las flechas → representan flujo o relación entre procesos<br data-start="1523" data-end="1526">
• Los términos clave se mantienen en <strong data-start="1563" data-end="1575">negrilla</strong> para destacar su importancia</p>
<p data-start="1608" data-end="1752"><strong data-start="1608" data-end="1636">Numeración y estructura:</strong><br data-start="1636" data-end="1639">
• Secciones numeradas con el formato 1, 1.1, 1.1.1<br data-start="1689" data-end="1692">
• Los requerimientos pueden presentarse en listas o tablas</p><!--EndFragment-->
</body>
</html>

## 1.3    Público objetivo y sugerencias de lectura 
        
        Este documento está dirigido a:
•	Desarrolladores y programadores, quienes implementarán los requerimientos descritos.
•	Analistas y diseñadores de software, encargados de validar la arquitectura del sistema.
•	Administradores de la universidad, responsables de supervisar la funcionalidad y operatividad de la plataforma.
•	Equipo de pruebas (QA), que elaborará los casos de prueba para verificar el cumplimiento de los requerimientos.
•	Docentes y estudiantes, como usuarios finales que interactuarán con el sistema para realizar procesos académicos.


## 1.4  Alcance del producto

La Plataforma de Inscripción a Cursos Universitarios permitirá a los estudiantes inscribirse de manera digital en los cursos ofrecidos por la universidad.
El sistema ofrecerá funciones de consulta de horarios, disponibilidad de cupos, gestión de docentes y administración de cursos.
Además, integrará un módulo de pagos en línea para los cursos de extensión, generando comprobantes y facturas electrónicas.
Los principales objetivos del software son:
•	Reducir el tiempo de los procesos administrativos.

## 1.5  enlaces    word     
