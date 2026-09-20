# 🏷️ Menú: Catálogo de Tarifas y Comercializadoras

El módulo de **Gestión de Tarifas** es el centro de mantenimiento donde el consultor o agencia energética configura su catálogo comercial de comercializadoras y ofertas de luz y gas. Estas tarifas constituyen la base contra la cual el motor del Comparador contrasta los consumos de los clientes para determinar el ahorro y las comisiones.

---

## 1. 🎯 Visión Funcional (Guía del Asesor)

### ¿Qué valor aporta en la consultoría energética?
1. **Independencia Multimarca**: Comparetica no está atada a ninguna comercializadora en particular. La agencia puede dar de alta libremente cualquier comercializadora del mercado español (Iberdrola, Endesa, Naturgy, TotalEnergies, Repsol, Octopus Energy, Plenitude, Gesternova, etc.) y cargar sus ofertas vigentes.
2. **Alta Precisión (Hasta 10 Decimales)**: Las comercializadoras suelen publicar ofertas con 6, 7 o más decimales (ej. `0.114250 €/kWh`). Comparetica soporta y calcula con una precisión de hasta 10 decimales en potencias y energías para evitar cualquier discrepancia o redondeo erróneo.
3. **Control de Vigencia y Promociones**: Cada tarifa puede configurarse con un rango de fechas de validez mediante un selector de calendario integrado, evitando que se ofrezcan tarifas ya descatalogadas o caducadas.
4. **Matriz Avanzada de Comisiones**: Soporta tanto comisiones fijas por contrato como esquemas complejos por **tramos de consumo anual (kWh)** o **tramos de potencia contratada (kW)**.

---

### Organización en 3 Pestañas

```
+-------------------------------------------------------------------------------+
|  Gestión de Tarifas                                                           |
|  [Comercializadoras]  [Tarifas Luz]  [Tarifas Gas]                            |
+-------------------------------------------------------------------------------+
```

---

### Pestaña 1: Comercializadoras
Permite registrar y gestionar las marcas o compañías energéticas con las que colabora la consultora:
- **Alta rápida**: Campo de texto para introducir el nombre oficial de la comercializadora.
- **Tabla de Comercializadoras**: Lista con ID, Nombre y Fecha de registro.
- **Borrado con confirmación de seguridad**: Al eliminar una comercializadora, el sistema avisa de que se eliminarán también todas las tarifas asociadas para mantener la consistencia de la base de datos.

---

### Pestaña 2: Tarifas de Luz
Gestiona las ofertas eléctricas tanto de baja tensión doméstica como industrial.

#### Formulario de Alta / Edición de Tarifa de Luz:
1. **Datos Generales**:
   - **Comercializadora**: Selector desplegable con las marcas dadas de alta.
   - **Nombre de la Tarifa**: Nombre comercial de la oferta (ej. *"Plan Tranquilidad 2.0TD"*, *"Fórmula Empresa Pyme 3.0TD"*).
   - **Tipo de Tarifa**: Selección entre **2.0TD** (2 potencias, 3 energías) o **3.0TD** (6 potencias, 6 energías).
   - **Notas**: Observaciones internas sobre la oferta o condiciones particulares.
2. **Precios de Potencia (€/kW/día)**:
   - Para mayor usabilidad y evitar errores, el formulario solicita los precios en **€/kW/día** (con soporte de hasta 10 decimales).
   - Al guardar, el controlador multiplica automáticamente por 365 para persistir el término anualizado (€/kW/año) en SQLite.
   - Para 2.0TD: Precios de P1 (Punta) y P2 (Valle).
   - Para 3.0TD: Precios de P1 a P6.
3. **Precios de Energía (€/kWh)**:
   - Para 2.0TD: Precios de P1 (Punta), P2 (Llano) y P3 (Valle).
   - Para 3.0TD: Precios de P1 a P6.
   - **Precio de Excedente Solar (Opcional)**: Compensación en €/kWh para clientes con placas solares de autoconsumo.
4. **Configuración de Comisiones Comerciales**:
   - **Constructor Dinámico de Tramos por Consumo (kWh)**: Permite añadir reglas escalonadas (ej. *Hasta 2.500 kWh -> 30 €*, *De 2.501 a 5.000 kWh -> 60 €*, *Desde 5.001 kWh -> 100 €*).
   - **Constructor Dinámico de Tramos por Potencia (kW)**: Reglas escalonadas basadas en la potencia contratada.

---

### Pestaña 3: Tarifas de Gas
Gestiona el catálogo de ofertas para suministros de gas natural canalizado.

#### Formulario de Alta / Edición de Tarifa de Gas:
1. **Datos Generales**:
   - Comercializadora asociada y nombre comercial de la tarifa de gas.
   - **Tipo de Peaje (Tarifa de Acceso)**:
     - `RL.1`: Consumos hasta 5.000 kWh/año (viviendas con agua caliente o cocina).
     - `RL.2`: Consumos entre 5.000 y 15.000 kWh/año (viviendas con calefacción individual).
     - `RL.3`: Consumos entre 15.000 y 50.000 kWh/año (grandes viviendas o pequeños negocios).
     - `RL.4`: Consumos entre 50.000 y 300.000 kWh/año (pymes, panaderías, hostelería).
   - **Notas**: Observaciones internas sobre el producto.
2. **Términos de Facturación**:
   - **Término Fijo Mensual**: Coste fijo en **€/mes**.
   - **Término Variable**: Coste del gas consumido en **€/kWh**.
3. **Comisiones de Gas**:
   - Constructor de tramos escalonados por consumo anual (kWh).

---

## 2. ⚙️ Arquitectura Interna y Funcionamiento Técnico (Bajo el Capó)

El subsistema de tarifas está compuesto por:
- **Controlador de Vista**: `src/js/views/tariffs.js`
- **Filtro de Fechas de Registro**: `src/js/components/date_range_picker.js`
- **Capa de Persistencia**: `getTarifasLuz`, `addTarifaLuz`, `getTarifasGas`, `addTarifaGas` en `src/js/db.js`
- **Esquema de Tablas SQLite**: `src-tauri/src/db.rs`

### Modelo Relacional de Datos

```mermaid
erDiagram
    COMERCIALIZADORAS ||--o{ TARIFAS_LUZ : ofrece
    COMERCIALIZADORAS ||--o{ TARIFAS_GAS : ofrece

    COMERCIALIZADORAS {
        INTEGER id PK
        TEXT nombre UK
        TIMESTAMP creado_en
    }

    TARIFAS_LUZ {
        INTEGER id PK
        INTEGER comercializadora_id FK
        TEXT nombre
        TEXT tipo_tarifa "2.0TD | 3.0TD"
        REAL potencia_p1
        REAL potencia_p2
        REAL potencia_p3
        REAL potencia_p4
        REAL potencia_p5
        REAL potencia_p6
        REAL energia_p1
        REAL energia_p2
        REAL energia_p3
        REAL energia_p4
        REAL energia_p5
        REAL energia_p6
        REAL excedente
        TEXT comision_tramos_consumo "JSON"
        TEXT comision_tramos_potencia "JSON"
        TEXT notas
        INTEGER activo
        TIMESTAMP creado_en
    }

    TARIFAS_GAS {
        INTEGER id PK
        INTEGER comercializadora_id FK
        TEXT nombre
        TEXT tipo_tarifa "RL.1 | RL.2 | RL.3 | RL.4"
        REAL termino_fijo
        REAL termino_variable
        TEXT comision_tramos_consumo "JSON"
        TEXT notas
        INTEGER activo
        TIMESTAMP creado_en
    }
```

---

### Almacenamiento Estructurado de Tramos en JSON

En lugar de crear tablas relacionales rígidas para los escalados de comisiones que variarían según la comercializadora, Comparetica serializa los tramos en formato JSON directamente en los campos `comision_tramos_consumo` y `comision_tramos_potencia`:

```json
[
  { "tipo": "hasta", "hasta": 2500, "comision": 40.0 },
  { "tipo": "rango", "desde": 2501, "hasta": 5000, "comision": 75.0 },
  { "tipo": "desde", "desde": 5001, "comision": 120.0 }
]
```

#### Ventajas Técnicas:
- **Flexibilidad Total**: Permite definir tantos escalones como requiera el contrato de la comercializadora sin alterar la estructura de la base de datos SQLite.
- **Rendimiento Máximo en Memoria**: La deserialización con `JSON.parse` se produce instantáneamente en el navegador durante la evaluación de ofertas en el comparador.

---

### Componente de Filtrado por Fecha (`M3DateRangePicker`)

Para facilitar la localización de ofertas en catálogos extensos sin saturar la interfaz:
- Implementado en `src/js/components/date_range_picker.js` como una clase autónoma en JavaScript moderno adaptada a Material Design 3.
- Se integra en la barra de filtros superior de las listas (`#filter-light-date-range-container` y `#filter-gas-date-range-container`).
- Permite al asesor filtrar dinámicamente las tarifas mostradas en la tabla según el rango de fechas en que fueron dadas de alta o actualizadas (`creado_en`).
