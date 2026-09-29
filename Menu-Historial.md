# 📑 Menú: Historial de Comparativas e Informes PDF

El módulo de **Historial** es el libro de registro central de todos los estudios energéticos elaborados en Comparetica. Gestiona el ciclo de vida completo de cada propuesta comercial: desde la emisión inicial del informe ejecutivo en PDF hasta la aceptación por parte del cliente, el trámite contractual con la comercializadora, el control de scoring financiero y la liquidación contable de las comisiones.

---

## 1. 🎯 Visión Funcional (Guía del Asesor)

### ¿Qué valor aporta en la gestión comercial?
1. **Trazabilidad Comercial Integral**: Cada vez que se pulsa *Guardar Comparativa* en el comparador, se genera un registro con marca temporal exacta, cliente, CUPS y snapshot inalterable de las cifras calculadas.
2. **Cuadro de Mando Financiero (KPIs en Tiempo Real)**:
   - **Total de Estudios**: Volumen global de estudios realizados.
   - **Propuestas Aceptadas**: Tasa de éxito comercial.
   - **Comisiones Pendientes**: Importe total pendiente de cobro de ofertas aceptadas por los clientes.
   - **Comisiones Cobradas**: Importe acumulado ya liquidado en la cuenta de la agencia.
3. **Control del Estado del Contrato y Scoring**: Permite registrar el avance de la tramitación con la comercializadora (*En trámite*, *Firmado y Activado* o *Rechazado por Scoring*). Si una comercializadora deniega la contratación por solvencia crediticia, Comparetica permite relanzar el estudio al instante con las demás opciones del mercado sin volver a teclear la factura.
4. **Protección Legal Mercantil**: Las comparativas que han sido marcadas como *Aceptadas* quedan protegidas contra borrados accidentales en cumplimiento de la obligación de retención de 6 años del Código de Comercio español.

---

### Componentes de la Interfaz

```
+-----------------------------------------------------------------------------------------------+
|  Historial de Comparativas                                                                    |
|  [KPI: 124 Estudios]  [KPI: 82 Aceptadas]  [KPI: 3.450,00 € Pendientes]  [KPI: 14.820,00 € Cobradas] |
+-----------------------------------------------------------------------------------------------+
|  [🔍 Buscar cliente o CUPS...]                                                               |
+-----------------------------------------------------------------------------------------------+
| Fecha ↕ | Cliente | CUPS | Tipo | Ahorro Anual ↕ | Estado ▼ | Contrato ▼ | Comisión | Cobro ▼ | Acciones |
+-----------------------------------------------------------------------------------------------+
| 20/09/26 | Talleres Vega SL | ES0021...  | 2.0TD| 640,50 €/año | [🟢 Aceptada] | [✅ Firmado] | 120,00 € | [👁️][📄][🗑️] |
| 19/09/26 | Café Central     | ES0021...  | 3.0TD| 1.890,20 €/año| [🟡 Pendiente]| [En trámite] | 350,00 € | [👁️][📄][🗑️] |
| 18/09/26 | Panadería Carmen | ES0021...  | LUZ  | 420,00 €/año | [🟢 Aceptada] | [🚫 Scoring]| 90,00 €  | [🔄][👁️][📄] |
+-----------------------------------------------------------------------------------------------+
```

---

### Filtros y ordenación de la tabla

- Los filtros de **Estado**, **Contrato** y **Cobro Comisión** se abren desde sus respectivas cabeceras de columna.
- Las cabeceras de **Fecha** y **Ahorro Anual** permiten alternar la ordenación; el icono indica la dirección.
- Los cambios de estado actualizan los datos en memoria y vuelven a aplicar los filtros y la ordenación visibles.

### Flujo de Estados y Ciclo de Vida

#### 1. Estado de la Propuesta Comercial
- 🟡 **Pendiente de aceptación**: Estado por defecto al guardar un estudio.
- 🟢 **Aceptada**: El cliente da el visto bueno a la oferta.
- 🔴 **Rechazada**: El cliente descarta la propuesta.
- ⏱️ **Ventana de gracia de 60 segundos**: Cuando se cambia el estado a *Aceptada* o *Rechazada*, el usuario dispone de 1 minuto para rectificar un clic accidental. Pasados 60 segundos, el selector se bloquea permanentemente para salvaguardar la integridad de las estadísticas contables.

#### 2. Estado del Contrato con la Comercializadora
- Solo es editable si la comparativa está **Aceptada**. Cuando llega a **Firmado y Activado**, queda bloqueado.
- **Pendiente**: En espera de enviar documentación.
- **En trámite**: Documentación enviada a la comercializadora, pendiente de validación.
- ✅ **Firmado y Activado**: Contrato validado por la distribuidora y en suministro activo.
  - Al marcar este estado, la aplicación ofrece opcionalmente **dar de alta el contrato en el Radar de Renovaciones** para programar la alerta de vencimiento al cabo de 1 año.
  - Si se cancela el alta de renovación, el contrato vuelve a **En trámite**; al guardar la renovación se mantiene **Firmado y Activado** y se refresca la tabla.
- 🚫 **Rechazado por Scoring**: La comercializadora ha rechazado la operación por riesgo financiero o impagos previos.
  - En la fila aparece el botón de acción rápida **Relanzar Comparativa (`🔄`)**, que carga de nuevo los datos de consumo del cliente en el Comparador para cotizar con otra compañía de scoring más flexible.

#### 3. Estado de Liquidación de Comisiones
- 🟡 **Pendiente**: Comisión devengada pendiente de pago por la comercializadora.
- ✅ **Cobrado**: Al hacer clic, se abre el diálogo de cobro para registrar la fecha exacta de cobro e importe liquidado.

---

### Generación y Previsualización de Informes PDF

Comparetica genera informes ejecutivos profesionales con diseño optimizado para presentación al cliente:

1. **Previsualización en Pantalla (`👁️`)**:
   - Renderiza el PDF directamente en un visor modal integrado dentro de la aplicación.
   - No crea archivos temporales en el disco duro (filosofía *Zero-Plaintext*).
2. **Exportación Formal en PDF (`📄`)**:
   - Antes de exportar permite elegir una contraseña opcional para el PDF; dejarla vacía genera el documento sin esa protección. No es la contraseña maestra de la bóveda.
   - Utiliza el diálogo nativo de Tauri (`save_pdf`) para permitir al asesor guardar el informe en la ubicación deseada de su equipo.
3. **Contenido del Informe PDF**:
   - Cabecera corporativa con el **logotipo y datos fiscales de la consultora**.
   - Datos del cliente, CUPS y dirección de suministro.
   - Cuadro comparativo: **Gasto Actual vs Gasto Propuesto**.
   - Desglose pormenorizado de términos de potencia, energía, excedentes e impuestos.
   - Gráfico visual del porcentaje de ahorro económico anual estimado.
   - Cláusulas de validez de la oferta y pie de página profesional.

---

## 2. ⚙️ Arquitectura Interna y Funcionamiento Técnico (Bajo el Capó)

El subsistema de historial e informes reside en:
- **Controlador de Vista**: `src/js/views/history.js`
- **Motor de Renderizado PDF**: `src/js/pdf.js`
- **Capa de Datos**: Funciones `getComparativas`, `updateComparativaEstado`, `updateComparativaContrato`, `updateComparativaCobro` en `src/js/db.js`
- **Eventos de la App**: `APP_EVENTS.COMPARISON_SAVED` en `src/js/events.js`

### Estructura de la Tabla SQLite `comparativas`

```sql
CREATE TABLE IF NOT EXISTS comparativas (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    cliente_nombre TEXT NOT NULL,
    cliente_cups TEXT,
    tipo_energia TEXT NOT NULL,
    fecha TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    datos_cliente_json TEXT NOT NULL,          -- Snapshot inmutable en formato JSON
    comercializadora_luz_propuesta_id INTEGER,
    tarifa_luz_propuesta_id INTEGER REFERENCES tarifas_luz(id) ON DELETE SET NULL,
    ahorro_luz_anual REAL DEFAULT 0.0,
    comercializadora_gas_propuesta_id INTEGER,
    tarifa_gas_propuesta_id INTEGER REFERENCES tarifas_gas(id) ON DELETE SET NULL,
    ahorro_gas_anual REAL DEFAULT 0.0,
    comision_total REAL DEFAULT 0.0,
    estado TEXT NOT NULL DEFAULT 'Pendiente de aceptación',
    estado_cambiado_en TEXT,
    estado_cobro TEXT NOT NULL DEFAULT 'Pendiente',
    fecha_cobro TEXT,
    estado_contrato TEXT NOT NULL DEFAULT 'Pendiente',
    motivo_rechazo_scoring TEXT DEFAULT ''
);
```

---

### Diagrama de Estados de la Comparativa

```mermaid
stateDiagram-v2
    [*] --> PendienteAceptacion: Guardar Estudio
    
    PendienteAceptacion --> Aceptada: Cliente acepta oferta
    PendienteAceptacion --> Rechazada: Cliente rechaza oferta
    
    state Aceptada {
        [*] --> EnTramite
        EnTramite --> FirmadoActivado: Validación OK
        EnTramite --> RechazadoScoring: Scoring denegado
        
        RechazadoScoring --> Relanzar: Relanzar con otra comercializadora
        FirmadoActivado --> RadarRenovaciones: Programar Vencimiento (1 año)
    }

    state Cobro {
        PendienteCobro --> ComisionCobrada: Registrar Fecha e Importe
    }
```

---

### Generación en Memoria y Descarga Segura con `jsPDF`

1. **Maquetación Vectorial**: `generatePDFReport(comparisonData)` en `src/js/pdf.js` dibuja tablas, fuentes tipográficas y elementos gráficos vectoriales mediante `jsPDF`.
2. **Bypass de Almacenamiento en Disco**:
   - Para previsualización: Se invoca `doc.output('blob')` y se convierte a un `URL.createObjectURL` que se asigna a `#pdf-preview-iframe` dentro de `#dialog-pdf-preview`. El controlador de cierre llama a `URL.revokeObjectURL()` y limpia el visor.
   - Para guardado definitivo: Se invoca `doc.output('datauristring')`, se extrae el payload en base64 y se transfiere al comando de Tauri IPC:
     ```javascript
     const pdfBase64 = doc.output('datauristring').split(',')[1];
     await invoke('save_pdf', { 
       filename: `comparativa_${safeClientName}.pdf`, 
       base64Data: pdfBase64 
     });
     ```
   - El backend de Rust decodifica Base64 y abre el diálogo nativo (`rfd::FileDialog`), escribiendo el PDF únicamente si el usuario confirma la ruta elegida. Base64 no es un cifrado del informe.
