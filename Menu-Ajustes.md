# ⚙️ Menú: Configuración y Ajustes

El panel tiene nueve pestañas: **Apariencia**, **Consultora**, **Importación CSV**, **Seguridad y Cifrado**, **Actualizaciones**, **Limpieza**, **Parámetros**, **Información Legal** y **Acerca de**.

## 1. Guía del asesor

### Apariencia

Selecciona la paleta de color y el tema claro u oscuro. Estas preferencias se mantienen localmente entre sesiones.

### Consultora y logotipo

Los datos de nombre, dirección y contacto se utilizan en los informes PDF.

1. Selecciona un logo con el botón de archivo o **arrástralo al área del logotipo**.
2. Se admiten **SVG, PNG, JPG, JPEG, WebP y AVIF**.
3. Pulsa **Guardar Datos de Consultora** para aplicar la selección. Arrastrar o seleccionar un archivo prepara el cambio; el logo guardado sigue vigente hasta guardar.

Si el formato no está admitido, se muestra un aviso y se **vacía el campo del archivo**. Si falla la lectura del archivo arrastrado o su guardado nativo, se informa del error y se conserva el logotipo anterior. La opción de eliminar el logo vuelve a la bombilla predeterminada.

La vista previa muestra el logo guardado. El arrastre funciona con archivos del explorador en Tauri y con eventos de archivo del navegador. Soltar una imagen en esta pestaña no activa el importador CSV que está oculto.

### Importación CSV

Asistente en tres pasos para importar clientes y, cuando se mapean fechas de contrato, generar renovaciones asociadas:

1. **Carga**: selecciona o arrastra un `.csv` o `.txt`. El separador puede ser coma, punto y coma o tabulador.
2. **Mapeo y vista previa**: comprueba las asociaciones y las primeras cinco filas. Se normalizan mayúsculas, tildes y signos, se priorizan coincidencias exactas y se distinguen el nombre de empresa y el del agente comercial. Las cabeceras vacías no se asignan automáticamente.
3. **Importación**: elige omitir o actualizar duplicados por CIF/DNI y revisa el resumen de importados, omitidos y errores. La carga se divide en lotes y muestra su progreso.

#### Codificación y formato

- Los archivos seleccionados y arrastrados se leen como **bytes originales**.
- Se intenta UTF-8 estricto. Si no es válido, se solicita confirmación para interpretar los bytes como **Windows-1252** (compatibilidad habitual con archivos descritos como Latin-1).
- La conversión no modifica el archivo original.
- Los campos entre comillas pueden contener separadores, saltos de línea y comillas dobles escapadas (`""`). Se rechaza una comilla sin cerrar con un aviso de formato CSV; no se presenta como un error de codificación.

### Seguridad y Cifrado

Cambia la contraseña maestra indicando la contraseña actual. El backend deriva nuevas claves con Argon2id y vuelve a cifrar la clave de datos (MDK) en `vault.json`. También genera una nueva clave de recuperación `RC-XXXX-XXXX-XXXX-XXXX`, invalidando la anterior, y permite guardar su resguardo PDF. Guarda el nuevo resguardo para futuros accesos.

### Actualizaciones

**Buscar Actualizaciones** consulta el servicio configurado en GitHub mediante el plugin de actualización. Cuando hay una versión y el runtime ofrece esta función, se muestra la opción de descargarla e instalarla. Los cambios de `main` pueden ser posteriores al último instalador: consulta [Cambios recientes](Cambios-recientes).

### Limpieza

Hay acciones para vaciar datos del historial, clientes o tarifas, con las confirmaciones que muestra la interfaz. **Restablecer de fábrica** borra la base, la bóveda, la configuración nativa y los logos; después hay que configurar una contraseña maestra nueva. No conserva la clave de acceso anterior.

### Parámetros

| Parámetro | Valor predeterminado |
| --- | --- |
| Renovaciones críticas | 30 días |
| Renovaciones próximas | 60 días |
| Renovaciones en radar | 90 días |
| Inactividad de clientes nuevos sin contrato | 3 meses |
| Margen tras vencimiento | 30 días |

Consulta [Clientes](Menu-Clientes-LOPD) para las reglas de inactividad y [Renovaciones](Menu-Renovaciones) para las alertas.

### Información Legal y Acerca de

La primera pestaña muestra información de retención y responsabilidades. **Acerca de** muestra las versiones y la licencia de la app. La documentación describe las reglas implementadas; no acredita por sí sola el cumplimiento legal de un tratamiento de datos.

## 2. Arquitectura interna

| Elemento | Implementación |
| --- | --- |
| Controlador de ajustes | `src/js/views/settings.js` |
| Importador | `src/js/csv_importer.js` |
| Arrastre compartido | `src/js/utils/file_drop.js` |
| Lectura nativa de archivos arrastrados | `src-tauri/src/dropped_files.rs` |
| Persistencia de ajustes | `src/js/db.js` y tabla `ajustes` de `src-tauri/src/db.rs` |
| Archivos de logo y configuración | Comandos en `src-tauri/src/lib.rs` |

### Claves reales de la tabla `ajustes`

| Clave | Contenido |
| --- | --- |
| `company_config` | JSON con campos `consultora_*` |
| `company_logo` | URI de datos de la imagen (`data:image/...;base64,...`) |
| `renewal_thresholds` | JSON con `critical`, `warning` y `radar` |
| `client_inactivity_params` | JSON con `mesesNuevo` y `diasVencimiento` |

La tabla está dentro de la base cifrada. **También hay copias de compatibilidad en `localStorage`, datos de consultora en `config.json` y un archivo de logo nativo en la carpeta de la app**. No todos los ajustes ni todas las copias del logo están cifrados.

### Guardado del logo

En **Configuración → Consultora**, el guardado nativo se completa antes de actualizar la URI en SQLite y `localStorage`. El backend valida la extensión y Base64, escribe en un temporal adyacente, sincroniza y sustituye el archivo antes de retirar otros formatos anteriores. Un fallo de validación o sustitución conserva el archivo anterior. La vista previa crea un elemento `img` y asigna su `src`, sin interpolar la URI como HTML.

### Lectura y procesamiento de CSV

`read_text_file` devuelve bytes y solo puede leer archivos CSV/TXT realmente arrastrados a la ventana que solicita la lectura. La ruta se comprueba contra el registro de la última entrega nativa y su ruta canónica. `read_dropped_logo_file` aplica el mismo registro a los formatos de imagen, con una lista de extensiones separada.

El importador consulta `getClientesSchemaColumns`, procesa el CSV y construye el mapeo. `importClientesBatch(rows, updateExisting)` envía los lotes al backend Rust, que utiliza transacciones. La creación posterior de renovaciones utiliza su propio comando de lotes.

### Pruebas relacionadas

- `test/csv_encoding.test.js`, `test/csv_mapping.test.js`, `test/csv_parser.test.js`.
- `test/settings_logo_save.test.js`, `test/settings_logo_drop.test.js`, `test/settings_logo_html.test.js`.
- Pruebas Rust de permisos de archivos arrastrados y de conservación del logo ante errores.
