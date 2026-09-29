# 🧮 Arquitectura: Motor Matemático de Facturación y Simulación Energética

El motor de cálculo de Comparetica está implementado en `src/js/calculator.js` como una biblioteca matemática pura en JavaScript moderno (ES Modules), completamente desacoplada del DOM y de la base de datos, lo que permite su verificación exhaustiva mediante pruebas unitarias automatizadas (`test/calculator.test.js`).

Calcula los conceptos recibidos y proyecta el resultado a 365 días. Los precios, consumos y tipos impositivos del estudio deben corresponder a la factura y oferta que se comparan; el motor no garantiza el ahorro futuro ni actualiza por sí solo los tipos legales.

---

## 1. ⚡ Facturación Eléctrica: Tarifa 2.0TD (Baja Tensión < 15 kW)

La tarifa 2.0TD es la estructura de peaje estándar para el 95% de suministros domésticos, autónomos y pequeños comercios en España. Consta de **2 periodos de potencia** y **3 periodos de energía**.

```
+───────────────────────────────────────────────────────────────────────────────+
|                        Pipeline de Cálculo Tarifa 2.0TD                       |
+───────────────────────────────────────────────────────────────────────────────+
|  Potencia P1 (kW) ──> [ Potencia P1 * Precio P1 * (Días/365) ]                |
|  Potencia P2 (kW) ──> [ Potencia P2 * Precio P2 * (Días/365) ] ──> Total Pot  |
+───────────────────────────────────────────────────────────────────────────────+
|  Consumo P1 (kWh) ──> [ Consumo P1 * Precio P1 ]                              |
|  Consumo P2 (kWh) ──> [ Consumo P2 * Precio P2 ]                              |
|  Consumo P3 (kWh) ──> [ Consumo P3 * Precio P3 ] ──> Total Energía Bruta      |
|                                                            │                  |
|  Excedentes Vertidos (kWh) * Precio Excedente ────────────>┴─> Tope Legal     |
|                                                                (RD 244/2019)  |
|                                                            │                  |
|                                                            ▼                  |
|                                                    Energía Neta               |
+───────────────────────────────────────────────────────────────────────────────+
|               Base Bonificable = Total Potencia + Energía Neta                |
|               - Descuento Bono Social (% bonificación)                        |
|               = Base IEE                                                      |
|               + Impuesto sobre la Electricidad (IEE %)                        |
|               + Financiación Bono Social (Días * Cuota Diaria Regulada)       |
|               + Alquiler de Contador (€) + Otros Conceptos                    |
|               = Base Imponible                                                |
|               + IVA / IGIC (%)                                                |
|               = TOTAL FACTURA                                                 |
+───────────────────────────────────────────────────────────────────────────────+
```

### Fórmulas Detalladas

#### 1. Término Fijo de Potencia Contratada
El término de potencia retribuye los peajes de acceso y cargos por capacidad. Se contrata en kW y los precios se expresan comercialmente en **€/kW/año**:
$$\text{Coste}_{P1} = \text{Potencia}_{P1} (\text{kW}) \times \text{Precio}_{P1} \left(\frac{\text{€}}{\text{kW}\cdot\text{año}}\right) \times \left(\frac{D}{365}\right)$$
$$\text{Coste}_{P2} = \text{Potencia}_{P2} (\text{kW}) \times \text{Precio}_{P2} \left(\frac{\text{€}}{\text{kW}\cdot\text{año}}\right) \times \left(\frac{D}{365}\right)$$
$$\text{Total Potencia} = \text{Coste}_{P1} + \text{Coste}_{P2}$$

#### 2. Término Variable de Energía Activa
$$\text{Coste}_{E1} = \text{Consumo}_{P1} (\text{kWh}) \times \text{Precio}_{E1} \left(\frac{\text{€}}{\text{kWh}}\right)$$
$$\text{Coste}_{E2} = \text{Consumo}_{P2} (\text{kWh}) \times \text{Precio}_{E2} \left(\frac{\text{€}}{\text{kWh}}\right)$$
$$\text{Coste}_{E3} = \text{Consumo}_{P3} (\text{kWh}) \times \text{Precio}_{E3} \left(\frac{\text{€}}{\text{kWh}}\right)$$
$$\text{Total Energía Bruta} = \text{Coste}_{E1} + \text{Coste}_{E2} + \text{Coste}_{E3}$$

#### 3. Autoconsumo y Límite Legal de Excedentes (Real Decreto 244/2019)
En la modalidad de autoconsumo con compensación simplificada de excedentes, la energía vertida a la red se valora a un precio acordado. No obstante, **el descuento nunca puede hacer que el término de energía resulte negativo** (no se retribuyen saldos netos a favor del usuario en la factura ordinaria):
$$\text{Descuento Calculado} = \text{Excedentes Vertidos} (\text{kWh}) \times \text{Precio Excedente} \left(\frac{\text{€}}{\text{kWh}}\right)$$
$$\text{Energía Neta} = \max\Big(0, \text{Total Energía Bruta} - \text{Descuento Calculado}\Big)$$
$$\text{Descuento Efectivo} = \text{Total Energía Bruta} - \text{Energía Neta}$$

#### 4. Bono Social
- **Descuento Porcentual**: El motor admite `input.bonoSocialPct` sobre la suma de potencia y energía. Si no se recibe, utiliza cero. El comparador actual no muestra un campo para introducir este porcentaje; esta capacidad de cálculo no debe confundirse con una opción disponible en el formulario:
  $$\text{Base Bono} = \text{Total Potencia} + \text{Energía Neta}$$
  $$\text{Descuento Bono} = \text{Base Bono} \times \left(\frac{\text{Porcentaje Bono}}{100}\right)$$
  $$\text{Base IEE} = \text{Base Bono} - \text{Descuento Bono}$$
- **Financiación del Bono Social**: Utiliza `input.bonoSocialFinanciacion` cuando se proporciona y, en caso contrario, la constante del código `BONO_SOCIAL_DAILY_RATE = 0.038455 €/día`. La constante no es una consulta automática del importe regulado vigente:
  $$\text{Coste Financiación Bono} = \text{Cuota Diaria} \times D$$

#### 5. Impuesto sobre la Electricidad (IEE)
$$\text{Coste IEE} = \text{Base IEE} \times \left(\frac{\text{Tipo IEE}}{100}\right)$$
El cálculo utiliza el porcentaje recibido en `input.impuestoElectrico`.

#### 6. Base Imponible y Total
$$\text{Base Imponible} = \text{Base IEE} + \text{Coste IEE} + \text{Alquiler Contador} + \text{Coste Financiación Bono} + \text{Otros Conceptos} + \text{Reactiva}$$
$$\text{IVA} = \text{Base Imponible} \times \left(\frac{\text{Tipo IVA}}{100}\right)$$
$$\text{Total Factura Periodo} = \text{Base Imponible} + \text{IVA}$$

---

## 2. 🏭 Facturación Eléctrica Industrial: Tarifa 3.0TD ($\ge$ 15 kW)

Para medianas empresas e industrias en baja tensión, la tarifa 3.0TD amplía la granularidad a **6 periodos de potencia (P1 a P6)** y **6 periodos de energía (P1 a P6)**:

$$\text{Total Potencia 3.0TD} = \sum_{i=1}^{6} \text{Potencia}_{Pi} (\text{kW}) \times \text{Precio Potencia}_{Pi} \times \left(\frac{D}{365}\right)$$
$$\text{Total Energía 3.0TD} = \sum_{i=1}^{6} \text{Consumo}_{Pi} (\text{kWh}) \times \text{Precio Energía}_{Pi}$$

### Penalizaciones por Energía Reactiva
En suministros industriales con maquinaria, motores o transformadores, el exceso de energía reactiva inductiva genera penalizaciones reguladas:
$$\text{Base Imponible 3.0TD} = \text{Base IEE} + \text{IEE} + \text{Alquiler} + \text{Financiación Bono} + \text{Penalización Reactiva} + \text{Otros}$$

---

## 3. 🔥 Facturación de Gas Natural (Tarifas RL)

A diferencia de la electricidad (donde la potencia se contrata anualmente en kW), el gas natural se factura con una **cuota fija mensual (€/mes)** y un **término variable por kWh consumido**:

1. **Término Fijo Prorrateado**:
   $$\text{Término Fijo Periodo} = \text{Precio Fijo Mensual} \left(\frac{\text{€}}{\text{mes}}\right) \times \left(\frac{D \times 12}{365}\right)$$
2. **Término Variable**:
   $$\text{Término Variable Periodo} = \text{Consumo Gas} (\text{kWh}) \times \text{Precio Variable} \left(\frac{\text{€}}{\text{kWh}}\right)$$
3. **Impuesto Especial sobre Hidrocarburos**:
   $$\text{Impuesto Hidrocarburos} = \text{Consumo Gas} (\text{kWh}) \times \text{Tipo Recibido} \left(\frac{\text{€}}{\text{kWh}}\right)$$
4. **Base Imponible y Total**:
   $$\text{Base Imponible Gas} = \text{Término Fijo} + \text{Término Variable} + \text{Impuesto Hidrocarburos} + \text{Alquiler} + \text{Otros Conceptos}$$
   $$\text{Total Factura Gas} = \text{Base Imponible Gas} \times \left(1 + \frac{\text{IVA}}{100}\right)$$

---

## 4. 📈 Proyección Anualizada y Homogeneización

Dado que cada cliente aporta facturas con duraciones heterogéneas (28 días en febrero, 30 días en meses comerciales o 61 días en recibos bimestrales), Comparetica homogeneiza todos los cálculos a un **año natural completo (365 días)** mediante un factor de escala prorrateado:

$$\text{Factor de Escala} = \frac{365}{D}$$
$$\text{Gasto Anualizado} = \text{Total Periodo} \times \text{Factor de Escala}$$

Este factor se aplica individualmente a cada sumando (potencia, energía, impuestos y alquiler) para permitir comparativas transparentes y representaciones gráficas fidedignas en los informes ejecutivos.

---

## 5. 🛡️ Robustez Numérica y Casos Límite

El motor matemático ha sido verificado mediante tests unitarios automatizados contra los siguientes casos de borde:
- **Consumos Nulos ($0 \text{ kWh}$)**: No genera valores `NaN` ni divisiones por cero; calcula correctamente el término fijo mínimo de mantenimiento.
- **Periodos de Duración Extrema**: Verificado para periodos de 1 día y periodos anuales de 365 días sin deriva aritmética.
- **Precisión Numérica**: Utiliza `Number` de JavaScript (IEEE 754). `formatPriceDecimals` presenta precios con un mínimo de dos y hasta diez decimales por defecto, quitando ceros finales redundantes. Los cálculos no redondean cada partida al céntimo: la presentación de importes se formatea al mostrarla, por lo que no se garantiza igualdad exacta con cualquier criterio de redondeo de una factura externa.
