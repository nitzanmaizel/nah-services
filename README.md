# NAH: emergency operations platform

The operations system of **Nechama VeHatzala**, a volunteer emergency medical organization in Israel that runs ambulances and emergency motorcycles. It replaces paper forms, spreadsheets and WhatsApp coordination with one Hebrew, mobile-first system that keeps working without reception.

| | |
| --- | --- |
| **Status** | In production, in daily use by volunteers, dispatch and office staff |
| **My role** | Sole developer: requirements with the staff, design, build, deployment |
| **Core stack** | React, TypeScript, Fastify, Cloud Functions, Firestore, Google Cloud |

> The source code is private, because the system holds medical and personal data. This repository documents what the system does and how it is built. I am happy to walk through the code in an interview.

<!-- SCREENSHOT: docs/screenshots/app-home.png — the volunteer app home screen (dev environment, seed data) -->
<!-- SCREENSHOT: docs/screenshots/console-dispatch.png — the admin console dispatch view (dev environment, seed data) -->

## What it does

| Area | For whom | What it replaces |
| --- | --- | --- |
| Shifts | Volunteers | A paper log of who is on which vehicle |
| Vehicle inspections | Volunteers, fleet officer | A paper checklist, with shortages reported by phone |
| Medical reports | Volunteers, hospitals | A handwritten patient form, handed over at the hospital |
| Incidents and dispatch | Dispatch, responders | WhatsApp groups |
| Equipment loans | Office staff, the public | A spreadsheet |
| Fleet and documents | Fleet officer | Reminders kept by hand for licences, insurance and service dates |
| Users and permissions | Admin | Nothing: there was no access control |

## The parts

- **Volunteer app.** A React single-page app, installed as a PWA and shipped as an Android app (Capacitor). Hebrew and right-to-left throughout.
- **Admin console.** A second React app for dispatch, the secretariat, the fleet officer and admins.
- **API.** A Fastify service on Cloud Run for the features that need real server logic: equipment stock accounting, rendering medical reports to PDF and delivering them to hospitals, and user provisioning.
- **Cloud Functions.** Event-driven work: syncing roles into auth claims, push notification fan-out, sequential report numbers, and daily sweeps for expiring documents.
- **Shared domain package.** Types, Zod schemas and business rules, written once and imported by both apps and the API.

## Architecture

```mermaid
flowchart TB
    subgraph Clients
        APP["Volunteer app<br/>React PWA + Android"]
        CONSOLE["Admin console<br/>React"]
    end

    AUTH["Firebase Auth<br/>phone OTP, email link, passkeys"]
    DB[("Firestore<br/>security rules = authorization")]
    API["Fastify API<br/>Cloud Run"]
    FN["Cloud Functions<br/>triggers and scheduled sweeps"]
    PUSH["Push notifications"]
    HOSP["Hospitals<br/>PDF by email or fax"]

    APP -->|"live reads, offline writes"| DB
    CONSOLE -->|"live reads"| DB
    APP -->|"ID token"| API
    CONSOLE -->|"ID token"| API
    APP --- AUTH
    CONSOLE --- AUTH
    API -->|"admin SDK"| DB
    DB -->|"document triggers"| FN
    FN --> PUSH
    API --> HOSP
```

### The decisions that shaped it

**One database, two ways in.** Modules that need live updates and offline use (shifts, inspections, reports, incidents) talk to Firestore directly, with security rules as the authorization layer. Features with real server logic go through the API, which verifies the caller's ID token on every request. Moving a live module behind the server would mean rebuilding realtime and offline for no gain.

**Offline is a requirement, not a feature.** Volunteers fill inspections and reports in places with no reception. Three layers cooperate: Firestore's local persistence for reads, an explicit outbox in IndexedDB for records that must not be lost, and a service worker that precaches the app shell. Outbox entries use deterministic document ids, so a retry after a flaky connection never creates a duplicate.

**Authorization travels in the token.** A user's role and status live on their document and are mirrored into auth claims by a function. Deactivating a user revokes their sessions. Firestore rules deny by default, volunteers read and write only their own records, and medical reports can never be deleted from a client.

**Business rules exist once.** The apps and the API import the same schemas and rules from one package, so a rule change is one edit that the type checker verifies across all three.

## Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, TypeScript (strict), Vite, MUI, TanStack Query, Zod, i18next |
| Mobile | PWA (service worker, IndexedDB outbox), Capacitor for Android |
| Backend | Node.js, Fastify, Cloud Functions (2nd gen) |
| Data and auth | Firestore, Firebase Auth, Cloud Storage |
| Cloud | Google Cloud: Cloud Run, Cloud Build, Artifact Registry, Firebase Hosting |
| CI/CD | GitHub Actions, Workload Identity Federation (no key files), separate dev and production projects |
| Testing | Vitest, Playwright, Firebase emulators |

## Delivery

Every change reaches `main` through a pull request that must pass type checking, linting, duplicate-code and dead-code checks, and tests with a coverage threshold that can only go up. A merge to `main` deploys the dev environment. Production is a separate, deliberate step: a pull request into the `production` branch, an end-to-end smoke test, and a manual confirmation.

One pipeline deploys everything in order: security rules, functions, the API image, the signed Android build, and both web apps.

## How it was built

I designed and built the system on my own, working directly with the organization's staff to turn how they actually work into software. I used Claude Code as a pair programmer throughout. The architecture, the decision log and the review of every change before it was committed are mine.

## Contact

Nitzan Maizel · [LinkedIn](https://www.linkedin.com/in/nitzan-maizel/)
