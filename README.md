🇺🇸 English | 🇪🇸 [Español](README.es.md)

# FERROMAN Case Study: Sales and Operations Automation with AI

> Case study — AI-driven automation for a Bolivian lubricants and parts distributor: a WhatsApp AI assistant for lead qualification (FastAPI + Claude + Meta Cloud API), a live Odoo sales dashboard with per-seller access, value-per-minute visit routing and warehouse/Odoo synchronization.

**As Operations and AI Automation Administrator at FERROMAN S.R.L. (official Liqui Moly distributor in Bolivia), I designed and built a set of tools that connect WhatsApp, Odoo and AI models to serve customers, prioritize sales and organize operations.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Claude API](https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white) ![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?style=flat-square&logo=whatsapp&logoColor=white) ![PostgreSQL / Neon](https://img.shields.io/badge/PostgreSQL%20%2F%20Neon-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Odoo API](https://img.shields.io/badge/Odoo%20API-714B67?style=flat-square&logo=odoo&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=white) ![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)

> **Note:** Project developed for FERROMAN; code and data are the client's property. This repository documents the case without source code, client data or internal figures.

Period: September – December 2026 · Santa Cruz de la Sierra, Bolivia.

---

## Problem

- WhatsApp inquiries arrived at all hours and were answered by hand, with delays, inconsistent technical answers (viscosities, oil standards) and leads that never made it into the CRM.
- Management had no real-time view of sales performance: the data was in Odoo but not in an actionable form for managers and salespeople.
- Visit routes were planned by intuition; a large part of the customer base contributed very little to revenue and filled up the routes.
- The physical warehouse did not match the locations recorded in Odoo.

## Solution

### 1. "Andrea": a WhatsApp AI assistant for customer service and lead qualification

- **FastAPI** webhook that answers Meta in under 1 second and processes the conversation in the background; HMAC-SHA256 signature validation.
- A **Claude**-based brain with *prompt caching* over a technical corpus of the catalog, with **deterministic locks**: the model does not invent viscosities or prices and is required to use code tools (catalog search, official retail price, oil selection by fixed rules, advisor assignment by zone).
- Handoff to the salesperson of the zone and automatic creation of **leads in Odoo CRM** (XML-RPC).
- **Web inbox** so a person can supervise and take over any conversation.
- Kill switch, automatic fallback to a deterministic engine if the AI API fails, and metrics with anonymized phone numbers (salted hash).

### 2. Commercial Dashboard on live Odoo

- Seller ranking, targets, customers of the month and 7 alert signals with configurable thresholds.
- **The manager sees everything; each salesperson sees only their own**, guaranteed by an automated scope test.
- **Read-only** Odoo client with an allowlist of methods and models; serves the last good data if Odoo does not respond.
- Per-seller report printable as PDF.

### 3. Smart visit routing

- Prioritizes by **expected value per minute** (purchase probability × expected ticket ÷ stop and travel time), not by kilometers.
- Daily routes for 4 salespeople ready to paste into WhatsApp, with the reason for each stop backed by Odoo data.
- Free geocoding with OpenStreetMap.

### 4. Operations and data

- ABC classification of inventory movements and warehouse zoning; loading of locations into Odoo so the physical warehouse has a digital mirror.
- WhatsApp-assisted contact portfolio assigned per salesperson, with logging in Odoo.
- Catalogs by product line and price artwork generated from Odoo; AI product videos for social media.

## Architecture ("Andrea" assistant)

```mermaid
flowchart TD
    C["Customer on WhatsApp"] -->|"message"| META["Meta WhatsApp Cloud API"]
    META -->|"signed webhook"| API["FastAPI backend<br/>(Docker on Render)"]
    API -->|"immediate 200 OK"| META
    API --> DB[("PostgreSQL<br/>conversations · leads")]
    API --> IA["Claude + prompt caching"]
    IA <-->|"tool calling"| H["Deterministic tools<br/>catalog · price · oil · zone"]
    IA -->|"reply"| META
    IA -->|"qualified lead"| ODOO["Odoo CRM"]
    API <--> B["Web inbox<br/>human supervision"]
    CRON["External cron"] -->|"periodic tasks"| API
```

## Architecture (Dashboard and Routing)

```mermaid
flowchart LR
    ODOO[("Odoo<br/>sales · customers · inventory")] -->|"read-only XML-RPC"| TC["Commercial Dashboard<br/>FastAPI + cache"]
    TC --> J["Manager view<br/>(everything)"]
    TC --> V["Salesperson view<br/>(own data only)"]
    ODOO --> RU["Smart routing<br/>expected value / minute"]
    OSM["OpenStreetMap"] --> RU
    RU --> W["Daily routes<br/>for WhatsApp"]
```

## Screenshots

For confidentiality, no screenshots of the systems are published (they contain commercial and customer data). The diagrams above describe the architecture.

## Results

- **Andrea was in production use** on the official WhatsApp API, with **168 automated tests** (catalog, oil prescription, product tiers, escalation, full conversation and infrastructure).
- *Prompt caching* of the technical corpus: cache reads cost a fraction (≈10%) of the normal input price, which keeps the cost per conversation at cents of a dollar.
- **Commercial Dashboard** built on live Odoo, with automated checks for separation between salespeople and for figures reconciling against Odoo.
- **Routing:** geolocated customer coverage went from 23% to 29% in September 2026 (from 34% to 45% weighted by revenue) **at no cost**, plus daily routes for 4 salespeople.
- Assisted-contact portfolio of more than 500 customers assigned per salesperson, and warehouse locations loaded into Odoo.

## My role

Operations and AI Automation Administrator (September – December 11, 2026). Diagnosis, design, development, deployment and training end to end, as the sole technical owner.

## Stack

Python · FastAPI · Uvicorn · Claude API (tool calling, prompt caching) · Meta WhatsApp Cloud API · PostgreSQL (Neon) · SQLite · Odoo (XML-RPC) · Docker · Render · OpenStreetMap · cron-job.org

## Rights

© 2026 Ivan Fabricio Pedraza Araujo. **All rights reserved.** This repository is a documentary case study: it contains no source code, credentials or client data.
