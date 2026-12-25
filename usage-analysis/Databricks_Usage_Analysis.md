# Databricks Genie Usage Analysis

## Purpose

This document records the available billing observations for the NovaMart Genie benchmark and defines what can and cannot be claimed from them.

## Usage observations

The prior usage review recorded the following aggregate usage quantities:

| Surface / workload | Usage quantity |
|---|---:|
| Genie Agents free usage | 72.5704 DBU |
| Interactive serverless | 33.3625 DBU |
| SQL serverless | 8.6313 DBU |

These are DBU quantities, not token counts. They should not be combined into an agent-specific cost or token total without validating the relevant billing dimensions and attribution.

## Token availability

In the inspected `system.billing.usage` records for `GENIE_MODE`, `token_count` and `token_type` were NULL.

**Conclusion:** The inspected billing records do not provide a usable token count for those Genie usage rows. DBUs measure compute consumption and are not interchangeable with LLM tokens.

## Attribution requirements

Before reporting per-agent usage:
1. Retrieve the Genie agent identifiers for all three agents.
2. Map each identifier to its display name:
   - `NovaMart_DB_Agent_1_Basic`
   - `NovaMart_DB_Agent_2_Metadata`
   - `NovaMart_DB_Agent_3_Advanced`
3. Join billing records to the relevant resource/agent identifiers only where the billing schema supports that mapping.
4. Separate Genie usage from SQL warehouse and interactive serverless usage.
5. State the billing time window and units.

## Reporting rules

- Report DBUs as DBUs.
- Report tokens only when a source field actually contains token counts.
- Do not infer tokens from DBUs.
- Do not attribute workspace-wide usage to one agent without an agent-level identifier.
- Preserve the raw query and result export alongside any published usage table.

## Current limitation

The aggregate figures above are preserved from the earlier usage review. A verified per-agent mapping and token total were not available in the recovered evidence. Accordingly, no per-agent token figure is published here.
