# 💾 Menú: Copias de Seguridad Cifradas (Backups)

El módulo de **Copia de Seguridad** garantiza la custodia, soberanía y recuperación ante desastres de toda la información comercial y contractual almacenada en Comparetica. Proporciona mecanismos tanto para exportaciones e importaciones manuales como para la ejecución automática de copias al cerrar la aplicación, manteniendo en todo momento la protección criptográfica integral (**Zero-Plaintext**).

---

## 1. 🎯 Visión Funcional (Guía del Asesor)

### ¿Por qué es fundamental la política de copias en Comparetica?
1. **Almacenamiento 100% Local y Soberano**: Comparetica no envía la cartera de clientes, tarifas ni comparativas a ningún servidor en la nube de terceros. Todo reside exclusivamente en el equipo del asesor.
2. **Protección Criptográfica en Reposo**: Las copias generadas (archivos `.bak`) están fuertemente cifradas con la misma tecnología de la bóveda de la aplicación (**AES-256-GCM + Argon2id**). Si un archivo `.bak` se pierde, se copia indebidamente o se guarda en un pendrive extraviado, nadie puede leer los datos personales sin la Contraseña Maestra.
3. **Automatización al Cerrar la Aplicación**: El asesor no necesita recordar hacer copias manualmente. Cada vez que se cierra Comparetica, el sistema genera de forma silenciosa un respaldo con la fecha y hora del día.
4. **Política de Retención sin Desperdicio de Espacio**: Elimina automáticamente las copias antiguas que superen los días configurados (por defecto 7 días), evitando saturar el disco duro.

---

### Componentes de la Interfaz

```
+-------------------------------------------------------------------------------+
|  Copias de Seguridad                                                          |
|  Protege tus datos locales mediante respaldos cifrados y automatizados        |
+-------------------------------------------------------------------------------+
|  [📤 Crear Copia de Seguridad...]        [📥 Restaurar Copia de Seguridad...]  |
+-------------------------------------------------------------------------------+
|  Configuración de Copias Automáticas                                          |
|  Ubicación de guardado:                                                       |
|  [ C:\Users\Usuario\Comparetica_backups                     ] [📁 Examinar...] |
|                                                               [🔄 Restablecer]|
|  Política de Retención:                                                       |
|  Conservar copias durante los últimos: [ 7 ] días                             |
+-------------------------------------------------------------------------------+
```

---

### Operativa Práctica

#### 1. Exportación Manual (`📤 Crear Copia...`)
- Abre el selector de archivos del sistema operativo para guardar un archivo con el formato:
  `comparetica_backup_DD_MM_HH_MM_SS.bak`
- **Uso habitual**: Antes de formatear el ordenador, al migrar de equipo portátil a sobremesa o para guardar un archivo en un almacenamiento externo seguro.

#### 2. Restauración Manual (`📥 Restaurar Copia...`)
- Permite seleccionar un archivo `.bak` previo para volcar toda su información.
- **Protocolo de Seguridad**:
  - Muestra un cuadro de advertencia de confirmación obligatoria explicando que los datos locales actuales se sobrescribirán con el contenido del respaldo.
  - La aplicación se reinicia automáticamente tras la restauración para montar la nueva base de datos en memoria y exigir la Contraseña Maestra de la copia.

#### 3. Copia Automática Programada al Salir
- Cada vez que el usuario pulsa el botón de cerrar la ventana de Comparetica, el runtime de Tauri intercepta el evento de cierre y ejecuta la copia automática en segundo plano antes de finalizar el proceso.

#### 4. Elección del Directorio y Nube Personal
- El botón **Examinar...** permite redirigir la carpeta `Comparetica_backups` a una unidad de red local (NAS) o a carpetas locales sincronizadas con servicios de almacenamiento en la nube (como Google Drive, Microsoft OneDrive, Dropbox o Nextcloud).
- El botón **Restablecer** devuelve la ubicación a la ruta predeterminada en la carpeta de usuario (`Home`).

---

## 2. ⚙️ Arquitectura Interna y Funcionamiento Técnico (Bajo el Capó)

El subsistema de copias de seguridad reside en:
- **Controlador Frontend**: `src/js/views/backup.js`
- **Capa Nativa de Escritorio**: Comandos Tauri en `src-tauri/src/db.rs` y `src-tauri/src/lib.rs`:
  - `export_backup`, `import_backup`, `get_backup_directory`, `setup_backup_directory`, `get_backup_retention`, `set_backup_retention`.

### Estructura del Archivo `.bak` (Contenedor Hermético)

Un archivo `.bak` de Comparetica no es una base de datos SQLite en texto plano. Es un paquete estructurado en formato JSON que encapsula:

```
+───────────────────────────────────────────────────────────────+
|               Archivo de Respaldo .bak Cifrado                |
+───────────────────────────────────────────────────────────────+
| 1. Metadatos de la Bóveda ("vault"):                          |
|    - Salt criptográfico (Argon2id, 16 bytes)                  |
|    - MDK cifrada con Contraseña Maestra (AES-256-GCM)         |
|    - MDK cifrada con Clave de Recuperación (AES-256-GCM)      |
+───────────────────────────────────────────────────────────────+
| 2. Base de Datos SQLite Cifrada en Reposo ("db_enc"):         |
|    - Payload íntegro codificado en Base64 de                  |
|      comparetica.db.enc (cifrado con AES-256-GCM y Nonce 12B) |
+───────────────────────────────────────────────────────────────+
```

Gracias a este empaquetado dual, una copia de seguridad es **100% portable a cualquier otro ordenador** con Comparetica instalado sin depender de archivos de configuración externos.

---

### Diagrama del Ciclo de Auto-Backup y Retención al Cerrar

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant Tauri as Runtime Nativo (Tauri v2)
    participant DB as Backend Rust (src-tauri/src/db.rs)
    participant FS as Sistema de Archivos

    Usuario->>Tauri: Cierra la ventana de la app
    Tauri->>DB: Interceptar on_window_event(CloseRequested)
    DB->>DB: Serializar base de datos SQLite en RAM (rusqlite::serialize)
    DB->>DB: Cifrar bytes en memoria con clave derivada del vault
    DB->>FS: Guardar atómicamente Comparetica_backup_YYYYMMDD_HHMMSS.bak
    DB->>FS: Escanear directorio Comparetica_backups
    Note over DB,FS: Purgar ficheros .bak cuya antigüedad > días retención
    DB-->>Tauri: Copia finalizada con éxito
    Tauri->>Tauri: Destruir clave de memoria RAM y cerrar proceso
```

---

### Escritura Atómica Crash-Resilient (`fs::rename` + `sync_all`)

Para garantizar que un corte de corriente o apagado forzado del equipo a mitad de una copia nunca genere un fichero `.bak` corrompido:
1. El backend de Rust escribe primero el respaldo en un archivo temporal de trabajo con extensión `.tmp`.
2. Ejecuta `std::fs::File::sync_all()` para forzar a la controladora del disco duro a vaciar sus buffers físicos de caché.
3. Ejecuta `std::fs::rename()` para sustituir el nombre de forma **atómica a nivel de sistema de archivos**.
