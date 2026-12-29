# Wazuh Open Source SIEM Home Lab

Hands-on deployment and endpoint monitoring lab using **Wazuh Open Source SIEM** on **Ubuntu** inside **VMware Workstation Pro**, documented as part of a practical cybersecurity internship project (Skillogic, Hyderabad).

## Overview & Objective
The goal of this lab was to build a self-hosted Security Information and Event Management (SIEM) environment to understand core SOC monitoring workflows:
- Standing up the three core Wazuh components (`wazuh-manager`, `wazuh-indexer`, and `wazuh-dashboard`) on a local Ubuntu virtual machine.
- Verifying VM networking and service health in a resource-constrained laptop lab setup.
- Enrolling an endpoint monitoring agent to collect telemetry and validate active connectivity inside the Wazuh dashboard.

## Lab Environment & Architecture
- **Host OS:** Windows laptop
- **Hypervisor:** VMware Workstation Pro
- **SIEM Server:** Ubuntu VM running Wazuh (`wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`)
- **Monitoring:** Enrolled Wazuh endpoint agent reporting to the manager

```mermaid
flowchart LR
    A[Endpoint Monitoring Agent] -->|Telemetry & Logs| B[Wazuh Manager]
    B -->|Processed Alerts| C[Wazuh Indexer]
    C -->|Search & Visualization| D[Wazuh Dashboard]
```

## Implementation Steps
1. **Provision the Ubuntu VM:** Created an Ubuntu virtual machine in VMware Workstation Pro and ensured adequate virtual disk and memory allocation for running all-in-one SIEM components.
2. **Verify Network Interfaces:** Confirmed interface state and assigned lab IP addressing before installation and agent registration:
   ```bash
   ip a
   ```
3. **Install Wazuh Components:** Deployed the core Wazuh stack (`wazuh-manager`, `wazuh-indexer`, and `wazuh-dashboard`) using Wazuh's official installation workflow.
4. **Verify Core Services:** Checked that each service reached an active, running state via `systemd`:
   ```bash
   sudo systemctl status wazuh-manager
   sudo systemctl status wazuh-indexer
   sudo systemctl status wazuh-dashboard
   ```
5. **Enroll Endpoint Agent:** Installed the Wazuh agent package on the target endpoint, configured it to communicate with the Wazuh manager address, started the agent service, and confirmed the agent appeared as **Active** in the Wazuh dashboard.

## Troubleshooting & Lessons Learned
Running a full SIEM stack locally highlights real-world infrastructure dependencies that usually stay hidden in prebuilt cloud labs:
- **Service Timeouts:** During deployment, components such as `wazuh-manager`, `wazuh-indexer`, and `wazuh-dashboard` experienced startup delays and timeouts. Checking individual service logs and confirming `wazuh-indexer` was healthy before relying on the dashboard helped isolate startup bottlenecks.
- **Disk & Hardware Constraints:** Local VM storage and memory limits directly affect indexer stability and dashboard responsiveness. Monitoring resource availability proactively helped avoid failed installs:
  ```bash
  df -h
  free -h
  ```
- **Sequential Validation:** Verifying networking (`ip a`), storage/memory, and each service status in order made debugging faster than restarting the entire installation.

## Security & Opsec Notes
- Lab traffic and configurations remain isolated inside local VMware virtual networks.
- No live credentials, admin passwords, API tokens, or real production network identifiers are stored in this repository.

## Planned Next Enhancements
- Document specific detection rules and sample alert investigations (for example, SSH authentication failures and File Integrity Monitoring events).
- Add sanitized screenshots of active agent status and alert dashboards.
- Map tested detections to relevant MITRE ATT&CK techniques.

## Author
**Aravind Kumar Theegala** — Aspiring SOC / Cybersecurity Analyst  
- GitHub: [aravindkumartheegala1-svg](https://github.com/aravindkumartheegala1-svg)
- LinkedIn: [aravindkumar-theegala-a1b195337](https://www.linkedin.com/in/aravindkumar-theegala-a1b195337)
![Wazuh Dashboard and Enrolled Agent](wazuh-dashboard-agent.png)

