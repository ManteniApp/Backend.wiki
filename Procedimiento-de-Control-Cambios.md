# 📑 Procedimiento de Control de Cambios – ManteniApp  

## Introducción  
El presente procedimiento define cómo se gestionarán los cambios en los requisitos, diseño, desarrollo y pruebas del proyecto *ManteniApp*.  
El objetivo es garantizar que cualquier modificación sea **registrada, evaluada, aprobada y comunicada** de manera formal, minimizando impactos en alcance, tiempo, costo y calidad.  

---

## Formato de Solicitud de Cambio (Change Request – CR)  

**ID de Cambio (CR-##):**  
**Fecha de Solicitud:**  
**Solicitante:** (Scrum Master, Patrocinador, Gerente del Proyecto, etc.)  
**Descripción del Cambio:** (Qué se solicita cambiar)  
**Justificación:** (Por qué es necesario el cambio)  
**Impacto Estimado:** (Tiempo, costo, calidad, alcance)  
**Requisitos Afectados:** (Referencia a RF/RNF, historia de usuario, módulo)  
**Prioridad:** (Alta, Media, Baja)  
**Decisión:** (Aprobado, Rechazado, En revisión)  
**Responsable de Implementación:**  
**Fecha de Resolución:**  

---

## Proceso de Revisión y Decisión  

1. **Registro del cambio:**  
   - El solicitante llena el formato de solicitud de cambio (CR) y lo envía al **Scrum Master** o **Gerente del Proyecto**.  
   
2. **Evaluación de impacto:**  
   - El **Gerente del Proyecto** junto con el **Líder Técnico** analizan el impacto en alcance, costo, cronograma y calidad.  
   - Se consulta al **Patrocinador** cuando el impacto afecta presupuesto o entregables clave.  

3. **Decisión:**  
   - **Cambios menores:** Pueden ser aprobados por el Gerente del Proyecto.  
   - **Cambios mayores:** Requieren aprobación del **Patrocinador**.  
   - Si el cambio no es viable, se documenta como **rechazado**.  

4. **Comunicación:**  
   - La decisión se comunica al equipo de desarrollo y QA en la siguiente reunión de seguimiento.  
   - El estado del cambio se actualiza en el **Registro de Cambios (Change Log)**.  

---

## Actualización de Artefactos  

Una vez aprobado un cambio:  
- **Requisitos:** Se actualiza el documento `Requisitos.md` y la **Matriz de Trazabilidad (RTM.md)**.  
- **Historias de Usuario:** Se actualiza el **Product Backlog** en Jira.  
- **Diseño:** Se modifican diagramas, mockups o arquitectura impactada.  
- **Pruebas:** Se actualizan los casos de prueba afectados en la RTM y en los documentos de QA.  
- **Cronograma:** Se ajustan los hitos o entregables en el plan de prooyecto.  

Cada artefacto actualizado debe llevar:  
- Versión  
- Fecha de actualización  
- Responsable  

---

## Roles y Responsabilidades  

- **Solicitante:** Plantea el cambio y justifica su necesidad.  
- **Scrum Master:** Registra la solicitud y facilita la discusión en el equipo.  
- **Gerente del Proyecto:** Evalúa impacto, prioriza y aprueba cambios menores.  
- **Patrocinador:** Aprueba cambios mayores que afecten presupuesto, alcance o tiempo.  
- **Equipo Técnico:** Implementa los cambios aprobados.  
- **Equipo de QA:** Verifica que el cambio se haya implementado correctamente.  

---

## Registro de Cambios (Change Log)  

Se mantendrá un documento `Change_Log.md` con todas las solicitudes, incluyendo:  
- ID del cambio  
- Estado (Aprobado / Rechazado / En Revisión)  
- Fecha de resolución  
- Artefactos actualizados  


