# FitCoach AI — Software Engineering Project Specification
### AI-Powered Adaptive Fitness & Nutrition Engine — 100% Free Technology Stack

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Core Architectural Principle](#2-core-architectural-principle)
3. [System Flow Diagram](#3-system-flow-diagram)
4. [User Journey](#4-user-journey)
5. [Functional Requirements](#5-functional-requirements)
6. [Technology Stack](#6-technology-stack)
7. [Hosting Architecture](#7-hosting-architecture)
8. [Database Design](#8-database-design)
9. [Vision AI Pipelines](#9-vision-ai-pipelines)
10. [n8n Workflow Architecture](#10-n8n-workflow-architecture)
11. [Streamlit Application](#11-streamlit-application)
12. [Testing Strategy](#12-testing-strategy)
13. [Implementation Roadmap (8-Week Plan)](#13-implementation-roadmap-8-week-plan)
14. [MVP Definition](#14-mvp-definition)
15. [Production-Ready Definition](#15-production-ready-definition)
16. [What NOT to Build Initially](#16-what-not-to-build-initially)
17. [Free API & Tooling Sources](#17-free-api--tooling-sources)
18. [Final Architecture](#18-final-architecture)
19. [Success Criteria](#19-success-criteria)

---

# 1. Project Overview

**Project name:** FitCoach AI
**Type:** AI-powered adaptive fitness and nutrition engine
**Primary interface:** Python-based GUI (Streamlit)
**Orchestration:** n8n (self-hosted via Docker)
**Database:** PostgreSQL (free tier / local Docker)
**AI engine:** Google Gemini 1.5 Flash (free tier) — multi-modal vision and text
**Nutrition data:** Open Food Facts / USDA FoodData Central — dynamic external APIs, no manually maintained food catalog
**Cost model:** 100% free — every component runs on a free tier or a self-hosted open-source tool

### Core idea

FitCoach AI is not a static calculator or a generic chatbot. It is a **closed-loop adaptive system**:

```text
User
  ↓
Profile & Assessment
  ↓
Deterministic Targets (BMR/TDEE/Macros)
  ↓
Vision-Based Logging (Food + InBody)
  ↓
Workout Execution
  ↓
Logging
  ↓
Progress Analysis
  ↓
Plan Adjustment
  ↓
User
  ↺
```

The user interacts entirely through a Streamlit web interface. n8n orchestrates every workflow, PostgreSQL stores all persistent data, Google Gemini handles multi-modal extraction (reading photos of meals and InBody reports), Open Food Facts/USDA supply verified nutrition data, and deterministic code (never the LLM) performs every calculation that affects the user's targets. This separation is what makes the system trustworthy, testable, and reproducible even though every component is free.

---

# 2. Core Architectural Principle

> **"Use free AI tiers strictly for visual extraction, natural language understanding, and contextual explanation. Use deterministic code and state machines for calculations, data integrity, business logic, and macro precision."**

### Why this matters

LLMs — even strong multi-modal ones like Gemini — are excellent at *perception* (reading a photo, recognizing an ingredient, parsing a scanned report) but are not reliable for *precise arithmetic at scale*. A model can misremember a formula or silently drift on edge cases. FitCoach AI therefore draws a hard boundary:

```text
LLM (Gemini)
├── Read/interpret images (food photos, InBody scans)
├── Extract structured JSON from unstructured visual input
├── Provide natural-language explanations of results
└── Never touches the final numbers that reach the database

Deterministic Code (n8n Code Node / Python)
├── BMR / TDEE / macro calculations
├── Nutrition math (grams × per-100g values)
├── Validation of extracted values (bounds checking)
├── Database writes
└── All business rules
```

This means: **the LLM extracts, the code calculates.** Every number the user ultimately sees has passed through a deterministic, testable, repeatable function — not a model's free-form generation.

---

# 3. System Flow Diagram

```text
                  ┌─────────────────────────────────────────┐
                  │          Python UI (Streamlit)          │
                  │  - Meal Photos & InBody Scans           │
                  │  - Form Data Entry & Interactive Logs   │
                  └────────────────────┬────────────────────┘
                                       │
                                       ▼ (HTTP Webhooks)
                  ┌─────────────────────────────────────────┐
                  │       n8n (Self-Hosted / Local)         │
                  └──────┬───────────────────┬──────────────┘
                         │                   │
                         ▼                   ▼
       ┌───────────────────────┐       ┌────────────────────────┐
       │ Gemini 1.5 Flash Free │       │ Deterministic Engine   │
       │ - Food Recognition    │       │ - BMR / TDEE Math      │
       │ - InBody OCR / Data   │       │ - Postgres Storage     │
       │ - Natural Explanations│       │ - Open Food Facts API  │
       └───────────────────────┘       └────────────────────────┘
```

**Flow explanation:**

1. The user interacts with the Streamlit interface (fills a form, uploads a photo, logs a workout).
2. Streamlit sends the payload as an HTTP request to a specific n8n Webhook.
3. n8n decides the routing: does this request need AI extraction (an image) or a direct deterministic computation (a form)?
4. If it's an image → it is sent to Gemini for extraction, and the raw output is then passed to a Code Node for validation and calculation.
5. If it's structured data → it is computed directly using fixed formulas.
6. The final result is persisted in PostgreSQL and returned to the interface as JSON.

---

# 4. User Journey

```text
Step 1 — Onboarding
    User fills profile form (age, gender, height, weight, goal, activity level, training days)
        ↓
Step 2 — Deterministic Assessment
    System calculates BMR → TDEE → calorie target → macro targets
        ↓
Step 3 — Optional Calibration
    User uploads an InBody scan photo → Gemini extracts real body composition
    → targets are recalculated using the measured BMR instead of the estimated one
        ↓
Step 4 — Daily Logging
    User uploads meal photos → Gemini identifies ingredients → Open Food Facts
    supplies verified macros → deterministic code computes totals
        ↓
Step 5 — Workout Logging
    User logs sets, reps, weight, and RPE per exercise
        ↓
Step 6 — Adaptive Dashboard
    User reviews their current plan, historical logs, and progress trends
```

This is a genuinely closed loop: assessment feeds targets, targets inform logging, logging informs the dashboard, and (in later phases) the dashboard can feed back into plan adjustments.

---

# 5. Functional Requirements

## FR-01 — Profile Onboarding

The system must collect and persist:

- Name, age, gender
- Height (cm), weight (kg)
- Goal (Fat Loss / Muscle Gain / Maintenance)
- Activity level (Sedentary / Light / Moderate / Very Active)
- Training days per week

## FR-02 — Deterministic Fitness Assessment

The system must calculate, using fixed formulas (never LLM-generated):

- BMR (Basal Metabolic Rate)
- TDEE (Total Daily Energy Expenditure)
- Daily calorie target
- Protein / fat / carbohydrate targets

All values must be stored with a timestamp and linked to the profile (and, when available, to an InBody scan) that produced them.

## FR-03 — Food Vision Logging

The system must:

- Accept a meal photo as input.
- Use Gemini to identify ingredients and estimate their gram weight.
- Query Open Food Facts (or USDA as fallback) for verified per-100g nutrition values.
- Compute final calories/macros deterministically in code — never by asking the LLM to do the arithmetic.
- Persist both the raw vision output and the validated nutrition result.

The system must **not** rely on a manually maintained food database — all nutrition values come from live, external, free sources.

## FR-04 — InBody Scan Analysis (Optional)

The system must:

- Accept a photo of an InBody test report.
- Use Gemini's OCR/vision capability to extract structured metrics (weight, skeletal muscle mass, body fat mass, percent body fat, BMR).
- Validate extracted values against sane bounds (e.g., percent body fat must be greater than 0 and less than 100).
- Recalculate the user's fitness assessment using the measured BMR instead of the formula-estimated one, when a valid scan is available.

## FR-05 — Workout Logging

The system must allow users to log, per session:

- Exercise name
- Sets, reps, weight (kg)
- RPE (Rate of Perceived Exertion)
- Optional notes

This log is the raw data that any future adaptive/progressive-overload logic would consume.

## FR-06 — Plan Retrieval

The system must be able to fetch the current active plan (workout or nutrition) for a given user and return it to the interface as structured JSON, versioned so historical plans are never overwritten, only superseded.

## FR-07 — Data Integrity & Validation

Every value produced by an AI step must pass through an explicit validation gate before it is trusted:

- Numeric ranges must be checked (no negative weights, no impossible body-fat percentages).
- Missing or malformed JSON from the LLM must be caught and rejected rather than silently stored.
- A failed extraction must return a clear error to the interface instead of partially-corrupt data.

## FR-08 — Safety

The system must:

- Avoid presenting itself as a medical professional or diagnosing conditions.
- Avoid inventing nutrition or medical facts — all nutrition numbers must trace back to a verified API source.
- Clearly separate "AI-estimated" data (e.g., ingredient identification) from "verified" data (e.g., Open Food Facts values) in what is stored, so provenance is always traceable.

---

# 6. Technology Stack

## Core

| Component | Tool | Free Tier Details |
|---|---|---|
| User Interface | Streamlit (Python) | Fully open-source; free for local development and via Streamlit Community Cloud |
| Workflow Orchestration | n8n (Self-Hosted, Community Edition) | 100% free when run via Docker or Node.js locally |
| Database | PostgreSQL | Free via local Docker container, or Supabase / ElephantSQL free tiers |
| Vision & Text AI | Google Gemini 1.5 Flash | Free API key via Google AI Studio — 15 requests/min, 1,500 requests/day |
| Nutrition Data | Open Food Facts API | Fully free public API, no key or registration required |
| Nutrition Data (fallback) | USDA FoodData Central API | Free API key via registration |
| API Communication | REST HTTP Webhooks | Native to both Streamlit (via `requests`) and n8n |
| Validation & Calculation | n8n Code Node (JavaScript) | Free, built into n8n |
| Version Control | Git + GitHub | Free for public/private repos |

## Optional (Later Phases)

- **Supabase** — hosted Postgres alternative if you outgrow local Docker.
- **Railway / Render** — free/low-cost tiers for hosting n8n and Postgres if you want the system accessible outside your own machine.
- **Streamlit Community Cloud** — free hosting for the Streamlit front end.
- **Sentry** — free-tier error monitoring if the project grows.
- **Admin dashboard** — a later addition if multi-user management becomes necessary.

---

# 7. Hosting Architecture

The project does not need to stay localhost-only, though it can for development and for an MVP demo.

## Development (Recommended Starting Point)

```text
Local Streamlit
      +
Local n8n (Docker)
      +
Local PostgreSQL (Docker)
      +
Free Gemini API (cloud)
      +
Free Open Food Facts / USDA API (cloud)
```

Everything runs on your machine except the two external free APIs, which are cloud-hosted by Google and Open Food Facts/USDA respectively.

## Production (Optional Later Phase)

```text
                    Internet
                       │
                       ▼
              Streamlit Community Cloud
                       │
                       ▼
                 ┌───────────┐
                 │    n8n    │
                 │  VPS/Free │
                 │   Tier    │
                 └─────┬─────┘
                       │
       ┌───────────────┼────────────────┐
       ▼               ▼                ▼
 PostgreSQL      Gemini API      Open Food Facts/USDA
 (Supabase)         │                   │
       │             │                   │
       └─────────────┼───────────────────┘
                       ▼
                 Deterministic Engine
                       │
                       ▼
                  Streamlit UI
```

Moving to production mainly means swapping "local Docker" for "hosted free tier" equivalents (Supabase for Postgres, Railway/Render for n8n, Streamlit Community Cloud for the UI) — the architecture itself does not change.

---

# 8. Database Design

The schema separates user identity, body measurements, calculated targets, raw media logs, workout performance, and plans into distinct, clearly related tables.

## 8.1 `users`

Stores demographic data and stated goals for each profile.

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    user_key TEXT UNIQUE NOT NULL,
    name TEXT,
    age INT,
    gender TEXT,
    height_cm NUMERIC(5,2),
    weight_kg NUMERIC(5,2),
    goal TEXT,
    experience TEXT,
    training_days INT,
    equipment TEXT,
    activity_level TEXT,
    dietary_preferences TEXT,
    dietary_restrictions TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

## 8.2 `inbody_logs`

Stores body-composition scans, whether entered manually or extracted via vision AI.

```sql
CREATE TABLE inbody_logs (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    weight_kg NUMERIC(5,2),
    smm_kg NUMERIC(5,2),      -- Skeletal Muscle Mass
    bfm_kg NUMERIC(5,2),      -- Body Fat Mass
    pbf NUMERIC(5,2),         -- Percent Body Fat
    tbw_l NUMERIC(5,2),       -- Total Body Water
    bmr_kcal NUMERIC(6,2),
    visceral_fat_level INT,
    raw_vision_json JSONB,
    scanned_at TIMESTAMP DEFAULT NOW()
);
```

## 8.3 `fitness_assessments`

Deterministically calculated results — never generated freely by the LLM.

```sql
CREATE TABLE fitness_assessments (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    inbody_id BIGINT REFERENCES inbody_logs(id) ON DELETE SET NULL,
    bmr NUMERIC,
    tdee NUMERIC,
    calorie_target NUMERIC,
    protein_target NUMERIC,
    fat_target NUMERIC,
    carb_target NUMERIC,
    created_at TIMESTAMP DEFAULT NOW()
);
```

## 8.4 `image_logs`

Every uploaded image (food, physique, or InBody scan) along with both the raw AI output and the validated result.

```sql
CREATE TABLE image_logs (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    image_type TEXT NOT NULL CHECK (image_type IN ('food', 'physique', 'inbody_scan')),
    image_url_or_path TEXT,
    raw_vision_json JSONB,
    validated_nutrition_json JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);
```

## 8.5 `workout_logs`

Raw performance data per set, feeding any future progressive-overload logic.

```sql
CREATE TABLE workout_logs (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    exercise TEXT NOT NULL,
    sets INT,
    reps INT,
    weight_kg NUMERIC,
    rpe NUMERIC,
    notes TEXT,
    performed_at TIMESTAMP DEFAULT NOW()
);
```

## 8.6 `plans`

Current and historical workout/nutrition plans, stored as flexible JSON with explicit versioning.

```sql
CREATE TABLE plans (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    plan_type TEXT NOT NULL CHECK (plan_type IN ('workout', 'nutrition')),
    content JSONB NOT NULL,
    version INT DEFAULT 1,
    is_current BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);
```

---

# 9. Vision AI Pipelines

Two independent pipelines convert raw images into validated, structured data.

## 9.1 Pipeline A — Food Vision Engine

```text
Streamlit Upload
      ↓
n8n Webhook (/vision-food)
      ↓
Gemini 1.5 Flash
  → identifies ingredients
  → estimates gram weight per ingredient
      ↓
Open Food Facts API (per ingredient)
  → verified per-100g calorie/macro values
      ↓
n8n Code Node
  → deterministic calculation: (grams / 100) × per-100g values, summed
      ↓
PostgreSQL (image_logs)
      ↓
Streamlit (result displayed to user)
```

**Why the Open Food Facts step matters:** Gemini is good at recognizing "this looks like grilled chicken and rice," but it should not be trusted to know the exact calorie density of "grilled chicken" from memory. Grounding every ingredient in a real, queryable nutrition database is what keeps the numbers trustworthy.

## 9.2 Pipeline B — InBody Scan Engine (Optional Input)

```text
Streamlit Upload (InBody report photo)
      ↓
n8n Webhook (/inbody-scan)
      ↓
Gemini 1.5 Flash (OCR/vision)
  → returns structured JSON: weight, SMM, BFM, PBF, BMR
      ↓
n8n Code Node — Validation Gate
  → checks value bounds (e.g., 0% < PBF < 100%)
  → rejects malformed or out-of-range JSON
      ↓
PostgreSQL (inbody_logs)
      ↓
Fitness Assessment Recalculation
  → daily calorie target recalculated using measured BMR
      ↓
Streamlit (updated targets displayed to user)
```

### Gemini JSON Output Contract (Pipeline B)

Defining the exact JSON shape expected from Gemini in the prompt is what makes its output machine-parseable instead of free-form text requiring further cleanup:

```json
{
  "document_type": "inbody_scan",
  "is_valid": true,
  "metrics": {
    "weight_kg": 80.5,
    "skeletal_muscle_mass_kg": 36.2,
    "body_fat_mass_kg": 15.1,
    "percent_body_fat": 18.7,
    "bmr_kcal": 1750
  }
}
```

---

# 10. n8n Workflow Architecture

Each user interaction maps to a dedicated, modular n8n workflow behind a specific Webhook — avoiding one giant, unmaintainable workflow.

## Workflow 01 — Onboarding (`POST /webhook/onboarding`)

```text
Webhook Trigger
      ↓
Validate Input Fields
      ↓
Insert/Update `users` Row
      ↓
Code Node: Calculate BMR
      ↓
Code Node: Calculate TDEE
      ↓
Code Node: Calculate Calorie & Macro Targets
      ↓
Insert `fitness_assessments` Row
      ↓
Respond to Webhook (JSON)
```

## Workflow 02 — InBody Scan (`POST /webhook/inbody-scan`)

```text
Webhook Trigger (multipart/form-data)
      ↓
Extract Image
      ↓
Gemini Node — OCR/Vision Extraction
      ↓
Code Node — Validation Gate
      ↓
Insert `inbody_logs` Row
      ↓
Code Node — Recalculate Fitness Assessment
      ↓
Insert `fitness_assessments` Row (linked to inbody_id)
      ↓
Respond to Webhook (JSON)
```

## Workflow 03 — Food Vision (`POST /webhook/vision-food`)

```text
Webhook Trigger (multipart/form-data)
      ↓
Extract Image
      ↓
Gemini Node — Ingredient & Gram-Weight Extraction
      ↓
Loop Over Ingredients
      ↓
HTTP Request — Open Food Facts Lookup (per ingredient)
      ↓
Code Node — Deterministic Macro Calculation
      ↓
Insert `image_logs` Row
      ↓
Respond to Webhook (JSON)
```

## Workflow 04 — Workout Logging (`POST /webhook/log-workout`)

```text
Webhook Trigger
      ↓
Validate Input (exercise, sets, reps, weight, RPE)
      ↓
Insert `workout_logs` Row
      ↓
Respond to Webhook (Confirmation)
```

## Workflow 05 — Get Plan (`GET /webhook/get-plan`)

```text
Webhook Trigger (query: user_key)
      ↓
Lookup `users` by user_key
      ↓
Query `plans` WHERE is_current = TRUE
      ↓
Respond to Webhook (JSON)
```

---

# 11. Streamlit Application

The `app.py` file is the complete front end, organized into five tabs that mirror the user journey described in Section 4.

```python
import streamlit as st
import requests

# Local / Self-Hosted Free n8n Base Webhook URL
N8N_BASE_URL = "http://localhost:5678/webhook"

st.set_page_config(page_title="FitCoach AI - 100% Free Engine", layout="wide")
st.title("🏋️‍♂️ FitCoach AI — Logic, Vision & InBody Engine (Free Stack)")

# Sidebar - User Identity
st.sidebar.header("User Context")
user_key = st.sidebar.text_input("User Key / ID", value="FREE-USER-001")

# UI Navigation Tabs
tab_onboarding, tab_inbody, tab_vision, tab_workout, tab_dashboard = st.tabs([
    "📋 Profile & Setup", 
    "📄 InBody Scan (Optional)",
    "📸 Food Vision AI", 
    "🏋️ Workout Logging", 
    "📊 Adaptive Engine Dashboard"
])

# 1. Profile Setup Tab
with tab_onboarding:
    st.subheader("User Registration & Fitness Assessment")
    with st.form("onboarding_form"):
        col1, col2 = st.columns(2)
        with col1:
            name = st.text_input("Name")
            age = st.number_input("Age", min_value=15, max_value=80, value=25)
            gender = st.selectbox("Gender", ["Male", "Female"])
            height = st.number_input("Height (cm)", value=175.0)
        with col2:
            weight = st.number_input("Weight (kg)", value=75.0)
            goal = st.selectbox("Goal", ["Fat Loss", "Muscle Gain", "Maintenance"])
            activity = st.selectbox("Activity Level", ["Sedentary", "Light", "Moderate", "Very Active"])
            training_days = st.slider("Training Days / Week", 2, 6, 4)
            
        submit_onboarding = st.form_submit_button("Calculate & Save Base Profile")
        
        if submit_onboarding:
            payload = {
                "user_key": user_key, "name": name, "age": age, "gender": gender,
                "height_cm": height, "weight_kg": weight, "goal": goal,
                "activity_level": activity, "training_days": training_days
            }
            res = requests.post(f"{N8N_BASE_URL}/onboarding", json=payload)
            if res.status_code == 200:
                st.success("Base profile saved and target macros computed!")
                st.json(res.json())
            else:
                st.error("Failed to connect to n8n Onboarding Webhook.")

# 2. InBody Scan Processing Tab
with tab_inbody:
    st.subheader("Optional InBody Test Scan Analyzer (Free Gemini Vision)")
    inbody_file = st.file_uploader("Upload InBody Image", type=["jpg", "jpeg", "png"], key="inbody_uploader")
    
    if inbody_file is not None:
        st.image(inbody_file, caption="InBody Scan Document", width=400)
        if st.button("Extract InBody Data & Update Targets"):
            with st.spinner("Parsing InBody parameters via Free Gemini API..."):
                files = {"file": (inbody_file.name, inbody_file.getvalue(), inbody_file.type)}
                data = {"user_key": user_key}
                
                res = requests.post(f"{N8N_BASE_URL}/inbody-scan", data=data, files=files)
                if res.status_code == 200:
                    st.success("InBody data parsed successfully!")
                    st.json(res.json())
                else:
                    st.error("Error processing InBody image via n8n.")

# 3. Vision Food Logging Tab
with tab_vision:
    st.subheader("Multi-Modal Vision Food Logging")
    uploaded_image = st.file_uploader("Upload meal photo", type=["jpg", "jpeg", "png"], key="food_uploader")
    
    if uploaded_image is not None:
        st.image(uploaded_image, caption="Uploaded Meal", width=350)
        if st.button("Process Image via Vision Engine"):
            with st.spinner("Analyzing photo and checking free food database..."):
                files = {"file": (uploaded_image.name, uploaded_image.getvalue(), uploaded_image.type)}
                data = {"user_key": user_key}
                
                res = requests.post(f"{N8N_BASE_URL}/vision-food", data=data, files=files)
                if res.status_code == 200:
                    st.success("Meal analyzed successfully!")
                    st.json(res.json())
                else:
                    st.error("Error processing vision request via n8n.")

# 4. Workout Logging Tab
with tab_workout:
    st.subheader("Manual Log Submission")
    exercise = st.text_input("Exercise Name", "Bench Press")
    col_w, col_r, col_rpe = st.columns(3)
    with col_w:
        weight_lifted = st.number_input("Weight (kg)", value=80.0)
    with col_r:
        reps = st.number_input("Reps", value=8)
    with col_rpe:
        rpe = st.slider("RPE", 1, 10, 8)
        
    if st.button("Submit Performance Log"):
        payload = {
            "user_key": user_key, "exercise": exercise,
            "weight_kg": weight_lifted, "reps": reps, "rpe": rpe
        }
        res = requests.post(f"{N8N_BASE_URL}/log-workout", json=payload)
        if res.status_code == 200:
            st.success("Performance logged! Data submitted to Adaptive Engine.")

# 5. Adaptive Dashboard Tab
with tab_dashboard:
    st.subheader("Current Adaptive Plan & Historical Metrics")
    if st.button("Fetch Current Plan"):
        res = requests.get(f"{N8N_BASE_URL}/get-plan?user_key={user_key}")
        if res.status_code == 200:
            st.json(res.json())
        else:
            st.error("Unable to retrieve plan data.")
```

---

# 12. Testing Strategy

## Unit Tests

Test in isolation, outside of any LLM call:

- BMR formula correctness across edge cases (very low/high age, weight, height).
- TDEE multiplier application per activity level.
- Macro-split calculation for each goal type.
- Grams × per-100g nutrition math.
- Input validation (rejecting negative or out-of-range values).

## Integration Tests

Test the full chain across systems:

```text
Streamlit → n8n → PostgreSQL
n8n → Gemini API
n8n → Open Food Facts / USDA API
n8n → PostgreSQL → Streamlit
```

## AI-Specific Tests

Because Gemini output feeds into stored data, test explicitly for:

- Malformed or non-JSON responses from Gemini.
- Hallucinated ingredient names that don't exist in Open Food Facts (fallback/handling behavior).
- Out-of-bounds InBody values (e.g., percent body fat reported as negative or over 100).
- Partial extraction (e.g., Gemini identifies 3 of 5 visible ingredients).
- Rate-limit handling when the 15 requests/minute free-tier ceiling is hit.

## Data Integrity Tests

- Confirm that `raw_vision_json` and `validated_nutrition_json` are both stored, so any discrepancy between what the AI said and what was actually persisted can always be audited.
- Confirm that a rejected/invalid InBody scan does **not** overwrite a previously valid `fitness_assessments` row.

---

# 13. Implementation Roadmap (8-Week Plan)

## Phase 1 (Week 1) — Free Local Infrastructure

- Install Docker Desktop.
- Run PostgreSQL locally via Docker.
- Run n8n locally via Docker.
- Obtain a free Gemini API key from Google AI Studio.
- Verify connectivity with a simple test Webhook.

## Phase 2 (Week 2) — Database Layer

- Execute the full SQL schema (Section 8) against the local Postgres instance.
- Configure Postgres credentials inside n8n.
- Build and test a minimal Webhook → Insert workflow.

## Phase 3 (Week 3) — Streamlit Onboarding UI

- Build `app.py` with the Profile & Setup tab.
- Connect the onboarding form to the `/onboarding` Webhook (storage only, no calculations yet).

## Phase 4 (Week 4) — Deterministic Assessment Engine

- Implement BMR/TDEE/macro formulas inside an n8n Code Node.
- Complete Workflow 01 end-to-end (Section 10).
- Confirm the user receives calculated targets immediately after onboarding.

## Phase 5 (Week 5) — Pipeline A: Food Vision

- Build the Food Vision AI tab.
- Implement Workflow 03 (Section 10): Gemini extraction → Open Food Facts lookup → deterministic calculation.
- Test against a variety of real meal photos to validate extraction accuracy.

## Phase 6 (Week 6) — Pipeline B: InBody Scan

- Build the InBody Scan tab.
- Implement Workflow 02 (Section 10), including the validation gate.
- Confirm that a valid scan correctly recalculates `fitness_assessments`.

## Phase 7 (Week 7) — Workout Logging & Dashboard

- Build the Workout Logging tab and Workflow 04.
- Build the Adaptive Dashboard tab and Workflow 05.
- Display historical logs and the current plan in the dashboard.

## Phase 8 (Week 8) — Testing, Documentation, Demo

- Run the full test suite from Section 12 against every workflow.
- Handle edge cases (unclear photos, missing users, malformed data).
- Write a README documenting architecture and setup.
- Record a short demo video showing the full closed loop (useful as a freelance portfolio piece).

---

# 14. MVP Definition

The MVP is complete when:

- [ ] Streamlit interface runs and connects to n8n.
- [ ] Onboarding form stores a full user profile.
- [ ] BMR/TDEE/macros are calculated deterministically.
- [ ] Food photos are processed through the full vision pipeline (Gemini + Open Food Facts + deterministic math).
- [ ] InBody scans are processed through the full vision pipeline with a working validation gate.
- [ ] Workout logging works and persists to PostgreSQL.
- [ ] The dashboard can fetch and display the current plan.
- [ ] All five n8n workflows (onboarding, inbody-scan, vision-food, log-workout, get-plan) work end-to-end.
- [ ] Raw and validated AI output are both stored for auditability.
- [ ] Basic error handling exists for failed webhook calls and malformed AI responses.

---

# 15. Production-Ready Definition

After the MVP, consider adding:

- Rate-limit handling/backoff for the Gemini free tier.
- A fallback nutrition source (USDA) if Open Food Facts returns no match.
- Database indexes on frequently queried columns (`user_key`, `user_id`, `is_current`).
- Authentication if the app moves beyond a single local user.
- Automated tests (unit + integration) wired into a CI pipeline.
- Hosted deployment (Supabase + Railway/Render + Streamlit Community Cloud).
- Basic monitoring/logging for failed n8n executions.
- An admin view for managing multiple user profiles, if the project grows beyond single-user use.

---

# 16. What NOT to Build Initially

Avoid unnecessary complexity while building the MVP. Do not start with:

```text
A custom React/Flutter front end
Microservices / Kubernetes
A custom-trained ML/vision model
Wearable device integrations
Payment/subscription systems
Multi-tenant admin dashboards
Redis/queueing infrastructure
Vector databases / RAG
```

Add any of these only after the core closed loop (Sections 3–4) is stable and working end-to-end.

---

# 17. Free API & Tooling Sources

| Tool / API | Purpose | Source |
|---|---|---|
| Google Gemini 1.5 Flash | Vision + text extraction | [Google AI Studio](https://aistudio.google.com/app/apikey) — [API Docs](https://ai.google.dev/gemini-api/docs) — [Rate Limits](https://ai.google.dev/gemini-api/docs/rate-limits) |
| Open Food Facts API | Verified nutrition data | [world.openfoodfacts.org](https://world.openfoodfacts.org/) — [API Docs](https://openfoodfacts.github.io/openfoodfacts-server/api/) |
| USDA FoodData Central | Nutrition data (fallback) | [Sign-up for free key](https://fdc.nal.usda.gov/api-key-signup) — [API Guide](https://fdc.nal.usda.gov/api-guide) |
| n8n (Community Edition) | Workflow orchestration | [n8n.io](https://n8n.io/) — [Docs](https://docs.n8n.io/) |
| PostgreSQL | Database | [Docker Hub image](https://hub.docker.com/_/postgres) — free hosted alternatives: [Supabase](https://supabase.com/), [ElephantSQL](https://www.elephantsql.com/) |
| Streamlit | UI framework | [streamlit.io](https://streamlit.io/) — [Docs](https://docs.streamlit.io/) — [Community Cloud](https://share.streamlit.io/) |

> **Note on rate limits:** the Gemini free tier is capped at 15 requests/minute. When testing the vision pipelines intensively (Phases 5–6), add a short delay (an n8n "Wait" node) between requests to avoid `429` errors.

---

# 18. Final Architecture

```text
                         ┌───────────────────┐
                         │      USER         │
                         │   Streamlit UI    │
                         └─────────┬─────────┘
                                   │
                                   ▼
                         ┌───────────────────┐
                         │       n8n         │
                         │ Workflow Layer    │
                         └─────────┬─────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
              ▼                    ▼                    ▼
       ┌─────────────┐      ┌──────────────┐     ┌──────────────┐
       │ PostgreSQL  │      │ Deterministic │     │ External APIs│
       │  Storage    │      │ Rules Engine  │     │              │
       └──────┬──────┘      └──────┬───────┘     └──────┬───────┘
              │                    │                    │
              │                    │           ┌────────┴────────┐
              │                    │           │  Gemini Vision  │
              │                    │           │ Open Food Facts │
              │                    │           └────────┬────────┘
              │                    │                    │
              └────────────────────┼────────────────────┘
                                   ▼
                         ┌───────────────────┐
                         │  Validation Gate  │
                         │  (Code Node)      │
                         └─────────┬─────────┘
                                   │
                                   ▼
                         ┌───────────────────┐
                         │  Streamlit Result │
                         └───────────────────┘
```

---

# 19. Success Criteria

The project should be presented as:

> **A free, AI-powered adaptive fitness and nutrition engine that uses Streamlit as its interface, n8n as its automation/orchestration layer, PostgreSQL as its persistent data layer, dynamic external nutrition data, and Google Gemini's multi-modal vision capabilities — with every number the user sees passing through deterministic, auditable code rather than free-form AI generation.**

The key differentiator is not "an app that uses AI." The key differentiator is the combination of:

```text
Multi-modal vision extraction (food + InBody photos)
+
Verified, external nutrition data (no invented numbers)
+
Deterministic, auditable calculations
+
Zero-cost infrastructure end-to-end
+
A closed, traceable data loop from photo to stored, validated result
```

That combination is what turns this from a simple AI demo into a real, defensible software architecture — and a strong project to showcase in a freelancing portfolio.
