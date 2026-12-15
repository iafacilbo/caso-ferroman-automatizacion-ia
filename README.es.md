🇺🇸 [English](README.md) | 🇪🇸 Español

# Caso FERROMAN: automatización comercial y operativa con IA

> *EN: Case study — AI-driven automation for a Bolivian lubricants and parts distributor: a WhatsApp AI assistant for lead qualification (FastAPI + Claude + Meta Cloud API), a live Odoo sales dashboard with per-seller access, value-per-minute visit routing and warehouse/Odoo synchronization.*

**Como Administrador de Operaciones y Automatización IA en FERROMAN S.R.L. (distribuidor oficial de Liqui Moly en Bolivia), diseñé y construí un conjunto de herramientas que conectan WhatsApp, Odoo y modelos de IA para atender clientes, priorizar ventas y ordenar la operación.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Claude API](https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white) ![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?style=flat-square&logo=whatsapp&logoColor=white) ![PostgreSQL / Neon](https://img.shields.io/badge/PostgreSQL%20%2F%20Neon-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Odoo API](https://img.shields.io/badge/Odoo%20API-714B67?style=flat-square&logo=odoo&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=white) ![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)

> **Nota:** Proyecto desarrollado para FERROMAN; código y datos son propiedad del cliente. Este repositorio documenta el caso sin código fuente, sin datos de clientes ni cifras internas.

Período: septiembre – diciembre de 2026 · Santa Cruz de la Sierra, Bolivia.

---

## Problema

- Las consultas por WhatsApp llegaban a toda hora y se respondían a mano, con demoras, respuestas técnicas inconsistentes (viscosidades, normas de aceite) y leads que no quedaban registrados en el CRM.
- La gerencia no tenía una vista en tiempo real del rendimiento comercial: los datos estaban en Odoo pero no en una forma accionable para jefes y vendedores.
- Las rutas de visita se armaban por intuición; una parte grande del padrón de clientes aportaba muy poco a la facturación y llenaba las rutas.
- El almacén físico no coincidía con las ubicaciones registradas en Odoo.

## Solución

### 1. «Andrea»: asistente de WhatsApp con IA para atención y calificación de leads

- Webhook en **FastAPI** que responde a Meta en menos de 1 segundo y procesa la conversación en segundo plano; validación de firma HMAC-SHA256.
- Cerebro con **Claude** y *prompt caching* sobre un corpus técnico del catálogo, con **candados deterministas**: el modelo no inventa viscosidades ni precios, está obligado a usar herramientas de código (búsqueda en catálogo, precio minorista oficial, elección de aceite por reglas fijas, asignación de asesor por zona).
- Derivación al vendedor de la zona y alta automática de **leads en Odoo CRM** (XML-RPC).
- **Bandeja web** para que una persona supervise y tome el control de cualquier conversación.
- Interruptor de emergencia, degradación automática a un motor determinista si falla la API de IA, y métricas con teléfonos anonimizados (hash con sal).

### 2. Tablero Comercial sobre Odoo en vivo

- Ranking de vendedores, metas, clientes del mes y 7 señales de alerta con umbrales configurables.
- **El jefe ve todo; cada vendedor solo lo suyo**, garantizado por una prueba automática de alcance.
- Cliente de Odoo de **solo lectura** con lista blanca de métodos y modelos; sirve los últimos datos buenos si Odoo no responde.
- Informe por vendedor imprimible en PDF.

### 3. Ruteo inteligente de visitas

- Prioriza por **valor esperado por minuto** (probabilidad de compra × ticket esperado ÷ tiempo de parada y traslado), no por kilómetros.
- Rutas diarias para 4 vendedores listas para pegar en WhatsApp, con el porqué de cada parada respaldado por datos de Odoo.
- Geocodificación con OpenStreetMap sin costo.

### 4. Operación y datos

- Clasificación ABC de movimientos de inventario y zonificación del almacén; carga de ubicaciones en Odoo para que el almacén físico tenga su espejo digital.
- Cartera de contacto asistido por WhatsApp repartida por vendedor, con registro en Odoo.
- Catálogos por rubro y artes de precios generados desde Odoo; videos de producto con IA para redes sociales.

## Arquitectura (asistente «Andrea»)

```mermaid
flowchart TD
    C["Cliente en WhatsApp"] -->|"mensaje"| META["Meta WhatsApp Cloud API"]
    META -->|"webhook firmado"| API["Backend FastAPI<br/>(Docker en Render)"]
    API -->|"200 OK inmediato"| META
    API --> DB[("PostgreSQL<br/>conversaciones · leads")]
    API --> IA["Claude + prompt caching"]
    IA <-->|"tool calling"| H["Herramientas deterministas<br/>catálogo · precio · aceite · zona"]
    IA -->|"respuesta"| META
    IA -->|"lead calificado"| ODOO["Odoo CRM"]
    API <--> B["Bandeja web<br/>supervisión humana"]
    CRON["Cron externo"] -->|"tareas periódicas"| API
```

## Arquitectura (Tablero y Ruteo)

```mermaid
flowchart LR
    ODOO[("Odoo<br/>ventas · clientes · inventario")] -->|"XML-RPC solo lectura"| TC["Tablero Comercial<br/>FastAPI + caché"]
    TC --> J["Vista jefe<br/>(todo)"]
    TC --> V["Vista vendedor<br/>(solo lo suyo)"]
    ODOO --> RU["Ruteo inteligente<br/>valor esperado / minuto"]
    OSM["OpenStreetMap"] --> RU
    RU --> W["Rutas diarias<br/>para WhatsApp"]
```

## Capturas

Por confidencialidad no se publican capturas de los sistemas (contienen datos comerciales y de clientes). Los diagramas de arriba describen la arquitectura.

## Resultados

- **Andrea estuvo en uso en producción** sobre la API oficial de WhatsApp, con **168 pruebas automatizadas** (catálogo, prescripción de aceite, niveles de producto, escalamiento, conversación completa e infraestructura).
- *Prompt caching* del corpus técnico: las lecturas de caché cuestan una fracción (≈10 %) del precio normal de entrada, lo que mantiene el costo por conversación en centavos de dólar.
- **Tablero Comercial** construido sobre Odoo en vivo, con verificación automática de separación entre vendedores y de cuadratura de cifras contra Odoo.
- **Ruteo:** cobertura de clientes geolocalizados del 23 % al 29 % en septiembre de 2026 (del 34 % al 45 % ponderado por facturación) **sin costo**, y rutas diarias para 4 vendedores.
- Cartera de contacto asistido con más de 500 clientes repartidos por vendedor, y ubicaciones del almacén cargadas en Odoo.

## Mi rol

Administrador de Operaciones y Automatización IA (septiembre – 11 de diciembre de 2026). Diagnóstico, diseño, desarrollo, despliegue y capacitación de punta a punta, como único responsable técnico.

## Stack

Python · FastAPI · Uvicorn · Claude API (tool calling, prompt caching) · Meta WhatsApp Cloud API · PostgreSQL (Neon) · SQLite · Odoo (XML-RPC) · Docker · Render · OpenStreetMap · cron-job.org

## Derechos

© 2026 Ivan Fabricio Pedraza Araujo. **Todos los derechos reservados.** Este repositorio es un caso de estudio documental: no contiene código fuente, credenciales ni datos del cliente.
