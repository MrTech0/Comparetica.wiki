# 👥 Menú: Cartera de Clientes y Cumplimiento LOPD/RGPD

El módulo de **Gestión de Clientes** es el repositorio central donde el consultor o agencia administra todos los titulares de contratos energéticos (tanto particulares como empresas), sus puntos de suministro asociados (CUPS) y el ciclo de vida de la relación comercial, integrando mecanismos automatizados para el cumplimiento de la normativa española y europea de protección de datos (**LOPDGDD y RGPD**).

---

## 1. 🎯 Visión Funcional (Guía del Asesor)

### ¿Qué valor aporta en la gestión de cartera?
1. **Visión Integral del Cliente Multipunto**: Un único cliente empresarial o particular puede poseer múltiples puntos de suministro (vivienda habitual, segunda residencia, naves industriales, locales comerciales). Comparetica permite asociar todos los CUPS a una misma ficha sin duplicar clientes.
2. **Diferenciación entre Clientes Reales y Potenciales**: Permite segmentar fácilmente a los clientes que ya han formalizado contratos de aquellos prospectos a los que únicamente se les está realizando una prospección o estudio comparativo inicial.
3. **Gestión Automática del Ciclo de Vida**: Detecta de forma inteligente cuándo un cliente ha dejado de interactuar o sus contratos han vencido para clasificarlo como **Inactivo**, evitando saturar el comparador con clientes antiguos.
4. **Cumplimiento Riguroso de la LOPD (Derecho al Olvido)**: Si un excliente solicita la baja o la supresión de sus datos personales, la aplicación ofrece un procedimiento formal de **Bloqueo Legal** que genera un **Certificado Oficial de Bloqueo en PDF** para entregar al cliente como justificante legal.

---

### Componentes de la Interfaz

```
+-------------------------------------------------------------------------------------------------------+
|  Gestión de Clientes                                                           [+ Nuevo Cliente]     |
|  [🔍 Buscar por nombre, CIF/DNI o CUPS...]          [Filtrar por Agente ▼]                           |
+-------------------------------------------------------------------------------------------------------+
| Empresa / Particular  | CIF / DNI   | Tipo Cliente | Estado [Filtro ▼] | Teléfono    | Acciones       |
+-------------------------------------------------------------------------------------------------------+
| Panificadora Norte SL | B12345678   | Real         | [🟢 Activo]       | 912 345 678 | [✏️] [⏸️] [🔒] [🗑️] |
| Juan Pérez Gómez      | 12345678Z   | Potencial    | [🟡 Inactivo]     | 600 111 222 | [✏️] [▶️] [🔒] [🗑️] |
| Inmobiliaria Sur SA   | A98765432   | Real         | [🔴 Bloqueado]    | 954 000 111 | [📄 Certificado]       |
+-------------------------------------------------------------------------------------------------------+
| Mostrando 1-25 de 48 clientes                                         [Anterior] [1] [2] [Siguiente]  |
+-------------------------------------------------------------------------------------------------------+
```

---

### Campos de la Ficha de Cliente

Al hacer clic en **Nuevo Cliente** o al editar uno existente:
- **Datos Identificativos**:
  - **Nombre de la Empresa o Particular**: Razón social o nombre completo del titular (Obligatorio).
  - **CIF / DNI**: Documento fiscal identificativo (Obligatorio).
  - **Tipo de Persona**: Selección entre *Persona Física* o *Persona Jurídica*.
  - **Tipo de Cliente**: *Real* (con contrato firmado) o *Potencial* (en fase de propuesta).
- **Datos de Contacto**: Teléfono principal, correo electrónico y dirección postal completa (calle, número, código postal, localidad y provincia).
- **Asignación de Agente**: Asesor comercial interno responsable de la cuenta.
- **Gestión de Suministros (Puntos de Suministro / CUPS)**:
  - **Obligatoriedad del CUPS**: Para dar de alta a un nuevo cliente es obligatorio indicar al menos un punto de suministro con un código CUPS válido según el estándar oficial español (comienza por `ES` y consta de 20 o 22 caracteres alfanuméricos normalizados).
  - **Exclusividad Física (Luz o Gas)**: Conforme a la regulación de la CNMC y la física de distribución de redes, cada fila de suministro representa una acometida individual y solo puede pertenecer a **⚡ Luz** o **🔥 Gas** (no existe un CUPS físico DUAL). Si un cliente tiene contratados ambos suministros, se registran dos puntos independientes: uno para su CUPS eléctrico y otro para su CUPS de gas.
  - Cada fila cuenta con: código CUPS validado, Alias/Ubicación (ej. *"Nave Almacén"*, *"Oficina Central"*) y Tipo de Suministro (**⚡ Luz** o **🔥 Gas**).
  - **Retrocompatibilidad**: Los clientes legacy dados de alta en versiones previas sin CUPS muestran un distintivo de advertencia `⚠️ Sin CUPS` en la tabla para que el asesor pueda completar su ficha.
- **Notas Internas**: Anotaciones privadas sobre preferencias, horarios de atención o acuerdos comerciales especiales.

---

### Estados del Cliente y Ciclo de Vida

Comparetica define tres estados operativos claramente diferenciados:

| Estado | Significado Comercial | Visibilidad en Comparador | Acciones Disponibles |
| :---: | :--- | :---: | :--- |
| 🟢 **Activo** | Cliente vigente con contratos en vigor o prospecto reciente. | ✅ Visible | Editar, Pausar (Inactivar), Bloquear LOPD, Eliminar. |
| 🟡 **Inactivo** | Cliente sin contratos recientes o sin actividad durante el plazo estipulado. | ❌ Oculto | Editar, Reactivar (pasar a Activo), Bloquear LOPD. |
| 🔴 **Bloqueado** | Excliente cuyos datos han sido bloqueados conforme a la LOPD/RGPD. | ❌ Oculto | Solo lectura y **Descargar Certificado LOPD**. |

#### Filtro Directo en Cabecera de Columna
En la cabecera de la columna **Estado**, el usuario dispone de un menú desplegable interactivo para filtrar la tabla en un clic:
- `Todos los estados`
- `Activos`
- `Inactivos`
- `Bloqueados (LOPD)`

---

### Automatización de la Inactividad (Reglas de Negocio)

La aplicación evalúa automáticamente el estado de la cartera al abrir la vista de clientes:
1. **Clientes Nuevos sin Contratos**: Si un cliente se registró como potencial pero transcurre el plazo configurado (por defecto **3 meses**) sin que se le formalice ninguna comparativa o contrato, pasa automáticamente a **Inactivo**.
2. **Clientes con Contratos Vencidos**: Si todos los contratos de todos sus suministros (CUPS) han vencido y se ha superado el margen de gracia (por defecto **30 días**), pasa automáticamente a **Inactivo**.
3. **Clientes Multi-CUPS**: Si el cliente tiene 3 suministros y 2 han vencido pero 1 sigue vigente, **permanece en estado Activo**.
4. **Protección de Bloqueados**: Los clientes en estado *Bloqueado* **nunca son modificados** por los algoritmos de sincronización automática.

*(Nota: Tanto los 3 meses como los 30 días de gracia son totalmente configurables por el usuario desde el menú de Ajustes).*

---

### Protocolo de Bloqueo LOPD/RGPD y Certificado Oficial

Cuando un cliente ya no colabora con la consultora y solicita la supresión de sus datos personales, la normativa de protección de datos prohíbe el borrado físico inmediato si existen obligaciones mercantiles o contractuales previas.

```
       [Solicitud de Baja / Supresión]
                     │
                     ▼
        [Diálogo de Bloqueo LOPD]
    Explicación jurídica de retención legal
     Confirmación expresa requerida (2 pasos)
                     │
                     ▼
         [Cliente pasa a Bloqueado]
   Se conservan solo para Juzgados / Hacienda
                     │
                     ▼
       [Descargar Certificado Oficial]
      PDF formal justificativo del bloqueo
```

1. **Diálogo Informativo en 2 Pasos**:
   - Al pulsar el botón de candado (Bloquear), se abre una ventana modal con el desglose legal:
     - **Art. 32 LOPDGDD y Art. 17.3 RGPD**: Justificación del bloqueo en lugar de la supresión física.
     - **Art. 30 Código de Comercio**: Obligación legal de retención de la documentación contractual y contable durante **6 años**.
   - Se exige marcar una casilla de verificación expresa antes de habilitar el botón definitivo de confirmación.
2. **Certificado Oficial de Bloqueo en PDF (Bajo Demanda)**:
   - Una vez bloqueado, en la fila del cliente aparece un botón para **Descargar Certificado LOPD**.
   - Se genera al vuelo un documento formal con membrete de la consultora, datos del titular, fecha de bloqueo y fecha prevista de destrucción definitiva de datos.

---

## 2. ⚙️ Arquitectura Interna y Funcionamiento Técnico (Bajo el Capó)

El subsistema de clientes reside en:
- **Controlador de Vista**: `src/js/views/clients.js`
- **Capa de Datos y Transiciones**: Funciones `getClientesPaginated`, `syncClientesEstadoAutomatico`, `updateClienteEstado` en `src/js/db.js`
- **Generador de Certificados PDF**: `generateLopdCertificatePdf` en `src/js/pdf.js`
- **Esquema de Base de Datos Nativo**: `src-tauri/src/db.rs`

### Modelo Entidad-Relación y Tablas SQLite

```mermaid
erDiagram
    CLIENTES ||--o{ PUNTOS_SUMINISTRO : tiene
    CLIENTES ||--o{ COMPARATIVAS : registra
    AGENTES ||--o{ CLIENTES : gestiona
    AJUSTES ||--|| CLIENTES : parametriza

    CLIENTES {
        INTEGER id PK
        TEXT nombre_empresa
        TEXT cif
        TEXT tipo_persona
        TEXT tipo_cliente
        TEXT estado "activo | inactivo | bloqueado"
        TIMESTAMP bloqueado_en
        DATE bloqueado_hasta
        INTEGER agente_id FK
    }

    PUNTOS_SUMINISTRO {
        INTEGER id PK
        INTEGER cliente_id FK
        TEXT cups
        TEXT direccion_alias
        TEXT tipo_energia "LUZ | GAS | DUAL"
    }

    COMPARATIVAS {
        INTEGER id PK
        INTEGER cliente_id FK
        TEXT fecha_vencimiento
    }
```

---

### Migración Defensiva de Base de Datos (`db.rs`)

Para añadir los campos de estado y bloqueo sin destruir bases de datos existentes de versiones previas, el backend en Rust ejecuta una migración introspectiva al inicializar la base de datos cifrada en memoria:

```rust
// Comprobación de columnas existentes mediante PRAGMA
let mut stmt = conn.prepare("PRAGMA table_info(clientes)")?;
let columns: Vec<String> = stmt.query_map([], |row| row.get(1))?.filter_map(|r| r.ok()).collect();

if !columns.contains(&"estado".to_string()) {
    conn.execute("ALTER TABLE clientes ADD COLUMN estado TEXT DEFAULT 'activo'", [])?;
}
if !columns.contains(&"bloqueado_en".to_string()) {
    conn.execute("ALTER TABLE clientes ADD COLUMN bloqueado_en TIMESTAMP", [])?;
}
if !columns.contains(&"bloqueado_hasta".to_string()) {
    conn.execute("ALTER TABLE clientes ADD COLUMN bloqueado_hasta DATE", [])?;
}
```

---

### Algoritmo de Sincronización Automática (`syncClientesEstadoAutomatico`)

Se ejecuta de forma asíncrona no bloqueante al cargar la vista:

1. **Lectura de Parámetros**: Consulta `cliente_inactivo_meses_nuevo` y `cliente_inactivo_dias_vencimiento` desde la tabla `ajustes`.
2. **Evaluación de Clientes Activos**:
   - Para cada cliente con `estado = 'activo'`:
     - Consulta todas las comparativas y contratos asociados.
     - **Caso A (Cliente sin contratos previos)**:
       - Si $(\text{Fecha Actual} - \text{Fecha Alta}) > (\text{Meses Nuevo} \times 30 \text{ días})$, se actualiza a `'inactivo'`.
     - **Caso B (Cliente con contratos)**:
       - Se verifica la fecha de vencimiento de cada punto de suministro (CUPS).
       - Si **todos** los CUPS tienen fecha de vencimiento vencida en más de `Días Vencimiento`, se actualiza a `'inactivo'`.
       - Si al menos un CUPS sigue en vigor o dentro del margen, **se preserva como `'activo'`**.

---

### Generación del Certificado de Bloqueo en Memoria (Zero-Plaintext)

El archivo PDF del justificante no se almacena en el disco para evitar dejar rastros en texto plano de datos personales:
1. `generateLopdCertificatePdf(cliente)` en `src/js/pdf.js` utiliza la librería `jsPDF` para maquetar el documento directamente en la memoria RAM del proceso.
2. Contiene la justificación legal de las directivas europeas y el sello de tiempo de bloqueo.
3. Se invoca el comando nativo de Tauri `save_pdf` mediante un array de bytes (`Uint8Array`):
   - Se abre el diálogo del explorador del sistema operativo para que el usuario guarde el archivo donde desee.
   - Si el usuario cancela el diálogo, no queda ningún fichero temporal en el sistema de archivos del equipo.
