# Linux Security & Performance Analytics using Splunk

## Project overview

This project explores how Splunk Analytics Workspace can be used to analyze Linux system performance and security-related activity in a centralized workspace.

The project workflow covers reviewing two existing Splunk Data Models, checking whether the available sources are supported by Analytics Workspace, exploring event and metrics data, applying aggregations and filters, comparing activity across hosts and time periods, and planning a reusable monitoring dashboard.

**Documentation status:** This repository records the project scope and workflow. Screenshots and verified execution results have not been added yet. Items described as planned or conditional must not be treated as completed implementation.

## Objectives

- Review two existing Splunk Data Models, including datasets, constraints, fields, and field types.
- Map the fields needed for performance and authentication analysis.
- Check whether the installed Analytics Workspace supports the available data sources directly.
- Analyze Linux performance telemetry such as CPU, memory, disk, network, and process activity when the relevant data is available.
- Analyze authentication activity, including failed and successful login events.
- Use Count, Average, Maximum, Minimum, and other suitable aggregations.
- Apply filters and Split By dimensions such as host or user where supported.
- Compare trends and investigate unusual activity without assuming that correlation proves causation.
- Save a dashboard and test an alert if the installed Splunk version, source, and permissions support those features.
- Validate the data, charts, dashboard, and documented limitations.

## Tools and concepts

- Splunk Enterprise / Splunk Analytics Workspace
- Linux logs and metrics
- Splunk Data Models
- Data ingestion and field validation
- Aggregation, filtering, and Split By
- Time-range analysis and visualization
- Dashboards and alerts

## Project workflow

1. **Lab readiness:** Record the Splunk product/version, app, role, indexes, data sources, data type, and time coverage.
2. **Data validation:** Confirm that Linux logs or metrics are arriving, timestamps are sensible, host names are consistent, and required fields are available.
3. **Data Model review:** Inspect both existing Data Models, including root and child datasets, constraints, fields, field types, sample records, and acceleration where relevant.
4. **Field mapping:** Map the fields required for CPU, memory, authentication, host, process, and disk analysis.
5. **Source compatibility:** Search for both Data Models in Analytics Workspace and record whether they are directly selectable. Do not assume direct support.
6. **Analytics Workspace familiarization:** Understand the Data panel, workspace, time range, analysis panel, chart menu, and save options available in the installed version.
7. **Aggregation:** Choose an operation that matches the question. For example, Count for event volume, Average for typical metric levels, and Maximum for peaks.
8. **Filtering:** Filter authentication events using the actual result/status field and observed values. Validate that the filter returns the intended events.
9. **Split By:** Compare results by host, user, or process only when the field exists, is populated, and is supported by the selected source.
10. **Time analysis:** Use appropriate time ranges and compare periods where supported.
11. **Chart planning:** Create meaningful performance and security visualizations using the sources and fields actually available.
12. **Cross-chart investigation:** Compare CPU, memory, disk, network, process, and authentication activity around an observed time. Treat simultaneous activity as correlation, not proof of cause.
13. **Dashboard:** Organize supported charts into a reusable Linux Security & Performance Analytics dashboard if saving is available.
14. **Alert testing:** Configure and test a suitable CPU or failed-authentication alert only if the source and installed version support it. Base thresholds on observed lab behavior.
15. **Quality assurance:** Validate timestamps, fields, filters, aggregations, titles, units, panel loading, permissions, and security interpretations.
16. **Troubleshooting and final report:** Record compatibility limitations, empty-chart causes, unsupported features, findings, and next steps.

## Suggested dashboard panels

These are proposed panels. Add them only when the corresponding source and fields exist and the result has been tested.

| Area | Analysis | Suggested visualization |
|---|---|---|
| CPU | Average CPU over time | Line |
| CPU peaks | Maximum CPU over time | Line |
| CPU by host | Average CPU split by host | Line |
| Memory | Appropriate memory metric over time | Line |
| Authentication | Failed login event count over time | Line |
| Authentication by host | Failed login count split by host | Bar |
| Login outcomes | Successful vs failed event counts | Bar or pie |
| Process activity | Process counts or metrics | Bar or table |
| Disk | Suitable disk metric over time | Line |
| Network | Bytes, packets, or throughput over time | Line |

## Expected deliverables

The project guide defines these target deliverables:

- Two Data Models reviewed and documented.
- Source compatibility findings.
- At least five meaningful visualizations, or supported alternatives.
- A saved and tested dashboard.
- One tested alert, if supported.
- Completed quality-assurance checklist.
- Troubleshooting notes and final project report.
- Screenshots or other genuine evidence, when available.

These are project targets, not claims that every item has already been completed.

## Current documentation and evidence status

| Item | Status in this repository |
|---|---|
| Project overview and objectives | Documented |
| Project workflow | Documented |
| Suggested dashboard panels | Documented as plans |
| Data Model findings | To be filled with actual lab observations |
| Source compatibility result | To be filled after testing |
| Chart results | Not evidenced yet |
| Saved dashboard | Not evidenced yet |
| Tested alert | Not evidenced yet |
| Screenshots | Not available yet |
| Final findings | To be completed after validation |

## Limitations to consider

- Analytics Workspace features and menus vary by Splunk version, product, and user role.
- Existing Data Models may not be directly selectable as Analytics Workspace sources.
- Some analyses require metrics or event fields that may not be collected in the lab.
- Dashboard saving, Time Shift, and alert features depend on source and version support.
- A blank chart may result from missing data, an unsuitable time range, unavailable fields, restrictive filters, Data Model constraints, or permissions.
- A high event count or performance spike alone does not prove malicious activity.

## Learning outcomes

This project provides a structured way to learn telemetry validation, Data Model inspection, field mapping, event and metrics analysis, aggregation, filtering, host-based comparisons, time-series interpretation, dashboard planning, alert validation, and troubleshooting in Splunk.

## Official references

- [Splunk Analytics Workspace overview](https://help.splunk.com/en/splunk-enterprise/create-dashboards-and-reports/analytics-workspace/10.4/introduction/about-the-analytics-workspace)
- [Navigating Analytics Workspace](https://help.splunk.com/en/splunk-cloud-platform/create-dashboards-and-reports/analytics-workspace/10.3.2512/getting-started-with-the-analytics-workspace/navigating-the-analytics-workspace)
- [Analytics in the Analytics Workspace](https://help.splunk.com/en/splunk-enterprise/create-dashboards-and-reports/analytics-workspace/10.4/using-the-analytics-workspace/analytics-in-the-analytics-workspace)

Check the documentation matching the Splunk version installed in your environment.
