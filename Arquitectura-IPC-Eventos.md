# 🔌 Arquitectura: Capa IPC, Bus de Eventos y DOM

Comparetica sigue los principios de **arquitectura modular, desacoplamiento y reactividad limpia**, dividiendo de forma estricta las responsabilidades entre el frontend visual (Vanilla JavaScript con Material Design 3) y el backend nativo de escritorio en Rust (Tauri v2).

---

## 1. 🌉 Capa de Abstracción Tauri IPC (`src/js/ipc.js`)

`src/js/ipc.js` centraliza las llamadas y eventos empleados por la capa de datos y varias vistas. Todavía hay llamadas directas a `window.__TAURI__` en el asistente, las actualizaciones y otros flujos; no todo el tráfico pasa por este módulo:

```
+───────────────────────────────────────────────────────────────────────────────+
|                           Capa de Abstracción IPC                             |
+───────────────────────────────────────────────────────────────────────────────+
|    Vistas Frontend (clients.js, history.js, backup.js, settings.js...)        |
|                                     │                                         |
|                                     ▼                                         |
|                     invoke(cmd, args) / listen(event, handler)                |
|                                     │                                         |
|                                     ▼                                         |
|                    [Tauri v2: window.__TAURI__.core.invoke]                   |
|                                     │                                         |
|                                     ▼                                         |
|                 Backend Nativo en Rust (src-tauri/src/lib.rs)                 |
+───────────────────────────────────────────────────────────────────────────────+
```

### Características Técnicas Clave
1. **Arquitectura Nativa en Tauri v2**:
   - Todo el proyecto (backend en Rust, plugins oficiales, esquemas y ciclo de compilación) opera sobre **Tauri v2**.
   - En el frontend, las llamadas se dirigen canónicamente a la API moderna de v2 (`window.__TAURI__.core.invoke`), manteniendo únicamente en `ipc.js` una salvaguarda defensiva (`|| window.__TAURI__.invoke`) para compatibilidad con mocks y entornos de prueba.
2. **Resiliencia en Entornos Headless**:
   - Si no existe una función nativa o un mock, `invoke` rechaza con un error descriptivo. `listen` devuelve una función de limpieza vacía cuando no existe el sistema de eventos de Tauri.
3. **Escucha de Eventos Nativos del Sistema Operativo (`listen`)**:
   - Gestiona eventos nativos del sistema como arrastrar y soltar archivos (`tauri://drag-drop`, `tauri://file-drop`), devolviendo una función de limpieza para desuscribir el listener.

### Arrastre compartido y permisos de lectura

`src/js/utils/file_drop.js` integra eventos HTML y eventos nativos de entrada, movimiento, salida y entrega. En los eventos nativos comprueba que el destino esté visible y que la posición caiga dentro de su área, ajustando por `devicePixelRatio`. Así se separan el campo de logo y el importador CSV.

`src-tauri/src/dropped_files.rs` registra los archivos de la última entrega por ventana. `read_text_file` y `read_dropped_logo_file` solo leen rutas registradas y del tipo solicitado, comprobando la ruta canónica. Una entrega nueva sustituye los permisos anteriores; al destruir la ventana se retiran sus permisos. No son lectores de cualquier ruta que envíe JavaScript.

---

## 2. 🚌 Bus de Eventos Desacoplado (`src/js/events.js`)

Para comunicar módulos entre sí sin que una vista tenga que conocer la existencia de otra (evitando dependencias circulares), Comparetica implementa un **patrón Pub/Sub (Publicador/Suscriptor)** sustentado en el objeto global `window`:

```mermaid
graph LR
    A[Vista Comparador] -->|emitAppEvent COMPARISON_SAVED| Bus[Bus de Eventos events.js]
    Bus -->|onAppEvent| B[Vista Historial]
    Bus -->|onAppEvent| C[Radar de Renovaciones]

    D[Vista Ajustes] -->|emitAppEvent SETTINGS_UPDATED| Bus
    Bus -->|onAppEvent| E[Suscriptores registrados]
```

### Catálogo Inmutable de Eventos (`APP_EVENTS`)
Para prevenir errores tipográficos en los nombres de eventos, todos los identificadores de dominio están centralizados y congelados en tiempo de ejecución:

```javascript
export const APP_EVENTS = Object.freeze({
  COMPARISON_SAVED: 'comparison-saved',
  CLIENTS_UPDATED: 'clients-updated',
  AGENTS_UPDATED: 'agents-updated',
  TARIFFS_UPDATED: 'tariffs-updated',
  SETTINGS_UPDATED: 'settings-updated'
});
```

### Prevención de Fugas de Memoria (*Memory Leaks*)
La primitiva `onAppEvent` devuelve siempre una función de desuscripción de primer nivel:

```javascript
// Suscribirse
const unsubscribe = onAppEvent(APP_EVENTS.COMPARISON_SAVED, () => {
  loadHistoryTable(); // Ejemplo dentro del controlador de historial.
});

// Desuscribirse al desmontar la vista
unsubscribe();
```

---

## 3. 🧼 Saneamiento del DOM e Integridad de Prototipos (`src/js/app.js`)

Durante el proceso de modernización y hardening de Comparetica, se erradicó por completo el *monkey-patching* global sobre prototipos nativos del navegador (`HTMLSelectElement.prototype`).

### Descriptores de Propiedad por Instancia
Los selectores personalizados con estilo Material Design 3 (`select.m3-select`) requieren sincronizar su interfaz visual cuando el código JavaScript modifica su valor mediante programación (`select.value = 'X'`).

En lugar de alterar el prototipo global de todos los selectores de la página:
1. Se preserva el descriptor nativo de la propiedad `value` de `HTMLSelectElement.prototype`.
2. Se inyecta un descriptor local **únicamente en los elementos específicos que poseen la clase `.m3-select`** mediante `Object.defineProperty`:

```javascript
const originalDescriptor = Object.getOwnPropertyDescriptor(HTMLSelectElement.prototype, 'value');

Object.defineProperty(selectElement, 'value', {
  get() {
    return originalDescriptor.get.call(this);
  },
  set(newValue) {
    originalDescriptor.set.call(this, newValue);
    // Sincronizar únicamente el componente visual de este selector
    populateOptions();
  }
});
```

---

## 4. 🔔 Sistema Unificado de Notificaciones y Confirmaciones (`src/js/ui.js`)

Toda la retroalimentación interactiva al usuario está centralizada en `src/js/ui.js`, garantizando una experiencia visual homogénea y accesible:

### 1. Notificaciones Toast Flotantes (`showToast`)
- Notificaciones no intrusivas en la esquina inferior con tipos semánticos:
  - `success` (Verde), `error` (Rojo), `warning` (Amarillo), `info` (Azul).
- Desaparición automática temporizada a los 4.000 ms con transiciones CSS suaves (*fadeout*).

### 2. Cuadros de Diálogo Asíncronos Basados en Promesas (`showConfirm`)
Sustituye la llamada bloqueante nativa del navegador `window.confirm()` por un diálogo modal accesible con diseño Material 3:

```javascript
const userConfirmed = await showConfirm(
  "¿Estás seguro de eliminar este registro?",
  "Confirmar Acción"
);
if (userConfirmed) {
  // Ejecutar eliminación
}
```

- **Limpieza de Listeners**: Utiliza la técnica de clonación (`element.replaceWith(element.cloneNode(true))`) antes de enlazar los botones para asegurar que las confirmaciones previas no acumulen manejadores de eventos huérfanos.

### 3. Contraseña para restaurar una copia

`showBackupPasswordPrompt` devuelve la contraseña introducida, una cadena vacía para una copia SQLite antigua o `null` si se cancela. El campo se borra al cerrar el diálogo.

### Presentación de texto procedente de datos

Los avisos de autenticación y las rutas de resguardos PDF se insertan con nodos de texto; la vista previa del logo utiliza un elemento `img` con `src`. En renovaciones, los valores almacenados se escapan o se crean como nodos de texto. Estas correcciones evitan interpretar esos datos como HTML y tienen pruebas específicas. La CSP actual conserva `unsafe-inline`; no sustituye estas protecciones de presentación.
