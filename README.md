# AI Automation Studio

**Universal Config-Driven Multi-Agent AI Content, Media & Browser Automation Framework**

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Playwright](https://img.shields.io/badge/Playwright-Browser%20Automation-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev/)
[![Gemini API](https://img.shields.io/badge/Gemini%20API-Multimodal%20AI-4285F4?logo=google&logoColor=white)](https://ai.google.dev/)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-Media%20Pipeline-007808?logo=ffmpeg&logoColor=white)](https://ffmpeg.org/)
[![Portfolio](https://img.shields.io/badge/Portfolio-gagan--kumar.vercel.app-000000?logo=vercel&logoColor=white)](https://gagan-kumar.vercel.app)

---

## Architecture

```mermaid
flowchart LR
  A["config/accounts.json"] --> B["Orchestrator & Queue"]
  B --> C["Gemini AI Copy & SEO"]
  B --> D["FFmpeg + OpenCV Media Pipeline"]
  C --> E["Playwright Persistent Publishers"]
  D --> E
  E --> F["DOM + HTTP 200 Audit Logs"]
```

---

## Core Capabilities

- **Multi-Tenant Config-Driven Routing:** Define isolated workspaces, schedules, brand voices, and target channels inside `config/accounts.json` without hardcoding tenant logic.
- **Orchestrator & Retry Queue:** Deterministic job scheduling with exponential backoff, per-tenant rate-limiting, and idempotent execution state.
- **Gemini AI Copy & SEO Engine:** Structured JSON generation for titles, descriptions, hashtags, and platform-specific metadata with schema validation.
- **FFmpeg + OpenCV Media Pipeline:** Automated video transcoding, aspect-ratio normalization, scene-aware frame extraction, and dynamic thumbnail compositing.
- **Playwright Persistent Publishers:** Isolated persistent browser contexts per tenant with resilient locator strategies and headless/headed execution modes.
- **DOM + HTTP 200 Audit Logs:** Post-action DOM verification and network/HTTP 200 response assertions with structured JSONL audit trails.

---

## Quick Start CLI

```bash
# 1. Clone the repository
git clone https://github.com/finxpress2307/ai-automation-studio.git
cd ai-automation-studio

# 2. Install dependencies & Playwright browsers
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
playwright install chromium

# 3. Configure tenants from the example template
cp config/accounts.example.json config/accounts.json
export GEMINI_API_KEY="your_api_key_here"

# 4. Run a dry-run validation or full orchestration cycle
python -m studio.cli validate --config config/accounts.json
python -m studio.cli run --tenant creator_alpha --dry-run
python -m studio.cli run --all
```

---

## Configuration

See [`config/accounts.example.json`](config/accounts.example.json) for a multi-tenant template supporting independent schedules, media profiles, and publisher targets.

---

## Author

**Gagan Kumar** — Full-Stack & AI Automation Engineer  
Live Portfolio: [https://gagan-kumar.vercel.app](https://gagan-kumar.vercel.app)
