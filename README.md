# Microservicios MPAZ PRO 3.º

Servicios backend de la aplicación educativa MPAZ PRO 3.º. Cada microservicio es un proyecto Spring Boot independiente.

## Servicios

| Microservicio | Puerto | Función |
|---|---:|---|
| `ms-contenido` | 8081 | Objetivos de aprendizaje y preguntas |
| `ms-seguimiento` | 8082 | Estudiantes e intentos de evaluación |

Ambos usan Java 17, Gradle y una base de datos H2 en archivo.

## Requisitos

- Java 17 instalado.
- Conexión a Internet durante la primera ejecución para descargar dependencias.

Comprueba Java con:

```bash
java -version