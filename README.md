# MaterialsCodeGraph MCP Server

[![MaterialsCodeGraph MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.materialscodegraph/mcg/badges/score.svg)](https://glama.ai/mcp/connectors/com.materialscodegraph/mcg)

Quoted simulations for AI agents over the [Model Context Protocol (MCP)](https://modelcontextprotocol.io): Quantum ESPRESSO 7.5 DFT and GPUMD v4.7 molecular dynamics on rented GPUs, and ngspice analog array reads.

| Resource | Link |
|---|---|
| MCP endpoint | `https://api.materialscodegraph.com/mcp` (Streamable HTTP, Bearer API key) |
| Create an API key | [app.materialscodegraph.com/register](https://app.materialscodegraph.com/register?src=mcp-repo) |
| Published benchmarks | [materialscodegraph.com/research/](https://materialscodegraph.com/research/) (50 published benchmarks, December 2026) |
| Open physics map | [openmaterials.ai](https://openmaterials.ai/) ([openmaterials-ai/openmaterials-ai](https://github.com/openmaterials-ai/openmaterials-ai)) |
| Terms, privacy, liability | [Terms](https://materialscodegraph.com/terms) · [Privacy](https://materialscodegraph.com/privacy) · [Liability](https://materialscodegraph.com/liability) |

## How it works

1. Inspect and price for free with `mcg_catalog`, `mcg_rates`, `mcg_stage`, and `mcg_quote`. Stage custom atomic structures (`slots/structure`) and receive a binding token ceiling, estimated wall time, and liability summary before any hardware starts.
2. Launch with `mcg_run` on Quantum ESPRESSO 7.5 (`pw.x` on GPU, GPL-2.0-or-later), GPUMD v4.7 (GPL-3.0-or-later), or ngspice (`mcg_catalog` lists the kinds open to your account. Additional engines and `mcg_sweep` are open by invitation). Each run is charged in tokens (0.001 USD each) under the billing policy the quote states, never more than its binding quote.
3. Inspect and share with `mcg_get_run`, `mcg_fetch_artifacts`, and `mcg_get_artifact`. Every run writes a typed artifact manifest with path, byte count, stage, and SHA-256 digest. Traced kinds also record an [OpenMaterials](https://openmaterials.ai/) quantity node. The owner can share a run by link. Where the run's licenses allow it, a guest with the link sees the record and its files. Files of a run on or producing the caller's own potential stay with the owner.

## Connect an MCP client

Create an account at [app.materialscodegraph.com/register](https://app.materialscodegraph.com/register?src=mcp-repo) and generate an API key (`mcg_sk_...`).

### Claude Code

```bash
export MCG_MCP_KEY="mcg_sk_..."
claude mcp add --transport http materialscodegraph https://api.materialscodegraph.com/mcp \
  --header "Authorization: Bearer ${MCG_MCP_KEY}"
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "materialscodegraph": {
      "url": "https://api.materialscodegraph.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MCG_MCP_KEY}"
      }
    }
  }
}
```

### Other Streamable HTTP clients

Point your client at `https://api.materialscodegraph.com/mcp` with header `Authorization: Bearer <your mcg_sk_ key>`. Not every client expands environment variables in JSON config files. If you paste the key into a local config file, keep that file out of version control.

## Available tools (17 open to new accounts)

| Group | Tools | Cost |
|---|---|---|
| Catalog and pricing | `mcg_catalog`, `mcg_rates`, `mcg_clusters`, `mcg_stage`, `mcg_quote` | Free (no hardware starts) |
| Execution | `mcg_run`, `mcg_cancel_run` | Charged under the billing policy the quote states, never more than the quote |
| Inspection and artifacts | `mcg_list_runs`, `mcg_get_run`, `mcg_fetch_artifacts`, `mcg_get_artifact` | Free |
| Studies and organization | `mcg_list_studies`, `mcg_get_study`, `mcg_study_members`, `mcg_update_study`, `mcg_delete_study`, `mcg_archive` | Free |

`mcg_sweep` and `mcg_get_sweep` are in preview, by invitation.

## Published benchmarks

Fifty published benchmarks with linked runs, artifact manifests, and explicit caveats are listed at [materialscodegraph.com/research/](https://materialscodegraph.com/research/), including:

- ACWF all-electron equation of state for tungsten against FLEUR and WIEN2k: [acwf-tungsten-eos](https://materialscodegraph.com/research/acwf-tungsten-eos/)
- Vacancy formation and migration in bcc W and Mo against Ma and Dudarev (2019): [tungsten-molybdenum-vacancy-fusion](https://materialscodegraph.com/research/tungsten-molybdenum-vacancy-fusion/)
- Universal NEP89 against focused silicon NEP thermal conductivity at 300 K: [silicon-nep89-vs-focused-nep](https://materialscodegraph.com/research/silicon-nep89-vs-focused-nep/)

## Attribution and license

Built by [Da Vinci Labs](https://dvnclabs.com). MaterialsCodeGraph is not affiliated with or endorsed by the Quantum ESPRESSO Foundation, the GPUMD developers, or upstream potential and pseudopotential authors.

Documentation in this repository is licensed under Apache-2.0 (see [LICENSE](LICENSE)).
