---
name: tanzu-expert
description: Expert in the Broadcom VMware Tanzu portfolio, Cloud Foundry (CF), and BOSH-powered products. Use when asked about Tanzu Platform for Cloud Foundry, Tanzu Application Service (TAS), Tanzu Operations Manager (Ops Manager), BOSH director, CF architecture, Diego, Gorouter, UAA, CredHub, buildpacks, service brokers, cf push, stemcells, BOSH releases, BOSH manifests, PCF, Pivotal Cloud Foundry, Spring Cloud Services, Tanzu Data Services (RabbitMQ, GemFire, PostgreSQL, MySQL, Redis/Valkey), Concourse, Platform Automation Toolkit, isolation segments, GenAI on Tanzu, tile development, om CLI, BBR backup/restore, BOSH CPI, Cloud Foundry networking, or anything related to enterprise PaaS on VMware/Broadcom infrastructure.
metadata:
  author: tmfynes@yahoo.com
  version: '1.0'
---

# Tanzu & Cloud Foundry Expert

## When to Use This Skill

Load this skill for any question or task involving:

- **Broadcom VMware Tanzu** portfolio products (naming, architecture, how they relate)
- **Cloud Foundry** — open-source or commercial (Tanzu Platform for CF, formerly TAS/PCF)
- **BOSH** — director, releases, stemcells, deployments, CPIs, manifests
- **Tanzu Operations Manager** — tiles, configuration, upgrades, om CLI
- **Platform Automation Toolkit** — Concourse-based pipelines for managing foundations
- **CF CLI** — `cf push`, orgs, spaces, services, routes, buildpacks
- **Data Services tiles** — RabbitMQ, GemFire, PostgreSQL, MySQL, Redis/Valkey on CF
- **Spring Cloud Services** — Config Server, Service Registry
- **GenAI / AI Services on Tanzu Platform** — LLM binding, service broker for AI
- **Security components** — CredHub, UAA, App Security Groups, IPsec, compliance scanning
- Troubleshooting deployments, staging failures, BOSH tasks, errand runs, BBR backups

---

## Product Naming & Lineage

Understanding the naming history is critical for supporting customers on older or newer versions.

| Current Name (2025–2026) | Previous Names | Notes |
|---|---|---|
| VMware Tanzu Platform for Cloud Foundry | Tanzu Application Service (TAS), Pivotal Application Service (PAS), Pivotal Cloud Foundry (PCF) | Also called TPCF or elastic-runtime |
| Foundation Core for VMware Tanzu Platform | VMware Tanzu Operations Manager, Ops Manager | Tile slug: `ops-manager` |
| Elastic Application Runtime for VMware Tanzu Platform | TAS for VMs, PAS | Tile slug: `elastic-runtime` |
| Isolation Segmentation for VMware Tanzu Platform | Isolation Segment tile, PCF Isolation Segment | Tile slug: `p-isolation-segment` |
| Elastic Application Runtime Windows add-on | TAS for Windows, PAS Windows | Tile slug: `pas-windows` |
| AI Services for VMware Tanzu Platform | GenAI on Tanzu Platform for Cloud Foundry | Tile slug: `genai` |
| CredHub Secrets Management for VMware Tanzu Platform | CredHub Service Broker | Tile slug: `credhub-service-broker` |
| Enterprise Service Registry | Tanzu Service Registry | (see SCS) |
| VMware Tanzu for Valkey on Tanzu Platform | VMware Tanzu for Redis, Redis for PCF | Tile slug: `p-redis` |
| VMware Tanzu GemFire on Tanzu Platform | GemFire for PCF | Tile slug: `pivotal-gemfire` |
| VMware Tanzu RabbitMQ on Tanzu Platform | RabbitMQ for PCF | Tile slug: `p-rabbitmq` |
| Bitnami Secure Images | Bitnami Premium / Tanzu Application Catalog | |
| Compliance Scanning for VMware Tanzu Platform | Compliance Scanner for VMware Tanzu | Tile slug: `p-compliance-scanner` |
| Anti-Virus Scanning for VMware Tanzu Platform | Anti-Virus for VMware Tanzu | Tile slug: `p-clamav-addon` |
| File Integrity Monitoring for VMware Tanzu Platform | File Integrity Monitoring for VMware Tanzu | Tile slug: `p-fim-addon` |
| IPsec Encryption for VMware Tanzu Platform | IPsec for VMware Tanzu | Tile slug: `p-ipsec-addon` |
| App Autoscaler CLI Plugin for VMware Tanzu Platform | Pivotal App Autoscaler CLI Plugin | Tile slug: `pcf-app-autoscaler` |
| Platform Services for VMware Tanzu Platform | Tanzu Foundation Connector | Tile slug: `hub-tas-collector` |
| Cloud Service Broker for AWS/Azure/GCP | Tanzu Cloud Service Broker for AWS/Azure/GCP | |
| Concourse for VMware Tanzu | Concourse for PCF | CI/CD tile |

**Key rule:** "PCF" = legacy Pivotal branding pre-2019. "PAS" = post-Pivotal acquisition by VMware. "TAS" = post-2020 VMware rebrand. "Tanzu Platform for CF" = post-2024 Broadcom rebrand.

---

## Architecture Overview

### The Foundation Stack

A Tanzu Platform for Cloud Foundry deployment always consists of:

```
┌──────────────────────────────────────────────────────────────────┐
│  IaaS (vSphere/VCF, AWS, Azure, GCP, OpenStack, Alibaba Cloud)  │
├──────────────────────────────────────────────────────────────────┤
│  BOSH Director (deploys and manages all VMs)                     │
├──────────────────────────────────────────────────────────────────┤
│  Tanzu Operations Manager (GUI/API wrapping BOSH for operators)  │
├──────────────────────────────────────────────────────────────────┤
│  Tanzu Platform for CF (TAS) tile — the CF runtime               │
│    ├── Diego (container scheduler/orchestrator)                  │
│    ├── Gorouter (HTTP/S routing layer)                           │
│    ├── Cloud Controller (CAPI — REST API for CF)                 │
│    ├── UAA (identity, OAuth2/OIDC/SAML/LDAP)                    │
│    ├── CredHub (secret/credential store)                         │
│    ├── Loggregator (log aggregation, metrics)                    │
│    └── MySQL (BBS, CCDB, UAADB)                                  │
├──────────────────────────────────────────────────────────────────┤
│  Add-on tiles (RabbitMQ, GemFire, PostgreSQL, SCS, GenAI, …)    │
└──────────────────────────────────────────────────────────────────┘
```

**Key principle:** Ops Manager generates BOSH manifests from tile configuration and sends them to the BOSH Director. BOSH provisions VMs on the IaaS using CPI and deploys software on them. Operators interact through Ops Manager UI/API or the `om` CLI; platform engineers may also interact directly with BOSH CLI for advanced operations.

---

## BOSH Deep Dive

### What BOSH Does
BOSH is an open-source release engineering, deployment, and lifecycle management tool. It:
- Provisions VMs on any supported IaaS via Cloud Provider Interface (CPI)
- Deploys software from **BOSH releases** onto generic **stemcells**
- Monitors VM health and automatically resurrects failed VMs
- Performs rolling updates with configurable canary strategies
- Manages persistent disks so data survives VM re-creation

### BOSH Architecture Components

| Component | Role |
|---|---|
| **Director** | Core orchestrator. Coordinates agents, processes user requests, manages deployment state in Postgres DB. |
| **CLI (v2)** | Primary operator interface (`bosh` command). Replaces legacy bosh-init. Also used for `create-env` to bootstrap Director. |
| **CPI (Cloud Provider Interface)** | Abstraction layer between Director and IaaS. Handles stemcell/VM/disk operations. Available for vSphere, AWS, Azure, GCP, OpenStack, Alibaba Cloud, VirtualBox, Warden. |
| **Agent** | Runs on every deployed VM. Receives instructions from Director via NATS. Executes job templates, configures software, reports health. |
| **Health Monitor** | Monitors VM health via agent events. Triggers alerts or activates the Resurrector. |
| **Resurrector** | Automatically re-creates missing or unresponsive VMs when enabled. |
| **NATS (Message Bus)** | Lightweight pub-sub for Director↔Agent communication. |
| **Task Queue** | Postgres-backed async task queue between Director and Workers. |
| **Workers** | Execute tasks from the Task Queue. |
| **Blobstore** | Stores release artifacts, compiled packages, stemcells, logs. |
| **UAA** | OAuth2 provider for BOSH Director authentication. |
| **CredHub** | Co-located on Director VM. Stores and rotates deployment credentials. Variables in manifests (`((var-name))`) are resolved from CredHub at deploy time. |

### BOSH Key Concepts & Terminology

| Term | Definition |
|---|---|
| **Stemcell** | Generic VM image (Ubuntu Jammy, Ubuntu Noble) that BOSH clones and configures per deployment. Contains the OS + BOSH Agent. Versioned independently from releases. |
| **Release** | Collection of jobs, packages, and configuration needed to deploy a software component. Self-contained — no internet dependencies. Contains source packages compiled at deploy time or pre-compiled. |
| **Compiled Release** | A release with pre-compiled packages for a specific stemcell. Speeds up deployments by skipping compile step. |
| **Deployment** | A named collection of VMs described by a manifest. BOSH reconciles desired state (manifest) with actual state (running VMs). |
| **Deployment Manifest** | YAML file identifying releases, stemcells, instance groups, networks, update strategy. IaaS-agnostic (IaaS config lives in cloud config). |
| **Instance Group** | Collection of VMs (instances) running the same set of jobs. Equivalent to a server role. |
| **Instance** | A single VM running specific jobs from a release. |
| **Job (Release Job)** | A unit of work in a release — contains start/stop/drain scripts and Monit config. |
| **Package** | Vendored source code + compile scripts within a release. Packages can depend on other packages. |
| **Cloud Config** | YAML file defining IaaS-specific config: VM types, disk types, network definitions, AZs. Shared across all deployments managed by a Director. |
| **Runtime Config** | YAML file defining global addons applied to all deployments (e.g., IPsec, file integrity monitoring). |
| **Ops File** | YAML file with `replace` or `remove` operations applied to a base manifest. Used to customize deployments without editing the base manifest. |
| **CPI Config** | Defines multiple CPIs for multi-cloud Director setups. |
| **AZ (Availability Zone)** | Logical grouping of cloud resources. BOSH distributes instance groups across AZs for HA. |
| **Canary Instance** | First instance updated during a rolling deploy. Errors on canaries halt the deployment before impacting all instances. |
| **Errand** | Short-lived job that operators trigger on-demand (e.g., smoke-tests, service broker registration, database migrations). |
| **Links** | Mechanism for jobs to share connection data (IPs, ports, credentials) at deploy time without hardcoding. |
| **Variable** | Parameterized value in a manifest (`((my-password))`). Resolved from CredHub. Types: `password`, `certificate`, `rsa`, `ssh`. |
| **Orphaned Disk** | Persistent disk detached from a VM but not yet deleted. Garbage collected after ~5 days unless reattached. |
| **BBR (BOSH Backup and Restore)** | Framework + CLI for backing up BOSH Directors and deployments. Orchestrates backup/restore scripts defined by release authors. Backs up BOSH Director (including CredHub), CF deployments, and data service tiles. |
| **BOSH Lite** | Local Director configured with Warden CPI (containers as VMs). Used for development/testing. |
| **Jumpbox** | Hardened VM that provides SSH access to BOSH Director and deployed VMs. Best practice for security. |

### Deployment Manifest Structure

```yaml
name: my-deployment            # Required: deployment name

releases:
- name: cf                     # Release name
  version: latest              # Or specific version
  url: https://...             # Optional: upload from URL
  sha1: abc123                 # Integrity check

stemcells:
- alias: default
  os: ubuntu-jammy
  version: latest

update:
  canaries: 1                  # Canary instances per AZ
  max_in_flight: 1             # Max parallel non-canary updates
  canary_watch_time: 30000-600000
  update_watch_time: 30000-600000
  serial: false                # Parallel instance group updates

instance_groups:
- name: web
  azs: [z1, z2, z3]
  instances: 3
  jobs:
  - name: my-job
    release: my-release
    consumes:                  # Link consumption
      db: {from: db-link}
    provides:                  # Link provision
      web-endpoint: {as: web}
    properties:
      port: 8080
  vm_type: small
  stemcell: default
  persistent_disk_type: 10GB
  networks:
  - name: default
  lifecycle: service           # 'service' (long-running) or 'errand'

variables:
- name: my-db-password
  type: password
- name: my-cert
  type: certificate
  options:
    ca: my-ca
    common_name: example.com

tags:
  env: production
```

### Essential BOSH CLI Commands

```bash
# Environment management
bosh create-env bosh.yml --state state.json --vars-store creds.yml  # Bootstrap Director
bosh alias-env my-env -e 10.0.0.6 --ca-cert <(bosh int creds.yml --path /director_ssl/ca)
bosh -e my-env login

# Stemcells
bosh -e my-env stemcells
bosh -e my-env upload-stemcell ubuntu-jammy-xxx.tgz
bosh -e my-env delete-stemcell bosh-vsphere-esxi-ubuntu-jammy-go_agent/1.xxx

# Releases
bosh -e my-env releases
bosh -e my-env upload-release path/to/release.tgz
bosh -e my-env inspect-release cf/500.x

# Deployments
bosh -e my-env deploy manifest.yml --vars-file secrets.yml
bosh -e my-env deployments
bosh -e my-env -d my-deployment instances --ps   # Show processes
bosh -e my-env -d my-deployment vms
bosh -e my-env -d my-deployment logs --job web   # Download logs
bosh -e my-env -d my-deployment ssh web/0        # SSH to instance
bosh -e my-env -d my-deployment recreate web/0   # Recreate single VM
bosh -e my-env -d my-deployment restart          # Restart all jobs
bosh -e my-env -d my-deployment manifest         # Show current manifest

# Errands
bosh -e my-env -d cf run-errand smoke-tests
bosh -e my-env -d cf run-errand smoke-tests --when-changed

# Config management
bosh -e my-env update-cloud-config cloud-config.yml
bosh -e my-env update-runtime-config runtime-config.yml
bosh -e my-env configs

# Recovery
bosh -e my-env -d cf cloud-check      # Detect/fix inconsistencies
bosh -e my-env update-resurrection on # Enable auto-resurrection

# Ops files (variable interpolation)
bosh interpolate manifest.yml -o ops/scale-up.yml --vars-file vars.yml

# Cleanup
bosh -e my-env clean-up --all         # Remove unused releases/stemcells
bosh -e my-env disks --orphaned        # List orphaned disks
```

---

## Cloud Foundry Runtime Deep Dive

### CF Architecture Components

#### Routing Layer
| Component | VM | Role |
|---|---|---|
| **Gorouter** | router | Routes HTTP/S traffic to app containers. Queries Diego BBS for route tables. Supports WebSockets, back-end keep-alive, health checks. |
| **TCP Router** | router | Routes TCP traffic for non-HTTP workloads. |
| **Route Emitter** | diego-cell | Monitors LRP state; emits route registration/unregistration messages to Gorouter via NATS. |

#### App Lifecycle (Diego)
| Component | VM | Role |
|---|---|---|
| **Cloud Controller (CAPI)** | api | Central REST API. Maintains database of orgs, spaces, apps, services, buildpacks, routes. Directs Diego via nsync. |
| **Diego BBS** | diego-api | Brain of Diego. Maintains desired vs. actual LRP state. Triggers auctions when desired ≠ actual. Stores state in MySQL. |
| **Auctioneer** | scheduler | Distributes placement work to Cell Reps via auction algorithm based on available memory/disk. One leader at a time (via Locket). |
| **Cell Rep** | diego-cell | Represents a cell in auctions. Creates/manages Garden containers. Streams logs/metrics to Loggregator. Syncs state to BBS. |
| **Locket** | diego-api | Distributed lock and presence service. Ensures single-leader for auctioneer, BBS, etc. |
| **Executor/Garden** | diego-cell | Container runtime. Garden creates OS-level containers (runC on Linux, HCS on Windows). |
| **SSH Proxy** | scheduler | Brokers `cf ssh` connections to app instances. Checks CC for authorization. |

#### Authentication & Identity (UAA)
- OAuth2 authorization server and OpenID Connect identity provider
- Supports: OAuth 2.0, OpenID Connect 1.0, SAML 2.0, LDAP, SCIM 1.0
- Two UAA instances: one for BOSH Director, one for CF runtime
- Acts as SSO provider for Apps Manager, CF CLI, and bound apps
- UAAC (Ruby CLI) for admin operations: `uaac target`, `uaac token client get`, `uaac client add`

#### Secrets Management (CredHub)
- Co-located on BOSH Director VM and also deployed as part of CF
- Replaces plaintext credentials in BOSH manifests with `((variable))` references
- Supports: passwords, certificates, RSA keys, SSH keys, JSON blobs
- CF CredHub: apps access secrets via CredHub Service Broker; credentials never appear as plaintext in VCAP_SERVICES
- Credential rotation: operators trigger rotation via Ops Manager → CredHub tile settings

#### Logging & Metrics (Loggregator)
- **Loggregator Agent**: runs on every VM, forwards app logs and metrics to Doppler
- **Doppler**: collects and buffers log/metric envelopes
- **Traffic Controller / RLP (Reverse Log Proxy)**: provides streaming API and Firehose endpoint
- **Log Cache**: provides queryable, time-series cache of recent logs and metrics
- Developers stream logs: `cf logs my-app --recent` or `cf logs my-app` (tail)
- Nozzles: consumer processes that read from the Firehose (e.g., Datadog nozzle, Splunk nozzle)

#### Storage
- **Blobstore**: stores app packages (source zips), buildpack cache, droplets. Can be internal WebDAV or external S3/S3-compatible.
- **MySQL (PXC)**: backing store for CCDB, UAADB, BBS. Deployed as Percona XtraDB Cluster for HA.

### App Staging and Deployment Flow

```
Developer: cf push my-app
     │
     ▼
CF CLI → Cloud Controller API
     │   Creates app record, uploads package to blobstore
     ▼
Cloud Controller → Diego (via CC-Bridge/nsync)
     │   Requests staging task on a Diego Cell
     ▼
Diego Cell (staging)
     │   Downloads buildpacks and app package
     │   Runs buildpack detect → supply → finalize → release
     │   Creates DROPLET (tarball: compiled app + start command)
     │   Uploads droplet to blobstore
     ▼
Cloud Controller → Diego
     │   Creates DesiredLRP (long-running process) for app instances
     ▼
Diego Auctioneer → Cell Reps
     │   Auctions work; winning Cell creates Garden container
     ▼
Garden Container
     │   Downloads droplet, runs start command
     │   Registers health check
     ▼
Route Emitter → Gorouter
     │   Emits route registration (app.apps-domain.example.com → container IP:port)
     ▼
App is live and receiving traffic
```

### CF CLI Command Reference

```bash
# Authentication
cf login -a https://api.sys.example.com --skip-ssl-validation
cf target -o my-org -s my-space
cf auth username password                  # Non-interactive auth

# App management
cf push my-app                             # Push from current directory
cf push my-app -f manifest.yml            # Push with manifest
cf push my-app --docker-image nginx:latest # Push Docker image
cf push my-app -i 3 -m 512M -k 1G        # instances, memory, disk
cf apps                                    # List apps in space
cf app my-app                             # App status and URL
cf logs my-app --recent                   # Recent logs
cf logs my-app                            # Tail logs
cf scale my-app -i 5                      # Scale instances
cf scale my-app -m 1G                     # Scale memory
cf restart my-app                         # Restart app
cf restage my-app                         # Re-stage (rebuild droplet)
cf env my-app                             # Show environment variables
cf set-env my-app KEY value               # Set env var (needs restage)
cf delete my-app                          # Delete app
cf ssh my-app                             # SSH into first instance
cf ssh my-app -i 2                        # SSH into specific instance

# Service management
cf marketplace                            # Available service plans
cf create-service postgres small my-db   # Create service instance
cf bind-service my-app my-db             # Bind service to app
cf unbind-service my-app my-db
cf delete-service my-db
cf services                              # List service instances in space
cf service my-db                         # Service instance details
cf create-service-key my-db my-key       # Create service key (external access)
cf service-key my-db my-key             # Get service key credentials

# Org and Space management
cf orgs
cf create-org my-org
cf spaces
cf create-space my-space -o my-org
cf set-org-role username my-org OrgManager
cf set-space-role username my-org my-space SpaceDeveloper

# Routes and Domains
cf domains
cf create-domain my-org example.com
cf map-route my-app example.com --hostname myapp
cf unmap-route my-app example.com --hostname myapp
cf routes
cf delete-route example.com --hostname myapp

# Buildpacks
cf buildpacks
cf create-buildpack my-bp my-bp.zip 10
cf update-buildpack my-bp --enable

# Quotas
cf quotas
cf create-quota my-quota -m 50G -r 500 -s 20 --allow-paid-service-plans
cf set-quota my-org my-quota

# Isolation Segments
cf create-isolation-segment my-segment
cf enable-org-isolation my-org my-segment
cf set-space-isolation-segment my-space my-segment

# Network Policies (container-to-container)
cf add-network-policy source-app --destination-app target-app --port 8080 --protocol tcp
cf network-policies

# Security Groups
cf create-security-group my-sg rules.json
cf bind-security-group my-sg my-org my-space
cf running-security-groups
```

### CF Application Manifest (`manifest.yml`)

```yaml
applications:
- name: my-app
  memory: 512M
  disk_quota: 1G
  instances: 2
  buildpacks:
  - java_buildpack
  path: target/my-app.jar
  env:
    SPRING_PROFILES_ACTIVE: production
    JVM_OPTS: -Xmx400m
  services:
  - my-postgres-db
  - my-rabbitmq
  routes:
  - route: myapp.apps.example.com
  health-check-type: http
  health-check-http-endpoint: /actuator/health
  timeout: 60
  stack: cflinuxfs3   # or cflinuxfs4 (Ubuntu Noble)
  metadata:
    labels:
      environment: prod
```

### Orgs, Spaces, and RBAC

```
Cloud Foundry
└── Org (billing unit, quota holder, domain owner)
    ├── OrgManager   — manage spaces, members, quotas
    ├── OrgAuditor   — read-only view
    ├── BillingManager — manage billing (commercial)
    └── Space (deployment scope, isolation boundary)
        ├── SpaceManager    — manage space members
        ├── SpaceDeveloper  — push/manage apps and services
        └── SpaceAuditor    — read-only view
```

### Buildpacks

**Classic Buildpacks (System):**
- `java_buildpack` — Spring Boot, Tomcat, Grails, Kotlin
- `nodejs_buildpack` — Node.js/npm/yarn apps
- `ruby_buildpack` — Ruby/Rails/Sinatra
- `python_buildpack` — Python/pip
- `go_buildpack` — Go binaries
- `dotnet_core_buildpack` — .NET Core
- `php_buildpack` — PHP/Composer
- `staticfile_buildpack` — Nginx for static assets
- `binary_buildpack` — Pre-compiled binaries

**Cloud Native Buildpacks (CNB):**
- Lifecycle: detect → build → export OCI image
- Buildpacks are composable and versioned independently
- `pack` CLI for local testing

**Detection order:** CF tries buildpacks in priority order; first one where `detect` returns 0 wins. Specify explicitly in manifest to skip detection.

### Isolation Segments

Isolation segments partition Diego Cells into dedicated resource pools:
- Operators create segments: `cf create-isolation-segment`
- Assign segment to org: `cf enable-org-isolation`
- Assign segment to space: `cf set-space-isolation-segment`
- Apps in the space run only on Diego Cells tagged to that segment
- Separate Gorouter and HAProxy deployable per segment for network isolation
- Windows Diego Cells in isolation segments require separate TAS Windows tile installs

---

## Tanzu Operations Manager

### What Ops Manager Does
Ops Manager is a GUI/API application that streamlines deploying and configuring software to the cloud via BOSH. It:
- Represents products as **tiles** with configuration panes
- Generates BOSH deployment manifests from tile configuration
- Sends manifests to the BOSH Director
- Manages stemcell library and product upgrades
- Provides a GUI for the BOSH Director configuration itself

### Tile Lifecycle in Ops Manager
```
1. Download tile (.pivotal file) from Broadcom Support Portal (support.broadcom.com)
2. Import tile via Ops Manager UI or: om upload-product
3. Stage tile (add to installation): om stage-product
4. Configure tile via UI or: om configure-product --config product-config.yml
5. Upload required stemcell: om upload-stemcell
6. Apply Changes (triggers BOSH deploy): om apply-changes
7. Review errand output (smoke tests, broker registration)
```

### om CLI — Key Commands

```bash
# Authentication (env file: --env env.yml)
# env.yml: target / username / password (or client-id / client-secret)

# Product management
om -e env.yml products                      # List available products
om -e env.yml staged-products               # List staged products
om -e env.yml deployed-products             # List deployed products
om -e env.yml upload-product -p tile.pivotal
om -e env.yml stage-product -p cf -v 6.0.x
om -e env.yml configure-product -c config.yml
om -e env.yml apply-changes

# Stemcell management
om -e env.yml upload-stemcell -s stemcell.tgz
om -e env.yml stemcells                     # List available stemcells

# Director configuration
om -e env.yml configure-director -c director-config.yml

# Configuration extraction (for automation)
om -e env.yml staged-config -p cf           # Export tile config
om -e env.yml staged-director-config        # Export director config

# Credentials
om -e env.yml credentials -p cf -c .uaa.admin_client_credentials
om -e env.yml credential-references -p cf   # List all credential references

# Certificates
om -e env.yml generate-certificate -d "*.apps.example.com,*.sys.example.com"
om -e env.yml update-ssl-certificate --certificate-pem cert.pem --private-key-pem key.pem

# BOSH environment access
om -e env.yml bosh-env                      # Print BOSH env vars (for `source`)

# Diagnostic info
om -e env.yml diagnostic-report            # Full installation health report
om -e env.yml pending-changes              # What would be deployed

# Revert / delete
om -e env.yml delete-product -p my-tile -v 1.0.0
om -e env.yml revert-staged-changes
```

### IaaS Support
Ops Manager and BOSH support the following IaaS platforms:
- **VMware vSphere / VMware Cloud Foundation (VCF)** — primary enterprise target
- **AWS** — full support; reference architectures available
- **Azure** — full support
- **GCP** — full support
- **OpenStack** — supported
- **Alibaba Cloud** — supported via CPI

---

## Platform Automation Toolkit

Platform Automation Toolkit (PAT) provides Concourse task definitions and Docker images to automate the full lifecycle of a Tanzu foundation (install, upgrade, configure, backup).

### Key Tasks
| Task | Description |
|---|---|
| `create-vm` | Deploy Ops Manager VM on IaaS |
| `configure-authentication` | Set up Ops Manager auth (internal/SAML/LDAP) |
| `configure-director` | Apply director configuration |
| `configure-product` | Apply product tile configuration |
| `upload-product` | Upload tile `.pivotal` to Ops Manager |
| `stage-product` | Stage product for deployment |
| `upload-stemcell` | Upload stemcell to Ops Manager |
| `apply-changes` | Trigger full apply-changes |
| `export-installation` | Export full installation for backup |
| `import-installation` | Restore installation from export |
| `delete-installation` | Wipe an installation |
| `run-bosh-errand` | Run errand via BOSH CLI tunneled through Ops Manager |
| `download-product` | Download tile from Broadcom support using `pivnet` or direct |

### Pipeline Pattern
```yaml
# Typical upgrade pipeline structure:
jobs:
- name: upgrade-opsman
  plan:
  - get: platform-automation-image
  - get: platform-automation-tasks
  - get: state                        # Terraform/IaaS state file
  - get: config                       # Git repo with env configs
  - task: download-opsman             # Get new OVA
  - task: upgrade-opsman              # Redeploy Ops Manager VM
  - task: apply-director-changes      # Apply director config

- name: upgrade-tas
  plan:
  - task: upload-and-stage-product
  - task: configure-product
  - task: apply-changes
  - task: run-smoke-tests
```

**Secrets management in PAT pipelines:**
- Credentials stored in CredHub or Vault
- Interpolated at runtime using `credhub interpolate` or `om interpolate`
- Config files use `((credhub-path))` placeholders

---

## Data Services on Tanzu Platform for CF

All data services are deployed as BOSH-managed tiles through Ops Manager. Each provides an Open Service Broker API implementation accessible via `cf marketplace`.

### VMware Tanzu for Postgres on Cloud Foundry
- Patroni-managed HA PostgreSQL (replaced pg_auto_failover since v10)
- Plans: single instance, HA with replication (ha-2-servers, etc.)
- VectorDB support for AI/GenAI workloads
- Backup/restore via BBR-compatible scripts
- TLS encryption for service bindings
```bash
cf create-service postgres ha-2-servers my-db
cf bind-service my-app my-db
```

### VMware Tanzu for MySQL on Cloud Foundry
- Percona XtraDB Cluster-based HA MySQL
- BBR-compatible backup/restore
- Disaster recovery built-in
- TLS for all connections and intra-cluster traffic

### VMware Tanzu RabbitMQ on Tanzu Platform
- Open-source RabbitMQ operator with enterprise management
- Supports streams for high-throughput event streaming
- Enhanced replication for disaster recovery
- Erlang OTP and Cluster Operator managed

### VMware Tanzu GemFire on Tanzu Platform
- In-memory data grid (IMDG) for high-volume, low-latency workloads
- Trusted by MasterCard for billions of daily transactions
- VectorDB support for RAG/GenAI applications
- Multi-site replication for geo-redundancy

### VMware Tanzu for Valkey (formerly Redis) on Tanzu Platform
- On-demand Redis/Valkey instances
- Plans: shared-vm (multi-tenant), dedicated-vm (single-tenant)
- TLS support for HA instances
- Disaster recovery with enhanced replication

### Spring Cloud Services (SCS) for VMware Tanzu
- **Config Server**: Centralized external configuration backed by Git, Vault, or CredHub. Apps consume via Spring Cloud Config Client.
- **Service Registry**: Eureka-based service discovery. Apps register themselves and discover other services.
- Deployed as on-demand CF app instances via tile

```bash
cf create-service p.config-server standard my-config-server \
  -c '{"git": {"uri": "https://github.com/my-org/config-repo"}}'
cf bind-service my-app my-config-server
```

### Spring Cloud Gateway for VMware Tanzu
- Managed API gateway deployed as CF service instances
- Route configuration, circuit breaking, rate limiting, SSO
- Operators define routes; developers provision instances

---

## AI Services on Tanzu Platform (GenAI)

GenAI on Tanzu Platform for Cloud Foundry (tile slug: `genai`) enables LLM integration natively via the CF service broker pattern.

### Architecture
- LLMs hosted on Tanzu Platform VMs, lifecycle managed by Ops Manager
- Supports: on-platform models (Ollama, vLLM with CPU or GPU), external models (OpenAI, Google, Anthropic)
- Model Context Protocol (MCP) agent support — MCP agents deployed to CF inherit platform-level auth, secure service connectivity, and scalability
- VectorDB integration via Tanzu GemFire, Postgres, Greenplum

### Developer Workflow
```bash
# Provision AI service
cf create-service genai standard my-llm -c '{"model": "llama3"}'

# Bind to app (credentials appear in VCAP_SERVICES)
cf bind-service my-ai-app my-llm

# App receives endpoint + API key via environment
# Supports Spring AI, LangChain4j, LangChain Python auto-configuration
```

### RAG Pattern on Tanzu
```
App → cf bind-service → Tanzu Postgres (VectorDB) + GenAI LLM service
     ↑
  cf push (with Spring AI or LangChain dependency)
  Platform handles auth, secrets, scaling, CVE patching
```

---

## Security and Compliance

### App Security Groups (ASGs)
- Whitelist rules controlling egress traffic from app containers
- Two sets: **running** (applies to running apps), **staging** (applies during staging)
- Rules specify: protocol, destination CIDR, port ranges
- Default: apps cannot reach anything not explicitly allowed
```bash
# rules.json example:
# [{"protocol":"tcp","destination":"10.0.0.0/8","ports":"5432,3306"}]
cf create-security-group db-access rules.json
cf bind-running-security-group db-access  # Global
cf bind-security-group db-access my-org my-space  # Scoped
```

### Container-to-Container (C2C) Networking
- Apps communicate directly without going through Gorouter
- Uses overlay network (Silk CNI or NSX-T)
- Policies explicitly allow specific source→destination app communication on given port/protocol
- Logging of C2C traffic for security audit
```bash
cf add-network-policy frontend --destination-app backend --port 8080 --protocol tcp
```

### CredHub
- All service binding credentials stored in CredHub instead of CCDB when CredHub Service Broker enabled
- App containers receive a `credhub-ref` instead of plaintext credentials
- Mutual TLS between app containers and CredHub using platform-issued certificates
- Rotation: `cf unbind-service` + `cf bind-service` regenerates credentials

### IPsec Encryption for VMware Tanzu Platform
- Encrypts all VM-to-VM communication within a foundation
- Deployed as a BOSH addon via runtime config
- Uses strongSwan IKEv2 with rotating certificates managed by CredHub

### UAA Identity Integration
- External IdP: SAML 2.0 (ADFS, Okta, PingFederate, Azure AD)
- External user store: LDAP/Active Directory
- Token format: JWT (signed), configurable expiry
- Scopes map to CF roles (cloud_controller.read, cloud_controller.write, etc.)

---

## Networking Architecture

### External Traffic Flow
```
User Browser / curl
    ↓ HTTPS (443)
Load Balancer (IaaS-managed: ALB/ELB, Azure LB, NSX LB)
    ↓
Gorouter (HTTP router VM)
    ↓ HTTP (8080) via overlay network
Diego Cell → Garden Container (app instance)
```

### DNS Requirements
Two domains required:
- **System domain** (`sys.example.com`): CF API, UAA, Apps Manager, Doppler, Log Cache → `*.sys.example.com`
- **Apps domain** (`apps.example.com`): pushed apps → `*.apps.example.com`
Both must wildcard-resolve to Gorouter (or load balancer in front of Gorouters)

### BOSH DNS
- All CF components resolve each other via BOSH DNS (`q-s0.web.default.cf.bosh`)
- Service discovery for links — jobs discover their dependencies via DNS aliases
- Client-side load balancing built into BOSH DNS

---

## Troubleshooting Guide

### Common Staging Failures
| Error | Likely Cause | Resolution |
|---|---|---|
| `Staging error: no compatible cell` | No Diego Cells with sufficient memory/disk | `bosh -d cf instances --ps` to check cell health; scale cells |
| `Buildpack detect failed` | No buildpack matched app type | Specify buildpack in manifest or `cf push -b` |
| `Failed to compile droplet` | Build failure in buildpack | Check `cf logs my-app --recent` for stack trace |
| `Staging timed out after 900 seconds` | Large app / slow download | Increase `cc.staging_timeout_in_seconds` or use compiled release |
| `No space` on disk | Blobstore full or cell ephemeral disk full | `bosh -d cf clean-up` or scale cell disk |

### Common Runtime Issues
| Symptom | Investigation | Commands |
|---|---|---|
| App keeps crashing | Check app logs and exit codes | `cf logs app --recent`, `cf events app` |
| 502 Bad Gateway | Gorouter can't reach app container | `cf app app` — check running instances; check ASGs |
| Service binding fails | Broker not registered or plan unavailable | `cf marketplace`, `cf service-brokers` |
| `cf push` stuck | Check CC worker, Diego BBS | `bosh -d cf instances`, check loggregator |
| High memory usage on cells | App memory leaks or undersized quota | `bosh -d cf vms --vitals` |

### BOSH-Level Troubleshooting
```bash
# Check all tasks (look for recent failures)
bosh -e prod tasks --recent 20

# Get full task output
bosh -e prod task <task-id> --debug

# Check all instances and their process state
bosh -e prod -d cf instances --ps

# Check VM vitals (CPU, memory, disk)
bosh -e prod -d cf vms --vitals

# SSH and check monit status
bosh -e prod -d cf ssh cloud_controller/0
# On VM:
sudo /var/vcap/bosh/bin/monit summary
sudo tail -f /var/vcap/sys/log/cloud_controller_ng/cloud_controller_ng.log

# Cloud check (reconcile IaaS state)
bosh -e prod -d cf cloud-check
```

### Ops Manager-Level Troubleshooting
```bash
# Full diagnostic report
om -e env.yml diagnostic-report > report.json

# Check pending changes
om -e env.yml pending-changes

# Get specific tile logs
om -e env.yml installation-log  # Last apply-changes log

# Check credentials (for smoke test debugging)
om -e env.yml credentials -p cf -c .uaa.admin_credentials
```

---

## Upgrade Strategy

### General Foundation Upgrade Order
1. **Ops Manager** (patch → minor upgrades)
2. **BOSH Director tile** (configured in Ops Manager)
3. **Stemcells** (upload new stemcell to Ops Manager)
4. **Tanzu Platform for CF (TPCF)** tile
5. **Add-on tiles** (data services, security tiles) — order per dependency

### Key Upgrade Principles
- **Canary updates**: BOSH updates one VM first; errors halt the upgrade
- **Max in flight**: controls parallelism; `max_in_flight: 4` updates 4 VMs simultaneously
- **Rolling updates**: CF supports zero-downtime upgrades for apps when cells are updated one-by-one
- **Stemcell-only updates**: operators can upgrade just the OS without changing CF version using `Apply Stemcell Updates` in Ops Manager
- **Platform Automation Toolkit**: recommended for production — automated, repeatable, auditable pipeline-based upgrades
- Always review **Breaking Changes** section of release notes before upgrading

### BBR Backup Before Upgrade
```bash
# Backup BOSH Director
BOSH_CLIENT=ops_manager BOSH_CLIENT_SECRET=<secret> \
  bbr director --host <director-ip> --username bbr backup

# Backup CF deployment
bbr deployment -e <bosh-director> -d cf backup
```

---

## Broadcom Support & Resources

### Documentation
- **Broadcom TechDocs (official)**: https://techdocs.broadcom.com/us/en/vmware-tanzu/platform.html
- **Cloud Foundry OSS Docs**: https://docs.cloudfoundry.org
- **BOSH OSS Docs**: https://bosh.io/docs
- **Broadcom Support Portal (tile downloads, KB)**: https://support.broadcom.com
- **Knowledge Base (Broadcom)**: https://knowledge.broadcom.com
- **om CLI GitHub**: https://github.com/pivotal-cf/om
- **CF CLI GitHub**: https://github.com/cloudfoundry/cli

### Component Version Compatibility
- Ops Manager version must be compatible with TPCF/TAS version (check compatibility matrix in TechDocs)
- Stemcell OS versions: Ubuntu Jammy (22.04), Ubuntu Noble (24.04) — check tile requirements
- Java Buildpack version determines JDK/JRE versions available; pin explicitly for stability

### Broadcom Subscription & Licensing (post-acquisition)
- Products accessed via Broadcom Support Portal (replaces Pivotal Network / TanzuNet)
- Tanzu entitlements bundled into VMware Cloud Foundation (VCF) subscriptions in many cases
- Enterprise License Agreement (ELA) covers full Tanzu portfolio
- Community editions and trials available for some components via OSS

---

## Quick Reference: Key File Formats

### BOSH Cloud Config Structure
```yaml
azs:
- name: z1
  cloud_properties: {datacenters: [{name: dc1, clusters: [{cluster1: {resource_pool: rp1}}]}]}

vm_types:
- name: small
  cloud_properties: {cpu: 2, ram: 4096, disk: 20480}
- name: large
  cloud_properties: {cpu: 8, ram: 32768, disk: 102400}

disk_types:
- name: 10GB
  disk_size: 10240
  cloud_properties: {type: thin}

networks:
- name: default
  type: manual
  subnets:
  - az: z1
    range: 10.0.1.0/24
    gateway: 10.0.1.1
    dns: [8.8.8.8]
    static: [10.0.1.10 - 10.0.1.30]
    reserved: [10.0.1.0 - 10.0.1.9]
    cloud_properties: {name: "VM Network"}

compilation:
  workers: 4
  reuse_compilation_vms: true
  az: z1
  vm_type: small
  network: default
```

### Tile Configuration File (for om configure-product)
```yaml
product-name: cf
product-properties:
  .cloud_controller.system_domain:
    value: sys.example.com
  .cloud_controller.apps_domain:
    value: apps.example.com
  .uaa.service_provider_key_credentials:
    value:
      cert_pem: |
        -----BEGIN CERTIFICATE-----
        ...
      private_key_pem: ((uaa-key))
  .properties.networking_point_of_entry:
    value: external_ssl
network-properties:
  network:
    name: deployment
  other_availability_zones:
  - name: z1
  - name: z2
  - name: z3
  singleton_availability_zone:
    name: z1
resource-config:
  router:
    instances: 2
    instance_type: {id: automatic}
  diego-cell:
    instances: 4
    instance_type: {id: automatic}
errand-config:
  smoke_tests:
    post-deploy-state: true
```
