# Sistema de Gestión de Talleres Educativos (EduTaller)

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

***
## Requerimientos del sistema: 
### Requerimientos Funcionales (RQMF)
RQMF01 – El sistema debe permitir el inicio de sesión y la generación de tokens JWT, así como la validación de dichos tokens para acceder a recursos protegidos.

RQMF02 – El sistema debe permitir crear, editar, eliminar y publicar talleres o seminarios, incluyendo información como fechas, modalidad, instructores y estado.

RQMF03 – El sistema debe permitir listar los talleres disponibles filtrando por estado, fechas o modalidad.

RQMF04 – El sistema debe permitir buscar talleres mediante texto libre  y filtrar por modalidad (virtual/presencial).

RQMF05 – zLos usuarios deben poder inscribirse; el sistema debe actualizar cupos disponibles y permitir cancelar o completar una inscripción.

RQMF06 – El sistema debe procesar pagos mediante una estrategia simulada que determine probabilísticamente si un pago es exitoso o fallido.

RQMF07 – El sistema debe generar certificados en formato PDF para los participantes que completan un taller y permitir su descarga y verificación.

RQMF08 – El sistema debe permitir el almacenamiento, edición y eliminación de materiales asociados a cada taller, como documentos o enlaces.

RQMF09 – El sistema debe restringir el acceso según roles (administrador, instructor, estudiante); por ejemplo, los instructores solo deben administrar sus propios talleres.

### Requerimientos No Funcionales (RQMNF)
RQMNF01 – El sistema debe implementar control de acceso basado en roles, almacenamiento seguro de contraseñas y configuración segura.

RQMNF02 – Todos los datos enviados por el cliente deben ser validados, y los errores deben ser devueltos en un formato uniforme.

RQMNF03 – La base de datos debe utilizar índices y consultas optimizadas, manteniendo restricciones como la unicidad del correo electrónico del usuario.

RQMNF04 – El sistema debe seguir una arquitectura por capas, emplear interfaces, polimorfismo y patrones como Estrategia para pagos.

RQMNF05 – El sistema debe capturar excepciones, devolver mensajes consistentes y permitir rastrear errores sin comprometer información sensible.
***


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

***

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

