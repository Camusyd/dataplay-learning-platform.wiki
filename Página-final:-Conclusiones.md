# 🏁 Conclusiones y Recomendaciones

## Conclusiones
1. **Arquitectura Serverless:** La integración con Supabase demostró ser una solución eficiente para proyectos académicos, eliminando la necesidad de gestionar un servidor backend físico.
2. **Interactividad:** El uso de JavaScript asíncrono mejoró significativamente la experiencia de usuario (UX) al evitar recargas innecesarias de la página.
3. **Persistencia Real:** Se logró la transición exitosa de una base de datos local a una centralizada en la nube, permitiendo la escalabilidad global del proyecto.

## Recomendaciones
* Se recomienda para versiones futuras implementar **autenticación por tokens JWT** para una seguridad de nivel industrial.
* Integrar un módulo de **almacenamiento de archivos (Storage)** para gestionar perfiles de usuario con fotografía.
* Realizar pruebas de estrés para determinar el límite de conexiones concurrentes en la capa gratuita de la nube.