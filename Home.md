# 📖 Comparetica — Wiki y Documentación Oficial

Bienvenido a la documentación oficial de **Comparetica**, la aplicación de escritorio B2B diseñada para consultores y asesores energéticos en España.

Comparetica permite analizar facturas de electricidad (2.0TD / 3.0TD) y gas (RL.1), comparar ofertas frente a las tarifas del mercado libre y regulado, calcular ahorros garantizados con precisión de hasta 6 decimales y gestionar carteras de clientes, agentes y renovaciones con estricto cumplimiento normativo (LOPD/RGPD).

---

## 🧭 Estructura de la Documentación

Esta wiki está organizada con un **doble enfoque** en cada sección:
1. **Guía de Usuario / Asesor**: Orientada a la operativa práctica, interpretación de métricas y argumentación comercial.
2. **Arquitectura Interna / Bajo el Capó**: Orientada a desarrolladores, detallando flujos de datos, algoritmos matemáticos, consumo de APIs oficiales y seguridad.

### 🖥️ Módulos de la Aplicación

| # | Módulo | Descripción |
| :---: | :--- | :--- |
| **01** | **[⚡ Menú de Inicio (Precios del Día)](Menu-Inicio-Precios-del-Dia)** | Precios en tiempo real del PVPC y mercado mayorista (OMIE) vía API oficial de Red Eléctrica de España. |
| **02** | **[📊 Comparador de Facturas y Ofertas](Menu-Comparador)** | Motor de simulación de consumo anualizado, optimización de potencias y cálculo de comisiones. |
| **03** | **[👥 Cartera de Clientes y LOPD](Menu-Clientes-LOPD)** | Gestión de suministros (CUPS), estados de inactividad automática y bloqueo legal LOPD con certificado. |
| **04** | **[👔 Agentes Comerciales](Menu-Agentes)** | Administración de asesores, comisiones y asignación de cartera de clientes. |
| **05** | **[🏷️ Catálogo de Tarifas y Comercializadoras](Menu-Tarifas)** | Mantenimiento de comercializadoras, tarifas de luz/gas y matrices de comisiones. |
| **06** | **[📑 Historial de Comparativas](Menu-Historial)** | Archivo histórico, trazabilidad de contratos, scoring y reportes ejecutivos en PDF. |
| **07** | **[📅 Radar de Renovaciones](Menu-Renovaciones)** | Panel de control de contratos próximos a vencer para retención proactiva. |
| **08** | **[⚙️ Configuración y Ajustes](Menu-Ajustes)** | Identidad corporativa, seguridad de la bóveda, importador CSV y umbrales de negocio. |
| **09** | **[💾 Copias de Seguridad Cifradas](Menu-Backups)** | Exportación/importación segura, respaldos automáticos y retención inteligente. |
| **10** | **[🧙 Asistente de Inicio Rápido (Wizard)](Menu-Wizard)** | Configuración guiada en dos pasos al iniciar la aplicación por primera vez. |

---

## ⚙️ Arquitectura y Fundamentos Técnicos

Para profundizar en el diseño interno y las decisiones de ingeniería del software, consulta las guías especializadas de arquitectura:

- **[🛡️ Seguridad Zero-Plaintext y Bóveda Cifrada](Arquitectura-Seguridad)**: Cifrado en reposo con ChaCha20-Poly1305, derivación Argon2id (`vault.json`), SQLite en memoria RAM (`rusqlite::serialize`/`deserialize`), persistencia atómica (`fs::rename` con `sync_all`) y clave de emergencia no ambigua.
- **[🧮 Motor Matemático de Facturación](Arquitectura-Calculadora)**: Fórmulas exactas de facturación eléctrica 2.0TD y 3.0TD, compensación legal de excedentes fotovoltaicos (RD 244/2019), bono social, gas natural (tarifas RL) y proyección anualizada a 365 días.
- **[🔌 Capa IPC, Bus de Eventos y DOM](Arquitectura-IPC-Eventos)**: Capa de abstracción Tauri IPC v1/v2, bus reactivo con catálogo inmutable `APP_EVENTS`, saneamiento del DOM sin monkey-patching y sistema unificado de notificaciones toast y modales M3.

---

## 📄 Licencia Abierta

Este proyecto se distribuye bajo los términos de la licencia **[GNU Affero General Public License v3.0 (AGPL-3.0-or-later)](https://github.com/MrTech0/Comparetica/blob/main/LICENSE)**.
