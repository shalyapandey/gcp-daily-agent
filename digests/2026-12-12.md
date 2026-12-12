# ☁️ Google Cloud Daily Briefing — December 12, 2026

## ⚡ Executive Summary
Found 6 updates across Google Cloud in the past 24 hours.

## 🛠️ Release Notes
### Apigee Edge for Public Cloud
- **[Announcement]**: Emergency maintenance of Management/Control Plane for Apigee Edge for Public
Cloud on December 11, 2026. Emergency maintenance of Management/Control Plane for Apigee Edge for Public
Cloud will take place on Friday, December 11, 2026, from 9:00 PM PT to 10:00 PM
PT (Saturday, December 12, 2026, from 5:00 AM UTC to 6:00 AM UTC). During the maintenance window, the following services will be temporarily
unavailable, and attempts to access them will return a 4xx status code: Management Services UI Management Services APIs Monetization Management APIs New proxy deployments DevPortal Service Microgateway Services Edge Query (Analytics Stats APIs) Runtime API calls to deployed API proxies are unaffected. Although access to
analytics queries might be temporarily unavailable during the maintenance
window, all analytics and metrics data from this period will be available after
maintenance ends.

### Bigtable
- **[Feature]**: The Bigtable in-memory tier is generally
available (GA) . As
part of the Bigtable hybrid storage architecture, the in-memory tier provides
sub-millisecond read latency and high throughput for time-sensitive data with
independent vertical scaling to handle traffic surges. This feature is available
only in the Enterprise Plus edition . [Doc](https://docs.cloud.google.com/bigtable/docs/in-memory-overview) [Doc](https://cloud.google.com/products#product-launch-stages) [Doc](https://docs.cloud.google.com/bigtable/docs/editions-overview)

### Cloud Build
- **[Security]**: The authorization vulnerability CVE-2026-126056 was fixed. [Doc](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-126056)

### Gemini Enterprise Agent Platform
- **[Security]**: Agent Gateway for cross-cloud 0.1.2-preview (Limited Preview) security updates Agent Gateway for
cross-cloud 0.1.2-preview includes the following security updates: [Doc](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/overview)
- **[Feature]**: Provisioned Throughput supports change order history (GA) Provisioned Throughput provides visibility into the lifecycle of an order
through the new Amendments tab within the Order details page. For more
information, see Change order history . [Doc](https://docs.cloud.google.com/gemini/platform/models/consumption-options/provisioned-throughput/purchase-provisioned-throughput#change-order-history)

### Guest Environment
- **[Change]**: Correction: The network telemetry agent ( GuestNetTelemetry ) plugin
wasn't included in the Linux .deb and .rpm packages for guest agent
version 20261204.00 .
