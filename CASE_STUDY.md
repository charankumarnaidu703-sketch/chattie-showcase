# Engineering Case Study — Chattie (Full-Stack Mobile & AI Platform)

> **IP Notice:** Chattie is an active, proprietary product. To protect source code, system prompts, workflow definitions, and business logic, this document omits internal implementation details, credentials, and pricing/roadmap specifics. A live screen-share walkthrough of the app and selected code is available during interviews.

**Role:** Solo Android, Backend & AI Automation Engineer  
**Stack:** Kotlin · Jetpack Compose · Material 3 · Navigation 3 · Media3 ExoPlayer · MapLibre · Supabase (PostgreSQL, Realtime, Storage, Edge Functions, RLS) · Event-Driven Automation · Gemini Multimodal LLM · Firebase Cloud Messaging (FCM v1) · Offline Speech Synthesis (MLX)

---

## System Overview

Chattie is a production, AI-assisted mobile operations and CRM platform built for solo service businesses to manage customer conversations across **WhatsApp, Email, and Voice Calls** from a single native Android app.

Instead of exposing a fragile prototype, the entire platform was engineered around **four core pillars**:

1. **Multi-Channel AI Communication** — Unified WhatsApp & Email inbox with real-time state sync, message debouncing/batching, AI-assisted draft generation & regeneration, customizable template instructions, 2-way external mailbox label synchronization, and cross-thread context merging so related messages share consistent lead state.
2. **Multimodal Voice & Call Intelligence** — On-device audio compression, cloud-signed playback fallback, multilingual speech analysis with pause-separated speaker diarization (`Owner` vs `Customer`), and an explicit AI domain-safeguard gate that blocks off-topic, silent, noisy, or adversarial audio.
3. **CRM, Maps & Real-Time Operations** — Live dashboard with Canvas sparklines, lead qualification stepper, follow-ups & reminder scheduling, unified activity timeline, contact exclusion controls, offline-first persistent disk image caching, and interactive mapping for local clients.
4. **Defense-in-Depth Security & Push Delivery** — PostgreSQL Row Level Security (RLS), private storage with MIME/filename allowlists, anti-SSRF media checks, ephemeral SHA-256 Security Vault sessions (supporting both strict password-gated and low-friction modes), email OTP recovery, and high-priority FCM v1 push notifications with deep-link routing.

---

## High-Level Architecture

```mermaid
flowchart TB
    A["Native Android App<br/>(Kotlin / Jetpack Compose / Material 3)"]
    B["Edge Functions / API Gateway<br/>(Validation, Auth &amp; Rate Limiting)"]
    C["Supabase PostgreSQL (RLS)<br/>Realtime &amp; Private Storage"]
    D["Event-Driven Automation Engine<br/>(Debouncing, Classification &amp; Routing)"]
    E["Multimodal LLM Layer<br/>(Structured JSON &amp; Safeguards)"]
    F["External Channels<br/>(WhatsApp, Gmail, FCM v1 Push)"]

    A <-->|HTTPS / RPC / Realtime| C
    A -->|Authenticated Requests| B
    B --> D
    D <--> E
    D <--> F
    F -->|Inbound Webhooks / Polling| D
    D -->|Verified Writes &amp; Audit Events| C
```

---

## Verified Engineering Metrics

| System Area | Outcome |
|---|---|
| **Audio Payload Compression** | `2,214.9 KB` WAV → **`195.5 KB`** mono 24kHz AAC (**−91.2%**) |
| **Multimodal Safeguard Suite** | **`16 / 16 PASS`** (EN, NL, HI, Hinglish, TE, Tenglish + off-topic, silence, noise, prompt injection) |
| **Speaker-Role Accuracy** | **`4 / 10 → 10 / 10`** after Chain-of-Thought role verification & balanced few-shot prompting |
| **Voice Analysis Latency** | **`7.7s` average** end-to-end with automatic retry & failure logging |
| **App Startup & UI Architecture** | Jetpack Compose + SWR in-memory caching + offline-first disk image cache + AOT Baseline Profile |
| **Security Posture** | RLS, SHA-256 ephemeral Vault sessions, private buckets, anti-SSRF checks, secret-free git history |

---

## Three Representative Hard Problems Solved

1. **Cross-Thread Context & Two-Way Channel Sync (Inbox & Messaging):**
   - Solved split-thread inconsistencies (e.g., attachments arriving on a separate email thread) by merging shared lead state and photos across related threads during both display and AI draft regeneration, paired with two-way mailbox label synchronization and unified owner-sent top sorting across WhatsApp and Email.
2. **Eliminating Silent LLM Hallucinations & Role Bias (Voice AI):**
   - Caught a critical production bug where an audio analysis node lacked a wired media input and guessed from metadata notes. Fixed it with branch-safe signed URLs, built a 16-clip offline multilingual test corpus, re-tested with **neutral metadata** (`16/16 PASS`), and fixed 6/10 flipped speaker labels via a structured pre-transcript verification step (`10/10` + pause-separated turns).
3. **Zero-Trust Hardening Without Hurting Daily UX (Platform Security):**
   - Replaced generic `HTTP 502` failures with explicit `HTTP 422` domain-safeguard states across DB constraints, Edge Functions, audit logs, and mobile UI. Built a dual-mode Security Vault (strict password challenge vs. seamless off-mode) with hashed ephemeral sessions, OTP reset, and database-enforced field sanitization.

---

## Key Product & Engineering Lessons Learned

1. **Value-for-Money & Apple-Inspired Craft:** Early versions of Chattie solved real problems technically, but the perceived value did not yet match what a paying business expects. Drawing inspiration from Apple — where premium pricing is backed by calm visual hierarchy, intuitive UX, reliability, and clear problem-solution fit — I refocused development on elevating interaction polish, visual quality, and end-to-end dependability so the product earns its price.
2. **Data as a Product Byproduct *(Planned AI Flywheel)*:** Looking ahead, I plan to capture everyday usage as a compounding data byproduct — specifically tracking which AI-generated drafts owners **accept, edit, or reject**. Turning normal workflow actions into structured preference data creates a feedback loop for continuously evaluating, ranking, and fine-tuning backend LLMs to real business tone and conversion quality.

---

## What I'd Like to Walk Through Live

Because the repository is private, I'm happy to share my screen during an interview to walk through the architecture, Android Compose code, database RLS/RPC design, and automated testing harnesses.

**Contact:** R. Siva Naga Charan Kumar · charankumar35777@gmail.com · [LinkedIn](https://www.linkedin.com/in/charanbuilds) · [GitHub](https://github.com/charankumarnaidu703-sketch)
