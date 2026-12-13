# AqarCore — WordPress Real Estate Engine & CRM Showcase

A full-featured **WordPress real estate plugin** engineered for developers, brokerages, and multi-compound property portals—combining an **inventory & follow-up dashboard**, **6-step simplified editors**, **multi-appearance visual identity engine** (`Classic`, `Architectural`, `Northlight`), **51-column Excel/CSV importer**, **Cloudflare Turnstile anti-spam**, and an **integrated Leads & Viewing CRM**.

> **Portfolio Showcase Notice:** Per confidentiality and intellectual-property rules, this repository contains **UI documentation, architecture overview, and sanitized admin screenshots only**—no plugin source code or client website URLs are included.

![WordPress](https://img.shields.io/badge/WordPress-Custom%20Plugin%20v2.12.0-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-Backend%20Architecture-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Cloudflare Turnstile](https://img.shields.io/badge/Cloudflare-Turnstile%20Protected-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Bilingual](https://img.shields.io/badge/UI-Arabic%20RTL%20%26%20English-059669?style=for-the-badge)

---

## Visual Admin & Workspace Preview

### 1. Inventory & Follow-Up Dashboard
![Inventory Dashboard](./assets/01-inventory-dashboard.png)

> **At a Glance:** Real-time visibility across total property records (`120` sample units), publication states, availability (`available`, `reserved`, `sold`), sale vs. rental breakdowns, missing-field health checks, and pending customer inquiries/viewings.

### 2. Filterable Property Records Explorer
![Property Records Filters](./assets/02-property-records-filters.png)

### 3. Visual Identity Engine, Live Preview & Shortcode Guide
![Visual Identity Live Preview](./assets/03-visual-identity-live-preview.png)

### 4. Layout Presets & Component Width Controls
![Layout & Appearance Settings](./assets/04-layout-appearance-settings.png)

### 5. Security (Cloudflare Turnstile) & Financing Calculator Settings
![Security Turnstile & Financing](./assets/05-security-turnstile-financing.png)

### 6. Simplified 6-Step Project Editor
![Simplified Project Editor](./assets/06-simplified-project-editor.png)

### 7. Simplified 6-Step Property Editor
![Simplified Property Editor](./assets/07-simplified-property-editor.png)

### 8. Integrated Customer Requests & Viewing Bookings CRM
![CRM Leads Pipeline](./assets/08-crm-leads-pipeline.png)

### 9. Lead Intake & Follow-Up Record Editor
![Add Customer Request Form](./assets/09-crm-add-customer-request.png)

---

## Core System Capabilities

- **Multi-Appearance Design System (`Classic` · `Architectural` · `Northlight`):** Switchable visual identities with per-appearance saved palettes, independent property/project page widths (up to `1440px`), and an interactive **Live Desktop/Mobile Preview** before saving.
- **Simplified 6-Step Creation Wizards:** Guided workflows for both **Real Estate Projects** and **Property Units** (*Basics → Prices & Payments → Location & Landmarks → Media → Details & Contact → Review*) with explicit save & recovery paths alongside native WordPress editors.
- **Integrated Leads & Viewing CRM:** Tracks both general **Inquiries** and scheduled **Viewing Bookings** with quota enforcement (per phone number across inquiries and active viewing targets), appointment slot management, follow-up statuses, retention policies, and **Excel/CSV export**.
- **Anti-Spam & Abuse Protection:** Independent **Cloudflare Turnstile** protection toggles for viewing bookings and consultation forms with server-side hostname and action verification.
- **Interactive Buyer Tools:** Instant multi-criteria search & filter bar, guest favorites, up to 5-unit side-by-side financial/technical comparison table, dynamic installment/down-payment calculator, and consultant-first WhatsApp/phone routing.
- **Bulk Inventory Ingestion:** Built-in **51-column Excel/CSV importer** supporting mapped updates/clears, project/type/geography taxonomy linking, landmarks, and floor breakdowns.

---

## System Architecture

```mermaid
flowchart LR
    subgraph ADMIN["Admin Workspace"]
        DASH["Inventory Dashboard"]
        WIZ["6-Step Project & Unit Wizards"]
        IMP["51-Column CSV/Excel Importer"]
        STYLE["Appearance & Live Preview Studio"]
    end

    subgraph ENGINE["AqarCore Engine"]
        CPT["Projects, Units & Leads CPTs"]
        SC["Shortcode & Archive Dispatcher"]
        SEC["Turnstile & Quota Guards"]
    end

    subgraph FRONT["Public Portal & CRM"]
        UI["Classic / Architectural / Northlight UI"]
        COMP["Search, Favorites & 5-Unit Comparison"]
        CRM["Leads Pipeline & Excel Export"]
    end

    ADMIN --> ENGINE
    ENGINE --> FRONT
    UI -->|Protected Inquiry / Viewing| SEC
    SEC --> CRM
```

---

## Builder & Shortcode Integration

AqarCore decouples property logic from the host WordPress theme/page builder (supporting **Breakdance**, **Elementor**, and **Gutenberg**) through modular shortcodes:

| Capability | Shortcode Surface |
| :--- | :--- |
| **Single Unit & Project Pages** | `[aqar_single_unit]`, `[aqar_single_project]` |
| **Unified Archive Dispatcher** | `[aqar_archive]`, `[aqar_projects]` |
| **Search, Favorites & Leads** | `[aqar_search_bar]`, `[aqar_favorites]`, `[aqar_lead_form]`, `[aqar_whatsapp_btn]` |

---

## Tech Stack & Ecosystem

| Layer | Technologies & Standards |
| :--- | :--- |
| **Platform** | WordPress Custom Plugin Architecture (Bilingual Admin: Arabic RTL & English) |
| **Security & Validation** | Cloudflare Turnstile, Nonce & Capability Enforcement, Server-Side Form Quotas |
| **Data & Ingestion** | Custom Post Types & Taxonomies, 51-Column CSV/Excel Importer & Lead Exporter |
| **Mapping & Media** | Bundled Leaflet Maps, Self-Hosted Arabic Web Fonts, Responsive Gallery & Masterplan Viewer |
| **Builder Compatibility** | Theme-Agnostic Shortcode Integration (Breakdance, Elementor, Gutenberg) |

---

## Project Structure

```text
.
├── assets/
│   ├── 01-inventory-dashboard.png
│   ├── 02-property-records-filters.png
│   ├── 03-visual-identity-live-preview.png
│   ├── 04-layout-appearance-settings.png
│   ├── 05-security-turnstile-financing.png
│   ├── 06-simplified-project-editor.png
│   ├── 07-simplified-property-editor.png
│   ├── 08-crm-leads-pipeline.png
│   └── 09-crm-add-customer-request.png
├── .gitignore
└── README.md
```
