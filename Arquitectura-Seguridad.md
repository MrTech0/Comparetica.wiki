# 🛡️ Arquitectura: Seguridad y Bóveda Cifrada

La base de datos de Comparetica se mantiene en memoria durante la sesión y se cifra al persistirla. Esta página describe las protecciones y su alcance real en el código de `main`.

## 1. Criptografía y claves

La implementación reside en `src-tauri/src/db.rs`.

| Elemento | Implementación |
| --- | --- |
| Cifrado de datos y de la MDK | AES-256-GCM |
| Nonce aleatorio | 12 bytes por cifrado |
| Clave de datos (MDK) | 32 bytes aleatorios |
| Derivación | Argon2id, versión 0x13 |
| Coste de memoria | 65.536 KiB (64 MiB) |
| Iteraciones / paralelismo | 3 / 1 |
| Clave derivada | 32 bytes |
| Sales independientes de contraseña y recuperación | 32 bytes cada una |

La MDK se cifra dos veces: con la clave derivada de la contraseña maestra y con la clave derivada de recuperación. `vault.json` contiene `is_initialized`, `salt_password`, `salt_recovery`, `encrypted_mdk_password` y `encrypted_mdk_recovery`.

Cambiar la contraseña o recuperar el acceso vuelve a cifrar la MDK y emite una nueva clave de recuperación. No hace falta cambiar la MDK ni volver a cifrar toda la base con una clave de datos distinta. Las copias anteriores conservan su bóveda y sus credenciales anteriores.

La clave de recuperación tiene el formato `RC-XXXX-XXXX-XXXX-XXXX` y utiliza el alfabeto `2345679ACDEFGHJKMNPQRSTVWXYZ`.

## 2. SQLite en memoria y persistencia

`DbState` contiene una conexión `rusqlite` en memoria y la MDK de la sesión. Los comandos de base de datos acceden a este estado mediante `Arc<Mutex<DbState>>`.

1. Al iniciar sesión se lee la bóveda, se deriva la clave y se recupera la MDK.
2. Se leen y descifran los bytes de `comparetica.db.enc`.
3. `deserialize` abre la base en memoria; las consultas y escrituras se realizan sobre esa conexión.
4. `persist_db` serializa la base, cifra los bytes y escribe `comparetica.db.enc.tmp`.
5. Tras `File::sync_all()`, `fs::rename` sustituye el archivo principal. Si falla la sustitución, se elimina el temporal y se devuelve un error.

Este protocolo evita escribir directamente una base parcialmente actualizada sobre el archivo principal. No es una garantía general para todos los archivos de la aplicación.

## 3. Qué está cifrado y qué no

- **Cifrado en reposo**: el contenido de `comparetica.db.enc`, incluida la tabla `ajustes`; el campo `db_enc` de las copias `.bak`.
- **Metadatos sin cifrado adicional**: `vault.json` y el objeto `vault` del respaldo. Las copias de la MDK que contienen sí están cifradas.
- **Fuera de la base cifrada**: `config.json`, el archivo nativo del logo y las copias de compatibilidad de datos de consultora, logo y preferencias en `localStorage`.
- **Archivos elegidos por el usuario**: los PDF exportados y los CSV o bases antiguas originales no quedan cifrados por este sistema.
- **Migración antigua**: si se importa una base SQLite antes de configurar la bóveda, puede existir `comparetica.db` sin cifrar hasta completar la configuración. Con la sesión desbloqueada, la importación antigua se hace en memoria.

Al cerrar el proceso se liberan la conexión y la memoria de la sesión; el código no implementa un borrado verificable de todas las copias de claves en RAM. Por tanto, no se afirma que toda la aplicación sea «Zero-Plaintext» ni que la liberación normal de memoria equivalga a una destrucción criptográfica de claves.

## 4. Restauración comprobada

Antes de instalar una copia cifrada, `validate_encrypted_backup` comprueba la bóveda y sus datos de recuperación, utiliza la contraseña de la copia para recuperar la MDK, autentica el cifrado de la base y comprueba su cabecera SQLite e integridad.

Una copia inválida se rechaza antes de sobrescribir los datos. La instalación conserva los originales y utiliza un registro para recuperarlos si falla o se interrumpe. Consulta [Copias de seguridad](Menu-Backups) para el flujo y para los límites de la escritura de archivos `.bak`.

## 5. Lectura de archivos y presentación segura

`src-tauri/src/dropped_files.rs` limita la lectura nativa de CSV/TXT e imágenes a archivos realmente arrastrados a la ventana receptora. Comprueba el tipo solicitado y la ruta canónica; no autoriza rutas arbitrarias ni archivos vecinos.

Las correcciones recientes muestran como texto los valores almacenados de renovaciones y los avisos/rutas de autenticación. La vista previa del logo crea un elemento `img` y asigna su `src`. Son protecciones de esos puntos concretos de presentación, no una afirmación de que todos los usos de HTML dinámico hayan desaparecido.

## 6. CSP y actualizaciones

La política de `src-tauri/tauri.conf.json` es:

```text
default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; connect-src 'self' https://apidatos.ree.es https://raw.githubusercontent.com https://github.com; img-src 'self' data: asset:; frame-src 'self' blob:;
```

Limita los destinos de conexión y la carga de recursos, pero mantiene `unsafe-inline` para scripts y estilos. No debe describirse como una eliminación completa del riesgo de inyección.

El plugin `tauri-plugin-updater` está configurado con una clave pública y el manifiesto `updates/latest.json`. Los artefactos de actualización requieren la firma correspondiente. Esta firma de actualización es distinta de la firma de código de un instalador en Windows; no implica que SmartScreen reconozca al editor.

## 7. Verificación

Las pruebas Rust cubren cifrado, persistencia, cambios de contraseña, recuperación, restauraciones y permisos de archivos arrastrados. Las pruebas de JavaScript verifican los flujos de avisos, logos y renovaciones mencionados. Los comandos para ejecutarlas están en [Desarrollo y pruebas](Desarrollo-y-pruebas).
