# ☁️ Google Cloud Daily Briefing — December 22, 2026

## ⚡ Executive Summary
Found 2 updates across Google Cloud in the past 24 hours.

## 🛠️ Release Notes
### SAP on Google Cloud
- **[Announcement]**: Post-quantum cryptography (PQC) support for data in transit Post-quantum cryptography (PQC) support for TLS connections is available to
protect data in transit between your SAP system and Google Cloud for the
on-premises or any cloud edition of the ABAP SDK for Google Cloud and BigQuery
Connector for SAP. To use PQC, you don't need to modify your code or upgrade
either product. You only need to configure your SAP system with SAP Kernel 793
or later, CommonCryptoLib ( SAPCRYPTOLIB ) 8.6.2 or later, and TLS 1.3. For more information, see Post-quantum cryptography (PQC) support for ABAP SDK for Google Cloud and Post-quantum cryptography (PQC) support for BigQuery Connector for SAP . [Doc](https://docs.cloud.google.com/sap/docs/abap-sdk/on-premises-or-any-cloud/latest/install-config#pqc-support) [Doc](https://docs.cloud.google.com/sap/docs/bq-connector/latest/planning#pqc-support)
- **[Announcement]**: ABAP SDK for Google Cloud version 1.16 (On-premises or any cloud edition) Version 1.16 of the on-premises or any cloud edition of the ABAP SDK for Google
Cloud is generally available (GA). This version introduces the following
updates: Automatic URL encoding for API requests : API client stubs automatically
encode spaces and special characters in path and query parameters. If your
custom ABAP code already calls cl_http_utility=>escape_url on SDK
parameters, remove that call before upgrading to avoid double-encoding HTTP 400 or HTTP 404 errors. RFC destination authorization check : To help ensure that only authorized
users can read SM59 HTTP RFC destination settings, the SDK checks SAP
authorization object S_RFC_ADM with ACTVT = 03 for display on each
configured RFCDEST . Updates for Cloud Storage as a content repository for SAP : File downloads
and multipart POST uploads and updates preserve accented and other non-ASCII
characters in filenames. For requests with toOffset , PROCESS_GET uses HTTP Range byte-range reads to speed up partial reads, such as archive delete
verification jobs. ArchiveLink signature verification validates requests
consistently, and PROCESS_GET serves document downloads as file attachments.
For putCert , OAC0 Send Certificate , and CSADMIN , you must sign in
explicitly with an authorized non-service dialog user. For more information, see What's new with the on-premises or any cloud edition of the ABAP SDK for Google Cloud . [Doc](https://docs.cloud.google.com/sap/docs/abap-sdk/on-premises-or-any-cloud/whats-new#version-1-16)
