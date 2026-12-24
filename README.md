<p align="center">
  <a href="https://supradim.com/">
    <img src="assets/supradim-logo.jpg" alt="supradim 超弦维度 — Anti-Artex AI Agent Honeypot" width="160" />
  </a>
</p>

<h1 align="center">Anti-Artex</h1>

<p align="center">
  <strong>Agent-aware honeypot & active deception layer to neutralize autonomous AI attack tools and protect production assets.</strong><br/>
  面向自动化 AI 攻击智能体（如 Artex 类工具）的智能蜜罐与主动反制防御系统
</p>

<p align="center">
  <a href="https://supradim.com/"><img alt="Website" src="https://img.shields.io/badge/Website-supradim.com-b8ff4e?style=flat-square&labelColor=0f130f" /></a>
  <img alt="Status" src="https://img.shields.io/badge/Status-Design%20%2F%20Early%20Access-b8ff4e?style=flat-square&labelColor=0f130f" />
  <img alt="Focus" src="https://img.shields.io/badge/Focus-AI%20Agent%20Defense-0f130f?style=flat-square" />
  <img alt="Brand" src="https://img.shields.io/badge/By-supradim%20%E8%B6%85%E5%BC%A6%E7%BB%B4%E5%BA%A6-1f2937?style=flat-square" />
</p>

---

## Why Anti-Artex?

Autonomous offensive agents (such as Artex-style AI penetration testing and exploitation frameworks) compress reconnaissance, hypothesis generation, and exploit chaining from days into minutes. Traditional static honeypots and rate-limiters are ineffective against LLM-driven attackers because agents can quickly fingerprint canned responses and adapt their tactics.

**Anti-Artex** flips the asymmetry against automated AI attackers by deploying **high-fidelity, agent-aware deception surfaces** in front of and alongside enterprise production infrastructure — draining attacker time and token budgets, trapping agents inside safe synthetic sandboxes, and capturing high-signal TTP telemetry before real assets are touched.

---

## How It Works

```mermaid
flowchart LR
    A["Autonomous AI Attacker\n(e.g. Artex-style Agent)"] --> B["Deception Edge & Router"]
    B -->|"AI-Agent Traffic"| C["Dynamic Honey-Surface\n(Synthetic APIs / Apps / Secrets)"]
    B -->|"Verified Traffic"| D["Production Infrastructure"]
    C --> E["Agent Countermeasure Engine\n(Tarpit / Loop / Canary / Prompt Defense)"]
    C --> F["Telemetry & IOC Collector"]
    F --> G["SOC / Alerting / Blocklist Feedback"]
```

### Core Capabilities (Planned)

1. **Agent Fingerprinting & Traffic Classification**
   - Distinguish autonomous LLM-driven scanners from normal users and legacy scripts using request cadence, tool-use patterns, path exploration entropy, and adaptive retry behavior.
2. **High-Fidelity Dynamic Decoys**
   - Synthesize realistic API schemas, shadow admin routes, mock OpenAPI specs, and believable error states that keep offensive agents engaged without exposing real production code or data.
3. **Cognitive & Cost-Asymmetry Countermeasures**
   - **Tarpitting & Labyrinth Routing**: Safely lead agents down deep, consistent, non-destructive dead ends to exhaust compute, tool-call limits, and API token budgets.
   - **Canary Tokens & Honey-Credentials**: Seed watermarked mock keys, endpoints, and identifiers to detect lateral replay or downstream data leakage immediately.
   - **Defensive Response Hardening**: Neutralize agent reasoning loops through controlled ambiguity and strict isolation — strictly defensive, non-retaliatory, and confined within the honeypot boundary.
4. **Actionable Threat Intelligence**
   - Record full interaction timelines (prompts inferred from payloads, exploit chains, tool signatures, IP/ASN) and export structured IOCs to existing SIEM / WAF / SOC workflows.
5. **Production-Safe Isolation**
   - Zero access to internal networks, real secrets, or persistent state from decoy containers.

---

## Target Use Cases

- **Enterprise Perimeter & API Gateways**: Shield public web apps, staging environments, and exposed APIs from automated AI recon.
- **Early-Warning Tripwires**: Place synthetic routes and honey-tokens inside internal Kubernetes clusters or CI/CD runners to catch compromised workloads early.
- **Red-Team / Blue-Team Evaluation**: Benchmark how quickly autonomous AI agents fall for deception layers and measure mean time to detection (MTTD).

---

## Roadmap

- [ ] **Phase 1 — Concept & Spec**: Threat model for autonomous offensive agents and deception taxonomy.
- [ ] **Phase 2 — Core Decoy Engine**: Lightweight FastAPI/ASGI honey-API generator with canary token injection and structured JSONL telemetry.
- [ ] **Phase 3 — Agent Classifier & Labyrinth**: Behavioral detection rules + stateful dynamic route traps.
- [ ] **Phase 4 — Console & Integrations**: Minimal web dashboard, webhook/SIEM alerts, and Docker/K8s deployment templates.

---

## Scope & Defensive Ethics

Anti-Artex is strictly a **defensive deception and early-warning system** designed to operate inside environments you own or are authorized to protect. It does **not** perform unauthorized hack-back or offensive operations against external attacker infrastructure.

---

<p align="center">
  © 2026 <a href="https://supradim.com/">supradim (超弦维度)</a> · Also explore <a href="https://github.com/Supradim/supradim-security">supradim Security</a>
</p>
