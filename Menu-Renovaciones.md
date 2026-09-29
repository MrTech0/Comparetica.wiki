# 📅 Menú: Radar de Renovaciones de Contratos

El **Radar de Renovaciones** es la herramienta de retención y fidelización de cartera de Comparetica. Supervisa de forma automatizada las fechas de vencimiento de todos los contratos energéticos gestionados por la consultora, alertando al asesor con suficiente antelación antes de que se produzca una prórroga tácita con subidas de precio indeseadas por parte de la comercializadora.

---

## 1. 🎯 Visión Funcional (Guía del Asesor)

### ¿Por qué es vital este radar en la consultoría energética?
En el mercado energético español, los contratos de luz y gas suelen tener una **duración anual (12 meses)** con cláusula de prórroga automática. Al finalizar el año de vigencia:
1. Las comercializadoras suelen aplicar **subidas automáticas de precios** o eliminar los descuentos promocionales del primer año.
2. Si el asesor no contacta al cliente antes del plazo legal de preaviso (habitualmente entre 15 y 30 días antes del vencimiento), el cliente renueva a un precio superior o es captado por un comercial de la competencia.
3. El Radar de Renovaciones convierte la retención en un proceso proactivo: avisa al consultor, muestra los días exactos que restan para el vencimiento y permite **lanzar una nueva comparativa con un solo clic** para presentar una propuesta de renovación o cambio de compañía.

---

### Componentes de la Interfaz

```
+-----------------------------------------------------------------------------------------------+
|  Radar de Renovaciones de Contratos                     [📋 Vista Lista]  [📅 Vista Calendario] |
|  [KPI: 65 Total] [🔴 8 Críticos] [🟡 14 Próximos] [🔵 22 En Radar] [🟢 21 Renovados]           |
+-----------------------------------------------------------------------------------------------+
|  [🔍 Buscar cliente, CIF o CUPS...]          [Filtrar por Vencimiento: Todos ▼]               |
+-----------------------------------------------------------------------------------------------+
| Cliente          | Suministro   | Comercializadora Actual | Firma      | Vencimiento | Días  | Estado    | Acciones |
+-----------------------------------------------------------------------------------------------+
| Panadería Carmen | ⚡ ES0021...  | TotalEnergies           | 15/10/2025 | 15/10/2026  | 25 d  | 🔴 Crítico | [⚡][✅] |
| Taller Los Arcos | 🔥 ES0021...  | Naturgy                 | 01/11/2025 | 01/11/2026  | 42 d  | 🟡 Próximo | [⚡][✅] |
| Hotel Avenida    | ⚡ ES0021...  | Iberdrola               | 20/12/2025 | 20/12/2026  | 91 d  | 🟢 Al día  | [⚡][✅] |
+-----------------------------------------------------------------------------------------------+
```

---

### Indicadores de Alerta y Umbrales Temporales

En la barra de navegación lateral, el botón **Renovaciones** incluye un distintivo numérico (*badge*) en color rojo que refleja en tiempo real cuántos contratos requieren atención urgente.

| Nivel de Alerta | Días Restantes | Color | Acción Recomendada |
| :---: | :---: | :---: | :--- |
| 🔴 **Crítico** | $\le 30$ días | Rojo | Contacto inmediato con el cliente. Preparar nueva oferta para evitar prórroga tácita. |
| 🟡 **Próximo** | $31$ a $60$ días | Amarillo | Momento óptimo para solicitar la última factura y cotizar en el mercado. |
| 🔵 **En Radar** | $61$ a $90$ días | Azul | Seguimiento y previsión de volumen de trabajo para las próximas semanas. |
| 🟢 **Renovado** | Ya tramitado | Verde | Contrato renovado con éxito por otra anualidad. |

*(Nota: Los umbrales de 30, 60 y 90 días son totalmente personalizables desde el menú de Configuración y Ajustes).*

---

### Modos de Visualización

1. **Vista Lista (Tabla Paginada)**:
   - Ordenada de menor a mayor plazo de vencimiento (los contratos más urgentes aparecen siempre arriba).
   - Buscador rápido por nombre de cliente, CIF o código CUPS.
   - Paginación ágil de 25 contratos por página.
   - **Acciones Rápidas por Fila**:
     - ⚡ **Comparar**: Carga directamente los datos del cliente y su CUPS en el Comparador para cotizar nuevas tarifas.
     - ✅ **Marcar como Renovado**: Actualiza el estado a renovado sin salir de la vista.
2. **Vista Calendario Mensual**:
   - Cuadrícula interactiva con todos los días del mes seleccionado, incluidos febrero y los años bisiestos.
   - Cada día con vencimientos muestra su número de renovaciones y un indicador del nivel de urgencia más alto. Al pulsar el día se abre el detalle de sus contratos.
   - Cada pulsación de anterior o siguiente cambia exactamente un mes, incluido el cambio de año. La navegación no salta meses aunque el día actual sea el 29, 30 o 31.

3. **Alta Manual y Edición de Renovaciones (`+ Nueva Renovación`)**:
   - **Buscador de Cliente Existente**: Permite vincular el contrato a un cliente de la cartera.
   - **Autocompletado desde Puntos de Suministro**: Al seleccionar al cliente, el sistema recupera sus puntos de suministro dados de alta y autorrellena el CUPS y el tipo de suministro (**Luz** o **Gas**).
   - **Exclusividad de Suministro**: Los contratos se registran de forma individual para **Luz** o **Gas** (asociados a su CUPS respectivo).
   - **Validación Oficial de CUPS**: Se normaliza el formato y se verifica la validez según el estándar regulatorio español.
   - **Sugerencias Filtradas de Tarifas**: La búsqueda reactiva de la tarifa actual filtra únicamente las opciones compatibles con el tipo de suministro seleccionado.

---

### Exclusión de Clientes Bloqueados o Inactivos

Para evitar llamadas comerciales inapropiadas y cumplir estrictamente la normativa LOPD/RGPD:
- La consulta del Radar filtra de forma nativa: `WHERE (c.estado = 'activo' OR c.estado IS NULL)`.
- Al recargar el radar, las consultas excluyen los contratos de clientes bloqueados o inactivos de sus vistas y sugerencias operativas.

---

## 2. ⚙️ Arquitectura Interna y Funcionamiento Técnico (Bajo el Capó)

El subsistema del radar está compuesto por:
- **Controlador de Vista**: `src/js/views/renewals.js`
- **Capa de Datos SQLite**: `src/js/db.js`
- **Configuración Persistente**: Métodos `getRenewalThresholds` y `saveRenewalThresholds` en `ajustes`

### Estructura de la Tabla SQLite `renovaciones`

```sql
CREATE TABLE IF NOT EXISTS renovaciones (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    cliente_id INTEGER NOT NULL,
    tipo_energia TEXT NOT NULL DEFAULT 'Luz',
    cups TEXT,
    comercializadora_actual TEXT,
    tarifa_actual TEXT,
    fecha_firma DATE NOT NULL,
    duracion_meses INTEGER DEFAULT 12,
    fecha_vencimiento DATE NOT NULL,
    fecha_aviso_personalizada DATE,
    estado_renovacion TEXT NOT NULL DEFAULT 'Pendiente', -- 'Pendiente' | 'Renovado' | 'Cancelado'
    notas TEXT,
    creado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    actualizado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (cliente_id) REFERENCES clientes(id) ON DELETE CASCADE
);
```

---

### Flujo de Vida del Radar de Renovaciones

```mermaid
flowchart TD
    A[Inicio App / Clic en Renovaciones] --> B[Cargar Umbrales desde tabla ajustes: critical, warning, radar]
    B --> C[Consultar SQLite: renovaciones JOIN clientes activos]
    C --> D[Calcular diffDays = fecha_vencimiento - hoy]
    D --> E{¿diffDays <= thresholds.critical y no Renovado?}
    E -- Sí --> F[Incrementar Contador Badge Barra Lateral]
    E -- No --> G[Continuar evaluación]
    F --> H[Actualizar KPIs de Cabecera]
    G --> H
    H --> I{¿Modo Vista?}
    I -- Lista --> J[renderRenewalsTable: Pintar badges de color y acciones]
    I -- Calendario --> K[renderRenewalsCalendar: Cuadrícula de siete columnas]
    
    J --> L[Clic en ⚡ Comparar]
    L --> M[launchRenewalComparison: Precargar datos en calculator_view.js]
```

---

### Interconexión con el Comparador (`launchRenewalComparison`)

Cuando el consultor pulsa el botón **⚡ Comparar** en una fila del radar:
1. `launchRenewalComparison(renId)` obtiene los datos del contrato desde SQLite.
2. Localiza el botón de navegación del comparador `#nav-calculator` y lo activa automáticamente.
3. Precarga en el formulario del comparador:
   - Nombre del cliente en `#calc-client-name`.
   - Código CUPS en `#calc-client-cups`.
   - Tipo de energía (LUZ o GAS).
4. El asesor únicamente debe introducir los consumos del último recibo para obtener la mejor contraoferta disponible en el catálogo.

### Navegación mensual y presentación de datos

Los botones del calendario construyen la fecha del mes destino con día 1 (`new Date(año, mes ± 1, 1)`), evitando el desbordamiento de días al pasar a un mes más corto. `test/renewals_calendar.test.js` recorre meses y cambios de año con el reloj situado en el día 31.

Los nombres, CIF, CUPS, comercializadoras y tarifas se muestran como texto mediante escape de HTML o nodos de texto, tanto en las tablas y el calendario como en las sugerencias. `test/renewals_html.test.js` verifica que los datos almacenados no se interpreten como marcado HTML.
