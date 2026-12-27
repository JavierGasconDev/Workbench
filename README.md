# Workbench

Espacio de trabajo personal para organizar proyectos, tareas, notas, recursos y objetivos.

## Funcionalidades previstas en el proyecto

- Panel con métricas de proyectos y tareas.
- Tablero Kanban con estados pendiente, en curso y completado.
- Notas, enlaces y objetivos asociados a cada proyecto.
- Historial de actividad y control de versiones en las ediciones.
- Persistencia local con H2.

## Tecnologías

Java 21, Spring Boot, Spring MVC, Spring Data JPA, H2, HTML, CSS y JavaScript.

## Arquitectura

La interfaz web consume una API REST. La capa de servicios valida las operaciones y el repositorio JPA gestiona la persistencia.

## Ejecución local

El proyecto requiere JDK 21 y Maven. Cuando el código esté disponible, desde la raíz se podrá ejecutar

~~~powershell
mvn spring-boot:run
~~~

La aplicación está configurada para abrirse en http://127.0.0.1:8080.

Para ejecutar las pruebas de integración

~~~powershell
mvn test
~~~

## Estado del repositorio

Este repositorio contiene únicamente la documentación inicial. El código fuente todavía no se ha publicado.

## Autor

Javier Gascón Pinedo
