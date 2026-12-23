# ☁️ Google Cloud Daily Briefing — December 23, 2026

## ⚡ Executive Summary
Found 2 updates across Google Cloud in the past 24 hours.

## 🛠️ Release Notes
### Cloud Data Fusion
- **[Feature]**: Cloud Data Fusion version 6.11.2 is generally available
( GA ) and fixes
critical security vulnerabilities. For upgrade instructions, see Manage version upgrades for instances and pipelines and Available upgrades . This release includes the following features: Role-based access control (RBAC) is enabled
by default in all editions. Namespace service accounts (NSA) are supported in all editions. The Wrangler JEXL allowlist is supported in all editions. [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/data-fusion/docs/how-to/upgrading) [Doc](https://docs.cloud.google.com/data-fusion/docs/concepts/available-upgrades) [Doc](https://docs.cloud.google.com/data-fusion/docs/concepts/rbac) [Doc](https://docs.cloud.google.com/data-fusion/docs/how-to/control-access-in-namespace) [Doc](https://docs.cloud.google.com/data-fusion/docs/how-to/wrangler-jexl-allowlist)
- **[Breaking]**: Cloud Data Fusion 6.11.2 includes the following breaking changes: Role-based access control (RBAC) is mandatory and can't be disabled on Basic,
Developer, and Enterprise instances in Cloud Data Fusion 6.11.2 and later, so
grant users the required roles before you upgrade (see Grant predefined Cloud Data Fusion roles to users ).
Authorization error responses link to RBAC roles and permissions . An approved Java class allowlist applies to Java Expression Language (JEXL)
expressions in Wrangler .
Wrangler Studio and newly created pipelines enforce the allowlist immediately
after an instance upgrade, while existing deployed pipelines aren't affected
until you upgrade them individually. You can add custom classes, methods, and
properties to the allowlist as needed (see Manage the Wrangler JEXL allowlist ). Support for the Amazon Elastic MapReduce (EMR) and Remote Hadoop provisioners is removed. Migrate
your pipelines to use the Managed Service for Apache Spark (formerly Dataproc)
provisioner or existing Managed Service for Apache Spark clusters . Support for deploying custom dataset modules is removed. Support for Managed Service for Apache Spark 2.0 and earlier (including 1.5)
ended in Cloud Data Fusion 6.11.1 and later, so 6.11.2 continues to exclude
custom Managed Service for Apache Spark images and existing customer-managed
clusters on those versions (see supported Managed Service for Apache Spark versions ). [Doc](https://docs.cloud.google.com/data-fusion/docs/how-to/create-role-based-access-control#rbac-grant-predefined-roles) [Doc](https://docs.cloud.google.com/data-fusion/docs/concepts/rbac-roles-and-permissions) [Doc](https://docs.cloud.google.com/data-fusion/docs/concepts/wrangler-overview) [Doc](https://docs.cloud.google.com/data-fusion/docs/how-to/wrangler-jexl-allowlist) [Doc](https://docs.cloud.google.com/data-fusion/docs/concepts/provisioners) [Doc](https://docs.cloud.google.com/data-fusion/docs/concepts/dataproc) [Doc](https://docs.cloud.google.com/data-fusion/docs/how-to/running-against-existing-dataproc) [Doc](https://docs.cloud.google.com/data-fusion/docs/concepts/configure-clusters#version-compatibility)
