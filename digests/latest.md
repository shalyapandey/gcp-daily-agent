# ☁️ Google Cloud Daily Briefing — December 07, 2026

## ⚡ Executive Summary
Found 16 updates across Google Cloud in the past 24 hours.

## 🛠️ Release Notes
### Agent Registry
- **[Feature]**: Customer-managed encryption keys (CMEK) for standalone skills in Agent Registry
are generally available (GA) .
You can protect skill payloads at rest in the us and eu locations with a
Cloud KMS key that you manage, and enforce CMEK protection by using
Organization Policy constraints. For more information, see Configure CMEK for skills and Customer-managed encryption keys (CMEK) . [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/agent-registry/register-skills#configure-cmek) [Doc](https://docs.cloud.google.com/agent-registry/skills-architecture#cmek)

### Application Integration
- **[Announcement]**: Template share, unshare, and use permissions require an editor role Starting December 7, 2026, the following roles no longer include the integrations.templates.share , integrations.templates.unshare , and integrations.templates.use permissions: Viewer ( roles/viewer ) Reader ( roles/reader ) Integrations Viewer ( roles/integrations.viewer ) Support User ( roles/iam.supportUser ) Principals with only these roles receive a PERMISSION_DENIED error when
performing these actions. To share or unshare a template, create an integration from a template, or
import a template into an existing integration, you need a role that includes
these permissions, such as Application Integration Editor
( roles/integrations.integrationEditor ), Application Integration Admin
( roles/integrations.integrationAdmin ), Integrations Admin
( roles/integrations.admin ), Editor ( roles/editor ), or Owner
( roles/owner ). For more information, see Share templates , Create an integration from a template ,
and projects.locations.templates.import . [Doc](https://docs.cloud.google.com/application-integration/docs/share-templates) [Doc](https://docs.cloud.google.com/application-integration/docs/create-integration-from-templates) [Doc](https://docs.cloud.google.com/application-integration/docs/reference/rest/v1/projects.locations.templates/import)

### Backup and DR
- **[Security]**: These updates are only available in Backup and DR version 11.0.17.520 and later.
To get these updates, upgrade your backup/recovery appliance and Backup and DR
agent to version 11.0.17.520 or later. The following security updates are available for the backup/recovery appliance: Applied security mitigations for Java runtime services on the appliance. Hardened authentication handling and input validation on the appliance. Enhanced input validation and query safety across backend services on the
appliance. Hardened configuration and data parsing across Java services on the appliance. Strengthened network validation, internal service isolation, and file handling
across management services on the appliance. Updated root certificate authority (CA) bundles on the appliance image. The following security updates are available for the Backup and DR agent: Hardened database connectors and scripts for the Backup and DR agent on Linux
and Windows. This update improves input validation, file handling, and
credential protection across supported database workloads. Applied additional security hardening and stability improvements to components
of the Backup and DR agent on Linux and Windows. The following library updates are available for the backup/recovery appliance: Upgraded Java application libraries on the appliance, including Eclipse Jetty,
Apache Tomcat, Jackson, Google Guava, and Bouncy Castle, to remediate
reported security vulnerabilities. Upgraded the Go runtime, gRPC libraries, the Google Cloud CLI, and Ops Agent
packages across storage and management services on the appliance to address
reported vulnerabilities. Updated the Linux kernel and base operating system packages on the appliance
to address reported security vulnerabilities. For upgrade instructions, see Update backup/recovery appliances and Upgrade Backup and DR agent . [Doc](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/update-appliance) [Doc](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/manage-agent#upgrade-agent)
- **[Fixed]**: These fixes are only available in Backup and DR version 11.0.17.520 and later.
To get these fixes, upgrade your backup/recovery appliance and Backup and DR
agent to version 11.0.17.520 or later. The following fixes are available for the backup/recovery appliance: Fixed log cleanup on the appliance to reliably remove expired log, core, and
staged diagnostic files from the dumps partition before disk usage reaches the
80% alert threshold. Added batched daily cleanup of orphaned metadata records for virtual disks to
help prevent database lock timeouts and write-ahead log (WAL) spikes on
appliances with large backlogs. Improved stability and reliability across storage, scheduling, and discovery
services on the appliance, including handling for expanded volumes. The following fixes are available for the Backup and DR agent: For Oracle, fixed backups of the spfile parameter file for remote Real
Application Clusters (RAC) during Automatic Storage Management (ASM) clone
operations. This update added support for symlinked Oracle Home and Grid Home
paths in clone and Pluggable Database (PDB) refresh workflows. The update also
fixed parsing of process headers on Red Hat Enterprise Linux (RHEL) 7 during
application mounts. For IBM Db2, updated how the agent resolves instance home directories to use
system directory lookups with the getent command. This fix improves
reliability during backup, post-backup, and cancellation operations for
accounts managed by Lightweight Directory Access Protocol (LDAP), System
Security Services Daemon (SSSD), Active Directory, and Network Information
Service (NIS). For MariaDB and MySQL, fixed resolution of symlinked base directories,
propagation of job identifiers during backup freezes, and discovery of binary
logs for point-in-time recovery (PITR). For SAP MaxDB, fixed parsing of interactive output from the dbmcli utility
and path resolution for the xinstinfo command. This update also fixed retry
handling for no-recovery mounts and for bringing databases online. For SAP IQ (formerly Sybase IQ), fixed permissions for temporary job
directories during Changed Block Tracking (CBT) restores and application-aware
mounts. For SAP ASE (formerly Sybase ASE), fixed pattern matching for striped dump
filenames and hyphenated database names. For upgrade instructions, see Update backup/recovery appliances and Upgrade Backup and DR agent . [Doc](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/update-appliance) [Doc](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/manage-agent#upgrade-agent)
- **[Feature]**: This update is only available in Backup and DR version 11.0.17.520 and later. To
get this update, upgrade your backup/recovery appliance and Backup and DR agent
to version 11.0.17.520 or later. The Backup and DR agent expands Linux Changed Block Tracking (CBT) support to 88
additional qualified kernels on Red Hat Enterprise Linux (RHEL) 8, RHEL 9,
RHEL 10, and Rocky Linux. These kernel updates cover RHEL 8.8 SAP, RHEL and
Rocky Linux 8.10, RHEL 9.2 SAP, RHEL 9.4 SAP, RHEL 9.6 SAP, RHEL and
Rocky Linux 9.8, and RHEL 10.2. For more information, see Backup and DR supported operating systems and kernels , Update backup/recovery appliances ,
and Upgrade Backup and DR agent . [Doc](https://docs.cloud.google.com/backup-disaster-recovery/docs/reference/backupdr-supported-os-kernels) [Doc](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/update-appliance) [Doc](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/manage-agent#upgrade-agent)

### BigQuery
- **[Security]**: A Path Traversal vulnerability in Git branch handling was discovered and fixed
in BigQuery Studio, Colab Enterprise, and Dataform. For more information, see
the GCP-2026-092 security
bulletin. [Doc](https://docs.cloud.google.com/bigquery/docs/security-bulletins#gcp-2026-092)

### Bigtable
- **[Feature]**: Bigtable supports up to 25 continuous materialized views per table, increased
from 5. For more information, see Continuous materialized views and Quotas and limits . [Doc](https://docs.cloud.google.com/bigtable/docs/continuous-materialized-views#limitations) [Doc](https://docs.cloud.google.com/bigtable/quotas#limits-materialized-views)

### Cloud Logging
- **[Feature]**: Google Cloud Observability documentation includes guidance for centralizing
storage, access governance, and cross-project queries for your log, metric,
and trace data. For more information, see the following guides: Centralized observability best practices Centralize log data Centralize metric data Centralize trace data [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/best-practices-centralized-observability) [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-log-data) [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-metric-data) [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-trace-data)

### Cloud Monitoring
- **[Feature]**: Google Cloud Observability documentation includes guidance for centralizing
storage, access governance, and cross-project queries for your log, metric,
and trace data. For more information, see the following guides: Centralized observability best practices Centralize log data Centralize metric data Centralize trace data [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/best-practices-centralized-observability) [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-log-data) [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-metric-data) [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-trace-data)

### Cloud Trace
- **[Feature]**: Google Cloud Observability documentation includes guidance for centralizing
storage, access governance, and cross-project queries for your log, metric,
and trace data. For more information, see the following guides: Centralized observability best practices Centralize log data Centralize metric data Centralize trace data [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/best-practices-centralized-observability) [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-log-data) [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-metric-data) [Doc](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-trace-data)

### Colab Enterprise
- **[Security]**: A Path Traversal vulnerability in Git branch handling was discovered and fixed
in BigQuery Studio, Colab Enterprise, and Dataform. For more information, see
the GCP-2026-092 security bulletin. [Doc](https://docs.cloud.google.com/support/bulletins#gcp-2026-092)

### Dataform
- **[Security]**: A Path Traversal vulnerability in Git branch handling was discovered and fixed
in BigQuery Studio, Colab Enterprise, and Dataform. For more information, see
the GCP-2026-092 security
bulletin. [Doc](https://docs.cloud.google.com/dataform/docs/security-bulletins#gcp-2026-092)

### Dialogflow
- **[Security]**: The Dialogflow ES WeChat integration enforces SHA-1 signature verification on
incoming POST webhook requests using the signature , timestamp , and nonce query parameters. Requests with missing parameters, timestamps outside a
5-minute window, or invalid signatures fail with an HTTP 400 Bad Request error. Make sure any proxy forwards these query parameters unmodified.
- **[Breaking]**: In Dialogflow CX, Flows.ImportFlow runs full webhook validation (matching Webhooks.CreateWebhook and Webhooks.UpdateWebhook ) on every
webhook written by the IMPORT_STRATEGY_CREATE_NEW , IMPORT_STRATEGY_THROW_ERROR , IMPORT_STRATEGY_REPLACE , and non-conflicting IMPORT_STRATEGY_KEEP import strategies. Imports fail if a written webhook
uses a non-HTTPS webhook or OAuth token_endpoint URL, a malformed Secret
Manager secret version path, a cross-region Service Directory configuration,
or a configuration that exceeds agent system limits. Conflicting webhooks
skipped under IMPORT_STRATEGY_KEEP aren't re-validated. [Doc](https://docs.cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.flows/import) [Doc](https://docs.cloud.google.com/dialogflow/cx/docs/concept/webhook)

### Google SecOps
- **[Feature]**: Microsoft Entra ID authentication for Azure Event Hub feeds This feature is generally available (GA). Azure Event Hub feeds in Google SecOps now support Microsoft Entra ID (service principal) authentication in both the UI and the Feed Management API. Existing Event Hub connection string authentication remains supported. For more information, see Create an Azure Event Hub feed and AZURE_EVENT_HUB . [Doc](https://docs.cloud.google.com/chronicle/docs/administration/create-azure-feed) [Doc](https://docs.cloud.google.com/chronicle/docs/reference/feed-management-api#azure_event_hub)

### Vertex AI Search
- **[Feature]**: Agent Search: Enhance queries with Google Knowledge Graph (Preview) A custom search app can now use Google's Knowledge Graph to enrich a
user's search query so that Agent Search returns related documents from
your data store, even when the user searches for a movie or television
show that your data store doesn't contain. For example, a video
streaming data store that doesn't contain the movie Inception can
still return related films like Interstellar and The Prestige for a
search on inception . Query knowledge enhancement is available for
custom search apps with structured data stores. For more information, see Enhance queries with Google Knowledge
Graph . [Doc](https://docs.cloud.google.com/generative-ai-app-builder/docs/enhance-queries-with-knowledge-graph)
