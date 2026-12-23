# Chattie — Full-System Engineering Showcase

> **Private Repository Notice:** Chattie is an active, proprietary product. To protect source code, internal workflows, system prompts, and business IP, the production repository is kept private. This public showcase shares the high-level architecture, engineering pillars, verified metrics, and hard problems solved. **A live screen-share walkthrough is available during interviews.**

---

## What Is Chattie?

Chattie is a production **AI-powered multi-channel mobile CRM and operations platform** built solo for service businesses. It unifies **WhatsApp, Email, and Voice Calls** inside a native Android app backed by a hardened PostgreSQL + Edge Functions architecture and event-driven AI automation.

---

## System Architecture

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

## Core Engineering Pillars

- **Multi-Channel AI Communications:** Unified WhatsApp & Email inbox, real-time sync, debounce/batching pipelines, AI draft generation & regeneration, customizable template instructions, 2-way external mailbox label sync, and cross-thread context merging.
- **Voice & Call Intelligence:** On-device audio compression, cloud-signed playback fallback, multilingual transcription with pause-separated speaker diarization (`Owner` vs `Customer`), and explicit domain-safeguard blocking.
- **CRM, Maps & Mobile Performance:** Dashboard with Canvas sparklines, lead qualification pipeline, follow-ups & reminders, unified activity timeline, contact exclusions, interactive local-client maps, SWR in-memory caching, offline-first disk image caching, and AOT Baseline Profile.
- **Defense-in-Depth Security & Push:** PostgreSQL RLS, private object storage with strict MIME/filename allowlists, anti-SSRF media validation, dual-mode ephemeral SHA-256 Security Vault sessions with email OTP recovery, sanitized audit logging, and high-priority FCM v1 push notifications with deep linking.

---

## Tech Stack

- **Mobile:** Kotlin, Jetpack Compose, Material 3, Navigation 3, Media3 ExoPlayer, MapLibre
- **Backend & Data:** Supabase (PostgreSQL, Row Level Security, Realtime, Private Storage, Edge Functions)
- **AI & Automation:** Event-driven workflow orchestration, Gemini multimodal LLM (structured JSON + audio), offline evaluation corpus (`mlx-audio`, `Kokoro-82M`, `OmniVoice`)
- **Delivery & Security:** Firebase Cloud Messaging (FCM v1), R8 / Baseline Profile, wave-based E2E QA & automated HTML test reports

---

## Verified Engineering Metrics

| Area | Metric / Outcome |
|---|---|
| **Unified Channels** | 3 channels in one native Android app (WhatsApp, Email, Voice Calls) |
| **On-Device Audio Compression** | `2,214.9 KB` WAV &rarr; `195.5 KB` mono 24kHz AAC (**&minus;91.2% size**) |
| **Zero-Hint Real-Audio QA Suite** | **16 / 16 PASS** (EN, NL, HI, Hinglish, TE, Tenglish + off-topic, silence, noise, prompt injection) |
| **Multilingual Speaker Attribution** | **4 / 10 &rarr; 10 / 10** accuracy with Chain-of-Thought role verification &amp; pause-separated turns |
| **Voice Analysis Latency** | **`7.7s` average** end-to-end with automatic retry &amp; failure logging |
| **Security Architecture** | RLS, SHA-256 ephemeral Vault sessions, anti-SSRF checks, `HTTP 422` safeguard contracts, zero committed secrets |

---

## Key Product & Engineering Lessons Learned

1. **Value-for-Money & Apple-Inspired Craft:** Solving a problem technically isn't enough if a product asks users to pay. Taking inspiration from Apple's emphasis on clarity, calm UX, reliability, and cohesive visual craft, I shifted from simply shipping features to refining user experience and solution quality so the product delivers clear value for money.
2. **Data as a Product Byproduct *(Planned AI Flywheel)*:** A core concept planned for future releases is capturing everyday usage as a compounding byproduct — specifically recording which AI-generated responses owners **accept, edit, or reject** — to build a continuous feedback loop for evaluating and fine-tuning backend LLMs.

---

## Demo & Case Study

- **90–120s Full-App Demo Video:** `[Add unlisted Loom / YouTube link here]`
- **1-Page Engineering Case Study:** [CASE_STUDY.md](./CASE_STUDY.md)

---

## Contact

- **Name:** R. Siva Naga Charan Kumar
- **Email:** charankumar35777@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/charanbuilds
- **GitHub:** https://github.com/charankumarnaidu703-sketch
