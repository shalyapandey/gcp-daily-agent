# ☁️ Google Cloud Daily Briefing — December 16, 2026

## ⚡ Executive Summary
Found 184 updates across Google Cloud in the past 24 hours.

## 🛠️ Release Notes
### Apigee API hub
- **[Feature]**: Semantic cache and Model Armor metrics on the AI performance dashboard Added semantic cache and Model Armor metrics to the AI performance dashboard in Insights: Cache hit rate and Semantic cache effectiveness report how often the semantic cache serves a request instead of the model. Blocked by Model Armor , Prompt screening , Response screening , and Filters matched report the prompts and model responses that Model Armor allows or blocks, and the Model Armor filters that match. Requests served from the semantic cache don't call the model, so the token, model latency, and model error rate metrics on the dashboard don't include them. For more information, see Insights dashboards . [Doc](https://docs.cloud.google.com/apigee/docs/apihub/insights-dashboard#ai-performance)
- **[Change]**: API insights renamed to Insights, with a consolidated API performance dashboard Renamed API insights in API hub to Insights and reorganized its dashboards: Removed the API error analysis and Latency analysis dashboards. Use the Reliability and Performance sections of the API performance dashboard instead. Links to the removed dashboards open the API performance dashboard. Removed the Average response time (ms) per API chart. Modified the API performance dashboard to exclude Model Context Protocol (MCP) traffic, which the Tool performance dashboard reports. If your APIs receive MCP traffic, the totals on the API performance dashboard are lower than before this change. Removed the MCP tool name filter and the MCP option of the API style filter from the API performance dashboard. To filter MCP traffic, use the Tool performance or Target performance dashboard. Modified the order of the dashboard tabs to AI performance , Tool performance , API performance , Target performance , and Gateway performance . The page opens on the AI performance tab. Modified the Google Cloud console path of the page to /apigee/api-hub/insights . Links to the previous path, /apigee/api-hub/api-insights , redirect to the page. For more information, see Insights dashboards . [Doc](https://docs.cloud.google.com/apigee/docs/apihub/insights-dashboard)

### BigQuery
- **[Change]**: In BigQuery Studio ,
the Classic Explorer tab has been restored in place of the Data tab in
the left pane, and the Add data button has been moved back to the Explorer tab. [Doc](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui#studio-overview)
- **[Feature]**: You can upgrade the edition of your BigQuery commitments and reservations in place without having to delete and recreate them. This feature is in Preview . [Doc](https://docs.cloud.google.com/bigquery/docs/reservations-tasks#upgrade_the_edition) [Doc](https://cloud.google.com/products#product-launch-stages)

### Carbon Footprint
- **[Change]**: Data accuracy updates: temporary removal of Web Risk and Chrome Enterprise Premium from covered services To address potential carbon misattribution, Google temporarily removed Web Risk and Chrome Enterprise Premium from the Carbon Footprint covered services while refining internal data mapping. The historical impact of these removals is as follows: Web Risk : excluded retroactively starting from January 2026 data. Chrome Enterprise Premium : excluded retroactively starting from May 2026 data. These changes are automatically reflected in the Google Cloud console starting with the release of November 2026 data (available December 15, 2026). Data prior to the respective retroactive start dates isn't affected. Action required for BigQuery export users If you use the BigQuery export and want to update your historical 2026 export data to reflect these removals, you must manually trigger a data backfill. Due to a half-month data release lag, the UTC transfer schedule (00:00 UTC on the 15th), and exclusive backfill end times, you must schedule the backfills using the following date ranges: For Web Risk (January to October 2026 data), schedule a backfill from February 14, 2026, to November 16, 2026. For Chrome Enterprise Premium (May to October 2026 data), schedule a backfill from June 14, 2026, to November 16, 2026. For detailed instructions, see Manually trigger a transfer or backfill . [Doc](https://docs.cloud.google.com/carbon-footprint/docs/covered-services) [Doc](https://docs.cloud.google.com/bigquery/docs/working-with-transfers#manually_trigger_a_transfer_or_backfill)

### 596.0.0 (2026-12-15)
- **[Breaking Changes]**: (Google Cloud CLI) Deprecated Python 3.10. The minimum supported Python version is Python 3.11. (Google Cloud CLI) Google Cloud CLI will drop support for 32-bit platforms by the end of
January 2027. Migrate to a 64-bit platform to continue receiving updates. (Google Cloud CLI) Google Cloud CLI will exclusively use its managed Python interpreter
starting February 2027, regardless of CLOUDSDK_PYTHON , CLOUDSDK_BQ_PYTHON , and CLOUDSDK_GSUTIL_PYTHON . Unset these variables to
test with the default managed interpreter now. (BigQuery) Removed the deprecated --s3_service_directory_service flag from bq mk --connection and bq update --connection while keeping the
recommended --service_directory_service flag. (BigQuery) Changed --udf_resource and --view_udf_resource to read a local file only
when the whole flag value is a file path, requiring the flag to be repeated
for multiple local files while still accepting comma-separated Cloud Storage
( gs:// ) URIs. (Cloud Data Catalog) Removed gcloud data-catalog entries star and gcloud data-catalog entries unstar commands. (Cloud Data Catalog) Removed gcloud data-catalog entry-groups command group. Use gcloud dataplex entry-groups instead. (Cloud Data Catalog) Removed gcloud data-catalog tag-templates command group. Use gcloud dataplex aspect-types instead. (Cloud Data Catalog) Removed gcloud data-catalog tags command group. Use gcloud dataplex entries instead. (Cloud Data Catalog) Removed gcloud data-catalog entries create , gcloud data-catalog entries update , and gcloud data-catalog entries delete commands. Use gcloud dataplex entries instead. (Cloud Data Catalog) Removed gcloud data-catalog entries command group, including gcloud data-catalog entries describe , gcloud data-catalog entries list ,
and gcloud data-catalog entries lookup . Use gcloud dataplex entries instead. (Cloud Data Catalog) Removed gcloud data-catalog search command. Use gcloud dataplex entries search instead. (Cluster Director) Updated gcloud cluster-director clusters import and gcloud beta cluster-director clusters import to validate fields inside computeResources , networkResources , storageResources , and other map
entries. Import now rejects fields there that create and update don't
support, such as terminalStorageClass , and gcloud cluster-director clusters export and gcloud beta cluster-director clusters export now omit them. To import or
export these fields, use gcloud alpha cluster-director clusters import and gcloud alpha cluster-director clusters export . (Cluster Director) Updated gcloud beta cluster-director clusters export and gcloud cluster-director clusters export to omit output-only fields inside
map fields, such as networkResources and storageResources . Updated gcloud beta cluster-director clusters import and gcloud cluster-director clusters import to reject these fields. To import
a file exported with an earlier version of the gcloud CLI, export the
cluster again with this version first.
- **[AI Platform]**: Added --ignore-conflicts flag to gcloud ai semantic-governance-policies create and gcloud ai semantic-governance-policies update to save a policy without
checking it for conflicts with other policies on its agent. Updated gcloud ai semantic-governance-policies create and gcloud ai semantic-governance-policies update to list the conflicting
policies when the conflict check blocks a save.
- **[Agent Identity]**: Promoted gcloud agent-identity auth-providers resolve-authorization to GA.
- **[Assured Workloads]**: Added --kaj-enrollment-type flag to gcloud assured workloads create and gcloud assured workloads update to configure Key Access Transparency (KAT)
enrollment for Assured Workloads V2.
- **[Audit Manager]**: Added Regional Endpoints (REP) support for gcloud audit-manager commands.
- **[BigLake]**: Added --update-from-file flag to gcloud beta biglake iceberg views update to support committing view
updates from a JSON or YAML file. Added --update-representations and --remove-representations flags to gcloud beta biglake iceberg views update to support adding, updating, and
removing SQL view representations.
- **[BigQuery]**: Updated bqms packaged component to use 0.2.46 of the BigQuery Migration
Service CLI. Fixed bq update --connection to populate updateMask when updating crossCloudCacheOptions in --properties for AWS and Azure connections. Added validation of resource IDs and outgoing request URLs, rejecting . or .. path segments, control characters, and reserved URL delimiters (such as / , ? , # , % , backslashes, and : outside project IDs). Added --edition , --reservations , and --capacity_commitments flags to bq update for upgrading the edition of reservations and capacity
commitments in place. Fixed an issue with reading cached config when --nouse_gcloud_config flag
is used. Added a warning when bq defaults to the googleapis.com universe domain
because the universe domain cannot be determined. This occurs when the gcloud CLI configuration cannot be loaded or --nouse_gcloud_config is
set, and neither --universe_domain nor --api is set. This will be an
error in a future release. To resolve the warning, set --universe_domain (for example, --universe_domain=googleapis.com ) on the command line or in
the .bigqueryrc file. Fixed example CEL expressions in bq mk --reservation_assignment and bq update --reservation_assignment help text to reference job.labels instead of job.label . Added validation of --location flag so the flag values may only contain
letters, digits and hyphens. Improved handling for authentication flags when using the gcloud CLI
delegation. Updated the bundled requests (2.27.1 to 2.34.2), urllib3 (1.26.9 to
2.8.0) and httplib2 (0.18.1 to 0.32.0) libraries. This removes the RequestsDependencyWarning printed on every command, and httplib2 now
uses the bundled certifi CA bundle by default, the same as requests and
the Google Cloud CLI. Added validation of the project and dataset IDs passed to bq truncate , and
changed it to read table metadata from the project named in the identifier
instead of the default project. Fixed bq ls printing no output when --format=csv is set. Added --secret_manager_managed_params flag to bq mk --transfer_config and bq update --transfer_config to specify parameters stored in Secret
Manager. Redacted credentials and all transfer configuration parameter values from
the output of --httplib2_debuglevel and --apilog . Added cleanup of the temporary files that hold the mTLS client certificate
and key when bq exits or is terminated. Redacted the values of credential flags from the output of --debug_mode . Removed the Authorization header for requests that follow an HTTP redirect
when --nouse_google_auth is used, the same as with the default --use_google_auth . Added a check of the resumable upload URL that the server returns when bq load uploads a local file. The upload now fails before any file data is
sent if that URL is not on the origin of the upload request and is not an
HTTPS URL in the universe domain. Removed the flag value from the error that bq mk --connection and bq update --connection print when --properties , --connection_credential or --connector_configuration is not valid JSON. Added support for reading the JSON of --connection_credential , --connector_configuration and --params from a file in bq mk and bq update . When the value of one of these flags is the name of a file, the
JSON is read from that file, which keeps credentials off the command line. Changed the version_info prompt of bq mk --transfer_config , bq update --transfer_config --update_credentials and scheduled bq query to hide the value that is entered on a terminal. Changed the files that --apilog creates so that only their owner can read
and write them.
- **[Cloud Backup DR]**: Added backup-labels property to --backup-rule , --add-backup-rule , and --backup-rules-from-file in gcloud backup-dr backup-plans create and gcloud backup-dr backup-plans update .
- **[Cloud Bigtable]**: Added support for --deletion-protection , --enable-automated-backup , --automated-backup-retention-period , and --automated-backup-locations flags to gcloud bigtable instances tables restore to allow customizing
properties on the restored table. Rebuilt cbt (1.25.13).
- **[Cloud Bigtable Emulator]**: Rebuilt Cloud Bigtable Emulator ( cbtemulator ) with updated dependencies
and updated Mutation.MergeToCell.input validation to require bytes_value .
- **[Cloud Build]**: Added --worker-ranked-machine-series flag to gcloud builds worker-pools create and gcloud builds worker-pools update to prioritize machine series when provisioning workers. Added --clear-worker-ranked-machine-series flag to gcloud builds worker-pools update to clear the configured ranked machine
series list. Added support for non-default universes to gcloud builds .
- **[Cloud Dataflow]**: Promoted --cloud-build-worker-pool flag of gcloud dataflow flex-template
build to GA.
- **[Cloud Filestore]**: Added gcloud beta filestore volume-pools and gcloud beta filestore volume-pools volumes command groups, which are used
to create and manage Filestore volume pools and volumes.
- **[Cloud Run]**: Fixed an issue where console links printed by gcloud run jobs and gcloud run worker-pools commands ignored the configured core/universe_domain property.
- **[Cloud Spanner Emulator]**: Updated Cloud Spanner emulator to v1.5.61. For more information, see https://github.com/GoogleCloudPlatform/cloud-spanner-emulator . [Doc](https://github.com/GoogleCloudPlatform/cloud-spanner-emulator)
- **[Cloud Storage]**: Fixed gcloud storage cp and gcloud storage mv with --preserve-symlinks so downloads traversing symlinks inside the destination directory are
skipped and leaf destination symlinks are replaced rather than followed. Fixed gcloud storage rsync handling of existing object and file names that
contain line breaks or # . Fixed local destination path normalization and directory containment checks
in gcloud storage rsync , gcloud storage cp , and gcloud storage mv when
downloading cloud objects. Fixed writing through pre-existing destination symlinks instead of rejecting
them. Fixed an issue where resuming an interrupted gcloud storage upload with a
different --storage-class reused the previous upload session or completed
temporary components instead of starting a new upload with the requested
storage class. Fixed gcloud storage rsync failing with Invalid argument on Windows
when storage/convert_incompatible_windows_path_characters is disabled. Updated gsutil component to 5.39.
- **[Cluster Director]**: Added a warning to gcloud cluster-director clusters create and gcloud cluster-director clusters update when cluster nodes would use a
service account with over-privileged project roles, such as the Compute
Engine default service account with roles/editor . Added a warning to gcloud beta cluster-director clusters create and gcloud beta cluster-director clusters update when cluster nodes would use
a service account with over-privileged project roles, such as the Compute
Engine default service account with roles/editor .
- **[Compute Engine]**: Fixed an issue where gcloud compute disks snapshot ignored --guest-flush for regional disks in beta and GA. Fixed an issue where gcloud compute target-https-proxies create and gcloud compute target-https-proxies update with --certificate-manager-certificates ignored core/universe_domain when api_endpoint_overrides/certificatemanager was unset. Promoted --connection-preference flag of gcloud compute network-attachments update to beta and GA to support
changing the connection preference of a network attachment from ACCEPT_AUTOMATIC to ACCEPT_MANUAL .
- **[Device Run]**: Promoted gcloud device-run sessions submit xctest to beta. Increased the maximum --xctest-timeout for gcloud device-run sessions
submit xctest from 1h to 3h . Added --performance-metrics and --performance-metrics-target-package flags to gcloud beta device-run sessions submit instrumentation to collect
application performance metrics during test execution.
- **[Kubernetes Engine]**: Added --target-node-version flag to gcloud beta container clusters create and gcloud beta container clusters create-auto , and --target-node-version and --clear-target-node-version flags to gcloud beta container clusters update , to set or clear the declarative
target node version of a cluster.
- **[Model Armor]**: Added --data-residency-compliant and --no-data-residency-compliant flags
to gcloud model-armor floorsettings update to configure data residency
compliance on Model Armor floor settings.
- **[Network Management]**: Added --destination-cloud-run-revision flag to gcloud network-management connectivity-tests create and update , and --clear-destination-cloud-run-revision flag to update , to support
Cloud Run worker pool revisions as destination endpoints.
- **[Orchestration Pipelines]**: Added --params flag to gcloud beta orchestration-pipelines trigger command to pass dynamic parameters to the pipeline for the triggered run. Added runner and Cloud Composer Airflow version compatibility checks to gcloud beta orchestration-pipelines validate and gcloud beta orchestration-pipelines deploy .
- **[Transfer]**: Updated gcloud transfer agents install so that an agent installed with --mount-directories limits transfer jobs to the mounted paths. The command
now mounts the directories, the logs directory (default /tmp ), and the
credentials file (read-only) below /transfer_root in the agent container,
and always passes --enable-mount-directory to the agent. The mounted logs
directory remains read-write and the credentials file remains readable to
transfer jobs. Paths in transfer jobs do not change. To apply this change to
an existing agent, install the agent again. Updated gcloud transfer agents install to report an error when --mount-directories is specified and a path to mount is empty, contains a
colon ( : ), resolves to the root of the filesystem, or cannot have its
symbolic links resolved, or when a symbolic link affects mounting the
credentials file read-only inside a writable mount. Relative paths in --mount-directories are now resolved against the current working
directory. Fixed an issue in gcloud transfer agents install where agent logs were not
written to the directory specified by --logs-directory when --mount-directories was also specified. Subscribe to these release notes at https://groups.google.com/forum/#!forum/google-cloud-sdk-announce . [Doc](https://groups.google.com/forum/#!forum/google-cloud-sdk-announce)

### Cloud SQL for SQL Server
- **[Feature]**: Cloud SQL for SQL Server now supports Microsoft Distributed Transaction Coordinator (MSDTC) ( GA ). MSDTC coordinates transactions that span more than one SQL Server instance or resource manager . With MSDTC, a transaction performs either a commit or a rollback statement on every participant. When you enable MSDTC on your Cloud SQL instances, you can run the following
types of distributed transactions: Linked server transactions . A transaction that starts on one
Cloud SQL instance and changes data on another Cloud SQL instance through a linked server , for example using a BEGIN DISTRIBUTED TRANSACTION T-SQL statement. Client-coordinated transactions . A Windows application that uses either
of the following to enlist connections to more than one Cloud SQL instance
in one transaction. MSDTC on the client computer coordinates the transaction: The .NET Framework System.Transactions namespace, for example, TransactionScope Open Database Connectivity (ODBC) Java XA transactions . A Java application uses the Microsoft JDBC Driver for SQL Server and the XA protocol to run a transaction across more than one resource manager. The .NET Framework System.Transactions namespace, for example, TransactionScope Open Database Connectivity (ODBC) For more information about how MSDTC works in Cloud SQL, see About MSDTC . [Doc](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ms684146(v=vs.85)) [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transactions-transact-sql?view=sql-server-ver17) [Doc](https://learn.microsoft.com/en-us/dotnet/framework/data/transactions/implementing-a-resource-manager) [Doc](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/commit-transaction-transact-sql?view=sql-server-ver17) [Doc](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/rollback-transaction-transact-sql?view=sql-server-ver17) [Doc](https://docs.cloud.google.com/sql/docs/sqlserver/linked-servers) [Doc](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/begin-distributed-transaction-transact-sql?view=sql-server-ver17) [Doc](https://learn.microsoft.com/en-us/sql/relational-databases/clr-integration-data-access-transactions/using-system-transactions?view=sql-server-ver17&tabs=csharp) [Doc](https://en.wikipedia.org/wiki/Open_Database_Connectivity) [Doc](https://learn.microsoft.com/en-us/sql/connect/jdbc/microsoft-jdbc-driver-for-sql-server?view=sql-server-ver17) [Doc](https://learn.microsoft.com/en-us/sql/connect/jdbc/understanding-xa-transactions?view=sql-server-ver17) [Doc](https://docs.cloud.google.com/sql/docs/sqlserver/about-msdtc)

### Cloud Scheduler
- **[Deprecated]**: Cloud Scheduler is deprecating a legacy authentication method used by some jobs
that target Pub/Sub. Starting January 19, 2027, Cloud Scheduler will authenticate
to Pub/Sub only by using the Cloud Scheduler service agent. This change takes
effect gradually across regions. If your service agent already has the Cloud Scheduler Service Agent role
( roles/cloudscheduler.serviceAgent ), no action is required. For more information,
see Cloud Scheduler deprecations . [Doc](https://docs.cloud.google.com/scheduler/docs/deprecations#legacy-pubsub-auth)

### Compute Engine
- **[Feature]**: Generally available : High performance networking (HPN) toolkit
distributes Google-qualified Cloud RDMA kernel drivers and rdma-core user-space packages across supported Linux distributions (Ubuntu LTS, Debian,
Rocky Linux, and RHEL) on Compute Engine instances, including coexistence mode
with NVIDIA DOCA-OFED on multi-NIC GPU instances. For more information, see Install HPN toolkit for Cloud RDMA drivers and Using the IRDMA Cloud RDMA driver . [Doc](https://docs.cloud.google.com/compute/docs/networking/install-hpn-toolkit) [Doc](https://docs.cloud.google.com/compute/docs/networking/using-irdma)

### Container Optimized OS
- **[Change]**: Backported more kernel commits for Vera.
- **[Change]**: Updated the Linux kernel to v6.18.67.
- **[Feature]**: Added support for loading the arm_smmuv3_pmu module.
- **[Fixed]**: Added support for NVIDIA driver v595.112.13.
- **[Fixed]**: Added the vm.migrate_batch_max kernel sysctl to configure page migration batch size.
- **[Fixed]**: Backported google-guest-agent 20261204.00 security fixes.
- **[Fixed]**: Backported guest-agent 20261204.00 security fixes.
- **[Fixed]**: Fixed Docker image pull failures for kaniko/sparse layers.
- **[Fixed]**: Pre-configure Docker bridge IP 169.254.123.1/24 on GKE COS.
- **[Fixed]**: Upgraded app-arch/unzip to v6.0_p31-r1.
- **[Fixed]**: Upgraded app-containers/docker-credential-helpers to v0.9.13.
- **[Fixed]**: Upgraded app-shells/dash to v0.5.13.6-r1.
- **[Fixed]**: Upgraded dev-libs/libyaml to v0.2.7.
- **[Fixed]**: Upgraded dev-libs/xxhash to v0.8.4.
- **[Security]**: Fixed CVE-2025-15367, CVE-2026-4360, CVE-2026-4786 in dev-lang/python.
- **[Security]**: Fixed CVE-2025-54410 in docker-credential-gcr.
- **[Security]**: Fixed CVE-2026-106586 in net-misc/openssh.
- **[Security]**: Fixed CVE-2026-10722 in docker.
- **[Security]**: Fixed CVE-2026-128085 in containerd.
- **[Security]**: Fixed CVE-2026-128085 in cri-tools.
- **[Security]**: Fixed CVE-2026-128085 in google-osconfig-agent.
- **[Security]**: Fixed CVE-2026-128085 in guest-agent.
- **[Security]**: Fixed CVE-2026-128085 in node-problem-detector.
- **[Security]**: Fixed CVE-2026-128085, CVE-2025-11065 in kubernetes.
- **[Security]**: Fixed CVE-2026-16599 in net-misc/wget.
- **[Security]**: Fixed CVE-2026-49835, CVE-2026-128085, CVE-2026-49834 in docker.
- **[Security]**: Fixed CVE-2026-61801 in runc.
- **[Security]**: Fixed CVE-2026-6791, CVE-2026-86805, CVE-2026-8674 in sys-libs/glibc.
- **[Security]**: Fixed CVE-2026-69248 in dev-python/cryptography.
- **[Security]**: Fixed CVE-2026-81870 in cri-tools.
- **[Security]**: Fixed CVE-2026-81870 in kubernetes.
- **[Security]**: Fixed CVE-2026-95838, CVE-2026-53495, CVE-2026-61801, CVE-2026-53493 in google-osconfig-agent.
- **[Change]**: Runtime sysctl changes: Added: vm.migrate_batch_max: 512 Added: vm.migrate_batch_max: 512
- **[Change]**: Updated the Linux kernel to v6.12.121.
- **[Fixed]**: Added support for NVIDIA driver v580.196.07.
- **[Fixed]**: Added support for NVIDIA driver v580.196.11.
- **[Fixed]**: Added support for NVIDIA driver v595.112.07.
- **[Fixed]**: Added support for NVIDIA driver v595.112.13.
- **[Fixed]**: Added the vm.migrate_batch_max kernel sysctl to configure page migration batch size.
- **[Fixed]**: Backported google-guest-agent 20261204.00 security fixes.
- **[Fixed]**: Backported guest-agent 20261204.00 security fixes.
- **[Fixed]**: Upgraded app-arch/lz4 to v1.11.1.
- **[Fixed]**: Upgraded app-arch/unzip to v6.0_p31-r1.
- **[Fixed]**: Upgraded app-misc/ca-certificates to v20260816.3.131.1-r1.
- **[Fixed]**: Upgraded app-shells/dash to v0.5.13.6-r1.
- **[Fixed]**: Upgraded net-libs/libtirpc to v1.3.8.
- **[Fixed]**: Upgraded sys-libs/libxcrypt to v4.4.38-r1.
- **[Fixed]**: Upgraded sys-libs/zlib to v1.4.
- **[Security]**: Fixed CVE-2025-15366 in dev-lang/python.
- **[Security]**: Fixed CVE-2025-54410, CVE-2026-81870, CVE-2026-128085 in cri-tools.
- **[Security]**: Fixed CVE-2026-128085 in cos-extensions.
- **[Security]**: Fixed CVE-2026-128085 in google-osconfig-agent.
- **[Security]**: Fixed CVE-2026-128085 in node-problem-detector.
- **[Security]**: Fixed CVE-2026-39882 in docker.
- **[Security]**: Fixed CVE-2026-39882, CVE-2026-81870, CVE-2026-10722 in containerd.
- **[Security]**: Fixed CVE-2026-42250 in app-arch/bzip2.
- **[Security]**: Fixed CVE-2026-61801 in runc.
- **[Security]**: Fixed CVE-2026-61801, CVE-2026-128085 in containerd.
- **[Security]**: Fixed CVE-2026-6791, CVE-2026-19542 in sys-libs/glibc.
- **[Security]**: Fixed CVE-2026-81870 in google-osconfig-agent.
- **[Security]**: Fixed CVE-2026-81870 in kubernetes.
- **[Security]**: Fixed CVE-2026-81870, CVE-2026-128085 in guest-agent.
- **[Security]**: Fixed CVE-2026-86805 in sys-libs/glibc.
- **[Change]**: Runtime sysctl changes: Added: vm.migrate_batch_max: 512 Added: vm.migrate_batch_max: 512
- **[Change]**: Fixed container creation failure when publishing ports without specifying an explicit host port.
- **[Change]**: Updated the Linux kernel to v6.6.164.
- **[Fixed]**: Added the vm.migrate_batch_max kernel sysctl to configure page migration batch size.
- **[Fixed]**: Backported google-guest-agent 20261204.00 security fixes.
- **[Fixed]**: Backported guest-agent 20261204.00 security fixes.
- **[Fixed]**: Upgraded app-arch/unzip to v6.0_p31-r1.
- **[Fixed]**: Upgraded app-shells/dash to v0.5.13.6-r1.
- **[Fixed]**: Upgraded dev-libs/libyaml to v0.2.7.
- **[Fixed]**: Upgraded sys-fs/mdadm to v4.6-r1.
- **[Fixed]**: Upgraded sys-libs/zlib to v1.4.
- **[Security]**: Fixed CVE-2025-54410 in docker-credential-gcr.
- **[Security]**: Fixed CVE-2025-54410, CVE-2026-81870, CVE-2026-128085 in cri-tools.
- **[Security]**: Fixed CVE-2025-8869 in dev-python/ensurepip-pip.
- **[Security]**: Fixed CVE-2026-106582 in net-misc/openssh.
- **[Security]**: Fixed CVE-2026-128085 in google-guest-agent.
- **[Security]**: Fixed CVE-2026-128085 in guest-agent.
- **[Security]**: Fixed CVE-2026-128085 in node-problem-detector.
- **[Security]**: Fixed CVE-2026-128085, CVE-2026-81870 in containerd.
- **[Security]**: Fixed CVE-2026-42250 in app-arch/bzip2.
- **[Security]**: Fixed CVE-2026-49834, CVE-2026-128085 in docker.
- **[Security]**: Fixed CVE-2026-54872 in dev-libs/openssl.
- **[Security]**: Fixed CVE-2026-59890 in dev-python/ensurepip-setuptools.
- **[Security]**: Fixed CVE-2026-61801 in google-osconfig-agent.
- **[Security]**: Fixed CVE-2026-61801 in runc.
- **[Security]**: Fixed CVE-2026-61801, CVE-2026-39882 in containerd.
- **[Security]**: Fixed CVE-2026-6357, CVE-2026-3219 in dev-python/ensurepip-pip.
- **[Security]**: Fixed CVE-2026-6791 in sys-libs/glibc.
- **[Security]**: Fixed CVE-2026-81870 in kubernetes.
- **[Change]**: Runtime sysctl changes: Added: vm.migrate_batch_max: 512 Added: vm.migrate_batch_max: 512
- **[Security]**: Upgraded docker Go dependencies to fix CVE-2026-54787, CVE-2026-81870.
- **[Change]**: Backported more kernel commits for Vera.
- **[Fixed]**: Added the vm.migrate_batch_max kernel sysctl to configure page migration batch size.
- **[Breaking]**: Disabled AF_ALG in the Linux kernel. This is a breaking change for programs which used the AF_ALG interface to access the kernel's cryptography API. It is recommended that those programs migrate to using userspace cryptography APIs instead.
- **[Fixed]**: Pre-configure Docker bridge IP 169.254.123.1/24 on GKE COS.
- **[Fixed]**: Upgraded app-arch/unzip to v6.0_p31-r1.
- **[Fixed]**: Upgraded app-shells/dash to v0.5.13.6-r1.
- **[Fixed]**: Upgraded dev-libs/libyaml to v0.2.7.
- **[Fixed]**: Upgraded google-guest-agent to v20261204.00.
- **[Fixed]**: Upgraded guest-agent to v20261204.00.
- **[Fixed]**: Upgraded sys-fs/cryptsetup to v2.8.9 and disabled AF_ALG kernel crypto usage.
- **[Security]**: Fixed CVE-2025-54410 in docker-credential-gcr.
- **[Security]**: Fixed CVE-2026-128085 in containerd.
- **[Security]**: Fixed CVE-2026-128085 in cos-extensions.
- **[Security]**: Fixed CVE-2026-128085 in cri-tools.
- **[Security]**: Fixed CVE-2026-128085 in docker.
- **[Security]**: Fixed CVE-2026-128085 in node-problem-detector.
- **[Security]**: Fixed CVE-2026-128085, CVE-2025-11065 in kubernetes.
- **[Security]**: Fixed CVE-2026-18654 in app-admin/awscli.
- **[Security]**: Fixed CVE-2026-19542 in sys-libs/glibc.
- **[Security]**: Fixed CVE-2026-61801 in google-osconfig-agent.
- **[Security]**: Fixed CVE-2026-61801 in runc.
- **[Security]**: Fixed CVE-2026-69248 in dev-python/cryptography.
- **[Security]**: Fixed CVE-2026-81870 in cri-tools.
- **[Security]**: Fixed CVE-2026-81870 in kubernetes.
- **[Security]**: Fixed CVE-2026-95838, CVE-2026-53495, CVE-2026-53493, CVE-2026-128085 in google-osconfig-agent.
- **[Change]**: Runtime sysctl changes: Added: vm.migrate_batch_max: 512 Added: vm.migrate_batch_max: 512
- **[Change]**: Updated the Linux kernel to v6.12.121.
- **[Fixed]**: Added the vm.migrate_batch_max kernel sysctl to configure page migration batch size.
- **[Fixed]**: Backported google-guest-agent 20261204.00 security fixes.
- **[Fixed]**: Backported guest-agent 20261204.00 security fixes.
- **[Security]**: Fixed CVE-2025-0838 in dev-cpp/abseil-cpp.
- **[Security]**: Fixed CVE-2025-54410 in docker-credential-gcr.
- **[Security]**: Fixed CVE-2026-128085 in cos-extensions.
- **[Security]**: Fixed CVE-2026-128085 in cri-tools.
- **[Security]**: Fixed CVE-2026-128085 in node-problem-detector.
- **[Security]**: Fixed CVE-2026-13769 in app-admin/awscli.
- **[Security]**: Fixed CVE-2026-42250 in app-arch/bzip2.
- **[Security]**: Fixed CVE-2026-61801 in runc.
- **[Security]**: Fixed CVE-2026-6357 in dev-python/ensurepip-pip.
- **[Security]**: Fixed CVE-2026-6791 in sys-libs/glibc.
- **[Security]**: Fixed CVE-2026-73281, CVE-2026-106552 in net-misc/openssh.
- **[Security]**: Fixed CVE-2026-81870 in cri-tools.
- **[Security]**: Fixed CVE-2026-81870 in kubernetes.
- **[Security]**: Fixed CVE-2026-95838, CVE-2026-53493, CVE-2026-128085, CVE-2026-45571, CVE-2026-61801 in google-osconfig-agent.
- **[Change]**: Runtime sysctl changes: Added: vm.migrate_batch_max: 512 Changed: net.ipv4.udp_mem: 188034   250714  376068 -> 188034    250715  376068 Added: vm.migrate_batch_max: 512 Changed: net.ipv4.udp_mem: 188034   250714  376068 -> 188034    250715  376068

### Gemini Enterprise
- **[Feature]**: Gemini: Google Antigravity for Gemini Team and Google Workspace Google Antigravity is available for Gemini Team Standard and Premium plans and
eligible Google Workspace plans: Admin controls : You can manage Antigravity access in the Google Admin console and configure security,
feature, and model policies in the Gemini admin console . Access is turned on
by default unless an administrator turned it off. Quotas and prepaid credits : Gemini Team plans include per-user weekly
usage quotas with optional pooled pay-as-you-go prepaid credits. Eligible
Google Workspace plans use pooled prepaid credits. For setup, eligibility, and billing details, see Set up and manage Google Antigravity . [Doc](https://admin.google.com) [Doc](https://gemini.admin.google.com) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/manage-antigravity)

### Gemini Enterprise Agent Platform
- **[Feature]**: Decisions API and Gemini Decision 2 (Preview) The Decisions API and Gemini Decision 2 ( gemini-decision-2 ) are available in Preview on the Gemini
platform. The Decisions API provides a single-pass interface for high-throughput
classification, routing, gating, and rubric-scoring workloads: Typed question batching with zero output tokens : Evaluates 1 to 1,000
named yes-or-no ( noul ), multiple-choice ( choice ), and rubric-scored
( score ) questions against shared text, image, audio, video, and PDF
document input in a single prefill pass. Supports 2 to 255 options or
ordered levels and returns calibrated probabilities and confidence values
with 0 generated output tokens. Endpoints, SDKs, and governance : Available on the global , us ( aiplatform.us.rep.googleapis.com ), and eu ( aiplatform.eu.rep.googleapis.com ) endpoints ( v1 and v1beta1 ) with
Standard PayGo on shared capacity and Priority PayGo. Accessible through
REST and the Google Gen AI SDK ( 3.2.0 or later) using decisions.create in Python, TypeScript, and JavaScript. Supports VPC Service Controls, Cloud
Audit Logs Data Access audit logging, and synchronous input safety filtering
through prompt_feedback . Typed question batching with zero output tokens : Evaluates 1 to 1,000
named yes-or-no ( noul ), multiple-choice ( choice ), and rubric-scored
( score ) questions against shared text, image, audio, video, and PDF
document input in a single prefill pass. Supports 2 to 255 options or
ordered levels and returns calibrated probabilities and confidence values
with 0 generated output tokens. Endpoints, SDKs, and governance : Available on the global , us ( aiplatform.us.rep.googleapis.com ), and eu ( aiplatform.eu.rep.googleapis.com ) endpoints ( v1 and v1beta1 ) with
Standard PayGo on shared capacity and Priority PayGo. Accessible through
REST and the Google Gen AI SDK ( 3.2.0 or later) using decisions.create in Python, TypeScript, and JavaScript. Supports VPC Service Controls, Cloud
Audit Logs Data Access audit logging, and synchronous input safety filtering
through prompt_feedback . To get started with gemini-decision-2 , see the Decisions API overview , Evaluate structured decisions with the Decisions API ,
and Gemini Decision 2 . [Doc](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions) [Doc](https://docs.cloud.google.com/gemini/platform/models/gemini/decision) [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions/developer-guide)
- **[Feature]**: Preview : Use
environment-based agent evaluation in Harbor sandboxes to test agents on
multi-step tasks (such as shell, file, skill, and coding tasks) inside isolated
containers in your Google Cloud project. Evaluation runs grade both
deterministic verifier outcomes and execution trajectories, and you can
optionally score coding tasks with the coding_quality_v1 metric. Environment-based evaluation is available through the v1beta1 REST API
and Google Cloud console, with dataset import in the agentplatform module of google-cloud-aiplatform 2.11.0 and later. Preview runs use the antigravity-cli harness, a regional endpoint ( global isn't supported), and a
run-as service account that you manage. End-to-end customer-managed encryption
keys (CMEK) and VPC Service Controls aren't supported. For more information, see Evaluate agents in Harbor sandboxes . [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/rubric-metric-details#coding-quality) [Doc](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-harbor)

### Google Distributed Cloud (software only) for VMware
- **[Announcement]**: Google Distributed Cloud (software only) for VMware 1.36.400-gke.397 is now available
for download. To upgrade, see Upgrade clusters .
Google Distributed Cloud 1.36.400-gke.397 runs on Kubernetes v1.36.8-gke.200. If you use a third-party storage vendor, check the listing of our
previously-qualified storage partners . After a release, it takes approximately 7 to 14 days for the version to become
available for use with GKE On-Prem API clients: the Google Cloud console, the
gcloud CLI, and Terraform. [Doc](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/vmware/docs/how-to/upgrading.md) [Doc](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage)
- **[Feature]**: The following changes were added in 1.36.400-gke.397: Upgraded containerd from version 2.2 to 2.3.
- **[Fixed]**: The following issues were fixed in 1.36.400-gke.397: Fixed vulnerabilities listed in Vulnerability fixes . Fixed an issue where the toolbox debugging command ( sudo toolbox ) was
unavailable on Ubuntu nodes. For more information, see Debugging node issues . Fixed an issue where upgrading an advanced cluster that was previously updated
from a non-advanced cluster caused kube-apiserver to kubelet proxy
requests to fail with 403 Forbidden due to a missing system:kube-apiserver-admin ClusterRoleBinding . [Doc](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/vmware/docs/vulnerabilities) [Doc](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/vmware/docs/troubleshooting/toolbox)

### Google Distributed Cloud (software only) for bare metal
- **[Announcement]**: Google Distributed Cloud (software only) for bare metal 1.36.400-gke.397 is now available for
download. To upgrade, see Upgrade clusters .
Google Distributed Cloud for bare metal
1.36.400-gke.397 runs on Kubernetes v1.36.8-gke.200. After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform. If you use a third-party storage vendor, check the listing of our
previously-qualified storage partners . [Doc](how-to/upgrade) [Doc](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage)
- **[Feature]**: The following changes were added in 1.36.400-gke.397: Updated containerd registry hosts configuration so that GCR image pull
token rotation no longer restarts containerd when registry mirrors or
node-level private registries are configured, and registry mirrors are tried
in the specified order. Upgraded containerd from version 2.2 to 2.3. Updated the etcd-defrag , csi-snapshot-controller , and localpv-provisioner components in the kube-system namespace to set CPU
and memory requests and memory limits in all cluster profiles.
- **[Fixed]**: The following issues were fixed in 1.36.400-gke.397: Fixed vulnerabilities listed in Vulnerability fixes . Fixed an issue where machine-init timed out and retried in a loop,
primarily on Red Hat Enterprise Linux (RHEL) and Rocky Linux worker nodes,
by increasing the SELinux policy reload check timeout from 30 to 120
seconds. Fixed an issue where bmctl nodeagent rotate-credentials failed for clusters
in custom namespaces even when the --namespace flag was specified, and
added --namespace support to bmctl nodeagent deploy . [Doc](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities)

### Google Kubernetes Engine
- **[Issue]**: In GKE 1.37 clusters, multi-packet TCP traffic forwarded off Container-Optimized
OS nodes running versions 1.37.1-gke.3011000 through 1.37.3-gke.1214000 on
third-generation or newer gVNIC machine families might be silently dropped due
to corrupted checksums. Workloads are exposed only when all of the following conditions apply: Node version and OS: Container-Optimized OS nodes running GKE version
1.37.1-gke.3011000 through 1.37.3-gke.1214000. Machine family: Third-generation or newer non-bare-metal gVNIC machine
families that support hardware Generic Receive Offload, including C3, C3D, C4,
C4A, C4D, N4, N4A, N4D, M4, H3, H4D, A3, A4, A4X, G4, Z3, and IO-offloaded TPU
node pools (such as TPU v5p, v6e, and 7x). Older machine families are not
affected. Traffic path: Multi-packet TCP traffic arrives on a node's primary network
interface ( eth0 ) and is forwarded by that node to a Pod on another node.
This includes passthrough LoadBalancer Services and NodePort Services with externalTrafficPolicy: Cluster , legacy Instance Group Ingress, and custom
node-level forwarding. Traffic delivered to a Pod on the same node is not
affected. If you observe traffic stalls and meet all of these conditions, you might be
affected. On Standard nodes, you can confirm exposure by checking that ethtool
-i eth0 reports driver: gve and ethtool -k eth0 reports rx-gro-hw: on . To resolve or mitigate the issue: Upgrade to a fixed version: Manually
upgrade your control
plane (if needed) and affected node pools to version 1.37.3-gke.1303000 or
later. Disable hardware GRO on affected Standard nodes: Run ethtool -K eth0
rx-gro-hw off on affected nodes. To apply this automatically to existing and
newly created nodes, deploy a
DaemonSet targeting affected nodes with hostNetwork: true and the NET_ADMIN capability. Remove the DaemonSet after upgrading to a fixed version. Automatic upgrades to affected versions have been disabled. For new cluster
creations in the Rapid channel, manually specify version 1.37.3-gke.1303000 or
later. [Doc](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/upgrading-a-cluster) [Doc](https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/automatically-bootstrapping-gke-nodes-with-daemonsets)
- **[Issue]**: On high-vCPU nodes, such as 180+ vCPU TPU or GPU machine types like ct6e-standard-4t , tpu7x-standard-4t , and a3-ultragpu-8g , certain Go-based
containers in the gcsfusecsi-node and pdcsi-node DaemonSets don't cap GOMAXPROCS . Because the Go runtime scales its baseline memory with the host
vCPU count, especially when transparent hugepages (THP) are set to always ,
these containers can exceed their memory limits and restart repeatedly with the OOMKilled status: Cloud Storage FUSE CSI driver ( gcs-fuse-csi-driver and csi-driver-registrar ): while these containers restart, new Pods that mount
Cloud Storage FUSE volumes might fail to start with FailedMount ( connection
refused or EOF ) errors. Already-mounted volumes aren't affected. Compute Engine Persistent Disk CSI driver ( pdcsi-metrics-collector ): volume operations aren't affected, but node-level disk metrics collection
might be interrupted while the container restarts. To fix the issue, upgrade your cluster control plane to a fixed version: 1.37: 1.37.2-gke.1325000 or later (fixes both drivers) 1.36: 1.36.6-gke.1258000 or later (Cloud Storage FUSE CSI driver) and
1.36.6-gke.1558000 or later (Persistent Disk CSI driver) If you can't upgrade immediately on a Standard cluster, you can apply temporary
Pod-level workarounds: resize container memory limits in place using the pods/resize subresource in GKE version 1.33 or later, or inject GOMAXPROCS=2 with a MutatingAdmissionPolicy in GKE version 1.36 or later. On Autopilot
clusters, upgrade the control plane, or contact Cloud Customer Care . For more information, see GKE known issues . [Doc](https://docs.cloud.google.com/kubernetes-engine/docs/getting-support) [Doc](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/known-issues#csi-node-oomkilled-high-vcpu)

### Network Intelligence Center
- **[Feature]**: Connectivity Tests supports Cloud Run worker pools as both
source and destination endpoints. For more information, see Test from a Cloud Run service or worker pool to a destination and Test to a Cloud Run worker pool . [Doc](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/how-to/running-connectivity-tests#testing-cr) [Doc](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/how-to/running-connectivity-tests#test-to-worker-pool)

### Spanner
- **[Feature]**: Spanner Graph algorithms are
generally available
( GA ). You can invoke
built-in graph algorithms in Spanner Graph queries for use cases such as fraud
detection, entity resolution, and recommendations. You can save algorithm output
to Cloud Storage or Spanner. [Doc](https://docs.cloud.google.com/spanner/docs/graph/graph-algorithms-overview) [Doc](https://cloud.google.com/products#product-launch-stages)
