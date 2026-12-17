# 01-sentinel-entra-cloud-ir
# Cloud & Identity Attack Investigation
### Microsoft Sentinel | Microsoft Entra ID | Azure | KQL

## Project Overview

This project focuses on building a cloud-based SOC investigation lab using Microsoft Sentinel, Microsoft Entra ID, and Azure.

The objective is to simulate selected identity, endpoint, and cloud-related security activities, collect relevant telemetry, develop KQL-based detections, and investigate suspicious events from a SOC analyst's perspective.

The project follows a practical investigation approach rather than relying only on predefined alerts or queries.

## Objectives

- Understand identity and cloud security telemetry.
- Collect and analyse security logs using Microsoft Sentinel.
- Develop practical KQL queries for threat detection and investigation.
- Investigate suspicious authentication and cloud administrative activities.
- Correlate relevant identity, endpoint, and cloud events where telemetry supports it.
- Map observed attacker behaviour to MITRE ATT&CK.
- Document investigation findings and incident response recommendations.

## Planned Technologies

- Microsoft Sentinel
- Microsoft Entra ID
- Azure Log Analytics Workspace
- Kusto Query Language (KQL)
- Azure Activity Logs
- Windows Security Logs
- Sysmon
- MITRE ATT&CK

*Final tools and data sources will depend on service availability, licensing, and lab cost constraints.*

## Investigation Scenarios

The project will explore scenarios such as:

1. Password spraying and suspicious authentication attempts.
2. Successful authentication following repeated failures.
3. Suspicious cloud administrative activities.
4. User account creation and privilege changes.
5. Suspicious PowerShell execution and endpoint activity.
6. Correlation of identity, endpoint, and cloud events.

These are investigation scenarios, not assumptions that every activity represents a confirmed attack.

## SOC Investigation Methodology

For each scenario, the investigation will cover:

- Alert or activity identification.
- Log analysis using KQL.
- Event validation and timeline creation.
- Identification of affected users and assets.
- Investigation of supporting and contradictory evidence.
- MITRE ATT&CK mapping where justified.
- Incident classification and response recommendations.

## Project Status

**Current stage:** Initial project setup.

Implementation, testing, detections, and investigation findings will be added as the project progresses.

## Repository Structure

- `architecture/` – Lab architecture and design.
- `kql/` – Investigation and detection queries.
- `detection-rules/` – Detection logic and documentation.
- `screenshots/` – Evidence from lab configuration and investigations.
- `reports/` – Incident investigation reports.

## Learning Outcomes

The goal is to demonstrate practical skills in cloud security monitoring, identity investigation, KQL, detection engineering, incident analysis, and SOC documentation.
