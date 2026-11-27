<div align="center">

<img src="Docs/banner.png" alt="Tawlax Restaurant OS Banner" width="100%" />

# Tawlax (Tawla) | نظام تشغيل وإدارة المطاعم المتكامل

**نظام POS وإدارة مطاعم لحظي عبر QR و WebSockets مبني بـ Django REST + Channels و Next.js 16 — Full-Stack Real-Time Restaurant Operating System & POS**

[![Next.js](https://img.shields.io/badge/Next.js-16_%7C_TypeScript-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![Django REST](https://img.shields.io/badge/Django-REST_%2B_Channels-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.django-rest-framework.org)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Docker](https://img.shields.io/badge/DevOps-Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com)

[✨ Features](#-about-tawlax-عن-المنصة) · [🖥️ Platform Showcase](#-platform-showcase--every-screen-explained) · [🏗️ Architecture](#-architecture--tech-stack) · [🚀 Getting Started](#-getting-started)

</div>

---

## ✨ About Tawlax (عن المنصة)

**Tawlax (Tawla)** is a full-stack **Restaurant Operating System & Real-Time POS** platform engineered with **Django REST Framework**, **Django Channels (WebSockets)**, **PostgreSQL**, **Next.js 16 (TypeScript)**, and **Docker** to unify customer QR/NFC table ordering, kitchen displays, waiter alerts, cashier billing, and admin analytics.

- 📱 **QR & NFC Table Ordering (No App Install):** Guests scan their table QR code to browse bilingual (`العربية` / `English`) menus, customize dishes, and track live order status.
- ⚡ **4 Synchronized Real-Time Screens:** Customer Mobile Menu, Kitchen Display System (`/staff/kitchen`), Waiter Console (`/staff/waiter`), and Cashier POS (`/staff/cashier`) synced via Django Channels WebSockets.
- 🛡️ **Full Restaurant Admin Suite (`/staff/admin`):** Manage menus, tables, staff accounts, live orders, branding, analytics, and audit logs.
- 🐳 **Containerized & API-First:** Ships with `docker-compose.yml`, `docker-compose.prod.yml`, and complete Postman REST + Realtime WebSocket collections.

---

## 🖥️ Platform Showcase — Every Screen Explained

| Hero & Real-Time Positioning · الرئيسية | QR Table Ordering & Mobile Menu · قائمة الطاولة |
| :---: | :---: |
| <img src="Docs/screenshots/01-tawla-home.png" alt="Tawlax Hero" width="440" /> | <img src="Docs/screenshots/02-tawla-features.png" alt="Tawlax QR Menu & Features" width="440" /> |

| Synchronized Order Lifecycle (Customer · Kitchen · Waiter) · دورة الطلب اللحظية | Staff OS Authentication Portal · دخول طاقم العمل |
| :---: | :---: |
| <img src="Docs/screenshots/03-tawla-workflow.png" alt="Tawlax Real-Time Workflow" width="440" /> | <img src="Docs/screenshots/04-tawla-staff-login.png" alt="Tawlax Staff Login" width="440" /> |

---

## 🏗️ Architecture & Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend Platform** | Next.js 16 (App Router / Turbopack) · React · TypeScript · Tailwind CSS |
| **Backend API** | Python · Django · Django REST Framework |
| **Real-Time Sync** | Django Channels · WebSockets |
| **Database & DevOps** | PostgreSQL · Docker & Docker Compose · Postman REST & Realtime Collections |

```text
Tawla/
├── frontend/                     # Next.js 16 App (Landing, QR Menu, KDS, Waiter, Cashier, Admin)
├── backend/                      # Django REST Framework + Channels WebSockets API
├── Docs/                         # Architecture docs, banner & 4 live UI screenshots
├── docker-compose.yml            # Local full-stack container orchestration
├── docker-compose.prod.yml       # Production deployment stack
└── Tawlax.postman_collection.json # Complete REST & Realtime API collections
```

---

## 🚀 Getting Started

### 1. Run Full Stack with Docker Compose

```bash
git clone https://github.com/zxrelking/Tawla.git
cd Tawla
docker compose up --build
```

### 2. Run Frontend Locally

```bash
cd frontend
npm install
npm run dev
```

---

<div align="center">
  <sub>Built with ❤️ using Next.js 16, Django REST, Channels & Docker — <strong>Tawlax (Tawla)</strong></sub>
</div>
