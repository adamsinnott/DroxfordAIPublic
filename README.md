# Droxford AI

Droxford AI is a mobile assistant focused on one place: Droxford and the surrounding Meon Valley.  
It helps residents and visitors get fast, conversational answers about local services, village history, parish council information, community groups, and practical day-to-day details.

Currently available on the App Store for iPhone, iPad, and Mac.

<p align="center">
  <a href="https://apps.apple.com/us/app/droxford-ai/id6753867436">
    <img src="assets/appstore.svg" alt="Download on the App Store" width="220" height="56"/>
  </a>
  <a href="https://apps.apple.com/us/app/droxford-ai/id6753867436">
    <img src="assets/appstoreiOS.svg" alt="Download on the App Store for iOS" width="220" height="56"/>
  </a>
</p>

## App Screenshots

<p align="center">
  <img src="assets/storeImage1.webp" alt="Droxford AI screenshot 1" width="32%" />
  <img src="assets/storeImage2.webp" alt="Droxford AI screenshot 2" width="32%" />
  <img src="assets/storeImage3.webp" alt="Droxford AI screenshot 3" width="32%" />
</p>

App name, logo, and screenshots are trademarks/assets of Adam Sinnott.

## What Makes It Useful

- Place-based AI that prioritizes local context over generic web answers.
- A single chat interface for historical records, council information, community services, and local news.
- Real operational data flow, not just static prompt engineering: ingestion + retrieval + orchestration + mobile UX.
- Accessibility-conscious mobile UX with configurable text size and persistent user settings.

## Repository Scope

This is a public architecture and product showcase repository for Droxford AI.

- Included: product overview, architecture diagrams, screenshots, and release links.
- Not included: production source code, infrastructure configuration, secrets, and internal operational data.
- Purpose: provide a clear public technical overview for users, collaborators, and future clients while protecting production systems and user privacy.

## How to Evaluate This Project

Because production source code is intentionally excluded, this repository is designed for architecture and product evaluation.

- Product walkthrough: review the App Store listing and screenshots to understand UX, scope, and platform support.
- Architecture review: use the diagrams in this README to trace request flow, security boundaries, orchestration, and ingestion.
- Validation scenarios: test in-app prompts for local history, services, practical local queries, and link-following behavior.
- Reliability and operations: review documented controls for authentication, rate limiting, observability, and support/security reporting.

## Project Ownership

Droxford AI was designed, built, and shipped by Adam Sinnott (solo developer).

- Product: concept, feature definition, UX flows, and release scope.
- Mobile engineering: React Native/Expo application architecture and implementation.
- Backend engineering: secure API boundary, orchestration workflows, and data access patterns.
- Data operations: ingestion pipeline design, normalization, and retrieval structure.
- Security and operations: authentication, abuse controls, observability, QA strategy, and release management.

## End-to-End Architecture

Mobile app -> Supabase Edge Function proxy -> n8n AI workflow -> Postgres-backed knowledge + tools -> response to app.

## Architecture Overview

```mermaid
flowchart TB
  App["Mobile App"]
  Security["Secure API Layer<br/>auth, throttling, policy enforcement"]
  AI["AI Orchestration Layer"]
  Data["Managed Data Platform"]
  Pipelines["Automated Ingestion Pipelines"]

  App --> Security --> AI
  AI <--> Data
  Pipelines --> Data
  AI --> Security --> App
```

## High-Level Technical Diagram

```mermaid
flowchart LR
  subgraph Client["Client + Secure Access Layer"]
    direction LR
    Mobile["Mobile App"]
    Api["Supabase API Endpoint"]
    Guard["API Security Controls<br/>JWT validation • rate limiting • request checks"]
    Mobile -->|chat request| Api --> Guard
  end

  subgraph WF1["AI Orchestration"]
    direction TB
    Entry["Authenticated Workflow Entry"]
    Prep["Input Normalization + Context Enrichment"]
    Agent["Central AI Agent"]
    Respond["Response Formatter"]
    Entry --> Prep --> Agent --> Respond

    ToolHub["Tooling Layer<br/>knowledge lookup • news • local services • utilities"]
    Agent --> ToolHub

    Memory["Conversation Memory Store"]
    Agent <-->|read/write context| Memory
  end

  subgraph Data["Managed Data Layer (Supabase/Postgres)"]
    direction TB
    Docs["Documents Repository"]
    Views["Read-Optimized Views"]
    Docs --> Views
  end

  subgraph WF2["Content Ingestion"]
    direction TB
    SourceA["Drive/File Ingestion"]
    SourceB["Scheduled Web/PDF Ingestion"]
    Process["Extract + Normalize + Classify"]
    Load["Upsert into Documents Repository"]
    SourceA --> Process --> Load
    SourceB --> Process
  end

  Guard -->|forward request| Entry
  Respond --> Guard -->|response| Api --> Mobile
  ToolHub --> Views
  Load --> Docs
```

## Technology Stack (Public Summary)

- Mobile app: React Native + Expo + TypeScript.
- Navigation and UI: Expo Router + React Native Paper with custom design tokens.
- State and persistence: Zustand + AsyncStorage.
- Backend edge layer: Supabase Edge Functions (Deno) with JWT validation, CORS controls, and rate limiting.
- AI orchestration: n8n workflows with tool calling and retrieval.
- Data layer: Supabase Postgres views for local knowledge and conversation context.
- Integrations: Google Places APIs and curated local/community data sources.
- Observability: Sentry with sensitive-field scrubbing.
- QA and tooling: Jest, Testing Library, ESLint, strict TypeScript, and Prettier.
- Delivery: EAS build profiles and Expo OTA update channels.

## Key Product Capabilities

- Multi-chat session UX with local persistence, archiving, and deletion.
- Markdown-aware assistant rendering with safe link handling.
- Quick prompt chips for common local queries.
- Theme and readability controls for different user preferences.
- In-app feedback entry points and production telemetry for issue diagnosis.

## Security and Privacy Controls

- Authenticated API boundary: requests pass through JWT validation before workflow execution.
- Abuse protection: rate limiting and request validation at the API guard layer.
- Server-side policy enforcement: orchestration and data access controls stay in backend workflows, not in the client.
- Managed data platform: conversation and document access are handled through controlled Postgres/Supabase interfaces.
- Segregated ingestion pipeline: external documents are normalized before being written to the primary knowledge repository.

## Impact and Outcomes

- Release status: publicly listed on the App Store for iPhone, iPad, and Mac.
- Validation phase: currently in controlled testing while reliability and coverage are validated.
- Technical readiness: production architecture, automated ingestion, authenticated API controls, and observability are in active operation.

## Support and Privacy

- Support: see [SUPPORT.md](SUPPORT.md).
- Contact form: https://appcreators.co.uk/contact-us/
- Privacy policy: https://appcreators.co.uk/droxford-ai-privacy-policy/
- Security policy: see [SECURITY.md](SECURITY.md).

## License

This repository is licensed under CC BY-NC-ND 4.0. See [LICENSE](LICENSE).
