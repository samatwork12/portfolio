# AI Agent Governance via Spec Distribution

## The Problem

Engineering teams in our org adopted Cursor — and other agentic coding tools — fast. Faster than the platform team adapted. Within a couple of months, AI-generated pull requests were a meaningful share of the merge volume.

The problem wasn't quality in the small sense. The agents wrote fine code. The problem was *standards drift*. Generated code doesn't know about our IaC patterns, our compliance posture, our internal Helm conventions, or the fact that secrets must be sourced from Vault via External Secrets Operator and not baked into ConfigMaps. Static linting catches some of this. Most of our actual policies, though, live in human-readable runbooks — readable by people, invisible to a code-generating LLM.

We needed a way to put the rules where the agent reads them: at codegen time, in the agent's context, the moment before code gets written.

## The Design

I built a spec distribution system on top of three components: GitHub Spec Kit for authoring specs, AWS Bedrock AgentCore Gateway to host the registry, and MCP as the protocol the developer-side agents use to fetch them. Developers install the relevant specs locally; their Cursor (or Claude Code, or any MCP-aware agent) pulls them at codegen time.

```mermaid
flowchart TB
    subgraph Authoring
        Platform[Platform team writes specs<br/>using GitHub Spec Kit]
        Repo[Spec repo<br/>versioned in Git]
    end

    subgraph Distribution
        AgentCore[AWS Bedrock AgentCore Gateway<br/>spec registry, auth, audit]
        MCP[MCP endpoint]
    end

    subgraph Developer Side
        Cursor[Cursor / Claude Code]
        Local[Locally installed<br/>spec set]
        Codegen[Code generation<br/>with spec context]
    end

    Platform --> Repo
    Repo -->|publish| AgentCore
    AgentCore --> MCP
    MCP -->|fetch on install| Local
    Local --> Cursor
    Cursor --> Codegen
```

A spec might be something like *"All Kubernetes Deployments must source secrets from External Secrets Operator referencing the team's Vault path; never use raw `secretKeyRef` to inline secrets."* That's a sentence a runbook contains. In the spec system, it's a structured artifact the agent can pull, parse, and apply when it's about to generate a Deployment manifest.

## Three design decisions worth explaining

**Why a registry pattern instead of in-repo specs?** The first instinct is to put a `STANDARDS.md` in every repo. We tried it. It works for the first ten repos and breaks at fifty: specs evolve, and you end up with stale copies scattered everywhere. A central registry keeps the canonical version in one place and lets teams subscribe to the spec sets relevant to their domain (security, IaC, observability, language-specific). Updates propagate as soon as developers run a refresh.

**Why AgentCore Gateway specifically?** Two reasons. First, it gives us a managed endpoint for agent-facing traffic — auth, request logging, and audit trails come for free, which matters when you want to know which specs informed which code. Second, it's the surface AWS is investing in for this exact use case; building on top of it means future capabilities (semantic spec selection, agent identity attestation) come without rebuilding the registry.

**Why MCP between gateway and agent?** Because the agents already speak it. Cursor, Claude Code, and increasingly other tools support MCP as a first-class protocol. Picking MCP meant we didn't write a per-IDE plugin; one server speaks the protocol, every conformant client can pull specs. The same MCP servers we built for AI-driven DevOps (case study #1) made the choice obvious — we already had the protocol expertise on the team.

## Tradeoffs and what I watch

- **Spec freshness vs. cache.** Developer-side agents cache specs to avoid round-tripping the gateway on every codegen call. Too aggressive and stale specs slip through; too eager and you flood the gateway. We landed on a few-minutes TTL with explicit refresh on session start.
- **Specs need to be testable, or they bit-rot.** A spec that says "always do X" isn't useful unless something checks the generated code actually does X. Each spec ships with an example and a CI rule that fails generated code violating it. Without that, specs become aspirational.
- **Agent compliance is best-effort.** This is the most important caveat. The agent reading the spec is *guidance*, not enforcement. CI gates, branch protection, and PR review remain the actual safety net. The point of the spec system is to shift compliance left so that the human reviewer isn't the first line of defense — most of what they would have flagged was never written.
- **Versioning.** Specs are versioned, and a developer can pin to a known-good version. We don't auto-upgrade across major versions because that would change agent behavior unexpectedly.

## What I'd do differently

- **Define spec deprecation policy from day 1.** We didn't, and now we have a small backlog of older specs that should be retired but aren't, because we never agreed on the lifecycle.
- **Build the test harness alongside the first spec.** Treating specs as testable artifacts from the start would have saved a backfill cycle later.
- **Don't underestimate the discovery problem.** We assumed developers would search for specs. Most don't. The system is much more useful with a sensible default spec set installed automatically per language / framework / team.

## Outcomes

- Compliance shifted left to the moment of code generation, not PR review
- New policies propagate to all subscribed agents in minutes
- Audit trail of which specs informed which generations, useful for both incident review and demonstrating compliance posture to auditors

## What I'd want to ask if I were reading this

- *Couldn't you do this with a pre-commit hook?* You could enforce *some* of it. Pre-commit catches violations after generation; spec distribution prevents them. Both layers matter — they're complementary, not substitutes.
- *What about non-MCP agents?* The same registry exposes a REST endpoint for tools that don't speak MCP. Most of the value is on the MCP path because that's where the real-time codegen integration lives, but the registry isn't MCP-only.
- *How do you measure whether it works?* Two signals. First, CI gate failure rate on AI-generated PRs over time — it dropped meaningfully. Second, a small audit comparing generated code against the spec set, sampled weekly. The trendline is the metric, not any single point.
