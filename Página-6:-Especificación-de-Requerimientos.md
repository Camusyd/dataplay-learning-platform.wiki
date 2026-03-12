# 📋 Matriz de Requerimientos (IEEE 830)

Se definen los requerimientos mínimos para el funcionamiento de DataPlay, clasificados según su naturaleza funcional y no funcional.

## 1. Requerimientos Funcionales (RF)
| ID | Nombre | Descripción |
| :--- | :--- | :--- |
| **RF-01** | Registro de Usuarios | El sistema debe permitir el autoregistro mediante formulario con validación de campos obligatorios. |
| **RF-02** | Control de Acceso | El sistema debe validar credenciales contra la base de datos en la nube y redirigir según el rol asignado. |
| **RF-03** | Gestión Administrativa | El administrador debe poder actualizar el estado (Activo/Inactivo) de cualquier usuario de forma asíncrona. |
| **RF-04** | Visualización de Analítica | El sistema debe generar reportes estadísticos visuales basados en la distribución de roles actuales. |

## 2. Requerimientos No Funcionales (RNF)
* **RNF-01 (Persistencia):** Los datos deben almacenarse en un motor de base de datos relacional PostgreSQL externo.
* **RNF-02 (Disponibilidad):** La plataforma debe estar disponible 24/7 mediante despliegue en GitHub Pages.
* **RNF-03 (Seguridad):** El acceso a la tabla de usuarios debe estar restringido por políticas RLS (Row Level Security).
* **RNF-04 (Usabilidad):** La interfaz debe ser responsiva y adaptarse a dispositivos móviles.