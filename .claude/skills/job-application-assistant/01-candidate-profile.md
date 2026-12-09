---
framework_version: 1.1.1
---

# Candidate Profile

<!-- Populated by /setup (Path A) from documents/cv/, documents/projects/portfolio_raudev-h.md
and documents/diplomas/ on 2026-12-09. -->

## Identity
- **Name:** Raúl Alberto Hechavarría Mantilla
- **Location:** La Habana, Cuba
- **Phone:** (not shared - never include a phone number in CVs or cover letters)
- **Email:** raulalbertohechavarria@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/raul-hechavarria-mantilla-133325453/
- **GitHub:** https://github.com/raudev-h
- **Portfolio:** https://raudev-h.pro
- **Status:** Computer Engineering student at CUJAE (expected graduation July 2028); Student Teaching Assistant (Alumno Ayudante) since 2025
- **Availability:** ~30 h/week; full-time, part-time or freelance
- **Constraints:** 100% remote only from La Habana, Cuba; will not relocate abroad. Cuba residency: US-sanctions restrictions may block some US employers and payment platforms (see Eligibility Gate in 04-job-evaluation.md). Minimum pay 150 USD/month.

### Languages

| Language | Level | Notes |
|----------|-------|-------|
| Spanish | Native | |
| English | B1 | Self-declared on CV and portfolio |

## Education

| Degree | Period | Institution | Key Topics |
|--------|--------|-------------|------------|
| Ingeniería Informática (Computer Engineering), in progress | Sep 2024 - Jul 2028 (expected) | Universidad Tecnológica de La Habana (CUJAE), La Habana, Cuba | Programming, Data Structures (Graph Dominion final project) |

### Courses & Certifications
- **Desarrollo con IA: de 0 a Producción** - MoureDev / BIG school - 6h - 20/03/2026. Certificate title: "Certificado de iniciación al desarrollo con IA". Topics: AI editors, agents, MCP, skills, workflows, CI/CD and security. (Certificate: `documents/diplomas/certificado_desarrollo_ia_mouredev_bigschool.pdf`)

## Professional Experience

### Alumno Ayudante (Student Teaching Assistant), Introducción a la Programación - Universidad Tecnológica de La Habana (CUJAE) (2025 - present)
La Habana, Cuba
- Tutors first-year students in C programming: control structures, functions, arrays and pointers.
- Supports the professor preparing exercises and resolving students' questions.
- Develops communication skills and technical explanation in front of groups.

## Independent Projects
- **E-commerce (full-stack online store)** - flagship project, in production. REST API with FastAPI, SQLAlchemy 2 and PostgreSQL: JWT authentication, category and product catalogue, cart, orders and admin panel. Product image upload to Cloudinary; schema managed with Alembic migrations; tests with pytest and pytest-asyncio. Frontend in React + Vite consuming the API with Axios. API deployed on FastAPI Cloud (api.raudev-h.pro, with interactive docs) and store on Vercel (shop.raudev-h.pro), custom domain with DNS records configured on Hostinger. Repo: https://github.com/raudev-h/E-commerce-API
- **API Notes** - asynchronous multi-user REST API with FastAPI, SQLAlchemy 2 (asyncpg) and PostgreSQL; JWT auth and Argon2 password hashing. Layered architecture (routers -> services -> repositories) with domain exceptions translated to HTTP responses in a single handler. Per-user isolated notes CRUD, profile management, Alembic migrations. Login protected against timing attacks (does not reveal which emails are registered), verified by a dedicated security test. Unit, integration and security tests with pytest, pytest-asyncio and httpx. Dependency-free HTML/CSS/JS frontend served by the API itself. Repo: https://github.com/raudev-h/API-Notes
- **Graph Dominion (real-time strategy game, team project)** - Java, JavaFX, FXGL, JUnit 5. Final project for Data Structures built by a team of 5, territory map modelled as a graph. Implemented the economy and construction model (town hall, houses, military bases, resource management, unit training), wrote JUnit 5 unit tests for buildings, resources and unit creation, designed the class diagram. Worked with feature branches and pull requests onto develop; author of 50+ commits. Repo: https://github.com/raudev-h/Data-Structure-The-Game/tree/develop
- **Library Management System** - REST API with FastAPI and React web UI. Users, books, authors and loans with business rules (per-user loan limit, availability control, soft delete). Validation with Pydantic v2, integration tests with pytest and httpx, React + Vite SPA. Educational project with in-memory persistence. Repo: https://github.com/raudev-h/Library-System
- **Links Website** - personal Linktree-style responsive dark-theme page built only in Python with Reflex, organized in reusable components, views and styles. Repo: https://github.com/raudev-h/links-website

## Technical Skills

### Programming & Backend
- **Python** (primary): FastAPI, REST APIs, SQLAlchemy 2 (incl. async/asyncpg), Alembic, Pydantic v2, JWT auth, Argon2, pytest / pytest-asyncio / httpx (unit, integration and security tests)
- **Databases:** PostgreSQL, Supabase
- **Java:** JavaFX, FXGL, JUnit 5 (team project)
- **C:** taught as Student Teaching Assistant (control structures, functions, arrays, pointers)
- **Bash**
- **Learning (frontend):** JavaScript (basic), HTML, CSS, React, Vite, Tailwind CSS

### DevOps & Deployment
- Docker, CI/CD with GitLab, deployment on FastAPI Cloud and Vercel, custom domains / DNS (Hostinger), Cloudinary

### AI-assisted Development
- Claude Code, agents and MCP, spec-driven development, Ollama

### Software & Tools
- Git, GitHub, GitLab, Linux (Ubuntu, WSL), Notion, draw.io

## Publications
None.

## Awards
None.

## References
Available upon request.
