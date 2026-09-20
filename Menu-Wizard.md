# 🧙 Menú: Asistente de Inicio Rápido (Welcome Wizard)

El **Asistente de Inicio Rápido** (*Welcome Wizard*) es el flujo guiado de bienvenida e inicialización que acompaña al usuario cuando ejecuta Comparetica por primera vez en su equipo. Su objetivo es dejar la aplicación 100% configurada y lista para trabajar en apenas dos pasos sencillos.

---

## 1. 🎯 Visión Funcional (Guía del Asesor)

### ¿Qué valor aporta en el primer arranque?
1. **Puesta en Marcha en Menos de 2 Minutos**: Evita que el asesor tenga que buscar y configurar manualmente los menús de ajustes antes de poder calcular su primera factura.
2. **Personalización Inmediata de Marca**: Recopila desde el primer instante el logotipo y datos de contacto de la consultora, de modo que cualquier estudio generado posteriormente ya incluye el membrete profesional.
3. **Garantía de Seguridad de Datos**: Asegura que el directorio para las copias de seguridad automáticas quede definido y validado antes de almacenar cualquier cliente o contrato.

---

### Flujo Guiado en 2 Pasos

```
  [Paso 1: Identidad Corporativa] ────> [Paso 2: Copias de Seguridad] ────> [Inicio Inmediato 🚀]
```

#### Paso 1: Datos de tu Consultora Energética
- **Nombre de la Consultora**: Razón social de la agencia o nombre comercial del asesor independiente (Obligatorio).
- **Logotipo de la Empresa**: Selector de archivo de imagen (soporta formatos `.png`, `.jpg`, `.svg`, `.webp`, `.avif`). Se redimensiona y optimiza para encabezar los reportes PDF.
- **Sede Física**: Calle, número, código postal, localidad y provincia.
- **Canales de Comunicación**:
  - Página Web corporativa (ej. `https://miagencia.com`).
  - Correo electrónico de contacto (con validación de formato).
  - Teléfono directo (con validación de 9 a 15 dígitos).

#### Paso 2: Ubicación de Copias de Seguridad
- Muestra la ruta predeterminada creada en la carpeta de usuario:
  `C:\Users\<Usuario>\Comparetica_backups`
- **Botón "📁 Examinar..."**: Permite seleccionar una ubicación alternativa (por ejemplo, una carpeta en OneDrive, Google Drive o un disco duro secundario).
- **Botón "Finalizar Configuración 🚀"**: Aplica los cambios, cierra el asistente y abre la pantalla principal de Comparetica.

---

## 2. ⚙️ Arquitectura Interna y Funcionamiento Técnico (Bajo el Capó)

El asistente reside en:
- **Controlador de Vista**: `src/js/views/wizard.js`
- **Plantilla HTML**: Diálogo `#dialog-welcome-wizard` en `src/index.html`
- **Persistencia Nativa**: Métodos `saveCompanyConfig`, `saveCompanyLogo` en `src/js/db.js` y comando `setup_backup_directory` en `src-tauri/src/db.rs`

### Diagrama de Secuencia de Inicialización

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant App as src/js/app.js
    participant Wizard as src/js/views/wizard.js
    participant DB as SQLite Cifrado (ajustes)
    participant Agents as src/js/views/agents.js

    App->>Wizard: initWizard()
    Wizard->>Wizard: Comprobar flag first_run_completed
    
    alt Primer arranque (flag no existe)
        Wizard->>Usuario: Abrir #dialog-welcome-wizard (Paso 1)
        Usuario->>Wizard: Rellena datos consultora y logotipo -> Clic "Siguiente"
        Wizard->>Wizard: Validar regex de email y teléfono
        Wizard->>Usuario: Mostrar Paso 2 (Ruta de Backups)
        Usuario->>Wizard: Confirma ruta -> Clic "Finalizar Configuración"
        Wizard->>DB: saveCompanyConfig(datos)
        Wizard->>DB: saveCompanyLogo(base64)
        Wizard->>DB: setAjuste('first_run_completed', 'true')
        Wizard->>Wizard: Cerrar modal con fadeout
        Wizard->>Agents: ensureInitialAgentFlow() (Verificar agente comercial)
    else Ya configurado previamente
        Wizard->>Agents: ensureInitialAgentFlow() directamente
    end
```

---

### Encadenamiento con la Configuración de Agentes

Una vez completado el Wizard de bienvenida:
- La aplicación enlaza de forma secuencial y sin solapamientos visuales con `ensureInitialAgentFlow()`:
  - Si aún no existe ningún comercial en la base de datos, se despliega el diálogo para dar de alta al **Comercial Principal**, dejando el entorno completamente listo para operar.
