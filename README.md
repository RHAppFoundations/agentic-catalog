# RHAF Agentic Catalog

Discovery hub for Red Hat Application Foundations middleware AI skills. Indexes federated skill sources across upstream repositories in one place.

**This is not a skills development repository.** Skills are authored in their upstream source repositories. This catalog aggregates and indexes them by reference — no file duplication.

## How It Works

```
Upstream skill repos (source)              This repo (index)
┌──────────────────────────┐          ┌──────────────────────┐
│ camel-kit                │          │ sources/             │
│ strimzi-mcp-server       │ ──ref──▶│   camel-kit.yaml     │
│ apicurio-registry/mcp    │          │   strimzi-mcp.yaml   │
│ agentic-skills/cross-*   │          │   apicurio-mcp.yaml      │
└──────────────────────────┘          │   cross-product.yaml │
                                      │ index.yaml           │
                                      └──────────────────────┘
```

## Structure

```
agentic-catalog/
├── index.yaml          # Aggregated skills index
├── sources/            # One file per federated source
│   ├── camel-kit.yaml
│   ├── strimzi-mcp.yaml
│   ├── apicurio-mcp.yaml
│   └── cross-product.yaml
├── README.md
└── LICENSE
```

## Sources

| Source | Repository | Type |
|--------|-----------|------|
| Apache Camel | [camel-kit](https://github.com/luigidemasi/camel-kit) | Skill kit (9 skills) |
| Strimzi / Kafka | [strimzi-mcp-server](https://github.com/see-quick/strimzi-mcp-server) | MCP server |
| Apicurio Registry | [apicurio-registry/mcp](https://github.com/Apicurio/apicurio-registry/tree/main/mcp) | MCP server |
| Cross-product | [agentic-skills](https://github.com/RHAppFoundations/agentic-skills) | Cross-product workflows |

## Adding a Source

To register a new upstream skill source:

1. Create a YAML file in `sources/` describing the repo, its skills, and MCP servers
2. Add an entry to `index.yaml`
3. Open a PR

## Related

- [agentic-skills](https://github.com/RHAppFoundations/agentic-skills) — cross-product workflows repo
- [Red Hat Agentic Catalog](https://github.com/RHEcosystemAppEng/agentic-catalog) — the upstream pattern this catalog follows

## License

Apache License 2.0
