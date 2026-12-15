<picture>
  <source media="(max-width: 600px)" srcset="assets/portfolio-banner-mobile.svg">
  <img src="assets/portfolio-banner.svg" width="100%" alt="DotasPlus — evidence-linked threat intelligence">
</picture>

<p align="right"><a href="README.md">한국어</a> / <strong>English</strong></p>

# DotasPlus — Asset-aware Threat Intelligence Alerts

**Cyber Threat Intelligence · Asset Monitoring · Automated Telegram Alerts**  
**Documented development/test activity:** December 2025–September 2026

## Project overview

Register protected domains, IP addresses or email addresses, extract indicators from collected threat documents, and turn asset-relevant matches into deduplicated incidents. When configured, Telegram delivers notifications for new incidents.

| Earlier DOTAS | DotasPlus |
|---|---|
| Public-source collection and IOC extraction | Source, document and indicator provenance |
| CSV records and duplicate suppression | PostgreSQL incident records |
| Telegram alert delivery | Asset-aware incident notifications |
| Python script | FastAPI, Celery, Redis and Docker Compose |

[Earlier DOTAS work](https://github.com/rasasoe/DarkWeb_Alarm) · [Developer profile](https://github.com/rasasoe)

## Live demonstration — original team project

<p align="center">
  <a href="https://github.com/user-attachments/assets/d627117c-b599-4b57-834a-d9bb4155cfcd"><img src="https://github.com/user-attachments/assets/d627117c-b599-4b57-834a-d9bb4155cfcd" width="100%" alt="Original OSINT Alarm team-project demonstration GIF"></a>
</p>
<p align="center"><sub>Original OSINT_Alarm team demonstration · <a href="https://github.com/suhyeon514/OSINT_Alarm/blob/3d421d94364d1a362ec614b92e56794116a10d7b/README.md">Source README</a> · <a href="https://github.com/suhyeon514/OSINT_Alarm/tree/rasasoe">rasasoe contribution branch</a></sub></p>

This footage documents the related team project, not a separate end-to-end test of the current DotasPlus release.

## Demo workflow

| Register assets | Analyze threat documents | Deliver results |
|---|---|---|
| Domain / IP / Email | Normalize and match indicators | Incident / Telegram |

### Telegram notification

The following is an **illustrative message** based on the [notification implementation](app/tasks.py), not a screenshot of a received alert.

```text
[DotasPlus] New CTI incident
ID: 1
Title: Indicator matched protected asset: Corporate Domain
Severity: 4/5
Source: osint
```

To reproduce the local demo, follow the [Korean quick start](README.md#빠른-시작), register `example.com` and the local fixture source, request a crawl, and inspect incidents and findings. To exercise Telegram delivery, configure `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` in the local environment; never commit credentials.

[Demo input](fixtures/sample.html) · [Pipeline](app/tasks.py) · [Asset matching](app/pipeline.py) · [Tests](tests/test_pipeline.py)

**Evidence:** Nine local HTML/SQLite fixture tests passed. The demo instructions are based on the implementation, not a claim that live Telegram delivery or the full Docker Compose stack has been verified.

---

## Architecture

```mermaid
flowchart LR
  SRC["Registered Source"] --> RAW["Document / Provenance"]
  RAW --> IOC["IOC Extraction / Normalization"]
  IOC --> MATCH["Protected Asset Matching"]
  MATCH --> INCIDENT["Deduplicated Incident"]
  INCIDENT --> API["FastAPI / Finding Export"]
  INCIDENT --> TG["Telegram (optional)"]
```

## Key components

- Source and protected-asset registration via FastAPI.
- Collected document preservation, extraction of IOC candidates, and normalization.
- Linking candidate indicators to registered assets and deduplicating incidents.
- Persistent ORM/API/task contracts and a common Finding v1.0 export.
- Optional notification integration, depending on configuration.
- Explicit scope boundaries; Tor routing is optional and requires an operator-configured SOCKS5h proxy.

## Evidence and limitations

- [PR #2](https://github.com/rasasoe/DotasPlus/pull/2/files): ORM/API/task contract alignment, persistence, duplicate handling and scope controls.
- **9 unit tests passed on September 16, 2026** using local HTML and SQLite fixtures for IOC parsing, asset matching, duplicate handling and collection boundaries.
- The recorded test run did **not** exercise a complete PostgreSQL / Redis / Celery Docker Compose stack or fetch external threat sites.
- An IOC match is **investigative context**, not proof of compromise or a measured detection rate.

## Project positioning

This is a **defensive CTI pipeline**, not an intrusion tool or a claim to have access to third-party private data. It complements [Python ASM](https://github.com/rasasoe/python-asm-framework) (external exposure) and [VSH](https://github.com/rasasoe/VSH) (application security).

## Run and configure

Please refer to the **[한국어 README](README.md)** for actual environment variables, API examples, scope allowlist configuration and tests. The project contains no credential bypass or data-exfiltration functionality.

---

*DotasPlus · Cyber Threat Intelligence / OSINT · Prototype*
