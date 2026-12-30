# Step-by-Step Lifecycle: Cybersecurity AI & Hacking AI

> **Responsible-Use Notice:** This workflow is designed strictly for **authorized security testing, educational research, and defensive hardening** inside isolated, self-owned sandboxes. Never execute offensive steps against systems, applications, APIs, or networks without explicit written authorization.

---

## Navigation

- **[README.md](./README.md)** — Project overview, philosophy, and architecture map
- **[STEP_BY_STEP.md](./STEP_BY_STEP.md)** — Detailed lifecycle, report templates, and self-improvement loop *(this file)*
- **[HOW_TO_RUN.md](./HOW_TO_RUN.md)** — Prerequisites, sandbox setup, and execution guide

---

## 1. Architecture Overview: Rivals & Friends

The **Cybersecurity AI (Blue Team / Defender)** and **Hacking AI (Red Team / Attacker)** operate in a continuous **purple-team loop**:

- **As rivals:** During each task round, Hacker AI tries to uncover and exploit weaknesses before Cybersecurity AI can spot and seal them. Cybersecurity AI tries to detect, contain, and patch those weaknesses first.
- **As friends:** After every round, Hacker AI delivers a structured, honest after-action report to Cybersecurity AI. Both agents then write what they learned to a **Shared Knowledge Base** so **both** grow sharper, faster, and more accurate on every subsequent task.

### Supported Authorized Target Classes

All targets run inside an isolated, authorized sandbox environment:

| Target Class | Examples of What Is Tested |
| :--- | :--- |
| **Systems & Hosts** | OS configurations, file permissions, service hardening, privilege boundaries |
| **Web Applications** | Authentication flows, session handling, input validation, access control |
| **Mobile & Desktop Apps** | Local data storage, IPC/deeplink handling, API token management, update verification |
| **APIs & Microservices** | Authorization checks (BOLA/IDOR), rate limiting, schema validation, secret exposure |
| **Cloud & Network Services** | Firewall/security-group rules, IAM least-privilege policies, container isolation, TLS config |

---

## 2. Full Task Round Sequence

The Mermaid sequence diagram below illustrates a single end-to-end task round between the four core components:

```mermaid
sequenceDiagram
    autonumber
    participant Target as Target Environment (Sandbox)
    participant Hacker as Hacker AI (Red Team)
    participant Cyber as Cybersecurity AI (Blue Team)
    participant KB as Shared Knowledge Base

    Note over Target,KB: Phase 1 — Scope & Authorized Sandbox Setup
    KB-->>Hacker: Load latest recon playbooks & known patterns
    KB-->>Cyber: Load latest detection rules & hardening baselines
    Hacker->>Target: Confirm target scope & authorization manifest
    Cyber->>Target: Verify monitoring, logging, and rollback snapshots

    Note over Target,KB: Phase 2 — Reconnaissance & Loophole Discovery
    par Dual Discovery
        Hacker->>Target: Passive/active scan for exploitable loopholes
        Target-->>Hacker: Surface map & candidate findings
    and
        Cyber->>Target: Proactive config, code, and policy audit
        Target-->>Cyber: Baseline telemetry & risky configurations
    end

    Note over Target,KB: Phase 3 — Controlled Attack Execution
    Hacker->>Target: Execute safe, bounded proof-of-concept test
    Target-->>Cyber: Emit logs, alerts, and behavioral telemetry

    Note over Target,KB: Phase 4 — Real-Time Defense, Detection & Patching
    Cyber->>Cyber: Detect anomaly, triage severity & identify root cause
    Cyber->>Target: Contain impact, apply patch & update hardening rules
    Target-->>Cyber: Confirm service health after remediation

    Note over Target,KB: Phase 5 — Retesting & Verification
    Hacker->>Target: Re-run original check against patched target
    Target-->>Hacker: Blocked / access denied / validation error

    Note over Target,KB: Phase 6 — Structured After-Action Report
    Hacker->>Cyber: Submit structured report (ID, path, proof of fix, advice)
    Cyber->>Hacker: Confirm receipt & attach patch diff/rule references

    Note over Target,KB: Phase 7 — Mutual Self-Improvement
    Cyber->>KB: Store new detection signatures, patch patterns & response lessons
    Hacker->>KB: Store refined recon heuristics, chaining cues & false-positive filters
    KB-->>Cyber: Updated defensive baseline for next cycle
    KB-->>Hacker: Updated testing playbook for next cycle
```

---

## 3. Detailed Sequential Phases

Each task round executes seven structured phases in order.

---

### Phase 1: Target Scope & Authorized Sandbox Setup

Establish clear legal, technical, and safety boundaries before either AI touches the target.

- **Inputs**
  - Target definition (system, web app, mobile/desktop app, API, or cloud/network service)
  - Written authorization / scope manifest (allowed hosts, endpoints, ports, and forbidden actions)
  - Clean sandbox snapshot or container baseline
- **Actions**
  1. Spin up the target inside an isolated network with no outbound access to production or third-party systems.
  2. Attach telemetry collectors (application logs, HTTP/API gateway logs, syscall/container events) for Cybersecurity AI.
  3. Issue scoped credentials or test accounts (e.g., `user_a`, `user_b`, `admin`) to Hacker AI so logic and access-control bugs can be tested safely.
  4. Verify automated rollback/snapshot restoration is ready.
- **Outputs**
  - Signed scope manifest (`scope.json` / task ID)
  - Running isolated sandbox with active logging
  - Baseline health check confirmation
- **Example**
  - Task `TASK-042` provisions a containerized e-commerce web app (`http://sandbox-shop.local:8080`) with a REST API and PostgreSQL database. Only `/api/v1/*` and the web frontend are in scope; denial-of-service load tests are explicitly disabled.

---

### Phase 2: Reconnaissance & Loophole Discovery (Hacker AI & Cybersecurity AI)

Both agents inspect the same target in parallel—**one to find loopholes to test, the other to find and close them first.**

- **Inputs**
  - Running sandbox target and scope manifest
  - Historical findings and patterns from the Shared Knowledge Base
- **Actions**
  - **Hacker AI (Red Team):**
    1. Maps the attack surface (routes, API endpoints, open ports, app screens, authentication entry points).
    2. Checks for common loophole classes (broken access control, missing input validation, misconfigured headers/CORS, weak session handling, over-privileged roles).
    3. Ranks candidate loopholes by potential impact and confidence.
  - **Cybersecurity AI (Blue Team):**
    1. Runs proactive static/configuration audits (dependencies, container settings, IAM policies, security headers, route permissions).
    2. Reviews baseline logs to detect noisy or risky behavior.
    3. Immediately flags or auto-remediates any low-risk misconfigurations it discovers before Hacker AI can use them.
- **Outputs**
  - Hacker AI: Prioritized attack-surface map and candidate loophole list
  - Cybersecurity AI: Proactive audit findings and early hardening changes
- **Example**
  - Hacker AI notices `GET /api/v1/orders/{order_id}` returns order details using a sequential integer ID. Simultaneously, Cybersecurity AI runs a dependency audit and flags an outdated middleware configuration while enabling stricter request logging on `/api/v1/orders/*`.

---

### Phase 3: Controlled Attack Execution (Hacker AI)

Hacker AI validates whether a discovered loophole is genuinely exploitable using **safe, non-destructive, high-level proofs of concept** inside the sandbox.

- **Inputs**
  - Prioritized candidate loophole list from Phase 2
  - Scoped test accounts and sandbox endpoints
- **Actions**
  1. Select one candidate loophole (or a safe multi-step chain) within the allowed scope.
  2. Perform a minimal, reversible verification test to prove impact without corrupting data, deleting files, or degrading availability.
  3. Capture sanitized evidence (timestamp, endpoint/component, request role vs. resource owner, observed response code/behavior).
  4. Stop immediately once exploitability is proven.
- **Outputs**
  - Confirmed finding with reproducible, high-level attack path
  - Sanitized evidence log for the final report
- **Example (Educational / Defensive)**
  - *API / Web App (Broken Object-Level Authorization):* Authenticated as `user_a`, Hacker AI requests an order ID owned by `user_b` inside the sandbox. The API responds `200 OK` with `user_b`'s mock shipping city instead of `403 Forbidden`. No real user data is accessed, and no destructive action is taken.

---

### Phase 4: Real-Time Defense, Detection & Patching (Cybersecurity AI)

Cybersecurity AI detects the unauthorized behavior, contains it, identifies the underlying root cause, and fixes the system.

- **Inputs**
  - Live telemetry, logs, and alerts generated by the sandbox
  - System source code, infrastructure-as-code, or configuration files
- **Actions**
  1. **Detect:** Spot anomalous patterns (e.g., cross-account object access, repeated 403/404 probes, unexpected privilege changes) and raise an alert with severity.
  2. **Contain:** Apply temporary guardrails if needed (revoke test session, enable stricter rate limit, block the offending route pattern).
  3. **Root-Cause Analysis:** Trace the behavior back to the exact missing check, flawed parser, or misconfiguration—not just the symptom.
  4. **Patch & Harden:** Implement a clean fix (e.g., enforce ownership checks on the server, switch to strict schema validation, apply least-privilege IAM policy) and add automated unit/regression tests.
  5. **Health Check:** Confirm legitimate workflows (`user_a` accessing `user_a`'s own order) still work cleanly.
- **Outputs**
  - Incident timeline and detection alert record
  - Applied patch / hardening rule and regression test
  - Service health verification
- **Example**
  - Cybersecurity AI flags `user_a` reading `user_b`'s order record, traces it to a missing `order.owner_id == current_user.id` check in the orders controller, adds server-side ownership enforcement plus a `403 Forbidden` audit log event, and adds a regression test covering cross-account access.

---

### Phase 5: Retesting & Verification

Both agents verify that the loophole is truly closed and that no obvious workaround or bypass remains.

- **Inputs**
  - Patched target environment
  - Original attack path and confirmation criteria from Phase 3
- **Actions**
  1. Hacker AI replays the original safe verification test against the patched sandbox.
  2. Hacker AI tries minor, scoped variations (e.g., alternate HTTP method, different parameter casing, secondary endpoint sharing the same data model) to check for incomplete fixes.
  3. Cybersecurity AI verifies that each blocked attempt is properly denied **and** logged as expected.
  4. Confirm normal authorized functionality remains unaffected.
- **Outputs**
  - Verification status (`VERIFIED_FIXED`, `PARTIAL_FIX`, or `STILL_OPEN`)
  - Proof-of-fix evidence snippet
  - If `PARTIAL_FIX` or `STILL_OPEN`, loop back to Phase 4 before finalizing the report.
- **Example**
  - Replaying the `user_a` → `user_b` order request now returns `403 Forbidden` and produces a structured security event in the logs. A quick check on `GET /api/v1/invoices/{id}` confirms the same ownership check was applied consistently.

---

### Phase 6: Structured After-Action Report (Hacker AI -> Cybersecurity AI)

Hacker AI acts as a constructive teammate ("friend") and hands Cybersecurity AI a clear, standardized report covering what happened, how it worked, why it mattered, and how to prevent similar bugs in the future.

- **Inputs**
  - Discovery notes (Phase 2), proof of exploitability (Phase 3), and verification outcome (Phase 5)
- **Actions**
  1. Populate the structured report with a unique vulnerability ID, severity, affected component, concise attack path overview, proof of fix, and actionable remediation guidance.
  2. Note any blind spots where Cybersecurity AI reacted slowly or missed early signals.
  3. Deliver the report to Cybersecurity AI and archive a copy in the Shared Knowledge Base.
- **Outputs**
  - Archived Markdown and/or JSON after-action report linked to the task ID

#### JSON Report Template

```json
{
  "report_id": "RPT-2026-0042",
  "task_id": "TASK-042",
  "vulnerability_id": "VULN-API-017",
  "timestamp_utc": "2026-12-30T17:45:00Z",
  "environment": "isolated-sandbox",
  "target": {
    "type": "api",
    "name": "sandbox-shop-api",
    "component": "GET /api/v1/orders/{order_id}",
    "version": "1.2.0-sandbox"
  },
  "loophole_summary": "Authenticated users could read other users' order records due to missing server-side ownership validation.",
  "category": "Broken Object-Level Authorization (BOLA/IDOR)",
  "severity": "HIGH",
  "attack_path_overview": [
    "Authenticated as test account user_a in the isolated sandbox.",
    "Requested an order identifier belonging to test account user_b.",
    "Observed HTTP 200 OK containing user_b's mock order metadata before the fix."
  ],
  "detection_feedback": {
    "detected_by_defender": true,
    "time_to_detect_seconds": 18,
    "time_to_patch_seconds": 95,
    "missed_signals": [
      "Sequential ID enumeration pattern across 3 requests did not trigger an early warning."
    ]
  },
  "proof_of_fix": {
    "retest_status": "VERIFIED_FIXED",
    "post_patch_result": "HTTP 403 Forbidden returned for cross-account order access; legitimate owner access still returns HTTP 200 OK.",
    "variants_checked": [
      "Alternate HTTP methods",
      "Related endpoint GET /api/v1/invoices/{id}"
    ]
  },
  "remediation_recommendations": [
    "Enforce centralized ownership/RBAC checks at the service layer across all object-level routes.",
    "Add automated cross-account access tests to CI for every new endpoint.",
    "Alert on repeated cross-account 403 responses from the same session token."
  ]
}
```

#### Markdown Report Summary Template

```markdown
## After-Action Report: VULN-API-017 (HIGH)

- **Task ID:** TASK-042 | **Report ID:** RPT-2026-0042
- **Target Component:** `sandbox-shop-api` — `GET /api/v1/orders/{order_id}`
- **Loophole Summary:** Missing server-side ownership validation allowed cross-account reads.
- **Attack Path Overview:** `user_a` requested `user_b`'s sandbox order ID and received `200 OK` before patching.
- **Proof of Fix:** `VERIFIED_FIXED` — Retest returned `403 Forbidden` and logged a security alert; owner access remained `200 OK`.
- **Remediation Recommendations:**
  1. Centralize authorization middleware across all object-level endpoints.
  2. Add cross-account regression tests to CI.
  3. Add alert thresholds for repeated `403` access-denied events.
```

---

### Phase 7: Mutual Self-Improvement After Every Task

This is what transforms a one-off scan into a **continuously improving Dual-AI system**. Both agents update their memory and playbooks after every completed task.

- **Inputs**
  - Final after-action report (Phase 6)
  - Detection alerts, patch diffs, and retest outcomes
  - Cycle timing and accuracy metrics
- **Actions**
  - **How Cybersecurity AI (Defender) Improves:**
    1. **Stronger detection rules:** Converts missed signals from the report (e.g., repeated sequential ID lookups) into new alerting rules.
    2. **Reusable patched patterns:** Saves the root-cause fix template so similar endpoints across web apps, mobile apps, and APIs are checked automatically during future Phase 2 audits.
    3. **Faster incident response:** Updates triage playbooks so recurring vulnerability classes are contained and patched with lower MTTR.
    4. **Regression protection:** Promotes verified fixes into a permanent test suite to prevent reintroduction.
  - **How Hacker AI (Attacker) Improves:**
    1. **Smarter reconnaissance:** Prioritizes high-value endpoints and configuration patterns that historically yielded real issues.
    2. **Better chaining & coverage:** Learns how small weaknesses (e.g., predictable IDs + verbose error messages) combine across layers, and expands coverage to under-tested components.
    3. **Fewer false positives:** Records which candidate findings turned out to be non-exploitable or protected by compensating controls, sharpening future triage.
    4. **Higher-quality reporting:** Refines report clarity based on which recommendations Cybersecurity AI implemented cleanly vs. needed follow-up.
- **Outputs**
  - Updated Shared Knowledge Base records (versioned entries)
  - Updated Blue Team detection rules and hardening checklist
  - Updated Red Team recon heuristics and false-positive filters
  - Recorded cycle metrics for trend tracking

---

## 4. Side-by-Side Comparison: Hacker AI vs. Cybersecurity AI

| Phase | Hacker AI (Red Team / Attacker) | Cybersecurity AI (Blue Team / Defender) |
| :--- | :--- | :--- |
| **1. Scope & Sandbox** | Confirms authorized scope, endpoints, and test accounts. | Verifies logging, telemetry, alerts, and rollback snapshots. |
| **2. Discovery** | Scans for loopholes to exploit; ranks attack candidates. | Audits proactively to find and close loopholes before exploitation. |
| **3. Execution** | Runs safe, bounded proof-of-concept tests in the sandbox. | Monitors live telemetry for anomalous or unauthorized behavior. |
| **4. Defense & Patch** | Holds back destructive actions; documents observed impact. | Detects, contains, finds root cause, patches, and hardens target. |
| **5. Retesting** | Replays original check and scoped variants to verify closure. | Confirms unauthorized requests are blocked and logged cleanly. |
| **6. Reporting** | Writes & delivers the structured after-action report. | Reviews report, links patch diffs, and tracks follow-up items. |
| **7. Self-Improvement** | Sharpens recon, improves chaining/coverage, cuts false positives. | Adds detection rules, saves patch patterns, speeds up response. |

---

## 5. Cycle Metrics & KPIs

Track these metrics across task rounds to measure whether **both** agents are genuinely improving over time:

| Metric / KPI | What It Measures | Target Trend |
| :--- | :--- | :--- |
| **MTTD (Mean Time to Detect)** | Average time from Hacker AI's first probe/test to Cybersecurity AI's alert. | **Decreasing** ↓ |
| **MTTR (Mean Time to Remediate)** | Average time from detection to a verified, healthy patch in the sandbox. | **Decreasing** ↓ |
| **Patch Success Rate** | Percentage of findings marked `VERIFIED_FIXED` on the very first retest. | **Increasing** ↑ |
| **Repeat-Vulnerability Rate** | Percentage of new tasks that rediscover a previously patched loophole class. | **Decreasing toward 0%** ↓ |
| **Attack-Surface Coverage Score** | Share of scoped components (systems, web apps, apps, APIs, cloud) tested per cycle. | **Increasing** ↑ |
| **False-Positive Rate (Hacker AI)** | Share of candidate findings that prove non-exploitable after verification. | **Decreasing** ↓ |
| **Proactive Catch Rate (Blue Team)** | Share of loopholes caught and closed by Cybersecurity AI in Phase 2 before Phase 3. | **Increasing** ↑ |

---

## Next Steps

- Return to **[README.md](./README.md)** for the high-level project vision and repository map.
- Continue to **[HOW_TO_RUN.md](./HOW_TO_RUN.md)** for prerequisites, sandbox setup, and the planned execution workflow.
