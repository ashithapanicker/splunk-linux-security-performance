# Linux Security & Performance Analytics

## Project Overview

This project focuses on using **Splunk Analytics Workspace** to analyse Linux system performance and security-related activity through centralized log and telemetry monitoring.

The objective is to explore Linux data, review existing Splunk Data Models, evaluate data-source compatibility, create meaningful visualizations, compare system activity and organize the analysis into a reusable monitoring dashboard.

The lab combines Linux log collection with Splunk-based analysis to understand how SIEM platforms support system monitoring and security investigations.

## Lab Environment

| Component | Technology |
|---|---|
| Host Operating System | Windows |
| Virtualization Platform | VMware |
| Linux Environment | Kali Linux |
| SIEM Platform | Splunk Enterprise |
| Log Collection | Splunk Universal Forwarder |
| Analytics | Splunk Analytics Workspace |
| Query Language | SPL (Search Processing Language) |

## Lab Architecture

```text
       Kali Linux (VMware)
       -------------------
       Linux Logs
       - Authentication
       - System Activity
       - Network Activity
               |
               |
       Splunk Universal Forwarder
               |
               | Log Forwarding
               v
       Splunk Enterprise
       (Windows Host)
               |
               v
       Splunk Analytics Workspace
               |
       ---------------------------
       Data Analysis & Monitoring
       - Performance Analysis
       - Security Event Analysis
       - Visualizations
       - Dashboard
       - Alerting (where supported)
```

## Project Objectives

- Review and validate two existing Splunk Data Models.
- Understand datasets, constraints, fields and field types.
- Map relevant fields for Linux security and performance analysis.
- Evaluate whether available data sources are supported in Analytics Workspace.
- Build analytical visualizations using supported data sources.
- Apply aggregation, filtering and Split By operations.
- Compare system activity across hosts and time periods.
- Organize relevant visualizations into a monitoring dashboard.
- Explore alert configuration and testing where supported.
- Perform data, chart and dashboard validation.

## Key Areas of Analysis

### 1. Linux System Performance Monitoring

Explore available Linux performance telemetry, including:

- CPU utilization and peak usage.
- Memory utilization.
- Disk utilization.
- Network activity.
- Process activity.

### 2. Security Event Monitoring

Analyse Linux authentication and security-related events, including:

- Authentication activity.
- Failed login attempts.
- Login success versus failure.
- Authentication activity across hosts.
- Repeated failed authentication attempts.

### 3. Data Model Analysis

Review the two existing Data Models and understand:

- Root and child datasets.
- Constraints and filters.
- Available fields and field types.
- Field population and sample data.
- Compatibility with Splunk Analytics Workspace.

### 4. Analytics and Visualization

Use available Analytics Workspace operations to explore:

- Count, Average, Maximum and Minimum aggregations.
- Include and Exclude filters.
- Split By dimensions such as host and user.
- Time-range selection and comparison.
- Line, bar, pie and table visualizations.

### 5. Dashboard and Alerting

The project workflow covers organizing performance and security visualizations into a dashboard titled:

**Linux Security & Performance Analytics**

It also explores test alert configuration for conditions such as high CPU utilization and repeated failed authentication attempts, depending on source and version support.

## Practical Security Testing

As part of the hands-on Linux monitoring lab:

- Kali Linux logs were forwarded to Splunk Enterprise using Universal Forwarder.
- Authentication, system and network logs were viewed in Splunk.
- Repeated unsuccessful login attempts were generated as a test.
- SPL searches were used to investigate failed authentication events.

This demonstrates a practical security monitoring use case: identifying repeated failed login activity that may require further investigation.

## Analytics Workflow

1. Prepare the Linux and Splunk lab environment.
2. Confirm log ingestion and data availability.
3. Review the two existing Data Models.
4. Check Analytics Workspace source compatibility.
5. Identify relevant fields and dimensions.
6. Build analytical charts using supported operations.
7. Apply filters, aggregations and Split By.
8. Compare trends across hosts and time periods.
9. Organize visualizations into a monitoring dashboard.
10. Explore alert configuration and testing where supported.
11. Validate data, visualizations and dashboard behavior.
12. Document findings, limitations and conclusions.

## Expected Dashboard Panels

| Category | Analytical View |
|---|---|
| CPU | Average and maximum CPU trends |
| CPU | CPU utilization by host |
| Memory | Memory utilization trend |
| Authentication | Failed authentication trend |
| Authentication | Failed logins by host |
| Authentication | Login success versus failure |
| Processes | Process activity |
| Disk | Disk utilization trend |
| Network | Network activity trend or summary |

Panel availability depends on the fields, telemetry and source compatibility in the Splunk environment.

## Key Concepts Learned

- SIEM and centralized log monitoring.
- Linux log collection and forwarding.
- Splunk Universal Forwarder.
- Splunk Data Models and datasets.
- Analytics Workspace source compatibility.
- SPL-based log investigation.
- Data aggregation and filtering.
- Host-based analysis.
- Security event monitoring.
- Dashboard design and validation.
- Alerting concepts and investigation workflows.

## Project Documentation and Evidence

This repository provides a written overview of the lab architecture, project objectives, analytical workflow and relevant technical concepts.

The original lab environment was removed after the hands-on work, and the original screenshots and exported dashboard files are no longer available. Therefore, this repository does not present recreated screenshots or fabricated investigation results as original evidence.

## Conclusion

This project provided practical exposure to collecting Linux telemetry and analysing system and security-related activity through Splunk Enterprise.

It helped demonstrate how centralized log monitoring, Data Model analysis, analytical visualizations and security event investigation can contribute to a Linux monitoring and SIEM workflow.

---

**Project:** Linux Security & Performance Analytics  
**Platform:** Splunk Enterprise  
**Analytics:** Splunk Analytics Workspace  
**Environment:** Kali Linux on VMware and Windows Host
