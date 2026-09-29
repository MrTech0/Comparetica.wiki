# 💾 Menú: Copias de Seguridad Cifradas

Las copias permiten trasladar o recuperar la base de datos local de Comparetica. Esta página describe el código de `main`; consulta [Cambios recientes](Cambios-recientes) para distinguirlo de los instaladores publicados.

## 1. Guía del asesor

### Crear una copia manual

1. Abre **Copia de Seguridad** y pulsa **Crear Copia...**.
2. Elige dónde guardar el archivo. El nombre propuesto es `comparetica_backup_DD_MM_HH_MM_SS.bak`.
3. Conserva la contraseña maestra correspondiente a esa copia. Cambiar después la contraseña de la app no modifica los respaldos anteriores.

El respaldo contiene la base cifrada y su bóveda de claves. Los datos de consultora y el logotipo guardados en la tabla `ajustes` viajan dentro de la base; no incluye todos los archivos de la carpeta de la aplicación, las preferencias del navegador ni `config.json`.

### Restaurar una copia cifrada

1. Pulsa **Restaurar Copia...** y confirma la sustitución de los datos actuales.
2. Introduce **la contraseña maestra de la copia**, que puede ser distinta de la contraseña actual.
3. Selecciona el archivo `.bak`.
4. La app comprueba la bóveda, descifra la base y ejecuta `PRAGMA integrity_check` **antes de sustituir los archivos actuales**.

Una contraseña incorrecta, una bóveda inválida o una base dañada hacen que la restauración se rechace conservando los datos anteriores. Si es válida, se instala la pareja base/bóveda y se cierra la sesión de base de datos en memoria. La app de producción se reinicia; en desarrollo se recarga la interfaz y se vuelve a iniciar sesión con la contraseña de la copia.

### Importar una base SQLite antigua

También se admiten archivos `.db` sin cifrar. Deja vacío el campo de contraseña de la copia:

- **Sesión desbloqueada**: se importa en memoria y se guarda cifrada con la clave de la sesión actual.
- **Primer uso, sin bóveda**: se guarda una base local antigua pendiente de cifrar al configurar la contraseña maestra.
- **Bóveda configurada pero bloqueada**: hay que desbloquear la app antes de importar una base sin cifrar.

El archivo original elegido por el usuario no se elimina. El selector también admite `.zip`, pero el código no descomprime archivos ZIP: reconoce el contenido JSON de una copia cifrada o la cabecera SQLite, independientemente de la extensión.

### Copias automáticas y retención

- Al solicitar el cierre de la ventana de escritorio, `perform_auto_backup` intenta crear `comparetica_auto_backup_DD_MM_HH_MM_SS.bak` a partir de la base cifrada y la bóveda existentes.
- La carpeta predeterminada es `Comparetica_backups` dentro del directorio personal. **Examinar...** permite elegir una carpeta contenedora y **Restablecer** vuelve a la ubicación predeterminada.
- La retención predeterminada es de **7 días**. La limpieza por antigüedad se aplica a copias automáticas `.bak` y `.db` con el prefijo esperado; las copias manuales no se purgan con esta regla.
- El cierre forzado, la falta de archivos cifrados o un error de escritura pueden impedir una copia. No es una tarea programada que se ejecute con la app cerrada.

## 2. Arquitectura interna

| Elemento | Implementación |
| --- | --- |
| Interfaz | `src/js/views/backup.js` y `src/js/auth.js` para restauración durante el primer acceso |
| Contraseña de la copia | `showBackupPasswordPrompt` en `src/js/ui.js` |
| Exportación, selección de archivos y copia al cerrar | `src-tauri/src/lib.rs` |
| Validación, instalación y recuperación de restauraciones | `src-tauri/src/db.rs` |

### Formato del respaldo

El `.bak` es un contenedor JSON con dos campos:

- `db_enc`: bytes de `comparetica.db.enc` codificados en Base64. El cifrado es AES-256-GCM con nonce de 12 bytes.
- `vault`: objeto de `vault.json`, con el estado de inicialización, las sales de contraseña y recuperación de **32 bytes** y las dos copias cifradas de la clave de datos (MDK).

Base64 es una codificación; la confidencialidad del contenido de la base procede del cifrado. El contenedor y los metadatos de la bóveda no se cifran como un único archivo adicional.

### Restauración y recuperación tras una interrupción

`restore_encrypted_backup` valida el respaldo, prepara archivos `.restore-new`, conserva los originales como `.restore-old` y escribe el registro `restore-in-progress.json`. Después sustituye la base y la bóveda. Si falla la instalación, intenta recuperar los originales; si el proceso se interrumpe, `recover_interrupted_restore` los recupera al arrancar.

### Alcance de la escritura atómica

La persistencia de **la base cifrada** usa un temporal sincronizado y `fs::rename`. Las exportaciones `.bak` manuales y automáticas usan actualmente `std::fs::write`, sin ese protocolo de sustitución. La protección de la base no implica que una copia `.bak` quede garantizada ante un corte durante su escritura. La validación al restaurar permite rechazar copias dañadas.

### Pruebas relacionadas

Las pruebas Rust de `db.rs` cubren contraseña incorrecta, contenido alterado, metadatos de recuperación incompletos, restauraciones válidas y recuperación de una instalación interrumpida. Las pruebas JavaScript de `test/ipc_and_ui.test.js` cubren la introducción, cancelación y limpieza de la contraseña de la copia.
