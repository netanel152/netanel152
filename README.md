# Netanel Aknin

Backend and integration engineer based in Israel. I work mainly in C#/.NET and SQL Server, with TypeScript, Node.js and React on the full-stack side.

Most of my work is connecting systems that were never designed to talk to each other: industrial controllers over Modbus, SAP and Amdocs behind a telecom's eSIM platform, a Kafka telemetry pipeline for IoT monitoring, and today Microsoft Dynamics 365 Business Central and shipping carriers on a warehouse management platform.

Lately I'm focused on the next layer of that: letting AI agents work with ERP data through MCP, safely and with real integration rules behind it.

## Featured: integration-hub-mcp

[integration-hub-mcp](https://github.com/netanel152/integration-hub-mcp) is an MCP server in C#/.NET 10 that exposes Dynamics 365 Business Central to AI clients.

- Tools, resources and prompts over the Business Central API v2.0
- Mock mode for running without a tenant, and a live mode with OAuth
- stdio and stateless Streamable HTTP transports
- Tests, Docker image and GitHub Actions CI

Next on the [roadmap](https://github.com/netanel152/integration-hub-mcp/blob/main/docs/roadmap.md): progress notifications, sampling, roots, and turning Business Central webhooks into MCP notifications.

## What I do at work

- ERP and WMS integration: AL extensions for Business Central, webhooks, delta sync, XSLT mapping pipelines
- .NET services: API gateways (YARP), extensibility APIs, and the query API behind a natural-language-to-SQL service
- Security work in the data layer: SQL injection hardening, role-based access
- Test and delivery: Cypress, NUnit, Azure DevOps pipelines

The code for that lives in private repositories. What is public here is what I build on my own time.

## Other projects

| Project | What it is | Stack |
|---|---|---|
| [AdIngestionAPI](https://github.com/netanel152/AdIngestionAPI) | Ingestion API with a bounded channel between the HTTP endpoint and a background worker | .NET 9, System.Threading.Channels |

## Learning

I use Claude Code and Gemini CLI daily, with MCP servers, subagents and hooks in my normal workflow. Finished Introduction to MCP on Claude Academy and now taking MCP: Advanced Topics, applying each lesson to integration-hub-mcp. My notes and exercises are in [claude-learning-lab](https://github.com/netanel152/claude-learning-lab).

## Contact

[LinkedIn](https://www.linkedin.com/in/netanel-aknin-158500195/)
