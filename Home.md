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
| **03** | **Asistente de Estudio (Wizard)** | Flujo guiado paso a paso para la confección y guardado de estudios comparativos. | ⏳ En elaboración |
| **04** | **Historial de Comparativas** | Archivo histórico, filtrado dinámico y exportación ejecutiva de informes en PDF. | ⏳ En elaboración |
| **05** | **Cartera de Clientes y LOPD** | Gestión de suministros (CUPS), estados de inactividad automática y bloqueo legal LOPD con certificado. | ⏳ En elaboración |
| **06** | **Catálogo de Tarifas (CRUD)** | Mantenimiento y actualización de comercializadoras, tarifas de luz/gas e importación masiva CSV. | ⏳ En elaboración |
| **07** | **Agentes Comerciales** | Administración de asesores, comisiones y asignación de cartera de clientes. | ⏳ En elaboración |
| **08** | **Radar de Renovaciones** | Panel de control de contratos próximos a vencer para retención proactiva. | ⏳ En elaboración |
| **09** | **Configuración y Ajustes** | Personalización corporativa (logotipo, datos fiscales) y umbrales de alerta. | ⏳ En elaboración |
| **10** | **Copias de Seguridad (Backups)** | Exportación/importación segura y retención automática de backups cifrados. | ⏳ En elaboración |

---

## 🛡️ Pilares Tecnológicos y de Seguridad

- **Zero-Plaintext Compliance**: Base de datos SQLite cifrada en reposo mediante ChaCha20-Poly1305 y derivación Argon2id (`vault.json`). Operaciones de descifrado y manipulación 100% en memoria (`rusqlite::serialize`/`deserialize`).
- **Persistencia Atómica**: Escrituras resistentes a caídas mediante reemplazo atómico en disco (`fs::rename` con sincronización física de buffers).
- **Frontend Moderno y Ligero**: Vanilla JavaScript (ES Modules) con sistema de diseño Material Design 3, sin dependencias pesadas ni frameworks superfluos.
- **Licencia Abierta**: Proyecto publicado bajo la licencia [GNU AGPLv3](https://github.com/MrTech0/Comparetica/blob/main/LICENSE).
