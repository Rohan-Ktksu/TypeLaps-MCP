# TypeLaps · Projects, tools and architecture

[![TypeLaps MCP live status and score on MCPTRY](https://mcptry.com/badge/com.typelaps/projects)](https://mcptry.com/servers/com.typelaps/projects)

MCPTRY recorded **97/100** overall and **100/100** on its security check on January 2, 2027. [View the latest breakdown](https://mcptry.com/servers/com.typelaps/projects).

[Visit TypeLaps](https://typelaps.com/) · [Browse projects](https://typelaps.com/projects/) · [Find tools](https://typelaps.com/tools/) · [Open Stack Architect](https://typelaps.com/architect/) · [Connect MCP](https://typelaps.com/connect/)

[TypeLaps](https://typelaps.com/) is a developer platform for exploring open-source projects, comparing tools and designing software architecture. Students and developers can inspect project dependencies, adapt a component map in Stack Architect and export a Mermaid diagram. Browse on the web or ask your coding assistant through the hosted Model Context Protocol (MCP) server.

Find TypeLaps MCP on [Glama](https://glama.ai/mcp/connectors/com.typelaps/projects) and [MCPTRY](https://mcptry.com/servers/com.typelaps/projects). Its official MCP Registry name is `com.typelaps/projects`.

## Try it

> Find two projects that use React and Three.js. Compare their architectures and link to the files that show which packages each project uses.

Explore [Empirica](https://typelaps.com/projects/view/?id=jalenfran%2Fempirica) and [Nab 3D](https://typelaps.com/projects/view/?id=soapantelope%2Fnab) to see the project guides. A package declaration shows what a project depends on. Check the linked source before assuming how components interact.

## Connect your coding assistant

| Setting | Value |
| --- | --- |
| Server name | `typelaps` |
| URL | `https://typelaps.com/mcp` |
| Transport | Streamable HTTP |
| Access | Read-only, no API key or sign-in required |

Follow the [setup guide for Claude Code, Codex, Cursor and Gemini CLI](https://typelaps.com/connect/). The URL above is for an MCP client. Opening it directly in a browser can return HTTP 405.

The server offers 11 tools for finding reference projects, comparing stacks, exploring architecture and checking setup guides. See the [tool reference](https://typelaps.com/connect/#mcp-tools) and [public server metadata](server.json).

## System architecture

This diagram shows how the website and coding assistants interact with TypeLaps.

```mermaid
flowchart TD
    Web["TypeLaps website"] -->|Search or browse| Catalog["Public project and tool catalog"]
    Agent["Coding assistant"] -->|Streamable HTTP| MCP["TypeLaps MCP server"]
    MCP -->|Read-only lookup| Catalog
    Catalog --> Guides["Project guides, tool details and source links"]
    Guides -->|Review components| Editor["Stack Architect"]
    Editor -->|Edit and export| Diagram["Your architecture diagram"]
    Catalog -->|Matches and references| MCP
    MCP -->|Structured results| Agent
```

Use public project descriptions in queries. Keep credentials and private code out of requests, and review setup commands before running them.

## About

This repository contains the public guide and connection metadata. TypeLaps runs as a hosted service.

[About TypeLaps](https://typelaps.com/about/) · [Developer deals](https://typelaps.com/deals/) · [Send feedback](https://typelaps.com/feedback/)
