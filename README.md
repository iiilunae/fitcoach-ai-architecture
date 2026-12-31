# FitCoach AI — System Architecture & Engineering Specification

**FitCoach AI** is a closed-loop, AI-powered adaptive fitness and nutrition engine designed on a **100% free / self-hosted technology stack**.

## Core Architectural Principle

> *"Use free AI tiers strictly for visual extraction, natural language understanding, and contextual explanation. Use deterministic code and state machines for calculations, data integrity, business logic, and macro precision."*

## Technology Stack

- **Frontend / UI:** Python (`Streamlit`)
- **Orchestration:** `n8n` (self-hosted via Docker)
- **Database:** `PostgreSQL` (local Docker / free tier)
- **Multimodal AI:** Google **Gemini 1.5 Flash** (food photo & InBody report parsing)
- **Nutrition APIs:** Open Food Facts / USDA FoodData Central

## Documentation

- [`docs/FitCoach-AI-Full-Specification-EN.md`](docs/FitCoach-AI-Full-Specification-EN.md) — Complete engineering specification (requirements, database design, vision pipelines, n8n workflow architecture, testing strategy, MVP definition).
- [`docs/FitCoach-AI-Timeline-8-Weeks.md`](docs/FitCoach-AI-Timeline-8-Weeks.md) — 8-week implementation roadmap.
