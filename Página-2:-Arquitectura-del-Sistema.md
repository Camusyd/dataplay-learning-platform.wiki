# 🏗️ Arquitectura de la Solución

La arquitectura de **DataPlay** se fundamenta en el modelo **Client-Server**, utilizando un enfoque moderno de **BaaS (Backend as a Service)** mediante la plataforma Supabase.



## 🛠️ Stack Tecnológico
1. **Capa de Presentación (Frontend):** - Desarrollada con HTML5 y CSS3 bajo un diseño responsivo y estética "Neo-Cyber".
   - Uso de la librería **Chart.js** para la representación gráfica de datos estadísticos.
2. **Capa de Lógica (Middleware):** - JavaScript (ES6+) asíncrono. Se implementó el uso de `async/await` para gestionar la comunicación con servicios externos sin bloquear el hilo principal de la aplicación.
3. **Capa de Datos (Backend):**
   - **Supabase Cloud:** Base de datos relacional (PostgreSQL).
   - **Protocolo:** Comunicación vía API RESTful utilizando una clave de acceso pública (Anon Key).

## 🔐 Seguridad y Persistencia
A diferencia de las versiones iniciales basadas en almacenamiento local (`LocalStorage`), la arquitectura actual asegura que:
* **Persistencia Global:** Los datos no dependen del navegador del usuario; residen en un servidor seguro de Supabase.
* **Seguridad RLS:** Se han implementado políticas de **Row Level Security (RLS)** que dictan los permisos de lectura y escritura sobre la tabla `usuarios`.
* **Escalabilidad:** El sistema está preparado para manejar múltiples concurrencias de usuarios simultáneos.

## 📊 Modelo de Datos
El sistema opera sobre una tabla principal denominada `usuarios`, estructurada para soportar el control de acceso basado en roles (RBAC - Role-Based Access Control).