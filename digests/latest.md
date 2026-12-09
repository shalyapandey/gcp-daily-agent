# ☁️ Google Cloud Daily Briefing — December 09, 2026

## ⚡ Executive Summary
Found 9 updates across Google Cloud in the past 24 hours.

## 🛠️ Release Notes
### BigQuery
- **[Feature]**: You can now use stream-to-table joins in continuous queries to analyze data from live event streams against slowly changing dimension tables
without building lookup caches or restarting queries when data changes. Additionally, you can now use the UNION ALL statement in a single continuous
query to combine multiple TUMBLE aggregation outputs , even when
the grouping keys or aggregate functions are different. Both of these features are in Preview . [Doc](https://docs.cloud.google.com/bigquery/docs/continuous-query-stream-to-table-joins) [Doc](https://docs.cloud.google.com/bigquery/docs/window-aggregations) [Doc](https://cloud.google.com/products#product-launch-stages)
- **[Feature]**: Format-preserving encryption (FPE) functions are now available in BigQuery. These functions enable you to encrypt and decrypt
data while preserving its original format, which is particularly useful for
structured data such as credit card numbers, Social Security numbers (SSNs), and
customer IDs. For more information, see FPE concepts . The FPE functions are generally available (GA). [Doc](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/fpe_functions) [Doc](https://docs.cloud.google.com/bigquery/docs/fpe-concepts) [Doc](https://cloud.google.com/products#product-launch-stages)
- **[Feature]**: You can pass BYTES values to the BIT_AND , BIT_OR , and BIT_XOR bitwise aggregate functions. This feature is generally available (GA). [Doc](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#bit_and) [Doc](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#bit_or) [Doc](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#bit_xor) [Doc](https://cloud.google.com/products#product-launch-stages)

### Cloud Workstations
- **[Feature]**: Cloud Workstations supports the Disable Creation of Public Workstation
Clusters ( constraints/workstations.managed.disablePublicClusters ) managed
organization policy constraint in general availability .
When enforced, this constraint prevents the creation of workstation clusters
that use a public gateway. For more information, see Configure VPC Service Controls and private clusters and Organization policy constraints . [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/workstations/docs/configure-vpc-service-controls-private-clusters#create_a_private_cluster) [Doc](https://docs.cloud.google.com/organization-policy/reference/org-policy-constraints)

### Gemini Enterprise
- **[Feature]**: Gemini Enterprise: Add skills to a Gemini Agent step in Workflow Builder You can add existing skills or create new skills for a Gemini Agent step in
Workflow Builder from the configuration pane, or ask the assistant in the chat
field to add an existing skill. For more information, see Add skills to a Gemini Agent
step . [Doc](https://docs.cloud.google.com/gemini/enterprise/docs/workflow-builder/create-workflows#add-skills)
- **[Feature]**: Gemini: Gemini Team Standard and Premium plans The Gemini Team Standard and Premium plans are generally available for small
businesses, startups, and teams of 1-200 users. Gemini is an AI agent that
plans and completes multistep work across your files and connectors. To get started, sign up online or buy the Standard plan through Google sales or a partner .
Standard includes a 30-day free trial for up to five users, and Premium is
available only through online sign-up as a paid subscription. For eligibility
and steps, see Sign up for Gemini Team . Supported surfaces Gemini Team is available on the following surfaces: Gemini on web : Access tasks,
scheduled tasks, skills, plugins, connectors, projects, memory, and Gemini
Notebook for business. Gemini on mobile : Run and
schedule tasks, use skills, plugins, and connectors, receive task
notifications, and use voice input and text-to-speech. For more information, see Feature availability by surface For users The following features are available to users. Feature links open the Gemini on
web documentation: Tasks : Run multistep
tasks and preview and download outputs . Scheduled tasks :
Automate recurring work from hourly to yearly. Skills : Save reusable
instructions so Gemini follows your team's steps and formats. Plugins : Install bundled
skills and connectors for a role or product. Connectors : Connect Google and third-party apps such as Google Drive, Gmail, Slack, Jira, and Salesforce. Models : Choose from Google
models or admin-enabled partner models such as Claude. Projects : Organize
related tasks with shared files. Memory : Save
your preferences and working context across tasks. Gemini Notebook for business :
Ground answers in your sources with inline citations and generate reports,
slides, and audio or video overviews. For administrators Manage Gemini in the Gemini admin console and the Google Admin console
( Administrator guide ): Team and licenses :
Invite users, assign licenses and roles, and manage groups. Analytics : Monitor
adoption, retention, and usage, and export reports as CSV files. Connectors : Set
up Google and third-party connectors and manage tool access. Custom Model Context Protocol (MCP) servers :
Register custom MCP servers. Feature and model controls :
Manage memory, skills, Google and partner models, and sharing settings. Agent governance :
Inspect, suspend, or delete user-owned agents and manage coworker agent
access. Skill governance :
Inspect, disable, or delete organization skills. Plugin management :
Choose which plugins your organization can use. Billing : Manage
subscriptions, prepaid credits, payment methods, and invoices. Quotas : Manage weekly
usage quotas (pooled or unpooled, depending on your subscription) and
pay-as-you-go usage above quota for online billing accounts. Security and governance : Use
built-in isolated task environments, Agent Gateway, Model Armor safety
screening, and data storage protections . Support : Search help
articles and start an AI support chat in the Gemini admin console. For more details, see the Gemini Team overview and Get started . [Doc](https://enterprise.gemini.google.com/signup/gemini_team) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/sign-up#buy-through-sales) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/sign-up) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/web) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/mobile) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/user#feature-availability) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/web/run-tasks) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/web/work-with-outputs) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/web/scheduled-tasks) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/web/use-skills) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/web/plugins) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/connectors) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/web/customize-connectors) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/models) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/web/create-projects) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/web/personalize-memory) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/notebook) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/assign-licenses) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/view-analytics) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/manage-connectors) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/custom-mcp-server) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/control-features-and-sharing) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/govern-agents) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/govern-skills) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/manage-plugins) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/how-billing-works) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/quotas) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/security) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/security-and-data) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/get-support) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/team/get-started)
- **[Feature]**: Gemini: Gemini Enterprise Standard, Plus, and Pay-as-you-go plans The new version of the Gemini Enterprise Standard, Plus, and Pay-as-you-go
plans is generally available. Gemini is an
AI agent that plans and completes multistep work across your files and
connectors within administrator controls. To sign up, contact Google Cloud sales . Supported surfaces Gemini Enterprise is available on the following surfaces: Gemini on web : Access tasks,
scheduled tasks, skills, plugins, connectors, projects, memory, and Gemini
Notebook for business. Gemini on mobile : Run and
schedule tasks, use skills, plugins, and connectors, receive task
notifications, and use voice input and text-to-speech. For more information, see Feature availability by surface . For users The following features are available to users. Feature links open the Gemini on
web documentation: Tasks : Run
multistep tasks and preview and download outputs . Scheduled tasks :
Automate recurring work from hourly to yearly. Skills : Save
reusable instructions so Gemini follows your team's steps and formats. Plugins : Install
bundled skills and connectors for a role or product. Connectors : Connect Google and third-party apps such as Google Drive, Gmail, Slack, Jira, and Salesforce. Models : Choose from Google
models or admin-enabled partner models such as Claude. Projects :
Organize related tasks with shared files. Memory :
Save your preferences and working context across tasks. Gemini Notebook for business :
Ground answers in your sources with inline citations, share notebooks, and
generate reports, slides, and audio or video overviews. For administrators The following administrative features are available in the Gemini admin console : Licenses : Assign Standard and Plus licenses or configure Pay-as-you-go
access. Quotas and billing : Set monthly spend caps and turn on pay-as-you-go
usage above quota. Feature controls : Turn features such as skills, plugins, and memory on or
off for the organization. Model controls : Choose which Google models and partner models users can
select. Connectors : Configure built-in Google and third-party connectors. Custom Model Context Protocol (MCP) servers ( Preview ): Connect
remote or VPC-hosted MCP servers. Security and governance :
Enforce organization policies and built-in Agent Gateway and Model Armor
protections (including blocking mode). If your organization requires administrative features not listed here, contact
your account manager. For more details, see the Gemini Enterprise plans overview . [Doc](https://cloud.google.com/contact/gemini-enterprise) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/mobile) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/user#feature-availability) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web/run-tasks) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web/work-with-outputs) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web/scheduled-tasks) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web/use-skills) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web/plugins) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/connectors) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web/customize-connectors) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/models) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web/create-projects) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web/personalize-memory) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/notebook) [Doc](https://gemini.admin.google.com) [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/security) [Doc](https://docs.cloud.google.com/gemini-enterprise/client/enterprise)

### Google Kubernetes Engine
- **[Feature]**: Network endpoint group (NEG) pre-provisioning is generally available in GKE version 1.36.2-gke.3104000 or later. You can create empty zonal GCE_VM_IP_PORT NEGs in specific zones, or in all zones in a region, when you create a Service, regardless of whether the cluster has nodes in those zones. To pre-provision NEGs, add the zones parameter to the cloud.google.com/neg Service annotation. Pre-provisioning lets you automate infrastructure deployments, such as attaching NEGs to backend services, without waiting for workloads to deploy. For more information, see Pre-provisioning empty NEGs . [Doc](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/standalone-neg#pre-provisioning)

### Spanner
- **[Feature]**: Spanner supports User-defined SQL functions (SQL UDFs) for both GoogleSQL and PostgreSQL dialects. [Doc](https://docs.cloud.google.com/spanner/docs/user-defined-functions)
