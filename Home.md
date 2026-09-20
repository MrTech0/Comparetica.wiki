# 📖 Comparetica — Wiki y Documentación Oficial

Bienvenido a la documentación oficial de **Comparetica**, la aplicación de escritorio B2B diseñada para consultores y asesores energéticos en España.

Comparetica permite analizar facturas de electricidad (2.0TD / 3.0TD) y gas (RL.1), comparar ofertas frente a las tarifas del mercado libre y regulado, calcular ahorros garantizados con precisión de hasta 6 decimales y gestionar carteras de clientes, agentes y renovaciones con estricto cumplimiento normativo (LOPD/RGPD).

---

## 🧭 Estructura de la Documentación

Esta wiki está organizada con un **doble enfoque** en cada sección:
1. **Guía de Usuario / Asesor**: Orientada a la operativa práctica, interpretación de métricas y argumentación comercial.
2. **Arquitectura Interna / Bajo el Capó**: Orientada a desarrolladores, detallando flujos de datos, algoritmos matemáticos, consumo de APIs oficiales y seguridad.

### 🖥️ Módulos de la Aplicación

| # | Módulo | Descripción | Estado |
| :---: | :--- | :--- | :---: |
| **01** | **[⚡ Menú de Inicio (Precios del Día)](Menu-Inicio-Precios-del-Dia)** | Precios en tiempo real del PVPC y mercado mayorista (OMIE) vía API oficial de Red Eléctrica de España. | ✅ Documentado |
| **02** | **[📊 Comparador de Facturas y Ofertas](Menu-Comparador)** | Motor de simulación de consumo anualizado, optimización de potencias y cálculo de comisiones. | ✅ Documentado |
| **03** | **[👥 Cartera de Clientes y LOPD](Menu-Clientes-LOPD)** | Gestión de suministros (CUPS), estados de inactividad automática y bloqueo legal LOPD con certificado. | ✅ Documentado |
| **04** | **[👔 Agentes Comerciales](Menu-Agentes)** | Administración de asesores, comisiones y asignación de cartera de clientes. | ✅ Documentado |
| **05** | **[🏷️ Catálogo de Tarifas y Comercializadoras](Menu-Tarifas)** | Mantenimiento de comercializadoras, tarifas de luz/gas y matrices de comisiones. | ✅ Documentado |
| **06** | **[📑 Historial de Comparativas](Menu-Historial)** | Archivo histórico, trazabilidad de contratos, scoring y reportes ejecutivos en PDF. | ✅ Documentado |
| **07** | **[📅 Radar de Renovaciones](Menu-Renovaciones)** | Panel de control de contratos próximos a vencer para retención proactiva. | ✅ Documentado |
| **08** | **[⚙️ Configuración y Ajustes](Menu-Ajustes)** | Identidad corporativa, seguridad de la bóveda, importador CSV y umbrales de negocio. | ✅ Documentado |
| **09** | **[💾 Copias de Seguridad Cifradas](Menu-Backups)** | Exportación/importación segura, respaldos automáticos y retención inteligente. | ✅ Documentado |
| **10** | **[🧙 Asistente de Inicio Rápido (Wizard)](Menu-Wizard)** | Configuración guiada en dos pasos al iniciar la aplicación por primera vez. | ✅ Documentado |

---

## 🛡️ Pilares Tecnológicos y de Seguridad

- **Zero-Plaintext Compliance**: Base de datos SQLite cifrada en reposo mediante ChaCha20-Poly1305 y derivación Argon2id (`vault.json`). Operaciones de descifrado y manipulación 100% en memoria (`rusqlite::serialize`/`deserialize`).
- **Persistencia Atómica**: Escrituras resistentes a caídas mediante reemplazo atómico en disco (`fs::rename` con sincronización física de buffers).
- **Frontend Moderno y Ligero**: Vanilla JavaScript (ES Modules) con sistema de diseño Material Design 3, sin dependencias pesadas ni frameworks superfluos.
- **Licencia Abierta**: Proyecto publicado bajo la licencia [GNU AGPLv3](https://github.com/MrTech0/Comparetica/blob/main/LICENSE).
