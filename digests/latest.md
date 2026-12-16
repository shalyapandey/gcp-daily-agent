# ☁️ Google Cloud Daily Briefing — December 16, 2026

## ⚡ Executive Summary
Found 4 updates across Google Cloud in the past 24 hours.

## 🛠️ Release Notes
### AlloyDB for PostgreSQL
- **[Feature]**: Database server compatibility with PostgreSQL version 19 is available in Preview . You can create AlloyDB clusters with PostgreSQL 19 compatibility by using the Google Cloud CLI
( gcloud beta alloydb ) or the AlloyDB API ( v1beta ). PostgreSQL 19 isn't
available in the Google Cloud console during Preview. [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/alloydb/docs/cluster-create#create-cluster)

### Apigee hybrid
- **[Feature]**: Model Context Protocol (MCP) tool arguments are sent to the location their OpenAPI parameter declares Apigee hybrid now sends MCP tool arguments declared in: header to your backend
as request headers and sends in: cookie arguments in the Cookie header.
Previously, Apigee hybrid appended both to the query string. in: query and in: path parameters are unchanged, and every parameter still
appears in the tool's inputSchema , so MCP clients supply arguments exactly as
before. If a backend reads one of these values from the query string, declare
the parameter in: query or read it from its declared location. When a tool call supplies at least one cookie argument, Apigee hybrid replaces
the Cookie header with only the declared cookie parameters and omits any
others. Declare any cookie your backend relies on as an in: cookie parameter. An MCP proxy that was already deployed continues to use the previous
query-string behavior until its configuration is next regenerated. To adopt the
new routing on an existing MCP proxy, deploy a new revision of it. This change applies to all Apigee hybrid versions that support MCP, 1.17.0 and
later. The Apigee control plane delivers this change, so you don't need to
upgrade your hybrid runtime to receive it. For the full mapping, see Tool argument placement on the backend request . [Doc](https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/apigee-mcp-overview#tool-argument-placement)

### Compute Engine
- **[Feature]**: Generally available : C4D instances support multi-writer mode for Hyperdisk Balanced, Hyperdisk Extreme, and Hyperdisk Balanced High Availability volumes. For more information, see Sharing a disk between instances . [Doc](https://docs.cloud.google.com/compute/docs/general-purpose-machines#c4d_series) [Doc](https://docs.cloud.google.com/compute/docs/disks/sharing-disks-between-vms)

### Google SecOps
- **[Feature]**: Playbook and integration management updates in the mp tool Version 1.36.0 of the mp command-line tool for Google SecOps adds the
following updates for managing playbooks, views, and integrations as code: Playbook duplication: mp duplicate playbook copies an installed playbook
(and optionally its nested blocks) into a target folder, with options to
rename, enable, or replace an existing playbook in place. Folder workflows and shared-block linking: mp push playbook and mp pull playbook support targeting specific folders, replacing existing
playbooks in place, auto-enabling pushed playbooks, and automatically linking
shared blocks. Portable Quick Actions widgets: Pulling and pushing playbooks and views
resolves integration instance IDs in Quick Actions widgets by display name so
widgets remain portable across environments. Integration staging and reliability: mp pull integration supports
pulling staged integrations ( --staging ) and preserves legacy connector and
job definitions. Playbook and integration pull, build, and push commands also
handle non-standard display names and incomplete metadata more reliably. For command syntax and options, see the mp CLI command reference on GitHub . [Doc](https://github.com/chronicle/content-hub/blob/main/packages/mp/docs/commands/dev_env.md)
