# 06 — Testing, Results and Project Evaluation
## 1. Overview

This document evaluates the completed IT Operations Service Desk Lab. The project was designed to provide practical experience of deploying and administering a Linux-based service desk, working with support accounts and permissions, investigating and resolving incidents, managing infrastructure changes, and implementing a small automated monitoring solution.

The evaluation focuses on **functional evidence from a controlled lab**. It does not present the system as a production service, and it does not claim that tests such as high availability, penetration testing, backup restoration or long-term monitoring reliability were completed.

This report consolidates the exercises described in the preceding documentation. Results are based on the configuration checks, screenshots and terminal outputs discussed during the project; they were **not independently rerun** while preparing this document.

## 2. Project Objectives and Outcomes

| Objective | Outcome | Evidence or qualification |
|---|---|---|
| Deploy an Ubuntu Server virtual machine | Achieved | Ubuntu VM used throughout the exercises |
| Enable remote server administration | Achieved | SSH access from Windows to the Ubuntu VM |
| Deploy GLPI with a database using Docker Compose | Achieved | GLPI and MySQL containers running; GLPI web interface accessed |
| Create separate support roles and groups | Achieved | `ops.admin`, `ops.l1`, `infra.l2`, `change.manager` and corresponding groups configured |
| Complete an incident-management workflow | Achieved | GLPI Ticket #1 investigated, escalated, resolved and closed |
| Complete a change-approval workflow | Achieved | GLPI Change #1 approval recorded as **Granted** |
| Implement service and resource monitoring | Achieved | Python monitoring modules developed and tested |
| Schedule automatic monitoring | Achieved | `itops-monitor.timer` executing the monitoring service |
| Detect an outage and a recovery | Achieved | `TRIGGERED` and `RECOVERED` events observed |

## 3. Test Environment

### 3.1 Infrastructure

The lab operated on an Ubuntu Server virtual machine hosted in VMware Workstation. The VM used a VMware NAT network and was managed remotely from Windows over SSH.

GLPI and MySQL ran as separate Docker Compose services. The GLPI web port was bound to Ubuntu's loopback interface using `127.0.0.1:8080:80` and accessed through a Windows SSH port forward, rather than exposing the GLPI interface directly on the VM's network adapter.

Nginx ran separately on the Ubuntu host, providing a local HTTP endpoint used for incident simulation and monitoring tests.

### 3.2 Software Components

| Component | Role in the lab |
|---|---|
| VMware Workstation | Hosts the Ubuntu virtual machine |
| Ubuntu Server | Runs the services, scripts and systemd timer |
| Docker Engine / Compose | Runs and manages GLPI and MySQL |
| GLPI | Incident, user, group and change management |
| MySQL | Stores the GLPI application data |
| OpenSSH | Remote administration and local port forwarding |
| Nginx | Test web service used to simulate failures |
| Python 3 | Service and resource monitoring |
| systemd | Schedules monitoring executions |
| JSONL / Linux journal | Monitoring and alert records |

## 4. Testing Approach

Testing was performed incrementally as each project component was implemented. The focus was on practical verification rather than formal performance benchmarking.

Three kinds of evidence were used:

1. **Configuration checks:** commands and GLPI screens confirming that an account, service, container, permission or timer was configured.
2. **Functional tests:** actions demonstrating that the feature performed its intended task, such as assigning a ticket or recording a change approval.
3. **Failure-and-recovery tests:** controlled Nginx shutdown and restart exercises to verify investigation, service restoration, monitoring alerts and recovery records.

A test was considered passed when the expected behaviour was observed during the lab. A successful result in this report should not be interpreted as proof of reliability under production workloads.

## 5. Infrastructure Verification

| ID | Test | Method | Observed result | Outcome |
|---|---|---|---|---|
| INF-01 | Ubuntu VM operational | Log in and administer the VM | Ubuntu environment available | Passed |
| INF-02 | Remote SSH access | Connect from Windows via SSH | Remote session established | Passed |
| INF-03 | Docker deployment | `sudo docker compose ps` | GLPI and MySQL containers reported running | Passed |
| INF-04 | Local GLPI HTTP response | `curl -I http://127.0.0.1:8080` | GLPI responded successfully during normal operation | Passed |
| INF-05 | Secure workstation access | SSH tunnel to VM loopback port 8080 | GLPI accessible on Windows `localhost:8081` | Passed |
| INF-06 | Nginx availability | `curl -I http://127.0.0.1/` | HTTP 200 observed | Passed |
| INF-07 | Restore GLPI access after a fault | Inspect containers; restart GLPI container | GLPI access returned without removing volumes | Passed |

### 5.1 GLPI Connectivity Troubleshooting

An issue was encountered in which the GLPI container appeared to be running but a local HTTP request returned `curl: (56) Recv failure: Connection reset by peer`.

The issue was investigated by checking Docker status and logs. Restarting only the GLPI application container restored access:

```bash
cd ~/it-operations/glpi
sudo docker compose restart glpi
```

This action did not require removing the MySQL database or Docker volumes. The precise underlying cause of the connection reset was **not conclusively established**.

**Evaluation:** Container uptime alone is not sufficient to prove application health. Operational checks should verify that the actual HTTP service responds.

## 6. User Management and Access-Control Tests

Four dedicated GLPI accounts were configured to simulate different operational responsibilities: `ops.admin`, `ops.l1`, `infra.l2` and `change.manager`.

The project also used the support groups `IT Operations - L1`, `Infrastructure - L2` and `Change Management`.

| ID | Test | Expected behaviour | Observed result | Outcome |
|---|---|---|---|---|
| IAM-01 | Create operational accounts | Distinct accounts available | Accounts created | Passed |
| IAM-02 | Configure support groups | Groups available for assignment | Three support groups configured | Passed |
| IAM-03 | Technician interface access | Technician functions visible under correct profile | Switching from Self-Service to Technician exposed the required interface | Passed |
| IAM-04 | Incident ownership and escalation | Work can pass from L1 to L2 | Ticket #1 progressed between support responsibilities | Passed |
| IAM-05 | Change approval authorisation | Approver can act on request | Change #1 approval marked Granted | Passed |

### 6.1 Key Finding

GLPI groups and profiles have different functions. Group membership organises staff into operational teams, while profiles determine which actions a user can perform. This became clear when an account initially displayed the Self-Service interface despite having an operational role.

The profile was changed to Technician, and the expected ticket-management controls became available.

## 7. Incident Management Testing

**Scenario:** GLPI Ticket #1 — *Internal Web Service Unavailable*.

A local Nginx service was deliberately stopped to simulate an unavailable internal web application. The incident was recorded in GLPI, initially handled by first-line support and then escalated for infrastructure investigation.

| ID | Test | Method or evidence | Observed result | Outcome |
|---|---|---|---|---|
| INC-01 | Incident created | Create incident in GLPI | Ticket #1 created | Passed |
| INC-02 | Prioritisation | Assign urgency and impact | High priority recorded | Passed |
| INC-03 | L1 investigation | Record initial investigation notes | Follow-up entered | Passed |
| INC-04 | L2 escalation | Reassign responsibility | Infrastructure support involved | Passed |
| INC-05 | Simulated outage | `sudo systemctl stop nginx` | Nginx became inactive | Passed |
| INC-06 | Investigate service state | `systemctl status` and `journalctl -u nginx` | Shutdown confirmed in service status and logs | Passed |
| INC-07 | Restore service | `sudo systemctl start nginx` | Service started | Passed |
| INC-08 | Verify recovery | `curl -I http://127.0.0.1/` | HTTP 200 returned | Passed |
| INC-09 | Document solution | Record recovery and findings in GLPI | Resolution recorded | Passed |
| INC-10 | Close incident | Approve solution and close ticket | Ticket #1 reached Closed | Passed |

### 7.1 Root-Cause Finding

The outage was caused by an **intentional service stop** as part of the lab. It was not an unexplained production failure, and the test did not establish an application defect, malicious activity or hardware fault.

The Linux journal helped confirm the shutdown activity. Restarting Nginx and checking its HTTP response provided recovery evidence.

### 7.2 Operational Lesson

A successful `systemctl start` command is not enough on its own to demonstrate that an application is available to users. The additional HTTP 200 check confirmed that the local web endpoint was responding.

## 8. Change Management Testing

**Scenario:** GLPI Change #1 — *Implement Automated Nginx Health Monitoring*.

The monitoring improvement was proposed after the Nginx incident demonstrated the limitations of relying solely on manual health checks.

| ID | Test | Expected behaviour | Observed result | Outcome |
|---|---|---|---|---|
| CHG-01 | Create change record | Change request registered | Change #1 created | Passed |
| CHG-02 | Document assessment | Impact, risk and implementation approach included | Assessment recorded | Passed |
| CHG-03 | Document rollback approach | Procedure available before implementation | Rollback plan documented | Passed |
| CHG-04 | Submit approval | Change routed to approving function | Approval request created | Passed |
| CHG-05 | Record approval | Authorised decision recorded | Global approval status **Granted** | Passed |
| CHG-06 | Implement improvement | Monitoring application deployed | Python modules and timer implemented | Passed |
| CHG-07 | Validate implementation | Healthy, failure and recovery tests | Tests succeeded | Passed |

### 8.1 Approval Troubleshooting

The approver initially encountered difficulty responding to the request because an editing control did not provide the expected decision action. After reviewing the account, profile, Change Management group and approval workflow, the request was approved and GLPI displayed **Granted**.

This reinforced the difference between *editing an approval request* and *recording an approval decision*.

## 9. Monitoring and Alerting Tests

The Python monitor comprises `health_checker.py`, `system_metrics.py`, `monitor.py`, `alerting.py` and `notifications.py`.

The monitor checks the local Nginx HTTP endpoint, collects CPU/memory/disk metrics, stores results in JSONL, and identifies newly triggered or recovered problems. A systemd timer executes it approximately once per minute.

| ID | Test | Expected behaviour | Observed result | Outcome |
|---|---|---|---|---|
| MON-01 | Healthy HTTP check | Nginx reported UP | UP with HTTP 200 | Passed |
| MON-02 | Outage check | Nginx reported DOWN | DOWN with connection error | Passed |
| MON-03 | Recovery check | Nginx reported UP again | UP with HTTP 200 | Passed |
| MON-04 | CPU monitoring | CPU usage reported | Percentage recorded | Passed |
| MON-05 | Memory monitoring | Memory usage reported | Percentage recorded | Passed |
| MON-06 | Disk monitoring | Disk usage reported | Percentage recorded | Passed |
| MON-07 | Combined monitoring | Unified overall status reported | OK/CRITICAL behaviour observed | Passed |
| MON-08 | JSONL persistence | Timestamped results saved | Monitoring log records written | Passed |
| MON-09 | Automatic execution | systemd timer invokes monitor | Scheduled executions observed | Passed |
| MON-10 | New outage alert | One TRIGGERED event created | Alert recorded | Passed |
| MON-11 | Repeated failed checks | Avoid repeated alert for same ongoing failure | Duplicate suppression observed | Passed |
| MON-12 | Recovery alert | RECOVERED event created | Recovery recorded | Passed |
| MON-13 | Local journal notification | Alert visible in Linux journal | `itops-alert` entries observed | Passed |

### 9.1 Controlled Failure and Recovery Sequence

The key functional test followed this sequence:

```text
Nginx running
    |
    v
Monitor: UP / HTTP 200 / OK
    |
    v
Stop Nginx
    |
    v
Monitor: DOWN / CRITICAL / TRIGGERED
    |
    v
Repeat checks while still down
    |
    v
No duplicate TRIGGERED event
    |
    v
Restart Nginx
    |
    v
Monitor: UP / HTTP 200 / OK / RECOVERED
```

The test confirmed detection of a **change in state**, rather than merely repeating the current health status on every run.

### 9.2 Structured Evidence

The monitoring application maintains the following runtime files:

| File | Purpose |
|---|---|
| `checks.jsonl` | Individual HTTP check history |
| `system_metrics.jsonl` | CPU, memory and disk samples |
| `monitor.jsonl` | Combined monitoring results |
| `alerts.jsonl` | Triggered and recovered event history |
| `alert_state.json` | Previously active problems used for deduplication |

Journal-based notifications can be viewed with:

```bash
journalctl -t itops-alert -n 10 --no-pager
```

These are locally recorded notifications, not independently delivered messages to an external alerting service.

## 10. Troubleshooting and Defects Identified

The project included several issues that were investigated and addressed during implementation:

| Issue | Diagnostic finding | Resolution / learning |
|---|---|---|
| GLPI inaccessible from Windows | SSH forwarding or backend response needed checking | Restore Windows tunnel or troubleshoot the Ubuntu-side HTTP endpoint |
| GLPI connection reset | Container running but web request failing | Restart GLPI application container; underlying cause not proven |
| Incorrect GLPI interface | Self-Service profile active | Switch to Technician profile |
| Change approval not immediately available | Request editing differs from approval decision | Review active profile and approval workflow |
| Python `NameError` in alert integration | `result` accessed outside its function scope | Move alert processing into `main()` |
| Expected alert files missing | Alert recording not called correctly | Correct execution flow and retest |
| JSONL `Extra data` inspection error | Multiple JSON objects parsed as one document | Inspect or parse JSONL one line at a time |

**Evaluation:** Including these problems strengthens the portfolio. It shows a repeatable process of observing symptoms, gathering evidence, making a targeted change and verifying the result. It is more credible than presenting a lab as though every component worked perfectly on the first attempt.

## 11. Overall Findings

### 11.1 What Worked Well

**Separation of services:** GLPI and MySQL were managed in Docker, while Nginx and the Python monitor operated on the Ubuntu host. This provided distinct components for service desk activity and technical testing.

**Traceable support workflow:** Dedicated GLPI accounts and groups allowed an incident to move from first-line triage to infrastructure investigation, resolution and closure.

**Controlled change approval:** A monitoring improvement was described and approved before its implementation was evaluated.

**Monitoring automation:** Scheduled checks removed the need to launch the health checker manually for every reading.

**State-aware alerting:** Persistent alert state distinguished newly detected outages from ongoing failures and recorded recovery separately.

**Evidence-driven troubleshooting:** Linux service status, journal logs, HTTP requests, GLPI histories and structured monitoring files were used to support conclusions.

### 11.2 What Was Not Proven

The completed tests do **not** demonstrate:

- Production-grade availability or performance.
- Measured mean time to detect (MTTD) or mean time to recover (MTTR).
- High availability or automatic failover.
- A successful database backup-and-restore exercise.
- Monitoring of failures affecting the Ubuntu VM or VMware host itself.
- Reliable off-host alert delivery.
- Full security hardening or a comprehensive permission audit.
- Automated creation of GLPI tickets from monitoring alerts.
- Final closure of GLPI Change #1, unless verified separately.

Not claiming these capabilities keeps the evaluation accurate and makes the next improvements easier to define.

## 12. Limitations

### 12.1 Single-VM Architecture

The main components depend on one Ubuntu VM and its VMware host. The monitor cannot run if the VM is unavailable, creating a monitoring blind spot for host-level failures.

### 12.2 Local Monitoring Scope

The HTTP checker targets `http://127.0.0.1/`. This verifies local service availability but does not prove that users on other devices can reach the application or that every application function works.

### 12.3 Limited Notification Channels

Alerts are recorded to local JSONL files and the Linux journal. An operator must inspect those records; an external notification channel was not implemented.

### 12.4 Simplified Alert Thresholds

CPU, memory and disk warnings are based on individual readings. Sustained-duration rules, trend analysis and different severity bands were not validated.

### 12.5 Basic Operational Resilience

Long-term log rotation, tested backups, automated restore, centralized log collection and high-availability components were outside the completed scope.

### 12.6 Training Scenario

The outage was intentionally created and involved no real service users, contractual SLAs or production business impact.

## 13. Security and Publication Review

Before publishing evidence or code on GitHub, review all material for sensitive information.

| Item | Publishing guidance |
|---|---|
| GLPI `.env` and database credentials | **Never publish** |
| SSH private keys, API tokens and passwords | **Never publish** |
| Database volumes or exported real database contents | **Do not publish** |
| Docker Compose configuration | Publish only after reviewing embedded credentials and network settings |
| Python source | Publish after reviewing paths, hard-coded secrets and personal data |
| Terminal screenshots | Check for credentials, session tokens, private identifiers and sensitive paths |
| GLPI screenshots | Review account identifiers, email addresses and any confidential ticket content |
| Example JSONL records | Sanitise before publishing; avoid dumping full operational logs |

Private or NAT IP addresses are not, by themselves, passwords, but they can still reveal environment details. Include only what is needed to explain the lab.

A `.gitignore` file is useful for preventing accidental additions; it does **not** remove credentials already committed to Git history.

## 14. Evidence Index

The screenshots should be grouped by the capability they demonstrate rather than simply by the date they were captured.

| Evidence category | What to include | Relevant sections |
|---|---|---|
| `evidence/infrastructure/` | Ubuntu, network, SSH, Docker, GLPI availability, users and groups | 5–6 |
| `evidence/incident/` | Ticket #1, prioritisation, L1 notes, L2 escalation, Nginx stopped, journal, recovery, Closed status | 7 |
| `evidence/change/` | Change #1, impact/risk plan, rollback notes, approval history, Granted status | 8 |
| `evidence/monitoring/` | UP/DOWN tests, system metrics, timer status, JSONL samples, TRIGGERED/RECOVERED entries | 9 |

The screenshots should be matched to their actual files before Markdown image links are inserted. **This document does not imply that every proposed screenshot has already been located or uploaded.**

## 15. Future Improvements

Potential improvements, ranked by usefulness to this particular lab:

1. **Off-host alert delivery:** Send genuine notifications through a controlled channel so an outage can be noticed without opening the VM's journal.
2. **Monitoring failure visibility:** Detect timer failures, repeated script errors and gaps in monitoring data.
3. **Safe backups and restore testing:** Create a documented GLPI/MySQL backup procedure and verify it by restoring into a separate test environment.
4. **Log retention and rotation:** Prevent monitoring files from growing indefinitely.
5. **More realistic checks:** Monitor application content, not only an HTTP 200 response; add more endpoints if relevant.
6. **Longer-running evaluation:** Collect results over a defined period to measure monitoring consistency and alert behaviour.
7. **Stricter permission review:** Remove unnecessary GLPI profile rights and document the resulting access tests.
8. **Optional GLPI integration:** Explore creating incident records from monitoring alerts, with safeguards to prevent duplicate tickets.

These are proposed improvements and should not be presented as completed features.

## 16. Skills Demonstrated

This project demonstrates hands-on exposure to:

- Linux server installation, administration and service management.
- VMware virtual networking and remote access.
- Docker Compose application deployment and troubleshooting.
- GLPI account administration, groups and profile permissions.
- Incident prioritisation, escalation, investigation and closure.
- Technical change planning, risk assessment, approval and validation.
- Python scripting, HTTP checks and resource measurement.
- systemd services, timers, logs and scheduled execution.
- JSONL logging, failure detection and state-based alert suppression.
- Clear technical documentation and evidence organisation.

## 17. Final Evaluation

The IT Operations Service Desk Lab achieved its principal educational objectives. A functioning GLPI environment was deployed and used to demonstrate role-based support workflows, a complete controlled incident exercise and an approved change request. A separate Python monitoring system was developed to check Nginx availability, collect system resource readings and record triggered and recovered alerts.

The most valuable aspect of the lab is the **connection between the stages**: an incident was recorded, investigated, resolved and closed; the exercise identified a monitoring gap; a change was proposed and approved; and the resulting monitoring capability was implemented and tested.

The system remains a single-VM training environment, with clear limitations around resilience, external alerting and production security. Within that scope, the project provides tangible evidence of core IT Operations activities and a foundation for further infrastructure and monitoring work.

---

### Related documentation

- [01 — Infrastructure Setup and Configuration](01-infrastructure.md)
- [02 — User Management and Access Control](02-user-management.md)
- [03 — Incident Management and Service Recovery](03-incident-management.md)
- [04 — Change Management and Implementation](04-change-management.md)
- [05 — Automated Monitoring and Alerting](05-monitoring-and-alerting.md)
