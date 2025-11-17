# Documentación Completa del Esquema de Base de Datos - ManteniApp

## 📊 Resumen de Tablas

| Tabla | Descripción | Columnas | Llave Primaria | Llaves Foráneas |
|-------|-------------|----------|----------------|-----------------|
| `audit_logs` | Registros de auditoría del sistema | 6 | `id` | Sin FK |
| `mantenimientos` | Mantenimientos de motocicletas | 7 | `id` | `moto_id → motos(id)` |
| `motorcycle_specs` | Especificaciones técnicas de motocicletas | 9 | `id` | Sin FK |
| `motos` | Motocicletas de los usuarios | 7 | `id` | `cliente_id → usuarios(id)` |
| `password_resets` | Reseteo de contraseñas | 6 | `id` | `user_id → usuarios(id)` |
| `recomendaciones_mantenimiento` | Recomendaciones de mantenimiento | 6 | `id` | Sin FK |
| `usuarios` | Usuarios del sistema | 8 | `id` | Sin FK |

---

## 🔍 Detalle Completo por Tabla

### 1. Tabla: `usuarios`
**Descripción:** Usuarios del sistema de ManteniApp

| Columna | Tipo | Nulo | Default | Llave |
|---------|------|------|---------|-------|
| `id` | integer | ✗ | `nextval('usuarios_id_seq'::regclass)` | PK |
| `email` | character varying | ✗ | --- | --- |
| `password` | character varying | ✗ | --- | --- |
| `nombre` | character varying | ✗ | --- | --- |
| `apellido` | character varying | ✗ | --- | --- |
| `telefono` | character varying | ✓ | --- | --- |
| `created_at` | timestamp with time zone | ✗ | `now()` | --- |
| `updated_at` | timestamp with time zone | ✗ | `now()` | --- |

**Índices:**
- `usuarios_pkey` (PRIMARY KEY)
- `usuarios_email_key` (UNIQUE)

---

### 2. Tabla: `motos`
**Descripción:** Motocicletas registradas por los usuarios

| Columna | Tipo | Nulo | Default | Llave |
|---------|------|------|---------|-------|
| `id` | integer | ✗ | `nextval('motos_id_seq'::regclass)` | PK |
| `cliente_id` | integer | ✗ | --- | FK |
| `marca` | character varying | ✗ | --- | --- |
| `modelo` | character varying | ✗ | --- | --- |
| `placa` | character varying | ✗ | --- | --- |
| `anio` | integer | ✓ | --- | --- |
| `kilometraje` | integer | ✓ | --- | --- |

**Relaciones:**
- `cliente_id` → `usuarios(id)`

**Índices:**
- `motos_pkey` (PRIMARY KEY)

---

### 3. Tabla: `mantenimientos`
**Descripción:** Historial de mantenimientos realizados a las motocicletas

| Columna | Tipo | Nulo | Default | Llave |
|---------|------|------|---------|-------|
| `id` | integer | ✗ | `nextval('mantenimientos_id_seq'::regclass)` | PK |
| `moto_id` | integer | ✗ | --- | FK |
| `fecha` | date | ✗ | --- | --- |
| `tipo` | character varying | ✗ | --- | --- |
| `descripcion` | text | ✓ | --- | --- |
| `kilometraje` | integer | ✓ | --- | --- |
| `costo` | numeric | ✗ | --- | --- |

**Relaciones:**
- `moto_id` → `motos(id)`

**Índices:**
- `mantenimientos_pkey` (PRIMARY KEY)

---

### 4. Tabla: `motorcycle_specs`
**Descripción:** Especificaciones técnicas de diferentes modelos de motocicletas

| Columna | Tipo | Nulo | Default | Llave |
|---------|------|------|---------|-------|
| `id` | integer | ✗ | `nextval('motorcycle_specs_id_seq'::regclass)` | PK |
| `marca` | character varying | ✗ | --- | --- |
| `modelo` | character varying | ✗ | --- | --- |
| `cilindraje` | integer | ✓ | --- | --- |
| `tipo` | character varying | ✓ | --- | --- |
| `potencia` | character varying | ✓ | --- | --- |
| `combustible` | character varying | ✓ | --- | --- |
| `transmision` | character varying | ✓ | --- | --- |
| `peso` | character varying | ✓ | --- | --- |

**Índices:**
- `motorcycle_specs_pkey` (PRIMARY KEY)

---

### 5. Tabla: `recomendaciones_mantenimiento`
**Descripción:** Recomendaciones de intervalos y costos para diferentes tipos de mantenimiento

| Columna | Tipo | Nulo | Default | Llave |
|---------|------|------|---------|-------|
| `id` | integer | ✗ | `nextval('recomendaciones_mantenimiento_id_seq'::regclass)` | PK |
| `tipo_mantenimiento` | character varying | ✗ | --- | --- |
| `kilometraje_recomendado` | integer | ✗ | --- | --- |
| `tiempo_recomendado_meses` | integer | ✓ | --- | --- |
| `costo_estimado` | numeric | ✗ | --- | --- |
| `descripcion` | text | ✓ | --- | --- |

**Índices:**
- `recomendaciones_mantenimiento_pkey` (PRIMARY KEY)
- `recomendaciones_mantenimiento_tipo_mantenimiento_key` (UNIQUE)

---

### 6. Tabla: `password_resets`
**Descripción:** Tokens para el reseteo de contraseñas de usuarios

| Columna | Tipo | Nulo | Default | Llave |
|---------|------|------|---------|-------|
| `id` | integer | ✗ | `nextval('password_resets_id_seq'::regclass)` | PK |
| `user_id` | integer | ✗ | --- | FK |
| `token` | character varying | ✗ | --- | --- |
| `expires_at` | timestamp with time zone | ✗ | --- | --- |
| `created_at` | timestamp with time zone | ✗ | `now()` | --- |
| `updated_at` | timestamp with time zone | ✗ | `now()` | --- |

**Relaciones:**
- `user_id` → `usuarios(id)`

**Índices:**
- `password_resets_pkey` (PRIMARY KEY)

---

### 7. Tabla: `audit_logs`
**Descripción:** Registros de auditoría para tracking de actividades del sistema

| Columna | Tipo | Nulo | Default | Llave |
|---------|------|------|---------|-------|
| `id` | integer | ✗ | `nextval('audit_logs_id_seq'::regclass)` | PK |
| `user_id` | integer | ✓ | --- | --- |
| `action` | character varying | ✗ | --- | --- |
| `table_name` | character varying | ✗ | --- | --- |
| `record_id` | integer | ✓ | --- | --- |
| `old_values` | jsonb | ✓ | --- | --- |
| `created_at` | timestamp with time zone | ✗ | `now()` | --- |

**Índices:**
- `audit_logs_pkey` (PRIMARY KEY)

---

## 📝 Notas Técnicas

### Patrones de Nomenclatura:
- **Llaves primarias:** `id` (serial)
- **Llaves foráneas:** `[tabla_referenciada]_id`
- **Timestamps:** `created_at`, `updated_at`
- **Convención:** snake_case para nombres de tablas y columnas

### Tipos de Datos Principales:
- `integer` para IDs y valores numéricos
- `character varying` para texto de longitud variable
- `text` para descripciones largas
- `numeric` para valores monetarios
- `timestamp with time zone` para fechas/horas
- `date` para fechas simples

### Restricciones de Integridad:
- Todas las tablas tienen PRIMARY KEY
- Las relaciones usan FOREIGN KEY constraints
- Campos críticos tienen restricciones NOT NULL
- Email de usuario tiene constraint UNIQUE

---

## 🔄 Flujo de Datos Principal

1. **Usuario** se registra en `usuarios`
2. **Usuario** agrega **Motocicletas** en `motos`
3. **Usuario** registra **Mantenimientos** en `mantenimientos`
4. **Sistema** calcula ahorros usando `recomendaciones_mantenimiento`
5. **Sistema** registra auditoría en `audit_logs`

---

## 🗂️ Estructura de Módulos Backend

### Módulo de Usuarios (`usuarios`)
- Registro y autenticación de usuarios
- Gestión de perfiles
- Reseteo de contraseñas

### Módulo de Motocicletas (`motos`)
- CRUD de motocicletas por usuario
- Validación de unicidad de placas
- Relación con usuarios

### Módulo de Mantenimientos (`mantenimientos`)
- Registro de mantenimientos por motocicleta
- Cálculo de estimaciones de ahorro
- Historial de servicios

### Módulo de Especificaciones (`motorcycle_specs`)
- Catálogo de especificaciones técnicas
- Búsqueda por marca y modelo

### Módulo de Recomendaciones (`recomendaciones_mantenimiento`)
- Configuración de intervalos de mantenimiento
- Costos estimados por tipo de servicio

### Módulo de Auditoría (`audit_logs`)
- Tracking de actividades del sistema
- Registro de cambios importantes

---

## 🔐 Consideraciones de Seguridad

- Las contraseñas se almacenan hasheadas
- Tokens de reseteo tienen expiración
- Auditoría de actividades sensibles
- Validación de ownership en operaciones

---

*Última actualización: $(date)*  
*Base de Datos: PostgreSQL*  
*Esquema: public*  
*Versión del Esquema: 1.0*