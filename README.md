# Managing Security Logging, Monitoring, and Threat Detection in IT Projects

**Team Project | September–November 2026**

## Project Overview

We developed a checklist to help IT project teams decide what to log, who reviews alerts, how to document responses, and what evidence to hand off when a project closes. We applied the checklist to five simulated employee-login and security-monitoring scenarios and used Python in Google Colab to measure documentation coverage.

## Literature Review

We reviewed research on security information and event management (SIEM), streaming log monitoring, enterprise log analytics, and outsourced IT security risks. We also examined studies involving Wazuh and Elastic Stack and used the Project Management Institute’s five process groups to organize the checklist. Our project focused on a practical management question: how can teams assign ownership and verify that logging, response, and handoff requirements are documented throughout the project?

## Project Timeline

| Project stage | Dates | Work completed |
| --- | --- | --- |
| Initiation | Sept. 16 | Selected the research topic and started the literature review. |
| Planning | Sept. 23–Oct. 1 | Reviewed five additional articles, synthesized the findings, and built the checklist. |
| Execution | Oct. 14–26 | Applied the checklist to the employee-login case, created the simulated dataset, defined the scoring criteria, and implemented the assessment in Python. |
| Monitoring and Control | Oct. 21 and Nov. 2 | Reviewed progress, assessed documentation coverage, visualized the gaps, and proposed corrective actions. |
| Closing | Nov. 13–30 | Presented and reviewed the findings, then completed the IEEE-format report. |

## Results and Visualization
![Heatmap showing documentation gaps across five simulated security scenarios](./baseline_documentation_heatmap.png)

The illustrative baseline documented **22 of 25 checklist elements (88%)**. Evidence and handoff had the lowest coverage at **60%**, accounting for two of the three gaps. These scores measure **documentation completeness** in the simulated case.

| Simulated scenario | Project stage | Owner | Logging | Review and response | Evidence and handoff | Coverage |
| --- | :---: | :---: | :---: | :---: | :---: | ---: |
| Repeated failed logins | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| Successful login from an unfamiliar location | ✅ | ✅ | ✅ | ✅ | ⬜ | 80% |
| Unauthorized access to a restricted page | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| Audit logging stops unexpectedly | ✅ | ✅ | ✅ | ✅ | ⬜ | 80% |
| Too many low-priority alerts | ✅ | ✅ | ✅ | ⬜ | ✅ | 80% |
| **Coverage by criterion** | **100%** | **100%** | **100%** | **80%** | **60%** | **88% overall** |

✅ Documented · ⬜ Gap

The team proposed a disposition and handoff record for the unfamiliar-location login, an outage and restoration record for the logging interruption, and a triage procedure for low-priority alerts.
