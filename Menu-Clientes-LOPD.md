# 👥 Menú: Cartera de Clientes y Bloqueo de Datos

El módulo administra titulares, agentes responsables y puntos de suministro. También incorpora estados de inactividad y bloqueo y un certificado PDF generado por la app. Esta guía describe sus reglas implementadas; la aplicación y su documentación no acreditan por sí solas el cumplimiento legal de un tratamiento de datos.

## 1. Guía del asesor

### Ficha de cliente

La ficha permite introducir **nombre de empresa o particular**, **CIF/DNI**, **representante**, **email**, **agente comercial** y los puntos de suministro. Nombre, CIF/DNI y agente son obligatorios. No hay campos independientes de tipo de persona, teléfono o dirección postal del cliente en este formulario.

Para crear un cliente hay que indicar al menos un CUPS válido. Cada punto incluye código CUPS, alias o ubicación y tipo de energía **Luz** o **Gas**. Un cliente con ambos suministros registra dos puntos distintos. Los clientes antiguos sin CUPS muestran una advertencia para completar la ficha.

El CUPS se normaliza y valida con `src/js/utils/validators.js`. La clasificación visual **Real / Potencial** se calcula a partir de comparativas aceptadas; no es un campo editable llamado `tipo_cliente` en la tabla.

### Tabla y filtros

- Búsqueda por nombre, CIF/DNI o CUPS.
- Filtros de **Estado** y **Agente Comercial** en sus respectivas cabeceras de columna.
- Paginación de 25 clientes.
- Acciones de edición, cambio de estado, bloqueo y borrado según el estado y las restricciones que muestra la interfaz.

### Estados

| Estado | Uso | Comparador |
| --- | --- | --- |
| Activo | Cliente vigente o potencial reciente | Disponible |
| Inactivo | Cliente pausado o clasificado por las reglas de inactividad | Excluido hasta reactivarlo |
| Bloqueado | Datos bloqueados, con fecha de bloqueo y fecha prevista de retención | Excluido |

El estado bloqueado no se modifica por la sincronización automática. La fila permite consultar o descargar el certificado de bloqueo; no se trata como un cliente activo para nuevas comparativas o llamadas desde el radar.

### Inactividad automática

Se evalúa al cargar la vista de clientes con los parámetros de **Configuración → Parámetros**:

1. **Con renovaciones registradas**: sigue activo si al menos una está vigente o dentro del margen de gracia. Si todas lo han superado, solo pasa a inactivo cuando tampoco hay comparativas recientes dentro de ese margen.
2. **Sin renovaciones, pero con comparativas aceptadas**: se toma la fecha de la última aceptada y se compara con **365 días más el margen de gracia**.
3. **Sin renovaciones ni comparativas aceptadas**: se compara la fecha de alta con **meses de cortesía × 30 días**.

Los valores predeterminados son **3 meses** y **30 días**. Un contrato vigente basta para mantener activo a un cliente con varios suministros.

### Bloqueo y certificado PDF

El diálogo de bloqueo presenta información sobre retención y solicita confirmación expresa. La app guarda `bloqueado_en` y `bloqueado_hasta`, calculando un plazo de seis años para el bloqueo.

El certificado incorpora los datos del titular, la consultora y las fechas de bloqueo y retención. Se genera en memoria y el usuario elige dónde guardar el PDF. Si cancela el selector no se crea el documento. El PDF exportado es un archivo legible; no forma parte del cifrado de la base.

## 2. Arquitectura interna

| Elemento | Implementación |
| --- | --- |
| Vista | `src/js/views/clients.js` |
| Consultas, estados e inactividad | `getClientesPaginated`, `updateClienteEstado`, `syncClientesEstadoAutomatico` en `src/js/db.js` |
| Certificado | `generateLopdCertificatePdf` en `src/js/pdf.js` |
| Esquema y migraciones | `src-tauri/src/db.rs` |

### Modelo de datos

`clientes` contiene `id`, `nombre_empresa`, `cif` único, `representante`, `cups` antiguo, `email`, `agente_id`, `estado`, `bloqueado_en`, `bloqueado_hasta` y `creado_en`.

`puntos_suministro` contiene `id`, `cliente_id`, `cups`, `direccion_alias`, `tipo_energia`, `notas` y `creado_en`. El backend migra los CUPS antiguos de `clientes` a esta tabla si aún no existen.

`renovaciones.cliente_id` vincula los contratos al cliente. En cambio, las consultas actuales de comparativas utilizadas para la clasificación e inactividad asocian registros por `cliente_nombre`; no existe una clave foránea `comparativas.cliente_id`.

### Parámetros

`getClientInactivityParams` y `saveClientInactivityParams` usan la clave **`client_inactivity_params`** en `ajustes`, con `mesesNuevo` y `diasVencimiento`. Los nombres anteriores se admiten como propiedades de compatibilidad, no como dos claves independientes de la tabla.

### Exportación del certificado

`generateLopdCertificatePdf` crea el documento con jsPDF, obtiene Base64 y llama:

```javascript
await invoke('save_pdf', { filename, base64Data: pdfBase64 });
```

El comando de `src-tauri/src/lib.rs` decodifica los bytes y abre el selector nativo. En un entorno de navegador se utiliza la descarga de jsPDF.

### Pruebas relacionadas

`test/client_lifecycle.test.js` cubre parámetros, estados, fechas de bloqueo, reglas de inactividad, exclusión del comparador y generación del certificado. `test/settings_dom.test.js` verifica los controles de filtros y la presentación de sus desplegables.
