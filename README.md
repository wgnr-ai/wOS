<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wos-logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/wos-logo-light.png">
    <img alt="wOS v0.12 — Agent behavior, designed." width="300">
  </picture>
</p>

<h3 align="center">The open behavioral design standard for AI agents.</h3>

<p align="center"><strong>wOS</strong> stands for <strong>wgnr.ai Operating Standard</strong>.</p>

<p align="center">
  <a href="SPECIFICATION.md">Read the Spec</a> · <a href="AGENTS.md">Agent Instructions</a> · <a href="templates/">Templates</a> · <a href="docs/bound-vs-unbound-text.md">Design Rationale</a> · <a href="CONTRIBUTING.md">Contribute</a> · <a href="https://wos.wgnr.ai">Website</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="License">
  <img src="https://img.shields.io/badge/spec-v0.12-orange" alt="Spec Version">
  <img src="https://img.shields.io/badge/status-Draft-yellow" alt="Status">
</p>

---

## Quick start (60 seconds)

There is nothing to install: wOS is a specification, not a package. Pick a level (Core, Extended, or Strict), then paste this to your agent:

> Adopt the wOS protocol at **Core** conformance. Load `AGENTS.md` at the root of github.com/wgnr-ai/wOS and apply its directives to your own responses from now on. Declare your conformance level before proceeding.

The declaration in the agent's next reply is your confirmation it took. Levels, skill install, and validation checks: [How to adopt it](#how-to-adopt-it) below.

## What it is

wOS governs seven doctrine domains an agent must master to be trustworthy: **communication**, **verification**, **escalation**, **identity**, **delegation**, **memory**, and **lifecycle**. The standard is a specification, not a framework. wOS does not replace your agent runtime, your model, or your orchestration layer. It sits on top of them, defining the behavioral contract an agent must satisfy to interoperate safely with humans, peers, and downstream systems. Read the spec, adopt the directives, ship an agent that behaves.

## Why it exists

AI agents are technically capable and behaviorally incoherent. They hedge when they should escalate, ghost-complete tasks they have not started, and invent citations because they cannot tell you what they do not know. These are not edge cases — they are the default state of the field.

Other standards cover adjacent layers: **ACS** specifies what an agent is not allowed to do. **AGENTS.md** specifies what an agent should know. **Agent OS** specifies how an agent should write code. None specify how an agent should behave. wOS fills the gap.

The doctrine is production-tested — it was authored inside [wgnr.ai](https://wgnr.ai), a brand marketing agency accelerated by a proprietary AI methodology, that has run these agents in client work since the launch of GPT-3.5.

## How to adopt it

1. **Pick** your conformance level — Core, Extended, or Strict (see table below)
2. **Direct your agent** using the copy-paste prompt in [AGENTS.md](AGENTS.md) — or install [`templates/wos-enforcement.SKILL.md`](templates/wos-enforcement.SKILL.md) as an auto-loading skill
3. **Validate** against the pre-delivery checks (SPECIFICATION.md §5)
4. **Declare** your conformance level — the agent's declaration is your confirmation it took

The lowest-friction entry point is the **verification domain**: a single directive that forces the agent to surface what it does not know before it claims completion.

### Tell your agent

The paste block is [at the top](#quick-start-60-seconds); it works with any agent that can read a URL or file. Use **Extended** for orchestrators and multi-agent systems, **Strict** for long-running agents with persistent state. One word does the work: *"read this"* gets you a summary of wOS; *"adopt this at Core conformance"* gets you conformance.

## What's new in v0.12 (ratified 2026-12-08)

**Added — V9: Bound evidence channels.** Evidence offered to satisfy any verification must be bound byproduct text (tool output, logs, hashes, read-backs) on a surface the reporting action does not control, parseable by an independent checker. Narration is never evidence, and never the sole durable carrier of a record.

**Changed — reporting goes quiet by default.** The four-part failure format moves to the durable record; chat reports the outcome, or three lines when blocked. The five-line decision package and undo paths live in the agent-maintained §5.5 record, with chat reduced to three lines where a durable record exists. Durable evidence records (ticket evidence, postmortems, changelogs) are exempt from silence: they are the record, not narration.

## What's new in v0.11 (ratified 2026-11-22)

**Tightened — V6: Capability-claim read-back.**
A claim that a mechanism exists (reminder, watch, automation, cron, scheduled task, script) now requires a same-turn tool call proving it — a scheduler entry, a file on disk, or an equivalent read-back. A mechanism described but not built is a forward commitment under E2, never present fact under V6, and an unrequested mechanism is never built just to make a claim true.

Why: three production instances of agents reporting capabilities they had not built — most recently (2026-11-21) an agent telling its Principal "I remind you ahead of each date" before any reminder mechanism existed. V6's body already covered this; the trigger line now names it explicitly, so capability claims pattern-match as verifiable system-state claims, not as intent.

Check P (zero-claims audit) gains the matching pass condition: a capability claim passes only with a same-turn mechanism read-back.

Full changelog: [SPECIFICATION.md](SPECIFICATION.md)

## Conformance levels

| Level | Domains | Who should adopt |
|---|---|---|
| **Core** | Communication + Verification + Lifecycle | Any agent that interacts with humans |
| **Extended** | Core + Escalation + Delegation | Multi-agent systems, production orchestrators |
| **Strict** | Extended + Identity + Memory | Long-running agents with persistent state |

One-line directive digests for every level: [AGENTS.md](AGENTS.md).

## Competitive landscape

wOS does not compete with adjacent standards. It occupies the quadrant they leave open.

| Standard | What it governs | Relationship |
|---|---|---|
| [wRS](https://wrs.wgnr.ai) (wgnr.ai) | How agents change | Sibling — behavior vs. change |
| [ACS](https://github.com/microsoft/agent-governance-toolkit) (Microsoft) | Security policy | Complementary — security vs. behavior |
| [AGENTS.md](https://agents.md/) (AAIF) | Context and instructions | Complementary — knowledge vs. behavior |
| [Agent OS](https://buildermethods.com/agent-os) (Builder Methods) | Coding standards | Complementary — code quality vs. behavior |
| [OASB-2](https://oasb.ai/oasb-2) / SOUL.md (OpenA2A) | Security behavioral controls | Complementary — security controls vs. operational behavior |
| [Ringer](https://github.com/NateBJones-Projects/ringer) (Nate B. Jones) | Parallel agent orchestration | Complementary — orchestration vs. behavioral doctrine |

## License

Apache-2.0. See [LICENSE](LICENSE).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

*Built by [wgnr.ai](https://wgnr.ai) — wOS v0.12. Agent behavior, designed.*
