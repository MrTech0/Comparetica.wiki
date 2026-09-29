# 📊 Menú: Comparador de Facturas y Ofertas

El **Comparador** es el motor analítico central de Comparetica. Permite al consultor energético simular, calcular y proyectar el coste anualizado de las facturas de sus clientes frente a todo el catálogo de tarifas disponible en el mercado (luz, gas o dual), identificando las opciones de mayor ahorro económico y calculando de forma automatizada las comisiones comerciales asociadas.

---

## 1. 🎯 Visión Funcional (Guía del Asesor)

### ¿Qué valor aporta en la operativa diaria?
1. **Cálculo Detallado**: Modela potencia, energía, excedentes, alquiler, impuestos y conceptos adicionales con los datos introducidos. El resultado es una estimación anualizada; no garantiza el importe de la primera factura ni el ahorro futuro.
2. **Comparativa Multi-Suministro Específica por CUPS**: Modela suministros individuales de electricidad en baja tensión (**Tarifa 2.0TD** para hogares/pequeños negocios y **Tarifa 3.0TD** para pymes/industria) y gas natural (**Tarifas RL.1 a RL.4**), asociando cada cálculo estrictamente a la acometida física real del cliente.
3. **Modo Privado para Presentaciones en Vivo**: El asesor puede sentarse junto al cliente o compartir pantalla con total tranquilidad: un interruptor global difumina visualmente todas las cifras de comisiones sin ocultar los ahorros del cliente.
4. **Respaldo Legal RGPD**: Exige la confirmación explícita de consentimiento antes de ejecutar el estudio e impide procesar clientes inactivos o bloqueados por derecho de supresión LOPD.

---

### Flujo de Trabajo Paso a Paso

```
 [1. Cliente y Consentimiento] ──> [2. Datos de Factura Actual] ──> [3. Cálculo y Ranking] ──> [4. Informe / Guardado]
```

#### Paso 1: Selección del Cliente y CUPS
- **Buscador predictivo inteligente**: Permite teclear el nombre de la empresa, CIF/DNI, código CUPS o alias de suministro.
- **Soporte multipunto**: Si un cliente dispone de varios suministros dados de alta (por ejemplo, oficina principal y almacén), el buscador despliega cada CUPS individualmente para que el asesor elija cuál va a comparar.
- **Autoselección y Bloqueo Reactivo de Suministro**: Al seleccionar un cliente con su CUPS específico (o al escribir/pegar el CUPS directamente en el campo de búsqueda inversa), la aplicación autocompleta el campo **Tipo de Suministro** con el tipo real (**Luz** o **Gas**) y lo **bloquea en modo solo lectura** (con tooltip informativo y protección en el desplegable custom). Esto elimina cualquier riesgo de error humano al intentar cotizar gas con un CUPS eléctrico o viceversa.
- **Casilla de consentimiento RGPD**: Checkbox de confirmación obligatoria:
  > *"Dispongo del consentimiento expreso del titular para el tratamiento de sus datos de suministro."*
- **Validaciones de estado**:
  - Si el cliente está **Bloqueado por LOPD**: la aplicación detiene el cálculo y notifica que el titular ha ejercido sus derechos de supresión.
  - Si el cliente está **Inactivo**: el sistema solicita su reactivación previa en el panel de Clientes.

#### Paso 2: Introducción de Datos de la Factura Actual

El formulario se adapta dinámicamente según el **Tipo de Suministro** seleccionado:

##### A. Electricidad 2.0TD (Baja Tensión < 15 kW)
- **Periodo de Facturación**: Número de días exactos del recibo (ej. 30, 60 días).
- **Potencias Contratadas**: P1 (Punta) y P2 (Valle) en kW.
- **Consumos de Energía**: P1 (Punta), P2 (Llano) y P3 (Valle) en kWh.
- **Precios Actuales del Cliente**: Precios que el cliente está pagando hoy por la potencia (€/kW/año o €/kW/día) y por la energía (€/kWh).
- **Autoconsumo Solar (Opcional)**: Casilla para activar compensación de excedentes vertidos a la red (kWh vertidos y precio de compensación pactado).
- **Cargos e Impuestos**: Alquiler de contador (€), financiación del bono social, Impuesto sobre la Electricidad (IEE, 5.11269% o tipo reducido vigente) e IVA/IGIC aplicable.

##### B. Electricidad 3.0TD (Pymes e Industria $\ge$ 15 kW)
- Despliega automáticamente los **6 periodos de potencia (P1 a P6 en kW)** y los **6 periodos de energía (P1 a P6 en kWh)**.
- Permite introducir penalizaciones por energía reactiva y otros conceptos específicos de tarifas industriales.

##### C. Gas Natural (Tarifas RL.1 a RL.4)
- Selección del peaje de acceso (RL.1 hasta 5.000 kWh/año, RL.2 hasta 15.000 kWh/año, etc.).
- Días de facturación y consumo total del periodo en kWh.
- Precios actuales: Término fijo (€/mes) y término variable (€/kWh).
- Impuesto especial sobre hidrocarburos (0,00234 €/kWh) y alquiler de contador.

##### D. Gestión de Clientes con Suministros Mixtos (Luz y Gas)
- Dado que cada código CUPS identifica de forma unívoca una acometida a una red física concreta (eléctrica o gasista), las comparativas se ejecutan con rigor técnico para cada CUPS específico. Para clientes con ambos suministros, el asesor realiza dos estudios independientes de alta precisión (uno para el CUPS de luz y otro para el de gas).

---

#### Paso 3: Análisis de Resultados y Ranking de Ahorro
Al pulsar **Calcular Comparativa**:
1. El formulario se contrae automáticamente para centrar la atención en los resultados (con un botón *Modificar Datos* para reabrirlo con un clic).
2. Se muestra el **Gasto Anualizado Actual Estimado** que el cliente está pagando con sus precios actuales.
3. Se listan todas las tarifas compatibles registradas en la base de datos, **ordenadas de mayor a menor ahorro anual**:
   - 🏆 **Opción Más Económica**: Destacada con borde verde grueso, tarjeta elevada y chip de victoria.
   - **Tarifas con Ahorro**: Desglose del ahorro estimado en euros al año y su equivalente mensual promedio.
   - ⚠️ **Tarifas Más Caras**: Resaltadas en rojo indicando el sobrecoste adicional si se contrataran.
   - **Comisión Comercial del Asesor**: Calculada en tiempo real según las condiciones pactadas con la comercializadora (protegida bajo el Modo Privado).

#### Paso 4: Acciones Ejecutivas
Cada tarjeta de tarifa incluye dos acciones inmediatas:
- **Previsualizar**: Abre el visor interactivo de Comparetica con el informe ejecutivo en PDF listo para ser examinado en pantalla sin generar residuos en disco.
- **Guardar Comparativa**: Registra la comparativa en el historial de la base de datos cifrada con un sello de tiempo y una copia exacta de las condiciones calculadas.

---

## 2. ⚙️ Arquitectura Interna y Funcionamiento Técnico (Bajo el Capó)

Los módulos de código responsables de este funcionamiento son:
- **Vista y Orquestación**: `src/js/views/calculator_view.js`
- **Motor Matemático Puro**: `src/js/calculator.js`
- **Integridad de Base de Datos**: Métodos `addComparativa` y `getClientes` en `src/js/db.js`

### Diagrama de Flujo del Proceso de Cálculo

```mermaid
flowchart TD
    A[Inicio: Envío Formulario #calc-form] --> B{¿Consentimiento RGPD marcado?}
    B -- No --> C[Notificación Toast Warning y Abortar]
    B -- Sí --> D{Verificar Cliente en BD}
    D -- Bloqueado LOPD --> E[Error Toast: Bloqueado por RGPD]
    D -- Inactivo --> F[Warning Toast: Reactivación requerida]
    D -- Activo --> G[Calcular Gasto Actual con calculateLightBill / calculateGasBill]
    
    G --> H[Recuperar Tarifas Candidatas de SQLite]
    H --> I[Bucle de Evaluación por Tarifa]
    
    subgraph Motor Calculador
        I --> J[calculateLightBill / calculateGasBill con tarifa propuesta]
        J --> K[resolveCommission: Tramos Consumo + Potencia]
        K --> L[Calcular Ahorro: GastoActual - GastoPropuesto]
    end
    
    L --> M[Ordenar resultados por Ahorro Descendente]
    M --> N[Renderizar #results-light-list y #results-gas-list]
    N --> O[Contraer Formulario y Scroll a Resultados]
```

---

### Fórmulas del Motor Matemático (`calculator.js`)

#### 1. Término de Potencia (Luz 2.0TD y 3.0TD)
La potencia contratada se comercializa en contratos anuales (€/kW/año). Su coste en un recibo de $D$ días se calcula:
$$\text{Coste Potencia}_i = \text{Potencia}_i (\text{kW}) \times \text{Precio Potencia}_i \left(\frac{\text{€}}{\text{kW}\cdot\text{año}}\right) \times \frac{D}{365}$$
$$\text{Total Potencia} = \sum_{i=1}^{P} \text{Coste Potencia}_i \quad (P=2 \text{ en 2.0TD}, P=6 \text{ en 3.0TD})$$

#### 2. Término de Energía
$$\text{Total Energía} = \sum_{i=1}^{P} \text{Consumo}_i (\text{kWh}) \times \text{Precio Energía}_i \left(\frac{\text{€}}{\text{kWh}}\right)$$

#### 3. Compensación de Excedentes de Autoconsumo (RD 244/2019)
Por imperativo legal, el descuento por compensación simplificada de excedentes **no puede superar el importe total del término de energía** (la energía neta nunca puede ser negativa en factura):
$$\text{Descuento Teórico} = \text{Consumo Excedentes} (\text{kWh}) \times \text{Precio Excedente} \left(\frac{\text{€}}{\text{kWh}}\right)$$
$$\text{Energía Neta} = \max\Big(0, \text{Total Energía} - \text{Descuento Teórico}\Big)$$
$$\text{Descuento Efectivo} = \text{Total Energía} - \text{Energía Neta}$$

#### 4. Bono Social y Régimen de Financiación
- **Descuento Bono Social**: Aplica un porcentaje de bonificación sobre la suma de potencia y energía neta:
  - Es una capacidad de `calculator.js` mediante `input.bonoSocialPct`; el formulario actual no ofrece ese campo y el motor usa cero si no se recibe.
  $$\text{Base Bono} = \text{Total Potencia} + \text{Energía Neta}$$
  $$\text{Descuento Bono} = \text{Base Bono} \times \left(\frac{\% \text{ Descuento}}{100}\right)$$
- **Financiación del Bono Social (Cargo Regulado)**: Cargo fijo por día establecido por el Ministerio:
  $$\text{Coste Financiación} = \text{Cuota Diaria Regulada} \times D$$

#### 5. Impuesto sobre la Electricidad (IEE)
$$\text{Base IEE} = \text{Base Bono} - \text{Descuento Bono}$$
$$\text{IEE} = \text{Base IEE} \times \left(\frac{\% \text{ IEE}}{100}\right)$$

#### 6. Base Imponible e IVA/IGIC
$$\text{Base Imponible} = \text{Base IEE} + \text{IEE} + \text{Alquiler Contador} + \text{Coste Financiación Bono} + \text{Otros Conceptos} + \text{Reactiva}$$
$$\text{Total Factura Periodo} = \text{Base Imponible} \times \left(1 + \frac{\% \text{ IVA}}{100}\right)$$

#### 7. Proyección Anualizada
Para comparar periodos homogéneos de 365 días independientemente de si la factura aportada por el cliente era de 28, 30 o 65 días:
$$\text{Factor Escala} = \frac{365}{D}$$
$$\text{Total Anual} = \text{Total Factura Periodo} \times \text{Factor Escala}$$

---

### Fórmulas de Facturación de Gas Natural

1. **Término Fijo Prorrateado**:
   $$\text{Término Fijo Periodo} = \text{Precio Fijo Mensual} \left(\frac{\text{€}}{\text{mes}}\right) \times \frac{D \times 12}{365}$$
2. **Término Variable**:
   $$\text{Término Variable Periodo} = \text{Consumo} (\text{kWh}) \times \text{Precio Variable} \left(\frac{\text{€}}{\text{kWh}}\right)$$
3. **Impuesto Especial sobre Hidrocarburos**:
   $$\text{Impuesto Hidrocarburos} = \text{Consumo} (\text{kWh}) \times \text{Tipo Introducido} \left(\frac{\text{€}}{\text{kWh}}\right)$$
4. **Base Imponible y Total**:
   $$\text{Base Imponible} = \text{Término Fijo} + \text{Término Variable} + \text{Impuesto Hidrocarburos} + \text{Alquiler Contador} + \text{Otros Conceptos}$$
   $$\text{Total Gas} = \text{Base Imponible} \times \left(1 + \frac{\% \text{ IVA}}{100}\right)$$

---

### Algoritmo de Resolución de Comisiones (`resolveCommission`)

`resolveCommission` reside en `src/js/views/calculator_view.js`, no en el módulo matemático puro. Evalúa las comisiones estructuradas por tramos:
1. **Comisión por Tramos de Consumo**: Se evalúa el consumo anual proyectado ($\text{Consumo Factura} \times \frac{365}{D}$).
2. **Comisión por Tramos de Potencia**: Se evalúa la potencia máxima contratada entre todos los periodos ($\max(P_1, \dots, P_6)$).
3. **Evaluación en Orden Inverso**: Recorre la lista de tramos de final a principio; no la ordena por importe ni por límite. Si hay criterios de consumo y potencia, devuelve el mayor de los dos resultados, no su suma.

---

### Snapshot Inmutable en Base de Datos

Cuando el usuario pulsa **Guardar Comparativa**:
- En lugar de limitarse a vincular el identificador `tarifa_id`, la aplicación genera un objeto JSON completo (`datosClienteJson`) que almacena una **fotografía inmutable** de:
  - Todas las entradas introducidas por el usuario.
  - El desglose exacto de costes de la factura del cliente en ese instante.
  - Las condiciones comerciales completas de la tarifa propuesta en ese momento.
- **Motivo**: El informe recupera los valores guardados en el JSON del estudio, en lugar de recalcularlos con el catálogo vigente. Cambiar una tarifa posteriormente no cambia por ese motivo las cifras del estudio anterior.
