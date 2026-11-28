# Full-Loop Engineering Interview Preparation Roadmap & TODO Checklist

This document provides a comprehensive preparation roadmap and actionable TODO checklist for senior/lead mobile engineering interview loops, specifically structured around the 5 core interview stages:

---

## Stage Breakdown Overview

| Stage | Duration | Primary Focus Areas |
|---|---|---|
| **1. Technical Deep Dive** | 90 Minutes | Hands-on execution, live code review, refactoring, coroutines, state, testing & production readiness |
| **2. System Design** | 45 Minutes | Scalable mobile architecture, offline-first SSOT, local database, sync engine, API contracts & whiteboard modeling |
| **3. Product Engineering & Operational Excellence** | 25 Minutes | Product mindset, ownership, feature slicing, complexity trade-offs, incident response & service maintenance |
| **4. Candidate Q&A** | Reserved Time | Strategic questions on engineering culture, operational bottlenecks, team metrics & product vision |
| **5. Stakeholder Meeting with Product Management** | 30 Minutes | Cross-functional collaboration, technical translation, user empathy, scope negotiation & stakeholder alignment |

---

## 1. Technical Deep Dive (90 Minutes)

> **Goal:** Demonstrate hands-on engineering excellence, deep Kotlin/Android knowledge, code review rigor, and production-ready refactoring.

### 📋 Actionable TODO Checklist

- [ ] **Live Code Review & Refactoring Practice:**
  - Practice reviewing flawed ViewModels (e.g. `QuoteViewModel` challenge with Context leaks, `GlobalScope`, blocking I/O on main thread, N+1 network query loops, and swallowed exceptions).
  - Memorize top code review red flags: `GlobalScope`, `address!!`, public `MutableStateFlow`, hardcoded secrets, and missing `Dispatchers.IO`.
  - Prepare to explain how to refactor unmaintained legacy code into Clean Architecture (Domain UseCases, Repositories, Coroutines, and UDF StateFlow).

- [ ] **Kotlin Coroutines & Concurrency Mastery:**
  - Master `viewModelScope`, `Dispatchers.IO`, `SupervisorJob`, `coroutineScope`, `supervisorScope`, and `runCatching`.
  - Practice explaining cooperative cancellation (`isActive`, `ensureActive()`, `yield()`, `NonCancellable` in `finally`).
  - Prepare answers on structured concurrency vs memory leaks.

- [ ] **Jetpack Compose & State Management:**
  - Recomposition mechanics, state observation, `remember`, `rememberSaveable`, `mutableStateListOf()`, `derivedStateOf`, and `snapshotFlow`.
  - Explain State Hoisting, Unidirectional Data Flow (UDF), and Strong Skipping optimizations.

- [ ] **Offline-First & Data Persistence:**
  - Single Source of Truth (SSOT) pattern with Room + Flow + Retrofit.
  - Transactional outbox for offline synchronization and WorkManager background scheduling.

- [ ] **Unit & UI Testing Strategy:**
  - Mocking vs Fake repositories.
  - Using `TestDispatcher`, `runTest`, and `Turbine` library for testing `StateFlow` and `Flow` emissions.

---

## 2. System Design (45 Minutes)

> **Goal:** Model a scalable, resilient, and maintainable mobile solution on a whiteboard/digital canvas under real-world constraints.

### 📋 Actionable TODO Checklist

- [ ] **Master the Mobile System Design Framework (RADIO Method):**
  - **R**equirements: Clarify Functional (installer workflows, offline editing, photo upload) and Non-Functional requirements (offline support, low latency, battery/data efficiency, security).
  - **A**rchitecture: Sketch clean layered architecture (UI -> ViewModel -> UseCase -> Repository -> Local DB + Remote API).
  - **D**ata Model: Design Room Database schema, filesystem attachment storage, and offline outbox table.
  - **I**nterface / API Contracts: Define REST/GraphQL endpoints, payload structures, headers, and idempotency keys.
  - **O**ptimizations & Edge Cases: Address poor network conditions, conflict resolution, security, encryption, and analytics.

- [ ] **Prepare Domain-Specific Case Studies:**
  - *Case Study 1: Installer App (e.g. ROPIN)* — Step-by-step offline installation forms, photo attachment upload queuing, background sync, location tracking.
  - *Case Study 2: Customer Tracking App (e.g. Thermondo Flex)* — Real-time heat pump installation timeline tracking, push notifications, document signing, financing calculator.
  - *Case Study 3: Multi-Family Building Management* — Complex stakeholder roles, permission hierarchies, and multi-tenant workflows.

- [ ] **Conflict Resolution & Offline Sync:**
  - Practice explaining Transactional Outbox pattern, optimistic concurrency control (version headers/server timestamps), and business-rule conflict resolution.

---

## 3. Product Engineering & Operational Excellence (25 Minutes)

> **Goal:** Show strong technical ownership, product-driven engineering, pragmatic feature slicing, and incident response readiness.

### 📋 Actionable TODO Checklist

- [ ] **Product Mindset & Feature Slicing:**
  - Practice communicating achievements using the **Google XYZ formula** (*Accomplished X as measured by Y by doing Z*).
  - Explain how to slice a complex epic (e.g. tracking heat pump installation milestones) into a lean MVP that delivers immediate value to customers and support operations.

- [ ] **Complexity vs Customer Value Trade-offs:**
  - Structure responses around 4 pillars: Business Value, Operational Cost, Technical Risk, and Measurable Outcomes.
  - Detail how to release complex features iteratively (limited rollout, measuring customer satisfaction, support ticket volume, and task completion rates).

- [ ] **Operational Excellence & Incident Response:**
  - Post-release observability: Firebase Crashlytics MCP, Datadog monitoring, BigQuery analytics.
  - Production incident protocol: Triage -> Mitigation (feature flags/rollback) -> Root Cause Investigation -> Blameless Postmortem -> Regression Test implementation.

- [ ] **Anchor Case Study (HelloFresh Release Prediction Testing):**
  - Detail how you moved regression detection from production to development by snapshot testing analytics events, reducing postmortems by 65% and hotfixes by 80%.

---

## 4. Candidate Q&A (Strategic Discussion)

> **Goal:** Ask high-impact questions that demonstrate business alignment, engineering maturity, and operational curiosity.

### 📋 Actionable TODO Checklist

- [ ] **Engineering Leadership & Operations Questions:**
  - *"What are the biggest operational friction points installers experience in the field today, and how is the mobile engineering team helping address them?"*
  - *"How does the team balance rapid delivery of new clean-energy offerings (heat pumps, photovoltaics, batteries) with long-term platform stability and refactoring?"*
  - *"How are AI assistants and MCP integrations currently being leveraged in daily engineering workflows at thermondo?"*

- [ ] **Product & Impact Questions:**
  - *"What would success look like for a Senior Android Engineer in this role over the first 6 months in terms of measurable outcomes?"*

---

## 5. Stakeholder Meeting with Product Management (30 Minutes)

> **Goal:** Demonstrate cross-functional leadership, technical translation for non-technical partners, empathy for user needs, and collaborative scope negotiation.

### 📋 Actionable TODO Checklist

- [ ] **Translating Engineering Needs to Business Outcomes:**
  - Practice explaining technical debt, architecture refactoring, and test automation in terms of release velocity, crash-free rates, support ticket reduction, and customer churn.

- [ ] **Cross-Functional Collaboration Scenarios:**
  - Prepare concrete examples of resolving scope vs. deadline conflicts with Product Managers.
  - Describe how you partner with PMs, Designers, QA, and Backend engineers during discovery, refinement, and post-release evaluation.

- [ ] **User & Operational Empathy:**
  - Explain how direct feedback from installers and customers informs technical choices and mobile feature prioritization.
