# 🎭 Casos de Uso (UML)

El modelado de casos de uso define las fronteras del sistema y la interacción de los diferentes actores con las funcionalidades de DataPlay.

## 1. Actores del Sistema
* **Usuario No Registrado:** Persona que desea unirse a la plataforma.
* **Usuario Autenticado (Estudiante/Profesor):** Miembro con acceso a contenidos y analítica básica.
* **Administrador:** Superusuario con privilegios de gestión de datos y control de plataforma.

## 2. Descripción de Casos de Uso Principales
* **CU-01: Registrar Usuario:** El usuario ingresa datos, el sistema valida y persiste en Supabase.
* **CU-02: Iniciar Sesión:** El sistema verifica correo, contraseña y estado (Activo) en la nube.
* **CU-03: Gestionar Usuarios (Solo Admin):** El administrador modifica o elimina registros existentes en la base de datos.
* **CU-04: Consultar Analítica:** El sistema extrae datos de la nube y los proyecta mediante Chart.js.