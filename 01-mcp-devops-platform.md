# A Multi-Cluster MCP Platform for AI-Driven DevOps

## The Problem

Our DevOps team was spending most of its day pivoting between tools. Investigating an incident usually meant five tabs open: Grafana for metrics, Loki for logs, ArgoCD for sync state, a terminal with `kubectl`, and the IaC dashboard. The same engineer would run roughly the same investigation pattern every time, just typing into different UIs.

When AI assistants started showing up in IDEs — Cursor, Claude Desktop — engineers got pretty good at asking them to write Kubernetes commands and Prometheus queries. But the assistants couldn't actually *run* anything. They were a smarter version of Stack Overflow.

The opportunity I saw: if we could give AI clients a safe, governed, multi-cluster surface to query infrastructure directly, the tool-pivot tax disappears. Engineers describe the problem in their IDE; the assistant investigates it for real. The Model Context Protocol (MCP) had just stabilized as a standard for this exact thing, so the question became how to build it for an org that runs eight Kubernetes clusters across two environments.

## The Design

The platform is a gateway in front of four domain-specific MCP servers, plus per-cluster K8s agents that the gateway discovers automatically.

```mermaid
graph TB
    subgraph Clients
        Cursor[Cursor IDE]
        ClaudeD[Claude Desktop]
        Warp[Warp Terminal]
    end

    subgraph Control Plane
        Gateway[MCP Gateway<br/>discovery, routing, auth]
    end

    subgraph Domain Servers
        Mon[Monitoring MCP<br/>Prometheus / Loki / Tempo]
        K8s[Kubernetes MCP]
        Argo[ArgoCD MCP]
        IaC[IaC MCP]
    end

    subgraph Per-Cluster Agents
        DevAgent[K8s Agent — Dev]
        ProdAgent[K8s Agent — Prod]
    end

    Cursor --> Gateway
    ClaudeD --> Gateway
    Warp --> Gateway

    Gateway --> Mon
    Gateway --> K8s
    Gateway --> Argo
    Gateway --> IaC

    Gateway -.discovers.-> DevAgent
    Gateway -.discovers.-> ProdAgent
```

The gateway exposes ~60 tools to clients, aggregated from the backends. Each backend speaks vanilla MCP and can be developed and deployed independently.

## Three design decisions worth explaining

**Why a gateway instead of letting clients connect directly to each backend?** Three reasons. First, it gives us a single auth boundary — clients authenticate once, the gateway proxies. Second, tool name aggregation: every backend can name its tools naturally (`get_pods`, `query_logs`) and the gateway prefixes them at the boundary (`k8s_get_pods`, `mon_query_logs`) to avoid collisions. Third, and this turned out to be the biggest one, the gateway becomes the place where multi-cluster fan-out lives.

**Why dynamic agent discovery instead of static config?** We have eight clusters and add roughly one new one per quarter. Static client configuration would mean every engineer's Cursor settings need to be updated whenever a cluster is added or moved. Instead, the gateway watches our GitOps deployment manifests (we use ArgoCD ApplicationSets), extracts agent endpoints from ingress metadata, health-checks them, and registers them as backends automatically. Adding a cluster is a Git commit, not a coordinated rollout to every developer's machine.

**Why the "dual-intelligence" log investigation pattern?** This is the one I'm most proud of. The naive approach to "use AI to investigate logs" is to give the LLM the most recent N log lines and ask it to find the problem. That fails constantly because *the actual cause is usually buried in the middle of a thousand lines of noise* — the gold-nugget problem. So instead, we run a cheap pass first: a smaller model scans 1,000+ lines for anomalies, timeline correlations, and pattern breaks. Then the main LLM gets *both* the full dataset and the cheap model's annotations. The cheap model says "look here," the main model has the full context to actually reason about it. Materially better debugging quality, and it's cheap because the expensive call is informed.

## What I'd do differently

- **Tool naming convention from day 1.** We retrofitted the prefix scheme after a few naming collisions. Define the namespacing rules before the second backend ships.
- **Stronger schema validation between gateway and backends.** Early on, an inconsistency in how a backend reported tool schemas surfaced as a confusing client error. Validate at the boundary.
- **Smaller MVP.** I built four backends in the first iteration. Two would have been enough to prove the pattern. The other two could have come after the gateway design was hardened.

## Outcomes

- ~60 tools exposed to MCP-capable clients
- Eight clusters, two environments, four backend services
- Used daily by the engineering org
- Mean time to *start* investigating an incident dropped meaningfully — engineers stay in their IDE instead of opening five tabs

## What I'd want to ask if I were reading this

- *How do you handle authorization beyond the gateway boundary?* Per-tool RBAC backed by the same identity provider the rest of our platform uses; destructive tools require explicit per-user approval.
- *What about prompt injection?* Tool outputs are wrapped in fenced blocks before being returned to the LLM, and we have a denylist for self-modifying or shell-style payloads. It's not a complete defense; we treat the agent's outputs as untrusted by default and require human confirmation for any state-changing action.
- *Did you consider just using existing K8s/Prometheus integrations in Cursor?* Yes. They exist for single-cluster cases. The gateway pattern is what made multi-cluster, multi-domain feasible without an explosion of per-developer configuration.
