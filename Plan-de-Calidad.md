# 📋 **Plan de Calidad – ManteniApp**

| **Nivel 1** | **Entregable** | **Descripción** | **Criterio de aceptación** | **Responsable** | **Prerrequisito** |
|--------------|----------------|------------------|-----------------------------|------------------|--------------------|
| **1.1 Planificación** | 1.1.1 Definir alcance del proyecto | Delimitación de objetivos, funciones y alcance del sistema. | Documento de alcance validado por el equipo. | Líder del proyecto | Reunión inicial con el cliente. |
|  | 1.1.2 Elaborar cronograma | Establecer tiempos, tareas y responsables. | Cronograma aprobado por el comité. | Líder del proyecto | Alcance definido. |
|  | 1.1.3 Asignación de roles y responsabilidades | Asignar funciones según perfiles del equipo. | Todos los miembros con rol asignado y documentado. | Scrum Master | Cronograma aprobado. |
| **1.2 Seguimiento y Control** | 1.2.1 Reuniones semanales | Monitorear avances y resolver bloqueos. | Registro semanal de actas. | Scrum Master | Planificación inicial completada. |
|  | 1.2.2 Control de calidad | Validar cumplimiento de criterios de aceptación. | 100% de entregables revisados antes de la entrega. | QA Team | Prototipo y módulos desarrollados. |
|  | 1.2.3 Gestión de cambios | Controlar solicitudes de modificación. | Registro de cambios aprobado. | Líder del proyecto | Sistema en desarrollo activo. |
| **1.3 Cierre del Proyecto** | 1.3.1 Informe final | Documento con resultados y métricas. | Informe aprobado por dirección. | Líder del proyecto | Entregables completados. |
|  | 1.3.2 Lecciones aprendidas | Revisión de aprendizajes del proyecto. | Documento compartido al equipo. | Scrum Master | Informe final completado. |
|  | 1.3.3 Cierre administrativo | Formalizar finalización del proyecto. | Acta de cierre firmada. | Coordinador de proyecto | Aprobación del cliente. |
| **2.1 Diseño de UI/UX** | 2.1.1 Investigación de usuarios | Entrevistas y encuestas para definir necesidades. | Resultados documentados y analizados. | Diseñador UX | Plan aprobado. |
|  | 2.1.2 Wireframes | Estructura visual de pantallas. | Wireframes validados con el equipo. | Diseñador UI/UX | Investigación completada. |
|  | 2.1.3 Prototipo interactivo | Diseño funcional en Figma. | Flujo completo sin errores. | Diseñador UI/UX | Wireframes validados. |
|  | 2.1.4 Paleta de colores y estilo | Definir guía visual de marca. | Guía aprobada por el equipo. | Diseñador UI | Prototipo base terminado. |
|  | 2.1.5 Diseño de pantallas | Login, Home, Panel, Detalles, etc. | 100% de pantallas aprobadas por QA. | Diseñador UI/UX | Guía visual definida. |
| **2.2 Creación de Interfaz** | 2.2.1 Pantallas principales | Implementación en Flutter. | Interfaz funcional y responsiva. | Frontend Dev | Prototipo final. |
|  | 2.2.2 Adaptación responsive | Compatibilidad con distintos tamaños. | 100% de pantallas visibles correctamente. | Frontend Dev | Pantallas desarrolladas. |
| **2.3 Gestión de Usuarios** | 2.3.1 Registro e inicio de sesión | Login y registro con Google. | Usuario creado en BD con ID de Google. Contraseña con hash. Sesión iniciada automáticamente. | Backend & Frontend Dev | Integración Firebase/Google API configurada. |
|  | 2.3.2 Almacenamiento por usuario | Datos separados en BD. | Cada usuario accede solo a su información. | Backend Dev | Sistema de autenticación funcional. |
|  | 2.3.3 Seguridad de contraseñas | Hashing y validaciones de seguridad. | Contraseñas cifradas y verificadas. | Backend Dev | Registro funcional. |
| **2.4 Gestión de Motocicletas** | 2.4.1 Registrar motocicleta | Formulario con datos básicos. | Motocicleta persistida en BD y visible en lista del usuario. | Backend & Frontend Dev | Usuario autenticado. |
|  | 2.4.2 Editar y eliminar motocicleta | CRUD completo. | Cambios reflejados correctamente en BD. | Backend & Frontend Dev | Registro de motocicletas. |
|  | 2.4.3 Listado de motocicletas | Mostrar todas las motos registradas. | Lista actualizada tras operaciones CRUD. | Frontend Dev | Motocicletas registradas. |
| **2.5 Gestión de Mantenimientos** | 2.5.1 Registrar mantenimiento | Formulario para nuevos mantenimientos. | Datos guardados correctamente en BD. | Backend & Frontend Dev | Motocicleta seleccionada. |
|  | 2.5.2 Consultar historial | Mostrar mantenimientos pasados. | Lista actualizada por usuario. | Frontend Dev | Datos en BD. |
|  | 2.5.3 Editar o eliminar mantenimientos | CRUD mantenimientos. | BD actualizada correctamente. | Backend Dev | Módulo activo. |
|  | 2.5.4 Componentes principales | Definición de piezas de moto. | Componentes listados y editables. | Backend Dev | Diseño validado. |
| **2.6 Panel de Estado e Historial** | 2.6.1 Estado de motocicleta | Mostrar nivel de uso y alertas. | Indicadores calculados correctamente. | Backend Dev | Mantenimientos registrados. |
|  | 2.6.2 Recomendaciones mecánicas | Sugerencias automáticas. | Recomendaciones precisas según estado. | Backend Dev | Datos de mantenimiento disponibles. |
| **2.7 Reporte de Costos y Ahorros** | 2.7.1 Calcular gastos | Sumar costos de mantenimientos. | Cálculo correcto según registros. | Backend Dev | Mantenimientos existentes. |
|  | 2.7.2 Comparar gastos vs ahorros | Mostrar comparativas gráficas. | Visualización precisa y clara. | Frontend Dev | Datos de gastos calculados. |
| **2.8 Alertas y Notificaciones** | 2.8.1 Configurar alertas | Establecer fechas y condiciones. | Alertas guardadas en BD. | Backend Dev | Mantenimiento asociado. |
|  | 2.8.2 Notificaciones locales | Mostrar alertas en el dispositivo. | Notificaciones activas en tiempo correcto. | Frontend Dev | Permisos del sistema concedidos. |
| **2.9 Pruebas** | 2.9.1 Pruebas funcionales | Validar requerimientos funcionales. | 95% de éxito mínimo. | QA Team | Desarrollo completado. |
|  | 2.9.2 Pruebas de rendimiento | Medir tiempos de carga y respuesta. | Respuesta < 2s. | QA Team | Entorno configurado. |
|  | 2.9.3 Pruebas de usabilidad | Test con usuarios reales. | Tasa de éxito > 85%. | QA Team | Versión beta desplegada. |
|  | 2.9.4 Pruebas de seguridad | Test de autenticación y cifrado. | Sin vulnerabilidades críticas. | QA & Backend Dev | Datos sensibles activos. |
|  | 2.9.5 Pruebas de compatibilidad | Multidispositivo y navegador. | 100% compatible. | QA Team | Interfaz completa. |
| **2.10 Documentación** | 2.10.1 Documentación técnica | Manual de instalación y mantenimiento. | Documento entregado al cliente. | Líder técnico | Proyecto completado. |
|  | 2.10.2 Manual de usuario | Guía de uso funcional. | Manual entregado y validado por usuarios. | QA Team | Pruebas completadas. |
| **3.1 Preparación del entorno** | 3.1.1 Configurar servidor | Preparar backend y hosting. | Servidor activo y accesible. | Backend Dev | Código estable. |
|  | 3.1.2 Configurar BD | Crear y enlazar BD. | Conexión establecida correctamente. | Backend Dev | Servidor configurado. |
| **3.2 Instalación y despliegue** | 3.2.1 Prueba piloto | Test con usuarios finales. | Retroalimentación recopilada. | QA Team | App desplegada. |
| **3.3 Mantenimiento y soporte** | 3.3.1 Corrección de errores | Resolver bugs post-lanzamiento. | Tasa de error < 5%. | Backend Dev | Reportes de error recibidos. |
|  | 3.3.2 Monitoreo de rendimiento | Seguimiento continuo. | Métricas de rendimiento publicadas. | Líder técnico | App en producción. |
| **4. Validación Mecánica** | 4.1 Revisión de recomendaciones | Validación por mecánico experto. | Recomendaciones verificadas. | Experto mecánico | Datos de usuario disponibles. |
|  | 4.2 Ajustes técnicos | Corrección de sugerencias. | App actualizada correctamente. | Backend Dev | Revisión validada. |
