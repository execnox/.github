# Execnox

**Your agents never sleep.**  
Isolated Firecracker microVM infrastructure for autonomous AI coding agents.

[Website (EN)](https://execnox.ai) · [Сайт (RU)](https://execnox.ai/ru) · [Live Benchmarks](https://execnox.ai/benchmarks) · [Closed Beta](https://execnox.ai/#waitlist)

---

### What we build

- **Execnox Compute** — Hardware-virtualized Firecracker microVMs on Linux KVM with ~3s boot, 48-hour durable sessions, host-enforced `nftables` default-deny egress, multi-slot isolation, and per-tenant API keys.
- **Execnox Workflows** — Autonomous issue-to-PR pipelines (Linear, Jira, GitHub, GitLab) using your own API keys (BYOK), spend caps, ephemeral credential cleanup, and human-in-the-loop review (auto-merge always off).
- **Execnox Lab** — Controlled A/B benchmarking for coding models, agent CLIs, Skills, and `AGENTS.md` instructions with hidden deterministic checks and reproducible SHA-256 bundles.

### Public Repositories

| Repository | Description |
|---|---|
| [`execnox/lab-benchmarks`](https://github.com/execnox/lab-benchmarks) | Reproducible AI coding agent benchmarks & `AGENTS.md` A/B datasets executed in isolated Firecracker microVMs (MIT). |
| [`execnox/execnox-sdk`](https://github.com/execnox/execnox-sdk) | Official Go and zero-dependency Python 3 SDKs for the Execnox Compute REST API (MIT). |

### Closed Beta (Free BYOK Pilot)

We’re onboarding early engineering teams into a free BYOK pilot — bring your own OpenAI-compatible API keys and run isolated Firecracker workflows on your repositories.

- Request access: https://execnox.ai/#waitlist
- Contact directly: `hello@execnox.ai`
