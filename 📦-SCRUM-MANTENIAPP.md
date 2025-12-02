# 🟢 SPRINT 1 — MVP Inicial (APP Moto)

## 🎯 Sprint Goal
Crear el MVP funcional de la aplicación y backend base, incluyendo:
- Listado de motocicletas
- Visualización de partes de la moto
- Gestión de usuario (registro, login, perfil)
- Arquitectura base front/back
- Pages principales responsive y layout

---

## 📈 BurnUp Chart
> <img width="1722" height="625" alt="image" src="https://github.com/user-attachments/assets/db384bab-e277-4de8-966c-3485de824528" />

**Interpretación esperada**
Durante el Sprint 1 el incremento del valor fue constante debido a:
- Implementación de arquitectura backend.
- Interfaz inicial y componentes reutilizables.
- Gestión de usuarios y motos.

Se observan pausas cuando aparecen problemas técnicos (Google Console y validaciones de datos) además de otro detalle del cual se hablará a continuación.

---

## 📉 BurnDown Chart
> <img width="1722" height="625" alt="image" src="https://github.com/user-attachments/assets/9ad6ffc3-dde0-41f0-a921-56fc14cbb517" />

**Interpretación esperada**
El progreso fue alto, pero **NO lineal ni limpio**, porque:
- Historias completadas sin conexión final front ↔ back.
- Tareas redundantes / incorrectamente definidas.
- Eliminación de tareas a mitad del sprint (contraseña Google, etc.).

---

## 🔥 RETROSPECTIVA (DAKI)

### ❌ Drop (dejar de hacer)
- Crear tareas redundantes o sin coherencia con la historia padre.  
  > Ej: login Google + recuperación de contraseña en la misma historia.
- Cerrar historias sin integración final entre front y back.

### 🎯 Add (agregar)
- **Historia técnica dedicada a integración** front-back.  
  Esta historia no representa features, representa *comunicación/cableado*.
- Pipeline CI y análisis estático (SonarQube):  
  > para validar buenas prácticas y calidad de código.

### 🔁 Keep (mantener)
- Control de versiones organizado con ramas por feature (GitHub).  
- Arquitectura limpia en front y backend (Clean Architecture).
- Diseño de interfaces siguiendo Figma.

### 📈 Improve (mejorar)
- Estimación realista de historias y subtareas.  
- Comunicación activa para evitar bloqueos y trabajo duplicado.
- Revisión colectiva de tareas antes de crearlas.

---

---

# 🟡 SPRINT 2 — Microservicio + Integraciones Base

## 🎯 Sprint Goal
Establecer el microservicio de alertas y preparar su integración con los demás módulos.

---

## 📈 BurnUp Chart
> <img width="1722" height="625" alt="image" src="https://github.com/user-attachments/assets/ce2c0c50-76e5-4b93-8881-08066d16e705" />

**Interpretación esperada**
El valor se incrementa **solo en capas técnicas**, no visuales.  
La ganancia real comienza cuando se definen:
- **Esquema claro de datos hacia alert service.**
- Repartición de responsabilidades entre microservicio y servicios dependientes.

---

## 📉 BurnDown Chart
> <img width="1722" height="625" alt="image" src="https://github.com/user-attachments/assets/51977862-4e0c-4c38-a87a-00394aede9a0" />

**Interpretación esperada**
BurnDown irregular porque:
- Gran parte del trabajo dependía del microservicio.
- Decisiones de diseño se tomaron tarde.
- Avance real ocurrió al final del sprint (post-reunión técnica).

---

## 🔥 RETROSPECTIVA (DAKI)

### ❌ Drop (dejar de hacer)
- Pretender que **una sola persona** cargue todo el microservicio crítico.  
  > Se mencionó directamente que es demasiado complejo.
- Integraciones implícitas “asumidas”.  
  > Deben definirse y documentarse.

### 🎯 Add (agregar)
- Reunión técnica inicial para cada sprint:  
  **definir esquema de comunicación entre microservicios y consumidores**.
- Documentación clara de endpoints y payload:
  - Qué recibe el microservicio.
  - Qué responde.
  - Qué campos son obligatorios.
- División modular del microservicio:
  - Conexión
  - Validación de datos
  - Mensajería o cola
  - Persistencia

### 🔁 Keep (mantener)
- Organización por responsables de módulo.  
- Discusión abierta antes de repartir tareas.
- Estrategia de “mostrar cómo se conecta” en vez de sólo entregarle el problema a backend.

### 📈 Improve (mejorar)
- Toma temprana de decisiones de arquitectura.
- Establecer **esquema de integración antes de empezar el sprint**:
  > “Ustedes envían los datos hacia nosotros — no nosotros hacia ustedes”.
- Dejar definido el flujo técnico antes de estimar.

---

---

# 🔵 SPRINT 3 — Integración profunda y estabilización

## 🎯 Sprint Goal
Conectar front ↔ back de forma funcional y demostrar avance real del sistema en operación.

---

## 📈 BurnUp Chart
> <img width="1722" height="625" alt="image" src="https://github.com/user-attachments/assets/d0e2b2c1-4f05-4703-a744-c297965dd4c0" />

**Interpretación esperada**
El valor se acelera al final del sprint:
- Se completan múltiples pantallas e interfaces.
- Integraciones de usuario, motos, validaciones y perfil.
- Backend con arquitectura sólida y DB funcional.

---

## 📉 BurnDown Chart
> <img width="1722" height="625" alt="image" src="https://github.com/user-attachments/assets/531583c5-215a-40bd-a136-2cca054aad82" />

**Interpretación esperada**
BurnDown no lineal:
- Muchas tareas cerradas en bloque al final.
- Eliminación/redefinición de tareas que no eran coherentes.
- Falta de pruebas cruzadas (“otra persona verifica”).

---

## 🔥 RETROSPECTIVA (DAKI) — INFERENCIA BASADA EN LA REUNIÓN

### ❌ Drop (dejar de hacer)
- Cerrar historias sin pruebas de otra persona.  
  > “Siempre manejar el estado *En revisión*”.
- Crear tareas con criterios ambiguos o imposibles.
- Subestimar los tiempos de conexión front ↔ back.

### 🎯 Add (agregar)
- Evidencias mínimas por tarea (pantallazos Postman, UI, DB).  
- Pipeline + SonarQube como práctica obligatoria.
- Historia explícita para validaciones de conexión en cada pantalla crítica.
- Check técnico previo: *¿esta tarea tiene endpoint, payload y responsable?*

### 🔁 Keep (mantener)
- Base sólida de entidades (usuarios, motos, auditoría).
- Arquitectura limpia y modular del backend.
- Diseño fiel a Figma y responsive.
- Componentes reutilizables front (formularios + layout).

### 📈 Improve (mejorar)
- Priorización: **lo crítico primero** (login, registros, integraciones).
- Comunicación constante durante tareas dependientes.
- Refinar Story Points y criterios de éxito.
- Corregir tareas mal planteadas ANTES de agregarlas al sprint.

---

# 🟣 SPRINT 4 — Preparado (Pendiente de inicio)
> *Este sprint aún no ha iniciado. Sin datos operativos.*

