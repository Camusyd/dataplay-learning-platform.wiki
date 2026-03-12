# 🛡️ Análisis y Mitigación de Riesgos

Se identificaron riesgos técnicos y operativos para el ciclo de vida del software.

| Riesgo | Impacto | Mitigación |
| :--- | :--- | :--- |
| **Inyección SQL** | Alto | Uso de la API de Supabase que parametrizará las consultas automáticamente. |
| **Pérdida de Sesión** | Medio | Almacenamiento seguro del estado de sesión en `LocalStorage`. |
| **Interrupción de Red** | Medio | Implementación de bloques `try-catch` con mensajes de error amigables al usuario. |
| **Acceso no Autorizado** | Alto | Implementación de Row Level Security (RLS) en la base de datos. |