# 🛠️ Desarrollo, estructura y pruebas

Esta página describe el entorno y los comandos del repositorio. Para instalar la app como usuario, consulta los [lanzamientos publicados](https://github.com/MrTech0/Comparetica/releases); preparar el entorno de desarrollo es un proceso distinto.

## Preparación en Windows

Desde la raíz del repositorio, el script incluido prepara Git, Node.js, pnpm, WebView2, las herramientas C++ de Visual Studio y Rust con la toolchain MSVC. También instala dependencias y configura los hooks locales. Solicita elevación cuando la necesita:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\setup-windows.ps1
```

Para una configuración manual, consulta el [README](https://github.com/MrTech0/Comparetica/blob/main/README.md). Después instala las dependencias:

```powershell
pnpm install
```

## Desarrollo y comprobaciones

Abre la app de escritorio en desarrollo:

```powershell
pnpm tauri dev
```

El frontend está en `src/` y utiliza módulos JavaScript sin un proceso separado de empaquetado web. Los cambios del frontend se comprueban en la app de desarrollo; modificar Rust puede requerir que Tauri vuelva a compilar el backend.

Ejecuta las pruebas desde la raíz del proyecto:

```powershell
pnpm test
# Alternativa equivalente:
node --test

cargo test --manifest-path src-tauri/Cargo.toml
```

Las pruebas JavaScript cubren cálculo, estados de clientes, IPC, interfaz, CSV, calendario y logos. Las de Rust verifican cifrado, persistencia, restauraciones, archivos arrastrados y guardado del logo. Los casos de interfaz utilizan mocks de dependencias externas; deben complementarse con pruebas manuales de los flujos modificados en la app de escritorio.

## Archivos principales

| Área | Archivos |
| --- | --- |
| Inicio, acceso y navegación | `src/js/app.js`, `src/js/auth.js` |
| Cálculo y PDF | `src/js/calculator.js`, `src/js/pdf.js`, `src/js/views/calculator_view.js` |
| Acceso a datos y comunicación | `src/js/db.js`, `src/js/ipc.js`, `src/js/events.js` |
| CSV y arrastre | `src/js/csv_importer.js`, `src/js/utils/file_drop.js` |
| Vistas | `src/js/views/` |
| Interfaz y estilos | `src/index.html`, `src/styles/main.css`, `src/styles/components.css` |
| Base cifrada y restauración | `src-tauri/src/db.rs` |
| Comandos y archivos nativos | `src-tauri/src/lib.rs`, `src-tauri/src/dropped_files.rs` |
| Configuración de escritorio | `src-tauri/tauri.conf.json`, `src-tauri/capabilities/default.json` |
| Pruebas y utilidades | `test/`, `test-support/company_settings.js` |
| Distribución | `scripts/build.js`, `scripts/update-latest-json.js`, `updates/latest.json` |

La estructura más detallada está en el [README](https://github.com/MrTech0/Comparetica/blob/main/README.md).

## Compilación y distribución

Para generar el instalador MSI configurado:

```powershell
pnpm tauri build
```

`pnpm build` ejecuta `scripts/build.js`, que añade la copia del instalador a Descargas. No hace falta generar instaladores para comprobar cada cambio mientras se usa el servidor de desarrollo; la compilación de distribución sirve para verificar y preparar una entrega.

La configuración genera artefactos de actualización; la publicación requiere los metadatos y firmas adecuados. Consulta [RELEASE_CHECKLIST.md](https://github.com/MrTech0/Comparetica/blob/main/RELEASE_CHECKLIST.md).

## Higiene del repositorio y wiki

`.gitignore` excluye ejecutables e instaladores generados (`.exe`, `.msi`, `.dll`, `.pdb`) y `.pnpm-store/`. Los resultados de compilación de Rust se excluyen mediante las reglas de `src-tauri`. Las pruebas y sus fixtures sí forman parte del código fuente.

La wiki se mantiene en el repositorio Git separado `Comparetica.wiki.git`. Un commit en el repositorio de la app no actualiza automáticamente estas páginas. [Cambios recientes](Cambios-recientes) indica el estado de código usado para esta revisión.
