# 📑 Matriz de Trazabilidad de Requisitos (RTM) – ManteniApp  

Esta matriz relaciona los **requisitos funcionales (RF)** y **no funcionales (RNF)** con las historias de usuario, los componentes de diseño y los casos de prueba.  
Permite garantizar que cada requisito sea validado en el sistema.  

---

## ✅ Requisitos Funcionales

| Requisito | Historia de Usuario (HU) | Componente de Diseño | Caso de Prueba (CP) |
|-----------|---------------------------|----------------------|----------------------|
| RF-01: Registrar motocicleta | HU-01: "Como usuario quiero registrar mi moto con datos básicos para gestionarla" | Pantalla de registro de motocicleta, BD tabla `motocicletas` | CP-01: Verificar que se puede guardar una moto con todos los campos obligatorios |
| RF-02: Editar/eliminar motocicleta | HU-02: "Como usuario quiero editar o eliminar mi moto para mantener datos actualizados" | Pantalla de detalle de moto, BD `motocicletas` | CP-02: Editar datos de una moto y validar cambios, CP-03: Eliminar moto y verificar que desaparece de la lista |
| RF-03: Listar motocicletas | HU-03: "Como usuario quiero ver todas mis motos registradas" | Pantalla de lista de motocicletas | CP-04: Verificar que se listan todas las motos del usuario |
| RF-04: Registrar mantenimiento | HU-04: "Como usuario quiero registrar mantenimientos de mi moto con fecha, km, costo" | Pantalla de registro de mantenimiento, BD `mantenimientos` | CP-05: Guardar un mantenimiento y validar en BD |
| RF-05: Consultar historial de mantenimientos | HU-05: "Como usuario quiero ver el historial de mantenimientos" | Pantalla de historial, BD `mantenimientos` | CP-06: Verificar que se muestra el historial ordenado cronológicamente |
| RF-06: Editar/eliminar mantenimiento | HU-06: "Como usuario quiero editar/eliminar un mantenimiento" | Pantalla de historial (acciones editar/eliminar) | CP-07: Editar mantenimiento y validar cambios, CP-08: Eliminar y verificar ausencia |
| RF-07: Generar alertas preventivas | HU-07: "Como usuario quiero recibir alertas según km o fecha" | Módulo de alertas, servicio de reglas | CP-09: Simular km/fecha vencida y validar alerta generada |
| RF-08: Notificaciones locales | HU-08: "Como usuario quiero recibir notificaciones en mi celular" | Servicio de notificaciones Android | CP-10: Validar recepción de notificación cuando se cumple condición |
| RF-09: Calcular gastos en mantenimientos | HU-09: "Como usuario quiero ver cuánto gasto en mantenimientos" | Panel de costos | CP-11: Registrar varios mantenimientos y validar total calculado |
| RF-10: Comparar gastos vs ahorros | HU-10: "Como usuario quiero comparar costos de preventivos vs correctivos" | Panel de costos y ahorros | CP-12: Verificar que se muestre comparación con ahorros estimados |
| RF-11: Mostrar estado de la moto | HU-11: "Como usuario quiero ver el estado general de mi moto" | Panel de estado | CP-13: Validar que el panel muestre últimos y próximos mantenimientos |
| RF-12: Recomendaciones mecánicas | HU-12: "Como usuario quiero recibir recomendaciones de un mecánico" | Panel de estado, motor de reglas | CP-14: Validar que se muestren recomendaciones definidas |
| RF-13: Registro/login de usuario | HU-13: "Como usuario quiero registrarme o iniciar sesión" | Pantalla de login, BD `usuarios` | CP-15: Crear usuario nuevo, CP-16: Iniciar sesión con credenciales válidas |
| RF-14: Almacenamiento separado | HU-14: "Como usuario quiero que mis datos estén separados" | Módulo de seguridad, BD `usuarios` | CP-17: Validar que un usuario no pueda acceder a datos de otro |

---

## ⚙ Requisitos No Funcionales

| Requisito | Historia de Usuario (HU) | Componente de Diseño | Caso de Prueba (CP) |
|-----------|---------------------------|----------------------|----------------------|
| RNF-01: Interfaz intuitiva | HU-01 a HU-14 (todas las pantallas) | UI/UX | CP-18: Pruebas de usabilidad con ≥ 90% éxito |
| RNF-02: Registro < 1 min | HU-04 | Pantalla de registro de mantenimiento | CP-19: Cronometrar registro completo ≤ 60s |
| RNF-03: Respuesta < 5s | HU-03, HU-05, HU-11 | Historial, panel, listas | CP-20: Medir tiempo de respuesta ≤ 2s |
| RNF-04: 100 registros soportados | HU-05, HU-09 | BD mantenimientos | CP-21: Insertar 1000 mantenimientos y validar rendimiento |
| RNF-05: Notificaciones cerradas | HU-08 | Servicio notificaciones Android | CP-23: Validar que se reciba notificación con app cerrada |
| RNF-06: Contraseñas cifradas | HU-13 | Módulo seguridad | CP-24: Revisar BD y comprobar que no hay contraseñas en texto plano |
| RNF-07: Datos aislados | HU-14 | BD usuarios | CP-25: Intentar acceder a datos de otro usuario y validar acceso denegado |
| RNF-08: Compatibilidad Android 10+ | Todas | App Android | CP-26: Pruebas en dispositivos Android 10-14 |
| RNF-09: Adaptable pantallas | Todas | UI responsive | CP-27: Validar interfaz en dispositivos pequeños y grandes |
| RNF-10: Código modular | N/A | Arquitectura del sistema | CP-28: Revisión de estructura modular en repositorio |
| RNF-11: Documentación técnica | N/A | Manual técnico | CP-29: Validar existencia y claridad de documentación |

---
