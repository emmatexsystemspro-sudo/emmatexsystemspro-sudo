# Emmanuel Michael Amego

**Systems Engineering | DevSecOps | API Governance | AI/MCP Security**

I build, troubleshoot, and document infrastructure and security controls through a self-directed, multi-node engineering laboratory. My projects span Red Hat Enterprise Linux, Ansible, K3s Kubernetes, PostgreSQL, API contract governance, and controlled AI-tool access.

My work emphasizes repeatable configuration, least privilege, evidence-based testing, and clearly documented limitations.

## Featured engineering work

### Phase 18 — Governed PostgreSQL MCP service

Built a Kubernetes-hosted Python Model Context Protocol (MCP) service for read-only PostgreSQL telemetry. Implemented an approved-table allowlist, SQL operation and catalog restrictions, a least-privilege database role, hardened container settings, and centralized audit events in Grafana Loki. Verified an approved SELECT and rejection of destructive SQL, restricted catalog access, and an unapproved table. Further client authentication and automated security regression tests remain planned.

[Source, manifests, and technical portfolio](https://github.com/emmatexsystemspro-sudo/systems-engineering-homelab-portfolio/tree/main/ai-mcp-governance) · [Phase 18 runbook](https://github.com/emmatexsystemspro-sudo/systems-engineering-homelab-portfolio/blob/main/docs/15-phase18-ai-mcp-governance.md)

### Phase 17 — API governance and CI checks

Implemented OpenAPI specification linting with Stoplight Spectral and breaking-change detection with OASDiff in GitHub Actions. Used separate branches and pull requests to investigate positive and negative governance test behavior. A failing CI job alone is not proof of a correctly detected breaking change; its logs must identify the cause.

[API governance files](https://github.com/emmatexsystemspro-sudo/systems-engineering-homelab-portfolio/tree/main/api-governance)

### Phases 16–17 — K3s Kubernetes and autoscaling

Configured a two-node K3s cluster and deployed a Node.js telemetry dashboard with Kubernetes Services, liveness/readiness probes, and CPU-based Horizontal Pod Autoscaling. During test load, replica count rose from two to six; subsequent observation confirmed scale-down to two ready, available replicas with zero restarts in the final Pod listing.

[Homelab portfolio](https://github.com/emmatexsystemspro-sudo/systems-engineering-homelab-portfolio)

### Phase 15 — PostgreSQL reliability engineering

Configured PostgreSQL primary/standby streaming replication, PgBouncer connection paths, and application telemetry. Built a non-destructive failover-policy simulator that passed 11 synthetic scenarios. Left unattended failover disabled because fencing and quorum were not independently verified.

[Homelab portfolio](https://github.com/emmatexsystemspro-sudo/systems-engineering-homelab-portfolio)

## Technical focus

- **Platform engineering:** RHEL 8.10, Bash, Ansible, systemd, Hyper-V, K3s, Podman
- **Governance and security:** OpenAPI, Spectral, OASDiff, GitHub Actions, SQL access controls, SELinux, firewalld
- **Data and observability:** PostgreSQL 15, PgBouncer, Prometheus, Grafana, Loki, rsyslog
- **Engineering practices:** controlled validation, root-cause analysis, documentation, rollback planning, least privilege

## Connect

- [LinkedIn](https://www.linkedin.com/in/emmanuel-amego)
- [Systems Engineering Homelab Portfolio](https://github.com/emmatexsystemspro-sudo/systems-engineering-homelab-portfolio)
- Email: emmatexsystemspro@gmail.com

*These projects were completed in a self-directed laboratory; they are not presented as commercial production deployments or independently audited security controls.*
