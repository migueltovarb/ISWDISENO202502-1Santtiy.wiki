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

## Requerimientos del sistema

### Requerimientos Funcionales (RQMF)

| ID      | Nombre                                           | Descripción                                                                                                                                                      |
|---------|--------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RQMF01  | Autenticación de usuarios                        | El sistema debe permitir el inicio de sesión y la generación de tokens JWT, así como la validación de dichos tokens para acceder a recursos protegidos.         |
| RQMF02  | Gestión de talleres                              | El sistema debe permitir crear, editar, eliminar y publicar talleres o seminarios, incluyendo información como fechas, modalidad, instructores y estado.        |
| RQMF03  | Consulta de talleres disponibles                 | El sistema debe permitir listar los talleres disponibles filtrando por estado, fechas o modalidad.                                                              |
| RQMF04  | Búsqueda de talleres por texto y modalidad       | El sistema debe permitir buscar talleres mediante texto libre y filtrar por modalidad (virtual/presencial).                                                     |
| RQMF05  | Gestión de inscripciones y cupos                 | Los usuarios deben poder inscribirse; el sistema debe actualizar cupos disponibles y permitir cancelar o completar una inscripción.                             |
| RQMF06  | Procesamiento de pagos (simulado)                | El sistema debe procesar pagos mediante una estrategia simulada que determine probabilísticamente si un pago es exitoso o fallido.                              |
| RQMF07  | Generación y validación de certificados          | El sistema debe generar certificados en formato PDF para los participantes que completan un taller y permitir su descarga y verificación.                       |
| RQMF08  | Gestión de materiales de talleres                | El sistema debe permitir el almacenamiento, edición y eliminación de materiales asociados a cada taller, como documentos o enlaces.                             |
| RQMF09  | Roles y permisos por perfil               | El sistema debe restringir el acceso según roles (administrador, instructor, estudiante); por ejemplo, los instructores solo deben administrar sus propios talleres. |

### Requerimientos No Funcionales (RQMNF)

| ID        | Nombre                                      | Descripción                                                                                                                                           |
|-----------|---------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| RQMNF01   | Seguridad de aplicación                     | El sistema debe implementar control de acceso basado en roles (RBAC), almacenamiento seguro de contraseñas y configuración segura (JWT, CORS, CSRF). |
| RQMNF02   | Validación de datos                         | Todos los datos enviados por el cliente deben ser validados, y los errores deben ser devueltos en un formato uniforme.                               |
| RQMNF03   | Persistencia y eficiencia en consultas      | La base de datos debe utilizar índices y consultas optimizadas, manteniendo restricciones como la unicidad del correo electrónico del usuario.       |
| RQMNF04   | Arquitectura limpia y mantenible            | El sistema debe seguir una arquitectura por capas, emplear interfaces, polimorfismo y patrones como Estrategia para pagos.                           |
| RQMNF05   | Observabilidad, robustez y manejo de errores| El sistema debe capturar excepciones, devolver mensajes consistentes y permitir rastrear errores sin comprometer información sensible.               |
| RQMNF06   | Documentación técnica del sistema           | El sistema debe estar documentado mediante diagramas de contexto, componentes, clases y otros materiales que faciliten la comprensión de su arquitectura. |

***
### Historias de Usuario
## Historias de Usuario Detalladas

---

### HU01 – Crear y gestionar talleres y seminarios

| Campo                 | Detalle |
|-----------------------|---------|
| **Identificador**     | HU01 |
| **Nombre**            | Crear y gestionar talleres y seminarios |
| **Descripción**       | Como instructor, quiero crear, editar y eliminar talleres o seminarios, para organizar las actividades académicas que imparto dentro de la plataforma. |
| **Criterios de aceptación** | 1. El instructor debe poder autenticarse con sus credenciales institucionales.<br>2. El sistema debe permitir crear talleres con todos los campos requeridos.<br>3. El sistema debe permitir editar y eliminar talleres existentes.<br>4. El sistema debe validar las fechas y el cupo máximo antes de guardar.<br>5. El sistema debe mostrar mensajes de confirmación o error según la acción realizada. |
| **Mockups**           |  |
| **Autor**             |  |

---

### HU02 – Buscar y filtrar talleres o seminarios

| Campo                 | Detalle |
|-----------------------|---------|
| **Identificador**     | HU02 |
| **Nombre**            | Buscar y filtrar talleres o seminarios |
| **Descripción**       | Como estudiante, quiero buscar y filtrar talleres o seminarios disponibles según criterios como categoría, fecha o ponente, para encontrar fácilmente los que más se ajusten a mis intereses. |
| **Criterios de aceptación** | 1. El sistema debe permitir al estudiante iniciar sesión con sus credenciales institucionales.<br>2. El sistema debe permitir realizar búsquedas de talleres o seminarios disponibles.<br>3. El sistema debe permitir filtrar resultados por criterios como nombre, categoría, fecha o ponente.<br>4. El sistema debe permitir visualizar la información completa del taller o seminario seleccionado. |
| **Mockups**           |  |
| **Autor**             |  |

---

### HU03 – Inscribirse y acceder a talleres o seminarios

| Campo                 | Detalle |
|-----------------------|---------|
| **Identificador**     | HU03 |
| **Nombre**            | Inscribirse y acceder a talleres o seminarios |
| **Descripción**       | Como estudiante, quiero inscribirme en los talleres o seminarios disponibles y realizar el pago en línea, para poder acceder al contenido y participar en las actividades programadas. |
| **Criterios de aceptación** | 1. El sistema debe permitir al estudiante iniciar sesión con sus credenciales institucionales.<br>2. El sistema debe permitir buscar y seleccionar talleres o seminarios disponibles.<br>3. El sistema debe permitir realizar el pago en línea mediante una pasarela integrada (o pago simulado).<br>4. El sistema debe validar el cupo disponible antes de confirmar la inscripción.<br>5. El sistema debe notificar la inscripción exitosa y habilitar el acceso al contenido correspondiente.<br>6. El sistema debe permitir al estudiante acceder al material del taller una vez completado el pago. |
| **Mockups**           |  |
| **Autor**             |  |

---

### HU04 – Gestión total del sistema

| Campo                 | Detalle |
|-----------------------|---------|
| **Identificador**     | HU04 |
| **Nombre**            | Gestión total del sistema |
| **Descripción**       | Como administrador, necesito tener permisos completos sobre todas las entidades del sistema (usuarios, talleres, pagos, materiales y certificados) para poder gestionar, mantener y supervisar correctamente el funcionamiento de la plataforma. |
| **Criterios de aceptación** | 1. El sistema debe permitir al administrador iniciar sesión con credenciales institucionales válidas.<br>2. El administrador podrá crear, editar y eliminar usuarios, talleres, pagos, materiales y certificados.<br>3. El sistema debe mostrar una interfaz de administración centralizada que agrupe las funciones principales.<br>4. Solo los usuarios con rol ADMINISTRADOR deben tener acceso a estas funciones.<br>5. El sistema debe registrar las acciones administrativas en un historial o log de auditoría. |
| **Mockups**           |  |
| **Autor**             |  |

---

### HU05 – Subir materiales multimedia

| Campo                 | Detalle |
|-----------------------|---------|
| **Identificador**     | HU05 |
| **Nombre**            | Subir materiales multimedia |
| **Descripción**       | Como instructor, quiero subir archivos multimedia (videos, documentos, enlaces o imágenes) asociados a mis talleres, para que los estudiantes puedan acceder a los materiales de aprendizaje. |
| **Criterios de aceptación** | 1. El instructor debe estar autenticado en el sistema.<br>2. El sistema debe permitir subir archivos en formatos comunes (PDF, MP4, JPG, DOCX, etc.).<br>3. Cada material debe asociarse a un taller existente.<br>4. El sistema debe confirmar la subida exitosa del archivo.<br>5. Los estudiantes inscritos podrán visualizar el material en su panel de contenidos. |
| **Mockups**           |  |
| **Autor**             |  |

---

### HU06 – Visualizar lista de estudiantes inscritos

| Campo                 | Detalle |
|-----------------------|---------|
| **Identificador**     | HU06 |
| **Nombre**            | Visualizar lista de estudiantes inscritos |
| **Descripción**       | Como instructor, quiero ver la lista de estudiantes inscritos en mis talleres, para hacer seguimiento del grupo y registrar asistencia o calificaciones. |
| **Criterios de aceptación** | 1. El instructor debe poder acceder solo a los talleres que imparte.<br>2. El sistema debe mostrar una lista con los nombres, correos y estado de inscripción de cada estudiante.<br>3. El sistema debe actualizar automáticamente la lista cuando un nuevo estudiante se inscriba. |
| **Mockups**           |  |
| **Autor**             |  |

---

### HU07 – Descargar certificado digital

| Campo                 | Detalle |
|-----------------------|---------|
| **Identificador**     | HU07 |
| **Nombre**            | Descargar certificado digital |
| **Descripción**       | Como estudiante, quiero descargar un certificado digital al finalizar un taller o seminario, para tener constancia oficial de mi participación. |
| **Criterios de aceptación** | 1. El estudiante debe haber completado el taller o seminario.<br>2. El sistema debe generar un certificado PDF con los datos correspondientes.<br>3. El certificado debe incluir un identificador único o código QR para validación.<br>4. El estudiante debe poder descargar el certificado desde su perfil o panel de talleres completados.<br>5. El sistema debe guardar un registro de los certificados emitidos. |
| **Mockups**           |  |
| **Autor**             |  |

---

### HU08 – Gestión total del sistema

> *(Misma historia que HU04 según la plantilla mostrada; si HU08 tiene diferencias, puedes ajustarla sobre esta base.)*

| Campo                 | Detalle |
|-----------------------|---------|
| **Identificador**     | HU08 |
| **Nombre**            | Gestión total del sistema |
| **Descripción**       | Como administrador, necesito tener permisos completos sobre todas las entidades del sistema (usuarios, talleres, pagos, materiales y certificados) para poder gestionar, mantener y supervisar correctamente el funcionamiento de la plataforma. |
| **Criterios de aceptación** | 1. El sistema debe permitir al administrador iniciar sesión con credenciales institucionales válidas.<br>2. El administrador podrá crear, editar y eliminar usuarios, talleres, pagos, materiales y certificados.<br>3. El sistema debe mostrar una interfaz de administración centralizada que agrupe las funciones principales.<br>4. Solo los usuarios con rol ADMINISTRADOR deben tener acceso a estas funciones.<br>5. El sistema debe registrar las acciones administrativas en un historial o log de auditoría. |
| **Mockups**           |  |
| **Autor**             |  |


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
