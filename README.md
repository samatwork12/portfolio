# Shabbir Ahmed — Engineering Portfolio

I'm a platform engineer who's spent the last year building AI infrastructure for a mid-sized engineering org — multi-cluster MCP platforms, AI agent governance, AI-augmented internal tooling. Before that, eight years running cloud platforms (GCP, AWS) for orgs of varying sizes.

This repo is three case studies on systems I designed and shipped. They're written from memory and describe the patterns, tradeoffs, and what I'd do differently. No proprietary code, no employer identifiers — these are the architecture lessons, not the implementations.

## Case Studies

1. **[A Multi-Cluster MCP Platform for AI-Driven DevOps](./01-mcp-devops-platform.md)** — A gateway plus four backend MCP servers exposing ~60 operational tools to Cursor, Claude Desktop, and other MCP clients. Includes dynamic agent discovery via ArgoCD ApplicationSets and a "dual-intelligence" log investigation pattern.

2. **[Docs-as-Code with Live Infrastructure Data](./02-live-docs-platform.md)** — A documentation system where authors describe what they want in plain English (`<!-- LIVE: ... -->`), and a processor pulls live data through MCP, generates content with an LLM, and publishes to Confluence on merge. Cached against request text so it only regenerates when the request changes.

3. **[AI Agent Governance via Spec Distribution](./03-agent-governance.md)** — A spec registry hosted on AWS Bedrock AgentCore Gateway, fronted by MCP, that distributes policy and standards specs to developer AI agents (Cursor, Claude Code) at codegen time. Compliant code by construction, not by post-hoc review.

## Contact

- Email: samahmed091104@gmail.com

If you'd like to talk about any of these systems in more detail, or about platform / AI-infrastructure roles, drop me a line.
