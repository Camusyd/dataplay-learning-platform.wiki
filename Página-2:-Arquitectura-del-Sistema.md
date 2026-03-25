# 🏗️ Arquitectura de la Solución (v1.1.0)

La arquitectura de **DataPlay** ha evolucionado hacia un modelo **Híbrido de Persistencia**, optimizando la velocidad de respuesta en el cliente y la integridad de datos en la nube mediante un enfoque **BaaS (Backend as a Service)** con Supabase.

## 🛠️ Stack Tecnológico Evolucionado

### 1. Capa de Presentación (Frontend)
* **Interfaz Data-Driven:** El contenido (módulos, lecciones y quices) se renderiza dinámicamente mediante el procesamiento de estructuras **JSON**, permitiendo escalabilidad modular sin modificar el código base.
* **Diseño Neo-Cyber:** Implementación de CSS3 avanzado con variables personalizadas para mantener una estética consistente de alto contraste y temática de análisis deportivo.
* **Visualización:** Uso de **Chart.js** para la representación de analítica deportiva (NBA/NHL) en tiempo real.

### 2. Capa de Lógica y Estado (Middleware)
* **JavaScript ES6+ Asíncrono:** Gestión de flujos mediante `async/await` para procesos no bloqueantes en la carga de datos.
* **Gestor de Estado Local:** Uso de `localStorage` como capa de caché para persistencia de sesión y una **Llave Maestra de Entregas** (`dataplay_entregas`) que garantiza latencia cero en la experiencia del usuario (UX).

### 3. Capa de Datos (Backend Cloud)
* **Supabase Cloud:** Motor relacional **PostgreSQL** de alta disponibilidad para la gestión centralizada de usuarios y evaluaciones.
* **PostgREST API:** Comunicación mediante una API RESTful autogenerada que traduce peticiones JS en consultas SQL eficientes.
* **Protocolo:** HTTPS seguro con autenticación mediante **Anon Key**.

## 🔐 Persistencia de Doble Capa e Integridad
A diferencia de prototipos iniciales, la arquitectura actual implementa un flujo de datos bidireccional que asegura la integridad académica:

* **Sincronización Local-Cloud:** Las entregas de **Laboratorios (.ipynb)** y Quices se consolidan en una estructura unificada, asegurando que el progreso visual (checks de completado) sea persistente entre diferentes dispositivos.
* **Seguridad RLS (Row Level Security):** Políticas de seguridad a nivel de fila en Supabase que garantizan que un estudiante solo interactúe con sus propios datos, mientras que el docente mantiene visibilidad global para la evaluación.
* **Validación de Archivos:** Middleware en JS que verifica la metadata de los notebooks antes de la notificación de entrega al profesor.

## 📊 Modelo de Datos Relacional
El sistema opera sobre un ecosistema de tablas optimizado para:
* **RBAC (Role-Based Access Control):** Diferenciación lógica de permisos entre Estudiante y Profesor.
* **Bandeja Maestra de Evaluación:** Estructura que rastrea `ID_Estudiante`, `ID_Lección`, `Timestamps` y estados de aprobación manual, permitiendo la gestión centralizada de entregas técnicas.