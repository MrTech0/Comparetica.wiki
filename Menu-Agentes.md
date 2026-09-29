# 👔 Menú: Gestión de Agentes Comerciales

El módulo de **Agentes Comerciales** permite administrar a los consultores, asesores y colaboradores comerciales que integran la agencia energética, asignando clientes a cada profesional y asegurando una gestión ordenada de la cartera comercial y de las comisiones.

---

## 1. 🎯 Visión Funcional (Guía del Asesor)

### ¿Qué valor aporta en la gestión de la agencia?
1. **Atribución Clara de la Cartera**: Cada cliente registrado en Comparetica está vinculado a un agente responsable. Esto permite filtrar rápidamente clientes por agente y saber quién gestiona cada cuenta.
2. **Continuidad Operativa (Traspaso de Cartera sin Fugas)**: Si un asesor abandona la empresa o cambia de rol, la aplicación impide eliminarlo si tiene clientes asignados, obligando a transferir ordenadamente toda su cartera a otro agente activo en un solo paso.
3. **Control de Estado (Activo / Inactivo)**: Los asesores que se encuentren de baja temporal o inactivos pueden pausarse sin perder su historial comercial ni sus clientes asociados.
4. **Asistente de Comercial Principal**: En instalaciones nuevas de la aplicación, el sistema guía al usuario para dar de alta al asesor principal de la agencia antes de comenzar a operar.

---

### Componentes de la Interfaz

```
+-----------------------------------------------------------------------------------------------+
|  Gestión de Agentes Comerciales                                          [+ Nuevo Agente]     |
|  [🔍 Buscar agente por nombre, teléfono o email...]                                           |
+-----------------------------------------------------------------------------------------------+
| Nombre del Agente       | Teléfono     | Email                | Clientes Asignados ↕ | Estado | Acciones |
+-----------------------------------------------------------------------------------------------+
| Carlos Mendoza Soto     | 611 222 333  | carlos@consultora.es | [🟢 Activo]   | [✏️] [⏸️] [🗑️]   |
| Laura Gil Valdés        | 644 555 666  | laura@consultora.es  | [🟢 Activo]   | [✏️] [⏸️] [🗑️]   |
| Roberto Navarro         | 677 888 999  | roberto@exagente.es  | [⚪ Inactivo] | [✏️] [▶️] [🗑️]   |
+-----------------------------------------------------------------------------------------------+
```

#### 1. Ficha del Agente Comercial
Al pulsar **Nuevo Agente** o al editar uno existente:
- **Nombre del Agente**: Nombre y apellidos del asesor comercial (Campo obligatorio).
- **Teléfono**: Número de contacto directo (móvil o extensión).
- **Email**: Correo corporativo para notificaciones y seguimiento.

La tabla muestra el número de **Clientes Asignados** a cada agente. Pulsar esa cabecera alterna la ordenación ascendente y descendente; el indicador muestra la dirección actual.

#### 2. Acciones y Operativa por Fila
- **Editar (`✏️`)**: Modifica los datos de contacto del asesor.
- **Pausar / Reactivar (`⏸️` / `▶️`)**: Cambia el estado del agente entre *Activo* e *Inactivo*. Los agentes inactivos no aparecen como sugerencia preferente para nuevas asignaciones de clientes.
- **Eliminar (`🗑️`)**: Inicia el protocolo de baja con comprobación de cartera.

---

### Protocolo de Seguridad en la Eliminación (Reasignación de Clientes)

Para evitar la existencia de clientes huérfanos o pérdidas accidentales de asignaciones comerciales:
1. Si el agente a eliminar **no tiene clientes asociados**, se solicita una confirmación simple y se elimina de la base de datos.
2. Si el agente a eliminar **tiene clientes asignados**, la aplicación bloquea el borrado directo y abre automáticamente el diálogo **Reasignar Cartera de Clientes**:
   - Muestra cuántos clientes dependen actualmente de ese asesor.
   - Exige seleccionar un **Agente Comercial de Destino** de entre los agentes activos de la consultora.
   - Al confirmar, ejecuta el traspaso masivo de todos sus clientes al nuevo comercial y elimina el agente anterior de forma segura.

---

## 2. ⚙️ Arquitectura Interna y Funcionamiento Técnico (Bajo el Capó)

El subsistema de agentes está estructurado en:
- **Controlador de Vista**: `src/js/views/agents.js`
- **Capa de Persistencia y Métodos SQL**: `src/js/db.js`
- **Plantillas de Diálogos**: `#dialog-agent`, `#dialog-reassign-agent`, `#dialog-initial-agent-setup` en `src/index.html`

### Modelo de Datos en SQLite

```sql
CREATE TABLE IF NOT EXISTS agentes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nombre TEXT NOT NULL,
    telefono TEXT,
    email TEXT,
    activo INTEGER DEFAULT 1,
    creado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

La tabla `clientes` almacena la relación mediante una clave foránea:
```sql
ALTER TABLE clientes ADD COLUMN agente_id INTEGER REFERENCES agentes(id);
```

---

### Diagrama de Secuencia: Flujo de Reasignación y Eliminación

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrador
    participant View as Vista Agentes (DOM)
    participant AgentsJS as src/js/views/agents.js
    participant DB as SQLite (src/js/db.js)

    Admin->>View: Clic en Eliminar Agente (ID: 5)
    View->>AgentsJS: deleteAgente(5)
    AgentsJS->>DB: SELECT COUNT(*) FROM clientes WHERE agente_id = 5
    
    alt Agente sin clientes (COUNT == 0)
        DB-->>AgentsJS: 0 clientes
        AgentsJS->>Admin: Diálogo de confirmación simple
        Admin->>AgentsJS: Confirma eliminación
        AgentsJS->>DB: DELETE FROM agentes WHERE id = 5
        AgentsJS->>View: showToast("Agente eliminado") y refrescar tabla
    else Agente con clientes (COUNT > 0)
        DB-->>AgentsJS: N clientes encontrados
        AgentsJS->>View: Abrir #dialog-reassign-agent
        Admin->>View: Selecciona agente de destino (ID: 8) y pulsa Transferir
        View->>AgentsJS: Submit reassign form (old: 5, target: 8)
        AgentsJS->>DB: UPDATE clientes SET agente_id = 8 WHERE agente_id = 5
        AgentsJS->>DB: DELETE FROM agentes WHERE id = 5
        AgentsJS->>View: showToast("Clientes transferidos y agente eliminado")
    end
```

---

### Inicialización Obligatoria (`ensureInitialAgentFlow`)

Durante el arranque de la aplicación (`src/js/app.js`):
1. La función `ensureInitialAgentFlow()` comprueba si ya se ha completado el asistente de primer inicio (`first_run_completed`).
2. Si no hay ningún agente registrado en la base de datos:
   - Se despliega el modal `#dialog-initial-agent-setup`: *"Configura el Comercial Principal de la Agencia"*.
   - Al registrar este primer agente, cualquier cliente preexistente que no tuviese agente asignado (por ejemplo, tras importar una base de datos externa o migración) se vincula automáticamente a este nuevo agente comercial.
