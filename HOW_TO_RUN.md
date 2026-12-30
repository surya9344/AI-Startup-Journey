# How to Run — Cybersecurity AI & Hacking AI

This guide explains how to prepare your environment, configure an isolated sandbox, and run a **Cybersecurity AI (Blue Team) & Hacking AI (Red Team)** task cycle.

> **Current Repository Status (Documentation Phase):**
> This repository currently contains **architecture and design documentation only**:
> - [`README.md`](./README.md)
> - [`STEP_BY_STEP.md`](./STEP_BY_STEP.md)
> - [`HOW_TO_RUN.md`](./HOW_TO_RUN.md)
>
> There is **no runnable application source code, `package.json`, `requirements.txt`, or `Dockerfile` yet**. All CLI commands and directory layouts below are **planned reference blueprints** intended to guide local setup today and match the workflow as implementation is added. Do not expect the `orchestrator` / `python -m ...` commands to execute until the corresponding source files are committed.

---

## Planned Runtime Layout

As implementation is added, the repository is planned to follow a modular structure like this:

```text
AI-Startup-Journey/
├── README.md                  # Project vision & "Rivals & Friends" overview
├── STEP_BY_STEP.md            # Detailed 7-phase lifecycle & report schema
├── HOW_TO_RUN.md              # This setup and execution guide
├── .env.example               # Placeholder environment variables (planned)
├── docker-compose.sandbox.yml # Isolated sandbox network & test targets (planned)
├── agents/
│   ├── hacker_ai/             # Red Team agent: recon, discovery, controlled testing
│   └── cybersecurity_ai/      # Blue Team agent: detection, defense, patching
├── orchestrator/              # Cycle runner & task handoff controller
├── knowledge_base/            # Shared memory, rules, and self-improvement logs
└── reports/                   # Generated Hacker AI -> Cybersecurity AI reports
```

---

## Prerequisites

Install the following tools before setting up the sandbox and future runtime:

| Tool | Recommended Version | Purpose |
| :--- | :--- | :--- |
| **Git** | 2.30+ | Clone the repository and track changes |
| **Python** *(or Node.js)* | Python 3.10+ *(or Node.js 20+)* | Run the planned AI agent orchestrator and scripts |
| **Docker & Docker Compose** | Latest stable | Run isolated, offline target sandboxes safely |
| **LLM API Key** *(optional)* | Provider of your choice | Power agent reasoning, analysis, and report generation (can also use local models) |

Verify your local toolchain:

```bash
git --version
python3 --version   # or: node --version
docker --version
docker compose version
```

---

## Step 1: Clone the Repository & Read the Docs

Clone the project and inspect the documentation in order:

```bash
git clone https://github.com/surya9344/AI-Startup-Journey.git
cd AI-Startup-Journey
```

Read the documentation in this order to understand the full design before running any experiments:

1. [`README.md`](./README.md) — Core philosophy (**rivals and friends**), agent roles, and architecture overview.
2. [`STEP_BY_STEP.md`](./STEP_BY_STEP.md) — Complete task lifecycle, attack/defense flow, report template, and mutual self-improvement loop.
3. [`HOW_TO_RUN.md`](./HOW_TO_RUN.md) — This guide for environment setup, sandboxing, and execution workflow.

---

## Step 2: Recommended Local Sandbox Setup

Always isolate test targets so neither **Hacker AI** nor any experimental script can reach external networks or production systems.

### 1. Create an Internal-Only Docker Network

Use the `--internal` flag so containers inside the sandbox can communicate with each other, **without** outbound internet access:

```bash
docker network create --internal ai-security-sandbox
```

### 2. Deploy an Authorized Practice Target

Choose an offline, intentionally vulnerable practice target that you run locally for educational testing — for example:

- A local test web app or REST API you built yourself
- A deliberately vulnerable training container attached strictly to `ai-security-sandbox` (with **no** public port exposure; bind only to `127.0.0.1` if you need to inspect it locally)

Example pattern for attaching a local practice target container:

```bash
# Example only — replace <your-local-target-image> with an authorized test image
docker run -d \
  --name sandbox-target \
  --network ai-security-sandbox \
  --publish 127.0.0.1:8080:8080 \
  <your-local-target-image>
```

> **Isolation check:** Confirm the target is only bound to `127.0.0.1` (not `0.0.0.0`) and cannot reach external hosts from inside the container.

---

## Step 3: Environment Configuration

When the runtime is implemented, copy `.env.example` to `.env` and fill in your local values. **Never commit `.env` or real API keys to Git.**

Below is a reference `.env.example` template with placeholder variable names:

```dotenv
# --- Execution Mode & Safety ---
SANDBOX_MODE=true
ALLOW_EXTERNAL_TARGETS=false
TARGET_NETWORK=ai-security-sandbox
TARGET_BASE_URL=http://sandbox-target:8080
MAX_ATTACK_INTENSITY=controlled

# --- LLM Backend (Optional — use a local model or your own API key) ---
LLM_PROVIDER=placeholder_provider
LLM_MODEL=placeholder_model_name
LLM_API_KEY=your_api_key_here

# --- Output & Learning Paths ---
REPORT_OUTPUT_DIR=./reports
KNOWLEDGE_BASE_DIR=./knowledge_base
LOG_LEVEL=INFO
```

Before storing secrets locally, make sure `.env` is ignored by Git:

```bash
grep -qxF ".env" .gitignore 2>/dev/null || echo ".env" >> .gitignore
```

---

## Step 4: Planned Execution Workflow (Single Dual-AI Cycle)

> **Planned / Reference Commands:** The CLI commands in this section illustrate the intended interface once the codebase is implemented. They are **not yet runnable** in this documentation-only repository.

Each task round executes one complete **Rivals & Friends** cycle across your isolated sandbox target:

### 4.1 Initialize the Sandbox Target

Reset the target environment to a clean baseline snapshot so metrics and retests are reproducible.

```bash
# [PLANNED] Start the isolated sandbox stack and verify health
docker compose -f docker-compose.sandbox.yml up -d
python3 -m orchestrator init-target --target http://sandbox-target:8080 --verify-isolation
```

### 4.2 Run Hacker AI (Red Team)

Hacker AI performs scoped reconnaissance, identifies potential loopholes in the target (web app, API, app, or system), and executes controlled, non-destructive proof-of-concept tests inside the sandbox.

```bash
# [PLANNED] Run Red Team recon, loophole discovery, and controlled testing
python3 -m agents.hacker_ai run \
  --target http://sandbox-target:8080 \
  --scope authorized-sandbox \
  --output ./reports/red_team_findings.json
```

### 4.3 Run Cybersecurity AI (Blue Team)

Cybersecurity AI monitors telemetry, detects the simulated intrusion, traces the root cause, and applies hardening rules or code/config patches to close the loophole.

```bash
# [PLANNED] Run Blue Team detection, defense, and patch generation
python3 -m agents.cybersecurity_ai defend \
  --target http://sandbox-target:8080 \
  --findings ./reports/red_team_findings.json \
  --patch-out ./reports/blue_team_patch.json
```

### 4.4 Generate & Deliver the Hacker AI -> Cybersecurity AI Report

After retesting verifies whether the loophole is closed, Hacker AI delivers a structured after-action report to Cybersecurity AI (see the report template in [`STEP_BY_STEP.md`](./STEP_BY_STEP.md)).

```bash
# [PLANNED] Compile and deliver the structured handoff report
python3 -m orchestrator report \
  --red ./reports/red_team_findings.json \
  --blue ./reports/blue_team_patch.json \
  --out ./reports/cycle_001_report.md
```

### 4.5 Trigger Mutual Self-Improvement & Memory Update

Both agents update their shared knowledge base and playbooks from the completed round:
- **Cybersecurity AI** improves detection signatures, patch templates, and response speed.
- **Hacker AI** improves recon coverage, loophole chaining, and test accuracy (fewer false positives).

```bash
# [PLANNED] Update both agents' memory/knowledge base from the cycle report
python3 -m orchestrator learn \
  --report ./reports/cycle_001_report.md \
  --kb ./knowledge_base
```

### 4.6 Clean Up the Sandbox

When finished testing, stop and remove the temporary sandbox containers:

```bash
docker compose -f docker-compose.sandbox.yml down -v
docker network rm ai-security-sandbox
```

---

## Step 5: Reviewing Outputs, Reports & Improvement Logs

After each planned cycle completes, review these artifacts to verify progress over time:

| Artifact | Planned Path | What to Check |
| :--- | :--- | :--- |
| **Red Team Findings** | `./reports/red_team_findings.json` | Discovered loopholes, affected endpoints/components, severity |
| **Blue Team Patch Log** | `./reports/blue_team_patch.json` | Detection alerts, root-cause notes, applied fixes/rules |
| **After-Action Report** | `./reports/cycle_<NNN>_report.md` | Hacker AI -> Cybersecurity AI summary, proof of fix, recommendations |
| **Knowledge Base / Memory** | `./knowledge_base/` | New defense patterns, updated recon heuristics, avoided repeat bugs |

Track improvement across rounds using metrics such as Mean Time to Detect (MTTD), Mean Time to Remediate (MTTR), patch verification rate, repeat-vulnerability rate, and test coverage score (detailed in [`STEP_BY_STEP.md`](./STEP_BY_STEP.md)).

---

## Troubleshooting & Common Setup Checks

| Issue | Likely Cause | Fix |
| :--- | :--- | :--- |
| `docker: permission denied` | Current user lacks Docker group access | Add your user to the `docker` group (`sudo usermod -aG docker $USER`) and restart your shell |
| `network ai-security-sandbox already exists` | Network was created in an earlier session | Reuse it or recreate with `docker network rm ai-security-sandbox` |
| Target container unreachable from host | Bound to internal network only | Expose explicitly to localhost only (`127.0.0.1:<port>:<port>`) when debugging |
| `python3 -m orchestrator` fails with `No module named orchestrator` | Implementation code is not in the repo yet | Expected during the documentation phase — verify the repo status note at the top of this file |
| Missing or invalid `LLM_API_KEY` | `.env` not created or placeholder value left in place | Copy `.env.example` to `.env` and supply a valid key, or switch to a local model provider |

---

## Safety & Legal Rules

- **Authorization Required:** Only run security tests against systems, apps, APIs, and networks you **own** or have **explicit written permission** to test.
- **No Public or Third-Party Targets:** Never point Hacker AI at public websites, external IPs, or services outside your isolated sandbox.
- **Keep Sandboxes Offline:** Always use isolated Docker networks (`--internal`) and bind any local inspection ports strictly to `127.0.0.1`.
- **Protect Secrets:** Never commit API keys, tokens, credentials, or sensitive scan logs to the repository.
- **Educational & Defensive Purpose:** The goal of the **Rivals & Friends** loop is to strengthen defenses, eliminate loopholes, and build safer software.

---

## Navigation

- Back to Overview: [`README.md`](./README.md)
- Detailed Lifecycle & Report Template: [`STEP_BY_STEP.md`](./STEP_BY_STEP.md)
