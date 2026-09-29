# 📝 Cambios recientes documentados

Revisión de la wiki realizada el **30 de septiembre de 2026** contra [`main` en `3a83f82`](https://github.com/MrTech0/Comparetica/commit/3a83f82). Se recogen los cambios relevantes posteriores a la revisión de la wiki del 21 de septiembre.

**Alcance de versión:** `package.json`, `Cargo.toml` y `tauri.conf.json` siguen indicando **0.3.0**. Este registro documenta el código de `main`; no anuncia una nueva versión ni garantiza que todos estos cambios estén en el último instalador publicado.

## 29 y 30 de septiembre: correcciones de la auditoría

| Área | Cambio | Documentación / referencia |
| --- | --- | --- |
| Copias de seguridad | Contraseña de la copia y validación de bóveda, cifrado e integridad antes de sustituir los datos; recuperación de restauraciones interrumpidas | [Copias](Menu-Backups), [5f7041a](https://github.com/MrTech0/Comparetica/commit/5f7041a) |
| Renovaciones | Navegación mes a mes sin saltos al partir de los días 29–31; presentación de valores almacenados como texto | [Renovaciones](Menu-Renovaciones), [a368535](https://github.com/MrTech0/Comparetica/commit/a368535), [aabfcd3](https://github.com/MrTech0/Comparetica/commit/aabfcd3) |
| Inicio | «No disponible» si falta el indicador mayorista; se elimina la estimación basada en el PVPC | [Inicio](Menu-Inicio-Precios-del-Dia), [7d6eb9e](https://github.com/MrTech0/Comparetica/commit/7d6eb9e) |
| CSV: codificación | Los archivos seleccionados y arrastrados conservan sus bytes; UTF-8 y conversión confirmada de Windows-1252 | [Ajustes](Menu-Ajustes), [ce4607a](https://github.com/MrTech0/Comparetica/commit/ce4607a) |
| CSV: columnas | Distinción de empresa y agente, prioridad de coincidencias exactas y omisión de cabeceras vacías en el mapeo automático | [Ajustes](Menu-Ajustes), [a2f9e91](https://github.com/MrTech0/Comparetica/commit/a2f9e91) |
| CSV: formato | Campos entre comillas con separadores, comillas escapadas y saltos de línea; aviso específico de comillas sin cerrar | [Ajustes](Menu-Ajustes), [11c95e7](https://github.com/MrTech0/Comparetica/commit/11c95e7) |
| Lectura nativa | Permisos limitados a los archivos realmente arrastrados a cada ventana; tipos separados para CSV/TXT y logos | [IPC](Arquitectura-IPC-Eventos), [4b342e2](https://github.com/MrTech0/Comparetica/commit/4b342e2), [3a83f82](https://github.com/MrTech0/Comparetica/commit/3a83f82) |
| Logotipo | Conservación del logo anterior ante errores, limpieza inmediata de archivos de formato no admitido y arrastre en Configuración → Consultora | [Ajustes](Menu-Ajustes), [96253db](https://github.com/MrTech0/Comparetica/commit/96253db), [d8b801f](https://github.com/MrTech0/Comparetica/commit/d8b801f), [3a83f82](https://github.com/MrTech0/Comparetica/commit/3a83f82) |
| Presentación segura | Avisos y rutas de PDF de autenticación como texto, y vista previa de logo mediante un elemento `img` | [Seguridad](Arquitectura-Seguridad), [4a3655d](https://github.com/MrTech0/Comparetica/commit/4a3655d), [89c339a](https://github.com/MrTech0/Comparetica/commit/89c339a) |
| Repositorio | README sincronizado con la estructura real; exclusión de binarios generados y caché local de pnpm | [Desarrollo](Desarrollo-y-pruebas), [147fc56](https://github.com/MrTech0/Comparetica/commit/147fc56), [1003b4e](https://github.com/MrTech0/Comparetica/commit/1003b4e) |

## 24 de septiembre: interfaz y desarrollo

- **Asistente inicial unificado en tres pasos**: consultora, copias de seguridad y comercial principal; ajustes de parámetros de inactividad y capas visuales. [Asistente](Menu-Wizard), [178d83e](https://github.com/MrTech0/Comparetica/commit/178d83e).
- **Historial**: filtros de estado, contrato y cobro en las cabeceras; ordenación por fecha y ahorro; contrato editable solo en comparativas aceptadas y bloqueado al firmarse y activarse; actualización de tabla al guardar o cancelar la renovación. [Historial](Menu-Historial), [a8a12db](https://github.com/MrTech0/Comparetica/commit/a8a12db).
- **Clientes**: filtro de agente en su cabecera y corrección de los desplegables de estado. [Clientes](Menu-Clientes-LOPD), [a31ef26](https://github.com/MrTech0/Comparetica/commit/a31ef26).
- **Agentes**: ordenación por número de clientes asignados e indicador de dirección. [Agentes](Menu-Agentes), [8da1e0b](https://github.com/MrTech0/Comparetica/commit/8da1e0b).
- **Reinicio de la app**: rutina nativa de relanzamiento en producción y recarga de la interfaz en desarrollo para los flujos que requieren reiniciar. [Copias](Menu-Backups), [2c0ab59](https://github.com/MrTech0/Comparetica/commit/2c0ab59).
- **Preparación de Windows**: script de instalación del entorno de desarrollo. [Desarrollo](Desarrollo-y-pruebas), [b3d51dc](https://github.com/MrTech0/Comparetica/commit/b3d51dc).

## Correcciones de esta documentación

Además de incorporar esos cambios, se han corregido descripciones que no correspondían al código: sales de 32 bytes, claves reales de `ajustes`, límites del cifrado, escritura directa de los `.bak`, eliminación de la bóveda al restablecer de fábrica, campos reales de clientes y filtros de tarifas por fecha de alta.
