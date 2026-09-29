# ⚡ Menú de Inicio: Precios del Día y Mercado Regulado

El **Menú de Inicio** es el panel de control principal (*Dashboard*) que se presenta al iniciar Comparetica o al pulsar en la opción **Inicio** de la barra de navegación lateral. Su objetivo es proporcionar al asesor energético una visión panorámica y actualizada en tiempo real de los precios del mercado eléctrico español para la jornada en curso.

---

## 1. 🎯 Visión Funcional (Guía del Asesor)

### ¿Qué valor aporta esta pantalla en la asesoría energética?
En el mercado eléctrico español, los consumidores con tarifa regulada (**PVPC - Precio Voluntario para el Pequeño Consumidor**, tarifa 2.0TD) pagan la energía a un precio variable hora a hora según la cotización del mercado mayorista operado por OMIE y liquidado por Red Eléctrica de España.

Esta vista permite al consultor:
1. **Evaluar la competitividad del mercado libre vs regulado**: Comparar al instante el precio medio del PVPC de hoy con las tarifas fijas ofrecidas por las comercializadoras del mercado libre.
2. **Explicar la volatilidad al cliente**: Mostrar visualmente cómo fluctúa el precio a lo largo de las 24 horas y justificar por qué una tarifa fija o con discriminación horaria puede protegerle de picos de precio imprevistos.
3. **Identificar oportunidades de ahorro horarias**: Determinar en qué tramos horarios se concentran los precios más bajos (*Valle*) y más altos (*Punta*) para recomendar optimizaciones de hábitos de consumo o programación de cargas (vehículo eléctrico, climatización, acumuladores).

---

### Componentes de la Interfaz

```
+-------------------------------------------------------------------------------+
| Sábado, 20 de septiembre de 2026                 [Sincronizado: 13:05:22] [🔄] |
+-------------------------------------------------------------------------------+
|  +-------------------------------+   +-------------------------------+        |
|  | Precio Medio PVPC (Luz)       |   | Precio Mercado Mayorista      |        |
|  | 0.11842 €/kWh                 |   | 68.45 €/MWh                   |        |
|  | Media diaria para particulares|   | Precio medio pool diario OMIE |        |
|  +-------------------------------+   +-------------------------------+        |
+-------------------------------------------------------------------------------+
|  Desglose de Precios Regulados por Horas (PVPC)                               |
|  +-----------------+  +-----------------+  +-----------------+                |
|  | 00:00 - 01:00   |  | 01:00 - 02:00   |  | 13:00 - 14:00   |  ... [24h]     |
|  | 0.09841 €       |  | 0.08920 €       |  | 0.14510 €       |                |
|  | [Valle]         |  | [Valle]         |  | [Punta]         |                |
|  +-----------------+  +-----------------+  +-----------------+                |
+-------------------------------------------------------------------------------+
```

#### 1. Cabecera de Sincronización
- **Etiqueta de Fecha**: Muestra el día de la semana y la fecha completa correspondiente a la curva de precios consultada.
- **Hora de Sincronización**: Indica la hora, minuto y segundo exactos en los que se realizó la última llamada con éxito a los servidores oficiales.
- **Botón de Refresco Manual (`🔄`)**: Permite forzar una actualización bajo demanda de los datos sin recargar la aplicación ni reiniciar la sesión.

#### 2. Tarjetas de Resumen Ejecutivo (KPIs)
- **Precio Medio PVPC (Luz)**: 
  - Media aritmética de los valores PVPC disponibles en la respuesta de REE para el término de energía.
  - Expresado en **€/kWh con 5 decimales** (por ejemplo: `0.11842 €/kWh`), que es la precisión estándar utilizada en las facturas de electricidad de baja tensión (2.0TD).
- **Precio del Mercado Mayorista (MWh)**:
  - Precio medio de casación de la energía en el mercado diario español (*pool* eléctrico OMIE).
  - Expresado en **€/MWh con 2 decimales** (por ejemplo: `68.45 €/MWh`).
  - Si REE no devuelve valores del indicador mayorista, se muestra **No disponible**. No se estima este precio a partir del PVPC.

#### 3. Rejilla Horaria de 24 Horas
La rejilla genera una tarjeta por cada valor horario recibido de REE, normalmente 24. Cada tarjeta muestra un intervalo de 60 minutos (`HH:00 - HH:00`):
- **Precio del kWh**: Importe exacto en euros con 5 decimales.
- **Badge de Categorización Dinámica**:
  - 🟢 **Valle**: Precio situado en el tercio inferior del rango entre mínimo y máximo del día.
  - 🟡 **Llano**: Tramo con precios intermedios.
  - 🔴 **Punta**: Precio situado en el tercio superior de ese rango. No significa que cada grupo contenga exactamente ocho horas ni corresponde al calendario de peajes.
- **Resalte de Hora Actual**: La tarjeta que coincide con la hora del reloj del equipo se destaca automáticamente con un borde perimetral en color primario y sombra proyectada para ubicar al asesor en el momento presente de un solo vistazo.

---

## 2. ⚙️ Arquitectura Interna y Funcionamiento Técnico (Bajo el Capó)

El código fuente que gobierna esta vista se encuentra implementado en el módulo:
- **Controlador JavaScript**: `src/js/views/home.js`
- **Plantilla HTML**: Contenedor `<section id="section-home">` en `src/index.html`

### Diagrama de Secuencia del Ciclo de Vida

```mermaid
sequenceDiagram
    autonumber
    actor Asesor as Asesor / Usuario
    participant View as Vista Home (DOM)
    participant HomeJS as src/js/views/home.js
    participant REE as API REE (apidatos.ree.es)

    Asesor->>View: Accede a Inicio o pulsa botón refresco
    View->>HomeJS: initHomeView() / loadMarketData()
    HomeJS->>View: Mostrar #market-loader, ocultar grid y error
    HomeJS->>REE: GET /datos/mercados/precios-mercados-tiempo-real (Hoy)

    alt Petición exitosa con datos de hoy
        REE-->>HomeJS: HTTP 200 con payload JSON
    else Error de conexión o datos de hoy aún no publicados
        Note over HomeJS,REE: Fallback automático a las últimas 24h
        HomeJS->>REE: GET /datos/mercados/precios-mercados-tiempo-real (Ayer)
        REE-->>HomeJS: HTTP 200 con datos de ayer
        HomeJS->>View: Notificar fecha "(Precios de ayer)"
    end

    HomeJS->>HomeJS: Extraer indicadores 1001 (PVPC) y 600 (Spot)
    HomeJS->>HomeJS: Calcular medias y rangos de precios (Valle/Llano/Punta)
    HomeJS->>View: Inyectar #market-avg-kwh y #market-avg-mwh
    HomeJS->>View: Construir una tarjeta por valor horario recibido
    HomeJS->>View: Ocultar #market-loader y mostrar #market-hourly-grid
```

---

### Integración con la API Oficial de Red Eléctrica de España (REE)

Comparetica se conecta directamente con el servicio público oficial **e·sios / API Datos de REE** sin intermediarios ni servidores proxy externos:

```http
GET https://apidatos.ree.es/es/datos/mercados/precios-mercados-tiempo-real?start_date=YYYY-MM-DDT00:00&end_date=YYYY-MM-DDT23:59&time_trunc=hour&_={TIMESTAMP}
```

#### Evasión de Respuestas Cacheadas (Cache Busting)
Se añade el parámetro dinámico `_=${Date.now()}` para reducir la reutilización de respuestas cacheadas. No sustituye la comprobación de la fecha y el contenido recibidos.

#### Indicadores Consumidos del Payload JSON
De la colección `json.included`, la función `fetchDayData(date)` localiza:
1. **Indicador PVPC**: `item.id === '1001' || item.type === 'PVPC'`
   - Proporciona el array `attributes.values` del término de energía en **€/MWh**.
2. **Indicador Mercado Spot OMIE**: `item.id === '600' || item.type.includes('spot')`
   - Proporciona el array `attributes.values` con la casación horaria del mercado mayorista en **€/MWh**.

---

### Fórmulas Matemáticas y Normalización

#### 1. Conversión de Unidades
La API de REE suministra los precios por megavatio-hora (€/MWh). Para obtener el precio comercial de facturación por kilovatio-hora (€/kWh):
$$\text{Precio}_{\text{kWh}} = \frac{\text{Precio}_{\text{MWh}}}{1000}$$

#### 2. Media Aritmética del PVPC
$$\text{Media}_{\text{PVPC}} = \frac{1}{N} \sum_{i=1}^{N} \text{valor}_i \quad (\text{en €/MWh, N valores recibidos})$$
$$\text{Media}_{\text{kWh}} = \frac{\text{Media}_{\text{PVPC}}}{1000} \quad (\text{en €/kWh, con 5 decimales})$$

#### 3. Media del Mercado Mayorista (Spot)
Si el array del mercado spot está disponible:
$$\text{Media}_{\text{Spot}} = \frac{1}{N} \sum_{i=1}^{N} \text{spot}_i \quad (\text{en €/MWh, con 2 decimales})$$

Si el indicador spot falta o no contiene valores, se muestra **No disponible**. Un precio mayorista de cero sí es un valor válido y se muestra como tal. Este comportamiento se verifica en `test/home_market.test.js`.

---

### Algoritmo de Segmentación Dinámica de Tramos

En lugar de aplicar una franja horaria rígida, la función `renderHourlyGrid(values)` analiza la distribución real de precios de la jornada para reflejar fielmente la dispersión del día:

1. Se determinan el precio mínimo ($P_{\min}$) y máximo ($P_{\max}$) del día.
2. Se calcula la amplitud del rango diario:
   $$\text{Rango} = P_{\max} - P_{\min}$$
3. Se fijan los umbrales de partición en tres bandas uniformes:
   $$\text{Umbral}_{\text{Valle}} = P_{\min} + \frac{\text{Rango}}{3}$$
   $$\text{Umbral}_{\text{Llano}} = P_{\min} + \frac{2 \times \text{Rango}}{3}$$
4. Cada hora se clasifica según su valor:
   - **Valle**: $\text{Precio} \le \text{Umbral}_{\text{Valle}}$
   - **Llano**: $\text{Umbral}_{\text{Valle}} < \text{Precio} \le \text{Umbral}_{\text{Llano}}$
   - **Punta**: $\text{Precio} > \text{Umbral}_{\text{Llano}}$

---

### Resiliencia y Tolerancia a Fallos

1. **Retraso de Publicación en REE (Fallback a 24h)**:
   - Si la consulta de hoy falla o no contiene valores PVPC, la app intenta consultar el día anterior.
   - Comparetica captura la excepción de forma transparente (`try / catch`) y solicita automáticamente los datos del día anterior (`today - 24h`).
   - La interfaz advierte al usuario de forma clara en la cabecera:
     *(Precios de ayer - Los de hoy no se han publicado aún)*.
2. **Modo Sin Conexión / Fallo de Red**:
   - Si no hay acceso a internet o el servidor oficial está caído, se oculta el spinner de carga y se muestra un aviso de contingencia delimitado en `#market-error`:
     *"Error al obtener los precios de fuentes oficiales (REE). Por favor, comprueba tu conexión a internet o inténtalo más tarde."*
   - La aplicación no se bloquea ni interrumpe la navegación hacia otros módulos (como el Comparador o la Cartera de Clientes, que funcionan 100% offline con la base de datos local).
