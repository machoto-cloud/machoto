# Machoto — Autonomous AI Agent for Penetration Testing

> **Authorized security testing only.** Machoto is built for penetration testers, red teamers and security researchers operating within an explicit, in-scope authorization.

**Machoto** is an autonomous AI agent for authorized penetration tests. Give it a target scope and a goal; it runs recon, finds an initial foothold, stands up command-and-control (C2) and escalates inside the environment, then hands you replayable evidence for the report.

**Site & live demo:** https://machoto.cloud · [Watch the 88-second lab run](https://machoto.cloud/#tour)

## What it does

- **Autonomous recon and exploitation** against an in-scope target you define.
- **Embedded post-exploitation and C2**: C2 server, webshell manager, cross-platform beacons, automated redirectors.
- **Active Directory killchains**: demonstrated end-to-end on the GOAD Active Directory lab (Kerberoasting, AS-REP roasting, ACL abuse, DCSync and cross-domain trust to full forest compromise) with no hands on keyboard.
- **Runs on your own machine or runner** (Docker container): target scope, loot and credentials stay on your infrastructure, and credentials are isolated from the LLM runtime.
- **Replayable evidence**: every HTTP exchange is captured and replayable, so findings are verifiable and the report writes itself.
- **Multi-model LLM pool** with automatic failover — bring your own model endpoints.

## Architecture at a glance

| Layer | Where it runs | Role |
|---|---|---|
| Cloud console | Browser UI | Define scope and goal, review findings and reports |
| Runner | Your machine or server (container) | Executes test traffic close to the target scope |
| Agent + model pool | Isolated runtime | Plans and drives tools without holding raw credentials |
| Evidence store | Local | Captures requests and responses for replayable proof |

## Demo
[![Watch the Machoto demo — Autonomous AI Agent solving GOAD (1:28)](https://i.vimeocdn.com/video/2242124345-14ae792aea95c9e942b403c306943c5baf9029fef39d957ccb2e86a71a9da820-d?mw=1280)](https://vimeo.com/1258159548)

**▶ Watch the 1:28 lab run on Vimeo:** https://vimeo.com/1258159548 · **Watch on our site:** https://machoto.cloud/#tour

In our demo against GOAD (Game of Active Directory), Machoto takes a network scope to full `SEVENKINGDOMS\Administrator` forest compromise without keyboard input. It is recorded entirely against a deliberately vulnerable training lab.

Watch it here: https://machoto.cloud/#tour (silent, 1 minute 28 seconds).

## Pricing and access

- **One payment: $229 USD** — lifetime license, no subscription, no per-seat pricing.
- **Payment method:** Bitcoin (BTC on-chain).
- Website: https://machoto.cloud
- Create an account: https://machoto.cloud/register

---
*Machoto is intended for authorized penetration testing, defensive security research and training labs. Authorization from the owner of target systems is always the responsibility of the operator.*
