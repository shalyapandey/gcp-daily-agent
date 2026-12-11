# ☁️ Google Cloud Daily Briefing — December 11, 2026

## ⚡ Executive Summary
Found 22 updates across Google Cloud in the past 24 hours.

## 🛠️ Release Notes
### AlloyDB for PostgreSQL
- **[Feature]**: Stable recall in AlloyDB is available in Preview for
PostgreSQL 17 and later. The feature supports Scalable Nearest Neighbors
(ScaNN) AUTO mode vector indexes and MANUAL mode indexes that use the SQ8 or FLAT quantizer. Stable recall uses embedded machine learning models to stop
scans early at the target recall threshold without manual tuning. For more information, see Maintain stable vector search
recall . [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/alloydb/docs/ai/maintain-stable-vector-recall)

### Apigee Edge for Public Cloud
- **[Announcement]**: On December 10, 2026, Apigee began releasing Edge UI updates for Apigee Edge for
Public Cloud.
- **[Announcement]**: Released the Edge Microgateway 3.3.13-sec.1 Docker container image update. This update rebuilds only the Docker image
( gcr.io/apigee-microgateway/edgemicro:3.3.13-sec.1 and latest ) using the
unchanged edgemicro@3.3.13 npm package. Standalone npm installations on edgemicro@3.3.13 don't need to upgrade. For container upgrade instructions,
see Using Docker for Edge Microgateway . [Doc](https://docs.apigee.com/api-platform/microgateway/3.3.x/docker)
- **[Security]**: Fixed security vulnerabilities in the Edge Microgateway 3.3.13-sec.1 Docker
image by updating the base image to node:24.24.0-trixie-slim and patching
Debian OS packages
( CVE-2026-84243 , CVE-2026-84786 , CVE-2026-100290 , CVE-2026-107493 , CVE-2026-107496 , CVE-2026-115819 , CVE-2026-120666 , CVE-2026-121757 , CVE-2026-121758 , CVE-2026-124024 , CVE-2026-124851 , CVE-2026-126765 , CVE-2026-136270 ). [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-84243) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-84786) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-100290) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-107493) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-107496) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-115819) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-120666) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-121757) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-121758) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-124024) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-124851) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-126765) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-136270)

### Apigee hybrid
- **[v1.15.13]**: On December 10, 2026, we released an updated version of the Apigee hybrid
software, v1.15.13. For information about upgrading, see Upgrading Apigee hybrid to v1.15.13 . For information about new installations, see The big picture . [Doc](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade) [Doc](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture)
- **[Change]**: The runtime continues to use ApigeeValkey ( ApigeeRedis remains installed) Apigee hybrid v1.15.13 makes no further change to the Valkey migration introduced in v1.15.11. As in v1.15.11, the runtime uses the ApigeeValkey resource as its key-value store with ao.args.valkeyBackend set to true by default, and the ApigeeRedis resource and apigee-redis chart remain installed and aren't removed in v1.15.13. Keep the apigee-redis chart installed and continue to upgrade it with the other charts, because a
rollback needs it. If you upgrade directly from v1.15.10 to v1.15.13, follow the Valkey cutover
steps described for v1.15.11 in Prepare to move the runtime to Valkey : Make sure that your cluster runs v1.15.10 or a later 1.15 version. If you
upgrade from v1.14, upgrade to v1.15.10 first. Otherwise, the apigee-operator chart stops the upgrade with an error. In your overrides file, add a valkey block with the same properties and
values as your redis block, except the redis.image properties. After you upgrade the Apigee operator, install the apigee-valkey chart and
wait until the ApigeeValkey resource named default is running. Keep the apigee-redis chart installed. When you upgrade from a release earlier than v1.15.11 and the runtime moves to ApigeeValkey , the rate-limit counters reset to zero. While the runtime pods
restart, the old and new pods keep separate counters, so the runtime can
briefly allow more requests than a rate limit permits. Plan the upgrade for a
time with low traffic. [Doc](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade#valkey-patch-sequence) [Doc](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#ao-args-valkeybackend) [Doc](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade#prepare-valkey-cutover)
- **[Security]**: CVE-2026-145366 CVE-2026-145367 CVE-2026-145368 CVE-2026-145369 CVE-2026-145370 CVE-2026-145371 CVE-2026-145372 CVE-2026-18374 CVE-2026-19499 CVE-2026-19542 CVE-2026-5435 CVE-2026-6238 CVE-2026-6368 CVE-2026-6791 CVE-2026-77117 CVE-2026-80489 CVE-2026-8674 CVE-2026-86805 CVE-2026-89092 CVE-2026-95818 CVE-2026-97033 CVE-2026-97034 CVE-2026-97035 CVE-2026-97036 CVE-2026-97037 CVE-2026-97038 CVE-2026-97039 CVE-2026-97040 CVE-2026-97041 CVE-2026-97042 CVE-2026-97043 CVE-2026-97054 CVE-2026-97399 CVE-2026-145366 CVE-2026-145367 CVE-2026-145368 CVE-2026-145369 CVE-2026-145370 CVE-2026-145371 CVE-2026-145372 CVE-2026-18374 CVE-2026-19499 CVE-2026-19542 CVE-2026-5435 CVE-2026-6238 CVE-2026-6368 CVE-2026-6791 CVE-2026-77117 CVE-2026-80489 CVE-2026-8674 CVE-2026-86805 CVE-2026-89092 CVE-2026-95818 CVE-2026-97033 CVE-2026-97034 CVE-2026-97035 CVE-2026-97036 CVE-2026-97037 CVE-2026-97038 CVE-2026-97039 CVE-2026-97040 CVE-2026-97041 CVE-2026-97042 CVE-2026-97043 CVE-2026-97054 CVE-2026-97399 CVE-2026-114939 CVE-2026-114940 CVE-2026-114939 CVE-2026-114940 CVE-2026-114939 CVE-2026-114940 CVE-2026-114939 CVE-2026-114940 [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-145366) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-145367) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-145368) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-145369) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-145370) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-145371) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-145372) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-18374) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-19499) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-19542) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-5435) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-6238) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-6368) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-6791) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-77117) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-80489) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-8674) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-86805) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-89092) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-95818) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-97399) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) [Doc](https://nvd.nist.gov/vuln/detail/CVE-2026-114940)

### BigQuery
- **[Feature]**: Apache Iceberg V3 tables managed by the Lakehouse runtime catalog support the
built-in GEOGRAPHY data type
( Preview ). You can create, insert, query, update, delete, and evolve schemas for Iceberg V3
tables with GEOGRAPHY columns with full read and write interoperability across
BigQuery and open source engines like Apache Spark. For more
information, see Use the geography data type in Iceberg V3 tables . [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/lakehouse/docs/use-iceberg-v3-geography-datatype)
- **[Feature]**: BigQuery supports reading and writing GEOGRAPHY data in
Apache Iceberg V3 tables managed by the Lakehouse runtime catalog
( Preview ). You can
use GoogleSQL geography functions, such as ST_GEOGFROMTEXT , ST_DISTANCE ,
and ST_DWITHIN , directly on GEOGRAPHY columns in these tables. For more
information, see Use the geography data type in Iceberg V3 tables . [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/lakehouse/docs/use-iceberg-v3-geography-datatype)

### Compute Engine
- **[Feature]**: Generally available : The A4 machine series supports Hyperdisk Throughput, offering up
to 10,000 MiB/s of throughput and 40,000 IOPS. For more information, see About Hyperdisk Throughput and A4 machine series . [Doc](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-throughput) [Doc](https://docs.cloud.google.com/compute/docs/accelerator-optimized-machines#a4-vms)

### Google Distributed Cloud (software only) for VMware
- **[Announcement]**: Google Distributed Cloud (software only) for VMware 1.34.1200-gke.219 is now available
for download. To upgrade, see Upgrade clusters .
Google Distributed Cloud 1.34.1200-gke.219 runs on Kubernetes v1.34.13-gke.900. If you use a third-party storage vendor, check the listing of our
previously-qualified storage partners . After a release, it takes approximately 7 to 14 days for the version to become
available for use with GKE On-Prem API clients: the Google Cloud console, the
gcloud CLI, and Terraform. [Doc](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/vmware/docs/how-to/upgrading.md) [Doc](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage)
- **[Fixed]**: The following issues were fixed in 1.34.1200-gke.219: Fixed vulnerabilities listed in Vulnerability fixes . Fixed an issue where deleting a user cluster left an orphaned k8s-health-check-reader-binding-<cluster-namespace> ClusterRoleBinding on
the admin cluster. Health check permissions now use a namespaced RoleBinding , and legacy ClusterRoleBinding objects are automatically
cleaned up. [Doc](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/vmware/docs/vulnerabilities)

### Google Distributed Cloud (software only) for bare metal
- **[Announcement]**: Google Distributed Cloud (software only) for bare metal 1.34.1200-gke.219 is now available for
download. To upgrade, see Upgrade clusters .
Google Distributed Cloud for bare metal
1.34.1200-gke.219 runs on Kubernetes v1.34.13-gke.900. After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform. If you use a third-party storage vendor, check the listing of our
previously-qualified storage partners . [Doc](how-to/upgrade) [Doc](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage)
- **[Feature]**: The following changes were added in 1.34.1200-gke.219: Updated the etcd-defrag , csi-snapshot-controller , and localpv-provisioner components in the kube-system namespace to set CPU
and memory requests and memory limits in all cluster profiles.
- **[Fixed]**: The following issues were fixed in 1.34.1200-gke.219: Fixed vulnerabilities listed in Vulnerability fixes . Fixed an issue where removing a node from a cluster left behind its local PersistentVolume resources instead of garbage collecting them. This fix
applies to Google Distributed Cloud for bare metal local PersistentVolume resources
created after upgrading to 1.34.1200-gke.219; existing orphaned PersistentVolume resources must be deleted manually. Fixed an issue where deleting a user cluster left an orphaned k8s-health-check-reader-binding-<cluster-namespace> ClusterRoleBinding on
the admin cluster. Health check permissions now use a namespaced RoleBinding , and legacy ClusterRoleBinding objects are automatically
cleaned up. Fixed an issue where bmctl nodeagent rotate-credentials failed for clusters
in custom namespaces even when the --namespace flag was specified, and
added --namespace support to bmctl nodeagent deploy . [Doc](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities)

### Google Kubernetes Engine
- **[Feature]**: In GKE version 1.37.3-gke.1094000 or later (which includes Cloud Storage FUSE
version 4.0 or later), the Cloud Storage FUSE CSI driver enables the gRPC
protocol by default to increase data throughput and reduce network overhead when
you create a cluster or newly enable the driver for all machine types. On
existing clusters that already have the driver enabled and upgrade to version
1.37.3-gke.1094000 or later, the driver enables the gRPC protocol by default on
supported high-performance machine
types ,
while standard machine types continue to use the HTTP/1.1 protocol. For more information, including how to verify the active protocol, opt out of
the gRPC protocol, and review compatibility requirements, see Configure the gRPC client protocol .
For troubleshooting elevated memory usage or OOM kills on smaller machine types
with many concurrent mounts, see Cloud Storage FUSE OOM kills with gRPC enabled by default . [Doc](https://docs.cloud.google.com/storage/docs/cloud-storage-fuse/automated-configurations) [Doc](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/cloud-storage-fuse-csi-driver-perf#configure-client-protocol) [Doc](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/storage#gcsfuse-oom-grpc-default)

### Knowledge Catalog
- **[Feature]**: Data products in Knowledge Catalog now support catalog entries in custom entry
groups (such as custom entries or connector entries like Databricks) as data
assets. For more information, see About data products . [Doc](https://docs.cloud.google.com/knowledge-catalog/docs/data-products-overview#assets-supported)

### Lakehouse
- **[Feature]**: Apache Iceberg V3 tables managed by the Lakehouse runtime catalog support the
built-in GEOGRAPHY data type
( Preview ). You can create, insert, query, update, delete, and evolve schemas for Iceberg V3
tables with GEOGRAPHY columns with full read and write interoperability across
BigQuery and open source engines like Apache Spark. For more
information, see Use the geography data type in Iceberg V3 tables . [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/lakehouse/docs/use-iceberg-v3-geography-datatype)

### NetApp Volumes
- **[Feature]**: Google Cloud NetApp Volumes lets you test Active Directory policy connections
for the Flex Unified Default-mode service level in General Availability
( GA ). You can use the
Google Cloud console to verify that a policy connects to Active Directory and to
troubleshoot configuration errors. For more information, see Test the Active Directory policy connection . [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/netapp/volumes/docs/configure-and-use/active-directory/test-ad-policy-connection)

### Network Connectivity Center
- **[Fixed]**: Network Connectivity Center supports hybrid spokes in a different project from the hub's project in Preview . [Doc](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/overview#hybrid_spokes) [Doc](https://cloud.google.com/products#product-launch-stages)

### Network Intelligence Center
- **[Feature]**: Cloud Network Insights supports using Terraform to deploy Microsoft Azure and Amazon Web Services (AWS) Monitoring Point installation bundles. [Doc](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/overview) [Doc](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/deploy-azure-monitoring-points) [Doc](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/deploy-aws-monitoring-points)

### Security Command Center
- **[Feature]**: Security Command Center External Exposure is available in General
Availability (GA) for
the Security Command Center Premium and Enterprise tiers. This GA release includes the following updates: Default enablement : Enabled by default for new Security Command Center
Premium and Enterprise activations. New finding categories : Detects unrestricted VM egress, exposed
serverless Agent Runtime on Gemini Enterprise Agent Platform instances, and exposed
Model Context Protocol (MCP) servers. Dynamic finding severity : Calculates severity based on validated
exploitability, resource type, and active Google Cloud protections. Cloud Run enrichment : Adds Cloud Run revision
metadata to findings. For more information, see Detect exposed resources with External Exposure and External Exposure
findings . [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/security-command-center/docs/detect-external-exposure) [Doc](https://docs.cloud.google.com/security-command-center/docs/concepts-vulnerabilities-findings#external-exposure-findings)
