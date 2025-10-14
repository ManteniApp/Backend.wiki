# Registro y Gestión de Riesgos - ManteniApp

## 1. Registro de Riesgos

| N° | Causa | Riesgo | Impacto | Disparador |
|----|--------|---------|----------|-------------|
| 1 | Falta de comunicación entre el equipo | Retrasos en la entrega de módulos | Atraso general del cronograma | Reuniones canceladas o mal documentadas |
| 2 | Baja experiencia en Flutter | Errores en el desarrollo móvil | Incremento del tiempo de desarrollo | Bugs recurrentes en pruebas |
| 3 | Fallos en la conexión a la base de datos | Pérdida de información | Reprocesos y desconfianza en el sistema | Error de conexión o timeout en Firebase |
| 4 | Retraso en la validación de requerimientos | Cambios de alcance | Replanificación del proyecto | Solicitudes de cambio tardías |
| 5 | Desacuerdos en decisiones técnicas | Fragmentación del código | Falta de cohesión y mantenibilidad | Múltiples ramas de código conflictivas |
| 6 | Baja disponibilidad de los miembros | Retrasos en tareas asignadas | Afecta entregas del sprint | Inasistencias o retrasos frecuentes |
| 7 | Fallo del hardware o software | Pérdida de progreso | Afecta productividad | Error del IDE o sistema operativo |
| 8 | Dependencias externas no entregadas | Paralización del avance | Retrasos en la integración | API externa sin respuesta |
| 9 | Mal manejo de control de versiones | Pérdida de código | Reproceso y errores | Merge fallido o sobrescritura |
| 10 | Fallo de seguridad en Firebase | Vulneración de datos | Pérdida de confianza de los usuarios | Accesos no autorizados |
| 11 | Falta de pruebas automatizadas | Bugs en producción | Costos de mantenimiento altos | Errores detectados por usuarios |
| 12 | Inadecuado diseño UI/UX | Mala experiencia del usuario | Baja aceptación de la app | Quejas en pruebas de usuario |
| 13 | Falta de documentación | Dificultad en mantenimiento | Retrasos en futuras iteraciones | Ausencia de manual técnico |
| 14 | Cambios en políticas de Google o Firebase | Incompatibilidad | Afecta despliegue o autenticación | Error en dependencias al compilar |
| 15 | Escasez de recursos financieros | Interrupción del proyecto | Pérdida de continuidad | Presupuesto agotado |
| 16 | Baja motivación del equipo | Disminución de rendimiento | Retrasos y errores | Tareas sin entregar a tiempo |
| 17 | Fallo en comunicación con cliente | Expectativas no alineadas | Rechazo de entregables | Comentarios contradictorios |
| 18 | Falta de control de calidad | Entregables defectuosos | Reprocesos y mala imagen | Errores detectados tras la entrega |
| 19 | Retrasos en revisión de código | Tareas bloqueadas | Acumulación de trabajo | Pull requests sin aprobar |
| 20 | Fallo en pruebas de despliegue | Fallo en entrega final | Rechazo del entregable | Error en compilación o CI/CD |

---

## 2. Priorización Cualitativa

| N° | Probabilidad (A–E) | Impacto (1–5) | Nivel de Riesgo | Prioridad |
|----|----------------------|----------------|-----------------|------------|
| 1 | B | 4 | Alto | **Alta** |
| 2 | C | 5 | Muy alto | **Alta** |
| 3 | C | 4 | Alto | **Alta** |
| 4 | B | 3 | Medio | Moderada |
| 5 | C | 3 | Medio | Moderada |
| 6 | B | 4 | Alto | **Alta** |
| 7 | D | 2 | Bajo | Baja |
| 8 | C | 5 | Muy alto | **Alta** |
| 9 | B | 3 | Medio | Moderada |
| 10 | B | 5 | Muy alto | **Alta** |
| 11 | C | 4 | Alto | **Alta** |
| 12 | C | 3 | Medio | Moderada |
| 13 | B | 3 | Medio | Moderada |
| 14 | D | 4 | Medio | Moderada |
| 15 | E | 5 | Muy alto | **Alta** |
| 16 | C | 4 | Alto | **Alta** |
| 17 | B | 4 | Alto | **Alta** |
| 18 | C | 4 | Alto | **Alta** |
| 19 | D | 3 | Bajo | Baja |
| 20 | C | 5 | Muy alto | **Alta** |

---

## 3. EMV y PERT

### Ejemplo de riesgo con EMV (Costo)
**Riesgo:** Fallo de seguridad en Firebase  
- Probabilidad: 0.3 (30%)  
- Impacto estimado en costo: $1,500,000 COP  
- **EMV = 0.3 × 1,500,000 = $450,000 COP**

### Ejemplo de PERT para tarea crítica
**Tarea:** Integración de Firebase Authentication  
- Tiempo optimista (O): 2 días  
- Tiempo más probable (M): 5 días  
- Tiempo pesimista (P): 8 días  
- **Tiempo esperado (TE) = (O + 4M + P) / 6 = (2 + 20 + 8) / 6 = 5 días**  
- Desviación estándar: (P - O) / 6 = 1 día

---

## 4. Plan de Respuesta para Riesgos Altos

| Riesgo | Estrategia | Acción | Responsable | Estado |
|---------|-------------|---------|--------------|----------|
| Baja experiencia en Flutter | Mitigar | Asignar sesiones de capacitación y revisión de código guiada | Líder técnico | En curso |
| Fallo de seguridad en Firebase | Prevenir | Aplicar reglas de seguridad, usar autenticación y revisar permisos | Equipo de backend | Planificado |
| Escasez de recursos financieros | Evitar | Ajustar alcance y buscar apoyo institucional o patrocinio | Líder del proyecto | En curso |
| Fallo en conexión a la base de datos | Mitigar | Implementar reconexión automática y pruebas de estrés | Desarrollador backend | Planificado |
| Falta de control de calidad | Mitigar | Definir checklist de revisión y pruebas automatizadas | QA Tester | En ejecución |

---