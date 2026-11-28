<div align="center">

# 🏍️ Gupta Motors

**Enterprise Dealership ERP & Automotive Service Management Portal**

A high-performance digital dealership web portal and enterprise workshop ERP built for Gupta Motors—an authorized multi-category motorcycle dealership and service center located in Kurawali, Uttar Pradesh.

---

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Database%20%26%20Auth-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![Vercel](https://img.shields.io/badge/Vercel-Production%20Deployment-black?style=flat-square&logo=vercel&logoColor=white)](https://gupta-motors-nine.vercel.app)

</div>

<br />

## 🌟 Overview

Gupta Motors bridges physical showroom operations with a modern digital customer and workshop management experience:
- **Interactive Showroom Showcase:** High-resolution vehicle catalogs displaying detailed technical specifications, on-road price estimates, and color variants.
- **OEM Spare Parts Inventory:** Real-time catalog of genuine manufacturer parts with stock availability indicators.
- **Service Center Scheduling:** Direct online appointment bookings for periodic maintenance, computerized wheel alignments, and major overhauls.
- **Digital Job Cards:** Workshop technicians and service managers track repair progress from vehicle check-in to final inspection.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Customer["🌐 Customer Experience Portal"]
        Catalog[Vehicle Catalog & Specs]
        Parts[OEM Spare Parts Store]
        Booking[Online Service Scheduling]
        Inquiry[Quotation & Finance Inquiries]
    end

    subgraph ERP["⚙️ Dealership Operations & ERP"]
        Admin[Dealership Admin Console]
        JobCards[Digital Workshop Job Cards]
        InventoryMgr[Parts Inventory & Restock Alerts]
        CRM[Customer Relationship Ledger]
    end

    subgraph Cloud["⚡ Backend & Infrastructure"]
        SupabaseAuth[Supabase Auth & RLS]
        Postgres[(PostgreSQL Database)]
        Storage[(Media & Vehicle Image CDN)]
        VercelEdge[Vercel Global Edge Network]
    end

    Customer --> VercelEdge
    ERP --> VercelEdge
    VercelEdge --> SupabaseAuth
    SupabaseAuth --> Postgres
    SupabaseAuth --> Storage

    style Customer fill:#0f172a,stroke:#38bdf8,color:#f8fafc
    style ERP fill:#1e1b4b,stroke:#a855f7,color:#f8fafc
    style Cloud fill:#1c1917,stroke:#10b981,color:#f8fafc
```

---

## 🏬 Dealership Profile

- **Entity:** Gupta Motors (Authorized Dealership & Service Center)
- **Location:** G.T. Road, Kurawali, Mainpuri, Uttar Pradesh — 205265
- **Services:** New Two-Wheeler Sales, OEM Spare Parts, Computerized Diagnostics, Periodic Servicing.
- **Live Production URL:** [gupta-motors-nine.vercel.app](https://gupta-motors-nine.vercel.app)

---

## 💻 Tech Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Lucide Icons, Headless UI.
- **Backend-as-a-Service:** Supabase (PostgreSQL, Row-Level Security, Storage).
- **Deployment:** Vercel Global Edge Network.

---

## 🚀 Quickstart

### 1. Installation

```bash
git clone https://github.com/Riwitika/Gupta-Motors.git
cd Gupta-Motors

npm install
```

### 2. Configure Environment

Create a `.env` file in the root directory:
```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 3. Run Locally

```bash
npm run dev
```

Visit `http://localhost:5173` to test the customer portal and administrative interfaces.

---

<div align="center">
<sub>Designed & Maintained by <a href="https://github.com/Riwitika">Riwitika</a></sub>
</div>
