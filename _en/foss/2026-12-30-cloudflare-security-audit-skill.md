---
layout: post
title: >-
  security-audit: Cloudflare's Skill That Turns Your Coding Agent into a
  Security Auditor
category: foss
author: GNUTUX
excerpt: >-
  Cloudflare has released an open-source skill called security-audit that turns
  a coding agent into a security auditor. It audits a whole codebase, reviews
  each change in CI against the result of that audit, and can go deeper with a
  six-phase workflow of isolated agents that reproduce findings in a sandbox.
image: cloudflare-security-audit-gnutux-en.jpg
tags:
  - Cloudflare
  - Security
  - Security Audit
  - Coding Agent
  - MCP
  - Open Source
  - MIT
also_in:
  - ai
date: 2026-12-30T10:02:00.000Z
lang: en
slug: cloudflare-security-audit-skill
---

## One Skill... and Your Agent Becomes a Security Auditor

In a world where AI-assisted code production is accelerating, the question becomes: **who audits this code?** **Cloudflare** answers with an open-source project called **security-audit**: a coding-agent skill that turns your agent into a **security auditor** .

The project is not just an experiment. It is **the skill that seeded Cloudflare's vulnerability discovery harness**, as the company's blog post "Build your own vulnerability harness" describes it. The harness later grew into a multi-stage, fleet-wide system, and this skill is the single-repo starting point it evolved from .

## What Does the Skill Do?

The skill audits a **whole codebase**, reviews **each change in CI** against the result of that audit, and can go deeper with a **six-phase workflow** of isolated agents that reproduce findings in a sandbox .

### Three Workflow Modes

| Mode | Use | Output |
|---|---|---|
| **Full audit (Unit Review)** | The default audit of a codebase or part of one | `FINAL-REPORT.md`, `findings.json`, SARIF, `baseline.json` |
| **Diff review** | One change, in CI or in a session | Merge request comment, SARIF reports, pipeline status |
| **Six-phase audit** | A deeper audit of a scope: sandboxed reproduction, coverage ledger, independent verification | `REPORT.md`, `FINDINGS-DETAIL.md`, `findings.json`, `coverage-ledger.json` |

## How the Modes Work Together

1. **Unit review** reads the code that exists and writes a **baseline**: the content id of each reviewed file and the findings.
2. **Diff review** reads each change. With the baseline, it does not report again a defect that the audit already listed in the files of the change, and it never blocks a merge on one.
3. **The next unit review** reads only the units whose files changed. A finding that is still present keeps its id .

## Which Workflow Finds What?

| Workflow | Finds | Cost (measured) |
|---|---|---|
| Diff review | defects that one change brings | 1 agent |
| Unit review | defects inside a few files | one agent per unit (about 12 files each) |
| + second unit pass | what one pass missed (one third of the units, ranked by `advise.cjs`) | one agent per unit again |
| + second check | false positives, a severity that is off, and primitives | 1 agent per 10 findings |
| + cross-unit pass | answers to the questions of the units; defects that need another repository or a dependency | 7-9 agents |
| + lifecycle pass | ended, expired, or rebound states that are still accepted | about 20 agents |
| + dependency check | known defects of locked dependency versions that this code reaches | 1 network step, a few agents |
| + entry-point pass | a route that lacks the check of its peers | about 1 + 10-25 agents |
| + variant search | other places with the root cause of each confirmed finding | one agent per finding, up to 10 |
| Six-phase audit | broad coverage by attack class, reproduction when the code can run | 120-150 agents, 6-9 h |

## Cost: Realistic Numbers

Measured full audits (all steps that `advise.cjs` lists, one model at effort `medium`, 3-6 agents at a time) :

- **A service of 47 units**: about **$17** and **1-1.7 hours**
- **A service of 65 units**: about **$20** and **2 hours**
- **A service of 56 units**: about **$31** and **2.6 hours**
- **A framework of 183 units**: **225 agents**, about **$51** and **2.5 hours**

## Important Warning: Findings Are Not Proof

The project is clear in its warnings: **findings are strong leads from reading the code, not proof**. The default audit **runs no code**. You must confirm findings before you act on them .

And in the team's measurements: **most high findings were real**, but **about half of the medium and low ones were noise or overstated** .

## Run It Twice: Better Coverage

The project recommends running the audit **more than once** for important code. In their tests, **one run found about half** of the vulnerabilities that repeated runs found together .

So, for high-stakes code:
- run the audit twice, or
- add the **second unit pass** (costs about a third of a full pass)

## Design Principles

The project defines five core principles :

1. **Only confirm established boundary failures**: keep a source-grounded blocked lead as `needs_validation` with its exact unresolved fact.
2. **Adversarial validation**: the agent that checks a finding is **never** the agent that found it.
3. **Severity requires impact**: likelihood × impact, not deviation from a checklist.
4. **Defense-in-depth gaps are not vulnerabilities**: if Layer A prevents the attack, the absence of Layer B is a hardening note.
5. **Multiple runs improve coverage**: a single run found roughly half of the vulnerabilities.

## Running in a Container: A Necessary Security Step

The project strongly recommends running the agent in a **disposable container or VM**, because the skill reads code you may not trust, with an agent that can run commands as you .

Recommendations:
- Mount the repository **read-only**
- Give the agent **one writable output directory**
- Allow network access **only to your model provider**
- **Do not mount your home directory**

## Install: For Multiple Harnesses

The skill works with several coding-agent harnesses :

| Harness | Skills directory |
|---|---|
| OpenCode | `~/.config/opencode/skills/` |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| Antigravity (`agy`) | `~/.gemini/config/skills/` |
| GitHub Copilot | `~/.copilot/skills/` |
| Pi / oh-my-pi (`omp`) | `~/.omp/agent/skills/` |

```bash
git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill
SKILLS=~/.config/opencode/skills   # your harness's directory
mkdir -p "$SKILLS"
rm -rf "${SKILLS:?}/security-audit" && cp -rL ~/src/security-audit-skill/skills/security-audit "$SKILLS/security-audit"
```

**Requirements**: a coding agent with sub-agents, Node.js 18 or later, and git .

## Usage: Simple Commands

Start your coding agent **outside** the codebase you want to audit, give it the path, then ask :

```
security audit this codebase
find security vulnerabilities in ./src
do a security review, output to ~/audits/my-project
```

To review one change:
```
security review of this branch against main
```

To get a first version of the threat model file:
```
write a threat model file for this repository
```

## Reading the Report: Four Sections

A full audit ends with `FINAL-REPORT.md` in the output directory. It has four sections :

1. **Findings**: ranked by the severity of the second check. Each has the attacker, the path through the code, the missing control, the impact, a fix, and the verdict of the second check: `confirmed` or `unclear`.
2. **Primitives**: real weaknesses that need another defect to do harm.
3. **Facts for the owners**: questions that only code or settings outside the repository can answer.
4. **Refuted and not security**: with the reason, so that you can check the checker.

## Project Files: A Wealth of Guidance

The project contains **dozens of files** covering every aspect of auditing :

- **`SKILL.md`**: operating modes, core principles, six-phase setup
- **`ATTACK-CLASSES.md`**: core, absent-control, wildcard attack prompts
- **`MEMORY-SAFETY-AND-BINARY.md`**: memory-safety, binary, and kernel hunting classes
- **`AI-AND-LLM.md`**: prompt-injection, agent/tool, output-handling classes
- **`WEB-PROTOCOL-AND-AUTH.md`**: HTTP request-framing, cache, authentication protocols
- **`CLIENT-SIDE.md`**: DOM-injection, messaging-trust, UI-redress, prototype-pollution
- **`SUPPLY-CHAIN-AND-RELEASE.md`**: dependency, CI, release, signing, update
- **`CLOUD-AND-DEPLOYMENT.md`**: IAM, infrastructure-as-code, containers, serverless
- **`PROTOCOLS-RPC-AND-MESSAGING.md`**: RPC, serialization, queues, brokers, webhooks
- **`RESOURCE-EXHAUSTION-AND-AVAILABILITY.md`**: shared resources, quotas, workers
- **`DATA-ISOLATION-AND-LIFECYCLE.md`**: tenant isolation, cache, export, backup
- **`DESKTOP-MOBILE-AND-LOCAL-IPC.md`**: native apps, deep links, WebView, local IPC

## License

**MIT**. The project is fully open source .

## Conclusion

**security-audit** from Cloudflare is not just another tool. It is a **complete system** for AI-assisted security auditing, built on strict principles: adversarial validation, impact-based severity, and multiple runs for better coverage.

But the most important thing is **honesty**. The project does not sell an illusion: findings are **strong leads, not proof**. The audit **runs no code**. **Half of the medium and low findings may be noise**. These are not flaws — they are **realism** rarely found in security tools.

If you use a coding agent (Claude Code, OpenCode, Codex, GitHub Copilot), adding this skill gives you a **security auditor** working alongside you. And the cost? **$17-51** for a full audit — far cheaper than a single vulnerability.

## Quick Links

[GitHub Repository: cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)

[Cloudflare Blog: Build your own vulnerability harness](https://blog.cloudflare.com/build-your-own-vulnerability-harness)

[Running in a container guide](https://github.com/cloudflare/security-audit-skill/blob/main/containers/README.md)

[Contributing](https://github.com/cloudflare/security-audit-skill/blob/main/CONTRIBUTING.md)

[Report a vulnerability in the skill](https://github.com/cloudflare/security-audit-skill/blob/main/SECURITY.md)

Published in Free and Open Source Software
