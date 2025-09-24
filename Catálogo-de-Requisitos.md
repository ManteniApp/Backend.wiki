# 📑 Requisitos del Proyecto ManteniApp

## ✅ Requisitos Funcionales (RF)

### Gestión de motocicletas

**ID:** RF-01  
**Nombre:** Registrar motocicleta  
**Descripción:** El sistema permitirá registrar una nueva motocicleta con datos básicos (marca, modelo, cilindraje, año, kilometraje inicial).  
**Origen:** Usuario final  
**Prioridad:** MUST  
**Dependencias:** Ninguna  
**Criterios de aceptación:**  
- Dado que el usuario ingresa a la sección "Registrar motocicleta",  
  cuando introduce los datos solicitados y confirma,  
  entonces la motocicleta queda registrada en su cuenta.  

---

**ID:** RF-02  
**Nombre:** Editar o eliminar motocicleta  
**Descripción:** El sistema permitirá editar y eliminar registros de motocicletas existentes.  
**Origen:** Usuario final  
**Prioridad:** MUST  
**Dependencias:** RF-01  
**Criterios de aceptación:**  
- Dado que existe una motocicleta registrada,  
  cuando el usuario edita o elimina la información,  
  entonces los cambios se reflejan correctamente en la aplicación.  

---

**ID:** RF-03  
**Nombre:** Listar motocicletas  
**Descripción:** El sistema mostrará todas las motocicletas registradas por el usuario.  
**Origen:** Usuario final  
**Prioridad:** MUST  
**Dependencias:** RF-01  
**Criterios de aceptación:**  
- Dado que el usuario accede a la sección "Mis motos",  
  cuando consulta,  
  entonces el sistema lista todas sus motocicletas registradas.  

---

### Gestión de mantenimientos

**ID:** RF-04  
**Nombre:** Registrar mantenimiento  
**Descripción:** El usuario podrá registrar un mantenimiento con fecha, kilometraje, costo y descripción.  
**Origen:** Usuario final  
**Prioridad:** MUST  
**Dependencias:** RF-01  
**Criterios de aceptación:**  
- Dado que una motocicleta está registrada,  
  cuando se ingresan los datos de un mantenimiento y se confirman,  
  entonces este queda guardado en el historial.  

---

**ID:** RF-05  
**Nombre:** Consultar historial de mantenimientos  
**Descripción:** El sistema mostrará el historial de mantenimientos de cada motocicleta.  
**Origen:** Usuario final  
**Prioridad:** SHOULD  
**Dependencias:** RF-04  
**Criterios de aceptación:**  
- Dado que existen mantenimientos registrados,  
  cuando el usuario consulta el historial,  
  entonces la lista de mantenimientos aparece ordenada cronológicamente.  

---

**ID:** RF-06  
**Nombre:** Editar o eliminar mantenimiento  
**Descripción:** El sistema permitirá editar o eliminar un mantenimiento previamente registrado.  
**Origen:** Usuario final  
**Prioridad:** MUST 
**Dependencias:** RF-04  
**Criterios de aceptación:**  
- Dado que un mantenimiento está guardado,  
  cuando el usuario lo edita o elimina,  
  entonces la información se actualiza o se borra del historial.  

---

### Alertas preventivas

**ID:** RF-07  
**Nombre:** Generar alertas preventivas  
**Descripción:** El sistema generará alertas automáticas basadas en kilometraje y/o fechas de mantenimiento.  
**Origen:** Usuario final, Experto mecánico  
**Prioridad:** MUST  
**Dependencias:** RF-04  
**Criterios de aceptación:**  
- Dado que un usuario tiene una motocicleta registrada,  
  cuando se cumpla un límite de kilometraje o fecha,  
  entonces la aplicación genera una alerta preventiva.  

---

**ID:** RF-08  
**Nombre:** Notificar mantenimientos  
**Descripción:** La app enviará recordatorios al usuario mediante notificaciones locales.  
**Origen:** Usuario final  
**Prioridad:** MUST  
**Dependencias:** RF-07  
**Criterios de aceptación:**  
- Dado que el sistema genera una alerta,  
  cuando se cumpla la condición,  
  entonces se muestra una notificación en el dispositivo del usuario.  

---

### Control de costos y ahorros

**ID:** RF-09  
**Nombre:** Calcular gastos en mantenimientos  
**Descripción:** El sistema calculará y mostrará el gasto acumulado en mantenimientos realizados.  
**Origen:** Usuario final  
**Prioridad:** SHOULD  
**Dependencias:** RF-04  
**Criterios de aceptación:**  
- Dado que existen mantenimientos con costo,  
  cuando el usuario consulte gastos,  
  entonces la app muestra el total acumulado.  

---

**ID:** RF-10  
**Nombre:** Comparar gastos vs. ahorros  
**Descripción:** El sistema comparará los costos de mantenimientos preventivos con los costos estimados de reparaciones correctivas para mostrar ahorros potenciales.  
**Origen:** Patrocinador, Experto mecánico  
**Prioridad:** COULD  
**Dependencias:** RF-09  
**Criterios de aceptación:**  
- Dado que el usuario ha registrado mantenimientos,  
  cuando consulte el panel de ahorro,  
  entonces se muestra la comparación con reparaciones estimadas.  

---

### Panel de estado

**ID:** RF-11  
**Nombre:** Mostrar estado de la motocicleta  
**Descripción:** El sistema mostrará un resumen del estado de la motocicleta (último mantenimiento, próximos mantenimientos y proyección de vida útil de componentes).  
**Origen:** Usuario final  
**Prioridad:** MUST  
**Dependencias:** RF-04, RF-07  
**Criterios de aceptación:**  
- Dado que existen mantenimientos registrados,  
  cuando el usuario consulta el panel,  
  entonces se visualiza el estado general de su moto.  

---

**ID:** RF-12  
**Nombre:** Recomendaciones mecánicas  
**Descripción:** El sistema incluirá validaciones y recomendaciones básicas proporcionadas por un experto mecánico.  
**Origen:** Experto mecánico  
**Prioridad:** SHOULD  
**Dependencias:** RF-11  
**Criterios de aceptación:**  
- Dado que el sistema tiene reglas definidas,  
  cuando el usuario consulte recomendaciones,  
  entonces estas se muestran en el panel.  

---

### Gestión de usuario

**ID:** RF-13  
**Nombre:** Registro e inicio de sesión  
**Descripción:** El sistema permitirá al usuario registrarse o iniciar sesión (email + contraseña o almacenamiento local).  
**Origen:** Usuario final  
**Prioridad:** MUST  
**Dependencias:** Ninguna  
**Criterios de aceptación:**  
- Dado que el usuario abre la app,  
  cuando se registre o inicie sesión,  
  entonces puede acceder a sus datos personales.  

---

**ID:** RF-14  
**Nombre:** Almacenamiento separado por usuario  
**Descripción:** La aplicación guardará la información de manera separada para cada usuario.  
**Origen:** Usuario final  
**Prioridad:** MUST  
**Dependencias:** RF-13  
**Criterios de aceptación:**  
- Dado que existen múltiples usuarios en la app,  
  cuando cada uno inicie sesión,  
  entonces solo puede acceder a su propia información.  

---

## ⚙ Requisitos No Funcionales (RNF)

### Usabilidad

**ID:** RNF-01  
**Categoría:** Usabilidad  
**Enunciado:** La interfaz debe ser intuitiva y fácil de navegar.  
**Métrica/Umbral:** 90% de usuarios puede completar una tarea sin ayuda.  
**Verificación:** Pruebas de usabilidad.  
**Prioridad:** MUST  

---

**ID:** RNF-02  
**Categoría:** Rendimiento  
**Enunciado:** Almacenar un registro de mantenimiento no debe tardar más de 10 seg.  
**Métrica/Umbral:** ≤ 60 segundos.  
**Verificación:** Pruebas cronometradas de tareas.  
**Prioridad:** MUST  

---

### Rendimiento

**ID:** RNF-03  
**Categoría:** Rendimiento  
**Enunciado:** La app debe responder en menos de 5 segundos en operaciones comunes.  
**Métrica/Umbral:** ≤ 2s por operación.  
**Verificación:** Pruebas de rendimiento.  
**Prioridad:** MUST  

---

**ID:** RNF-04  
**Categoría:** Rendimiento  
**Enunciado:** El sistema debe soportar al menos 300 mantenimientos por usuario.  
**Métrica/Umbral:** Base de datos con 300 registros sin degradación perceptible.  
**Verificación:** Pruebas de carga.  
**Prioridad:** SHOULD  

---

### Fiabilidad y disponibilidad

---

**ID:** RNF-05  
**Categoría:** Disponibilidad  
**Enunciado:** El sistema debe generar notificaciones incluso si la app está cerrada.  
**Métrica/Umbral:** 95% de notificaciones entregadas.  
**Verificación:** Pruebas de notificación push/local.  
**Prioridad:** MUST  

---

### Seguridad

**ID:** RNF-06  
**Categoría:** Seguridad  
**Enunciado:** Las contraseñas deben almacenarse cifradas.  
**Métrica/Umbral:** Hash seguro (ej: bcrypt).  
**Verificación:** Revisión de código.  
**Prioridad:** MUST  

---

**ID:** RNF-07 
**Categoría:** Seguridad  
**Enunciado:** El acceso a datos debe estar aislado por usuario.  
**Métrica/Umbral:** 0 accesos no autorizados en pruebas.  
**Verificación:** Pruebas de seguridad.  
**Prioridad:** MUST  

---

### Compatibilidad

**ID:** RNF-08  
**Categoría:** Compatibilidad  
**Enunciado:** La app debe ser compatible con Android 10 o superior.  
**Métrica/Umbral:** Pruebas en dispositivos Android 10–14.  
**Verificación:** Pruebas de compatibilidad.  
**Prioridad:** MUST  

---

**ID:** RNF-9  
**Categoría:** Compatibilidad  
**Enunciado:** La interfaz debe adaptarse a distintos tamaños de pantalla.  
**Métrica/Umbral:** Usable en pantallas de 5'' a 7''.  
**Verificación:** Pruebas en múltiples resoluciones.  
**Prioridad:** MUST  

---

### Mantenibilidad y escalabilidad

**ID:** RNF-10  
**Categoría:** Mantenibilidad  
**Enunciado:** El código debe estar modularizado para permitir ampliaciones futuras.  
**Métrica/Umbral:** Separación en módulos/componentes.  
**Verificación:** Revisión de arquitectura de código.  
**Prioridad:** SHOULD  

---

**ID:** RNF-11  
**Categoría:** Mantenibilidad  
**Enunciado:** Debe existir documentación técnica básica.  
**Métrica/Umbral:** Manual del desarrollador disponible.  
**Verificación:** Revisión documental.  
**Prioridad:** SHOULD 

---

**ID:** RNF-12  
**Categoría:** Escalabilidad  
**Enunciado:** El sistema debe ser capaz de soportar un incremento progresivo de usuarios y datos sin afectar el rendimiento.  
**Métrica/Umbral:** Soportar al menos 10,000 usuarios activos y 100,000 registros de mantenimientos sin degradación significativa (<10% en tiempos de respuesta).  
**Verificación:** Pruebas de carga y estrés con usuarios simulados.  
**Prioridad:** SHOULD  
