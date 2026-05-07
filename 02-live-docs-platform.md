# Docs-as-Code with Live Infrastructure Data

## The Problem

Internal platform documentation goes stale. Everyone knows it. The usual responses — quarterly doc reviews, doc-day hackathons, threatening tone in the README about "please keep this up to date" — all fail in roughly the same way: the human is the source of truth, and humans don't update docs after the third deploy of the day.

The team I was on had a Confluence space full of pages like *"Our GKE Clusters"*, *"Our ArgoCD Applications"*, *"Observability Endpoints"*. Every one of those pages had been correct on the day it was written and was now wrong. The data was sitting in our infrastructure, queryable through APIs we already had. The page was just a stale snapshot of it.

The fix isn't a more rigorous review process. The fix is to remove the human from the path between data and document.

## The Design

Authors write markdown. Where they need live data, they write a `<!-- LIVE: ... -->` comment describing what they want, in plain English. A processor walks the markdown, finds those markers, fetches data, asks an LLM to generate the section, and writes it back into the file. CI validates and publishes to Confluence on merge.

```mermaid
flowchart LR
    Author[Author writes<br/>markdown + LIVE markers]
    Git[Git push to main]
    CI[GitHub Actions]
    Proc[Live-section processor]
    MCP[MCP servers<br/>infra data]
    LLM[LLM generates<br/>section content]
    Cache[Cache keyed on<br/>request text]
    Conf[Confluence]

    Author --> Git --> CI --> Proc
    Proc -->|fetch data| MCP
    MCP --> Proc
    Proc -->|generate| LLM
    LLM --> Proc
    Proc <--> Cache
    Proc -->|publish| Conf
```

A page might look like this in the source:

```markdown
## Our Clusters

<!-- LIVE: A table of our GKE clusters showing region, node count, and primary purpose. -->
<!-- END:LIVE -->

## Observability Endpoints

<!-- LIVE: List the Prometheus, Loki, and Tempo endpoints for each environment. -->
<!-- END:LIVE -->
```

When the processor runs, the marker text becomes both the prompt to the LLM *and* the cache key. If the author hasn't changed the request, the section isn't regenerated — it's restored from cache. If the author edits the request text, even slightly, the section is regenerated against fresh data.

## Three design decisions worth explaining

**Why request-text-based caching?** Because the request text encodes author intent. If they wrote "list our prod clusters" and didn't change that line, they don't want the section to mutate behind their back. If they want a refresh, they edit the request — or add `[refresh]` to it as an explicit signal. This sidesteps the entire class of "did the LLM hallucinate today?" problems where rerunning the same prompt produces drift over time. The cache makes the build deterministic by default.

**Why route data fetching through MCP?** This piece only made sense because we already had an MCP platform serving the same data to engineers' IDEs (case study #1). Every data source we'd integrated for AI investigation was instantly available to docs. New data source onboarded for an engineer? Available to documentation that afternoon. The cost of the docs system was incremental — we weren't building a parallel integration surface.

**Why publish to Confluence instead of replacing it?** I would have loved to delete Confluence. We didn't, because the rest of the org's habits live there: search, comments, links from product specs, links from Jira tickets. Markdown in Git is the source of truth, but Confluence is where people look. We treat it as a read-only projection: published from CI, never edited by humans. If a page changes in Confluence, a CI check yells about drift on the next merge. This is the docs-as-code pattern most teams want and few actually run.

## What I'd do differently

- **Validate generated content harder.** Early versions occasionally produced plausible-but-wrong tables when the data fetch returned an empty list and the LLM filled the gap from priors. The fix was an empty-data sentinel that the processor checks before calling the LLM. Add this in the first iteration.
- **Make the cache visible.** Engineers initially didn't trust that the page hadn't changed. We added a small footer line on each section showing the last-generation timestamp and the request hash, which solved the trust problem.
- **Don't try to be too clever about which data source to use.** The first version had keyword routing ("if request mentions 'cluster', use the K8s data source"). We replaced it with explicit data-source declarations in the marker. Less magic, more debuggable.

## Outcomes

- Pages that don't go stale, because the human isn't the source of truth
- Authoring takes less time — describe what you want, ship it
- Single integration with infrastructure data (MCP), one source of truth in Git, deterministic builds

## What I'd want to ask if I were reading this

- *What's the failure mode when a data source is down?* The processor reuses the cached section and emits a build warning. Stale-but-correct is better than broken.
- *Could engineers fork the system for non-doc use cases?* They have. The same processor pattern is now used to generate weekly review summaries and on-call handoff notes from infrastructure data.
- *How expensive is this to run?* Cheaper than expected, because the cache hit rate is very high. Most pages don't change between merges; the processor mostly runs no LLM calls at all.
