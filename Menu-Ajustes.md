# ⚙️ Menú: Configuración y Ajustes de la Aplicación

El módulo de **Configuración y Ajustes** es el centro neurálgico de personalización, administración del sistema y parametrización de Comparetica. Permite desde adaptar la identidad visual y datos fiscales de la consultora hasta gestionar la seguridad criptográfica de la bóveda, importar clientes masivamente desde archivos CSV y calibrar los umbrales de inactividad y renovación.

---

## 1. 🎯 Visión Funcional (Guía del Asesor)

El panel de ajustes está organizado en **9 pestañas temáticas**:

```
+---------------------------------------------------------------------------------------------------------------+
|  Configuración del Sistema                                                                                    |
|  [🎨 Apariencia] [🏢 Consultora] [📥 Importar CSV] [🔒 Seguridad] [🚀 Actualizaciones]                         |
|  [🧹 Mantenimiento] [⏱️ Parámetros] [⚖️ Legal] [ℹ️ Acerca de]                                                 |
+---------------------------------------------------------------------------------------------------------------+
```

---

### Pestaña 1: 🎨 Apariencia y Personalización Visual
- **Selector de Paleta de Color**: Permite elegir el acento cromático del sistema de diseño Material Design 3 (Azul Corporativo, Verde Esmeralda, Púrpura Profesional o Naranja Cálido).
- **Tema Claro / Oscuro**: Sincronizado con el botón global de sol/luna en la barra lateral.
- La preferencia se guarda localmente y se aplica de forma persistente en cada sesión.

---

### Pestaña 2: 🏢 Datos de la Consultora y Logotipo
Configura la información que se estampará automáticamente en los informes ejecutivos en PDF entregados a los clientes:
- **Datos Fiscales y de Contacto**: Razón social, CIF, dirección completa (calle, número, código postal, localidad, provincia), página web, teléfono y correo electrónico.
- **Logotipo Corporativo**: Permite subir la imagen de la consultora (soporta `.png`, `.jpg`, `.svg`, `.webp`, `.avif`).
  - Previsualización en tiempo real.
  - Almacenamiento cifrado en base de datos.
  - Opción de eliminación para volver al membrete por defecto.

---

### Pestaña 3: 📥 Importador Masivo de Clientes desde CSV
Asistente guiado en 3 pasos para volcar carteras completas de clientes procedentes de otros CRM o archivos Excel/CSV:
1. **Carga y Arrastre (Drag & Drop)**: Permite arrastrar el fichero `.csv` o `.txt`. Soporta delimitadores por comas, punto y coma o tabuladores, y maneja codificaciones tanto **UTF-8** como **ISO-8859-1 (Latin-1)** con detección automática de caracteres especiales (tildes, eñes).
2. **Auto-Mapeo Inteligente de Columnas**: Relaciona las columnas del archivo externo con los campos de Comparetica (*Nombre, CIF/DNI, CUPS, Teléfono, Email, etc.*), permitiendo ajustar manualmente cualquier asignación errónea.
3. **Validación y Carga por Lotes**: Inspecciona duplicados y ejecuta la inserción masiva en SQLite con barra de progreso interactiva.

---

### Pestaña 4: 🔒 Seguridad y Bóveda Criptográfica
- **Cambio de Contraseña Maestra**: Permite renovar la contraseña que protege el acceso a la base de datos local.
- **Re-encriptado de Claves en la Bóveda (*Vault*)**: Deriva una nueva clave criptográfica mediante **Argon2id** (64 MB de memoria, 3 rondas) y re-cifra la Master Data Key (MDK de 256 bits) mediante **AES-256-GCM** de forma instantánea en `vault.json`.
- **Generación de Nueva Clave de Emergencia**: Emite automáticamente una nueva clave de recuperación de un solo uso (`RC-XXXX-XXXX-XXXX-XXXX`) con caracteres no ambiguos y permite descargar el resguardo en PDF.

---

### Pestaña 5: ⏱️ Parámetros Operativos y Umbrales
Calibra los automatismos de negocio de la aplicación:
1. **Umbrales del Radar de Renovaciones**:
   - Días para estado **Crítico** (por defecto: `30` días).
   - Días para estado **Próximo** (por defecto: `60` días).
   - Días para estado **En Radar** (por defecto: `90` días).
2. **Ciclo de Vida de Clientes e Inactividad**:
   - **Plazo para clientes nuevos sin contrato**: Meses transcurridos desde el alta tras los cuales un cliente potencial pasa a *Inactivo* (por defecto: `3` meses).
   - **Plazo de gracia tras vencimiento**: Días de cortesía posteriores al vencimiento de todos los suministros para pasar a *Inactivo* (por defecto: `30` días).

---

### Pestaña 6: 🧹 Mantenimiento y Purga de Datos
Opciones de borrado controlado protegidas con cuadros de diálogo de doble confirmación:
- Vaciar comparativas del historial.
- Vaciar cartera de clientes y contratos.
- Vaciar catálogo de tarifas.
- **Reinicio Total a Estado de Fábrica**: Limpia todos los datos conservando la clave de la bóveda.

---

### Pestaña 7: 🚀 Actualizaciones del Software
- Consulta periódica de nuevas versiones a través del servicio oficial de lanzamientos en GitHub.
- Muestra el registro de cambios (*Changelog*) y permite descargar e instalar actualizaciones automáticamente.

---

### Pestaña 8: ⚖️ Marco Legal y LOPD
- Resumen de responsabilidades del consultor como Encargado / Responsable del Tratamiento.
- Explicación de los fundamentos jurídicos: **Art. 32 LOPDGDD**, **Art. 17 RGPD** y **Art. 30 del Código de Comercio** (custodia de 6 años).
- Exención de responsabilidad por cambios de tarifas de terceros.

---

### Pestaña 9: ℹ️ Acerca de Comparetica
- Versión actual compilada (`v0.3.0`).
- Runtime nativo de escritorio (Tauri v2 + WebView2 + Rust).
- Versión de SQLite embebida y motor de serialización en memoria.
- Licencia de software libre: **GNU AGPLv3**.

---

## 2. ⚙️ Arquitectura Interna y Funcionamiento Técnico (Bajo el Capó)

El subsistema de configuración se encuentra implementado en:
- **Controlador de Vista**: `src/js/views/settings.js`
- **Importador CSV**: `src/js/csv_importer.js`
- **Tabla SQLite de Ajustes**: Tabla `ajustes` en `src-tauri/src/db.rs` y métodos en `src/js/db.js`

### Almacén Centralizado en Tabla SQLite `ajustes`

Para garantizar la filosofía **Zero-Plaintext** y evitar que datos sensibles de la consultora queden expuestos en texto plano en el navegador (`localStorage`):
- Los ajustes se almacenan dentro de la base de datos SQLite cifrada mediante una tabla genérica clave-valor:

```sql
CREATE TABLE IF NOT EXISTS ajustes (
    clave TEXT PRIMARY KEY,
    valor TEXT NOT NULL,
    actualizado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Claves Principales Gestionadas:
- `empresa_config`: Objeto JSON con los datos fiscales de la consultora.
- `empresa_logo`: Cadena Base64 con la imagen del logotipo corporativo.
- `renovacion_umbral_critico`, `renovacion_umbral_warning`, `renovacion_umbral_radar`.
- `cliente_inactivo_meses_nuevo`, `cliente_inactivo_dias_vencimiento`.

---

### Proceso de Importación CSV de Clientes (`csv_importer.js`)

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant Importer as csv_importer.js
    participant DB as src/js/db.js
    participant SQLite as SQLite Cifrado

    Usuario->>Importer: Arrastra o selecciona archivo .csv / .txt
    Importer->>Importer: Detectar delimitador (, ; \t) y codificación (UTF-8 / Latin-1)
    Importer->>DB: getClientesSchemaColumns() (Introspección dinámica de columnas)
    DB-->>Importer: Columnas reales de la tabla clientes
    Importer->>Importer: Auto-mapeo semántico por similitud léxica
    Importer->>Usuario: Mostrar Paso 2 (Mapeo de Columnas y Preview 5 filas)
    Usuario->>Importer: Ajusta asignaciones y pulsa "Importar Clientes"
    Importer->>DB: importClientesBatch(rows, mappings)
    DB->>SQLite: Transacción masiva BEGIN TRANSACTION ... COMMIT
    DB-->>Importer: Resultado (importados con éxito, omitidos, errores)
    Importer->>Usuario: Mostrar Paso 3 (Resumen final con badge de éxito)
```

#### Tolerancia a Errores de Codificación:
El importador incluye un algoritmo de inspección de bytes para detectar secuencias de caracteres rotas (*mojibake* como `Ã±`, `Ã³`). Si detecta incompatibilidad con UTF-8, decodifica transparentemente mediante `TextDecoder('iso-8859-1')` para asegurar que nombres y direcciones en español se importen correctamente.
