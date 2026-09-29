# 🧙 Menú: Asistente de Inicio Rápido

El asistente de bienvenida configura la consultora, la carpeta de copias y el comercial principal en **tres pasos**. Se muestra en el primer inicio, después de configurar y desbloquear la bóveda, cuando no está marcado `first_run_completed`.

## 1. Guía del asesor

### Paso 1: Datos de la consultora

- Nombre obligatorio, dirección, web, email y teléfono.
- Selector de logotipo en SVG, PNG, JPG/JPEG, WebP o AVIF.
- Validación del email y del teléfono si se rellenan.

Pulsa **Siguiente** para avanzar. El logotipo de este asistente se selecciona mediante el campo de archivo; el arrastre documentado en [Ajustes](Menu-Ajustes) corresponde a **Configuración → Consultora**.

### Paso 2: Ubicación de copias de seguridad

La ubicación predeterminada es `Comparetica_backups` dentro de la carpeta personal. **Examinar...** selecciona una carpeta contenedora alternativa. Puedes volver al paso anterior o pulsar **Siguiente: Comercial Principal**.

### Paso 3: Comercial principal

Introduce el nombre obligatorio del comercial y, opcionalmente, su teléfono y email. Pulsa **Finalizar** para guardar la configuración y crear el agente. Los clientes que no tengan agente asignado se vinculan al comercial creado.

## 2. Arquitectura interna

| Elemento | Implementación |
| --- | --- |
| Controlador | `src/js/views/wizard.js` |
| Interfaz | `#dialog-welcome-wizard`, `#wizard-step-1`, `#wizard-step-2`, `#wizard-step-3` en `src/index.html` |
| Consultora y logo | `saveCompanyConfig`, `saveCompanyLogo` en `src/js/db.js`; comandos de archivos en `src-tauri/src/lib.rs` |
| Directorio | `setup_backup_directory` en `src-tauri/src/lib.rs` |
| Agente | `addAgente` y `reassignAgenteClientes` en `src/js/db.js` |
| Fin del primer inicio | `localStorage.first_run_completed` |

```mermaid
flowchart LR
    A[Consultora] --> B[Copias de seguridad]
    B --> C[Comercial principal]
    C --> D[Guardar y finalizar]
```

Al finalizar, el controlador guarda los datos de consultora, configura la carpeta de copias, guarda el logo si se eligió y registra al comercial. También existe `ensureInitialAgentFlow` en `agents.js` para instalaciones ya configuradas que aún no tengan agentes.

`test/wizard_steps.test.js` verifica la estructura de los tres pasos, sus controles de navegación y el indicador **Paso 1 de 3**.
