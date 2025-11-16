# Sistema de Gestión de Talleres Educativos - Arquitectura

## Descripción General

EduTaller es un sistema integral para la gestión de talleres y seminarios educativos que permite a las instituciones educativas administrar cursos, inscripciones, pagos, materiales y certificados.

## Arquitectura del Sistema

### Backend - Java Spring Boot
- **Framework**: Spring Boot 3.x
- **Lenguaje**: Java 17
- **Base de Datos**: MongoDB
- **Seguridad**: Spring Security con JWT
- **Build Tool**: Maven
- **Patrón**: Arquitectura en capas (Controlador → Servicio → Repositorio → Dominio)

### Frontend - React
- **Framework**: React 18 con TypeScript
- **Estado**: Zustand
- **Estilos**: Tailwind CSS
- **Routing**: React Router DOM
- **HTTP Client**: Axios

## Modelo de Dominio

### Entidades Principales

1. **Usuario**
   - Tres roles: ADMIN, INSTRUCTOR, ESTUDIANTE
   - Autenticación y autorización basada en roles

2. **Taller**
   - Información del curso/taller
   - Gestión de cupos y estado
   - Contenido multimedia

3. **Inscripcion**
   - Relación entre estudiante y taller
   - Estado de pago y asistencia
   - Control de capacidad

4. **MaterialTaller**
   - Recursos educativos
   - Acceso controlado por permisos

5. **Certificado**
   - Generación automática al completar
   - Código único de validación

## Flujos Principales

### 1. Flujo de Inscripción
1. Estudiante explora talleres disponibles
2. Selecciona un taller y se inscribe
3. Sistema verifica cupo disponible
4. Procesa pago simulado
5. Confirma inscripción

### 2. Flujo de Gestión de Contenido
1. Instructor crea/actualiza materiales
2. Sistema almacena referencias
3. Estudiantes acceden según permisos
4. Control de acceso basado en estado de pago

### 3. Flujo de Certificación
1. Instructor marca inscripción como completada
2. Sistema genera certificado
3. Asigna código único
4. Estudiante puede descargar/validar

## Seguridad

- Autenticación basada en JWT
- Autorización por roles
- Control de acceso a nivel de endpoint
- Validación de entrada con Bean Validation

## Consideraciones Técnicas

### Backend
- Manejo global de excepciones
- DTOs para requests/responses
- Paginación en listados
- Índices en MongoDB para performance

### Frontend
- Componentes modulares y reutilizables
- Gestión de estado centralizada
- Manejo de errores consistente
- Diseño responsive

## Diagramas

Se incluirán diagramas UML de clases, diagrama de componentes y diagrama C4 de contexto.