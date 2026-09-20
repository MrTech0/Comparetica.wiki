# 🛡️ Arquitectura: Seguridad Zero-Plaintext y Almacén Cifrado (Vault)

La seguridad y la confidencialidad de los datos de clientes y facturas energéticas constituyen uno de los pilares angulares de Comparetica. La aplicación implementa el principio estricto de **Cero Ficheros Planos (*Zero-Plaintext Compliance*)**: en ningún momento de la ejecución o reposo se almacenan bases de datos SQLite en texto plano ni temporales desprotegidos en el sistema de archivos del usuario.

---

## 1. 🔐 Criptografía y Gestión de Claves

Comparetica emplea estándares criptográficos modernos de grado militar para proteger los datos en reposo:

```
+───────────────────────────────────────────────────────────────────────────────+
|                        Esquema Criptográfico del Vault                        |
+───────────────────────────────────────────────────────────────────────────────+
|  Contraseña Maestra              Clave de Emergencia (RC-XXXX-XXXX-XXXX-XXXX) |
|         │                                       │                             |
|         ▼                                       ▼                             |
|    [Argon2id]                              [Argon2id]                         |
|   (Salt 16B, 64MB)                        (Salt 16B, 64MB)                    |
|         │                                       │                             |
|         ▼                                       ▼                             |
|  Clave Derivada (Pass)                   Clave Derivada (Recovery)            |
|         │                                       │                             |
|         ▼                                       ▼                             |
|  [AES-256-GCM / Nonce 12B]              [AES-256-GCM / Nonce 12B]             |
|         │                                       │                             |
|         └───────────────┬───────────────────────┘                             |
|                         ▼                                                     |
|           Master Data Key (MDK - 256 bits)                                    |
|                         │                                                     |
|                         ▼                                                     |
|         [Cifrado / Descifrado de la BD SQLite]                                |
|                         │                                                     |
|                         ▼                                                     |
|               comparetica.db.enc (En disco)                                   |
+───────────────────────────────────────────────────────────────────────────────+
```

### Derivación de Claves con Argon2id
Para blindar las contraseñas contra ataques de fuerza bruta mediante GPUs o clústeres ASIC, Comparetica utiliza **Argon2id** (ganador del *Password Hashing Competition*):
- **Parámetros de Derivación**:
  - Algoritmo: `Algorithm::Argon2id`, Versión `0x13`.
  - Coste de Memoria (*Memory Cost*): **65.536 KB (64 MB)**.
  - Iteraciones en Tiempo (*Time Cost*): **3 rondas**.
  - Hilos en Paralelo (*Parallelism*): **1 hilo**.
  - Salida: Clave simétrica de **256 bits (32 bytes)**.
- **Sales Aleatorias**: Cada instalación genera sales criptográficas independientes de 16 bytes mediante `rand::thread_rng()` para la contraseña y para la clave de recuperación.

---

### Bóveda de Claves Dual (MDK - Master Data Key)
En lugar de cifrar directamente la base de datos con la clave derivada de la contraseña del usuario:
1. El backend genera una **Master Data Key (MDK)** aleatoria de 256 bits (`[u8; 32]`).
2. La MDK se cifra dos veces y se guarda en el archivo de control `vault.json`:
   - `encrypted_mdk_password`: Cifrada con la clave de la Contraseña Maestra.
   - `encrypted_mdk_recovery`: Cifrada con la clave de la Clave de Recuperación de Emergencia.
3. **Ventajas de este diseño**:
   - **Recuperación Garantizada**: Si el usuario olvida su contraseña, la Clave de Emergencia permite descifrar la misma MDK y restaurar el acceso sin perder ningún dato.
   - **Cambio de Contraseña Instantáneo**: Al cambiar la contraseña en Ajustes, **no es necesario re-encriptar toda la base de datos** (que podría ocupar cientos de megabytes); únicamente se re-encripta la MDK con la nueva contraseña.

---

### Clave de Emergencia No Ambigua
La clave de recuperación se genera con un formato de 16 caracteres agrupados en bloques de 4:
`RC-XXXX-XXXX-XXXX-XXXX`
Utiliza exclusivamente el alfabeto:
`2345679ACDEFGHJKMNPQRSTVWXYZ`
Se han eliminado deliberadamente los caracteres visualmente ambiguos (`0`, `O`, `1`, `I`, `l`, `8`, `B`) para evitar errores humanos si el usuario la anota en papel o la imprime en el resguardo PDF.

---

## 2. 🧠 SQLite 100% en Memoria RAM (`serialize` / `deserialize`)

La mayoría de aplicaciones de escritorio descifran la base de datos escribiendo un archivo temporal `.sqlite` o `.db` en la carpeta `AppData` o `/tmp`. Si el sistema operativo se bloquea o un software malicioso inspecciona el disco, esos datos quedan expuestos.

Comparetica elimina este vector mediante **manipulación exclusiva en memoria RAM**:

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant Tauri as Runtime Nativo (Tauri/Rust)
    participant RAM as Memoria Volátil (RAM)
    participant Disco as Almacenamiento (Disco Duro)

    Usuario->>Tauri: Introduce Contraseña Maestra
    Tauri->>Disco: Leer vault.json y comparetica.db.enc
    Tauri->>Tauri: Derivar clave con Argon2id y descifrar MDK
    Tauri->>Tauri: Descifrar bytes de la BD (AES-256-GCM)
    Tauri->>RAM: rusqlite::Connection::deserialize(&bytes)
    Note over RAM: Base de datos viva 100% en memoria
    
    Usuario->>Tauri: Realiza operaciones (CRUD clientes, tarifas, etc.)
    Tauri->>RAM: Consultas SQL en memoria (Ultra-rápido, ~0.1ms)
    
    Usuario->>Tauri: Guardar cambios o cerrar app
    Tauri->>RAM: rusqlite::Connection::serialize()
    Tauri->>Tauri: Cifrar bytes serializados con MDK (AES-256-GCM)
    Tauri->>Disco: Escritura atómica en comparetica.db.enc
```

- **En memoria**: La conexión de `rusqlite` se abre como `:memory:` y se puebla mediante `conn.deserialize()`.
- **En disco**: Solo existe el archivo binario cifrado `comparetica.db.enc`.
- **Al apagar**: La memoria RAM se libera automáticamente y la clave de descifrado se destruye.

---

## 3. 💥 Persistencia Atómica Crash-Resilient (`fs::rename` + `sync_all`)

Para impedir que una caída del sistema, corte eléctrico o reinicio forzado corrompa la base de datos durante la escritura:
1. El backend serializa y cifra en un archivo provisional `comparetica.db.enc.tmp`.
2. Se ejecuta `File::sync_all()` para obligar físicamente al sistema operativo y a la caché de la controladora SSD a vaciar los bytes en disco.
3. Se invoca `fs::rename()`:
   - En Windows (NTFS) y Linux/macOS, la operación de renombrado sobre un fichero existente es **atómica**.
   - En ningún momento existe una ventana temporal donde el archivo principal quede a medio escribir o dañado.

---

## 4. 🌐 Content Security Policy (CSP) Estricta

El archivo de configuración de Tauri (`src-tauri/tauri.conf.json`) aplica una política CSP reforzada en el WebView:

```json
"csp": "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; connect-src 'self' https://apidatos.ree.es https://raw.githubusercontent.com https://github.com; img-src 'self' data: asset:; frame-src 'self' blob:;"
```

- **Restricción de Red (`connect-src`)**: La aplicación solo tiene permitido conectarse a la API oficial de Red Eléctrica (`apidatos.ree.es`) y a los endpoints de actualización de GitHub. Cualquier intento de exfiltración de datos a servidores externos no autorizados es bloqueado automáticamente por el motor del navegador.
- **Aislamiento de Scripts (`default-src 'self'`)**: Prohíbe la carga o inyección de scripts externos mediante CDNs o enlaces de terceros.

---

## 5. 🔏 Firma Digital de Actualizaciones (Minisign)

Comparetica integra el plugin nativo `tauri-plugin-updater` protegido con firma criptográfica mediante clave pública **Minisign**:
- Cada nueva versión publicada en GitHub debe estar firmada con la clave privada del autor.
- Antes de aplicar cualquier actualización, el runtime de Tauri verifica la firma digital del ejecutable.
- Si el archivo binario o los servidores de GitHub fuesen manipulados, el sistema rechaza la actualización protegiendo la integridad del equipo del usuario.
