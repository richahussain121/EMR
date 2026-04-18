# EMR Integration Tools (Mirth Connect Based)

A collection of open-source EMR/EHR integration tools and examples based on Mirth Connect / Open Integration Engine.

## Contents

| Directory | Description | Source |
|-----------|-------------|--------|
| `nextgen-connect/` | NextGen Connect (Mirth Connect) - The swiss army knife of healthcare integration | [nextgenhealthcare/connect](https://github.com/nextgenhealthcare/connect) |
| `open-integration-engine/` | Open Integration Engine - Community fork of Mirth Connect (actively maintained) | [OpenIntegrationEngine/engine](https://github.com/OpenIntegrationEngine/engine) |
| `oie-docker/` | Docker runtime images for Open Integration Engine | [OpenIntegrationEngine/engine-docker](https://github.com/OpenIntegrationEngine/engine-docker) |
| `mirth-channel-examples/` | Working Mirth Connect channel templates (HL7->JSON, HTTP Sender, etc.) | [koratech/mirthconnect_channels-examples](https://github.com/koratech/mirthconnect_channels-examples) |
| `fhir-example-channels/` | Sample channels for HL7 v2 to FHIR conversion | [nextgenhealthcare/fhir-example-channels](https://github.com/nextgenhealthcare/fhir-example-channels) |
| `http-listener-demo/` | Docker-based demo: HL7 ADT-A01 via HTTP, transform, and route | [marlycormar/httpListener_to_channelWriter](https://github.com/marlycormar/httpListener_to_channelWriter) |
| `mirthsync/` | DevOps tool for version control & CI/CD with Mirth/OIE | [SagaHealthcareIT/mirthsync](https://github.com/SagaHealthcareIT/mirthsync) |
| `mirth-workshop/` | Workshop and tutorial materials for Mirth Connect | [heisenbergDev/MirthConnectWorkshop](https://github.com/heisenbergDev/MirthConnectWorkshop) |

## Supported Standards & Protocols

- **Standards:** HL7 v2, FHIR, EDI, XML, DICOM, CCD-A, NCPDP, JSON
- **Protocols:** TCP/MLLP, HTTP/HTTPS, JDBC, FTP/SFTP, File I/O

## Quick Start

For the fastest setup, use the **Open Integration Engine** with Docker:

```bash
cd oie-docker
docker-compose up -d
```

Then access the Administrator GUI at `https://localhost:8443`.
