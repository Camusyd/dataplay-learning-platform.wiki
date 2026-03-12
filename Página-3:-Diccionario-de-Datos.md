# 📖 Diccionario de Datos

El motor de persistencia de **DataPlay** reside en una base de datos relacional PostgreSQL alojada en Supabase. A continuación se detalla la estructura técnica de la tabla principal.

## Tabla: `usuarios`
Esta tabla gestiona la identidad, el acceso y los privilegios de todos los miembros de la plataforma.

| Nombre del Campo | Tipo de Dato | Descripción | Atributos |
| :--- | :--- | :--- | :--- |
| `id` | `int8` | Identificador único autoincremental de cada registro. | Primary Key |
| `nombre` | `text` | Nombre completo del usuario para visualización en perfiles. | Not Null |
| `email` | `text` | Correo electrónico institucional (se usa para el login). | Unique, Not Null |
| `password` | `text` | Clave de seguridad en texto plano (en este prototipo). | Not Null |
| `rol` | `text` | Define los permisos: `admin`, `profesor`, `estudiante`, `analista`. | Not Null |
| `estado` | `text` | Estado de la cuenta: `Activo` o `Inactivo`. | Default: 'Activo' |



[Image of entity relationship diagram for a user management system]


## 📝 Notas Técnicas
* **Restricciones (Constraints):** El campo `email` está configurado como **Unique** para evitar duplicidad de cuentas en la nube.
* **Seguridad:** El campo `estado` es validado durante el proceso de login; si el valor es `Inactivo`, el acceso es revocado automáticamente desde la capa de lógica asíncrona.