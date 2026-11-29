# FDS-n8n — Fraud Detection System with n8n

**Project status: Experimental / Unsuccessful Proof of Concept**  
**Experiment date: 29 November 2026**

## 1. Project Overview

FDS-n8n is an experimental project to build a Fraud Detection System (FDS) using n8n as an automation and workflow orchestration platform.

The objective is to demonstrate how transaction monitoring, deterministic analytics, and AI-assisted interpretation can be combined to support banking fraud detection and audit activities.

The project uses four synthetic banking transaction datasets.

**GitHub Repository:**  
https://github.com/priandoyo/fds-n8n

## 2. Project Objectives

The intended system architecture consists of three main components:

| Component | Responsibility |
|---|---|
| Transaction Data | Read and process banking transaction logs |
| Analytics Engine | Calculate transaction volume, velocity, frequency, and anomalies |
| AI Analysis | Interpret suspicious patterns and recommend audit procedures |
| n8n | Orchestrate and automate the entire workflow |

An important design principle is that deterministic analytics should calculate transaction indicators, while AI should interpret findings and provide explanations. Suspicious activity should not automatically be classified as confirmed fraud.

## 3. Synthetic Transaction Datasets

Four synthetic CSV datasets were prepared for the experiment.

- `log_bank_A.csv`
- `log_bank_B.csv`
- `log_bank_C.csv`
- `log_bank_d.csv`

Each dataset contains 20 transaction records, giving a total of 80 synthetic transactions.

The datasets contain deliberately planted transaction patterns to demonstrate different fraud detection scenarios:

- **Bank A:** High-value transfers and transaction velocity.
- **Bank B:** Repeated high-value transfers.
- **Bank C:** Unusually large transaction amounts.
- **Bank D:** High transaction frequency.

These datasets are intended for demonstration and educational purposes, not real fraud investigation.

## 4. Technical Environment

The experiment used the following technologies:

| Technology | Purpose |
|---|---|
| GitHub | Source code repository |
| GitHub Codespaces | Cloud development environment |
| Docker | Container runtime |
| Docker Compose | Container orchestration |
| n8n Community Edition | Workflow automation |
| CSV | Synthetic transaction data |

### n8n Environment

- n8n version: **2.49.8**
- Docker image: `docker.n8n.io/n8nio/n8n:latest`
- Container name: `fds-n8n`
- Port: `5678`
- Timezone: `Asia/Jakarta`
- Persistent storage: Docker named volume `n8n_data`
- Dataset mount: `/files`

The n8n editor was successfully deployed and accessed through the GitHub Codespaces forwarded port.

## 5. Implementation Progress

### Completed

- Created GitHub repository.
- Prepared four synthetic banking transaction datasets.
- Created GitHub Codespaces development environment.
- Configured Docker and Docker Compose.
- Successfully downloaded and started the n8n Docker container.
- Activated the available n8n license key.
- Configured persistent n8n storage.
- Mounted the project directory into the container at `/files`.
- Verified that n8n could access the Bank A CSV file.
- Opened the n8n workflow editor.
- Created an initial workflow with a Manual Trigger.
- Added a Read/Write Files from Disk node.

### Initial Workflow

The intended initial workflow was:

Manual Trigger → Read CSV File → Extract CSV Data → Fraud Analytics → AI Interpretation → Audit Report

However, the workflow did not reach the transaction analytics stage.

## 6. Technical Problem Encountered

**Main issue: n8n live connection failure.**

Although the n8n editor successfully loaded in the browser, its top-right status displayed:

`Connection lost`

The browser developer console also reported:

`[WebSocketClient] Connection lost, code=1008`

The n8n Docker logs repeatedly displayed an origin validation error:

```text
Origin header does NOT match the expected origin.

Origin:
http://localhost:5678

Expected:
bug-free-space-robot-7r9pp5xjp5hw45q-5678.app.github.dev

Protocol:
https
```

The n8n instance was accessed through the GitHub Codespaces forwarded address, but the server received a WebSocket origin referencing `localhost:5678`.

The origin mismatch appears to trigger n8n's push connection security validation.

### Troubleshooting Performed

1. Checked the Docker container status.
2. Verified that n8n was running.
3. Checked Docker Compose port mapping.
4. Verified the Codespaces forwarded port.
5. Recreated the forwarded port.
6. Checked n8n environment variables.
7. Verified the CSV volume mount.
8. Restarted the n8n container.
9. Inspected Docker logs.
10. Inspected browser Network and Console diagnostics.
11. Confirmed the running n8n version was 2.49.8.

The issue remained unresolved at the end of the experiment.

## 7. Experiment Results

| Area | Result |
|---|---|
| GitHub repository | Successful |
| Codespaces environment | Successful |
| Docker installation | Successful |
| Docker Compose | Successful |
| n8n container deployment | Successful |
| n8n editor access | Successful |
| CSV file preparation | Successful |
| CSV volume mounting | Successful |
| Workflow execution | Not verified |
| WebSocket live connection | Failed |
| Fraud analytics implementation | Not started |
| AI integration | Not started |

## 8. Lessons Learned

This experiment provided several practical lessons:

1. Deploying a container successfully does not necessarily mean its web application is fully operational.
2. GitHub Codespaces port forwarding introduces an additional networking and proxy layer.
3. n8n uses a live push connection to communicate between its editor and backend.
4. Reverse-proxy configuration and origin validation can affect WebSocket connectivity.
5. Environment variables such as `N8N_HOST`, `N8N_PROTOCOL`, `N8N_EDITOR_BASE_URL`, `WEBHOOK_URL`, and `N8N_PROXY_HOPS` must be configured consistently with the deployment architecture.
6. A working data mount does not guarantee a working workflow execution environment.

## 9. Final Assessment

The experiment was **partially successful but did not achieve its primary objective**.

The n8n platform was successfully installed and made accessible through GitHub Codespaces. The transaction datasets were also successfully mounted and made available inside the container.

However, a persistent WebSocket origin mismatch prevented a stable connection between the n8n editor and its backend.

The experiment was therefore stopped before implementing the actual fraud detection workflow.

This repository records the experiment, including its infrastructure setup, datasets, implementation progress, and unresolved technical issue.

**A failed experiment is still a useful technical learning experience.**

---

*Experiment conducted on 29 November 2026.*
