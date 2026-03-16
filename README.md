# Infrastructure Monitoring Stack

Full observability stack deployed across a six-server Rocky Linux lab environment.
node_exporter deployed via AWX Ansible playbook. Prometheus scrapes all targets.
Grafana provides dashboards for CPU, RAM, disk, network, load, and uptime.

---

## Architecture

This monitoring stack uses Prometheus to collect host metrics from
node_exporter running on each Linux server. Grafana provides dashboards
for visualizing CPU, memory, disk, and network metrics across the lab
environment.

node_exporter is deployed automatically via AWX using an Ansible role,
ensuring consistent installation across all servers with zero manual
configuration.

```mermaid
flowchart TD
    A[AWX Playbook] --> B[Deploy node_exporter to all servers]
    B --> C[foreman.lab.local :9100]
    B --> D[awx.lab.local :9100]
    B --> E[dev-web-01 :9100]
    B --> F[stage-web-01 :9100]
    B --> G[prod-web-01 :9100]
    C --> H[Prometheus :9090]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[Grafana :3000]
```

---

## Technologies

| Technology    | Purpose                              |
| ------------- | ------------------------------------ |
| Prometheus    | Metrics collection and storage       |
| Grafana       | Dashboard and visualization          |
| node_exporter | Host metrics agent                   |
| Ansible       | Automated node_exporter deployment   |
| AWX           | Ansible Automation Platform          |
| Rocky Linux 9 | All servers                          |

---

## Environment

| Host                  | Role                  | IP              |
| --------------------- | --------------------- | --------------- |
| monitoring.lab.local  | Prometheus + Grafana  | 192.168.111.40  |
| foreman.lab.local     | Monitored server      | 192.168.111.20  |
| awx.lab.local         | Monitored server      | 192.168.111.30  |
| dev-web-01            | Monitored server      | 192.168.111.101 |
| stage-web-01          | Monitored server      | 192.168.111.102 |
| prod-web-01           | Monitored server      | 192.168.111.103 |

---

## Metrics Collected

- CPU usage and load average
- Memory and swap utilization
- Disk usage and I/O
- Network traffic
- System uptime
- Running processes

---

## Alert Rules

Prometheus alert rules are configured for proactive monitoring:

| Alert | Condition | Severity |
| ----- | --------- | -------- |
| HighCPUUsage | CPU > 80% for 5 minutes | warning |
| HighMemoryUsage | Memory > 85% for 5 minutes | warning |
| DiskSpaceLow | Disk > 85% for 5 minutes | critical |
| NodeDown | Host unreachable for 1 minute | critical |

---

## Deployment

node_exporter is deployed to all servers via a single AWX job template.
The Ansible role handles user creation, binary installation, systemd service,
and firewall configuration automatically. Hosts where firewalld is not running
(such as the AWX Kubernetes node) are handled gracefully with a pre-check task.

---

## Project Structure

```
ansible/
├── inventory/
│   └── monitored_servers.yml
├── playbooks/
│   └── deploy_node_exporter.yml
└── roles/
    └── node_exporter/
        ├── defaults/main.yml
        ├── handlers/main.yml
        └── tasks/main.yml

prometheus/
├── prometheus.yml
└── alerts.yml
```

---

## Screenshots

### AWX node_exporter Deployment
![AWX Job](screenshots/awx-node-exporter-job.png)

### Prometheus Targets — All UP
![Prometheus Targets](screenshots/prometheus-targets.png)

### Grafana Data Source
![Grafana Datasource](screenshots/grafana-datasource.png)

### Grafana Dashboard — Live Metrics
![Grafana Dashboard](screenshots/grafana-dashboard.png)

### Host Detail View
![Host Detail](screenshots/grafana-host-detail.png)

---

## DevOps Skills Demonstrated

- Observability and monitoring engineering
- Ansible role development (reusable, parameterized)
- AWX automation for multi-server deployments
- Prometheus configuration and target management
- Prometheus alerting rules (SRE monitoring practices)
- Grafana dashboard configuration and data source integration
- Graceful handling of heterogeneous environments (firewalld pre-check)
- Systemd service management
- Firewall configuration on Rocky Linux 9

---

## Part of DevOps Portfolio

- [Project 1 — Enterprise Infrastructure Automation Lab](https://github.com/proclaudio/enterprise-infrastructure-automation-lab)
- [Project 2 — CI/CD Push-to-Deploy Pipeline](https://github.com/proclaudio/cicd-push-to-deploy-pipeline)
- **Project 3 — Infrastructure Monitoring Stack** (this repo)
- Project 4 — Automated Security Hardening (coming soon)
