# 📘 Manual de Usuario

Esta sección describe los flujos operativos para interactuar con la plataforma **DataPlay**.

## 1. Registro de Nuevas Cuentas
1. Ingrese a la sección **Acceso** desde la barra de navegación.
2. Haga clic en el enlace *"Regístrate"* para cambiar al formulario de creación.
3. Complete los datos: Nombre, Correo, Contraseña y seleccione su Rol Académico.
4. Tras la confirmación, sus datos se sincronizarán inmediatamente con la base de datos en la nube.

## 2. Autenticación (Login)
1. Use las credenciales registradas (Correo y Clave).
2. El sistema validará su rol y lo redirigirá automáticamente a su panel correspondiente:
   * **Admin:** Dashboard de gestión y analítica de usuarios.
   * **Profesor/Estudiante:** Módulos de contenido y visualización (en desarrollo).

## 3. Gestión Administrativa (Solo Rol Admin)
Desde el panel de administración, el usuario con privilegios puede:
* **Visualizar Analítica:** Consultar el gráfico dinámico de distribución de roles.
* **Suspender Cuentas:** Cambiar el estado de un usuario a `Inactivo` para restringir su acceso.
* **Editar Perfiles:** Modificar nombres directamente con persistencia en Supabase.
* **Eliminar Registros:** Borrar usuarios de forma permanente de la nube.



[Image of a web dashboard user interface]


---
*Nota: Para pruebas de administración, use el usuario semilla `admin@dataplay.com` con la clave `admin123`.*