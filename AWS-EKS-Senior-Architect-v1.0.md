<div align="center">

# 🎯 AWS / EKS Senior Architect

### Interview Prep · **v1.0**

`AWS` `EKS` `Karpenter` `ArgoCD` `Helm` `External Secrets` `IAM` `Networking` `GitOps`

*Single-file study manual for senior-software-developer & solution-architect rounds.*
*Skim the architecture · drill the steps · run the questions.*

**Last updated:** Apr 30, 2026

---

</div>

> [!TIP]
> **How to use this doc** — read top-to-bottom once for the map; on study days, jump via the TOC; the night before, re-read **§9 Day-of checklist** + **App F elevator pitch**.

## 📑 Table of contents

| § | Section | Purpose | ~Read time |
|---|---|---|---|
| 1 | [🏗️  Architecture overview](#1-️-architecture-overview) | Multi-account AWS layout & components | 5 min |
| 2 | [🛠️  End-to-end setup (Phases 1–10)](#2-️-end-to-end-setup-in-order) | Sequenced build instructions | 15 min |
| 3 | [📊  Workflow diagram](#3-workflow-diagram-ascii) | ASCII reference for whiteboarding | 2 min |
| 4 | [⚡  Cheat-sheet: core services](#4-cheat-sheet-core-services--when-to-pick-what) | Quick disambiguation table | 3 min |
| 5 | [❓  Technical Q&A](#5-technical-interview-questions) | 20 drillable questions w/ answers | 20 min |
| 6 | [⭐  STAR behavioural stories](#6-star-behavioural-questions) | 8 ready-to-tell stories | 15 min |
| 7 | [🏢  FAANG-style questions](#7-top-faang-style-questions) | 20 hardest interview prompts | 10 min |
| 8 | [⚠️  Pitfalls & gotchas](#8-️-common-pitfalls--gotchas-to-mention) | Senior-level talking points | 5 min |
| 9 | [📅  Day-of-interview checklist](#9--day-of-interview-checklist) | Morning-of routine | 2 min |
| A | [🧰  Practical commands & manifests](#appendix-a--practical-commands--manifests-whiteboard-ready) | eksctl, Karpenter, ArgoCD, ESO, Helm, kubectl | reference |
| B | [🔬  Deep-dive answers to FAANG questions](#appendix-b--deep-dive-answers-to-selected-faang-questions) | 4 long-form designs | 25 min |
| C | [🛡️  Security baseline](#appendix-c--security-baseline-one-page) | One-page checklist | 3 min |
| D | [🚨  DR / backup playbook](#appendix-d--disaster-recovery--backups-talking-points) | RTO/RPO talking points | 5 min |
| E | [⭐  Bonus STAR stories](#appendix-e--two-more-star-stories-extra-ammo) | 2 backup stories | 5 min |
| F | [🎤  90-second elevator pitch](#appendix-f--recap-30-second-elevator-pitch-for-whats-your-stack) | Memorise this | 2 min |

---

## 1. 🏗️ Architecture overview

> [!NOTE]
> **TL;DR** — Split AWS accounts by purpose (network, security, shared-services, app). One EKS cluster per app account, Karpenter for nodes, ArgoCD for delivery, Pod Identity for AWS auth, External Secrets for secrets.

A typical mid-large enterprise EKS platform is split across **multiple AWS accounts** for blast-radius isolation. The minimum useful split is:

| Account | Purpose | Owns |
|---|---|---|
| **Network account** | Shared connectivity backbone | Transit Gateway, Internet Gateway, NAT Gateways, VPN, Route53 zones, central CIDR block |
| **Security / log archive** | Audit, central logging, IAM Identity Center | CloudTrail org trail, Config aggregator, S3 buckets for logs, KMS keys |
| **Shared services** | Cluster-wide tools | Container registries (ECR), CI/CD runners, monitoring stack, ArgoCD control plane |
| **Application account(s)** | Workloads — one per env (dev / stg / prod) or per business unit | EKS cluster, app workloads, app-specific S3/RDS/EFS, IAM roles for the app |

**Connectivity:** application VPCs attach to a **Transit Gateway** in the network account → TGW routes traffic to other VPCs and to the corporate VPN gateway. Traffic to the public internet exits through NAT Gateways in private subnets, or through the IGW in public subnets for ALBs.

**Compute:** EKS clusters with **Karpenter** for elastic node provisioning (replaces the legacy Cluster Autoscaler + ASG model — Karpenter provisions nodes directly via EC2 fleet API, faster and cheaper).

**Delivery:** Application Helm charts live in Git → **ArgoCD** in each cluster watches the repo and reconciles desired state.

**Identity:** Pods authenticate to AWS via **EKS Pod Identity** (the modern replacement for IRSA — simpler, no OIDC trust policy on every role).

**Secrets:** **External Secrets Operator (ESO)** pulls from AWS Secrets Manager / SSM Parameter Store and projects them as native Kubernetes Secrets.

---

## 2. 🛠️ End-to-end setup, in order

> [!IMPORTANT]
> **The 10-phase build order:** Network → IAM → EKS bootstrap → Karpenter → ArgoCD → External Secrets → EFS → Load Balancers → App onboarding → Day-2 ops.
> **Order matters.** Each phase depends on the previous. Skipping ahead = retrofit pain.

### 📡 Phase 1 — Network foundations (in the network account)

1. **CIDR planning.** Reserve a parent supernet (e.g. `10.0.0.0/8`). Carve non-overlapping `/16`s per VPC. Plan for at least 3 AZs × 2 subnet tiers (public + private) per VPC. Leave room (`/20` per subnet is comfortable).
2. **Create VPCs** in network and each application account. Tag for env / owner.
3. **Transit Gateway** in network account. Share via **Resource Access Manager (RAM)** to application accounts.
4. **Attach** each application VPC to the TGW.
5. **Routes:** in each VPC's private route table → `0.0.0.0/0` to NAT Gateway → TGW route to network account → TGW → IGW for egress (or NAT in network account if doing centralised egress).
6. **Internet Gateway** in network or app account depending on egress model:
   - Decentralised: each app VPC has its own IGW + NAT
   - Centralised egress: only network VPC has IGW + NAT, others route through TGW
7. **VPN:** Site-to-Site VPN attached to TGW (Customer Gateway + VPN Connection). Two tunnels per connection for HA. BGP for dynamic routing.
8. **Security Groups:** start with a baseline that **denies inbound by default** and allows only what's required between tiers. Reference SGs by ID, not CIDR, when both endpoints are in AWS.
9. **Route53:** private hosted zones associated with each VPC for internal `*.internal` names.

### 🔐 Phase 2 — IAM & permissions

1. **Identity Center (SSO)** for human access; one permission set per role (Admin, ReadOnly, Developer, Operator).
2. **IAM roles for EKS cluster:**
   - `eksClusterRole` (used by control plane)
   - `eksNodeInstanceRole` (only if using managed node groups; not needed for Karpenter-only clusters except for the Karpenter controller's node role)
3. **Pod Identity Association** (newer, preferred over IRSA):
   - Install the **EKS Pod Identity Agent** add-on
   - Create an IAM role with the trust policy `pods.eks.amazonaws.com`
   - Associate it: `aws eks create-pod-identity-association --cluster-name X --service-account my-sa --namespace my-ns --role-arn ...`
   - Pod assumes the role automatically; no annotation, no OIDC trust dance.
4. **Cross-account access:** application IAM roles in app accounts trust the network/security accounts via `sts:AssumeRole`. Tag-based ABAC for fine-grained access.
5. **Permission boundaries** on developer-creatable roles — caps the worst case.
6. **KMS keys:** customer-managed, with key policies referencing the EKS cluster's encryption key alias. Rotate annually.

### ☸️ Phase 3 — EKS cluster bootstrap

1. **Create cluster** (Terraform / CDK / eksctl). Use private endpoint with public-via-allowlist if external `kubectl` is needed.
2. **Add-ons** (managed): VPC CNI, kube-proxy, CoreDNS, EKS Pod Identity Agent, EBS CSI driver, EFS CSI driver, AWS Load Balancer Controller.
3. **CoreDNS sizing:** scale replicas to 2 minimum, set HPA for high-throughput clusters. Configure NodeLocal DNS Cache to reduce CoreDNS load.
4. **VPC CNI:** enable **prefix delegation** (`ENABLE_PREFIX_DELEGATION=true`) to massively increase pod-density per node. Enable **WARM_PREFIX_TARGET** so node startup doesn't block on ENI ops.
5. **Logging:** enable cluster control-plane logs → CloudWatch (api, audit, authenticator, controllerManager, scheduler).
6. **kube-system network policies** to restrict pod-to-pod traffic by default once steady-state.

### 🚀 Phase 4 — Karpenter (autoscaling)

1. **Install** via Helm chart from `oci://public.ecr.aws/karpenter/karpenter`.
2. **IAM:** Karpenter controller role (Pod Identity), and a **node IAM role** Karpenter assigns to each provisioned EC2.
3. **Subnet & SG discovery:** tag subnets and security groups with `karpenter.sh/discovery=<cluster>`.
4. **NodePool** (replaces old `Provisioner`):
   ```yaml
   apiVersion: karpenter.sh/v1
   kind: NodePool
   metadata: { name: default }
   spec:
     template:
       spec:
         requirements:
           - key: kubernetes.io/arch
             operator: In
             values: [amd64, arm64]
           - key: karpenter.k8s.aws/instance-category
             operator: In
             values: [c, m, r]
           - key: karpenter.sh/capacity-type
             operator: In
             values: [spot, on-demand]
         nodeClassRef:
           group: karpenter.k8s.aws
           kind: EC2NodeClass
           name: default
     disruption:
       consolidationPolicy: WhenUnderutilized
       expireAfter: 720h
   ```
5. **EC2NodeClass:** AMI family (`AL2023`), block device mappings, user-data, tags.
6. **Mixed Spot + On-Demand:** prefer Spot for stateless workloads with PodDisruptionBudgets; use on-demand for system workloads (Karpenter itself, CoreDNS, ArgoCD).
7. **Consolidation:** Karpenter actively re-packs workloads onto fewer / cheaper nodes — explain this is why it beats Cluster Autoscaler.

### 🔄 Phase 5 — ArgoCD (GitOps)

1. **Install** in `argocd` namespace (Helm chart).
2. **Bootstrap repo structure:**
   ```
   gitops/
     ├─ apps/                    # one folder per app
     │   └─ payments/
     │      ├─ Chart.yaml
     │      └─ values-{dev,stg,prod}.yaml
     ├─ argocd/                  # ArgoCD app definitions
     │   ├─ apps-app.yaml         # the "app of apps"
     │   └─ apps/                 # one Application per workload
     └─ platform/                # cluster add-ons (Karpenter, ESO, ALB ctrl)
   ```
3. **App of Apps:** the root `Application` points at `argocd/apps/` and reconciles every child Application from there.
4. **Sync policy:** `automated: prune: true, selfHeal: true` for non-prod; manual sync for prod (or controlled via PR).
5. **SSO** via Identity Center / OIDC. RBAC by team (`role:team-payments` can sync only `payments-*` apps).
6. **Notifications** (Slack) on sync / health changes.

### 🔑 Phase 6 — External Secrets Operator (secrets)

1. **Install** ESO Helm chart.
2. **Pod Identity** the ESO controller to a role that has `secretsmanager:GetSecretValue` and `ssm:GetParameter` on the relevant resources.
3. **ClusterSecretStore** referencing AWS:
   ```yaml
   apiVersion: external-secrets.io/v1beta1
   kind: ClusterSecretStore
   metadata: { name: aws-secrets }
   spec:
     provider:
       aws:
         service: SecretsManager
         region: us-east-1
         auth:
           jwt:
             serviceAccountRef:
               name: external-secrets
               namespace: external-secrets
   ```
4. **ExternalSecret** in app namespace pulls one or more keys → projects as a Kubernetes `Secret`.
5. **Rotation:** AWS Secrets Manager rotates upstream → ESO refresh interval (e.g. `1h`) projects new value → app reads from secret. Trigger pod rolling restart with **Reloader** controller or via `secretObjects` annotations.

### 💾 Phase 7 — Storage (EFS)

1. **Create EFS** file system (encrypted with CMK).
2. **Mount targets** in each private subnet (one per AZ).
3. **Security group** allowing TCP 2049 from cluster pod CIDR.
4. **EFS CSI driver** (managed add-on).
5. **StorageClass:**
   ```yaml
   apiVersion: storage.k8s.io/v1
   kind: StorageClass
   metadata: { name: efs-sc }
   provisioner: efs.csi.aws.com
   parameters:
     provisioningMode: efs-ap
     fileSystemId: fs-xxxx
     directoryPerms: "700"
   ```
6. **PVC + PV** per workload that needs ReadWriteMany (e.g. shared assets, model cache).

### ⚖️ Phase 8 — Load balancers

| Type | Use case | Layer | Key features |
|---|---|---|---|
| **ALB** | HTTP/HTTPS apps, path/host-based routing, WAF, OIDC | L7 | Listener rules, Target Group health checks, WAF, OIDC auth |
| **NLB** | TCP/UDP, low-latency, static IP, TLS passthrough | L4 | Source-IP preservation, very high throughput |
| **CLB** | Legacy only | L4/L7 | Avoid for new work |

1. **AWS Load Balancer Controller** (managed add-on) reconciles `Ingress` (→ ALB) and `Service type=LoadBalancer` (→ NLB).
2. **Target type:**
   - **IP mode** (recommended for EKS): targets are pod IPs; LB sends traffic directly to pods, bypassing kube-proxy. Required for Fargate.
   - **Instance mode:** targets are nodes; kube-proxy forwards to pods. Higher latency, useful only with NodePort services.
3. **Ingress example:**
   ```yaml
   annotations:
     kubernetes.io/ingress.class: alb
     alb.ingress.kubernetes.io/scheme: internet-facing
     alb.ingress.kubernetes.io/target-type: ip
     alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
     alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:...
     alb.ingress.kubernetes.io/healthcheck-path: /healthz
   ```

### 📦 Phase 9 — Application onboarding (the developer-facing flow)

1. **Repo template:** `app-template/` with Dockerfile, Helm chart skeleton, `.github/workflows/`, `argocd/` overlay.
2. **CI pipeline** (GitHub Actions or GitLab):
   - On push: lint → test → build container → push to ECR → bump tag in `gitops/apps/<app>/values-<env>.yaml` → open PR.
3. **GitOps sync:** PR is reviewed → merge to `main` → ArgoCD detects change within `~3 min` → applies new image tag → rolling update.
4. **Onboarding checklist** new app must pass before going to prod:
   - Liveness + readiness probes
   - Resource requests + limits set
   - PodDisruptionBudget defined
   - HPA or KEDA scaler configured
   - NetworkPolicy explicit (no default `allow-all`)
   - SecurityContext: `runAsNonRoot`, `readOnlyRootFilesystem`, drop all capabilities
   - Logs to stdout/stderr (no files-in-pod)
   - Metrics endpoint scraped by Prometheus
   - Image scanned (Trivy / ECR scan)
   - SBOM published

### 📈 Phase 10 — Observability & Day 2

| Concern | Tool | What it does |
|---|---|---|
| Metrics | **Prometheus + AMP** (or Datadog) | Scrape pods, node-exporter, kube-state-metrics |
| Logs | **Fluent Bit → CloudWatch** (or OpenSearch) | Stream container logs |
| Traces | **OpenTelemetry → AWS X-Ray** (or Jaeger) | Distributed tracing |
| Dashboards | **Grafana** | Service-level dashboards |
| Alerts | **Alertmanager / PagerDuty** | SLO breaches, error budgets |
| Cost | **Kubecost** + AWS Cost Explorer | Per-namespace cost, Karpenter waste |
| Drift | **AWS Config + ArgoCD drift detection** | Detect manual changes |

---

## 3. 📊 Workflow diagram (ASCII)

```
                                         ┌────────────────────────────┐
                                         │      DEVELOPER LAPTOP      │
                                         └──────────────┬─────────────┘
                                                        │ git push
                                                        ▼
                          ┌──────────────────────────────────────────────────┐
                          │                  GITHUB                          │
                          │  app-repo/  →  CI (build, test, push image)      │
                          │            →  PR bumps tag in gitops repo        │
                          │  gitops/   →  source of truth for cluster state  │
                          └──────────────┬───────────────────┬───────────────┘
                                         │                   │
                                         ▼                   ▼
                              ┌────────────────────┐    ┌─────────────────┐
                              │     ECR (image)    │    │ ArgoCD (in EKS) │
                              │   in shared-svcs   │    │  watches gitops │
                              └────────────────────┘    └────────┬────────┘
                                                                 │ apply
                                                                 ▼
┌─────────── NETWORK ACCOUNT ──────────────┐  ┌──────────────── APPLICATION ACCOUNT ────────────────┐
│                                           │  │                                                    │
│   ┌─────────┐  ┌────────┐  ┌──────────┐   │  │   ┌──────────────────────────────────────────┐    │
│   │  IGW    │  │Transit │  │Site-to-  │   │  │   │              EKS CLUSTER                  │    │
│   │  / NAT  │──│ Gateway│──│Site VPN  │   │  │   │  ┌─────────────┐  ┌─────────────────────┐│    │
│   └─────────┘  └────┬───┘  └──────────┘   │  │   │  │  CoreDNS    │  │ AWS LB Controller   ││    │
│                     │                     │  │   │  └─────────────┘  └──────────┬──────────┘│    │
│   ┌─────────┐  ┌────┴────┐                │  │   │  ┌─────────────┐  ┌──────────┴──────────┐│    │
│   │Route53  │  │   RAM   │  share TGW     │  │   │  │ Karpenter   │  │   ArgoCD            ││    │
│   │private  │  │         │  cross-account │  │   │  │ NodePools   │  │   (GitOps engine)   ││    │
│   └─────────┘  └────┬────┘                │  │   │  └──────┬──────┘  └─────────────────────┘│    │
│                     │                     │  │   │         │                                │    │
│                     │                     │  │   │  ┌──────▼──────┐  ┌─────────────────────┐│    │
│                     │ TGW attachment      │──┼──▶│  │  EC2 nodes  │  │ External Secrets Op ││    │
│                     │                     │  │   │  │ (Spot+OD)   │  │  ←── AWS Secrets Mgr││    │
│                     │                     │  │   │  └──────┬──────┘  └─────────────────────┘│    │
│                     │                     │  │   │         │                                │    │
│                     │                     │  │   │   ┌─────▼─────────────────────────┐      │    │
│                     │                     │  │   │   │   APP PODS (with PodIdentity) │      │    │
│                     │                     │  │   │   │   ─ EFS PVC                    │      │    │
│                     │                     │  │   │   │   ─ Service → Target Group     │      │    │
│                     │                     │  │   │   └─────┬─────────────────────────┘      │    │
│                     │                     │  │   └─────────┼──────────────────────────────────│    │
│                     │                     │  │             │                                  │    │
│                     │                     │  │   ┌─────────▼──────────┐  ┌──────────┐        │    │
│                     │                     │  │   │  ALB (L7 ingress)  │  │   NLB    │        │    │
│                     │                     │  │   └─────────┬──────────┘  └─────┬────┘        │    │
│                     │                     │  │             │                   │             │    │
│                     ▼                     │  │             ▼                   ▼             │    │
│             ┌───────────────┐             │  │   ┌──────────────────────────────────┐        │    │
│             │  CORP NETWORK │◀────────────┼──┼───│      INTERNET / Route53          │        │    │
│             │  (VPN clients)│             │  │   └──────────────────────────────────┘        │    │
│             └───────────────┘             │  │                                                │    │
│                                           │  │   ┌──────────────┐  ┌──────────────┐         │    │
│                                           │  │   │  EFS         │  │  RDS / S3    │         │    │
│                                           │  │   │  (RWX vols)  │  │  (per app)   │         │    │
│                                           │  │   └──────────────┘  └──────────────┘         │    │
└───────────────────────────────────────────┘  └────────────────────────────────────────────────┘

                 ↑ central observability ↑
   CloudWatch · OpenSearch · X-Ray · Grafana · Prometheus / AMP · Kubecost
```

---

## 4. ⚡ Cheat-sheet: core services & when to pick what

| Question | Answer |
|---|---|
| ALB vs NLB? | ALB = HTTP(S), needs L7 routing/WAF/OIDC. NLB = TCP/UDP, ultra-low-latency, source-IP preserved. |
| Cluster Autoscaler vs Karpenter? | Karpenter — provisions EC2 directly (faster), supports any instance type without ASGs, does workload-aware consolidation. |
| IRSA vs Pod Identity? | Pod Identity — newer, simpler (no OIDC dance), works across cluster recreates, recommended for new clusters. |
| Helm vs Kustomize? | Helm for templating + packaging + versioning; Kustomize for overlays without templates. Most teams: Helm + ArgoCD. |
| Managed Node Groups vs Karpenter? | Karpenter for production at scale. MNG can stay for system workloads (CoreDNS, Karpenter itself). |
| EBS vs EFS? | EBS = ReadWriteOnce, low-latency, AZ-pinned. EFS = ReadWriteMany, multi-AZ, NFS-like. |
| Secrets Manager vs SSM Parameter Store? | Secrets Manager for rotated secrets (DB creds), Parameter Store for config + non-rotating values (cheaper). |
| Decentralised vs centralised egress? | Centralised (network account NAT) = predictable IPs, single audit point, ~$0.045/GB extra. Decentralised = simpler, lower latency. Most enterprises: centralised. |
| ALB target type IP vs Instance? | IP mode for EKS — direct pod targeting, no kube-proxy double-hop, required for Fargate. |
| ArgoCD ApplicationSet vs App-of-Apps? | ApplicationSet for templated apps (one definition → N apps). App-of-Apps for per-app config. Often combined. |

---

## 5. ❓ Technical interview questions

### 5.1 Networking

**Q1. Walk me through the request path from an external user to a pod in your cluster.**
Route53 (DNS) → ALB (public subnet, ACM cert) → matches Listener rule → Target Group (IP mode, health-checked pod IPs) → pod (in private subnet, IP from VPC CNI) → kube-proxy is bypassed because target type is IP. ALB Controller maintains the target group from the Service endpoints.

**Q2. How do you size CIDR blocks for EKS?**
EKS pods consume IPs from the VPC. Without prefix delegation, each ENI on a node holds ~28 secondary IPs; large nodes can run out fast. Either: (a) enable VPC CNI prefix delegation (each ENI carries a `/28` prefix → ~16× capacity); (b) carve a dedicated `/16` per cluster; (c) use **secondary CIDR** ranges (`100.64.0.0/10` from RFC 6598) for pods to avoid overlap with the corporate network.

**Q3. Why a Transit Gateway instead of VPC peering?**
Peering is full-mesh O(n²) — unmanageable past ~10 VPCs. TGW is hub-and-spoke, supports multiple route tables for segmentation, and centralises VPN/Direct Connect attachments. ~$0.05/hour per attachment + data charges, but saves ops time at scale.

**Q4. How do you secure the EKS API endpoint?**
Three options: (a) public; (b) public-via-allowlist (CIDR allow-list); (c) **private only** + `kubectl` from a bastion in the VPC or via VPN. For prod, option (c) — paired with `aws-auth` ConfigMap or **EKS access entries** for IAM-based RBAC.

**Q5. NLB with TLS — passthrough or termination?**
Termination at NLB if the workload speaks plain TCP/HTTP behind it (cheaper certs, AWS-managed via ACM). Passthrough if you need end-to-end mTLS or your app does cert pinning. NLB-termination requires TLS listeners with ACM cert.

### 5.2 EKS / Kubernetes

**Q6. How does Pod Identity differ from IRSA?**
IRSA: OIDC trust on every IAM role, role-arn annotation on the SA, and the cluster's OIDC provider must be registered. Breaks if cluster is recreated. Pod Identity: AWS adds an EKS-aware webhook that injects credentials at pod start; trust is `pods.eks.amazonaws.com`; associations are managed via EKS API; no OIDC trust to maintain.

**Q7. CoreDNS bottleneck — how do you fix it?**
Symptoms: DNS lookup latency, `i/o timeout` errors. Fixes: (a) scale CoreDNS replicas (HPA); (b) deploy **NodeLocal DNSCache** as a DaemonSet — each node has a local DNS cache that talks UDP to CoreDNS only on miss; (c) tune `ndots:5` in `dnsConfig` to reduce search-domain expansion; (d) increase CoreDNS UDP buffers.

**Q8. How does VPC CNI prefix delegation work?**
By default each ENI gets N+1 secondary IPs. With `ENABLE_PREFIX_DELEGATION=true`, the CNI requests `/28` prefixes (16 IPs each) from EC2 and assigns them as a single ENI attachment. A `m5.large` jumps from 30 pod-IPs to 110+. `WARM_PREFIX_TARGET=1` keeps one warm prefix so pod startup doesn't wait on EC2 API.

**Q9. How does Karpenter pick an instance type?**
For a pending pod, Karpenter looks at: pod requests, node selectors, taints/tolerations, topology spread, NodePool requirements (architectures, instance categories, capacity types). It computes the cheapest instance(s) that can host the pod **and** other pending pods (bin-packing). Calls EC2 Fleet API directly — no ASG.

**Q10. Walk through a rolling deploy.**
ArgoCD detects new image tag in Git → applies updated Deployment manifest → kube-apiserver writes the new ReplicaSet → kubelet pulls the new image → readiness probe → kube-proxy / ALB target-group health-checks the new pod → traffic shifts → old pod drained per `terminationGracePeriodSeconds`. PodDisruptionBudget caps how many can be down at once.

**Q11. PodDisruptionBudget — what for?**
Bounds **voluntary** disruptions (drains, autoscaler removals, Karpenter consolidations). `minAvailable: 1` guarantees at least one pod survives any drain. Doesn't protect against **involuntary** disruptions (node hardware failure).

**Q12. ConfigMap vs Secret vs External Secret?**
ConfigMap: non-sensitive config, plain etcd. Secret: base64 in etcd (encrypted at rest if you turn on KMS encryption). ExternalSecret: a CRD that creates/updates a Secret from an external store (Secrets Manager / Vault / GCP SM) — gives rotation + audit + central management.

### 5.3 ArgoCD / GitOps

**Q13. Difference between ArgoCD Application and ApplicationSet?**
Application = one deployable unit. ApplicationSet = a generator that templates many Applications (e.g. one per environment, one per region, one per cluster) from a single CRD. Use ApplicationSet to avoid hand-writing 50 Application YAMLs.

**Q14. Sync waves — when?**
Set `argocd.argoproj.io/sync-wave: "-2"` on namespace, `"-1"` on CRDs, `"0"` on workloads. ArgoCD applies in ascending wave order, waiting for each wave's Health=Healthy before the next. Critical when bootstrapping clusters (cert-manager CRDs must exist before the controller can reconcile certs).

**Q15. How do you protect production from a bad sync?**
Three layers: (a) `prune: false` on prod Applications — never delete resources without explicit human action; (b) **sync windows** — only allow syncs Tue–Thu 9–5; (c) **PR-gated promotion** — image tag bump in `gitops/values-prod.yaml` requires PR review, no auto-merge.

### 5.4 IAM / security

**Q16. How do you scope a pod's AWS permissions to "S3 read on one bucket"?**
Create an IAM role with policy `s3:GetObject` on `arn:aws:s3:::my-bucket/*`. Trust policy: `pods.eks.amazonaws.com`. Run `aws eks create-pod-identity-association --cluster X --service-account my-app --namespace prod --role-arn ...`. The pod's SA `my-app` now gets temporary credentials with only those rights.

**Q17. Tenant isolation — namespace vs cluster?**
Namespace + NetworkPolicy + ResourceQuota + RBAC + dedicated NodePool (via taints/tolerations) — this is "soft multi-tenancy", fine for trusted teams. Cluster-per-tenant — required for compliance (PCI, HIPAA), strong tenants, or radically different network postures. Cost: ~$72/mo per cluster control plane × N tenants.

### 5.5 Helm / pipelines

**Q18. Helm hook ordering?**
Helm hooks run in order: `pre-install` → `pre-upgrade` → resources installed → `post-install` → `post-upgrade`. Within a phase, hooks ordered by `helm.sh/hook-weight` (lower runs first). Used for migrations, secret rotation, smoke tests.

**Q19. How do you keep `values.yaml` DRY across 20 microservices?**
Two patterns: (a) **library Helm chart** with shared templates (`_deployment.tpl`, `_service.tpl`) — each app chart's `templates/` is one-liner `{{ include "common.deployment" . }}`. (b) **chart of charts** (umbrella) for tightly-coupled services. Avoid copy-pasting values across charts.

**Q20. CI runs Trivy and finds a CRITICAL CVE — what's your policy?**
Pipeline policy: CRITICAL → fail build, block merge. HIGH → warn + ticket auto-created, gated for prod via SLA (e.g. 14 days). MEDIUM → ticket only. Allow-list with justification + expiry for false positives. Track in a SBOM for compliance.

---

## 6. ⭐ STAR behavioural questions

> [!TIP]
> **How to use these stories:**
> - **S** = context (where, when, scope, stakes)
> - **T** = your specific responsibility
> - **A** = actions **you** took (use "I", not "we")
> - **R** = quantified outcomes (%, $, time)
> - Replace **\<\<placeholder\>\>** with real numbers from your work
> - Practice each aloud — aim for ~2 minutes

### STAR-1: Migrating from Cluster Autoscaler to Karpenter

- **S (Situation):** We had 6 EKS clusters running Cluster Autoscaler with 18 ASGs. Spot interruptions caused noisy alerts; idle nodes lingered for 10+ minutes; new pods waited 4–6 minutes for scale-up. AWS spend: \<\<\$X/mo\>\>.
- **T (Task):** Reduce node-provisioning latency by ≥50% and lower compute spend by 20% within one quarter, without disrupting prod.
- **A (Action):** Drafted an ADR comparing Karpenter vs CA. Got engineering buy-in. Bootstrapped Karpenter in dev, then prod, with one NodePool per workload tier. Tagged subnets/SGs, wrote runbooks for Spot interruption handling, set PDBs on every workload, integrated cost dashboards in Kubecost. Migration was zero-downtime: kept CA running on the old ASGs while Karpenter started provisioning in parallel; cordoned old nodes once new ones absorbed traffic.
- **R (Result):** Pod-pending → ready time dropped from 4–6 min to 30–45 seconds. Idle compute fell 32% (Karpenter consolidation). Spot share rose from 0% to 60% on stateless workloads with no measurable customer impact. Saved ~\<\<\$X\>\> annually. Wrote internal blog post + handed off to the platform team.

### STAR-2: ArgoCD bootstrapping a new region

- **S:** New EKS cluster needed in `eu-west-1` for GDPR-bound traffic. 47 services across 6 teams. Manual reproduction of the existing `us-east-1` cluster would take weeks and drift immediately.
- **T:** Stand up a fully-replicating cluster (same workloads, same configs except region overrides) in 2 weeks, with no manual `kubectl apply`.
- **A:** Designed a GitOps "app-of-apps" pattern parameterised by region. Used ApplicationSet with a list generator iterating over `[us-east-1, eu-west-1]`. Region-specific values lived in `regions/<region>/values.yaml`. Bootstrapped the new cluster by `kubectl apply -f bootstrap/argocd.yaml` — ArgoCD then pulled and reconciled everything else. Cluster add-ons (Karpenter, ESO, ALB controller) were themselves Helm charts under ArgoCD.
- **R:** Cluster fully operational in 9 days. Drift between regions caught automatically by ArgoCD diff. Pattern adopted as the standard for all subsequent clusters; bootstrap time dropped from "weeks" to "afternoon."

### STAR-3: Production outage — DNS

- **S:** 02:14 AM, P1 — checkout service across the company starts failing with `i/o timeout` errors. Revenue impact ~\<\<\$X/min\>\>. CoreDNS pods showing 100% CPU, query latency p99 5s.
- **T:** Restore service ASAP; root-cause and prevent recurrence.
- **A:** Triaged: confirmed only DNS, AWS API healthy. Scaled CoreDNS replicas 2 → 8 (immediate relief), latency dropped. Continued investigating: a deploy 3 hours earlier had pushed a broken init-container that hit DNS in a loop on failure. Rolled back the deploy. Filed two follow-ups: (1) deploy NodeLocal DNSCache cluster-wide (caches on each node, prevents this class of problem), (2) add CoreDNS HPA + alert on query rate.
- **R:** Service restored 12 minutes after page. NodeLocal DNSCache deployed within a week → CoreDNS CPU dropped 70%, latency stable. Wrote postmortem; added "DNS load test" gate to CI for any service with init containers that hit network.

### STAR-4: Onboarding 50 services to a new platform in 8 weeks

- **S:** Mandate to migrate 50 services from a legacy ECS+CloudFormation stack to a new EKS+Helm+ArgoCD platform. Hard deadline: 8 weeks. 12-person platform team, 6 product teams owning the services.
- **T:** Onboard 50 services without a single rollback or extended outage; keep product teams shipping features in parallel.
- **A:** Wrote a "golden path" template repo: Dockerfile + Helm chart + ArgoCD Application + GitHub Actions pipeline + opinionated probes/PDBs/security context. Held a 2-hour onboarding workshop per team. Built a self-service wizard (`./onboard.sh app-name`) that scaffolded a PR. Pair-coded the first migration in each team. Tracked migrations on a board with green/yellow/red status and weekly demos.
- **R:** 47 of 50 migrated by week 7. The remaining 3 (legacy stateful services) needed a custom data-migration plan and shipped week 10. Zero customer-facing outages during cutover. Onboarding time per service: from "days of platform engineer time" to "afternoon for a product engineer."

### STAR-5: Cross-account secrets

- **S:** Compliance audit flagged that the prod cluster (account A) was reading customer PII from a Secrets Manager secret stored in the security account (account S), but the IAM trust was over-broad — any pod in any namespace could assume the role.
- **T:** Lock down so that only the `payments` service in the `prod` namespace could read that secret, with full audit trail.
- **A:** Replaced the broad IRSA role with **EKS Pod Identity** scoped to namespace + service-account. Updated the IAM role's resource policy on the secret in account S to allow only the specific role ARN from account A. Added **resource-based** ABAC with a tag check (`namespace = prod`, `service = payments`). Wrote a Config rule that fails any role in the cluster with a `*` resource. Added a CloudWatch alarm on unusual `GetSecretValue` calls.
- **R:** Audit cleared. Blast radius of a compromised pod went from "all secrets" to "this specific secret." Pattern documented as standard for all future cross-account access.

### STAR-6: Cost reduction

- **S:** Quarterly cloud bill review — EKS workloads were 35% over budget. Investigation showed massive over-provisioning of CPU/memory requests (avg pod requested 2× actual usage).
- **T:** Cut EKS compute spend 25% in 6 weeks, no SLO regressions.
- **A:** Three tracks. (1) **Right-sizing:** deployed VPA in recommendation mode for 2 weeks, then nudged each team with a PR adjusting requests. (2) **Karpenter consolidation:** turned on `consolidationPolicy: WhenUnderutilized` (was off). (3) **Spot adoption:** identified stateless services with PDBs ≥ 2 replicas, migrated them to a Spot NodePool with on-demand fallback. Built a Kubecost dashboard per team to make cost visible.
- **R:** Compute spend dropped 31% in 5 weeks. SLO miss rate unchanged. Spot interruption recovery handled automatically by ALB target deregistration + new pod start. Cost transparency drove ongoing self-service rightsizing.

### STAR-7: Disagreement with a team-mate on architecture

- **S:** Senior peer argued for service mesh (Istio) on a 30-service cluster to handle mTLS, retries, and traffic shifting. I felt the operational burden didn't justify it given our scale.
- **T:** Drive a decision the team can stand behind without political damage.
- **A:** Wrote a one-page comparison: Istio vs ALB+OIDC+Linkerd vs nothing. Quantified: install/upgrade time, control-plane overhead, debug complexity, learning curve, what we actually need (mTLS — yes; advanced traffic shifting — not yet). Proposed Linkerd as the sweet spot. Booked a 30-min meeting to walk through. Asked my peer to argue against my proposal — surfaced two concerns I hadn't considered. Updated the doc, presented to the team. Group voted Linkerd.
- **R:** Linkerd ran for 18 months, mTLS rolled out to 100% of pod-to-pod traffic. Operational burden stayed manageable (1 incident in 18 months vs. ~3/quarter peers reported with Istio). My peer and I shipped two features together after — disagreement didn't damage the relationship because the data drove the call.

### STAR-8: Failed deployment automation

- **S:** Built an "automated promotion from staging to prod" pipeline. After 3 weeks, two prod incidents traced back to silent failures in the promotion: a flaky integration test passed in staging but broke prod.
- **T:** Decide whether to fix or rip out, communicate the decision honestly.
- **A:** Owned the failures publicly in the team retro: it was my design that didn't account for environment skew. Proposed a fix (canary stage + automated rollback on SLO breach) with a 4-week build estimate. Manager pushed back: "do we even need auto-promotion?" Sat with the data — only 6 promotions/week, each took ~10 min manual. Built a 30-min lightweight UI for one-click promotion with safety checks instead of full automation. Kept the automated flow for non-prod.
- **R:** Zero incidents in the next 6 months. Engineers actually preferred the one-click flow (visibility into what's going out) over fully-automated. Lesson: automate when the cost of human-in-the-loop > cost of edge cases. Documented the call in our ADR repo.

---

## 7. 🏢 Top FAANG-style questions

### Design / system questions

**Q1.** Design a multi-tenant Kubernetes platform for 200 internal teams. Walk me through namespace strategy, network isolation, fair-sharing of compute, billing/chargeback, and onboarding self-service.

**Q2.** Your EKS cluster runs out of pod IPs at peak load. What are five different ways to address this, ranked by effort and downtime?

**Q3.** Design a global active-active deployment of a stateful service (e.g. a feature-flag service) across 3 AWS regions. Cover data plane, control plane, failover, and consistency tradeoffs.

**Q4.** A product team wants to deploy a model-serving stack with GPUs that scale to zero when idle. Walk me through the EKS-side design (Karpenter for GPUs, scaling primitives, cold-start handling).

**Q5.** Your CI pipeline takes 47 minutes — too slow. The build is monolithic, runs lint + test + build + Trivy + push + ArgoCD update sequentially. Diagnose and propose a 3-week optimization plan.

**Q6.** Design a zero-downtime migration of a stateful service from EC2+EBS to EKS+EFS. Cover data migration, cutover, rollback, validation.

### Coding / depth questions

**Q7.** Walk me through what happens when you `kubectl apply -f deployment.yaml`. Include kubelet, kube-proxy, scheduler, etcd, container runtime, pause container.

**Q8.** Explain how a TCP packet from a pod on Node A reaches a pod on Node B in EKS with VPC CNI. Include the VXLAN-or-not question, ENI structure, route tables.

**Q9.** A pod is in `CrashLoopBackOff`. List 10 root causes you'd check, in order.

**Q10.** What's in `/etc/resolv.conf` of a pod, and why does each line matter for performance?

**Q11.** Show me how you'd write a Kubernetes admission webhook (logic + config). When would you choose Validating vs Mutating?

**Q12.** Two services with the same DNS name in different namespaces — how does service discovery resolve them, and what's the gotcha when calling cross-namespace?

### Operational / incident response

**Q13.** It's 3 AM. CPU on every node in the prod cluster is at 100%. Walk me through the first 15 minutes.

**Q14.** A deploy went to 1% of users via a feature flag and tripled the error rate. What do you do — and what do you wish you had built before this happened?

**Q15.** Your cloud spend dropped 40% overnight without any deploy — and the on-call pager hasn't fired. Is this good news?

**Q16.** A junior engineer ran `kubectl delete ns production` against the wrong cluster. What do you say to them, and what changes do you make in the next 24 hours?

### Behavioural depth

**Q17.** Tell me about a time you simplified an over-engineered system.
**Q18.** Tell me about a time you pushed back against a senior leader. How did you frame it?
**Q19.** Tell me about your biggest production incident. What did you learn?
**Q20.** What's a technical decision you regret? What would you do differently?

---

## 8. ⚠️ Common pitfalls / "gotchas" to mention

These show seniority — drop them naturally:

- **Karpenter doesn't replace ALL ASGs** — keep one Managed Node Group for the "system" workload (Karpenter itself, CoreDNS, kube-proxy DaemonSet pinned to it). Otherwise: chicken-and-egg if all Karpenter-managed nodes scale to zero.
- **VPC CNI prefix delegation** is ON by default for new clusters since EKS 1.30+. Mention you'd verify and enable for older clusters.
- **NodeLocal DNSCache** — almost always worth it. Reduces CoreDNS load 60–80%. Tiny operational cost.
- **PDBs** must be set on every workload before turning on Karpenter consolidation, or it will yank pods you care about.
- **ALB target type IP** — required for Fargate. Otherwise Instance mode causes unnecessary kube-proxy hops and breaks source-IP visibility.
- **ESO refresh interval default = 1h** — too long for password rotation. Set to 5m for sensitive secrets.
- **ArgoCD `prune: true`** in prod is dangerous: someone removes a Helm chart line, ArgoCD nukes the resource. Default to `prune: false` for prod.
- **`kubectl exec` is logged at the API server** but not at the node. For audit, ship `audit.log` to S3 and alarm on production exec.
- **Spot fleet diversification** — don't let Karpenter pick from 2 instance types. Allow ~10–15 sizes/families so one capacity event doesn't kill the cluster.
- **EKS upgrade path** — control-plane → managed node groups → Karpenter (replace AMIs) → workloads (CRD changes only every few minor versions). Always test in dev for one full upgrade cycle before prod.

---

## 9. 📅 Day-of-interview checklist

> [!IMPORTANT]
> **The night before:** sleep beats cram. Read §9 once, set out your laptop/charger/water, then close the doc.

### ⏰ Timeline

| Before | What |
|---|---|
| **24 h before** | Re-read the architecture diagram (§3), draw it from memory once on paper. |
| **2 h before** | Skim §6 STAR — pick 3 stories you'll lead with. |
| **1 h before** | Open §4 cheat-sheet. Practice one whiteboard answer aloud. |
| **5 min before** | Water · deep breath · open notes app for jotting. You don't need to be perfect, just clear. |

### 🎙️ During the interview

| Situation | Move |
|---|---|
| **Every answer** | **Frame** before solving: *"What I think you're asking is X. The trade-off is between Y and Z. I'd start with…"* |
| **Stuck** | Think aloud. *"I'm not sure between A and B — let me reason about which dimension matters most for your use case."* Senior interviewers reward visible reasoning. |
| **Don't know** | Say so once, briefly, then say what you'd do. *"I haven't run that at scale. Here's how I'd start a small POC."* Faking it loses you the round. |
| **Do know** | Lead with the answer. Detail second. *"Karpenter — because of consolidation. Specifically, it…"* |

### 📞 After

| When | What |
|---|---|
| **End of each round** | Have **3 questions** ready: scope of role, on-call rotation, team's biggest current pain, what success at 6 months looks like. |
| **End of the day** | Send a short thank-you note within 24 h. Reference one specific thing from the conversation. |

---

> **You've got this.** Confidence comes from preparation. You've prepared. Walk in like you've already done the job — because you have.

— *AWS / EKS Senior Architect Interview Prep · v1.0 · Apr 30, 2026*

---

## 🧰 Appendix A — Practical commands & manifests (whiteboard-ready)

### A.1 EKS / cluster

```bash
# Create cluster (eksctl)
eksctl create cluster \
  --name prod-use1 --region us-east-1 \
  --version 1.30 \
  --vpc-private-subnets subnet-aaa,subnet-bbb,subnet-ccc \
  --vpc-public-subnets  subnet-ddd,subnet-eee,subnet-fff \
  --without-nodegroup    # Karpenter will provision

# Update kubeconfig
aws eks update-kubeconfig --name prod-use1 --region us-east-1

# Add managed node group (system workloads only)
eksctl create nodegroup \
  --cluster prod-use1 --name system \
  --instance-types m6i.large --nodes 2 --nodes-min 2 --nodes-max 4 \
  --node-labels role=system --node-taints role=system:NoSchedule
```

### A.2 Pod Identity association

```bash
# Create role with trust on pods.eks.amazonaws.com
cat > trust.json <<EOF
{ "Version": "2012-10-17", "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "pods.eks.amazonaws.com" },
    "Action": ["sts:AssumeRole","sts:TagSession"]
}]}
EOF
aws iam create-role --role-name s3-reader-role --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name s3-reader-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Associate role to Kubernetes service account
aws eks create-pod-identity-association \
  --cluster-name prod-use1 \
  --namespace payments --service-account payments-app \
  --role-arn arn:aws:iam::123456789012:role/s3-reader-role
```

### A.3 Karpenter NodePool (full example)

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata: { name: default }
spec:
  template:
    metadata:
      labels: { tier: app }
    spec:
      requirements:
        - { key: kubernetes.io/arch,                  operator: In, values: [amd64] }
        - { key: karpenter.k8s.aws/instance-category, operator: In, values: [c, m, r] }
        - { key: karpenter.k8s.aws/instance-cpu,      operator: In, values: ["2","4","8","16"] }
        - { key: karpenter.k8s.aws/instance-generation, operator: Gt, values: ["3"] }
        - { key: karpenter.sh/capacity-type,           operator: In, values: [spot, on-demand] }
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      taints: []
  limits: { cpu: "1000", memory: 1000Gi }
  disruption:
    consolidationPolicy: WhenUnderutilized
    expireAfter: 720h
---
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata: { name: default }
spec:
  amiFamily: AL2023
  role: KarpenterNodeRole-prod-use1
  subnetSelectorTerms:
    - tags: { karpenter.sh/discovery: prod-use1 }
  securityGroupSelectorTerms:
    - tags: { karpenter.sh/discovery: prod-use1 }
  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs: { volumeSize: 100Gi, volumeType: gp3, encrypted: true }
```

### A.4 ArgoCD app-of-apps + ApplicationSet

```yaml
# argocd/root.yaml — the one you kubectl apply once at bootstrap
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: root, namespace: argocd }
spec:
  project: default
  source:
    repoURL: https://github.com/org/gitops.git
    targetRevision: HEAD
    path: argocd/apps
  destination: { server: https://kubernetes.default.svc, namespace: argocd }
  syncPolicy:
    automated: { prune: true, selfHeal: true }
---
# argocd/apps/payments-set.yaml — generates one Application per env
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata: { name: payments, namespace: argocd }
spec:
  generators:
    - list:
        elements:
          - { env: dev,  cluster: dev-use1 }
          - { env: stg,  cluster: stg-use1 }
          - { env: prod, cluster: prod-use1 }
  template:
    metadata: { name: 'payments-{{env}}' }
    spec:
      project: default
      source:
        repoURL: https://github.com/org/gitops.git
        targetRevision: HEAD
        path: apps/payments
        helm:
          valueFiles: ['values-{{env}}.yaml']
      destination: { server: https://kubernetes.default.svc, namespace: payments }
      syncPolicy:
        automated: { prune: false, selfHeal: true }    # prune only after explicit human action
        syncOptions: [CreateNamespace=true]
```

### A.5 External Secret

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata: { name: payments-db, namespace: payments }
spec:
  refreshInterval: 5m
  secretStoreRef:
    name: aws-secrets
    kind: ClusterSecretStore
  target:
    name: payments-db        # the K8s Secret that ESO creates
    creationPolicy: Owner
  data:
    - secretKey: DATABASE_URL
      remoteRef:
        key: prod/payments/db        # Secrets Manager secret name
        property: database_url
    - secretKey: API_KEY
      remoteRef:
        key: prod/payments/external-api
```

### A.6 ALB Ingress (IP target)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: payments
  namespace: payments
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123:certificate/abcd
    alb.ingress.kubernetes.io/healthcheck-path: /healthz
    alb.ingress.kubernetes.io/group.name: shared      # share one ALB across ingresses
spec:
  rules:
    - host: payments.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: payments, port: { number: 80 } }
```

### A.7 Helm — production-grade Deployment skeleton

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: {{ .Release.Name }} }
spec:
  replicas: {{ .Values.replicas | default 3 }}
  strategy: { type: RollingUpdate, rollingUpdate: { maxUnavailable: 0, maxSurge: 1 } }
  selector: { matchLabels: { app: {{ .Release.Name }} } }
  template:
    metadata:
      labels: { app: {{ .Release.Name }} }
      annotations: { reloader.stakater.com/auto: "true" }     # restart on Secret/CM change
    spec:
      serviceAccountName: {{ .Release.Name }}
      securityContext: { runAsNonRoot: true, fsGroup: 1000 }
      containers:
        - name: app
          image: "{{ .Values.image.repo }}:{{ .Values.image.tag }}"
          imagePullPolicy: IfNotPresent
          ports: [{ containerPort: 8080 }]
          envFrom:
            - secretRef: { name: {{ .Release.Name }}-db }      # populated by ExternalSecret
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits:   { cpu: 1,    memory: 512Mi }
          livenessProbe:
            httpGet:  { path: /healthz, port: 8080 }
            initialDelaySeconds: 15
            periodSeconds: 10
          readinessProbe:
            httpGet: { path: /readyz, port: 8080 }
            periodSeconds: 5
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: [ALL] }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: {{ .Release.Name }} }
spec:
  minAvailable: 1
  selector: { matchLabels: { app: {{ .Release.Name }} } }
```

### A.8 kubectl debugging cheatsheet

```bash
# What's wrong with my pod?
kubectl describe pod <pod>
kubectl logs <pod> --previous          # logs of the crashed container
kubectl get events --sort-by=.lastTimestamp -n <ns> | tail -20

# Why is my pod pending?
kubectl describe pod <pod> | grep -A5 Events    # scheduler reason

# Network: can my pod reach a service?
kubectl exec -it <pod> -- nslookup my-svc.my-ns.svc.cluster.local
kubectl exec -it <pod> -- curl -v telnet://10.0.0.1:443

# Karpenter — what's it doing?
kubectl get nodepool,ec2nodeclass,nodeclaim -o wide
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=200 -f

# ArgoCD — what's out of sync?
argocd app list
argocd app diff <app>
argocd app sync <app> --prune

# Quick "everything in this ns"
kubectl get all,cm,secret,pvc,ingress,sa -n <ns>

# Dry-run a manifest before applying
kubectl apply -f deploy.yaml --dry-run=server -o yaml
```

### A.9 Glossary

| Acronym | Expansion |
|---|---|
| ABAC | Attribute-Based Access Control |
| ACK | AWS Controllers for Kubernetes |
| AMP | Amazon Managed Prometheus |
| ASG | Auto Scaling Group |
| CIDR | Classless Inter-Domain Routing |
| CNI | Container Network Interface |
| CRD | Custom Resource Definition |
| CSI | Container Storage Interface |
| ENI | Elastic Network Interface |
| ESO | External Secrets Operator |
| HPA / VPA | Horizontal / Vertical Pod Autoscaler |
| IRSA | IAM Roles for Service Accounts (legacy) |
| KEDA | Kubernetes Event-Driven Autoscaling |
| OIDC | OpenID Connect |
| PDB | PodDisruptionBudget |
| RAM | Resource Access Manager |
| RBAC | Role-Based Access Control |
| RWX | ReadWriteMany (volume access mode) |
| SBOM | Software Bill of Materials |
| TGW | Transit Gateway |
| WAF | Web Application Firewall |

---

*End of v1.0. Iterate this file as you learn — `git init` it, version your edits, this is a living document.*

---

## 🔬 Appendix B — Deep-dive answers to selected FAANG questions

These are the design questions that take 30-45 minutes in an interview. Practice walking through each one out loud at a whiteboard.

### B.1 — Multi-tenant Kubernetes platform for 200 internal teams

**Frame.** Trade-off: cluster-per-tenant (strongest isolation, ops nightmare) vs single shared cluster with namespace-per-tenant (cheap, security risk). Pick a middle: **clusters by trust tier**, namespaces by team within a tier.

**Tiers (3 clusters, 200 teams divided among them).**
| Tier | Workload type | Tenants per cluster |
|---|---|---|
| Standard | stateless web apps, batch jobs | ~150 teams |
| Sensitive | payment, PII, regulated | ~40 teams |
| Hardware | GPU, large memory, special networking | ~10 teams |

**Inside a shared cluster — five layers of isolation:**
1. **Namespace** per team. RBAC scoped: team owns its namespace, can `get/list` cluster-scoped resources but no `create`.
2. **NetworkPolicy** default-deny ingress; explicit `allow-from-team-X` per cross-team API.
3. **ResourceQuota + LimitRange** per namespace. Caps CPU/mem/storage. Forces senior dev review when team needs >X.
4. **PodSecurityAdmission** at `restricted` level. No host networking, no privileged, no hostPath.
5. **Karpenter NodePool taints** by tier — `tier=sensitive:NoSchedule`. Sensitive workloads tolerate; standard pods can't land on sensitive nodes.

**Self-service onboarding.**
- A `team-onboarding/` Git repo. PR adds `teams/<name>.yaml` with team metadata.
- A controller (operator) reads that and creates: namespace, RBAC bindings, default NetworkPolicies, ResourceQuota, ArgoCD project, Kubecost label, monitoring scrape config, etc.
- Onboarding time: ~5 min from PR-merge to "team can deploy."

**Chargeback.**
- Kubecost (or OpenCost) labels every pod by `team` (enforced via admission webhook).
- Daily cost report emailed per team with pod-level breakdown.
- Showback first 6 months, then hard chargeback.

**Self-service deploy.**
- Each team gets an ArgoCD project + Application generator template (ApplicationSet).
- Image-tag bump = PR to gitops repo = rollout.

**Failure modes addressed:**
- Noisy neighbour CPU steal → Karpenter consolidation + per-namespace LimitRanges.
- Quota exhaustion crashes new pods → alert at 80% quota usage, auto-create capacity-extension PR.
- Cross-team accidental API call → NetworkPolicy default-deny prevents.

### B.2 — Pod IP exhaustion at peak load

**Symptoms.** New pods go `ContainerCreating` → eventually `Failed` with `failed to assign an IP address to container`. VPC CNI logs show `InsufficientFreeAddressesInSubnet`. Karpenter can't provision new nodes either.

**Five fixes, ordered by speed-to-deploy.**

| Speed | Fix | Cost / risk |
|---|---|---|
| **5 min** | Enable VPC CNI **prefix delegation** (`ENABLE_PREFIX_DELEGATION=true`, restart aws-node DaemonSet). Each ENI now carries a `/28` of pod IPs (16 each) → 16× capacity. | Zero downtime. Existing pods unaffected; new pods get prefix-IPs. **Always do this first.** |
| **30 min** | Add a **secondary VPC CIDR** (`100.64.0.0/16` from RFC6598) and a new pod-only subnet per AZ. Update `aws-node` ENIConfig to schedule pods into the new range. | Pods get non-routable-from-corp IPs (good for isolation, may break some debug paths). |
| **2 h** | Move to **larger nodes** (m6i.4xlarge → m6i.8xlarge). Fewer nodes = fewer ENI overhead = more pod IPs net. | Schedule a Karpenter NodePool change; consolidation will migrate. |
| **1 day** | **Sub-VPC for pods** — separate VPC for pods only via VPC sharing + EKS managed node group cross-VPC ENI. | Complex; usually not worth it. |
| **1 week** | **Cluster-per-tenant** to reduce density. | Major migration. |

**Long-term:** treat pod-IP capacity as a Day-1 design constraint. Always reserve a `/16` per cluster, plus headroom in secondary CIDRs.

### B.3 — CI pipeline 47-min → 12-min plan

**Diagnose first** (15-min profile session).
- Lint + test sequential? → parallelize.
- Docker build pulls all layers from registry every time? → BuildKit + registry cache.
- Tests hit a real DB? → ephemeral container DB or testcontainers.
- Trivy scan blocks on full image rescan? → daily scan in cron, PR scan only delta layers.
- ArgoCD update is `sleep 60 && argocd app wait`? → use `argocd app sync --async`.

**3-week plan:**

| Week | Track | Wins |
|---|---|---|
| 1 | **Parallelize** lint, test, security scans. Move them to a `needs:` matrix. | 47m → 25m |
| 2 | **Cache** Docker BuildKit, npm/pip/maven dependencies, Trivy vuln DB. Push base image weekly to ECR. | 25m → 14m |
| 3 | **Reduce test scope on PR** — full suite on main, smoke + affected-tests on PRs. Use `git diff --name-only` to filter test targets. | 14m → 8m |

**Bonus:** Replace ArgoCD `wait` step with a webhook-driven "sync done" notification. Pipeline ends at "image pushed + PR opened on gitops repo," doesn't wait for cluster sync.

### B.4 — Zero-downtime EC2+EBS → EKS+EFS migration

**Stateful service** writes to local EBS, single replica. Need to move to EKS where multiple pods need shared storage (EFS, RWX).

**Migration in 5 stages.**

1. **Replicate** EBS → EFS (one-time bulk copy). DataSync or `rsync` from a temporary EC2 mounting both. Verify checksums.
2. **Run the new stack** in EKS, pointed at EFS, using a copy of the data. Smoke-test extensively at the read path; keep writes off (read-only mode).
3. **Stop writes briefly** (5-min maintenance window). Final delta-sync (rsync `--delete --update`).
4. **Cutover DNS** to point at the EKS ALB. Old EC2 stack now read-only as a safety net.
5. **Soak for 24 h.** If KPIs healthy: tear down EC2. If not: revert DNS — old stack still has the data.

**Rollback path:** at any stage 1-3, no impact (new stack is parallel). At stage 4, DNS-flip back. After tear-down, restore from the EFS snapshot taken at stage 3.

**Validation gates** between stages:
- Stage 2: read latency p99 within 10% of EC2 stack.
- Stage 3: zero-data-loss check: count records before/after, hash sample of files.
- Stage 4: error rate < 0.1% over first hour.

---

## 🛡️ Appendix C — Security baseline (one-page)

Drill these — security rounds love specifics.

| Layer | Control | "How I'd verify it" |
|---|---|---|
| **Identity** | Pod Identity (not IRSA) for new clusters; SSO via Identity Center | `aws eks list-pod-identity-associations` |
| **Network — pod** | Default-deny NetworkPolicy in every namespace | `kubectl get netpol -A` shows policies; test with a deny-by-default pod |
| **Network — node** | Pods in private subnets only; ALB in public; SG ingress from ALB SG only | `aws ec2 describe-security-groups` |
| **Network — egress** | Centralised through TGW + NAT in network account; egress filtering with allowlisted CIDRs | TGW route table audit |
| **Secrets** | All secrets via ESO from Secrets Manager; KMS-encrypted; rotated quarterly | No literal secrets in any Helm values |
| **Image** | ECR scan on push, Trivy in CI, sign with cosign, verify in admission via Kyverno/OPA | Block unsigned images |
| **Runtime** | PodSecurityAdmission `restricted` enforced; no `privileged`, no host networking, runAsNonRoot, readOnlyRootFilesystem | Audit `kubectl get pods -A -o jsonpath` for `privileged: true` |
| **Audit** | Cluster control-plane logs → CloudWatch; CloudTrail org trail to security S3 bucket; alarm on `kubectl exec` in prod | Test by exec-ing — alert should fire within 1 min |
| **Compliance** | AWS Config rules: encrypted EBS, encrypted S3, no public buckets, SG no `0.0.0.0/0:22` | Config dashboard green |
| **Vulnerability mgmt** | CRITICAL CVE → block deploy. HIGH → 14-day SLA. SBOM generated per build, stored in S3 | SBOM exists for every running image |
| **Backup** | EBS snapshots daily 14d retention; EFS backup vault; etcd backup via EKS managed (built-in) | Restore drill quarterly |
| **DR** | Multi-AZ everything; cross-region for stateful (RDS Multi-AZ + read replica in DR region); IaC for cluster recreate | Quarterly DR exercise |

---

## 🚨 Appendix D — Disaster recovery & backups (talking-points)

Senior interviewers always ask: **what happens when the region goes down?**

### D.1 The honest answer

A complete region failure is rare but real (us-east-1 has had 3 multi-hour incidents in the last 5 years). Your DR posture has three knobs:

- **RTO** (Recovery Time Objective): how long before the service is back?
- **RPO** (Recovery Point Objective): how much data can you lose?
- **Cost**: standby capacity is wasted spend until you need it.

| Pattern | RTO | RPO | Cost overhead |
|---|---|---|---|
| Backup & restore | hours-days | hours | minimal |
| Pilot light | 30-60 min | 5-15 min | ~10-20% |
| Warm standby | 5-15 min | seconds | ~50% |
| Active-active | seconds | seconds (or zero with global DB) | ~100% |

**Pick based on revenue impact / SLA**, not engineer enthusiasm. Most internal services live happily at "pilot light."

### D.2 What I'd actually back up

| Asset | How | Frequency | Restore tested |
|---|---|---|---|
| Application Git repo | GitHub native + S3 mirror | Real-time | Quarterly |
| Container images | ECR cross-region replication | Real-time | Quarterly |
| Cluster state (manifests) | Already in Git (GitOps) | Real-time | Bootstrap a new cluster from scratch quarterly |
| EBS volumes | AWS Backup, daily, 14d retention | Daily | Restore-and-mount drill quarterly |
| EFS filesystems | AWS Backup, daily, 30d retention | Daily | Restore drill quarterly |
| RDS / databases | Multi-AZ + automated snapshots + cross-region read replica for prod-tier | Real-time replica + 7d snapshots | Failover drill quarterly |
| Secrets | Secrets Manager has built-in regional replication; enable for prod secrets | Real-time | Failover drill |
| DNS | Route53 records in code (Terraform) | Source-controlled | N/A |

### D.3 Cluster rebuild — practical timeline

If the entire EKS cluster is gone (region fail, accidental delete):

1. **0-5 min:** Decision to rebuild vs wait for AWS recovery (depends on outage scope).
2. **5-15 min:** Terraform apply in DR region — VPC, subnets, IAM, EKS control plane.
3. **15-25 min:** Bootstrap ArgoCD (`kubectl apply -f bootstrap/argocd.yaml`).
4. **25-50 min:** ArgoCD reconciles all platform components (Karpenter, ESO, ALB controller, CoreDNS tuning).
5. **50-90 min:** App workloads start, scale up via Karpenter.
6. **90+ min:** DNS cutover to new region's ALB.

Total RTO ~90 min from "region is gone" to "users see service" — only achievable because everything is in Git + IaC. This is **why GitOps is a DR strategy, not just a workflow.**

### D.4 What kills DR plans in practice

- **The runbook lives in the broken cluster.** Mitigation: print it / store in a different region.
- **Secrets are local-only.** Mitigation: Secrets Manager regional replication.
- **DNS TTL is 24h.** Mitigation: 60s TTL on records that need to fail over.
- **No one has run the drill.** Mitigation: scheduled quarterly DR exercise; track time-to-recovery as a metric.
- **The IAM roles to do recovery don't exist in DR account.** Mitigation: pre-provision break-glass roles.

---

## ⭐ Appendix E — Two more STAR stories (extra ammo)

### STAR-9: Reducing cluster-upgrade risk

- **S:** EKS 1.26 → 1.27 upgrade approached. Last upgrade had 4-hour outage from CoreDNS API removal. Leadership nervous.
- **T:** Make upgrades safe and routine.
- **A:** Created an upgrade runbook: pre-upgrade checks (deprecated API audit via `kubent`, AMI compatibility, add-on version matrix), staged rollout (dev → stg → prod 1 week between), automatic rollback trigger on health-check failure within 5 min, observability dashboard pre-built. Ran a tabletop exercise with the team before the real upgrade. Migrated CoreDNS Corefile changes ahead of upgrade. Used Karpenter's drift detection to roll worker AMIs gradually, not big-bang.
- **R:** 1.27 upgrade completed in 3 hours, zero customer-facing impact. The runbook + tooling cut subsequent upgrades to ~90 min. Adopted as standard.

### STAR-10: Mentoring through a hard call

- **S:** A junior engineer on my team proposed replacing our entire Helm chart library with a Pulumi rewrite. Compelling pitch, but I felt the migration cost dwarfed the benefits.
- **T:** Decide without crushing their initiative or shipping a bad architecture.
- **A:** Asked them to write a one-page comparison: pain points solved, migration plan, on-call burden. Reviewed together — found the real pain was Helm template debugging, not the templating tool itself. Proposed a smaller win: adopt `helm-debug` tooling + a stricter Helm chart linter, leave the architecture alone. They presented this revised plan to the team — got immediate approval. I framed it as their decision, not mine.
- **R:** Helm chart pain dropped (debug time -60%). They led the linter rollout, got recognition, was promoted within 6 months. Most importantly: I avoided "no, because experience" and they learned the senior reflex of asking "what's the smallest thing that solves the actual pain?"

---

## 🎤 Appendix F — Recap: 30-second elevator pitch for "what's your stack?"

Memorise this. Variant of it works in 95% of interviews.

> *"Multi-account AWS with a network account holding the Transit Gateway, IGW/NAT, and VPN. Application accounts each run an EKS cluster with **Karpenter** for node autoscaling — picks Spot for stateless, on-demand for system. **ArgoCD** handles GitOps from a `gitops/` monorepo using app-of-apps + ApplicationSets. Pods authenticate to AWS via **EKS Pod Identity** — simpler than IRSA. Secrets come from **External Secrets Operator** projecting from AWS Secrets Manager. **AWS Load Balancer Controller** terminates TLS at ALBs in IP target mode. **EFS** for ReadWriteMany; EBS via the managed CSI for ReadWriteOnce. Networking: VPC CNI with prefix delegation, NodeLocal DNSCache to offload CoreDNS. Observability is Prometheus + AMP, Fluent Bit → CloudWatch, X-Ray for traces, Kubecost for chargeback. Multi-tenant via namespace + NetworkPolicy + ResourceQuota + Karpenter NodePool taints by trust tier."*

That's the whole stack in 90 seconds. The interviewer will pick a thread to drill into — you've already mapped each thread in this document.

---

*Real end of v1.0. Good luck.*



---

## 🗓️ Added 2026-08-15 (auto-generated · 4 new Q&A)

<!-- agent:2026-08-15 12:44 -->

### Q: How do you design multi-tenant isolation in EKS when multiple teams or customers share the same cluster?

Multi-tenancy in EKS requires layered isolation controls rather than a single mechanism. At the Kubernetes level, I enforce namespace-per-tenant with RBAC roles scoped strictly to those namespaces, preventing cross-namespace API access. Network policies (via Calico or the VPC CNI's native policy support) enforce traffic segmentation so pods in one tenant namespace cannot reach another. For stronger isolation, I map each tenant namespace to a dedicated IAM role using IRSA, ensuring cloud-resource permissions never leak across tenants. On the compute side, I use node selectors, taints/tolerations, and—when the threat model demands it—separate node groups per tenant to achieve noisy-neighbor containment and blast-radius reduction. Resource quotas and LimitRanges prevent one tenant from starving others. For the hardest compliance requirements I evaluate separate clusters per tenant (cluster-per-tenant model) and weigh that against the operational overhead of running the fleet.

---

### Q: Walk me through how you would troubleshoot intermittent pod-to-pod connectivity failures in a VPC CNI-based EKS cluster.

I approach this systematically, starting with data collection before making changes. First, I check `kubectl describe pod` and node events for any IP allocation failures—VPC CNI exhausts ENI secondary IPs if the instance type's IP limit is hit, so I verify ENI capacity against running pods per node and consider enabling prefix delegation to expand available IPs. I run `aws-node` DaemonSet logs (`kubectl logs -n kube-system -l k8s-app=aws-node`) to look for IPAMD errors or throttling from EC2 API. I use `kubectl exec` with `curl` or a debug container to reproduce the failure and capture the exact source/destination IPs, then check VPC Flow Logs to see if packets are being dropped at the security group or NACL layer—often a missing inbound rule for the pod CIDR. I verify that security groups attached to nodes allow traffic on the target port from the source pod's CIDR. If the issue is asymmetric, I look at conntrack table exhaustion on the node (`/proc/sys/net/netfilter/nf_conntrack_count` vs max). Finally I check whether a recent CNI version upgrade introduced a regression and review the CNI plugin changelog accordingly.

---

### Q: Compare the trade-offs between using AWS Fargate for EKS versus managed EC2 node groups. When would you choose each?

Fargate eliminates node management entirely—no patching, no capacity planning, no SSH access to nodes—which reduces operational toil and satisfies strict compliance postures since each pod runs on an isolated compute boundary with no shared kernel. The trade-offs are real, however: Fargate doesn't support DaemonSets, stateful workloads requiring local NVMe, or privileged containers, and cold-start latency is higher because each pod provisions a micro-VM. Cost is also less predictable at scale because you pay per vCPU/memory second with no Reserved Instance discounting equivalent (Savings Plans apply but less efficiently). Managed node groups with EC2 give you full control over instance family, GPU access, storage, and DaemonSet-based tooling (log agents, security sensors), and allow Spot instances for significant cost reduction on fault-tolerant workloads. My decision framework: Fargate for bursty, stateless, compliance-sensitive workloads where teams shouldn't own infrastructure; managed node groups for performance-sensitive, GPU, stateful, or cost-optimized at-scale workloads. In practice most production clusters use both—Fargate profiles for specific namespaces and EC2 node groups for baseline capacity.

---

### Q: Describe your approach to GitOps-based continuous delivery on EKS. What tooling choices would you make and what failure modes do you guard against?

My preferred GitOps stack on EKS centers on Flux or Argo CD as the reconciliation controller, with a Git repository as the single source of truth for all Kubernetes manifests and Helm releases. I structure the repo with environment overlays (Kustomize) so promotion from staging to production is a reviewed pull request rather than an ad-hoc `kubectl apply`. The controller runs inside the cluster and pulls changes, which is architecturally preferable to push-based CI pipelines that need cluster credentials stored externally. For secrets I integrate External Secrets Operator backed by AWS Secrets Manager or Parameter Store, ensuring no secrets live in Git. Key failure modes I guard against: (1) **drift**—I enable the controller's drift detection so out-of-band manual changes are automatically reverted; (2) **reconciliation loops**—I set explicit sync intervals and health checks so a bad manifest doesn't hammer the API server; (3) **image tag mutability**—I use image digest pinning or Argo CD Image Updater with digest references to prevent "latest" tag ambiguity; (4) **split-brain during outage**—I document a break-glass procedure allowing direct `kubectl` access with audit logging enabled, while the GitOps controller resumes reconciliation once connectivity restores. Rollback is a `git revert` plus a forced sync, giving a clear, auditable history.


---

## 🗓️ Added 2026-08-29 (auto-generated · 4 new Q&A)

<!-- agent:2026-08-29 16:32 -->

### Q: How do you design a cost-optimised EKS compute strategy using Spot Instances, and how do you handle interruptions gracefully?

A well-designed Spot strategy layers multiple instance families and sizes across several Availability Zones to maximise capacity pool diversity, configured via Karpenter NodePools or Cluster Autoscaler with mixed-instances policies. Key practices include:

- **Diversification**: specify 10–15 instance types of similar vCPU/memory profiles so Spot reclamation in one pool triggers capacity from another.
- **Interruption handling**: deploy the **AWS Node Termination Handler** (or rely on Karpenter's native interruption queue) to cordon and drain nodes within the 2-minute warning window.
- **Workload suitability**: run stateless, fault-tolerant workloads (batch jobs, ML training, data processing) on Spot; keep stateful or latency-sensitive services on On-Demand or Savings Plans.
- **Pod Disruption Budgets (PDBs)**: enforce minimum available replicas so a sudden Spot reclamation event doesn't drop below SLA thresholds.
- **Fallback**: configure a small On-Demand base capacity (e.g., 20%) and let Spot cover burst, ensuring the cluster degrades gracefully rather than failing entirely.

Typical outcome is 60–80 % compute cost reduction with near-zero unplanned downtime when all layers are in place.

---

### Q: Walk me through how you secure the EKS API server and the data plane network, from IAM through to pod-level controls.

Defence-in-depth across four layers:

1. **API server access**: set the endpoint to *private-only* or private+public with CIDR allowlisting; authenticate via **aws-auth ConfigMap** (migrating to EKS Access Entries in newer clusters) and enforce least-privilege IAM roles per team.
2. **RBAC**: map IAM roles to Kubernetes RBAC roles, never to `cluster-admin`; use namespaced Roles + RoleBindings; audit with `kubectl auth can-i --list` or tools like `rbac-lookup`.
3. **Network segmentation**: deploy nodes in private subnets, restrict control-plane-to-node SG rules; apply Kubernetes **NetworkPolicies** (Calico or Cilium) defaulting to deny-all and explicitly allowing required pod-to-pod flows.
4. **Pod-level controls**: enforce **Pod Security Admission** (restricted profile) cluster-wide; use **IAM Roles for Service Accounts (IRSA)** or **EKS Pod Identity** so pods assume scoped IAM roles without shared node credentials; enable **Secrets encryption** with a CMK in KMS; scan images in ECR with Inspector and block non-compliant images via OPA/Gatekeeper admission webhooks.

Continuous posture management via **AWS Security Hub** + **GuardDuty EKS Runtime Monitoring** closes the detection loop.

---

### Q: How do you architect observability for a large EKS fleet — metrics, logs, and traces — without creating runaway cost or operational toil?

The goal is correlated, actionable telemetry with predictable spend:

- **Metrics**: run **ADOT (AWS Distro for OpenTelemetry)** or the managed Prometheus add-on; scrape at 60 s intervals, drop high-cardinality labels at the collector tier, and remote-write to **Amazon Managed Prometheus**. Use recording rules to pre-aggregate. Visualise in **Managed Grafana**.
- **Logs**: use Fluent Bit DaemonSet to ship container logs to **CloudWatch Logs** (structured JSON only); set log group retention policies and use Contributor Insights for anomaly detection. Avoid shipping DEBUG logs from every pod to production.
- **Traces**: instrument services with **OpenTelemetry SDK** and send spans to **AWS X-Ray** or an OTLP-compatible backend; enable **tail-based sampling** to keep 100 % of error/slow traces and 1–5 % of healthy ones, cutting volume by 95 %.
- **Cost guard rails**: use metric-stream filtering, CloudWatch Metric Math instead of custom metrics where possible, and S3 archival for logs older than 30 days.
- **Correlation**: emit `trace_id` in structured logs so Grafana or CloudWatch can pivot from a metric spike → log line → trace without manual searching.

This stack typically costs $0.10–0.30 per node-hour all-in and gives <5-minute MTTR for most incidents.

---

### Q: Tell me about a time an EKS upgrade caused a production incident. What happened, what was your remediation, and what did you change permanently?

*(Behavioral — model answer framework)*

**Situation**: During an in-place upgrade from EKS 1.24 → 1.25, the removal of the `PodSecurityPolicy` API caused several third-party Helm charts (cert-manager, ingress-nginx) to lose their PSP resources silently; pods began failing admission after node rollout.

**Task**: Restore service within the RTO of 30 minutes while avoiding a full rollback.

**Action**:
- Immediately identified the root cause via `kubectl get events` and API server audit logs showing `Forbidden` responses from the new Pod Security Admission controller.
- Applied namespace-level `pod-security.kubernetes.io/enforce: privileged` labels as a temporary exemption to unblock pods, restoring traffic in ~12 minutes.
- Ran an emergency Helm upgrade for cert-manager and ingress-nginx to PSA-compatible versions.
- Conducted a post-incident review the same day.

**Result & permanent changes**:
1. Added a **pre-upgrade runbook** step requiring a staging cluster upgrade 2 weeks before production, with automated API deprecation scanning via `Pluto` in CI.
2. Instituted **blue/green cluster upgrades** (new cluster, traffic shift via weighted Route 53 or ALB target groups) instead of in-place upgrades for major version jumps.
3. Set up alerting on API server audit logs for `NotImplemented` and `Forbidden` spikes immediately after any upgrade window.


---

## 🗓️ Added 2026-08-30 (auto-generated · 4 new Q&A)

<!-- agent:2026-08-30 18:24 -->

### Q: How do you design a secure, scalable EKS networking architecture — including CNI choice, network policies, and ingress — for a highly regulated environment?

**What the interviewer wants to hear:** deep VPC/CNI knowledge, security posture, and awareness of compliance constraints.

- **CNI choice:** Use the AWS VPC CNI for native VPC IP assignment, which simplifies security group enforcement and satisfies auditors who want "no overlay network" visibility. For very large clusters, enable prefix delegation (`ENABLE_PREFIX_DELEGATION`) to avoid IPv4 exhaustion.
- **Security Groups for Pods:** Assign pod-level SGs to workloads that call RDS/ElastiCache so firewall rules are auditable in the same pane as EC2, rather than relying solely on NetworkPolicy.
- **Network Policies:** Layer Calico or Cilium *on top* of VPC CNI for L3/L4 NetworkPolicy enforcement; Cilium additionally provides L7 visibility and can replace a service mesh sidecar for mTLS.
- **Ingress:** AWS Load Balancer Controller with ALB in `ip` mode (pod-direct routing, no NodePort hop); use WAFv2 on the ALB for OWASP protection required by PCI/HIPAA.
- **Egress control:** Route egress through a NAT Gateway with a fixed IP allowlist and/or deploy AWS Network Firewall in a centralised inspection VPC via Transit Gateway for FQDN-based egress filtering.
- **Subnet segmentation:** Nodes in private subnets, control-plane endpoint private-only, bastion/SSM for access — no public IPs on nodes.
- **Compliance audit trail:** Enable VPC Flow Logs to S3 + Athena; pair with Amazon GuardDuty EKS Protection for runtime threat detection.

---

### Q: Walk me through how you would implement robust secrets management for workloads running in EKS, and what the failure modes of each approach are.

**What the interviewer wants to hear:** practical AWS Secrets Manager / Parameter Store integration, IRSA, and awareness of secret sprawl risks.

- **Preferred pattern:** IRSA (IAM Roles for Service Accounts) + Secrets Store CSI Driver with the AWS provider mounts secrets as volumes; no secrets ever touch etcd or environment variables visible in `kubectl describe pod`.
- **Alternative — External Secrets Operator (ESO):** Syncs Secrets Manager/SSM into native Kubernetes Secrets on a configurable refresh interval; broader community adoption but the secret *does* land in etcd, so etcd encryption at rest (KMS envelope encryption via `--encryption-provider-config`) is mandatory.
- **Failure mode — IRSA misconfiguration:** If the OIDC provider or trust policy is wrong, pods silently fall back to no credentials; instrument with CloudTrail and deny explicit `ec2:*` instance-metadata access (`IMDSv2` required, hop limit 1) so pods cannot escalate via node role.
- **Failure mode — CSI Driver unavailability:** If the CSI daemonset pod is evicted or crashlooping, pod startup blocks; mitigate with `secretProviderClass` sync-to-Kubernetes-Secret so a cached copy exists for restarts.
- **Secret rotation:** Secrets Manager auto-rotation must be coupled with either pod restart (via Reloader/stakater) or CSI's `rotationPollInterval` to ensure in-memory secrets stay fresh.
- **Audit:** Enable Secrets Manager resource policies + CloudTrail data events and periodically run `kubectl get secrets -A` to detect secrets created outside the approved pipeline.

---

### Q: Describe how you would architect EKS cluster autoscaling in 2024 — Cluster Autoscaler versus Karpenter — and when each is appropriate.

**What the interviewer wants to hear:** architectural judgement on Karpenter's advantages, operational trade-offs, and real scaling scenarios.

- **Cluster Autoscaler (CA):** Works against predefined Auto Scaling Groups; scaling decisions are ASG-bound, so you must pre-create node groups per instance family/size. Mature, well-understood, but can be slow (1–2 min per scale-out cycle) and requires careful ASG tagging and `--balance-similar-node-groups`.
- **Karpenter:** Provisions EC2 instances directly via EC2 Fleet/Launch Templates without ASGs; NodePool + EC2NodeClass CRDs describe constraints (instance families, AZs, capacity types). Scale-out latency is typically 30–45 seconds — a meaningful improvement for bursty workloads.
- **Karpenter's killer features:** Bin-packing consolidation (`disruption: consolidateAfter`) replaces over-provisioned nodes proactively; spot-to-on-demand fallback within a single NodePool; automatic Spot interruption handling via EC2 Instance Rebalance notifications.
- **When to keep CA:** If you have strict compliance requirements around ASG lifecycle hooks (e.g., custom drain scripts triggered by ASG hooks), or if your organisation's security review hasn't approved Karpenter's direct EC2 API permissions yet.
- **Avoid running both simultaneously** on the same node group — they will fight over scale-down decisions. Separate by node taints/labels if a migration phase requires coexistence.
- **Operational concern:** Karpenter requires careful NodePool `limits` to prevent runaway provisioning; always set CPU/memory ceilings and use AWS Service Quotas alerts as a backstop.

---

### Q: A team reports that their pods are experiencing intermittent "OOMKilled" events, but the application developers insist memory usage looks fine in their profiling tools. How do you systematically diagnose and resolve this?

**What the interviewer wants to hear:** methodical troubleshooting, understanding of cgroup memory accounting, JVM/Go/Node.js edge cases, and limits/requests design.

- **First, verify cgroup accounting vs. application view:** The OOM killer fires based on the container's cgroup RSS + page cache; languages with their own allocators (JVM, Go) or apps that memory-map large files may look "fine" inside the process but consume significant page cache the app doesn't account for.
- **Gather evidence:** `kubectl describe pod <pod> --previous` for `OOMKilled` exit code; `kubectl top pod` vs. limit; Prometheus `container_memory_working_set_bytes` (excludes reclaimable cache — closest to what Kubernetes uses for eviction) vs. `container_memory_rss`.
- **JVM-specific:** If the app is Java, check that `-Xmx` + metaspace + direct buffers + JVM overhead stay within the container limit; use `-XX:MaxRAMPercentage` rather than hardcoded `-Xmx` and add `-XX:+UseContainerSupport` (default in JDK 11+).
- **Go/Rust:** Check for goroutine leaks causing heap growth; `runtime.ReadMemStats` or pprof heap endpoint for evidence.
- **Sidecar containers:** Count memory against the Pod's total cgroup; a logging or Envoy sidecar may be the actual culprit — inspect per-container `container_memory_working_set_bytes` with `container=` label filter.
- **Resolution options:** (a) Increase memory limit with a buffer (20–30% headroom over p99 observed), (b) set correct JVM flags, (c) tune `GOMEMLIMIT` for Go 1.19+ apps, (d) if caused by page cache from file I/O, switch to `emptyDir` with `medium: Memory` or restructure I/O pattern.
- **Prevention:** Add Vertical Pod Autoscaler in recommendation mode to surface right-sizing data; enforce `LimitRange` minimums and require resource requests/limits via OPA/Gatekeeper admission policy.


---

## 🗓️ Added 2026-08-31 (auto-generated · 4 new Q&A)

<!-- agent:2026-08-31 20:38 -->

### Q: How do you design a highly available, cross-region EKS strategy for a workload that requires near-zero RTO and RPO?

A true active-active multi-region EKS design requires careful attention at every layer:

- **Control plane**: Provision independent EKS clusters in each region; the managed control plane is already multi-AZ within a region, so cross-region means separate clusters, not a stretched one.
- **Traffic routing**: Use Route 53 latency or health-check-based routing (or AWS Global Accelerator) to distribute traffic; combine with weighted records for controlled failover.
- **Data plane synchronisation**: For stateful workloads, use Aurora Global Database, DynamoDB Global Tables, or S3 Cross-Region Replication so the data layer is consistent before you fail over compute.
- **GitOps federation**: A single GitOps control plane (e.g., Flux with multiple cluster contexts, or ArgoCD in a hub-spoke topology) ensures identical workload manifests are reconciled in all regions simultaneously.
- **Service mesh bridging**: Tools like Istio's east-west gateway or AWS Cloud Map allow services in one cluster to discover and call services in the other during partial failures.
- **Testing**: Game-day exercises with AWS FIS (Fault Injection Simulator) simulating full-region unavailability are mandatory to validate RTO claims.

The honest trade-off is cost — running full capacity in two regions can double the compute bill — so many teams opt for active-passive with pre-warmed capacity using Cluster Autoscaler or Karpenter node pools on standby.

---

### Q: Walk me through how you would harden an EKS cluster to meet CIS Benchmark and SOC 2 requirements without crippling developer velocity.

**Key hardening layers and the velocity-preserving approach for each:**

- **API server access**: Enable private endpoint only; restrict public access to specific CIDR ranges or remove it entirely. Use AWS VPN or Direct Connect for operator access rather than bastion hosts.
- **RBAC**: Enforce least-privilege with namespace-scoped roles; use `aws-auth` ConfigMap (or the newer Access Entries API in EKS) audited by a policy-as-code tool like `rbac-lookup` in CI.
- **Pod Security**: Enforce the `restricted` Pod Security Standard at the namespace level via admission; give development namespaces `baseline` with a documented exception process.
- **Image supply chain**: Require all images to be signed (Cosign + Notation) and scanned (ECR Enhanced Scanning with Inspector v2); block unsigned or critical-CVE images at admission with Kyverno or OPA Gatekeeper — this is automated, not manual, so it doesn't slow PR merges.
- **Secrets management**: Prohibit plaintext Secrets in manifests; use the Secrets Store CSI Driver with AWS Secrets Manager or Parameter Store. Rotate secrets automatically.
- **Audit logging**: Enable EKS control-plane audit logs to CloudWatch; ship to a SIEM with a 90-day hot retention policy for SOC 2 evidence. Use Falco for runtime anomaly detection.
- **Velocity preservation**: Shift-left — embed `kube-score`, `checkov`, and `trivy` scans into the developer's IDE and PR pipeline so issues are caught before they reach the admission webhook and cause a deployment failure at 2 a.m.

---

### Q: Explain how EKS Pod Identity (the newer mechanism) differs from IRSA, and when you would migrate to it.

**IRSA (IAM Roles for Service Accounts)** works by annotating a Kubernetes ServiceAccount with a role ARN; the EKS OIDC provider exchanges a projected service-account token for temporary AWS credentials via `sts:AssumeRoleWithWebIdentity`. This requires you to embed the OIDC issuer URL in every IAM role's trust policy, which becomes operationally expensive at scale (especially across accounts).

**EKS Pod Identity** (GA since late 2023) introduces an agent (`eks-pod-identity-agent` DaemonSet) and a new EKS API resource — *Pod Identity Associations* — that maps a namespace/ServiceAccount pair to an IAM role directly in the EKS control plane, without touching the role's trust policy per cluster. The agent intercepts the credentials request on the node and vends credentials via a local endpoint.

**Key differences:**

| Dimension | IRSA | Pod Identity |
|---|---|---|
| Trust policy coupling | Per-cluster OIDC URL in trust policy | Single generic EKS principal |
| Cross-account | Requires role chaining or per-account OIDC | Cleaner; role stays in target account |
| Credential endpoint | `sts` regional endpoint | Local agent on node (faster, no STS call per pod) |
| Session tags | Limited | Supports `eks:cluster-name`, `eks:namespace`, `eks:service-account` |

**When to migrate**: Migrate when you manage more than a handful of clusters, when you need richer session-tag-based attribute-based access control, or when OIDC trust-policy sprawl is becoming an audit burden. IRSA remains valid for existing clusters with no immediate pain; there is no forced cutover.

---

### Q: A critical microservice on EKS is experiencing high tail latency (p99) during peak load but p50 is fine. How do you systematically diagnose and resolve it?

High p99 with healthy p50 is a classic indicator of resource contention, noisy-neighbour effects, or GC pressure — not an average-throughput problem. My systematic approach:

1. **Isolate the layer first**: Use distributed tracing (X-Ray or Tempo) to identify whether latency is inside the pod, in a downstream dependency, or in the network path. Many p99 problems are actually in a dependency, not the service under investigation.
2. **Node-level contention**: Check CPU throttling with `container_cpu_cfs_throttled_seconds_total` in Prometheus. Throttling is the single most common cause of tail latency in Kubernetes — pods are getting CPU-limited by their `limits` even though `requests` headroom appears available. Fix: raise limits or switch to a Guaranteed QoS class by setting `requests == limits`.
3. **Noisy neighbour**: Use `perf`, `ebpf`-based tools (Pixie, Parca), or node-level `iostat` to check if a co-located pod is saturating disk I/O or LLC cache. Remediation: use pod topology spread constraints or node affinity to isolate the service onto dedicated nodes.
4. **GC pauses (JVM/Go)**: Correlate p99 spikes with GC pause metrics. For JVM: tune heap, switch to G1/ZGC. For Go: check `runtime.MemStats`.
5. **Connection pool exhaustion**: If the service calls a database or downstream API, check whether connection pool exhaustion causes request queuing. Instrument with pool-wait-time metrics.
6. **Kernel network stack**: For very high RPS services, check if `conntrack` table is full (dropped packets) or if `net.core.somaxconn` is too low. Tune via node sysctl or use a custom AMI.
7. **Remediation and validation**: Apply fixes in a staging environment, run load tests with k6 or Gatling targeting the same concurrency profile, and confirm p99 improvement before promoting. Set p99 SLO alerts (not just p50) in the production SLO framework going forward.


---

## 🗓️ Added 2026-09-01 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-01 18:09 -->

### Q: How do you approach EKS cluster autoscaling — and when would you choose Karpenter over Cluster Autoscaler?

**Model Answer:**

Cluster Autoscaler (CA) operates at the node-group level, scaling pre-defined ASGs based on pending pods. Karpenter is node-group-agnostic: it watches unschedulable pods directly, selects the optimal instance type from a NodePool definition, and provisions nodes via EC2 Fleet in seconds rather than the 2–4 minute CA cycle. Key trade-offs:

- **Flexibility:** Karpenter can bin-pack across hundreds of instance families simultaneously; CA requires you to pre-create node groups for each type you want.
- **Speed:** Karpenter's direct EC2 API path is typically 60–90 s faster to first node-ready than CA+ASG warm-up.
- **Consolidation:** Karpenter's `consolidationPolicy: WhenUnderutilized` actively right-sizes and de-provisions nodes; CA relies on `--scale-down-utilization-threshold`, which is coarser.
- **Maturity:** CA has a longer production track record; Karpenter (GA since late 2023) has fewer edge-case integrations with some cluster add-ons.

**Choose Karpenter** for greenfield clusters, Spot-heavy workloads, or teams that want low-ops autoscaling with mixed instance diversity. **Stick with CA** when you have strict node group compliance/tagging requirements enforced externally (e.g., by a CCoE) or when the workload relies on GPU node groups with complex launch templates already managed by ASG.

Always set `topologySpreadConstraints` and appropriate PodDisruptionBudgets regardless of which scaler you use, so node churn doesn't create availability gaps during scale-down.

---

### Q: Walk me through how you would harden EKS workloads to meet CIS Kubernetes Benchmark and SOC 2 requirements without blocking developer velocity.

**Model Answer:**

The key is shifting controls left and automating enforcement so developers get fast feedback rather than change-freeze gates.

- **Admission control:** Deploy OPA/Gatekeeper or Kyverno with a tiered policy set — `warn` mode first in dev/staging, `deny` in prod. Policies cover: no `hostPID`/`hostNetwork`, required resource limits, no `latest` tags, mandatory pod labels.
- **Pod Security Standards:** Set `pod-security.kubernetes.io/enforce: restricted` on production namespaces; use `baseline` on developer sandboxes.
- **Supply chain:** Enforce image signing with AWS Signer + Cosign verified at admission; use ECR image scanning (Inspector) with a severity gate in CI.
- **Secrets:** Never mount AWS credentials as env vars; use IRSA (or EKS Pod Identity, now GA) scoped to least-privilege IAM roles per service account. Store secrets in Secrets Manager/Parameter Store, not K8s Secrets etcd.
- **Audit & drift:** Enable EKS control plane audit logs → CloudWatch → Security Lake; run `kube-bench` as a CronJob and export results to Security Hub.
- **Developer UX:** Provide a golden-path Helm chart library that's compliant by default, so teams don't write raw manifests against the hard rules.

SOC 2 evidence is then generated automatically from Security Hub findings and CloudTrail — auditors get dashboards rather than manual evidence packs.

---

### Q: A deployment rollout on EKS is causing cascading failures because the new pods pass readiness checks but start returning 5xx errors under real traffic seconds later. How do you diagnose and prevent this?

**Model Answer:**

This is a classic **shallow readiness probe** problem combined with potentially missing traffic-shaping guardrails.

**Diagnosis steps:**
1. Correlate pod start timestamps against ALB/Ingress 5xx spikes using Container Insights or your APM tool — confirm it's the new revision.
2. Check whether the readiness probe exercises only a `/healthz` stub rather than a dependency chain (DB, downstream services, cache warm-up).
3. Look for connection pool exhaustion or cold-start JIT latency (common in JVM/Node apps) — pod is "ready" but not yet at steady-state throughput.
4. Review `minReadySeconds` — if it's 0, traffic hits pods the instant readiness flips.

**Fixes:**
- **Deepen the probe:** Make `/ready` verify critical downstream connectivity and return 503 until warm.
- **`minReadySeconds`:** Set to 30–60 s so the pod must stay ready before the Deployment considers it available and terminates old pods.
- **Progressive delivery:** Use Argo Rollouts with a canary strategy and an analysis template querying error-rate metrics — auto-rollback if p99 or error rate breaches SLO within the analysis window.
- **`maxSurge` / `maxUnavailable`:** Tune to keep old pods serving until new pods are genuinely stable.
- **PreStop hook + `terminationGracePeriodSeconds`:** Ensure old pods drain in-flight requests before termination, so the transition window doesn't double-count failures.

---

### Q: How do you design an EKS IAM strategy using IRSA and EKS Pod Identity, and what are the security pitfalls to avoid?

**Model Answer:**

**IRSA (IAM Roles for Service Accounts)** works by annotating a Kubernetes ServiceAccount with an IAM role ARN; the OIDC provider on the EKS cluster issues a projected token that AWS STS exchanges for temporary credentials. **EKS Pod Identity** (GA 2023) simplifies this: it removes the per-cluster OIDC registration requirement and uses a new EKS-managed agent (DaemonSet) to vend credentials, making role associations a cluster-level API call rather than a trust-policy JSON edit per role.

**Design principles:**
- **One IAM role per workload** (not per namespace, not per cluster) — enables fine-grained least privilege and clean blast-radius containment.
- **Condition keys:** For IRSA, always add `aws:PrincipalTag` or `sts:RoleSessionName` conditions to prevent role assumption from unintended service accounts across namespaces.
- **No node instance profiles for app permissions:** If the node's EC2 role has S3/DynamoDB access, any pod can use it via the IMDS. Use IMDSv2 and, critically, set `--metadata-options httpPutResponseHopLimit=1` on node launch templates to block pod access to IMDS (hop count of 2 would reach containers).
- **Audit:** Use CloudTrail `AssumeRoleWithWebIdentity` events to verify which pods are assuming which roles; alert on unexpected role assumptions.
- **Pod Identity preference:** For new clusters on supported regions/versions, prefer Pod Identity — simpler trust policy management and no OIDC thumbprint rotation overhead.

Pitfall: developers sometimes request wildcard resource ARNs (`"Resource": "*"`) to unblock themselves — enforce SCPs or IAM permission boundaries at the account level to cap what any IRSA role can ever grant.


---

## 🗓️ Added 2026-09-02 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-02 18:24 -->

### Q: How do you design and manage EKS control-plane and data-plane upgrades at scale with minimal disruption?

EKS upgrades require a two-phase approach: control plane first, then node groups, and the two versions must stay within one minor version of each other. Before starting, I audit all add-ons (CoreDNS, kube-proxy, VPC CNI, EBS CSI) against the target version's compatibility matrix, and I run `kubectl deprecations` (or Pluto) to catch removed API versions in existing manifests and Helm charts. For the control plane I trigger the AWS-managed upgrade and monitor it via CloudTrail and the EKS API; it's generally low-risk because AWS handles the etcd and API server rollover. For node groups I use blue/green replacement: provision a new node group at the target version, cordon and drain the old group in batches using PodDisruptionBudgets to enforce quorum, then terminate the old group only after all workloads have migrated and are healthy. With Karpenter, I update the `EC2NodeClass` AMI family reference and roll nodes by annotating them with `karpenter.sh/do-not-disrupt: "false"` removal, letting Karpenter deprovision and replace naturally. Lessons learned: always test in a staging cluster first, pin add-on versions explicitly (not "latest"), and schedule the upgrade window to allow at least one full sprint to remediate any post-upgrade regressions before the next upgrade cycle.

---

### Q: Walk me through how you would debug and resolve an EKS networking issue where pods on different nodes cannot communicate intermittently.

I start by narrowing the blast radius: is this cross-AZ, cross-node-group, or random? I run a DaemonSet with `netshoot` to run `ping` and `curl` between specific pod IPs and note which source/destination node pairs fail. For VPC CNI, I check `aws-node` DaemonSet logs for IP allocation errors and verify the node has available secondary IPs with `kubectl describe node` (the `vpc.amazonaws.com/pod-eni` and `vpc.amazonaws.com/pod-count` annotations). Common culprits include: exhausted IP pools (fix: enable prefix delegation or increase `WARM_IP_TARGET`), stale iptables/eBPF rules after a node event (fix: restart `aws-node` on affected node), or security group rules that don't allow pod-to-pod ICMP/TCP (fix: audit the node and pod security groups). I also check for MTU mismatches—VPC CNI defaults to 9001 for Jumbo frames, but if an intermediate path doesn't support it, large packets are silently dropped; I verify with `ping -M do -s 8972`. If Calico or Cilium is layered on top, I inspect policy enforcement logs and check BPF map sizes. Finally, I correlate with VPC Flow Logs filtered to `REJECT` to identify whether drops are happening at the VPC level versus inside the node, and I open a CloudWatch Contributor Insights query to find the top offending source/destination pairs at scale.

---

### Q: How do you design an EKS secret management strategy that satisfies both security and developer-experience requirements?

The baseline is to never store secrets in ConfigMaps or environment variables baked into images. My preferred architecture uses the **Secrets Store CSI Driver** with the AWS Secrets Manager or Parameter Store provider, mounted as files into pods—this keeps secrets out of etcd entirely and provides automatic rotation without pod restarts (using the `rotation reconciliation` feature). For teams that need environment-variable-style access, I use the CSI driver's `syncSecret` feature to mirror the mounted secret into a Kubernetes Secret, scoped to the namespace. IAM access to each secret is controlled per workload via IRSA or EKS Pod Identity, so a compromised pod can only read its own secrets. I enforce this with OPA/Kyverno policies that reject pods referencing `secretKeyRef` pointing to broadly-scoped Kubernetes Secrets not created by the CSI driver. For secret rotation, I configure Secrets Manager rotation Lambdas and set short `rotationPollInterval` values on the CSI driver; applications are designed to re-read secrets from the filesystem on a health-check cycle rather than caching them at startup. Audit trails come from CloudTrail (Secrets Manager API calls) and from Kubernetes audit logs filtered on `secrets` resource access. The developer experience is preserved via Helm chart templates that abstract the `SecretProviderClass` boilerplate, and a self-service Terraform module that provisions the secret, the IAM policy, and the IRSA binding together.

---

### Q: A cost audit reveals your EKS workloads are consuming 60% more compute than capacity planning predicted. How do you investigate and remediate over-provisioning?

I treat this as a data problem first. I deploy **Kubecost** (or use AWS Cost Explorer with split-cost allocation tags) to attribute spend to namespace, team, and workload. The most common root causes are: (1) `requests` set far higher than actual utilisation, (2) HPA minimum replicas never scaling down, (3) DaemonSets running on oversized nodes, and (4) orphaned node groups from old feature branches. For (1), I pull 30-day Prometheus data on `container_cpu_usage_seconds_total` and `container_memory_working_set_bytes` vs. `kube_pod_container_resource_requests` to quantify the gap per container, then use **VPA** in recommendation-only mode to generate right-sized request values—teams review and adopt them through their Helm values. For (2), I audit HPA `minReplicas` configurations; many teams set them high for "safety" without understanding the cost implication, so I establish a policy that `minReplicas` for non-critical workloads defaults to 1-2 with Karpenter consolidation enabled. For (3), I evaluate whether DaemonSets are truly needed cluster-wide or could be replaced with sidecar injection scoped to specific namespaces. For (4), I tag all node groups with the owning team and TTL, and a Lambda function alerts on groups older than 14 days with no active pods. Remediation is iterative: I target the top-10 over-provisioned workloads for a 30% request reduction sprint, measure impact, and repeat. I also enable Karpenter's **consolidation policy** (`WhenUnderutilized`) so underloaded nodes are compacted automatically, typically recovering 15-25% of compute cost without application changes.


---

## 🗓️ Added 2026-09-03 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-03 18:19 -->

### Q: How do you design an EKS storage strategy for stateful workloads, and what are the trade-offs between the available volume options?

**Model Answer:**

The primary storage options on EKS are EBS (via the EBS CSI driver), EFS (via the EFS CSI driver), and FSx for Lustre/NetApp ONTAP for specialist workloads.

- **EBS**: Low-latency, high-throughput block storage; `ReadWriteOnce` only, so pods are zone-pinned — design node groups and PersistentVolumes in the same AZ to avoid scheduling failures and cross-AZ data transfer costs. Best for databases (Postgres, MySQL) and single-writer workloads.
- **EFS**: Managed NFS with `ReadWriteMany`; simpler multi-pod access but higher latency (~1–2 ms vs <0.5 ms for io2 EBS) and per-GB-read cost. Suitable for shared config, ML training checkpoints, or CMS assets.
- **FSx for Lustre**: Purpose-built for HPC/ML; parallel throughput in the hundreds of GB/s but expensive and operationally heavier.
- Use **VolumeSnapshotClass** for crash-consistent backups and test restores regularly. Set `reclaimPolicy: Retain` in production StorageClasses to prevent accidental data loss on PVC deletion.
- For StatefulSets, use `volumeClaimTemplates` and ensure Pod Disruption Budgets and `terminationGracePeriodSeconds` are tuned so storage detaches cleanly before a node drains.
- Key pitfall: EBS volumes take ~10–30 s to detach/reattach; if a node is forcibly terminated (Spot interruption, AZ failure), the volume may stay attached, blocking new pod scheduling — set `--volume-attach-timeout` appropriately in the CSI driver.

---

### Q: Walk me through how you would design and enforce a supply-chain security posture for container images running on EKS.

**Model Answer:**

Supply-chain security spans image build, distribution, admission, and runtime layers.

- **Build**: Use minimal base images (distroless or Chainguard), pin digests not tags, and integrate Trivy/Grype into CI to fail builds above a CVSS threshold. Sign images with **Sigstore/Cosign** and push signatures to ECR alongside the image.
- **Registry**: Enable **ECR image scanning** (Enhanced Scanning via Inspector v2) for both push-time and continuous rescanning. Use ECR lifecycle policies to evict untagged/old images and reduce attack surface.
- **Admission**: Deploy **Kyverno** or **OPA/Gatekeeper** with a policy that verifies Cosign signatures before allowing image pulls (`cosign verify` via Kyverno's `verifyImages` rule). Reject `latest` tags, privileged containers, and images from non-approved registries.
- **Runtime**: Use **Falco** or AWS GuardDuty Runtime Monitoring for anomaly detection — unexpected process execution, outbound connections, `/proc` reads, etc.
- **SBOM**: Generate and attest SBOMs (CycloneDX/SPDX) at build time using `syft`; store attestations in ECR so you can audit component lineage after a CVE disclosure.
- Tie everything together with a **policy-as-code** repo where changes go through PR review, ensuring governance isn't a one-time checklist but a living control.

---

### Q: Your EKS cluster's API server starts returning 429/503 errors intermittently during business hours. How do you diagnose and resolve this?

**Model Answer:**

EKS API server throttling and unavailability typically stem from client-side request storms, control-plane resource exhaustion, or AWS-side limits.

1. **Quantify**: Pull `apiserver_request_total` and `apiserver_request_duration_seconds` from the control-plane CloudWatch Container Insights metrics. Look for spikes in `LIST`/`WATCH` verb counts.
2. **Identify top talkers**: Enable **API server audit logs** (send to CloudWatch Logs), then query with Logs Insights — `stats count(*) by user.username, verb, resource` — to find which controllers, operators, or kubectl users are flooding the API.
3. **Common culprits**: Misconfigured controllers doing full re-list on every reconcile loop, `kubectl get pods --all-namespaces` in monitoring scripts, Helm hooks that poll aggressively, or a Karpenter/CAS loop thrashing on conflicting decisions.
4. **Remediation**:
   - Add `--qps` and `--burst` flags to offending controllers; tune informer cache `resyncPeriod`.
   - Use **watch** instead of repeated `list` calls in custom controllers.
   - If using many CRDs, audit `etcd` object count — AWS EKS etcd has object limits (~25K secrets, etc.).
   - Request an EKS control-plane limit increase via AWS Support if legitimately needed.
5. **Structural fix**: Apply client-side rate limiting, back-off/retry logic in operators, and set up a CloudWatch alarm on `apiserver_request_total{code="429"}` so you catch this proactively.
6. **Behavioral note**: In a post-mortem I'd capture this as a toil-reduction item — automate the audit log query as a Runbook so on-call doesn't need to reinvent it each time.

---

### Q: How do you design an EKS service mesh strategy, and when is a service mesh the wrong answer?

**Model Answer:**

A service mesh (Istio, AWS App Mesh, Linkerd, Cilium Service Mesh) adds mTLS, traffic management, and deep observability at the cost of operational complexity and latency overhead.

**When it's justified:**
- Zero-trust, pod-to-pod mTLS is a hard compliance requirement and you can't achieve it purely with network policies.
- Fine-grained traffic shaping (weighted canary, fault injection, circuit breaking, retries) that application code shouldn't own.
- Uniform observability (L7 golden signals) across polyglot services without per-language instrumentation.

**Design considerations:**
- **Linkerd** is the lightest-weight option (Rust data-plane, ~2 ms added latency), good for teams that want mTLS + metrics with low ops burden. **Istio** (with ambient mesh in sidecar-less mode) is more feature-rich but operationally heavier.
- In EKS, integrate with **ACM Private CA** or **cert-manager** for workload certificate issuance; automate rotation.
- Use **strict** mTLS mode only after ensuring all services are enrolled — otherwise you silently allow plaintext. Canary the rollout namespace by namespace.
- Separate data-plane from control-plane upgrades; control-plane disruption should not drop existing connections.

**When it's the wrong answer:**
- Small clusters (<20 services) where network policies + IRSA + ALB auth satisfy security requirements — a mesh adds 10–30% CPU overhead per sidecar for marginal gain.
- Teams without the maturity to operate it; a misconfigured Istio `VirtualService` is a common cause of hard-to-debug outages.
- Fargate-heavy clusters where sidecar injection is constrained.
- Start with Cilium's native network policies and BPF-based observability first; add a full mesh only when you've exhausted simpler primitives.


---

## 🗓️ Added 2026-09-04 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-04 18:03 -->

### Q: How do you design an EKS pod security strategy post-PodSecurityPolicy deprecation, and what controls do you layer together?

**What the interviewer wants:** Understanding of the PSP replacement landscape, defense-in-depth, and practical enforcement.

PSP was removed in Kubernetes 1.25, so the replacement stack combines **Pod Security Admission (PSA)**, **OPA/Gatekeeper or Kyverno**, and runtime security tooling. My layered approach:

- **PSA** (built-in): Apply `baseline` or `restricted` standards at the namespace level via labels; use `warn` mode in non-prod namespaces first to surface violations before enforcing.
- **Kyverno or OPA/Gatekeeper**: Policy-as-code for controls PSA can't express — e.g., required labels, image registry allow-lists, disallowing `latest` tags, enforcing resource requests/limits.
- **Seccomp / AppArmor profiles**: Applied via `securityContext`; EKS 1.27+ defaults the `RuntimeDefault` seccomp profile, which I enforce cluster-wide via policy.
- **Runtime enforcement**: Falco or AWS GuardDuty for Containers detects anomalous syscalls at runtime — the last line of defence when a misconfigured or compromised pod is already running.
- **Image scanning**: ECR native scanning or Trivy in CI gates prevent vulnerable images reaching the cluster at all.

The key trade-off is Kyverno (Kubernetes-native, easier authoring) vs. Gatekeeper (Rego, more expressive but steeper learning curve). I choose Kyverno for most teams unless there's an existing OPA investment. I always run policies in `audit` mode first, export violations to CloudWatch, and set a remediation SLA before flipping to `enforce`.

---

### Q: Your EKS cluster nodes are joining but pods remain in "Pending" with no scheduler events. How do you systematically diagnose and resolve this?

**What the interviewer wants:** Structured troubleshooting, knowledge of scheduler internals, node readiness lifecycle, and common EKS-specific gotchas.

I work through a structured hierarchy of failure domains:

1. **Node readiness**: `kubectl get nodes` — are nodes `Ready`? Check `kubectl describe node` for condition taints (`node.kubernetes.io/not-ready`, `node.kubernetes.io/disk-pressure`). Examine kubelet and containerd logs via SSM or CloudWatch Logs.
2. **Scheduler visibility**: `kubectl describe pod <pending>` — if there are *no* scheduler events at all, the scheduler itself may be unhealthy, or the pod is hitting a **node selector / affinity / toleration** mismatch that prevents scheduling silently.
3. **Resource pressure**: Verify `Allocatable` vs. `Requested` on nodes. A common EKS gotcha is that the VPC CNI pre-allocates ENIs/IPs, and if the subnet is exhausted, nodes become `NotReady` with a CNI error — pods never schedule.
4. **Taints**: New Karpenter or managed node group nodes may have a startup taint (`node.kubernetes.io/not-ready`) that isn't cleared if the node bootstrap script failed. Check EC2 user-data logs and `aws ec2 describe-instances` for instance state.
5. **Resource quotas / LimitRange**: Namespace-level `ResourceQuota` can silently block scheduling if the pod spec lacks required requests. `kubectl describe resourcequota -n <ns>` reveals exhaustion.
6. **Cluster Autoscaler / Karpenter race**: Pending pods might be waiting for a node the autoscaler decided to provision but that node failed to join (IAM role, launch template AMI mismatch). Check CA logs for `failed to create node group` errors.

Resolution path: fix the root cause (subnet CIDR expansion, taint correction, quota increase), then force pod rescheduling. Post-incident, I add alerts on sustained pending pod counts > 5 minutes.

---

### Q: How do you design an EKS disaster recovery strategy that accounts for both the control plane and stateful workload data, and how do you validate it?

**What the interviewer wants:** End-to-end DR thinking beyond just "use another region," including control-plane state, etcd, PV data, and runbook validation.

EKS's managed control plane means AWS owns etcd availability within a region, but you're still responsible for everything *above* the API — and for data-plane and stateful recovery. My design covers five layers:

- **Cluster configuration**: All cluster resources (Deployments, Services, CRDs, RBAC, ConfigMaps) are GitOps-managed in Flux/ArgoCD. Recovery = bootstrap a new cluster and let GitOps converge. Target RTO for stateless workloads: <30 minutes.
- **Persistent data**: Use Velero with CSI snapshot support for EBS/EFS volumes. Snapshots are cross-region copied on a schedule matching RPO requirements. For databases, prefer RDS/Aurora with cross-region read replicas over self-managed PVs — the managed service DR story is stronger.
- **Secrets**: External Secrets Operator pulling from AWS Secrets Manager, which replicates secrets cross-region. No Kubernetes secrets hold source-of-truth data.
- **Networking dependencies**: Pre-provision VPCs, subnets, and Route53 hosted zones in the DR region. Use weighted routing policies so failover is a weight change, not a DNS propagation event.
- **Validation — the critical part**: Run **quarterly DR drills** where the DR cluster is actually promoted. Use `kubectl diff` against the GitOps repo to confirm drift, run smoke tests, and measure actual RTO vs. target. Without validation, DR plans are fiction.

I also instrument the mean-time-to-detect (MTTD) for control-plane unavailability via synthetic probes hitting the API server from a separate monitoring account, so the DR trigger is automated rather than dependent on human observation.

---

### Q: A security audit finds that several EKS workloads are making unexpected AWS API calls outside their intended permissions. How do you investigate the blast radius and harden the environment going forward?

**What the interviewer wants:** Incident-response methodology, IRSA misuse patterns, detective controls, and remediation strategy.

**Immediate investigation:**

- Pull **CloudTrail** logs filtered by the OIDC-derived role ARNs associated with the offending workloads. Identify which API calls were made, from which source IP (pod IP maps to node via VPC Flow Logs), and whether they succeeded.
- Check whether the calls used the *pod's* IRSA token or the *node's* EC2 instance profile — a common finding is that workloads fall back to the node role because IRSA is misconfigured, meaning the node role has over-broad permissions.
- Map service account → IAM role → policy to determine actual granted permissions vs. what was intended (`aws iam simulate-principal-policy` is useful here).

**Blast radius assessment:**
Determine whether any data was exfiltrated (S3 `GetObject`, Secrets Manager `GetSecretValue`) or infrastructure mutated (EC2 `RunInstances`, IAM `CreateRole`). Escalate to a security incident if sensitive data or privilege escalation is confirmed.

**Hardening actions:**

1. **Restrict node instance profiles** to the absolute minimum (ECR pull, CloudWatch Logs, SSM) — nothing that application workloads should ever use.
2. **Enforce IRSA on every workload** via Kyverno policy that rejects pods with `AWS_*` env vars injected manually or missing the required service account annotation.
3. **Enable IAM Access Analyzer** to continuously flag roles with unused permissions; implement least-privilege remediation quarterly.
4. **GuardDuty EKS Audit Log monitoring** detects anomalous API server behaviour and unusual IRSA usage patterns as an ongoing detective control.
5. **Scope IAM role trust policies** with `aws:RequestedRegion` and `sts:ExternalId`-equivalent OIDC conditions so a stolen token cannot be used outside the expected cluster.

Post-incident, I introduce a **permission boundary** on all IRSA roles created going forward, capping the maximum effective permissions regardless of what the attached policies allow.


---

## 🗓️ Added 2026-09-05 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-05 17:07 -->

### Q: How do you design an EKS networking strategy for IPv6, and what are the operational trade-offs compared to IPv4?

**Key points an interviewer wants to hear:**

- **Why IPv6 on EKS:** Each pod gets a unique global IPv6 address, eliminating the RFC-1918 exhaustion problem that plagues large IPv4 clusters (especially with the VPC CNI's IP-per-pod model consuming ENI secondary IPs rapidly).
- **VPC CNI behaviour:** In IPv6 mode the CNI assigns one IPv6 address per pod directly from the VPC prefix; there is no need for custom networking or prefix delegation workarounds required in large IPv4 deployments.
- **Dual-stack reality:** Most production deployments today run dual-stack (IPv4 + IPv6) at the VPC level because downstream dependencies—RDS, ElastiCache, many SaaS endpoints—remain IPv4-only; you must plan NAT64/DNS64 at the subnet level for egress to IPv4 services.
- **Trade-offs:**
  - Security groups for pods work the same way, but flow logs are more verbose and SIEM parsers often need updating.
  - Third-party tooling (service meshes, some CNI plugins, WAF rules) may have incomplete IPv6 support.
  - Fargate on EKS supports IPv6 but only in single-stack IPv6 VPCs; mixing Fargate and EC2 nodes in dual-stack clusters requires careful subnet design.
- **Load balancer layer:** AWS Load Balancer Controller supports dualstack and dualstack-without-public-ipv4 target types; choose based on whether external clients are IPv6-capable.
- **Migration path:** Migrating an existing IPv4 cluster is destructive (cluster replacement); plan this as a greenfield deployment with traffic migration via weighted DNS or a service mesh.

---

### Q: How do you design an EKS add-on and cluster configuration drift-prevention strategy at scale?

**Key points an interviewer wants to hear:**

- **The drift problem:** In a fleet of dozens of clusters, manual console changes, ad-hoc `kubectl apply` operations, and out-of-band EKS add-on upgrades cause clusters to silently diverge—leading to "works in cluster A, fails in cluster B" incidents.
- **Infrastructure layer (Terraform/CDK):** Represent every cluster, managed node group, EKS add-on version, and IRSA binding in IaC; enforce via CI plan-and-apply pipelines with required PR approvals. Use remote state locking to prevent concurrent mutations.
- **Kubernetes manifest layer (GitOps):** Use Flux or ArgoCD with the `--prune` flag and a deny-all default sync policy so any resource not in Git is removed. ApplicationSets or Flux `Kustomization` objects let you fan out a single source to multiple clusters.
- **Add-on version pinning:** Explicitly pin EKS managed add-on versions in IaC rather than using `LATEST`; subscribe to AWS SNS notifications for add-on deprecations so upgrades are deliberate.
- **Policy enforcement:** Deploy OPA/Gatekeeper or Kyverno policies that reject mutations to protected namespaces (e.g., `kube-system`) unless they originate from the GitOps service account.
- **Drift detection and alerting:** Run `kubectl diff` or ArgoCD's out-of-sync alerting on a schedule; pipe results to a Slack channel or PagerDuty so drift is visible within minutes, not discovered during an incident.
- **Behavioral angle:** Emphasise that tooling alone is insufficient—teams need a culture where "if it's not in Git, it doesn't exist," enforced by removing broad IAM permissions for direct cluster write access from human users.

---

### Q: A newly onboarded EKS cluster in a regulated industry fails a CIS Kubernetes Benchmark scan. How do you systematically remediate it without breaking running workloads?

**Key points an interviewer wants to hear:**

- **Baseline first:** Run `kube-bench` (the CIS benchmark tool) against control-plane and worker node components to produce a prioritised finding list categorised as Level 1 (must-fix) and Level 2 (environment-specific).
- **Control-plane findings on EKS:** AWS manages the API server, etcd, and scheduler—you cannot SSH into them. For findings like audit logging, enable EKS control-plane audit logs to CloudWatch; for API server flags you cannot change, document the shared-responsibility boundary and compensate with detective controls.
- **Node-level findings:** Use a custom AMI built with EC2 Image Builder or Bottlerocket (which ships CIS-hardened by default) to address kubelet configuration, file permissions, and kernel parameters. Replace nodes via a rolling node-group update to avoid workload disruption.
- **RBAC and authentication:** Remediate overly permissive ClusterRoleBindings incrementally—use `kubectl auth can-i --list` and audit logs to identify blast radius before removing permissions. Enforce MFA/SSO via IAM Identity Center; remove static `aws-auth` ConfigMap entries in favour of EKS Access Entries.
- **Workload-impacting changes (e.g., disabling anonymous auth, enabling admission controllers):** Test in a non-production cluster first; use PodDisruptionBudgets and canary rollouts when node replacement touches production.
- **Continuous compliance:** Integrate `kube-bench` into a CI job and deploy AWS Security Hub with the EKS standard to get ongoing drift alerting rather than treating this as a one-time exercise.

---

### Q: How do you design an EKS strategy for machine-learning inference workloads that require GPU nodes, and what are the key operational pitfalls?

**Key points an interviewer wants to hear:**

- **Node provisioning:** Use Karpenter with GPU-aware `NodePool` definitions (e.g., `g5`, `p4d`, `inf2` instance families) and `limits` to cap total GPU spend. Karpenter's bin-packing is particularly valuable here because GPU instances are expensive and idle allocation is wasteful.
- **Device plugin:** Deploy the NVIDIA Device Plugin DaemonSet (or the AWS Neuron device plugin for Inferentia/Trainium) so the scheduler can treat `nvidia.com/gpu` or `aws.amazon.com/neuron` as a schedulable resource. Pin the plugin version to the driver version on your AMI.
- **AMI and driver management:** Use the EKS-optimised accelerated AMI or a custom AMI with a tested driver stack; driver/CUDA/framework version mismatches are the #1 cause of silent inference errors or OOM crashes that look like application bugs.
- **Resource requests and limits:** Always set `nvidia.com/gpu` as both request and limit (they must be equal); unlike CPU/memory, GPUs are not overcommittable. Failing to set limits causes a pod to consume the full GPU while kubernetes reports zero GPU usage.
- **Spot for inference:** GPU Spot instances can cut costs 60–70% but require the model server (Triton, TorchServe) to checkpoint in-flight requests or drain gracefully on SIGTERM. Use `terminationGracePeriodSeconds` aligned to your model's warm-up time so replacement pods are ready before traffic shifts.
- **Observability pitfalls:** Standard CloudWatch and Prometheus node exporters do not expose GPU utilisation or memory bandwidth by default; deploy `dcgm-exporter` (NVIDIA DCGM) to get GPU-level metrics, and alert on GPU memory utilisation rather than CPU to catch saturation early.
- **Multi-tenancy on GPU nodes:** Avoid placing non-GPU workloads on GPU nodes (use taints/tolerations); a single CPU-bound sidecar can starve the GPU process of scheduling time and inflate p99 latency unpredictably.


---

## 🗓️ Added 2026-09-06 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-06 17:30 -->

### Q: How do you design an EKS ingress strategy at scale, and what are the trade-offs between the AWS Load Balancer Controller, NGINX, and Gateway API?

**Model Answer:**

The choice hinges on operational complexity, feature surface, and traffic profile:

- **AWS Load Balancer Controller (ALB Ingress):** Provisions an ALB per Ingress or shared via IngressGroup. Best for teams wanting deep AWS-native integration (WAF, Cognito, target-group binding for gRPC/NLB). Trade-off: ALB per service can be expensive; cross-namespace sharing requires `IngressGroup` discipline.
- **NGINX Ingress Controller:** Single NLB/CLB fronts many virtual hosts via L7 routing in-cluster. Richer annotation set, better cost profile at high Ingress-object count, but you own the NGINX pod's availability and scaling.
- **Gateway API (v1 GA):** Separates infra (GatewayClass, Gateway) from app-team concerns (HTTPRoute). Preferred for multi-team clusters because it enforces RBAC-aligned role separation without annotation sprawl. AWS supports it via the LBC's Gateway API mode.
- **Scaling pitfalls:** ALB rule limits (100 rules/listener), NGINX config reload latency at thousands of Ingresses, and certificate management (use ACM for ALB, cert-manager for NGINX).
- **Recommendation at scale:** Adopt Gateway API as the abstraction layer with LBC as the implementation for AWS-native traffic, and NGINX for complex rewrite/snippet use-cases where Gateway API support is immature.

---

### Q: Your EKS cluster's DNS resolution is intermittently timing out under load. How do you systematically diagnose and resolve this?

**Model Answer:**

DNS failures in EKS almost always trace to CoreDNS saturation or misconfiguration, with the VPC resolver as a secondary suspect.

1. **Quantify the blast radius:** `kubectl top pods -n kube-system` for CoreDNS CPU/memory; check CoreDNS `coredns_dns_request_duration_seconds` and `coredns_dns_responses_total{rcode="SERVFAIL"}` metrics.
2. **Check `ndots` amplification:** Default `ndots:5` causes up to 8 DNS queries per external hostname lookup. Audit pod `dnsConfig` and reduce to `ndots:2` or append absolute FQDNs where possible.
3. **CoreDNS horizontal scaling:** CoreDNS is often under-provisioned — scale replicas, enable `PodDisruptionBudget`, and pin replicas across AZs with `topologySpreadConstraints`.
4. **NodeLocal DNSCache:** Deploy the `node-local-dns` DaemonSet to cache responses at the node level, bypassing conntrack table pressure that causes UDP packet drops under high connection rates (a known Linux kernel issue with `DNAT` and CoreDNS).
5. **VPC resolver limits:** Each EC2 instance is limited to 1,024 DNS packets/second to the VPC resolver (.2 address). At scale, switch bulk external lookups to Route 53 Resolver or cache aggressively.
6. **Validate fix:** Use `dnsperf` or `kubectl exec` `dig` loops to reproduce the failure rate before and after changes.

---

### Q: How do you design an EKS workload identity and supply-chain security strategy to meet SLSA Level 3 requirements?

**Model Answer:**

Meeting SLSA L3 on EKS requires controls across build, publish, and runtime stages:

- **Hermetic, reproducible builds:** Use AWS CodeBuild with network-egress blocked or GitHub Actions OIDC with provenance attestation. Build systems must not allow mutable inputs at build time.
- **Provenance and signing:** Sign container images with **Sigstore/Cosign** and generate SLSA provenance documents, storing both in ECR alongside the image via OCI referrers API. Use AWS Signer for an AWS-native alternative.
- **Admission enforcement:** Deploy **Kyverno** or **OPA Gatekeeper** policies that verify Cosign signatures and provenance against a trusted Sigstore TUF root before any pod is admitted. Reject unsigned or unverified images at the policy layer.
- **SBOM generation and vulnerability gating:** Attach SBOMs (Syft/CycloneDX) as OCI artifacts; pipe them into **Amazon Inspector** or Grype in CI to block images with critical CVEs before push.
- **Immutable registry:** Enable ECR image immutability and tag-protection policies so deployed digests cannot be overwritten.
- **Runtime enforcement:** Combine **Falco** rules with seccomp/AppArmor profiles and read-only root filesystems to detect supply-chain compromise at runtime.
- **Audit trail:** All image promotions, policy decisions, and IRSA credential issuance should flow into CloudTrail + S3 for the immutable audit log SLSA L3 demands.

---

### Q: A large EKS cluster is experiencing node-level "NotReady" flapping on a subset of nodes every few hours, but the nodes recover without manual intervention. How do you diagnose the root cause?

**Model Answer:**

Intermittent `NotReady` that self-recovers is deceptive — it rarely points to the obvious causes. Systematic approach:

1. **Correlate timing:** `kubectl describe node <node>` — check `Conditions` history and the `lastTransitionTime`. Cross-reference with CloudWatch node-level metrics (CPU steal, network error counters) and EC2 status checks at the same timestamp.
2. **Kubelet health:** SSH (or use SSM) to an affected node and inspect `journalctl -u kubelet --since "X minutes ago"`. Look for PLEG (Pod Lifecycle Event Generator) errors — `PLEG is not healthy` means the container runtime is stalling, often a containerd or Docker daemon issue.
3. **Container runtime pressure:** Check `containerd` or `dockerd` logs for image pull storms, garbage collection pauses, or OOM events on the runtime process itself. Disk I/O saturation during image GC is a common culprit on `gp2` volumes — migrate to `gp3` with provisioned IOPS.
4. **Network plugin (CNI) failures:** For VPC CNI, check `ipamd` logs (`kubectl logs -n kube-system aws-node-<id>`). IP exhaustion in a subnet causes ipamd to stall, which can manifest as kubelet losing connectivity to the API server.
5. **EC2 maintenance events:** Call `aws ec2 describe-instance-status` — Spot interruption notices or scheduled maintenance can cause transient `NotReady` before the instance is replaced.
6. **Node-level resource pressure:** `NotReady` also fires when the node's own memory pressure triggers the kubelet's eviction manager — check `MemoryPressure` and `DiskPressure` conditions; tune eviction thresholds or right-size the node.
7. **Resolution:** Once root cause is confirmed, encode the fix in the node group launch template (e.g., containerd config, larger ephemeral storage, ENI warm pool settings) and validate with a canary node group before rolling fleet-wide.


---

## 🗓️ Added 2026-09-07 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-07 18:59 -->

### Q: How do you design an EKS cluster networking strategy to support PrivateLink-based communication between clusters and external AWS services, and what are the operational pitfalls?

**Model Answer:**

For inter-service communication that must never traverse the public internet, I use AWS PrivateLink (VPC Endpoints) to expose AWS-managed services and internal Platform services to the EKS VPC. Key design decisions:

- **VPC Endpoint placement:** Create Interface Endpoints (e.g., for ECR, S3, STS, Secrets Manager, ELB, EC2) in each AZ where EKS nodes run; missing an AZ endpoint causes asymmetric routing failures and subtle DNS resolution gaps.
- **DNS resolution:** Enable `enableDnsSupport` and `enableDnsHostnames` on the VPC; Route 53 Private Hosted Zones or endpoint-specific private DNS must resolve service hostnames to endpoint ENI IPs — misconfigured PHZs are the #1 PrivateLink support ticket.
- **Security Groups on endpoints:** Lock endpoint SGs to the node and pod CIDR ranges only; overly broad rules undermine the isolation goal.
- **Cross-cluster traffic:** For EKS-to-EKS communication across accounts or VPCs, expose services via NLB + PrivateLink rather than VPC peering; this avoids overlapping CIDR conflicts and provides per-service access control.
- **Gateway Endpoints vs. Interface Endpoints:** S3 and DynamoDB support free Gateway Endpoints (route-table based); prefer these over Interface Endpoints for cost on high-throughput workloads.
- **Operational pitfall — endpoint policy drift:** VPC Endpoint resource policies are separate from IAM; forgetting to scope them allows any principal in the VPC to call the service. Enforce policies via AWS Config rules and SCP guardrails.
- **Fargate consideration:** Fargate pods require the ECR, S3, STS, and Secrets Manager endpoints to be present; missing endpoints silently prevent pod startup with opaque "ImagePullBackOff" or credential errors.

---

### Q: Your EKS pods intermittently lose connectivity to an RDS Aurora cluster for 30–60 seconds, then self-recover. How do you diagnose and eliminate the root cause?

**Model Answer:**

This pattern — brief, self-healing connectivity loss — has several common causes in EKS and requires layered investigation:

1. **Establish a baseline:** Deploy a sidecar or DaemonSet-based TCP prober (e.g., `tcping` or a Prometheus blackbox exporter) hitting the Aurora writer endpoint every second, correlated with timestamps to match application error logs precisely.
2. **Check Aurora failover events:** In the RDS console and CloudWatch Events, look for Multi-AZ failovers or Aurora writer re-elections — these cause a DNS TTL flush period (typically 30–40 s) during which old connections time out.
3. **Connection pool behavior:** Many ORMs and connection pools cache the Aurora DNS endpoint IP; after a failover the pool holds stale connections. Fix: set connection TTL/validation (`testOnBorrow`, `keepalive`) and respect the RDS DNS TTL of 5 s in the pool config.
4. **Security Group rule evaluation:** Spot check that pod CIDR ranges (especially if using custom networking or Prefix Delegation) are covered by the Aurora SG inbound rule; a recent node scaling event expanding IP space can expose gaps.
5. **NAT Gateway SNAT port exhaustion:** If pods route through a NAT GW to reach RDS (not recommended), check `ErrorPortAllocation` CloudWatch metric; port exhaustion causes silent drops.
6. **VPC DNS throttling:** The `.2` resolver has a 1,024 packets/second/ENI limit; bursts of DNS lookups at scale cause query drops. Mitigation: enable Route 53 Resolver DNS Firewall logging, and use NodeLocal DNSCache.
7. **Resolution:** Use Aurora Proxy (RDS Proxy) to absorb failover events transparently, enforce connection pool limits at the proxy layer, and switch to persistent keep-alive connections with exponential backoff in the application.

---

### Q: How do you design an EKS platform team operating model — including cluster fleet topology, self-service developer experience, and guardrails — for an organisation with 50+ engineering teams?

**Model Answer:**

At this scale the platform team becomes a product team; the design spans topology, tooling, and culture:

**Cluster topology strategy:**
- Use a **hub-and-spoke** model: shared platform services (observability, service mesh control plane, CI runners) in a dedicated cluster; per-domain or per-environment clusters for tenant workloads. This balances blast radius isolation against operational overhead.
- Define a **cluster tier taxonomy** (e.g., Tier 1 = prod critical, Tier 2 = prod non-critical, Tier 3 = non-prod) with different SLOs, upgrade cadences, and cost allocations per tier.

**Self-service developer experience:**
- Expose cluster provisioning via an Internal Developer Portal (Backstage) backed by a Terraform/Crossplane GitOps pipeline; teams submit PRs, not tickets.
- Provide opinionated Helm chart libraries or Kustomize bases that embed security defaults (non-root, read-only FS, resource limits); teams extend, not override from scratch.
- Namespace-as-a-Service: automate namespace creation with RBAC, NetworkPolicy, ResourceQuota, and LimitRange templates via a controller (e.g., Hierarchical Namespace Controller).

**Guardrails:**
- Enforce policy via **Kyverno or OPA/Gatekeeper** in `Enforce` mode for must-have controls (image registry allowlist, no `latest` tags, required labels); use `Audit` mode for advisory policies with automated PR comments.
- SCPs and IAM permission boundaries prevent teams from bypassing IRSA constraints.
- Automated CIS/NSA benchmark scans (Trivy, kube-bench) as part of the cluster provisioning pipeline gate.

**Operational concerns:**
- Maintain a **golden AMI pipeline** using EC2 Image Builder; nodes launch only from validated, patched AMIs.
- Define a platform SLO (e.g., control-plane API p99 < 1 s, node provisioning < 5 min) and publish it on an internal status page to create accountability.
- Hold a monthly **platform review** with team leads covering cost attribution, policy violations, and roadmap — treating internal teams as customers.

---

### Q: Walk me through how you would implement and operationalise fine-grained network segmentation for EKS workloads using both Kubernetes NetworkPolicy and AWS-native controls, and explain where each layer is insufficient alone.

**Model Answer:**

Defense-in-depth for EKS network segmentation requires three complementary layers:

**Layer 1 — Kubernetes NetworkPolicy (pod-to-pod):**
- Requires a CNI that enforces NetworkPolicy; with VPC CNI, you must enable the **Network Policy Controller** (GA in EKS 1.29+) or use a policy-aware overlay like Calico or Cilium.
- Default-deny posture per namespace (`ingress: []`, `egress: []`) then explicit allow rules. Policies are namespace-scoped and cannot control traffic leaving the node to AWS services.
- **Limitation:** NetworkPolicy has no concept of FQDN-based egress (you can't write "allow egress to `api.stripe.com`"); for that you need Cilium's `CiliumNetworkPolicy` or an egress proxy.

**Layer 2 — Security Groups for Pods (SGP):**
- With VPC CNI's `ENABLE_POD_ENI=true`, individual pods get a branch ENI and can be assigned a dedicated Security Group.
- This allows SG-based rules between pods and AWS resources (RDS, ElastiCache, MSK) — the cleanest way to scope DB access without CIDR-based rules that drift as node IPs change.
- **Limitation:** SGP requires Nitro instances; not supported on Fargate with the same model; adds ENI branch limit pressure per node.

**Layer 3 — VPC-level controls (NACLs, route tables):**
- NACLs provide stateless subnet-level segmentation; useful as a coarse backstop (e.g., blocking all inter-VPC traffic not explicitly routed), but too blunt for pod-level policy.
- AWS


---

## 🗓️ Added 2026-09-08 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-08 18:17 -->

### Q: How do you design an EKS cluster bootstrap and node initialisation strategy to ensure nodes are security-hardened and configuration-compliant before they accept workloads?

**Key points an interviewer wants to hear:**

- Use **custom AMIs built with EC2 Image Builder or Packer**, baking in CIS-hardened OS configurations, approved kernel versions, and pre-pulled pause/critical images — rather than relying on userdata alone against the EKS-optimised Amazon Linux 2/AL2023 base.
- Apply **Karpenter `NodeClass` or managed node group launch templates** to inject userdata that runs a hardening script (e.g., disabling unused kernel modules, setting `auditd` rules, configuring `/etc/sysctl.d`) *before* `bootstrap.sh` registers the node with the control plane.
- Gate workload scheduling with a **startup taint** (e.g., `node.kubernetes.io/not-ready` plus a custom `bootstrapping:NoSchedule` taint) removed only after a DaemonSet-based compliance agent (e.g., a Falco/Inspector agent or custom init container) validates the node and calls the Kubernetes API to remove the taint.
- Enforce **SSM Agent presence** and enrol nodes into AWS Systems Manager for patch compliance tracking; block nodes that miss SSM heartbeats via a Lambda-driven Node auto-remediation loop.
- Integrate **Amazon Inspector container scanning** and **EC2 scanning** so newly launched nodes are assessed within seconds; couple this with EventBridge rules that cordon or drain nodes flagged with critical CVEs above a configurable CVSS threshold.
- Store the golden AMI ID in **SSM Parameter Store** and reference it in Terraform/CDK so all node groups always pull the latest approved image; failed AMI validation in CI blocks the parameter update.
- **Behavioral angle:** Be ready to discuss a specific case where a misconfigured userdata script caused nodes to register but fail kubelet TLS bootstrap, and how you used `cloud-init` logs via SSM Session Manager to diagnose it without SSH access.

---

### Q: How do you design an EKS strategy for batch and queue-driven workloads — such as data-processing pipelines — and what are the trade-offs between Kubernetes Jobs, Kueue, and purpose-built AWS services like AWS Batch?

**Key points an interviewer wants to hear:**

- **Kubernetes Jobs + Karpenter** suit teams that need tight Kubernetes-native integration (shared RBAC, namespaces, IRSA, pod-level observability) and tolerate some framework overhead; Karpenter's `consolidationPolicy` and `expireAfter` handle ephemeral node lifecycle cleanly.
- **Kueue** adds gang-scheduling, quota management, and workload priority across namespaces — essential when multiple teams compete for GPU/CPU burst capacity; it integrates with JobSet for distributed training without a separate scheduler.
- **AWS Batch with EKS compute environments** offloads job queue management, fair-share scheduling, and array job orchestration to the managed service while still running containers on EKS nodes; best when the organisation already owns Batch expertise or needs cost-allocation reporting per job queue.
- Key trade-off: AWS Batch abstracts retry logic and dependency graphs (via Step Functions integration) but couples you to AWS APIs and limits pod-level Kubernetes scheduling flexibility (affinity, topology spread).
- For **high-throughput, short-duration jobs** (seconds to minutes), Kubernetes Job overhead (API server write amplification, etcd pressure) becomes significant; consider chunking via indexed Jobs and setting conservative `ttlSecondsAfterFinished` to reduce object churn.
- Pair any batch strategy with **Spot Instances for cost** but design jobs to be **checkpointable** (S3 or EFS intermediate state) and use `terminationGracePeriodSeconds` with SIGTERM handlers to flush in-flight work before Spot reclamation.
- **Observability:** emit custom CloudWatch or Prometheus metrics on queue depth, job age, and failure rate; set HPA on the job-dispatch component if using a work-queue pattern (e.g., SQS-triggered consumers).

---

### Q: A security team reports that a compromised pod in your EKS cluster has attempted a lateral movement attack by querying the EC2 Instance Metadata Service (IMDS) to harvest node IAM credentials. How do you contain the incident and harden the cluster long-term?

**Immediate containment:**

1. **Isolate the pod** — apply a `NetworkPolicy` denying all egress/ingress and, if needed, cordon and drain the node to prevent scheduling new workloads there; preserve the node for forensics before terminating.
2. **Revoke / rotate** the node's IAM instance profile credentials via IAM's `deny` condition on `aws:TokenIssueTime`; invalidate any IMDS-derived STS tokens by attaching an explicit Deny policy scoped to the node role.
3. Capture pod filesystem snapshot, memory dump (via `kubectl exec` or Falco-triggered Lambda), and CloudTrail events in the blast-radius window.

**Root-cause & hardening:**

- The fundamental exposure is that **IMDSv1 was enabled** or **hop-limit was ≥ 2**, allowing containers to reach `169.254.169.254`. Enforce **IMDSv2-only with hop-limit = 1** in all launch templates so container-originated IMDS calls are dropped at the hypervisor.
- Implement **IRSA / EKS Pod Identity** for all workloads so pods never need node-level credentials; audit via AWS Config rule `ec2-instance-profile-attached` and a custom rule checking that no pod mounts the default service account with `automountServiceAccountToken: true` unnecessarily.
- Deploy **Falco** with the `aws_metadata_service_access` rule to alert in real time when any process inside a container queries the IMDS endpoint.
- Enforce **restricted Pod Security Standards** (no `hostNetwork`, no privileged containers) and **OPA/Kyverno policies** blocking `hostPID` and `hostIPC`, which are common pivot points post-IMDS compromise.
- Review **VPC security groups** on nodes — outbound to `169.254.169.254` should be restricted, and consider a VPC endpoint for SSM/S3 to eliminate internet egress paths the attacker might exploit.

---

### Q: How do you design an EKS platform for regulated financial services workloads that must comply with PCI-DSS and achieve sub-100 ms p99 latency SLAs simultaneously — and where do compliance and performance requirements conflict?

**Architecture pillars:**

- **Network segmentation:** Run the cardholder data environment (CDE) workloads in **dedicated node groups within private subnets**, separated from non-CDE workloads by distinct VPCs and AWS Network Firewall; use VPC endpoints for all AWS service communication to eliminate internet traversal.
- **Encryption in transit:** Enforce mTLS via a service mesh (Istio/App Mesh) for all east-west traffic — PCI DSS Req 4 demands encryption of CHD in transit, but mTLS sidecar overhead adds **1–5 ms per hop**; mitigate by tuning Envoy connection pools, enabling HTTP/2 multiplexing, and co-locating tightly coupled services via pod topology spread within the same AZ.
- **Encryption at rest:** Use **EBS volumes with CMK-backed KMS encryption** for any persistent CHD; the per-I/O KMS call adds latency — offset by enabling **KMS request caching** in the CSI driver and choosing `io2 Block Express` volumes for consistent sub-1 ms storage latency.
- **Logging and audit:** PCI requires tamper-evident audit logs (Req 10); stream all pod logs and Kubernetes audit logs to **CloudWatch Logs with S3 Object Lock (WORM)** — but high-volume log shipping can saturate the node's network interface; use **Fluent Bit with async buffering and back-pressure** to isolate logging I/O from application traffic.
- **Conflict: least-privilege vs. automation speed.** PCI change control (Req 6) demands peer review and approval workflows that can slow deployment pipelines; resolve by implementing **GitOps with required PR approvals** and automated compliance gates (OPA Conftest in CI) so policy checks are fast and human review is scoped to risk-tiered changes only.


---

## 🗓️ Added 2026-09-09 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-09 18:17 -->

### Q: How do you design an EKS cluster observability strategy for cost attribution and chargeback across multiple teams sharing a cluster?

**Key points an interviewer wants to hear:**

- **Label discipline is foundational**: enforce namespace-level and pod-level labels (`team`, `cost-center`, `environment`) via admission webhooks (OPA/Gatekeeper or Kyverno) so every resource is attributable before it lands in the cluster.
- **Metrics pipeline**: deploy Kubecost or OpenCost alongside Prometheus; both ingest node pricing from AWS Cost and Usage Reports (CUR) and apply proportional allocation based on CPU/memory requests vs. actual usage, with idle cost distribution configured per policy (shared equally, proportional, or charged to a "platform" cost center).
- **Spot and Savings Plan amortisation**: normalise EC2 pricing in the tool so Spot savings are not silently absorbed by the platform team—map instance lifecycle to pod scheduling events.
- **Network egress attribution**: tag VPC flow logs with pod metadata using the AWS VPC CNI's ENI-tagging feature and correlate with CUR line items; egress is often the largest surprise cost.
- **Showback vs. chargeback**: start with showback dashboards (Grafana + Kubecost API) shared with teams weekly; move to chargeback only after label hygiene is consistently above ~95% coverage, otherwise teams dispute numbers and trust collapses.
- **Storage and data-transfer costs**: surface EBS/EFS PVC costs by cross-referencing PersistentVolume names with AWS volume IDs in CUR; often missed in Kubernetes-only tooling.
- **Governance**: publish allocation policies in your platform runbook, review monthly with team leads, and feed anomalies back into capacity planning.

---

### Q: A critical EKS workload shows correct pod logs but customers report partial request failures that never appear in application traces. How do you diagnose and resolve gaps in your distributed tracing pipeline?

**Key diagnostic steps:**

1. **Sampling rate audit**: check whether the tracing SDK (X-Ray, OTEL Collector) is configured with a sampling rate that drops spans before they reach the backend—partial failures at low RPS are often silently discarded by head-based sampling.
2. **Collector pipeline health**: inspect OTEL Collector `receivers`, `processors`, and `exporters` metrics (`otelcol_exporter_send_failed_spans`); a misconfigured batch processor or queue overflow will silently drop spans without pod-level errors.
3. **Context propagation gaps**: verify W3C TraceContext or B3 headers are propagated across *every* hop—ALB, service mesh sidecars, async SQS consumers, and Lambda invocations all commonly break trace context; use `X-Amzn-Trace-Id` passthrough on ALB and confirm the SDK reads it.
4. **Sidecar resource starvation**: if using a sidecar collector pattern, check that the sidecar container has sufficient CPU/memory limits; under load it can queue-drop spans while the main container appears healthy.
5. **Clock skew**: nodes with significant NTP drift cause spans to appear out-of-order or be rejected by the backend's time-window validation; confirm `chrony` is running on nodes and check CloudWatch `NTPSkew` metric.
6. **Resolution**: implement tail-based sampling for error traces to guarantee 100% capture of failed requests regardless of overall sample rate; add collector self-observability dashboards and alert on `drop_rate > 0`.

---

### Q: How do you design an EKS platform to support safe, progressive multi-cluster canary releases where traffic is shifted across clusters rather than within a single cluster?

**Architecture and trade-offs:**

- **Global load balancing layer**: use Route 53 weighted routing or AWS Global Accelerator endpoint weights to split traffic between two EKS clusters (stable and canary) at the DNS/anycast layer; this avoids in-cluster traffic-splitting complexity and works for any protocol.
- **Cluster parity guarantee**: both clusters must run identical Kubernetes versions, add-on versions, and node AMIs; a GitOps source of truth (Flux/ArgoCD with cluster-scoped ApplicationSets) ensures configuration drift doesn't confound canary signal.
- **Observability alignment**: each cluster emits metrics with a `cluster_role=canary|stable` label; a unified Grafana dashboard overlays error rate, latency, and saturation for direct comparison—this is your promotion gate.
- **Automated promotion/rollback**: a promotion controller (Argo Rollouts cross-cluster plugin or a custom Lambda) reads the Grafana/CloudWatch metric API, adjusts Route 53 weights incrementally (5% → 20% → 50% → 100%), and rolls back by flipping weight to 0 if the error budget burns too fast.
- **Stateful workload challenge**: databases must be readable from both clusters simultaneously during the shift; use Aurora Global Database with read endpoints or ensure the canary cluster writes to the same primary with latency accounted for in SLO definition.
- **Trade-off**: cross-cluster canary doubles running compute cost during the window and adds DNS TTL latency to rollback (mitigate with low TTLs and Global Accelerator's near-instant weight propagation); it is most justified for high-blast-radius changes like runtime or CNI upgrades.
- **Cleanup**: automate decommission of the canary cluster post-promotion via Terraform pipelines to avoid zombie clusters accumulating cost.

---

### Q: Describe a time you had to make a significant architectural decision on EKS under uncertainty, where the right answer wasn't clear. How did you frame the decision and what was the outcome?

**What a strong answer demonstrates:**

- **Structured ambiguity handling**: name a concrete decision (e.g., choosing between Karpenter in early GA vs. Cluster Autoscaler for a 500-node production fleet, or adopting EKS Pod Identity before broad tooling support existed).
- **Decision framework**: explain how you decomposed uncertainty into *knowable now* vs. *unknowable without experimentation*—used a time-boxed spike (1–2 weeks) to validate the riskiest assumption rather than making a fully speculative choice.
- **Stakeholder alignment**: describe how you communicated the trade-off to non-technical stakeholders using a lightweight ADR (Architecture Decision Record) with explicit reversibility cost—not just a Slack message.
- **Outcome and learning**: be honest about partial success or unexpected complications (e.g., "Karpenter's consolidation caused a brief surge in pod evictions during a high-traffic window that we hadn't load-tested for"), and explain what observability gaps you closed as a result.
- **Reversibility as a first-class criterion**: strong candidates mention they weighted reversibility heavily under uncertainty—choosing the option that was cheaper to undo if wrong, even if slightly less optimal if right.
- **Red flags to avoid**: claiming certainty you didn't have, not mentioning how you validated the decision, or describing a purely solo decision without cross-functional input.


---

## 🗓️ Added 2026-09-10 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-10 18:04 -->

### Q: How do you design an EKS strategy for Windows node workloads running alongside Linux nodes, and what are the key operational constraints?

**Model Answer:**

EKS supports Windows nodes via managed node groups running Windows Server Core AMIs, but they introduce meaningful constraints that must be planned for deliberately.

Key design points:
- **Node isolation**: Windows nodes cannot run Linux system pods (CoreDNS, aws-node, kube-proxy variants differ), so you must taint Windows nodes (e.g., `os=windows:NoSchedule`) and use `nodeSelector`/tolerations to prevent Linux workloads landing on them. A Linux node group must always co-exist to host cluster-critical DaemonSets.
- **CNI limitations**: The Amazon VPC CNI on Windows does not support all features available on Linux — notably, Network Policy enforcement requires a separate solution (e.g., Calico for Windows or NPN). IPv6 is unsupported on Windows nodes as of recent releases.
- **AMI patching cadence**: Windows AMIs are significantly larger and patch cycles are longer. Use SSM Patch Manager or bake custom AMIs with EC2 Image Builder; node recycling windows must account for longer drain times due to Windows graceful shutdown behaviour.
- **Licensing and cost**: Windows nodes carry an additional OS licensing surcharge on EC2. Right-size carefully and favour Savings Plans over Spot (Spot interruption handling on Windows is less mature).
- **Image pull latency**: Windows container base images are large (2–6 GB). Pre-pull images on node startup using a DaemonSet or bake them into the AMI to avoid cold-start latency impacting pod scheduling SLAs.
- **Monitoring**: CloudWatch Container Insights has partial Windows support; supplement with Prometheus windows-exporter for node-level metrics.

The honest architectural recommendation is to minimise Windows node usage, containerising only workloads that genuinely cannot be ported, and to treat the Windows node pool as a secondary fleet with its own lifecycle policy.

---

### Q: A team's EKS workload passes all load tests in staging but suffers from severe thundering-herd startup failures in production during a cold deployment. How do you diagnose and remediate this?

**Model Answer:**

Thundering-herd on cold deployment typically manifests as a burst of pods starting simultaneously, overwhelming a downstream dependency (database, cache, external API, or the Kubernetes API itself), causing cascading failures that look like an application bug.

**Diagnosis steps:**
1. Correlate pod `startedAt` timestamps with downstream error spikes — if all pods become ready within a 5-second window and errors begin immediately, the pattern is clear.
2. Check if connection pool exhaustion is occurring at the database layer (RDS `DatabaseConnections` CloudWatch metric, `max_connections` on Aurora).
3. Review application startup code for synchronous cache warm-up or schema migration calls executed by every replica simultaneously.
4. Check HPA/Karpenter scaling events — a sudden scale-out after a deployment can compound the effect.

**Remediation:**
- **Stagger pod startup**: Use `minReadySeconds` on the Deployment to slow rolling updates, or reduce `maxSurge` to limit simultaneous new pods.
- **Add jitter in application startup**: Introduce a randomised sleep (50–500 ms) before the application opens connections or warms caches.
- **Decouple schema migrations**: Run migrations as a pre-upgrade Helm hook Job, not at application startup.
- **Connection pooling proxy**: Front RDS with RDS Proxy to absorb connection burst without hitting `max_connections`.
- **Rate-limit readiness**: Use a custom readiness probe with back-off so pods don't all become Ready (and start receiving traffic) at the identical instant.
- **Staging parity**: Replicate production replica counts and downstream connection limits in staging to expose the pattern before promotion.

---

### Q: How do you design an EKS cluster topology and scheduling strategy to support strict data-residency requirements where certain workloads must never leave a specific AWS Availability Zone?

**Model Answer:**

Data-residency at the AZ level (rather than region level) is an unusual but real requirement, typically driven by latency guarantees for local data stores or regulatory interpretations of "zone" as a physical boundary.

**Topology design:**
- Create **per-AZ node groups** with explicit AZ labels (e.g., `topology.kubernetes.io/zone=eu-west-1a`) and taint them so only intentional workloads schedule there (e.g., `az-pinned=eu-west-1a:NoSchedule`).
- Use `nodeAffinity` with `requiredDuringSchedulingIgnoredDuringExecution` — not `preferred` — to make AZ pinning a hard constraint, not a hint.
- Set `topologySpreadConstraints` with `whenUnsatisfiable: DoNotSchedule` scoped to the target zone to prevent the scheduler from spreading replicas across zones.

**Storage**: Ensure PVCs use `WaitForFirstConsumer` binding mode so the EBS volume is provisioned in the same AZ as the pod; use a StorageClass with `allowedTopologies` restricted to that AZ.

**Networking**: If the workload communicates with a zonal Aurora replica or ElastiCache node, configure the Service's `topologyKeys` or use AWS Local Zones / Outposts if the requirement extends beyond AZ to physical location.

**Operational risks to communicate**:
- Single-AZ designs sacrifice Kubernetes' default HA model; an AZ outage takes down the pinned workload entirely.
- Cluster Autoscaler and Karpenter must be configured with matching AZ constraints to avoid provisioning replacement capacity in the wrong zone.
- Document the business justification and accept the availability trade-off explicitly in an Architecture Decision Record.

---

### Q: Describe how you would design an EKS-based platform to support secure, isolated development environments (per-developer or per-feature-branch) without runaway cost or cluster sprawl.

**Model Answer:**

Per-developer or per-branch environments ("preview environments") on EKS require balancing isolation, speed, and cost — getting any one wrong makes the platform unusable or unaffordable.

**Namespace-per-environment model (preferred for most cases):**
- Provision a dedicated namespace per branch/developer using a GitOps controller (Argo CD `ApplicationSet` with a `git` generator keyed on branch name or PR number).
- Apply `ResourceQuota` and `LimitRange` per namespace to cap CPU/memory; use Karpenter with node consolidation enabled so idle environments don't hold warm nodes.
- Use `NetworkPolicy` to enforce namespace isolation — environments should not communicate laterally.
- Inject environment-specific config via Helm values or Kustomize overlays parameterised on branch name.

**Cost controls:**
- Schedule a CronJob or use a Kubernetes operator (e.g., `kube-janitor`) to delete namespaces after a TTL (e.g., 48 hours of inactivity) or on PR close via a CI webhook.
- Use Spot instances for the dev-environment node pool; dev workloads tolerate interruption.
- Share cluster-level services (ingress controller, observability stack, image pull cache) across all environments rather than replicating per namespace.

**Isolation trade-offs**: Namespace isolation is logical, not hard; for stricter isolation (e.g., if environments run customer data in testing), consider vcluster (virtual clusters) to provide API server-level isolation within a single physical cluster, at the cost of slightly higher resource overhead and operational complexity.

**Ingress**: Use wildcard DNS (`*.dev.internal.example.com`) with a single ALB and host-based routing rules auto-generated per environment, so each branch gets a unique URL without provisioning new load balancers.


---

## 🗓️ Added 2026-09-11 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-11 18:09 -->

### Q: How do you design an EKS cluster strategy for extremely latency-sensitive workloads — such as high-frequency trading or real-time bidding — where microsecond-level jitter is unacceptable?

**Model Answer:**

- **Node placement**: Use dedicated tenancy EC2 instances (`--instance-tenancy dedicated`) or bare-metal instance types (e.g., `c6i.metal`) to eliminate noisy-neighbour effects; pin workloads to specific AZs to avoid cross-AZ latency.
- **CPU isolation**: Use `static` CPU Manager policy and Guaranteed QoS pods (matching `requests == limits`) so the kubelet pins threads to dedicated physical cores; disable CPU throttling via cgroup v2 tuning.
- **NUMA awareness**: Enable Topology Manager (`best-effort` or `restricted` policy) alongside Memory Manager so the kernel scheduler respects NUMA locality for both CPU and memory.
- **Kernel and OS tuning**: Use a custom AMI (via Bottlerocket or Ubuntu with PREEMPT_RT patch) with tuned IRQ affinity, disabled transparent huge pages, and SR-IOV / ENA Express enabled for sub-100 µs NIC latency.
- **Networking**: Place producer and consumer pods in the same placement group (cluster placement group) to minimise intra-rack hops; use host networking (`hostNetwork: true`) to bypass the CNI overlay stack where latency budgets demand it.
- **Scheduler hints**: Use `podAffinity` with `topologyKey: kubernetes.io/hostname` to co-locate communicating pods; set `priorityClass` to guarantee eviction order under pressure.
- **Observability**: Instrument with eBPF-based tools (e.g., Cilium Hubble, `bpftrace`) for nanosecond-resolution latency histograms rather than application-level metrics that add overhead.
- **Trade-off**: These optimisations reduce scheduling flexibility and increase cost significantly; validate with production-representative load before committing to the architecture.

---

### Q: A cluster operator reports that Karpenter is repeatedly launching and terminating nodes in a tight loop — "thrashing" — causing instability and elevated AWS costs. How do you diagnose and resolve this?

**Model Answer:**

Karpenter thrashing typically results from a mismatch between provisioned node capacity and workload consolidation or disruption settings. Systematic approach:

1. **Check disruption budget and consolidation config**: Review `NodePool` `disruption.consolidationPolicy` and `consolidateAfter` — overly aggressive consolidation (e.g., `consolidateAfter: 0s`) causes Karpenter to remove nodes before pods fully migrate, triggering re-provisioning.
2. **Inspect node TTL vs. pod startup time**: If `expireAfter` is shorter than application startup + readiness probe time, nodes expire before workloads stabilise, causing a perpetual cycle.
3. **Look for anti-affinity/topology conflicts**: Pods with `podAntiAffinity` requiring unique nodes may prevent bin-packing; Karpenter terminates under-utilised nodes but the displaced pods immediately force new single-pod nodes.
4. **Review NodePool label/taint drift**: If a `NodePool` selector changed mid-flight, existing nodes no longer match and Karpenter decommissions them while simultaneously provisioning replacements — ensure label changes are batched.
5. **Check Spot interruption handling**: Rapid Spot interruptions (via EC2 Instance Rebalance or ITN) paired with narrow instance-type diversification triggers constant replacement; widen `instanceFamily` or add On-Demand fallback.
6. **Remediation**: Set `disruption.budgets` with a `maxUnavailable` cap, tune `consolidateAfter` to `≥ 1m`, and enable `do-not-disrupt` annotations on stateful or slow-starting pods during diagnosis.
7. **Metrics to watch**: `karpenter_nodes_terminated_total`, `karpenter_nodes_created_total`, and CloudWatch EC2 `RunInstances`/`TerminateInstances` API call rates are the fastest indicators.

---

### Q: How do you design an EKS platform to support safe, zero-downtime schema migrations for stateful services that use relational databases, where both old and new pod versions coexist during a rolling deployment?

**Model Answer:**

This is a classic **expand/contract** (a.k.a. parallel-change) pattern problem applied to Kubernetes rolling deployments:

- **Expand phase**: Write migrations that are *backward-compatible* — add nullable columns, new tables, or indexes without dropping or renaming existing ones. The old pod version continues to function against the migrated schema.
- **Migration job gating**: Use a Kubernetes `Job` or an init container in the new `Deployment` that runs `alembic upgrade head` / `flyway migrate` *before* new pods become ready. Gate with a `preStop` hook on old pods only after the job succeeds, preventing simultaneous migration runs. Use a distributed lock (e.g., via Postgres advisory lock) to serialise multi-pod job execution.
- **Deployment strategy**: Configure `maxSurge: 1, maxUnavailable: 0` to ensure old pods only terminate after new pods pass readiness probes, guaranteeing overlap exists only during the transition window.
- **Contract phase**: In a *subsequent* deployment (decoupled release), remove deprecated columns or rename once all old pod instances are gone — never in the same release.
- **Feature flags**: Wrap application code that references new schema objects in feature flags so both versions can be deployed from a single artefact; avoids branching deployment pipelines.
- **Rollback design**: Migrations must be *reversible* (down migrations) or the rollback strategy must be data-loss-free (e.g., re-adding a dropped column as nullable). Document rollback SLOs explicitly.
- **EKS-specific tooling**: Use Argo Rollouts `prePromotionAnalysis` to run schema validation smoke tests before promoting the stable ReplicaSet, automatically aborting if validation fails.

---

### Q: Describe how you would design an EKS platform governance model — including policy guardrails, admission controls, and audit mechanisms — for a large enterprise with hundreds of development teams operating under a hub-and-spoke cluster topology.

**Model Answer:**

Governance at enterprise scale requires layered, automated controls rather than manual review:

- **Policy-as-code via OPA/Gatekeeper or Kyverno**: Define a central `ConstraintTemplate` library (stored in a governed Git repo) covering mandatory labels, image registry allowlists, resource request/limit requirements, and prohibited capabilities. Sync to all spoke clusters via GitOps (Flux or ArgoCD App-of-Apps). Kyverno is preferred for teams that find Rego opaque — it uses Kubernetes-native YAML policies.
- **Admission webhook tiering**: Separate policies into `deny` (hard guardrails — e.g., no `privileged: true`, no `latest` tags), `warn` (advisory — e.g., missing liveness probes), and `audit` (logging-only for new policy rollout). This prevents policy changes from causing sudden breakages.
- **Namespace-scoped delegation**: Hub cluster hosts a `PlatformTeam` namespace with cluster-scoped resources; spoke namespaces are owned by dev teams. Use `HierarchicalNamespaceController` (HNC) or Capsule/vCluster for safe namespace-level tenancy boundaries so platform team policies propagate automatically to child namespaces.
- **Audit and compliance reporting**: Enable EKS API server audit logs to CloudWatch Logs with a structured query layer (Athena or OpenSearch); build weekly compliance dashboards from `kubectl get constraint -o json` policy violation counts. Export to a centralised SIEM for SOC visibility.
- **Change management for guardrails**: Policy changes go through a PR process with mandatory review by a Platform Architecture Board; new `deny` policies are deployed in `warn` mode for a 30-day soak period, with violation counts tracked and communicated to teams before enforcement.
- **Developer self-service**: Publish a developer portal (Backstage) with policy documentation, a policy simulator (OPA Playground integrated with the live `ConstraintTemplate` library), and a `ValidatingAdmissionPolicy` dry-run CLI tool so teams can validate manifests locally before CI.
- **Escape-hatch process**: Define a formal exception workflow (ticketed, time-bounded, CISO-approved


---

## 🗓️ Added 2026-09-12 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-12 17:41 -->

### Q: How do you design an EKS strategy for graceful pod disruption during node maintenance, and what are the common failure modes that cause SLA breaches?

**Model Answer:**

Graceful disruption depends on the correct interplay of several Kubernetes primitives working together:

- **PodDisruptionBudgets (PDBs):** Define `minAvailable` or `maxUnavailable` so the eviction API blocks unsafe drains; a common mistake is setting `maxUnavailable: 0` on every deployment, which deadlocks rolling node replacements entirely.
- **Termination grace period:** Set `terminationGracePeriodSeconds` to reflect actual shutdown time — not the default 30 s. Applications must trap SIGTERM and drain in-flight requests; missing this causes 502s during Kubernetes-initiated evictions.
- **`preStop` hooks:** Add a short sleep (`preStop: exec sleep 5`) to absorb the lag between pod removal from endpoints and load-balancer deregistration propagating through kube-proxy or AWS Target Groups — this is the single most common source of brief 502 spikes during drains.
- **Node drain ordering with Karpenter/CA:** Karpenter respects PDBs during voluntary disruption via the `Disruption` budget API; CA uses the eviction API. Validate both paths in staging with chaos tooling (e.g., `karpenter.sh/do-not-disrupt` annotation tests).
- **Common failure modes:** PDB misconfiguration blocking drains indefinitely; `minReadySeconds` not set, causing premature traffic routing to cold pods; ALB target deregistration delay not matching `terminationGracePeriodSeconds`; and missing `topology.kubernetes.io/zone` spread constraints causing all replicas to be co-located and simultaneously evicted.
- **Operational hygiene:** Automate drain validation in CI by running `kubectl drain --dry-run` against staging clusters; alert on stuck PDB-blocked drains exceeding a threshold.

---

### Q: A multi-tenant EKS cluster starts hitting the 110-pod-per-node limit on several nodes, causing scheduling failures. How do you systematically address this without emergency cluster expansion?

**Model Answer:**

The 110-pod limit is a hard kernel/kubelet constraint (also constrained by ENI secondary IP capacity on VPC CNI), so the fix has both immediate and architectural layers:

**Immediate triage:**
- Run `kubectl describe nodes | grep -A5 "Allocatable"` and cross-reference pod counts per node with `kubectl get pods -A -o wide | awk '{print $8}' | sort | uniq -c | sort -rn`.
- Identify daemon-set overhead — every DaemonSet pod counts against the limit; audit and remove unnecessary DaemonSets (logging agents, monitoring collectors that can be consolidated).

**Short-term mitigations:**
- Increase `max-pods` per node by switching to **prefix delegation** on VPC CNI (`ENABLE_PREFIX_DELEGATION=true`), which dramatically increases available IP slots per ENI and allows raising `max-pods` to 250+ on nitro instances — no cluster expansion needed.
- Move batch or burst workloads to Fargate or dedicated Karpenter node pools with smaller instance types (more nodes, same total capacity, higher aggregate pod ceiling).

**Architectural remediation:**
- Right-size requests so the scheduler prefers fewer, larger nodes for compute-heavy pods and reserves pod-dense nodes for lightweight services.
- Introduce **Karpenter NodePool constraints** that select instance families with higher ENI/IP density (e.g., `m5.4xlarge` vs `m5.large`) for namespaces expected to run many small pods.
- Establish a platform policy: pod-per-node utilisation is a tracked capacity metric surfaced via observability dashboards, with alerts at 80% of the limit.

---

### Q: How do you design an EKS strategy for handling API deprecations across Kubernetes minor-version upgrades, and what governance mechanisms prevent deprecated APIs from blocking future upgrades?

**Model Answer:**

API deprecations are one of the leading causes of upgrade freezes in mature EKS fleets. A structured strategy has three layers:

**Detection:**
- Deploy **Pluto** (Fairwinds) or **kubent** as a CI gate that scans all Helm charts, raw manifests, and in-cluster live objects against the target Kubernetes version's removed-API list. Fail PRs that introduce deprecated API versions.
- Enable **API server audit logs** with a filter for `k8s.io/deprecated=true` to surface in-cluster usage of deprecated APIs by controllers, operators, and CRDs — things CI scanning misses.

**Remediation workflow:**
- Maintain a deprecation backlog tracked per-team in the platform team's JIRA/Linear board, auto-populated from Pluto scan results in each namespace.
- Use `kubectl convert` (or Helm `--api-versions` override) to migrate manifests; for third-party operators, track upstream release timelines and pin to versions that support the target API group.

**Governance:**
- Enforce via OPA/Gatekeeper: a policy that rejects `CREATE`/`UPDATE` of resources using removed API versions in the target minor version — applied to staging clusters first as a dry-run gate.
- Adopt a **version-skew window policy**: no workload team may be more than one minor version behind the cluster's Kubernetes version. This prevents the anti-pattern of skipping upgrades until APIs are hard-removed.
- Run a "shadow upgrade" canary cluster (same workloads, next K8s version) continuously; diff its API audit logs against production to surface surprises before the upgrade window.

**Operational tip:** EKS will block control-plane upgrades if deprecated APIs in the removed list are still in active use — treat the AWS pre-upgrade check as a lagging indicator, not the primary gate.

---

### Q: Describe how you would design an EKS-based platform to support a SaaS product where each customer requires a dedicated, isolated Kubernetes namespace with guaranteed resource quotas — and the customer count is expected to grow from 50 to 5,000 over 18 months.

**Model Answer:**

This is a namespace-per-tenant soft-multitenancy problem that hits scaling limits in both the Kubernetes control plane and the operational model well before 5,000 tenants:

**Namespace provisioning automation:**
- Build a **Tenant Controller** (CRD + controller pattern, implemented with controller-runtime) that reconciles a `Tenant` custom resource into: a namespace, `ResourceQuota`, `LimitRange`, `NetworkPolicy` (default-deny + allow-ingress-from-gateway), RBAC RoleBindings, and an IRSA-linked service account — all idempotent and GitOps-managed via Flux/ArgoCD App-of-Apps.
- Use **Helm library charts** or **Crossplane Compositions** for the tenant template to ensure consistency and allow policy updates to propagate across all tenants via a single chart version bump.

**Control-plane scaling considerations:**
- etcd key count and API server watch fan-out grow linearly with namespace count. At 5,000 namespaces, benchmark etcd performance; AWS-managed EKS etcd is opaque, so track API server latency (`apiserver_request_duration_seconds`) as a proxy.
- Consider a **cluster-per-tier model**: a fleet of clusters segmented by customer tier (free, professional, enterprise), with Karpenter handling compute elasticity within each. This bounds blast radius and etcd load per cluster.
- Use **ACM + Route53 + wildcard ALB** for tenant URL routing; avoid per-tenant load balancers (AWS account limits).

**Resource isolation:**
- `ResourceQuota` + `LimitRange` provide soft compute isolation. For noisy-neighbour CPU, evaluate **CPU Manager** policy (`static`) on dedicated node pools for premium tiers.
- `NetworkPolicy` enforces namespace egress/ingress isolation; pair with Cilium for identity-aware enforcement and observability.

**Operational at scale:**
- Automate tenant lifecycle (create, suspend, delete) with a reconciliation loop that handles partial failure gracefully (idempotent steps, status conditions on the CRD).
- Alert on `ResourceQuota` utilisation >85% per tenant namespace to trigger proactive upsell or quota expansion workflows — surface this via a per-tenant observability dashboard backed by label-scoped Prometheus recording rules.
- At 5,000 tenants, label cardinality


---

## 🗓️ Added 2026-09-13 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-13 17:54 -->

### Q: How do you design an EKS strategy for handling control-plane audit log volume at scale without incurring runaway CloudWatch costs?

EKS control-plane audit logs can easily generate hundreds of GB per day in large clusters, and the default CloudWatch Logs ingestion and retention pricing makes naive enablement extremely expensive. My approach layers **selective log-level configuration**, **log routing**, and **retention discipline**. First, I enable only the audit log types genuinely needed for compliance (`audit`, `authenticator`), suppressing `scheduler` and `controllerManager` verbosity unless actively debugging. Second, I use a **Fluent Bit DaemonSet or Kinesis Data Firehose subscription filter** on the CloudWatch log group to route high-volume audit events to S3 with Parquet conversion via Firehose, reserving CloudWatch retention (7–14 days) only for operational triage. For compliance queries I use **Athena** over the S3 sink. I apply CloudWatch metric filters to alarm on anomalous API call rates (e.g., `list secrets` spikes) so I don't need to retain everything hot. Finally, I set explicit `RetentionInDays` on all EKS log groups via IaC — an omission that is the single most common source of runaway bills — and enforce it with AWS Config.

---

### Q: How do you design an EKS platform to enforce and validate resource quotas and admission policies as a hard multi-team governance boundary, and what breaks when you get it wrong?

Resource quotas alone (`LimitRange`, `ResourceQuota`) are necessary but insufficient because they don't prevent misconfigured manifests from reaching the scheduler or enforce organisational conventions. My governance stack layers three controls. **Admission webhooks** (Kyverno or OPA/Gatekeeper) enforce policies such as mandatory resource requests/limits, disallowed host-path mounts, and required label taxonomies before objects persist — any cluster without this will see quota bypass through partially-specified pods. **Namespace-scoped ResourceQuotas** set hard CPU/memory/PVC ceilings per team namespace, sized from historical VPA recommendations rather than guesswork. **LimitRanges** set default requests/limits so pods without explicit values don't schedule as burstable or BestEffort accidentally. Common failure modes: policy webhook availability — if the webhook is not configured with `failurePolicy: Fail` and has no HA replicas, a crashing webhook takes down all admission for that scope; quota sum mismatches with actual node capacity causing systemic pending; and drift when teams create resources through `kubectl` bypassing CI pipelines. I close the last gap by restricting direct `kubectl apply` to break-glass roles and enforcing GitOps as the only write path.

---

### Q: A blue/green cluster migration on EKS (moving workloads from an old cluster to a new one) is running weeks behind schedule and causing escalating risk. How do you diagnose the bottleneck and recover the programme?

This is a classic programme failure disguised as a technical one, so I triage both dimensions simultaneously. Technically, cluster migrations stall on: **stateful workload data re-platforming** (PVC migration, replication lag, schema compatibility), **IRSA/Pod Identity role re-binding** (teams forget to update trust policies for the new OIDC issuer), **hardcoded cluster-internal DNS or endpoint references** in application config, and **admission/policy delta** between clusters causing manifest rejections on the new side. I run a **migration readiness checklist** per service: DNS portability, IAM role rebinding, external dependency allow-listing, and smoke-test coverage. To recover schedule I introduce **traffic-splitting at the load balancer layer** (weighted target groups or Route 53 weighted records) so we can migrate 5–10% of traffic per service to the new cluster incrementally rather than big-bang cutovers, decoupling migration risk from migration speed. Behaviourally, I hold a **programme retrospective mid-flight** to identify which teams are blocked on platform tooling versus their own readiness, then dedicate platform engineers as embedded migration buddies for the longest-tail teams. I also establish a hard cutover date with executive sponsorship to eliminate indefinite parallel-run cost drag.

---

### Q: How do you design an EKS strategy for running and securing AI/LLM inference workloads that have large model artefacts, long startup times, and unpredictable per-request latency profiles?

LLM inference on EKS introduces four atypical operational challenges that standard Kubernetes patterns don't address well. **Model loading latency**: containers that take 3–10 minutes to load a multi-GB model from S3 or EFS make default readiness probe timeouts and HPA reaction times dangerous. I pre-warm nodes using Karpenter node templates that mount models at launch via an init container pulling from S3 with `s3-mountpoint` or a shared EFS access point, and I set `initialDelaySeconds` and `failureThreshold` on readiness probes conservatively. **Scaling dynamics**: token-per-second throughput saturates non-linearly, so I use **KEDA with a custom SQS queue depth or GPU utilisation scaler** rather than CPU-based HPA, which is meaningless for GPU-bound inference. **Node topology**: I pin inference pods to GPU node groups (p4d, g5, inf2) using `nodeSelector` and `tolerations`, and I use `topologySpreadConstraints` to prevent model replica concentration on a single AZ. **Security**: model artefacts are IP-sensitive assets; I enforce S3 VPC endpoints with bucket policies restricting access to the pod's IRSA role, and I use network policies to isolate inference namespaces from tenant workloads. For cost, I combine On-Demand for a guaranteed baseline (to avoid cold-start on Spot interruption during active inference) with Spot for batch/offline inference jobs, separated by priority class.


---

## 🗓️ Added 2026-09-14 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-14 19:43 -->

### Q: How do you design an EKS strategy for handling IPv4 exhaustion in large VPCs, and what are the trade-offs between the available CIDR-extension approaches?

**Model Answer:**

IPv4 exhaustion is a common pain point at scale. The primary mitigations on EKS are:

- **VPC secondary CIDRs (RFC 1918 or 100.64.0.0/10 CG-NAT space):** Attach additional CIDRs to the VPC and create new subnets; the VPC CNI can assign pod IPs from these. CG-NAT space is popular because it doesn't conflict with corporate routing, but some enterprises block it at the transit gateway.
- **Prefix delegation (VPC CNI ≥ 1.9):** Instead of assigning one IP per pod, assign a /28 prefix to each ENI slot, multiplying pod density per node 16×. This is the lowest-friction win — no topology changes required — but requires Nitro instance types and inflates the size of IP reservations even if pods don't use them all.
- **Custom networking:** Separate pod and node IP spaces by routing pod traffic through secondary ENIs in different subnets. Enables using large pod subnets without touching node subnets, but adds operational complexity and disables `externalTrafficPolicy: Local` without extra care.
- **IPv6 dual-stack:** The cleanest long-term solution; pods get globally unique IPv6 addresses so exhaustion is effectively eliminated. The trade-off is that not all third-party tooling, legacy databases, or on-premises systems are IPv6-ready.

Governance: enforce subnet-size standards and prefix-delegation as defaults via a platform Helm chart and admission webhook; audit IP utilisation weekly with a Lambda querying the EC2 `DescribeSubnets` API and alert before subnets drop below a 20 % free-IP threshold.

---

### Q: A senior engineer proposes replacing all EKS managed node groups with fully self-managed node groups to gain more control. How do you evaluate and respond to this proposal?

**Model Answer:**

This is a classic control-vs-operational-burden trade-off. The key points to cover:

- **What managed node groups give you:** AWS handles node group rolling upgrades, drain sequencing, ASG lifecycle hooks, and health-check integration. Critically, `eksctl upgrade nodegroup` or console-driven upgrades drain and cordon nodes safely — removing this means you own that automation entirely.
- **Legitimate reasons to go self-managed:** Custom AMIs with kernel patches not yet in EKS-optimised AMIs, custom `kubelet` flags not exposed by managed groups, specialised instance types (e.g., Mac instances), or integration with custom launch template pipelines that conflict with managed-group constraints.
- **Hidden costs of self-managed:** You must write and maintain your own upgrade automation (typically via rolling ASG instance refresh + lifecycle hooks), your own node registration validation, and your own health-gate logic. Incident risk increases because AWS's tested drain path is no longer your safety net.
- **Middle path:** Karpenter replaces both approaches for most clusters — it provides fine-grained instance selection, fast scale-out, and automatic node consolidation without the node-group model at all. For stable, predictable baseline capacity Karpenter NodePools with custom `NodeClass` AMI selectors satisfy most "control" requirements.

**Recommendation:** Reject broad replacement. Accept self-managed only for specific node pools where a concrete, documented capability gap exists, and require the team to own an automated upgrade runbook reviewed by the platform team before it ships to production.

---

### Q: How do you design an EKS strategy for compliance-driven image scanning and runtime threat detection, and what are the gaps that each tool layer leaves?

**Model Answer:**

A defence-in-depth model across four layers:

1. **Build-time scanning (Trivy / Snyk / ECR Enhanced Scanning with Inspector):** Catches known CVEs before the image is pushed. Gap: zero-days, mis-configurations not expressed as CVEs, and packages added at runtime (e.g., `curl` downloaded inside a container entrypoint) are invisible.
2. **Admission-time policy (Kyverno or OPA/Gatekeeper):** Blocks images not sourced from approved ECR repos, lacking a recent scan pass, or missing required labels/SBOMs. Gap: policy bypass if the admission webhook itself is unavailable (always run in `FailClosed` mode with multiple replicas) or if someone has direct `kubectl exec` access.
3. **Runtime threat detection (Amazon GuardDuty EKS Runtime Monitoring or Falco):** Detects anomalous syscalls (e.g., unexpected shell exec, `/proc` scraping, crypto-mining patterns). GuardDuty is low-ops but has a fixed ruleset; Falco is flexible but requires rule maintenance and a daemonset that itself needs hardening.
4. **Network-level detection (VPC Flow Logs + GuardDuty network findings + network policies):** Identifies unexpected egress or east-west communication post-compromise.

**Key gaps to articulate:** No single tool closes the window between image push and admission; SBOM generation (Syft + Cosign attestation) is the bridge that lets admission policy verify supply-chain provenance rather than just a scan result. Integrate findings into a SIEM (Security Hub → EventBridge → Slack/PagerDuty) so runtime alerts have an SLA-driven response path, not just a dashboard.

---

### Q: Describe how you would design the EKS cluster RBAC model for a platform team that must grant developers self-service access without allowing privilege escalation.

**Model Answer:**

The core risk is that any subject with `create`/`update` on `ClusterRoleBinding` or `RoleBinding` in a privileged namespace can grant themselves or others higher permissions — so those verbs must be reserved for the platform team only.

**Design principles:**

- **Namespace-scoped RBAC only for developers:** Grant `edit` or custom `Role` objects (never `ClusterRole edit` bound at cluster scope). Developers can do everything within their namespace; nothing crosses namespace boundaries.
- **No `bind` or `escalate` verbs for developers:** Kubernetes 1.17+ `escalate` verb prevents a user from creating a RoleBinding that grants permissions they don't already hold. Audit this via `kubectl auth can-i` checks baked into CI.
- **RBAC via GitOps only:** All `Role`, `ClusterRole`, `RoleBinding`, and `ClusterRoleBinding` objects are managed in a platform GitOps repo. Kyverno policy blocks `kubectl apply` of RBAC resources by non-platform service accounts at admission time.
- **Break-glass access:** A time-limited `ClusterRoleBinding` to `cluster-admin` is issued via an internal CLI that writes to an audit log, sends a Slack alert, and auto-expires the binding after 4 hours using a CronJob or Kyverno `cleanupPolicy`.
- **Audit continuously:** Export RBAC objects nightly to S3 via a Kubernetes Job; diff against the GitOps state to detect out-of-band mutations. Surface any new `ClusterRoleBinding` to `cluster-admin` as a P1 security alert.


---

## 🗓️ Added 2026-09-15 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-15 18:42 -->

### Q: How do you design an EKS strategy for control-plane scalability when running thousands of Custom Resource Definitions and high-volume operators, and what are the failure modes to watch for?

**Model Answer:**

At scale, etcd becomes the primary bottleneck: each CRD instance is stored as a key-value entry, and operators that reconcile frequently can saturate etcd with watch events and list operations. Key design principles:

- **Limit CRD cardinality** — avoid patterns where one CRD instance is created per ephemeral object (e.g., per-request resources); prefer aggregation.
- **Operator tuning** — set `--sync-period`, `--max-concurrent-reconciles`, and use informer caches with label-selector filtering to reduce API server fan-out.
- **Separate operator namespaces and RBAC** — scope watches to specific namespaces so operators don't trigger cluster-wide list/watch storms.
- **etcd health metrics** — alert on `etcd_db_total_size_in_bytes` (warn at 6 GB, hard limit 8 GB), `etcd_request_duration_seconds` p99, and `apiserver_request_duration_seconds` by verb/resource.
- **Pagination and rate limiting** — ensure operators use paginated list calls (`Limit`/`Continue`) and respect client-side rate limits (`QPS`/`Burst` in the controller-runtime rest config).
- **Fleet segmentation** — for very high CRD volumes, consider dedicated clusters per domain (e.g., separate clusters for CI workloads vs. production) to isolate etcd pressure.

Common failure modes: etcd compaction lag causing watch re-sync storms; a single runaway operator issuing un-paginated list calls on a large resource type; CRD conversion webhooks adding latency to every API call of that resource.

---

### Q: A team has enabled the EKS VPC CNI's network policy controller, but pods that should be isolated are still communicating freely. How do you systematically diagnose and fix this?

**Model Answer:**

Start by confirming the foundational prerequisites before assuming policy logic is wrong:

1. **Verify the network policy controller is actually active** — check that `ENABLE_NETWORK_POLICY` env var is set to `true` on the `aws-node` DaemonSet, and that `aws-network-policy-agent` pods are running on every node and healthy.
2. **Check node kernel and eBPF support** — the VPC CNI network policy controller uses eBPF; nodes must run kernel ≥ 5.10 (Amazon Linux 2023 or AL2 with updated kernel). Older AMIs silently fall back to no enforcement.
3. **Validate policy selector labels** — use `kubectl get networkpolicy -o yaml` and cross-check `podSelector` labels against actual pod labels with `kubectl get pod --show-labels`. Label mismatches are the most common cause.
4. **Check policy direction** — confirm both ingress and egress rules are defined as needed. A missing egress policy on the source pod allows outbound traffic regardless of the destination's ingress rules.
5. **Inspect eBPF maps** — on the node, use `bpftool prog list` and check agent logs for policy programming errors; failed eBPF map updates mean policies are not enforced even if they appear applied in the API.
6. **Namespace isolation** — ensure a default-deny policy exists in the namespace; NetworkPolicy is additive, so without a baseline deny, all traffic remains allowed.
7. **Test with `kubectl exec` + `curl`** — instrument connectivity tests between specific pod pairs to confirm before/after, and use `aws-network-policy-agent` debug logging to trace policy decisions.

---

### Q: How do you design an EKS platform to support tenant-level egress control — ensuring different teams' pods exit to the internet through different NAT Gateways or egress IPs — and what are the trade-offs?

**Model Answer:**

This is a common requirement in regulated multi-tenant environments where per-team IP allowlisting on downstream systems is mandatory. Available approaches:

- **Per-team subnet + NAT Gateway** — place each tenant's node group or Fargate profile in dedicated subnets with their own route table pointing to a dedicated NAT Gateway. Traffic egresses from a predictable, team-specific elastic IP. Trade-off: NAT Gateway per team is expensive ($0.045/hr + data processing), and subnet proliferation increases VPC complexity.
- **VPC CNI secondary IP with custom routing** — use the VPC CNI's `AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG` feature to assign pod ENIs to specific subnets distinct from the node subnet, enabling per-pod-subnet egress routing. This gives finer-grained control but requires careful ENI capacity planning.
- **Egress gateway via service mesh or proxy** — route all outbound traffic through a per-tenant Envoy egress gateway or a Squid proxy tier, applying source-NAT at the proxy layer. Adds latency and an operational proxy fleet but allows egress IP assignment without VPC subnet proliferation.
- **AWS Network Firewall + GWLB** — centralize egress through a firewall VPC with per-tenant route tables. Supports domain-based filtering and centralised logging but adds routing complexity and cost.

Key trade-offs: subnet-per-team is operationally simple but costly and hits VPC subnet limits at scale; proxy-based egress is flexible but introduces a critical-path dependency. Always combine with egress NetworkPolicy to enforce which pods can reach the egress path at all.

---

### Q: Describe how you would architect and operate an EKS cluster fleet upgrade program across 50+ clusters with varying team ownership, and what governance mechanisms prevent clusters from falling critically behind on Kubernetes versions.

**Model Answer:**

At fleet scale, ad-hoc upgrades become untenable; the program needs to be systematic and policy-enforced:

- **Version skew policy** — define an organisational SLA: clusters must not be more than N-2 minor versions behind the current EKS-supported release. Codify this as an AWS Config rule or custom policy that alerts and escalates automatically.
- **Cluster metadata registry** — maintain a central inventory (e.g., a DynamoDB table or Backstage catalog) recording each cluster's current version, owner, last-upgrade date, and upgrade-window schedule. Feed this into dashboards and on-call runbooks.
- **Staged upgrade rings** — group clusters into rings (sandbox → dev → staging → prod), promoting upgrades through rings with a mandatory soak period and automated smoke tests (kube-bench, workload health checks) before proceeding.
- **Automation with Terraform/CDK + CI pipelines** — define the target cluster version in code; a GitOps PR pipeline applies version bumps, runs pre-flight checks (deprecated API scan via `pluto` or `kubent`, add-on compatibility matrix), and requires team sign-off before merging.
- **Managed node group rolling updates** — use EKS managed node group update configs with `maxUnavailable` tuning per criticality tier; Karpenter clusters require draining and re-provisioning nodes to the new AMI.
- **Escalation path** — clusters approaching end-of-support trigger automated Jira tickets to team leads and skip-level managers; unresponsive clusters after a defined date are force-upgraded during a maintenance window by the platform team with documented authority.
- **Add-on compatibility gates** — before each upgrade, run an automated check against the EKS add-on version compatibility matrix (VPC CNI, CoreDNS, kube-proxy) and block the upgrade pipeline if incompatible add-on versions are detected.


---

## 🗓️ Added 2026-09-16 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-16 18:38 -->

### Q: How do you design an EKS strategy for handling cluster-level secrets rotation without causing application downtime, and what are the common failure modes?

**Model Answer:**

The core challenge is decoupling secret rotation from application restarts. Key design decisions:

- **External Secrets Operator (ESO) or Secrets Store CSI Driver** syncs secrets from AWS Secrets Manager/Parameter Store into Kubernetes Secrets or mounted volumes; rotation is propagated on a configurable refresh interval without pod restarts when using volume mounts with `syncSecret.enabled` and application-level file watching.
- **Versioned secret ARNs** in Secrets Manager allow you to stage a new secret version to `AWSPENDING`, validate it, then promote to `AWSCURRENT` — giving applications a window to drain old credentials.
- **Application-side rotation awareness** is critical: apps must re-read credentials from the filesystem or re-fetch from the SDK rather than caching them indefinitely in memory. This is the most common failure mode.
- **Dual-credential windows**: For database passwords, RDS Proxy or application-level dual-credential support (accepting both old and new password simultaneously) eliminates the gap between rotation and propagation.
- **Common failure modes**: (1) CSI driver volume not refreshing because `rotationPollInterval` is too long; (2) Kubernetes Secrets cached by kubelet not propagated when pods use `envFrom` (environment variables require a pod restart, unlike volume mounts); (3) race conditions where some pods pick up the new secret before the backend accepts it.
- **Governance**: Use CloudTrail + EventBridge to alert on rotation events and trigger automated canary validation before full rollout.

---

### Q: How do you design an EKS strategy for high-churn, short-lived job workloads — such as CI runners or ephemeral build environments — and what are the scaling and cost trade-offs?

**Model Answer:**

High-churn job workloads have distinct characteristics: bursty demand, short lifespans (seconds to minutes), and high scheduling overhead. The recommended architecture:

- **Karpenter** is strongly preferred over Cluster Autoscaler here because it can provision a node in ~30–60 seconds and consolidate aggressively between bursts; set `consolidationPolicy: WhenEmpty` or `WhenUnderutilized` with short `consolidateAfter` windows (e.g., 30s) to reclaim idle nodes quickly.
- **Dedicated NodePools** for CI workloads with taints/tolerations prevent job pods from landing on long-lived service nodes, avoiding noisy-neighbour disruption and enabling aggressive instance-type diversification across spot capacity pools.
- **Spot Instances with interruption handling** are cost-effective for CI since most jobs can be retried; use `karpenter.sh/interruption-queue` with SQS-based interruption handling to cordon and drain nodes before reclamation.
- **Avoid StatefulSet/PVC patterns** for ephemeral builds; use emptyDir with `medium: Memory` for small temp files or leverage S3-backed build caches (e.g., Buildkite, GitHub Actions cache action) to externalise state.
- **Pod scheduling overhead**: For very short jobs (< 60s), node startup latency dominates. Mitigate with warm pool pre-provisioning or by running a small baseline node count for immediate scheduling.
- **Cost trade-off**: Aggressive consolidation reduces idle compute waste but increases API server churn (frequent node create/delete events); monitor etcd object count and API server request rate to detect saturation.

---

### Q: A multi-team EKS cluster is experiencing intermittent scheduling failures where pods sit in "Pending" despite nodes appearing to have sufficient CPU and memory. How do you systematically diagnose and resolve this?

**Model Answer:**

When capacity appears available but scheduling fails, the issue is almost always a non-resource constraint. Systematic approach:

1. **`kubectl describe pod <pod>`**: Read the `Events` section for the scheduler's explicit rejection reason — this is the single most important diagnostic step. Common messages: `0/N nodes are available: N node(s) had taint that the pod didn't tolerate`, `Insufficient ephemeral-storage`, `node(s) didn't match Pod's node affinity/selector`.
2. **Ephemeral storage and extended resources**: CPU/memory shown in `kubectl top nodes` does not include ephemeral-storage pressure or custom extended resources (e.g., GPU, hugepages). Check `kubectl describe node` for `Allocatable` vs `Requests` across all extended dimensions.
3. **Topology spread constraints**: A misconfigured `topologySpreadConstraint` with `maxSkew: 1` across zones can block scheduling if one zone already has more pods than others, even when aggregate capacity is free.
4. **Taint/toleration drift**: Node groups created by Karpenter or via lifecycle hooks may have acquired unexpected taints (e.g., from a DaemonSet or node problem detector). Verify with `kubectl get nodes -o json | jq '.items[].spec.taints'`.
5. **Scheduler throughput**: In very large clusters (1000+ nodes), the scheduler queue depth may be backlogged. Check `scheduler_pending_pods` and `scheduler_scheduling_duration_seconds` metrics; increase `--kube-api-qps` or deploy a second scheduler for batch workloads.
6. **Resolution pattern**: Fix the immediate constraint, then add alerting on `kube_pod_status_phase{phase="Pending"} > 0 for 5m` with a runbook reference to this diagnostic flow.

---

### Q: Describe a situation where you had to advocate against a business stakeholder's preferred EKS architectural decision. How did you handle the disagreement and what was the outcome?

**Model Answer:**

This question probes influence without authority and technical leadership under pressure. A strong answer structure:

- **Situation framing**: "A VP of Engineering wanted to consolidate all teams — including high-compliance PCI workloads — onto a single shared EKS cluster to reduce operational overhead. I believed this introduced unacceptable blast radius and compliance scope creep."
- **Approach taken**: I prepared a structured trade-off document rather than a flat objection. It quantified the compliance cost (PCI scope expansion would pull 12 additional services into quarterly audits, estimated at ~$200K/year in audit effort) against the operational saving (~2 FTE cluster management overhead for separate clusters).
- **Building alignment**: I brought in the CISO and lead auditor to validate the compliance risk assessment, so the technical concern was backed by regulatory authority, not just architectural preference. I also proposed a middle path: a dedicated PCI cluster managed by the same platform tooling (Terraform modules, shared GitOps patterns) to reduce the operational delta.
- **Outcome**: The middle path was adopted. The PCI cluster was spun up within the existing platform framework in three weeks; the operational overhead delta was less than 0.5 FTE, well within the compliance savings.
- **Key principle demonstrated**: Technical advocacy is most effective when it translates architectural risk into business-relevant terms (cost, compliance exposure, time) and offers a concrete alternative rather than a binary objection.


---

## 🗓️ Added 2026-09-17 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-17 18:48 -->

### Q: How do you design an EKS strategy for handling node-level kernel and OS vulnerabilities on Bottlerocket and Amazon Linux 2023 managed nodes, and what are the operational trade-offs?

**Model Answer:**

- **Bottlerocket** is the preferred choice for security-sensitive workloads: it has a minimal, read-only root filesystem, automatic transactional OS updates via `apiclient`, and a gVisor/Bottlerocket-aware attack surface, making CVE patching faster and more deterministic.
- For managed node groups, the primary patching mechanism is **node group version updates** — AWS releases new AMIs, you update the launch template version, and managed node groups perform a rolling replacement with respect to PodDisruptionBudgets.
- **Operational trade-off**: Bottlerocket limits deep OS customisation (no `apt`/`yum`, restricted SSH by default via SSM admin container), which can conflict with teams that run node-level daemons or require custom kernel modules. Amazon Linux 2023 offers more flexibility but a larger attack surface.
- Implement **automated AMI drift detection**: compare the AMI ID in running node groups against the latest EKS-optimised AMI via the SSM Parameter Store path (`/aws/service/bottlerocket/...`), and alert or auto-trigger updates when drift exceeds a policy threshold (e.g., 14 days).
- Pair OS patching with **runtime threat detection** (Falco or GuardDuty EKS Runtime Monitoring) so that zero-days exploited before the patch cycle fires an alert rather than going silent.
- For Karpenter-managed nodes, bake AMI selection into `EC2NodeClass` with `amiSelectorTerms` pinned to a specific AMI family, and use a CI pipeline to publish a new `EC2NodeClass` version when a new AMI passes your validation suite — avoiding uncontrolled AMI drift.
- **Key interview signal**: distinguish between *data-plane AMI patching* (managed node group rollout, Karpenter node drift) and *control-plane CVEs* (AWS-managed, no operator action needed beyond staying on a supported minor version).

---

### Q: A team reports that their EKS workload's HorizontalPodAutoscaler is not scaling despite CPU metrics being well above the target threshold. How do you systematically diagnose and resolve this?

**Model Answer:**

Start with `kubectl describe hpa <name>` — the `Conditions` section will surface the most common root causes immediately: `AbleToScale`, `ScalingActive`, and `ScalingLimited` each have machine-readable reasons.

**Common root causes and checks:**

1. **Metrics pipeline broken** — HPA relies on `metrics-server` (for CPU/memory) or a custom metrics adapter (Prometheus Adapter, KEDA). Verify `kubectl top pods` returns data; if it errors, the metrics-server is the failure point. Check metrics-server logs for scrape failures, especially if node-level mTLS or network policies block kubelet port 10250.
2. **Missing resource requests** — HPA computes utilisation as `current / requested`. If the pod has no `resources.requests.cpu`, the HPA reports `<unknown>` utilisation and will not scale. Enforce requests via admission policy.
3. **`scaleTargetRef` mismatch** — the HPA must reference the correct `apiVersion` and `kind`; a wrong reference causes silent no-ops.
4. **`minReplicas`/`maxReplicas` ceiling** — confirm the current replica count is not already at `maxReplicas`; the HPA will show `ScalingLimited: TooManyReplicas`.
5. **Cooldown/stabilisation window** — default scale-down stabilisation is 5 minutes; scale-up has a 3-minute default. If the spike is short-lived, the HPA may have already stabilised before action.
6. **KEDA vs. HPA conflict** — if KEDA is also managing the same deployment, it creates its own HPA, and the two can conflict; remove the manual HPA.

**Resolution path**: fix the metrics pipeline first, enforce resource requests via OPA/Kyverno, validate with `kubectl get --raw "/apis/metrics.k8s.io/v1beta1/namespaces/<ns>/pods"`, then retest with a sustained load generator.

---

### Q: How do you design an EKS strategy for cost-optimised, resilient use of Spot Instances for production workloads, and what failure modes must you explicitly engineer against?

**Model Answer:**

- **Diversification is the foundational principle**: specify a broad set of instance families and sizes in Karpenter `NodePool` (or Cluster Autoscaler's node group pool) — ideally 10+ compatible types — so the scheduler can always find capacity even during Spot shortages in a single pool.
- Use **Spot interruption handling** proactively: AWS sends a 2-minute interruption notice via EC2 instance metadata and EventBridge. Deploy the **AWS Node Termination Handler** (or rely on Karpenter's built-in interruption queue) to cordon and drain the node gracefully before the 2-minute window closes, respecting PodDisruptionBudgets.
- **Workload suitability**: stateless, horizontally scalable services with fast startup times (<30 seconds) are ideal. Stateful workloads, leader-elected singletons, and anything with a long startup time are poor candidates unless you run at least one on-demand replica per critical component.
- **Spread and topology constraints**: use `topologySpreadConstraints` across multiple AZs and combine with `podAntiAffinity` to avoid all replicas landing on Spot nodes in a single AZ that experiences a simultaneous Spot reclamation wave.
- **Capacity rebalancing signals**: subscribe to EC2 Capacity Rebalancing recommendations (separate from interruption notices, arriving earlier) via Karpenter's interruption SQS queue to proactively replace at-risk nodes before the hard 2-minute window.
- **On-demand baseline**: for critical services, run a minimum replica count on on-demand nodes using node selectors or `nodeAffinity` with a `preferredDuringSchedulingIgnoredDuringExecution` fallback, and use Spot only for burst capacity.
- **Key trade-off to articulate**: Spot saves 60–80% compute cost but introduces non-deterministic interruptions; the architecture must treat Spot nodes as ephemeral infrastructure, not stable hosts — any assumption of node longevity is an anti-pattern.

---

### Q: Describe how you would lead a post-incident review after a major EKS outage, and what systemic changes you would drive to prevent recurrence. Walk through a realistic example.

**Model Answer:**

**Realistic scenario**: A misconfigured Karpenter `NodePool` change (wrong instance family filter) caused all new nodes to launch without the EBS CSI driver DaemonSet being scheduled (node selector mismatch), resulting in all StatefulSet pods failing to attach PVCs cluster-wide for 40 minutes during a peak traffic window.

**Post-incident review process:**

- **Blameless framing from the start**: the review focuses on system and process failures, not individual error. The misconfiguration was possible because the change lacked a pre-production validation gate.
- **Timeline reconstruction**: use CloudTrail (API calls), Kubernetes audit logs, and a correlated observability timeline (Grafana/CloudWatch) to establish a precise sequence — change applied → nodes launched → DaemonSet selector mismatch detected → PVC attachment failures → on-call page → mitigated.
- **Five whys**: Why did pods fail? PVC attach failed. Why? EBS CSI driver not present on new nodes. Why? Node selector in DaemonSet didn't match new node labels introduced by the NodePool change. Why did the change go undetected? No staging environment mirrors Karpenter `NodePool` config; change was applied directly to production via a manual `kubectl apply`. Why was manual apply possible? GitOps enforcement (ArgoCD) had an exception for Karpenter config due to a legacy bypass.

**Systemic changes driven:**
1. Remove the ArgoCD bypass — all Karpenter manifests flow through GitOps with mandatory PR review.
2. Add a pre-merge CI check that validates `NodePool` changes against DaemonSet node selectors using a policy-as-code rule (OPA Conftest).
3. Implement


---

## 🗓️ Added 2026-09-18 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-18 18:03 -->

### Q: How do you design an EKS strategy for etcd health and API server request throttling as the cluster scales to thousands of nodes and tens of thousands of objects?

**Model Answer:**

etcd is the single most critical bottleneck in a large EKS control plane, even though AWS manages it. Key design principles:

- **Object count discipline**: Aggressively prune stale objects — completed Jobs, old ReplicaSets, expired Events — using `ttlSecondsAfterFinished`, `revisionHistoryLimit`, and event TTL tuning. Unbounded growth in object count directly degrades etcd and API server list performance.
- **List/watch optimisation**: Ensure all controllers and monitoring agents use **watch** rather than repeated **list** calls. Audit `--watch-cache-sizes` and ensure informers share caches rather than each opening independent watches (e.g., avoid multiple in-cluster clients per process).
- **API priority and fairness (APF)**: EKS 1.20+ enables APF by default. Define `FlowSchema` and `PriorityLevelConfiguration` objects to ring-fence critical system traffic (node heartbeats, kube-scheduler) from lower-priority automation or CI tooling that floods the API server with requests.
- **Avoid chatty CRD controllers**: Controllers with tight reconciliation loops and no exponential back-off generate disproportionate API server load. Enforce requeue rate limits and use `controller-runtime`'s built-in rate limiting.
- **Shard workloads across clusters**: When a single cluster exceeds ~1,000 nodes or ~150,000 objects, the correct architectural answer is cluster sharding — don't try to tune your way past the physics of a single etcd ring.
- **Observability signals**: Monitor `apiserver_request_duration_seconds`, `etcd_request_duration_seconds`, and `apiserver_current_inflight_requests` via the EKS control-plane CloudWatch metrics namespace; alert before throttling becomes visible to workloads.

---

### Q: A team wants to use EKS Fargate exclusively for all workloads to eliminate node management overhead. What are the architectural constraints you would surface before approving this, and under what conditions would you push back?

**Model Answer:**

Fargate on EKS eliminates node management but imposes significant architectural constraints that must be surfaced explicitly:

- **No DaemonSets**: Fargate pods run one-pod-per-virtual-node; DaemonSets are unsupported. Any sidecar-based observability, security agents (Falco, Datadog), or log forwarders must be injected as sidecars via admission webhooks — increasing pod complexity and resource overhead.
- **No privileged containers or host networking**: Workloads requiring `hostNetwork`, `hostPID`, or privileged security contexts (e.g., eBPF-based tools, GPU workloads, some service meshes) cannot run on Fargate.
- **Persistent storage limitations**: Only EFS (via CSI) is supported; EBS is not. Workloads needing block storage or high-IOPS persistent volumes cannot use Fargate.
- **Cold start latency**: Fargate provisions a new microVM per pod, which takes 30–90 seconds. This is unacceptable for latency-sensitive autoscaling, Job workloads with tight deadlines, or burst traffic patterns.
- **Cost at scale**: Fargate pricing is per-vCPU/memory-second with no Reserved or Savings Plan pricing equivalent for EKS Fargate (unlike EC2). At sustained high utilisation, EC2-based node groups are materially cheaper.
- **My recommendation**: Fargate is excellent for low-volume, variable, or bursty workloads where operational simplicity outweighs cost. For sustained, high-throughput, or infrastructure-dependent workloads, I would push back and propose a hybrid model — Fargate for auxiliary services, managed node groups for core workloads.

---

### Q: How do you design an EKS multi-cluster fleet management strategy, including config synchronisation, policy enforcement, and visibility, without creating an unmanageable operational burden?

**Model Answer:**

At scale, ad hoc per-cluster management becomes untenable. The strategy layers across three concerns:

- **Config synchronisation**: Use a GitOps controller (Flux or ArgoCD) with an **app-of-apps** or **ApplicationSet** pattern to declaratively synchronise cluster addons, namespaces, RBAC, and workloads from a single Git source of truth. Cluster-specific overrides are expressed as Kustomize overlays or Helm values files keyed by cluster metadata.
- **Policy enforcement**: Deploy Kyverno or OPA/Gatekeeper as a standard addon via the GitOps pipeline to every cluster. Policies are authored centrally and versioned in Git; `PolicyExceptions` are peer-reviewed. Use AWS Config with a custom rule or Security Hub integration to detect clusters missing required policy controllers.
- **Add-on lifecycle**: Use **EKS Managed Add-ons** (VPC CNI, CoreDNS, kube-proxy, EBS CSI) to delegate patching to AWS for common components. For third-party addons, pin versions in Git and use Renovate or Dependabot to propose version bumps via PR.
- **Fleet visibility**: Aggregate metrics and alerts into a central observability plane (e.g., Amazon Managed Prometheus with cross-account scraping, or a centralised Grafana fleet dashboard). Tag all clusters consistently (`environment`, `team`, `region`) and surface this in AWS Resource Explorer.
- **Cluster API or eksctl pipelines**: Codify cluster creation itself — VPC, node groups, addons — in infrastructure-as-code (Terraform or CDK) with a cluster vending machine pattern so new clusters are born already compliant.
- **Key guardrail**: Resist the temptation to allow per-cluster manual drift. Every exception applied by SSH or `kubectl` outside GitOps becomes invisible operational debt. Enforce this culturally and technically via RBAC that limits direct cluster access.

---

### Q: Describe how you would conduct and structure a blameless post-mortem after a customer-impacting EKS incident, and how you translate its findings into durable architectural improvements rather than one-off fixes.

**Model Answer:**

A high-quality post-mortem does two things: it builds shared understanding without blame, and it produces systemic improvements rather than tactical patches.

- **Timeline construction**: Within 24 hours, assemble a precise timeline from CloudTrail, CloudWatch Logs, ALB access logs, and application logs. Every action — automated or human — is included. This prevents competing narratives and surfaces the true sequence of contributing factors.
- **Five-whys to systemic causes**: Push the analysis past the proximate cause ("a pod OOMKilled") to systemic causes ("resource limits were absent because the admission policy only warned, not denied, and the staging environment had more memory than production"). Resist stopping at human error as a root cause — human error is always a symptom.
- **Action items with owners and deadlines**: Each finding maps to a concrete action with a named owner and a due date. Categorise actions: **detection** (we didn't know fast enough), **prevention** (the failure should have been impossible), and **mitigation** (blast radius should have been smaller). Unowned actions become shelfware.
- **Architectural translation**: Prevention actions should challenge the architecture. If a single misconfigured Deployment caused cluster-wide disruption, the architectural answer is namespace-scoped resource quotas, pod disruption budgets, and admission control — not "be more careful next time." Document these as Architecture Decision Records (ADRs) so the rationale is preserved.
- **Feedback loops**: Share the post-mortem openly across teams (sanitised if needed for external parties). Track action item completion in a backlog reviewed monthly. Re-run GameDay exercises or chaos tests specifically targeting the failure mode after mitigations are in place to verify effectiveness.
- **Culture signal**: How leadership responds to post-mortems sets the cultural tone. If engineers fear punishment, incidents get under-reported and analysis stays shallow. Publicly acknowledging good post-mortem work reinforces the behaviour you want at scale.


---

## 🗓️ Added 2026-09-19 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-19 17:45 -->

### Q: How do you design an EKS strategy for cross-cluster service discovery and traffic routing without a full service mesh?

**Model Answer:**

- **CoreDNS chaining / stub zones**: Configure CoreDNS with stub zones that forward `<cluster>.local`-style FQDNs to a central Route 53 Private Hosted Zone, allowing pods in one cluster to resolve services in another without a mesh sidecar.
- **AWS Cloud Map**: Register services at deploy-time into Cloud Map namespaces; clients resolve via DNS or the Cloud Map API, decoupling discovery from cluster internals.
- **NLB + PrivateLink anchors**: Expose inter-cluster services through internal NLBs (or PrivateLink endpoints for strict isolation) so that cross-cluster traffic has a stable IP and never hairpins through the public internet.
- **ExternalDNS**: Run ExternalDNS in each cluster to publish `Service` and `Ingress` records into shared Route 53 zones automatically, keeping DNS entries consistent with the actual live endpoints.
- **Trade-offs to articulate**: This approach eliminates sidecar overhead and control-plane complexity but sacrifices mTLS, fine-grained retries, and traffic-shifting that a mesh provides; it's appropriate when latency budget is tight or mesh operational maturity is low.
- **Failure modes**: DNS TTL caching can cause stale routing after a pod or node failure; mitigate with short TTLs plus health-check-based weighted records, and ensure clients implement exponential back-off.

---

### Q: A team wants to adopt GitOps with Flux or Argo CD on EKS, but the cluster manages sensitive production workloads. What security boundaries and operational safeguards do you enforce?

**Model Answer:**

- **Separate GitOps controller permissions from application permissions**: The Argo CD / Flux controller's ServiceAccount uses IRSA scoped only to the resources it reconciles; it should never inherit broad cluster-admin rights.
- **Repository access hygiene**: Source repos use deploy keys (read-only) or OIDC-based GitHub App tokens; secrets are never committed — only sealed-secret or SOPS-encrypted ciphertext, with the decryption key held in AWS KMS accessible only by the controller's IRSA role.
- **Admission gate before sync**: Pair the GitOps controller with an OPA/Gatekeeper or Kyverno policy engine so that even a PR that passes code review is rejected at admission if it violates policy (e.g., `privileged: true`, missing resource limits).
- **Progressive delivery gating**: For production, require a manual sync gate or a Argo CD `SyncWindow` that restricts automatic reconciliation to maintenance windows; automated rollout only in non-prod.
- **Drift detection as a security signal**: Enable Argo CD's out-of-sync alerting; unexpected drift (someone `kubectl apply`-ing directly) triggers a PagerDuty alert and should be treated as a potential incident, not just an ops nuisance.
- **Multi-tenancy isolation**: Use Argo CD `AppProject` resources to fence teams — each project can only target specific destination namespaces/clusters and source repos, preventing one team's GitOps pipeline from touching another's workloads.
- **Audit trail**: All reconcile events write to CloudTrail (via the API server) and Argo CD's own audit log, shipped to a SIEM; this satisfies change-management audit requirements in regulated environments.

---

### Q: How do you design an EKS strategy for handling long-running, stateful gRPC streaming connections through AWS Load Balancer infrastructure, and what failure modes must you plan for?

**Model Answer:**

- **NLB over ALB for persistent streams**: ALB terminates HTTP/2 streams at the load balancer and multiplexes them, which can cause unexpected stream resets; NLB operates at L4 and preserves end-to-end gRPC framing, making it the preferred choice for long-lived bidirectional streams.
- **Connection draining alignment**: Set NLB target-group deregistration delay to be longer than your longest expected stream lifetime (or your client's reconnect timeout); a mismatch causes in-flight streams to be abruptly reset during deployments.
- **`preStop` hook + `terminationGracePeriodSeconds`**: Configure pods with a `preStop` sleep matching the draining delay so the process doesn't exit before connections are fully drained; gRPC servers should also honour `SIGTERM` by stopping new stream acceptance while completing existing ones.
- **Health check vs. keepalive tuning**: NLB TCP health checks and gRPC keepalive pings (`KEEPALIVE_TIME`, `KEEPALIVE_TIMEOUT`) must be co-tuned; overly aggressive keepalives cause idle connection churn, while too-loose values mask dead backend detection.
- **Client-side load balancing consideration**: For very high fan-out (e.g., thousands of streaming subscribers), consider moving load balancing to the client layer using xDS/Envoy rather than relying solely on NLB, since NLB connections are persistent and can create hot backends if streams are long-lived.
- **Failure modes**: Spot interruption or node drain terminates streams without client retry logic noticing immediately — ensure clients implement gRPC status code `UNAVAILABLE` retry with exponential back-off and cap; also plan for NAT gateway idle-timeout (350 seconds) resetting streams if no data flows.

---

### Q: Describe how you would lead a blameless post-mortem after a major EKS production incident, and what structural outputs you expect to drive lasting improvement.

**Model Answer:**

- **Psychological safety first**: Open the post-mortem by explicitly stating the blameless principle — the goal is to understand system and process failure, not to assign personal fault; this is especially important in organisations where engineers fear retribution for outages.
- **Timeline reconstruction**: Collaboratively build a precise timeline (to the minute) using CloudTrail, CloudWatch Logs Insights, and kubectl audit logs; surface the gap between when the issue started and when it was detected, as that gap is usually where the biggest reliability investment should go.
- **Five-whys on contributing factors**: Identify both the proximate cause (e.g., "CoreDNS OOMKilled") and systemic causes (e.g., "no memory limit set, no autoscaling for CoreDNS, no alert on DNS error rate"); surface organisational factors like missing runbooks, insufficient on-call training, or skipped staging tests.
- **Structured action items**: Every action item must have an owner, a due date, and a severity classification (P1 = must fix before next deploy, P2 = sprint, P3 = backlog); vague actions like "improve monitoring" are rejected — replace with "add CloudWatch alarm on `coredns_dns_request_duration_seconds` p99 > 500 ms, owner: SRE team, due: 2 weeks."
- **Reliability metrics linkage**: Map findings to SLO impact — how many error-budget minutes were consumed? This frames the business case for investing engineering time in preventive work rather than features.
- **Follow-up cadence**: Schedule a 30-day review to confirm action items are closed and that any new monitoring has actually fired in test; publish the post-mortem to a shared internal wiki to build organisational learning across teams, not just the incident team.
- **Behavioural signal as an architect**: Demonstrating that you treat post-mortems as a first-class engineering artefact — not a box-ticking exercise — is what differentiates a senior architect who builds resilient cultures from one who only designs resilient systems.


---

## 🗓️ Added 2026-09-20 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-20 17:55 -->

### Q: How do you design an EKS strategy for managing cluster upgrades at scale across a large fleet with minimal blast radius and zero unplanned downtime?

**Model Answer:**

- **Upgrade rings:** Segment clusters into rings (dev → staging → canary prod → full prod) with mandatory soak periods between each ring; automate promotion gates using health checks and SLO metrics.
- **Control-plane first:** EKS in-place control-plane upgrades are AWS-managed and non-disruptive; validate add-on compatibility (VPC CNI, CoreDNS, kube-proxy) against the target version before proceeding, using the EKS add-on version compatibility matrix.
- **Node group strategy:** Use surge rolling updates on managed node groups (set `maxUnavailable=0`, `maxSurge=1`) or blue/green node group replacement for Karpenter-managed nodes by updating `NodePool` AMI family and draining old nodes gradually.
- **Add-on sequencing:** Upgrade add-ons in dependency order — CNI before CoreDNS before kube-proxy — and pin versions explicitly; use EKS managed add-ons to get AWS-managed rollback on failure.
- **Validation gates:** Run Pluto or `kubectl convert` in CI to detect deprecated API usage before each upgrade; execute smoke tests and PodDisruptionBudget compliance checks post-node-roll.
- **Rollback posture:** Control-plane downgrade is not supported; rollback means maintaining a parallel old-version cluster or a tested restore-from-backup procedure, which reinforces the importance of pre-upgrade validation over post-upgrade recovery.
- **Behavioral angle:** Communicate upgrade timelines and deprecation windows to application teams at least one version ahead, establishing a shared responsibility model so teams own API compatibility within their workloads.

---

### Q: A pod in your EKS cluster is consuming unbounded memory and triggering OOMKill repeatedly, but the owning team insists their application is functioning correctly. How do you investigate and resolve this systematically?

**Model Answer:**

Start by distinguishing between a genuine memory leak, working-set growth under load, and a misconfigured limit that is too low relative to legitimate usage. Pull `kubectl top pod` and Container Insights metrics to plot RSS, working set, and page cache over time — page cache inflation is benign and excluded from OOM accounting in some kernel versions but not all. Review the `oom_kill_constraint` in CloudWatch Container Insights to confirm whether OOMKill is triggered by the pod limit or node-level memory pressure (system OOM killer). Use `kubectl describe node` to check `MemoryPressure` condition and node-level allocatable vs. requested ratios. Profile the application using heap dumps, async-profiler, or language-specific tooling — coordinate with the team to capture a heap snapshot just before the OOMKill threshold. If the limit is genuinely too low, right-size it using the VPA recommendation in "Off" mode to generate a non-enforcing suggestion. Enforce `LimitRange` minimums per namespace to prevent unbounded containers, and set `requests == limits` for memory on latency-sensitive workloads to guarantee QoS class `Guaranteed`, avoiding eviction before OOMKill. As a governance outcome, require memory limits on all containers via an OPA/Gatekeeper policy and expose per-workload memory efficiency dashboards to shift ownership back to teams.

---

### Q: How do you design an EKS strategy for federated identity and cross-account workload access without distributing long-lived credentials?

**Model Answer:**

- **IRSA as the foundation:** Use IAM Roles for Service Accounts (IRSA) so every pod assumes an IAM role via OIDC token projection; the token is scoped to the service account and automatically rotated by the kubelet, eliminating static credentials entirely.
- **Cross-account trust:** In the target account, create an IAM role with a trust policy that allows `sts:AssumeRoleWithWebIdentity` from the source cluster's OIDC provider ARN, scoped to the specific namespace and service account name using `StringEquals` conditions on `sub` and `aud` claims.
- **EKS Pod Identity (newer alternative):** Evaluate EKS Pod Identity (GA 2023) as a simpler alternative to IRSA — it removes the need to manage per-cluster OIDC providers and supports role chaining natively, but currently lacks some fine-grained OIDC claim conditions.
- **Secrets isolation:** Never store cross-account credentials in Kubernetes Secrets or environment variables; use IRSA to authenticate directly to Secrets Manager or Parameter Store in the target account.
- **Audit trail:** Enable CloudTrail in all target accounts and correlate `AssumeRoleWithWebIdentity` events with the `kubernetes.io/serviceaccount` claim in the JWT to attribute API calls to specific pods and namespaces.
- **Least privilege enforcement:** Use IAM Access Analyzer to continuously validate that cross-account role policies do not grant unintended external access; integrate checks into the IaC pipeline.
- **Governance:** Maintain a centralised role catalogue (e.g., in Terraform or AWS Service Catalog) so cross-account roles are peer-reviewed, versioned, and linked to owning teams.

---

### Q: Describe how you would design an EKS platform to support developer self-service namespace provisioning while maintaining hard security and cost guardrails.

**Model Answer:**

The core pattern is a "namespace-as-a-service" model: developers submit a pull request or fill a portal form to declare a namespace, and automation handles provisioning with enforced guardrails rather than manual cluster-admin intervention. Use a Namespace controller or a GitOps-driven Helm/Kustomize template that creates the namespace alongside a standard bundle: `ResourceQuota`, `LimitRange`, `NetworkPolicy` (default-deny ingress/egress), RBAC role bindings scoped to the team's IdP group, and an IRSA service account. Gate namespace creation through an OPA/Gatekeeper `ValidatingAdmissionPolicy` that enforces naming conventions, mandatory labels (`team`, `cost-centre`, `environment`), and quota size tiers rather than arbitrary values. For cost guardrails, map the `cost-centre` label to an AWS Cost Allocation Tag using a Kubernetes label-to-tag propagation strategy (e.g., via the AWS Billing tag propagation feature or a custom controller), and set up per-namespace Kubecost alerts that notify teams when projected monthly spend exceeds a threshold. Use Hierarchical Namespace Controller (HNC) if teams need sub-namespace delegation, propagating policies from the parent without manual duplication. Enforce a CI lint step on namespace PRs that validates quota tiers against a policy matrix so engineers cannot approve excessive allocations without an explicit exception workflow. Behaviorally, publish a self-service runbook and SLA (e.g., namespace provisioned within 5 minutes of merge), which removes platform team bottlenecks while keeping the security boundary clear.


---

## 🗓️ Added 2026-09-21 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-21 19:51 -->

### Q: How do you design an EKS strategy for managing and securing the AWS VPC CNI plugin at scale, including custom networking, prefix delegation, and security group per pod?

**Model Answer:**

The VPC CNI is the most operationally impactful add-on in EKS because it directly controls IP allocation and pod networking. Key design decisions:

- **Prefix delegation** (`ENABLE_PREFIX_DELEGATION=true`) dramatically increases pod density per node by assigning /28 CIDR prefixes to ENIs rather than individual IPs — critical for large clusters but requires subnet CIDR planning to avoid fragmentation.
- **Custom networking** (`AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true`) lets you assign pods to different subnets and AZs than the node's primary ENI, useful for IP conservation or isolating pod traffic to private subnets while nodes live in public ones.
- **Security Group for Pods (SGP)** enables ENI-trunking for branch ENIs, allowing pods to carry their own SGs; it's powerful for compliance but incompatible with prefix delegation, Fargate, and Windows nodes — understand these mutual exclusions before committing.
- Manage the CNI as an EKS managed add-on with version pinning; avoid allowing auto-upgrade during business hours, and test CNI upgrades in non-production first because a bad upgrade can cause a full networking outage.
- Apply IAM least-privilege to the `aws-node` DaemonSet's node IAM role — it needs `ec2:AssignPrivateIpAddresses` and related actions, not broad EC2 permissions.
- Monitor `ipamd` metrics (Prometheus endpoint on port 61678) for IP pool exhaustion (`awscni_total_ip_addresses`, `awscni_assigned_ip_addresses`) and alert before pods start failing to schedule due to IP starvation.

---

### Q: A production EKS deployment using Argo CD suddenly has hundreds of applications flipping to "OutOfSync" simultaneously with no recent git commits. How do you diagnose and resolve this?

**Model Answer:**

A mass OutOfSync event with no git activity points to a cluster-side change rather than a source-of-truth change. Systematic diagnosis:

1. **Check the timing**: Correlate the event with cluster activities — a Kubernetes minor-version upgrade, EKS managed add-on update, or admission webhook change can cause Argo CD to detect API version or field mutations.
2. **Inspect the diff**: Pull a representative app's diff in the Argo CD UI or `argocd app diff`. If fields like `managedFields`, `creationTimestamp`, or server-defaulted values appear, the issue is likely normalisation — Argo CD is seeing server-side-applied defaults that differ from the declared manifests.
3. **Common root causes**:
   - Kubernetes upgrade changed default field values or deprecated API versions, making stored manifests mismatched.
   - A mutation webhook started injecting sidecar fields not present in git.
   - Argo CD itself was upgraded and its diff logic changed.
   - Someone ran `kubectl apply` outside Argo CD, drifting live state.
4. **Short-term**: If the diff is benign (e.g., server defaults), configure Argo CD `ignoreDifferences` for known injected fields. Do not mass-sync without understanding the diff — a blind sync could overwrite legitimate in-cluster state.
5. **Long-term**: Enforce that all cluster mutations go through Argo CD (use a validating webhook or OPA policy to block direct `kubectl apply` in production). Pin Argo CD upgrades to maintenance windows with diff validation beforehand.
6. **API version drift**: If an EKS upgrade removed a beta API (e.g., `networking.k8s.io/v1beta1`), update manifests in git to the stable API version and re-sync deliberately.

---

### Q: How do you design an EKS strategy for cluster autoscaling decisions when workloads have highly heterogeneous resource profiles — mixing CPU-heavy, memory-heavy, and GPU jobs on the same cluster?

**Model Answer:**

Heterogeneous workload profiles require deliberate node pool segmentation and autoscaler configuration to avoid inefficiency and scheduling deadlocks:

- **Karpenter over Cluster Autoscaler**: Karpenter's `NodePool` and `EC2NodeClass` model allows fine-grained instance selection policies (e.g., `karpenter.k8s.aws/instance-family: [c7i, c6i]` for CPU-heavy, `r7i` for memory-heavy, `p4d/g5` for GPU). It evaluates the pending pod's exact resource request to right-size the instance rather than scaling up a fixed node group.
- **NodePool per workload archetype**: Define separate Karpenter NodePools with `taints` corresponding to workload type (`workload-type: gpu`, `workload-type: memory-optimized`). Require matching `tolerations` and `nodeSelector` on pods. This prevents CPU jobs from landing on expensive GPU nodes.
- **Bin-packing vs. spread**: For cost efficiency, prefer `consolidationPolicy: WhenUnderutilized` to right-size after scale-out. For GPU nodes (high hourly cost, slow to launch), set a tighter consolidation window.
- **Resource requests accuracy**: Autoscalers only work as well as the resource requests they see. Use VPA in recommendation mode to surface chronically under-requested workloads, and enforce request/limit ranges via LimitRange per namespace.
- **GPU-specific considerations**: Label GPU node pools and deploy the NVIDIA device plugin DaemonSet with a matching `nodeSelector`. Use `nvidia.com/gpu: 1` resource requests, not CPU/memory approximations. Consider time-slicing (`nvidia.com/gpu.sharing-strategy: time-slicing`) for inference workloads that don't need a full GPU.
- **Avoid over-diversification**: Too many NodePools increases Karpenter decision complexity and can cause consolidation loops. Group instance families with similar cost/performance characteristics into a single NodePool where possible.

---

### Q: Describe a situation where an EKS platform you owned suffered an unexpected outage caused by a dependency you did not control. What happened, how did you respond, and what architectural changes did you make afterward?

**Model Answer:**

*(Behavioral — answer should be structured, specific, and show ownership without blame-shifting.)*

**Situation**: At a previous role, our EKS platform used an external Vault cluster (not AWS Secrets Manager) for secret injection via the Agent Sidecar Injector. A Vault upgrade in an adjacent team's change window caused the Vault Agent Injector webhook to become unavailable for ~25 minutes. During that window, any pod restart or new deployment failed admission because the mutating webhook was configured with `failurePolicy: Fail`.

**Response**:
- Immediately identified the failing webhook via `kubectl describe pods` showing `admission webhook denied` errors.
- Temporarily patched the webhook to `failurePolicy: Ignore` to restore pod scheduling (with the trade-off that new pods would launch without secrets injected — acceptable for a subset of stateless services in degraded mode).
- Escalated to the Vault team and coordinated rollback of their upgrade.
- Communicated status to engineering leads on a 15-minute cadence.

**Architectural changes afterward**:
1. Changed all non-critical mutating webhooks to `failurePolicy: Ignore` with a circuit-breaker pattern — critical webhooks (security controls) remain `Fail` but have dedicated HA deployments with PodDisruptionBudgets.
2. Added synthetic canary tests that fire against the webhook endpoint every 60 seconds; alerts page on two consecutive failures.
3. Migrated the most critical secrets to AWS Secrets Manager + ASCP (Secrets Store CSI Driver) so the blast radius of a Vault outage is bounded.
4. Established a cross-team change coordination process requiring notification in a shared Slack channel before any shared-infrastructure dependency upgrade in business hours.


---

## 🗓️ Added 2026-09-22 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-22 18:29 -->

### Q: How do you design an EKS strategy for webhook-heavy clusters where validating and mutating admission webhooks become a reliability and latency bottleneck?

Admission webhooks are synchronous, in-band with the API server, and can cause cascading failures if they become slow or unavailable. Key design points:

- **Fail-open vs. fail-closed trade-offs**: Set `failurePolicy: Fail` only for security-critical webhooks (e.g., OPA/Gatekeeper); use `Ignore` for non-critical ones to prevent cluster-wide disruption.
- **Scope narrowing**: Apply tight `namespaceSelector` and `objectSelector` rules so webhooks only intercept relevant resources — reducing unnecessary latency for unrelated objects.
- **Timeout budgets**: Keep `timeoutSeconds` at 3–5 s maximum; the API server has a 30 s hard limit but long webhooks block goroutines and degrade throughput.
- **High availability**: Run webhook servers with PodDisruptionBudgets, anti-affinity across AZs, and HPA or Karpenter-backed autoscaling so upgrade or node failure doesn't make them unavailable.
- **Sidestepping during bootstrapping**: Use `reinvocationPolicy` carefully and exempt `kube-system` namespaces from policy webhooks to avoid chicken-and-egg problems during control-plane recovery.
- **Latency SLOs**: Instrument webhook servers with p99 latency metrics; alert if p99 exceeds 500 ms, which is a leading indicator of API server latency degradation visible in `apiserver_admission_webhook_admission_duration_seconds`.

---

### Q: A team migrates a stateful EKS workload from a single large StatefulSet to multiple smaller StatefulSets for operational flexibility, and immediately observes that persistent volume provisioning is intermittently failing with "volume node affinity conflict." How do you diagnose and resolve this?

This error means a PersistentVolume was provisioned in an AZ that no schedulable node for the pod exists in. Diagnosis and resolution:

1. **Root cause**: When multiple StatefulSets are created simultaneously, the EBS CSI driver provisions volumes eagerly in whichever AZ the first scheduling attempt lands in; if nodes in that AZ are full or unavailable, subsequent pod scheduling fails with affinity conflict.
2. **Check node/PV AZ alignment**: Cross-reference `kubectl get pv -o yaml` (`spec.nodeAffinity.required`) against available nodes per AZ with `kubectl get nodes --label-columns topology.kubernetes.io/zone`.
3. **Immediate fix for stuck volumes**: Delete the PVC and pod, allow dynamic re-provisioning, or manually patch the PV's node affinity — though the safest path is deletion and re-creation.
4. **Structural fix — WaitForFirstConsumer**: Ensure all StorageClasses use `volumeBindingMode: WaitForFirstConsumer`; this delays volume provisioning until a pod is actually scheduled, co-locating the EBS volume with the selected node's AZ.
5. **Topology spread constraints**: Add `topologySpreadConstraints` across StatefulSets to distribute pods — and therefore volume provisioning — evenly across AZs.
6. **Karpenter consideration**: If using Karpenter, ensure `NodePool` AZ weights align with available EBS capacity; misaligned provisioning budgets can recreate the same problem.

---

### Q: How do you design an EKS strategy for managing cluster-level network egress costs, particularly inter-AZ data transfer charges that are invisible until the AWS bill arrives?

Inter-AZ traffic is one of the most common hidden cost drivers in EKS. A mature strategy addresses this at multiple layers:

- **Topology-aware routing**: Enable `topologyAwareHints` (Kubernetes 1.24+) or `service.kubernetes.io/topology-mode: auto` so kube-proxy or the AWS Load Balancer Controller prefers endpoints in the same AZ, reducing cross-AZ service traffic.
- **Affinity and spread alignment**: Use `podAffinity` or `topologySpreadConstraints` to co-locate tightly coupled services (e.g., app + cache) in the same AZ rather than spreading them for availability at a cost premium.
- **VPC flow log cost attribution**: Enable VPC flow logs with per-AZ source/destination tagging and feed them into Athena or CloudWatch Contributor Insights to identify chatty cross-AZ service pairs before they escalate.
- **CNI prefix delegation and local-zone awareness**: With prefix delegation, ensure node pools are AZ-scoped (separate node groups per AZ) so IP locality aligns with scheduling locality.
- **NAT Gateway consolidation**: A common mistake is routing all inter-AZ traffic through a centralised NAT Gateway in one AZ — each cross-AZ hop incurs $0.01/GB. Architect one NAT Gateway per AZ for outbound internet traffic.
- **FinOps feedback loops**: Integrate Kubecost or CAST AI with AWS Cost and Usage Reports to show per-team, per-namespace data transfer costs, creating accountability that drives architectural change organically.

---

### Q: Describe how you would handle a situation where a platform team needs to deprecate and remove a widely used internal Kubernetes Custom Resource Definition (CRD) that dozens of tenant teams depend on.

CRD deprecation is as much an organisational challenge as a technical one, and mishandling it breaks production workloads cluster-wide. A structured approach:

- **Inventory and impact assessment**: Use `kubectl get <crd-name> -A` and audit GitOps repos to enumerate every namespace, team, and manifest consuming the CRD before any communication goes out.
- **Versioned migration path**: Introduce a replacement CRD or API version first; run both in parallel, using a conversion webhook if the schema is compatible, so teams can migrate at their own pace within a defined window (typically 60–90 days for mature orgs).
- **Deprecation notices in-band**: Annotate existing custom resources with a deprecation warning annotation and configure an admission webhook to return warnings (`admission.k8s.io/warning`) on any CREATE or UPDATE of the old kind — surfacing the deprecation directly in CI/CD pipelines.
- **Governance gate**: Set a hard removal date in the platform roadmap, communicate it via RFC/ADR, and require team leads to sign off on completion. Use a shared migration tracker (Jira/Linear board) with per-namespace migration status.
- **Automated migration tooling**: Provide a migration script or Helm chart that converts old CRs to the new format, lowering the migration cost for teams and reducing the risk of inconsistent manual conversions.
- **Staged removal**: First remove the CRD from new cluster versions, then progressively remove it from existing clusters during the next upgrade cycle — ensuring that a missed team's workload fails noisily at upgrade time rather than silently at runtime.
- **Behavioral reflection**: In a retrospective, evaluate why the CRD became so entrenched without a versioning strategy from day one, and introduce a CRD lifecycle policy to prevent recurrence.


---

## 🗓️ Added 2026-09-23 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-23 18:49 -->

### Q: How do you design an EKS strategy for handling service account token projection and audience validation to prevent cross-service token misuse?

**Model Answer:**
EKS uses IRSA (IAM Roles for Service Accounts) backed by OIDC, projecting bound service account tokens with specific audiences. To prevent misuse, enforce the following controls:

- **Restrict audience claims**: Configure `serviceAccountToken` volume projections with explicit `audience` fields matching only the target service; tokens projected for one service (e.g., Vault) should not be accepted by another (e.g., an AWS API).
- **Short expiration windows**: Set `expirationSeconds` to the minimum viable TTL (e.g., 3600 s) rather than the default 86400 s; tokens are auto-rotated by the kubelet before expiry.
- **Separate IAM roles per workload**: Never share an IAM role across multiple service accounts; apply least-privilege policies and enforce this via OPA/Kyverno rules that reject pods whose `serviceAccountName` maps to an overly permissive role.
- **OIDC issuer pinning**: Validate the OIDC issuer URL in IAM trust policies to the specific cluster's issuer, preventing tokens from another cluster from being accepted.
- **Audit token usage**: Enable CloudTrail for `sts:AssumeRoleWithWebIdentity` and alert on cross-account or unexpected `sub` claims; correlate with Kubernetes audit logs to detect token exfiltration patterns.
- **Block automountServiceAccountToken where unnecessary**: Use Kyverno to mutate or validate that non-AWS-calling pods explicitly set `automountServiceAccountToken: false`.

---

### Q: A Karpenter-provisioned node fails to join the EKS cluster within the registration timeout window, causing workload scheduling delays. How do you diagnose and remediate this systematically?

**Model Answer:**
Node registration failures manifest as nodes in `NotReady` or absent from `kubectl get nodes` despite EC2 instances running. Systematic diagnosis:

1. **Check EC2 instance state and user-data**: SSH (or SSM) into the instance; review `/var/log/cloud-init-output.log` and `/var/log/messages` for bootstrap errors — common causes are malformed user-data, missing `--apiserver-endpoint` or `--b64-cluster-ca` flags in `nodeadm`/`bootstrap.sh`.
2. **VPC networking prerequisites**: Confirm the node's subnet has a route to the EKS API server endpoint; for private clusters, verify VPC endpoint SGs allow 443 from node SG, and that the node's IAM role has `eks:DescribeCluster` permission.
3. **Karpenter NodeClaim/Machine events**: Run `kubectl describe nodeclaim <name>` and inspect Karpenter controller logs for launch template resolution errors, capacity errors, or missing AMI.
4. **IAM node role**: Ensure the node IAM role is present in `aws-auth` ConfigMap (or EKS access entries if using the newer API); a missing entry is one of the most frequent causes.
5. **Remediation**: Fix the root cause in the EC2NodeClass (AMI selector, user-data template, IAM instance profile); Karpenter will re-attempt provisioning. Set `spec.startupTaints` on the NodePool to hold workloads until node is fully ready.
6. **Preventive**: Set health-check probes with `terminationGracePeriodSeconds` and configure Karpenter's `spec.disruption.expireAfter` to evict stuck nodes; use CloudWatch alarms on `karpenter_nodes_not_ready` metric.

---

### Q: How do you design an EKS strategy for zero-trust pod-to-pod communication within a cluster, and what are the practical limitations of each enforcement layer?

**Model Answer:**
Zero-trust pod-to-pod communication requires layered enforcement because no single control is complete:

- **Layer 1 — Kubernetes NetworkPolicy**: Provides namespace/label-scoped L3/L4 rules via VPC CNI's network policy controller or Cilium. Limitation: no L7 awareness, no enforcement across cluster boundaries, and relies on correct label hygiene.
- **Layer 2 — Service mesh mTLS (AWS App Mesh / Istio / Cilium)**: Enforces mutual TLS between sidecars, providing identity-based (SPIFFE/SPIRE) L7 auth policies. Limitation: sidecar injection overhead, certificate rotation complexity, and Fargate compatibility constraints with Istio.
- **Layer 3 — OPA/Kyverno admission policies**: Prevent pods from using `hostNetwork`, `hostPID`, or overly broad network access patterns at admission time. Limitation: point-in-time enforcement at deploy, not runtime.
- **Layer 4 — Security groups for pods**: AWS-native SG assignment per pod (using `ENABLE_POD_ENI=true`); allows VPC-level firewall rules enforced in hardware. Limitation: maximum ENI/IP constraints per node, not supported on Fargate for all instance types.
- **Practical design**: Combine NetworkPolicy for baseline isolation, SGP for external resource access control, and mTLS for sensitive service-to-service calls. Use Cilium if deep L7 observability and eBPF-based enforcement are required. Accept that defence-in-depth rather than a single perfect solution is the correct posture.

---

### Q: Describe how you would design a disaster recovery (DR) strategy for an EKS-hosted platform with an RTO of 30 minutes and RPO of 5 minutes, and what are the hardest parts to achieve in practice?

**Model Answer:**
Meeting a 30-minute RTO / 5-minute RPO on EKS requires planning across control-plane, data, and networking layers:

- **Control plane**: EKS control plane is AWS-managed and multi-AZ by default; cluster restoration from scratch (IaC via Terraform/CDK) typically takes 12–18 minutes, so a pre-provisioned standby cluster in a second region is necessary to meet 30-minute RTO.
- **Workload state via GitOps**: All cluster configuration (Deployments, ConfigMaps, RBAC, CRDs) is stored in Git; Argo CD or Flux can reconcile a blank cluster to desired state in minutes. The hard part is ensuring `aws-auth`/access entries, add-ons, and cluster-scoped resources are codified — gaps here are the most common DR failure point.
- **Stateful data (5-minute RPO)**: Use cross-region RDS/Aurora Global Database with sub-second replication lag, or DynamoDB global tables. For PVs backed by EBS, use AWS Backup with 5-minute snapshot frequency — but note EBS snapshot restore to a new cluster can take 10–20 minutes for large volumes; prefer application-level replication over volume-level snapshots where possible.
- **Networking and DNS**: Route 53 health checks with 60-second TTLs on ALB endpoints; pre-warm the DR ALB with AWS Global Accelerator for near-instant failover. VPC peering, PrivateLink, and SG rules must be mirrored in IaC.
- **Secrets**: AWS Secrets Manager and Parameter Store are regional; ensure cross-region replication is enabled and IRSA trust policies reference the DR cluster's OIDC issuer.
- **Hardest parts in practice**: Stateful volume restore time, database promotion sequencing (avoiding split-brain), and ensuring the DR cluster's OIDC/IRSA trust chain is valid before workloads start — these three items account for the majority of RTO overruns in real DR drills.
- **Runbook and chaos testing**: Conduct quarterly DR drills with actual failover (not tabletop); measure each step and automate recovery runbooks using AWS Systems Manager Automation documents.


---

## 🗓️ Added 2026-09-24 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-24 18:49 -->

### Q: How do you design an EKS strategy for managing and securing Helm releases at scale across a multi-team cluster fleet, and what governance controls prevent configuration drift?

**Model Answer:**

At scale, ungoverned Helm usage causes value-override sprawl, chart version skew, and silent drift between rendered manifests and cluster state. The key controls I apply are:

- **GitOps as the single source of truth**: All Helm releases are declared via HelmRelease CRDs (Flux) or Argo CD Applications. No `helm upgrade` is permitted directly against production clusters; CI enforces this via RBAC and cluster audit log alerting.
- **Chart provenance and signing**: Charts are published to a private ECR OCI registry, signed with Cosign, and verified at admission time via a policy (OPA/Gatekeeper or Kyverno). Unsigned or unverified charts are rejected.
- **Values schema enforcement**: Every chart ships a `values.schema.json`; Helm rejects releases that violate the schema. Sensitive values (credentials, keys) are never stored in Git — they reference External Secrets Operator sources.
- **Release namespacing and RBAC**: Each team's Helm releases are scoped to their namespace. The Flux/Argo controller runs with a least-privilege ServiceAccount that cannot write to other namespaces.
- **Drift detection**: Argo CD's self-heal or Flux's reconciliation loop continuously compares desired state to live state and alerts (or auto-remediates) on drift. A weekly `helm diff` report is posted to team channels as a soft audit.
- **Upgrade gates**: Chart bumps go through a PR review that runs `helm template | conftest verify` against OPA policies before merge, catching deprecated API usage or missing resource limits early.

---

### Q: A node in your EKS cluster is marked "Ready" by the Kubernetes API but workloads on it are silently dropping requests. How do you systematically identify and remediate the root cause?

**Model Answer:**

A node appearing Ready to the control plane but failing at the data plane is a classic "split-brain health" problem. My diagnostic sequence:

1. **Isolate the node**: Cordon it immediately to prevent new scheduling while preserving running pods for investigation.
2. **Data-plane connectivity checks**: Run `kubectl exec` into a pod on the affected node and probe: DNS resolution (`dig`), kube-proxy iptables rules (`iptables-save | grep <svc-ClusterIP>`), and CNI interface state (`ip addr`, `ip route`). Compare against a healthy node.
3. **kubelet and containerd logs**: SSH (via SSM) to the node. Check `journalctl -u kubelet` for certificate rotation failures, cgroup driver mismatches, or resource pressure eviction loops that don't surface as Conditions.
4. **VPC CNI state**: Inspect `ipamd` logs (`kubectl logs -n kube-system aws-node-<id>`). IP pool exhaustion or ENI attachment failures cause silent packet drops without marking the node NotReady.
5. **Node-level resource pressure**: Check `/proc/meminfo`, `dmesg` for OOM events, and `conntrack -S` for connection-tracking table exhaustion — a common culprit on high-connection-count nodes.
6. **Network policy and security groups**: Verify that SG-for-Pods rules haven't drifted; a stale ENI security group association can block traffic while the node stays Ready.
7. **Remediation**: If root cause is CNI state corruption, recycle the `aws-node` pod on that node. If it's conntrack exhaustion, tune `nf_conntrack_max` via a DaemonSet or replace the node via Karpenter node disruption. Add a synthetic prober (Blackbox Exporter or a custom readiness probe at the load-balancer target-group level) to catch this class of failure in future.

---

### Q: How do you design an EKS strategy for managing cluster add-on lifecycle — such as CoreDNS, kube-proxy, and VPC CNI — to avoid version skew and reduce toil across a large cluster fleet?

**Model Answer:**

Add-on version skew is one of the most common sources of subtle production incidents during cluster upgrades. My strategy:

- **EKS Managed Add-ons as the baseline**: For CoreDNS, kube-proxy, VPC CNI, and EBS CSI, I use EKS Managed Add-ons so AWS handles compatibility guarantees per control-plane version. I set the update policy to `OVERWRITE` only after validating custom configuration fields are preserved via a ConfigMap backup step in CI.
- **Declarative add-on versions in IaC**: Terraform (or CDK) pins each add-on version explicitly — never `latest`. A Renovate bot opens PRs when new compatible versions are available, with a changelog diff for review.
- **Pre-upgrade compatibility matrix check**: Before any control-plane upgrade, an automated script queries the EKS `DescribeAddonVersions` API and compares current add-on versions against the supported matrix for the target Kubernetes version. Failures block the upgrade pipeline.
- **Custom configuration preservation**: Any custom `tolerations`, `resource` overrides, or CoreDNS `Corefile` patches are stored as Helm values or ConfigMap overlays applied post-add-on reconciliation. This prevents EKS from silently overwriting tuning.
- **Canary fleet first**: Add-on updates are applied to a canary cluster tier (non-prod or low-traffic prod namespace) and validated with synthetic DNS queries, PVC attach tests, and iptables rule counts before rolling to the full fleet.
- **Alerting on add-on drift**: A Lambda or EventBridge rule fires when an add-on's `STATUS` moves to `DEGRADED` or `UPDATE_FAILED`, paging the platform team within minutes.

---

### Q: Describe a situation where you identified a systemic EKS reliability risk that was not on anyone's radar. How did you surface it, build alignment, and drive remediation?

**Model Answer:**

At a previous organisation, I noticed during a routine capacity review that all production EKS clusters shared a single NAT Gateway per AZ for egress, but the NAT Gateway connection-tracking table limit (approximately 55,000 concurrent connections) had never been modelled against projected WebSocket workload growth. The risk was invisible because CloudWatch showed no errors — connection exhaustion causes silent packet drops, not API errors.

**Surfacing it**: I pulled `NatGatewayPacketDropCount` metrics retroactively and overlaid them with past incident timelines. Two "mysterious" production degradations 6 months prior correlated precisely with connection-count spikes — root cause had been attributed to "transient AWS issues."

**Building alignment**: I wrote a one-page risk brief with a cost-of-failure estimate (based on revenue impact of those two incidents) and presented it to the VP of Engineering. I avoided framing it as a blame exercise and instead positioned it as a shared architectural debt item. I brought a simple simulation showing how growth projections would hit the limit within 90 days.

**Remediation**: We implemented a two-track fix — immediate (adding a second NAT Gateway and spreading egress via weighted routing in the VPC route tables) and structural (migrating high-connection-count workloads to a VPC Lattice or PrivateLink path that bypasses NAT entirely). I also added a CloudWatch alarm on `NatGatewayPacketDropCount > 0` sustained for 5 minutes, which had never existed.

**Lesson**: Reliability risks in shared infrastructure components (NAT, DNS, ENI limits) are systematically under-monitored because they don't generate application errors until they completely fail. I now include a "shared-layer saturation review" as a standing quarterly agenda item for the platform team.


---

## 🗓️ Added 2026-09-25 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-25 19:07 -->

### Q: How do you design an EKS strategy for managing and rotating mTLS certificates for service-to-service communication without a full service mesh, and what are the operational failure modes?

**Model Answer:**

Without a full service mesh, the most practical approach is to use **cert-manager** with a private CA backed by **AWS Private CA (ACM PCA)**, issuing short-lived X.509 certificates to pods via projected volumes or init containers. Key design decisions:

- **Certificate lifetime**: Issue certs with 24–72 hour TTLs and rotate at 70% of lifetime to avoid expiry races; cert-manager's renewal loop handles this automatically when the issuer is healthy.
- **IRSA for cert-manager**: Grant cert-manager's service account the `acm-pca:IssueCertificate` permission scoped to a single CA ARN; avoid wildcard permissions.
- **Distribution**: Use `csi-driver-spiffe` or cert-manager's CSI driver to mount certificates directly into pod filesystems without Kubernetes Secrets, reducing secret sprawl in etcd.
- **Failure modes to anticipate**: cert-manager controller pod crash during a rotation window leaves expiring certs unrenewed; solve with PodDisruptionBudgets and leader-election health checks. ACM PCA API throttling during mass pod restarts (e.g., post-upgrade) causes bulk issuance failures — implement exponential backoff and pre-warm certificates before cluster events. Applications that cache TLS contexts in memory won't pick up rotated certs without a SIGHUP or restart signal; this must be documented as an application contract.
- **Observability**: Export `certmanager_certificate_expiration_timestamp_seconds` to Prometheus and alert at 48 hours before expiry to catch stuck renewals before they become outages.

---

### Q: A team running EKS reports that their pods are being evicted at a high rate during business hours despite nodes showing available memory in `kubectl describe node`. What is your diagnostic and remediation approach?

**Model Answer:**

This pattern typically indicates **eviction based on ephemeral storage pressure, not memory**, or a mismatch between allocatable resources and what the kubelet's eviction manager actually measures.

**Diagnostic steps:**
1. Check `kubectl describe node` for `Conditions` — look for `DiskPressure` or `MemoryPressure` alongside the eviction events in kubelet logs (`journalctl -u kubelet`).
2. Review kubelet eviction thresholds: the default `memory.available` soft/hard thresholds (100Mi/100Mi) can trigger eviction even when `kubectl describe node` reports headroom, because the kubelet measures working set memory, not the simple `Allocatable - Requested` figure shown in `describe`.
3. Inspect pod `ephemeral-storage` requests/limits; if absent, pods with large log output or writable layers can consume node ephemeral storage silently until the kubelet evicts them.
4. Run `kubectl get events --field-selector reason=Evicted -A` and cross-reference with node-level `df -h` and `du` on the image/log directories.

**Remediation:**
- Set explicit `requests.ephemeral-storage` and `limits.ephemeral-storage` on all pods to give the scheduler and kubelet accurate data.
- Tune kubelet eviction thresholds via a custom `kubelet-config` ConfigMap in EKS managed node groups to raise soft eviction thresholds and introduce a grace period before hard eviction.
- Configure log rotation (`/etc/docker/daemon.json` or containerd log options) to bound container log size on node disk.
- For memory: ensure VPA or right-sizing exercises have set accurate `requests.memory` so the kubelet's working-set calculation has realistic headroom.

---

### Q: How do you design an EKS strategy for multi-region active-active workloads where both regions must serve writes simultaneously, and what are the irreducible distributed-systems constraints you must communicate to stakeholders?

**Model Answer:**

Active-active write workloads across AWS regions are one of the hardest distributed systems problems; the architecture must be designed around CAP theorem constraints, not around business wishes.

**Architecture approach:**
- **Data layer**: Only a handful of databases support multi-region active-active writes without application-level conflict resolution — **DynamoDB Global Tables** (last-writer-wins), **Aurora Global Database** (single primary, read replicas only — this is *active-passive* for writes), and **CockroachDB** or **YugabyteDB** (consensus-based, higher latency). Clarify which is actually required.
- **EKS topology**: Deploy independent EKS clusters per region; use **AWS Global Accelerator** or **Route 53 latency-based routing** with health checks to direct clients to their nearest region. Clusters must be operationally independent — a control plane failure in us-east-1 must not affect eu-west-1.
- **State partitioning**: Where possible, shard write ownership by key range or tenant to a home region, turning the problem into active-passive per shard — this sidesteps conflict resolution entirely.
- **Conflict resolution**: If true concurrent writes to the same record from both regions are required, the application must implement CRDTs, vector clocks, or last-write-wins with business-acceptable semantics. This is an application design contract, not an infrastructure one.
- **Irreducible constraints to communicate**: Cross-region replication lag (typically 100–300 ms for DynamoDB Global Tables) means reads after writes in a different region may not be consistent; WAN latency adds to every consensus round-trip for strongly consistent stores; and **no infrastructure choice eliminates the need for a conflict resolution policy** — stakeholders must decide, not defer, this question.

---

### Q: Describe a situation where a cost optimisation initiative on EKS had unintended reliability consequences, and how you detected, resolved, and institutionalised learnings from it.

**Model Answer:**

At a previous organisation, we consolidated three lightly-loaded EKS clusters into one to reduce per-cluster fixed costs (NAT gateways, load balancers, management overhead). We moved approximately 40 microservices from separate clusters into a single multi-tenant cluster and implemented namespace-based isolation.

**Unintended consequence**: Three weeks post-migration, a poorly-written batch job in one namespace triggered API server request flooding — it ran a list-watch loop with no exponential backoff against the Kubernetes API. Because we were now on a shared control plane, API server throttling (429s) cascaded to unrelated namespaces, causing Deployments to fail rollouts and HPA to stop scaling decisions cluster-wide. We had reduced our blast radius isolation in exchange for cost savings.

**Detection**: We caught it via a spike in `apiserver_request_total{code="429"}` in our Prometheus stack and correlated it with the batch job's start time in audit logs.

**Resolution**: We immediately applied a `FlowSchema` and `PriorityLevelConfiguration` to rate-limit the offending service account to a low-priority queue, protecting system and leader-election traffic. We patched the batch job's client to use informers with shared caches. We also applied a ResourceQuota on API request rate (using webhook-based enforcement) for that namespace.

**Institutionalised learnings**:
1. Added a **pre-migration reliability review gate** that explicitly assesses blast-radius changes when consolidating clusters.
2. Established **per-namespace API server audit dashboards** so noisy tenants are visible by default.
3. Updated our cost-optimisation runbook to require a 30-day canary period on any cluster consolidation, with SLO monitoring for API error rates as an explicit success criterion.
4. Introduced the trade-off explicitly into our platform team's cost-vs-isolation decision framework — consolidation saves money but transfers reliability risk; that risk must be quantified, not assumed away.


---

## 🗓️ Added 2026-09-26 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-26 18:17 -->

### Q: How do you design an EKS strategy for managing and enforcing Pod Security Standards (PSS) across a multi-team cluster fleet, and what are the operational gaps left by the built-in admission controller?

**Model Answer:**

Pod Security Standards (Baseline, Restricted, Privileged) are enforced via the built-in `PodSecurity` admission controller using namespace labels, which is the successor to the deprecated PSP. The strategy involves:

- **Namespace labeling at provisioning time** via GitOps or a Namespace-as-a-Service controller so teams cannot self-assign permissive labels; enforce via OPA/Gatekeeper or Kyverno policies that reject namespace objects lacking an approved `pod-security.kubernetes.io/enforce` label.
- **Graduated enforcement**: new namespaces default to `Restricted`; exceptions require a documented, time-bounded waiver approved through a policy-as-code PR review process.
- **Operational gaps**: PSS only validates at admission — it does not detect drift on already-running pods, does not evaluate workload identity or network posture, and has no per-rule exemption granularity. Fill these gaps with Falco or AWS GuardDuty for EKS runtime detection and Kyverno for richer, auditable policy with `audit` mode reporting.
- **Fargate caveat**: Fargate enforces its own isolation model but still requires PSS labels; `hostPath`, `hostNetwork`, and `privileged` are blocked at the Fargate level regardless.
- Report `warn`-mode violations to a central Prometheus/CloudWatch sink so teams see failures before enforce mode is activated during upgrades.

---

### Q: A team reports that their EKS service's P99 latency spikes sharply every 30 minutes like clockwork, even under constant load. How do you systematically diagnose and resolve this?

**Model Answer:**

A 30-minute periodic spike is a strong signal of a **scheduled or timer-driven event** rather than traffic-driven load. The systematic approach:

1. **Correlate timing exactly**: align spike timestamps against CronJobs, HPA scale events, Karpenter node recycling, CoreDNS cache TTL flushes, JVM/GC stop-the-world cycles, or application-level cron tasks.
2. **Inspect GC and runtime metrics** first if the workload is JVM- or Go-based; 30-minute GC pauses or large heap compactions are common culprits masked as "latency" rather than garbage collection time.
3. **Check CPU throttling**: even if CPU *requests* are met, aggressive *limits* cause CFS quota throttling that manifests as latency, not CPU saturation — examine `container_cpu_cfs_throttled_seconds_total` in Prometheus.
4. **DNS resolution storms**: if connection pools refresh every 30 minutes and re-resolve DNS, a slow or overloaded CoreDNS under momentary burst can cause P99 spikes; check `coredns_dns_request_duration_seconds` histograms.
5. **Node-level interference**: Bottlerocket or AL2 nodes run `systemd` timer jobs (e.g., containerd image garbage collection) that can saturate disk I/O; correlate with `node_disk_io_time_seconds_total`.
6. **Resolution levers**: remove CPU limits (keep requests), tune GC settings, stagger CronJob schedules, increase CoreDNS replicas with `PodAntiAffinity`, and use `ndots:2` to reduce DNS search path lookups.

---

### Q: How do you design an EKS strategy for managing and surfacing Kubernetes events at scale for operational awareness without overwhelming your observability backend?

**Model Answer:**

Kubernetes events are stored in etcd with a default 1-hour TTL and are not persisted to CloudWatch or any external sink by default, creating blind spots for post-incident analysis:

- **Deploy an event exporter** (e.g., `kubernetes-event-exporter` or `eventrouter`) that streams events to CloudWatch Logs, S3, or an OpenSearch cluster. Filter at the exporter level — export `Warning` events always; sample `Normal` events at 1–5% unless they match specific reasons like `OOMKilling`, `BackOff`, `Evicted`, or `FailedScheduling`.
- **Cardinality control**: group events by `reason` and `involvedObject.kind` before shipping; avoid emitting raw per-pod event objects at full volume into time-series metrics systems, which causes cardinality explosion.
- **Alerting**: create CloudWatch Metric Filters or Prometheus rules on high-signal reasons — `FailedMount`, `NodeNotReady`, `Evicted` — and route to PagerDuty. Avoid alerting on every `Pulling` or `Scheduled` event.
- **Audit vs. events**: distinguish Kubernetes *events* (informational, cluster-scoped) from *audit logs* (security-relevant, API-server-generated); manage them through separate pipelines with different retention and access controls.
- **Cost control**: route events to S3 via CloudWatch Logs with a short 7-day CWL retention and long S3 Glacier retention for compliance; avoid indexing all events in OpenSearch without field-level filtering.
- For fleet-scale clusters, co-locate the event exporter as a DaemonSet sidecar pattern is wrong — use a single Deployment with leader election to avoid duplicate event shipping.

---

### Q: Describe a situation where a platform decision you made early in an EKS architecture created significant operational debt later. What would you do differently, and how do you now guard against this class of mistake?

**Model Answer:**

Early in a platform build I chose to use a **single large multi-tenant EKS cluster** with namespace-based isolation to minimise operational overhead and reduce AWS service quotas consumption. Within 18 months, this created compounding debt: blast radius from a misconfigured admission webhook took down admission for all 40 teams simultaneously; noisy-neighbour API server throttling became a weekly escalation; and the upgrade cycle required coordinating 40 teams' readiness simultaneously, stretching a 2-week upgrade to 4 months.

**What I'd do differently:**
- **Design for cluster boundaries as a product**: treat cluster-per-team or cluster-per-environment as the default for isolation, and multi-tenancy as the exception requiring explicit justification.
- **Prove the upgrade path early**: the single largest indicator of future pain is how long a test upgrade takes in week 1; if it's hard then, it will be harder at scale.
- **Introduce a "cluster cell" model**: groups of workloads with similar criticality, upgrade cadence, and team ownership share a cluster; this bounds blast radius while keeping cluster count manageable.

**How I guard against this now:**
- Require a written **Architectural Decision Record (ADR)** for any decision that is expensive to reverse (cluster topology, CNI choice, service mesh adoption); include an explicit "cost to undo" section.
- Run **1-year operational load simulations** during design: "what does this look like with 10x the current team count and a mandatory quarterly upgrade?"
- Build **reversibility metrics** into quarterly architecture reviews so debt is surfaced before it becomes critical-path work.


---

## 🗓️ Added 2026-09-27 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-27 18:53 -->

### Q: How do you design an EKS strategy for managing and enforcing fine-grained IAM permissions for workloads using IRSA at scale, and what failure modes should architects anticipate?

**Model Answer:**

At scale, IRSA (IAM Roles for Service Accounts) management requires a structured approach to prevent sprawl and privilege creep:

- **Role vending automation:** Use a GitOps-driven or IaC pipeline (Terraform + Atlantis, or a custom controller) to provision IRSA roles with least-privilege policies per team/namespace, with mandatory peer review for any `*` actions.
- **Trust policy hygiene:** Each IRSA trust policy must scope the `sub` condition to the exact namespace and service account name — omitting this allows any pod in the cluster to assume the role if it can spoof the service account.
- **Audit and drift detection:** Periodically diff live IAM policies against the IaC source of truth using AWS Config rules or `iam-policy-validator`; flag any out-of-band changes.
- **Token audience validation:** Ensure the OIDC audience in the projected token matches the role's trust policy; misconfigured audiences cause silent 403s that are hard to trace.
- **Common failure modes:** Stale OIDC thumbprints after EKS control-plane rotation, missing `sts:AssumeRoleWithWebIdentity` permission, pod identity agent not injecting the `AWS_ROLE_ARN` env var due to webhook bypass, and cross-account trust policies missing `sts:TagSession` for attribute-based access.
- **EKS Pod Identity (2024+):** For new clusters, evaluate EKS Pod Identity over IRSA — it removes the OIDC provider dependency and simplifies trust policy management, but lacks cross-account support without additional configuration.

---

### Q: A production EKS cluster's CoreDNS pods are healthy, but intermittent DNS resolution failures are causing cascading service timeouts. How do you systematically diagnose and resolve this?

**Model Answer:**

DNS failures in EKS are frequently misdiagnosed as application bugs. Systematic approach:

1. **Distinguish NXDomain vs. timeout:** Use `kubectl exec` + `dig` with `+stats` to separate NXDOMAIN (wrong name) from timeout (infrastructure problem) — they have very different root causes.
2. **conntrack table exhaustion:** On high-throughput nodes, the Linux conntrack table fills up causing UDP DNS packets to be silently dropped. Check `conntrack -S` for `insert_failed` or `drop` counters; tune `nf_conntrack_max` or enable NodeLocal DNSCache to reduce conntrack pressure.
3. **NodeLocal DNSCache:** Deploying `node-local-dns` as a DaemonSet moves most DNS traffic to a local cache, eliminating the hairpin NAT through the conntrack table for in-cluster lookups and dramatically reducing CoreDNS load.
4. **VPC CNI ndots issue:** Default `ndots:5` causes every short hostname to generate 5 DNS queries before resolving. Tune `ndots` to `2` or `3` in pod `dnsConfig`, or use FQDN in service URLs to cut query volume.
5. **CoreDNS autoscaling:** Verify CoreDNS HPA or proportional autoscaler is active; a 2-replica CoreDNS deployment for a 200-node cluster is chronically undersized and causes queueing latency under load.
6. **Upstream resolver throttling:** For external DNS, VPC resolver has a limit of 1,024 queries/second/interface. Large clusters may need Route 53 Resolver endpoints or caching to avoid hitting this.

---

### Q: How do you design an EKS strategy for secure, auditable, and operationally safe `kubectl` access for engineers across multiple teams and clusters, without distributing long-lived kubeconfig credentials?

**Model Answer:**

Long-lived kubeconfig files are a persistent security anti-pattern — lost laptops, leaked CI configs, and stale tokens are common breach vectors:

- **AWS IAM Identity Center (SSO) + `eks get-token`:** Engineers authenticate via SSO; temporary STS credentials are exchanged for short-lived Kubernetes API tokens via the `aws eks get-token` exec credential plugin. No static credentials are stored.
- **EKS Access Entries (API-native RBAC):** Use EKS Access Entries (GA 2024) to bind IAM principals to Kubernetes RBAC roles directly through the EKS API, replacing the error-prone `aws-auth` ConfigMap. Changes are auditable via CloudTrail.
- **Just-in-time access:** Integrate with a JIT broker (e.g., AWS IAM Identity Center permission sets with time-bound assignments, or a tool like Teleport) so elevated `kubectl` access is granted on-demand with approval workflow and auto-expires.
- **Bastion/proxy pattern for prod:** Production cluster API server endpoints should be private; engineers access via an SSM-connected bastion or a Kubernetes API proxy (e.g., Teleport Kubernetes Access) that records session activity for compliance.
- **Namespace-scoped RBAC by default:** Developers receive `edit` role scoped to their namespace only; cluster-admin equivalent requires a separate JIT escalation with audit trail.
- **Audit log review:** Enable EKS control-plane audit logs, ship to CloudWatch or S3, and alert on `cluster-admin` usage, `exec` into pods, and `secrets get` operations outside approved service accounts.

---

### Q: Describe a situation where a seemingly routine EKS cluster upgrade caused a production incident that wasn't caught in staging. What systemic controls did you put in place afterward?

**Model Answer:**

In one case, a minor-version upgrade (1.24 → 1.25) removed the `PodSecurityPolicy` API that had been deprecated for two versions. Staging clusters were using a newer add-on version that had already migrated to PSS, but production still had PSP-dependent admission webhooks from a third-party operator. The upgrade silently disabled PSPs, the operator fell back to permissive mode, and a misconfigured privileged pod reached production before anyone noticed.

**Root cause:** Staging and production had diverged in add-on versions; the staging upgrade path did not faithfully reproduce the production API surface.

**Systemic controls added:**

- **API deprecation scanning in CI:** Integrated `pluto` and `kubent` into the pre-upgrade pipeline; any manifest referencing a deprecated or removed API blocks promotion.
- **Version parity enforcement:** IaC enforces that staging cluster add-on versions must match production within one patch version; drift alerts fire in Slack daily.
- **Pre-upgrade dry-run gate:** A dedicated "canary cluster" running identical add-on versions and a traffic replay (read-only) validates the upgrade before production proceeds.
- **Blast radius sequencing:** Upgrades now follow a strict order — control plane, system node groups, then workload node groups — with automated health checks (rollout status, HPA metrics, synthetic probes) between each phase before proceeding.
- **PSP migration completed immediately:** Migrated all workloads to Pod Security Standards with `warn` mode first across all environments simultaneously, enforced via Kyverno policies, eliminating the class of divergence entirely.
- **Behavioral retrospective:** Embedded a "what would staging miss?" question into the upgrade runbook as a mandatory pre-flight review step to surface environmental assumptions.


---

## 🗓️ Added 2026-09-28 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-28 21:03 -->

### Q: How do you design an EKS strategy for managing and enforcing network segmentation between tenants in a shared cluster using a combination of Kubernetes NetworkPolicy and AWS-native controls?

**Model Answer:**

Pure Kubernetes NetworkPolicy enforced by the VPC CNI's network policy controller provides pod-level east-west isolation, but it has gaps: it cannot block node-to-pod bypass paths, it is namespace-scoped, and policy sprawl across teams is hard to audit. A layered approach is required:

- **Namespace-per-tenant with default-deny ingress/egress** NetworkPolicy as a baseline; admission webhooks (OPA/Gatekeeper or Kyverno) ensure no team can deploy without that default-deny policy in place.
- **Security Groups for Pods (SGfP)** assigns an AWS Security Group to a pod's ENI, enabling VPC-layer enforcement independent of kube-proxy or CNI policy—useful for cross-VPC or cross-account isolation.
- **Dedicated node groups per sensitive tenant** with node selectors and taints, so SGfP rules at the node level act as a second control plane even if a kube policy is misconfigured.
- **AWS Network Firewall or Gateway Load Balancer** for north-south and inter-VPC flows where tenant workloads egress to shared services or the internet.
- Audit NetworkPolicy coverage continuously with tools like `netassert` or Cilium's policy verdict logs; surface gaps in a central SIEM.
- The key trade-off: SGfP consumes additional ENIs per node, reducing max-pods, so plan node sizing and prefix delegation accordingly.

---

### Q: A production EKS cluster's Cluster Autoscaler (or Karpenter) is consistently under-provisioning during sudden, sharp traffic spikes, causing 30–60 seconds of pod-pending time before new nodes are ready. How do you diagnose and architect a solution?

**Model Answer:**

The root cause is usually the combination of node bootstrap latency (AMI pull + kubelet init + CNI warm-up) and autoscaler reaction lag. Diagnosis steps:

1. Check autoscaler/Karpenter logs for scale-out decision timestamps vs. node `Ready` time—isolate where latency lives (decision lag vs. bootstrap lag).
2. Review pending pod events for `FailedScheduling` reasons; confirm it is capacity, not taint/affinity mismatch.
3. Check VPC CNI IP warm pool (`WARM_IP_TARGET`, `MINIMUM_IP_TARGET`) — IP exhaustion at the ENI level can delay pod assignment even after the node is `Ready`.

**Architectural mitigations:**
- **Proactive overprovisioning**: deploy a low-priority "pause" pod Deployment consuming spare capacity; real workloads preempt it instantly, eliminating cold-start time.
- **Pre-warmed node pools**: Karpenter `NodePool` with `startupTaints` and a separate Deployment that holds warm nodes by keeping them tainted until needed.
- **Faster AMIs**: use pre-cached Bottlerocket or custom AL2023 AMIs with the container runtime and common images already pulled (EC2 Image Builder pipeline).
- **HPA lead time tuning**: scale HPA aggressively (lower `stabilizationWindowSeconds`, higher scaling policies) so pod replicas increase ahead of saturation, giving the autoscaler earlier signal.
- Accept a small cost premium from over-provisioning in exchange for sub-10-second scheduling; quantify this against the revenue impact of latency spikes.

---

### Q: Describe a situation where a change to an EKS cluster's IAM or RBAC configuration caused an unintended privilege escalation. How did you detect it, contain it, and what systemic changes did you make afterward?

**Model Answer:**

In a prior role, a platform engineer added a new ClusterRoleBinding granting a CI service account `cluster-admin` to unblock a deployment pipeline quickly — the intent was temporary, but it was never reverted. We detected it three weeks later when a routine `kubectl auth can-i --list` audit script flagged the binding as out-of-policy.

**Containment:**
- Immediately deleted the ClusterRoleBinding and rotated the service account token.
- Reviewed CloudTrail for all API calls made by that service account's IRSA role over the preceding three weeks; no evidence of abuse, but the review itself took significant time.
- Patched the CI pipeline to use a least-privilege Role scoped to the target namespace.

**Systemic changes afterward:**
- Deployed **rbac-police** and **kube-bench** as scheduled jobs, with findings pushed to Security Hub; any `cluster-admin` binding outside the `kube-system` namespace pages on-call automatically.
- Enforced a **Kyverno policy** that blocks ClusterRoleBindings referencing `cluster-admin` unless the requester is in a specific IAM group, with a break-glass exception workflow.
- Introduced a mandatory peer-review step in the GitOps pipeline for any RBAC manifest change, with a separate approver group from the author's team.
- Added quarterly RBAC access reviews as a compliance control, producing a report for the security team.

The behavioral lesson: "temporary" privileges are a systemic pattern risk, not a one-off; the fix must be process and automation, not just reverting the change.

---

### Q: How do you design an EKS strategy for observability data cardinality explosions caused by high-label-count metrics from large-scale workloads, and what are the architectural trade-offs between Prometheus, AMP, and ADOT?

**Model Answer:**

High-cardinality metrics (pod name, request ID, or user ID as labels) cause Prometheus TSDB to grow exponentially, scrape latency to increase, and query performance to degrade — eventually threatening cluster stability if Prometheus itself runs on the cluster.

**Design approach:**

- **Label hygiene at the source**: enforce via Kyverno or OPA that teams may not emit metrics with unbounded label dimensions (e.g., user IDs); provide a recording rule layer to aggregate before storage.
- **Recording rules and metric federation**: pre-aggregate high-frequency series into lower-cardinality rollups at the Prometheus level; only the rollups are remote-written to AMP, reducing ingestion volume by 10–100×.
- **ADOT Collector as the scrape layer**: run ADOT as a DaemonSet or Deployment, offloading scraping from a central Prometheus; ADOT's `filter` and `metricstransform` processors drop or relabel high-cardinality labels before they enter the pipeline.
- **Amazon Managed Prometheus (AMP)**: removes the operational burden of Prometheus storage scaling but does not eliminate cardinality costs — AMP pricing is per sample ingested and per sample queried, so unbounded cardinality is a cost risk, not just a performance risk. Set ingestion alerts on sample rate.
- **Trade-offs**: AMP + ADOT reduces ops overhead but increases AWS spend at scale and introduces remote-write latency (typically 5–30 s); a self-managed Prometheus with Thanos gives more control and lower per-sample cost at the expense of significant operational complexity (compaction, store gateway sizing, object storage lifecycle).
- For very high cardinality use cases (tracing-style metrics), redirect to AWS X-Ray or OpenTelemetry traces instead of metrics — metrics are the wrong tool for per-request dimensionality.


---

## 🗓️ Added 2026-09-29 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-29 19:46 -->

### Q: How do you design an EKS strategy for managing and enforcing resource-based network policies at the AWS level (security groups per pod) alongside Kubernetes-native network policies, and what are the operational pitfalls of running both simultaneously?

**Model Answer:**

Security Groups for Pods (SGfP) and Kubernetes network policies address different layers and should be treated as complementary, not interchangeable. SGfP operates at the ENI level via the VPC CNI's `ENABLE_POD_ENI` feature, enforcing AWS-level firewall rules useful for controlling access to RDS, ElastiCache, or cross-VPC resources without opening entire node CIDRs. Kubernetes network policies (enforced by a CNI plugin like the VPC CNI policy controller, Calico, or Cilium) operate at the pod-IP level within the cluster.

Key pitfalls when running both:
- **Trunk/branch ENI limits** — SGfP requires branch ENIs; each node has a hard limit on trunk ENIs (one per node) and branch ENIs per trunk, constraining pod density on instances that otherwise support more pods via secondary IPs.
- **Incompatibility with custom networking** — SGfP is incompatible with the VPC CNI's `AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG` option without careful ordering; enabling both without understanding interactions causes pods to fail to get IPs.
- **Policy drift** — teams may apply security group rules assuming they cover intra-cluster traffic, which they don't; intra-cluster east-west must still be covered by network policies.
- **Audit complexity** — effective connectivity requires reasoning across two policy planes; tooling like Reachability Analyzer helps but is not real-time.

Governance approach: restrict `SecurityGroupPolicy` CRD creation to platform team via RBAC and OPA/Kyverno, publish a decision matrix to workload teams clarifying when to use each mechanism, and run automated policy-consistency checks in CI.

---

### Q: A critical EKS workload is experiencing periodic "context deadline exceeded" errors on API server calls from within the cluster, but external kubectl commands succeed. How do you systematically diagnose and resolve this?

**Model Answer:**

"Context deadline exceeded" from in-cluster clients hitting the API server points to a different network path than external kubectl, so the first step is isolating the specific path. In-cluster traffic typically routes through the `kubernetes` ClusterIP service (port 443 → API server ENI), whereas external kubectl goes through the EKS-managed API server endpoint (public or private NLB).

**Systematic diagnosis steps:**
1. **Check kube-proxy / iptables rules** — verify the `kubernetes` service ClusterIP resolves correctly and iptables DNAT rules on the failing node are intact; a stale or corrupted kube-proxy state on specific nodes can black-hole API traffic from pods on those nodes.
2. **Node-level connectivity test** — exec into a debug pod on the affected node and `curl -k https://kubernetes.default.svc` with timing; compare against a healthy node.
3. **VPC CNI / security group rules** — confirm the node's primary ENI security group allows outbound 443 to the EKS control plane ENIs (these are in AWS-managed subnets and often missed in custom SGs).
4. **API server throttling** — check `apiserver_request_total` with `code=429` in CloudWatch metrics; in-cluster clients (controllers, operators) often generate high QPS that external kubectl does not.
5. **AWS PrivateLink / endpoint routing** — if using private endpoint, confirm VPC DNS resolution returns the private IP, not public; split-horizon DNS misconfiguration can route in-cluster traffic inefficiently.
6. **Client-side timeout settings** — some operators default to very short client timeouts; tuning `--kube-api-qps`, `--kube-api-burst`, and exponential backoff settings in the controller resolves transient overload.

Resolution usually combines fixing the network path (SG rules, kube-proxy) and implementing API priority-and-fairness (APF) flow schemas to protect critical in-cluster traffic from noisy neighbours.

---

### Q: How do you design an EKS strategy for managing multi-architecture (x86_64 and ARM64/Graviton) node pools within the same cluster, and what are the failure modes teams encounter when they first migrate workloads?

**Model Answer:**

Multi-arch support in EKS is operationally viable but requires consistent governance across the image build pipeline, scheduling layer, and add-on management.

**Architecture:**
- Maintain distinct managed node groups or Karpenter `NodePools` for `amd64` and `arm64`, with node labels (`kubernetes.io/arch`) and taints to prevent accidental cross-scheduling during migration.
- Require all platform-owned container images to be built and pushed as multi-arch manifests (Docker manifest lists) using `docker buildx` or Buildkite/GitHub Actions multi-platform builds; single-arch images must be explicitly flagged in CI.
- EKS-managed add-ons (CoreDNS, kube-proxy, VPC CNI) publish multi-arch images; validate this for any third-party operators before enabling Graviton nodes.

**Common failure modes teams encounter:**
- **Single-arch base images** — a workload references a public base image (e.g., a custom sidecar) that only has an `amd64` manifest; pod fails with `exec format error` on Graviton nodes, often misread as an app crash.
- **Native compiled binaries in init containers** — build pipelines that compile binaries at image build time work correctly locally (x86 dev machines) but produce wrong-arch binaries baked into ARM images.
- **Performance assumptions invalidated** — some cryptography-heavy or SIMD-optimised workloads perform differently on Graviton; right-sizing requires re-benchmarking, not just copying resource requests.
- **Karpenter consolidation moving pods across arch** — without proper `nodeAffinity` or `nodeSelector`, Karpenter's consolidation logic can reschedule a pod from x86 to Graviton if the image happens to be multi-arch but the binary isn't tested on ARM.

**Governance:** enforce a Kyverno policy requiring `kubernetes.io/arch` nodeSelector or affinity on all pods during the migration window; lift the policy once all images are validated multi-arch.

---

### Q: Describe a situation where you had to re-architect EKS networking mid-flight because the initial design could not support the scale the platform reached. What were the signals, the constraints, and the migration path?

**Model Answer:**

In a previous role, we initially deployed EKS using the default VPC CNI in secondary-IP mode across three /24 subnets per AZ, which comfortably supported ~400 pods at launch. As the platform grew to 1,200+ pods and onboarded stateful workloads, we hit two simultaneous limits: subnet IP exhaustion causing pod scheduling failures, and the 110-pod-per-node ceiling on our chosen instance type (m5.4xlarge) limiting density.

**Signals:** `FailedScheduling` events citing `Insufficient memory` were actually masking IP exhaustion — the CNI was failing to allocate IPs silently and Pending pods looked resource-constrained. CloudWatch metric `awscni_total_ip_addresses` versus `awscni_assigned_ip_addresses` revealed the real gap.

**Constraints:** We could not re-CIDR the VPC (shared with legacy services), could not migrate to a new VPC without a multi-month dependency negotiation, and had to maintain zero downtime for live production traffic throughout.

**Migration path:**
1. Enabled **VPC CNI custom networking** (`AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG`) to assign pod IPs from dedicated, larger subnets (/21s) added to the VPC, while node primary IPs remained in the original /24s — decoupling pod IP space from node IP space.
2. Rolled new node groups with `ENI_CONFIG_LABEL_DEF` set to AZ labels, validated ENIConfig CRDs per AZ, and drained old nodes in waves using PDBs.
3. Switched instance type to `m5.8xlarge` (higher ENI/IP limits) to restore density.
4. Implemented IP prefix delegation (`ENABLE_PREFIX_DELEGATION=true`) on net-new node groups to further increase pod


---

## 🗓️ Added 2026-09-30 (auto-generated · 4 new Q&A)

<!-- agent:2026-09-30 19:48 -->

### Q: How do you design an EKS strategy for managing persistent volume lifecycle — including provisioning, resizing, snapshotting, and cross-AZ recovery — for stateful workloads at scale?

**Key points an interviewer wants to hear:**

- Use the **EBS CSI Driver** (managed add-on) with `StorageClass` parameters tuned per workload tier (gp3 with explicit IOPS/throughput for latency-sensitive workloads; sc1 for cold storage).
- **Cross-AZ risk**: EBS volumes are AZ-scoped, so StatefulSets must have pod anti-affinity and topology-aware scheduling (`volumeBindingMode: WaitForFirstConsumer`) to co-locate the pod and volume in the same AZ, preventing perpetual `Pending` states after node failure.
- **Resizing**: Enable `allowVolumeExpansion: true` on StorageClasses and automate PVC resize via policy; the CSI driver handles online expansion for ext4/xfs without pod restart, but validate filesystem resize actually propagated inside the container.
- **Snapshotting and DR**: Deploy the **EBS CSI Snapshot Controller** and `VolumeSnapshotClass`; use scheduled `VolumeSnapshot` objects (via Argo Workflows or a CronJob) and replicate snapshots cross-region with Lambda + EventBridge for RPO alignment.
- **EFS as a complement**: For workloads requiring cross-AZ or cross-pod shared access, use the EFS CSI Driver; understand the throughput mode trade-offs (Elastic vs. Provisioned) and the NFS latency ceiling (~1–3 ms) for latency-sensitive workloads.
- **Lifecycle hygiene**: Implement a `PersistentVolume` reclaim policy of `Retain` for production StatefulSets and use a reconciliation job to detect and clean up orphaned PVs after StatefulSet deletion to avoid cost accumulation.
- **Observability**: Scrape `kubelet` volume metrics (`kubelet_volume_stats_*`) and alert on >80% utilisation before hitting capacity, since EBS auto-resize is not automatic at the OS layer without an agent.

---

### Q: A production EKS cluster running a service mesh (Istio or AWS App Mesh) is exhibiting a sudden increase in 503 errors between two services that were communicating correctly the day before. No application code was changed. Walk me through your investigation.

**Key points an interviewer wants to hear:**

1. **Rule out the application layer first**: Confirm 503s are mesh-generated (check `response_flags` in Envoy access logs — `UF`, `UO`, `URX` flags indicate upstream failures, connection limits, or retries exceeded, not application errors).
2. **Check Envoy sidecar config drift**: Run `istioctl proxy-status` to identify any proxies in `STALE` sync state; a control-plane version mismatch or xDS push backlog can cause stale upstream endpoints, routing rules, or mTLS policy.
3. **Inspect DestinationRule and mTLS policy**: A recent `PeerAuthentication` change to `STRICT` mode without a matching `DestinationRule` setting `tls.mode: ISTIO_MUTUAL` on the client side causes immediate 503s; verify with `istioctl analyze`.
4. **Endpoint health and circuit breaking**: Check if a `DestinationRule` circuit breaker (`outlierDetection`) ejected all or most upstream endpoints after a transient failure — ejected hosts won't recover until the ejection interval expires.
5. **Certificate expiry**: Istio rotates Envoy certs via istiod; if istiod was unavailable or the CA root rotated without proper propagation, mTLS handshakes fail with 503. Check `istio-proxy` logs for `CERTIFICATE_VERIFY_FAILED`.
6. **Node-level network change**: Correlate the timestamp of first 503s with any Security Group rule changes, VPC CNI upgrades, or Calico/eBPF policy changes that might block Envoy's inbound port (15006) or the control-plane port (15012 to istiod).
7. **Resolution pattern**: Use `istioctl proxy-config cluster <pod>` and `istioctl proxy-config endpoint <pod>` to validate the downstream pod sees the correct, healthy upstream endpoints before any code change rollback.

---

### Q: How do you design an EKS strategy for managing and enforcing cost allocation and chargeback for shared multi-tenant clusters, and what are the gaps you cannot fully close?

**Key points an interviewer wants to hear:**

- **Namespace-as-tenant model with labels**: Tag every namespace with `team`, `cost-center`, and `environment` labels propagated to all pod specs via a mutating webhook; these labels become the join key between Kubernetes resource consumption and AWS billing.
- **AWS Cost Allocation Tags + EKS cost allocation feature**: Enable the EKS cost allocation tags feature (GA 2024) which splits EC2 node cost by pod-level resource *requests* across namespaces; combine with AWS Cost Explorer filtered views per tag.
- **In-cluster tooling**: Deploy **OpenCost** or **Kubecost** to provide per-namespace, per-workload cost visibility based on request/limit ratios and actual AWS pricing; expose this via a self-service dashboard per team.
- **Idle cost attribution**: Define a policy for how unallocated node capacity (overhead, DaemonSets, system pods) is spread — typically split proportionally by request-weighted utilisation across tenants; communicate this clearly in a chargeback SLA document.
- **Gaps you cannot fully close**:
  - Cost attribution is based on *requests*, not *actual consumption* — a pod requesting 8 CPU but using 0.5 CPU is charged 8 CPU worth; this creates incentives to under-request (leading to reliability risk) or over-request (leading to waste).
  - Shared cluster overhead (control plane hourly fee, LB costs, data transfer) must be approximated and split; it cannot be precisely attributed.
  - Short-lived pods (jobs, Karpenter-provisioned nodes) create attribution gaps if the billing granularity (per hour on EC2 Spot) exceeds the pod lifetime.
- **Governance**: Enforce `ResourceQuota` per namespace as a hard spending guardrail alongside the chargeback model so teams self-regulate consumption.

---

### Q: Describe a situation where you had to design or rescue an EKS cluster that was approaching or hitting Kubernetes API rate limits (client-side 429s), and how you systematically identified and remediated the top throttling sources.

**Key points an interviewer wants to hear:**

- **Detection**: The signal was a rise in `apiserver_flowcontrol_rejected_requests_total` and client-side `429 Too Many Requests` errors surfacing in controller logs; correlated with `apiserver_request_duration_seconds` latency increase and elevated `etcd` round-trip times.
- **Identifying top offenders**: Used `kubectl get --raw /metrics | grep apiserver_request_total` filtered by `verb`, `resource`, and `user_agent` to rank the noisiest clients; found a custom controller performing a full `LIST` of all pods cluster-wide every 10 seconds without a Watch, generating O(n) API load at scale.
- **API Priority and Fairness (APF)**: Reviewed `FlowSchema` and `PriorityLevelConfiguration` objects; the misbehaving controller was classified under `global-default` which shared capacity with user kubectl traffic; created a dedicated lower-priority `FlowSchema` to isolate it from critical system controllers.
- **Controller fix**: Replaced the full `LIST`+poll pattern with a `SharedInformer` with label-selector filtering and `resourceVersion`-based Watch restart, reducing API calls by ~98% for that controller.
- **Helm/Argo CD thundering herd**: A secondary source was Argo CD reconciliation loops hitting the API simultaneously after a bulk sync event; tuned `--requeue-failed-after` and enabled server-side apply to reduce diff computation overhead.
- **Structural remediations**: Enforced a review gate requiring all new controllers to use informer-based patterns; added APF monitoring alerts on `rejected_requests_total > 0` per flow schema as a permanent early warning system.
- **Outcome**: API server request rate dropped by 60% within 24 hours of remedi


---

## 🗓️ Added 2026-10-01 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-01 20:05 -->

### Q: How do you design an EKS strategy for managing and enforcing OPA/Gatekeeper or Kyverno policy-as-code at scale across a multi-team cluster fleet, and how do you handle policy drift and exemption management?

**Key points an interviewer wants to hear:**

- **Policy engine selection trade-offs:** Gatekeeper uses Rego (powerful but steep learning curve); Kyverno uses Kubernetes-native YAML policies (lower barrier, better GitOps integration). For large fleets, Kyverno's generate/mutate rules and ClusterPolicy propagation align better with GitOps tooling like Argo CD or Flux.
- **Fleet-wide distribution:** Store policies in a central Git repository and sync to all clusters via a GitOps controller. Use `ClusterPolicy` for fleet-wide baselines and `Policy` (namespaced) for per-team overrides. Tag clusters with labels and use Argo CD `ApplicationSets` with cluster selectors to target policy tiers (dev, staging, prod).
- **Exemption management:** Model exemptions as `PolicyException` (Kyverno 1.9+) or Gatekeeper `exemptions` fields, stored in Git with a PR approval gate. Require a business justification comment and expiry date in the PR description to prevent permanent exceptions accumulating silently.
- **Policy drift detection:** Run `kyverno policy-report` or Gatekeeper audit mode continuously and export `PolicyReport`/`ClusterPolicyReport` CRDs to a central observability store (e.g., Prometheus + Grafana or OpenSearch). Alert on any violation count delta above zero for `enforce`-mode policies.
- **Shift-left enforcement:** Integrate `kyverno` or `conftest` into CI pipelines so teams receive policy feedback before a PR is merged, reducing admission webhook rejections in production.
- **Rollout safety:** Introduce new policies in `Audit` mode first, measure violation counts across the fleet for a defined soak period, then promote to `Enforce` mode via a GitOps PR. This prevents surprise pod scheduling failures.
- **Operational risk:** Admission webhooks are in the critical path of all API server object creation; configure `failurePolicy: Ignore` during initial rollout for non-security-critical policies, and use `namespaceSelector` to exclude `kube-system` from disruptive policies.

---

### Q: A production EKS workload suddenly shows a large number of pods stuck in "Terminating" for hours. The owning team has already tried `kubectl delete pod --force`. Walk through your systematic diagnosis and resolution approach.

**Key points an interviewer wants to hear:**

- **Immediate check — finalizers:** The most common cause is a custom finalizer blocking garbage collection. Run `kubectl get pod <name> -o json | jq '.metadata.finalizers'`. If a finalizer is present and its controller is absent or crashing, the pod will never complete termination. Patch the finalizer array to `[]` with `kubectl patch pod <name> -p '{"metadata":{"finalizers":[]}}' --type=merge` after confirming the controller is truly dead.
- **Volume detach races:** Check if an EBS volume attached to the pod is stuck in a `detaching` state in the AWS console. This blocks `kubelet` from completing unmount and terminates the pod's graceful shutdown. Force-detach the volume from the EC2 console if the node is known-healthy, or cordon and drain the node first.
- **Node-level issues:** If the node itself is in `NotReady` or has a stale kubelet, the API server cannot receive the pod deletion acknowledgement. Check `kubectl describe node` for conditions and inspect kubelet logs via SSM or node-problem-detector events.
- **`--force --grace-period=0` behavior:** This removes the API object immediately but does **not** guarantee the container process is killed on the node. The node-level container may still be running, causing resource leaks. Confirm with `kubectl get pod -A --field-selector spec.nodeName=<node>` after force deletion.
- **Long preStop hooks:** Review the pod spec for a `preStop` hook that blocks beyond `terminationGracePeriodSeconds`. If the hook is a script that hangs, the kubelet waits the full grace period before SIGKILL.
- **PodDisruptionBudget (PDB) interference:** A `maxUnavailable: 0` PDB can prevent eviction-triggered terminations from completing during a drain. Temporarily patch the PDB or coordinate with the app team for a maintenance window.
- **Prevention:** Set explicit `terminationGracePeriodSeconds`, ensure controllers owning finalizers have liveness/readiness probes and PodDisruptionBudgets, and add alerting on pod `Terminating` duration exceeding 10 minutes.

---

### Q: How do you design an EKS strategy for managing cluster-level audit log ingestion, retention, and alerting without incurring runaway costs as cluster scale and API call volume grow?

**Key points an interviewer wants to hear:**

- **Source and verbosity tuning:** EKS control-plane audit logs are emitted to CloudWatch Logs. Enable only the log types you need (`audit`, `authenticator`, `controllerManager`) and set audit policy verbosity carefully — avoid `RequestResponse` level for high-volume read endpoints like `watch` on pods or secrets, as response bodies balloon log size 10–50×.
- **Custom audit policy via EKS audit policy (1.27+):** As of Kubernetes 1.27, EKS supports a managed audit policy override. Define rules that set `None` level for noisy, low-value verbs (e.g., `get`/`list`/`watch` on `events`, `endpointslices`) and reserve `RequestResponse` for mutations on sensitive resources (`secrets`, `configmaps`, RBAC objects).
- **Log routing and cost control:** Stream CloudWatch Logs to Kinesis Data Firehose → S3 with Parquet conversion and Snappy compression. Query via Athena for forensics. Reserve CloudWatch Insights queries for near-real-time alerting on a filtered subset (e.g., only `403`/`401` responses, mutations to `ClusterRoleBinding`).
- **Alerting patterns:** Use CloudWatch Metric Filters to create metrics for: (1) privilege escalation attempts (mutations to `clusterrolebindings`/`clusterroles`), (2) secrets access by unexpected principals, (3) exec into pods (`pods/exec` verb). Route metrics to SNS → PagerDuty for P1 patterns.
- **Retention tiering:** Hot retention in CloudWatch Logs: 7–14 days. Cold retention in S3 Intelligent-Tiering: 1 year for compliance. Delete from CloudWatch after the hot window to avoid double-paying for storage.
- **Multi-cluster aggregation:** For a fleet, centralise logs into a single S3 bucket per AWS Organisation using a log archive account. Prefix by `cluster-name/date/` for Athena partitioning efficiency.
- **Cardinality trap:** Avoid exporting raw audit logs to a time-series metrics backend like Prometheus — the label cardinality (user, verb, resource, namespace) explodes. Use a purpose-built SIEM or Athena + S3 for analytics instead.

---

### Q: Describe a situation where you had to design or significantly evolve the EKS platform team's operating model — including on-call, SLO ownership, and the boundary between platform and application teams. What were the hardest organisational trade-offs?

**Key points an interviewer wants to hear:**

- **Context setting:** Briefly describe the scale (e.g., 12 product teams, 3 clusters, platform team of 5) and the trigger — typically a rising incident rate where neither platform nor app teams felt accountable for cross-cutting failures like DNS flapping or autoscaler lag.
- **SLO boundary design:** Established a two-layer SLO model: the platform team owns **infrastructure SLOs** (control plane availability, node join latency, CNI pod scheduling success rate, CoreDNS query error rate); application teams own **workload SLOs** (request success rate, P99 latency). This created clear escalation paths — if a workload SLO was breached and the platform SLOs were green, it was an app-team incident.
- **On-call structure:** Platform team took primary on-call for infrastructure-layer alerts using a PagerDuty escalation


---

## 🗓️ Added 2026-10-02 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-02 19:44 -->

### Q: How do you design an EKS strategy for managing IPv4 address exhaustion in large-scale clusters, and what are the trade-offs between available mitigation approaches?

**Model Answer:**

IPv4 exhaustion is one of the most common scaling blockers in EKS because each pod consumes a VPC IP by default with the VPC CNI. The primary mitigations are:

- **Prefix delegation** (`ENABLE_PREFIX_DELEGATION=true` on VPC CNI): assigns /28 prefixes to ENIs, dramatically increasing pod density per node without requiring additional ENIs. It's the lowest-friction fix for most clusters but requires instance types that support it and wastes IPs if pods are sparse.
- **Custom networking**: routes pod IPs from a secondary CIDR (RFC 1918 or CGNAT 100.64.0.0/10) attached to the VPC, fully decoupling pod IP space from the primary VPC CIDR. Trade-off: adds CNI complexity, requires `AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG` and per-AZ ENIConfig CRDs, and nodes still consume primary-CIDR IPs for their primary ENI.
- **IPv6 dual-stack or IPv6-only**: eliminates the exhaustion problem entirely but requires application and tooling readiness and has implications for external connectivity and security group rules.
- **Cluster splitting**: distributing workloads across multiple clusters each with their own VPC/CIDR is operationally expensive but sometimes the right answer for hard tenant isolation.

At scale I recommend prefix delegation as the first step, combined with VPC CIDR expansion and subnet planning using /19 or larger subnets per AZ, and treating IPv6 migration as a longer-term strategic goal. The architectural decision should be driven by how much runway each option buys versus its operational cost.

---

### Q: A production EKS cluster's AWS Load Balancer Controller stops reconciling Ingress objects after a routine IAM policy update. Services are unreachable for newly deployed applications. How do you diagnose and recover?

**Model Answer:**

The controller is almost certainly receiving `AccessDenied` errors from AWS APIs, which causes its reconciliation loop to error and back off. Diagnosis steps:

1. **Check controller logs immediately** (`kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller`): look for `AccessDenied`, `UnauthorizedOperation`, or STS assume-role failures.
2. **Verify IRSA binding**: confirm the service account annotation points to the correct IAM role ARN, and that the OIDC provider trust policy still matches the cluster's issuer URL — IAM policy updates can accidentally detach or change role trust policies.
3. **Simulate permissions**: use `aws iam simulate-principal-policy` against the role ARN with the specific actions the controller needs (e.g., `elasticloadbalancing:CreateLoadBalancer`, `ec2:DescribeSubnets`) to identify exactly which permissions are missing.
4. **Check for permission boundary or SCP changes**: a seemingly scoped IAM policy update may have introduced a permission boundary or an SCP at the OU level that blocks specific actions.
5. **Recovery**: restore the missing permissions, then force reconciliation by annotating or re-saving the affected Ingress objects to trigger a re-enqueue.

Preventively, treat the ALB controller's IAM policy as infrastructure-as-code with drift detection, and run permission simulation in CI before any IAM policy change reaches production.

---

### Q: How do you design an EKS strategy for managing workload identity at the boundary between Kubernetes and on-premises systems that cannot use AWS IAM, and what are the security controls you apply?

**Model Answer:**

On-premises systems that can't assume IAM roles require a different identity bridge. The recommended architecture layers:

- **SPIFFE/SPIRE as a common identity plane**: deploy a SPIRE server (or use AWS Private CA Connector for SPIRE) that issues SVID X.509 certificates to both EKS pods (via the SPIRE Kubernetes workload attestor) and on-premises workloads (via node attestation). Both sides trust the same SPIFFE trust domain, enabling mTLS without IAM on either side.
- **Alternatively, a secrets broker pattern**: EKS pods with IRSA fetch short-lived credentials or tokens from Secrets Manager or Parameter Store and forward them to on-premises callers via an API gateway with mutual TLS, keeping IAM entirely inside the AWS boundary.
- **JWT/OIDC federation**: if the on-premises system supports OIDC, project the Kubernetes service account token with a custom audience and have the on-premises system validate it against the EKS OIDC issuer endpoint — works well for read-heavy integrations.

Security controls regardless of approach: enforce token/certificate TTLs under 1 hour, rotate automatically, log all cross-boundary calls to CloudTrail and a SIEM, apply network policy restricting which pods can initiate cross-boundary connections, and treat the on-premises endpoint as an untrusted external network (TLS required, no plaintext).

---

### Q: Describe a situation where you had to make a significant architectural trade-off between EKS operational simplicity and security posture under business time pressure. What did you decide, and what did you do to manage the residual risk?

**Model Answer / Behavioral Guidance:**

*(Structure with Situation → Tension → Decision → Risk Mitigation → Outcome)*

A strong answer describes a concrete scenario — for example, a compliance deadline requiring a new cluster to be production-ready in two weeks, where the secure path (full IRSA per workload, OPA policies, private endpoint only, VPN-gated kubectl access) would take six weeks to implement properly. The candidate should demonstrate:

- **They did not silently accept the shortcut**: they documented the delta between the "launched" state and the target security posture as formal risk items with owners and deadlines, not as vague backlog tickets.
- **They applied compensating controls**: e.g., if kube-apiserver had to be semi-public temporarily, they locked it to specific CIDR ranges, enabled CloudTrail for all API calls, and set up GuardDuty EKS runtime monitoring from day one.
- **They time-boxed the debt**: committed to a specific hardening sprint post-launch with measurable acceptance criteria, and got sign-off from the CISO or security team rather than just the engineering manager.
- **They communicated trade-offs clearly**: presented the risk in business terms (likelihood × impact) rather than technical jargon so stakeholders could make an informed decision.

The interviewer wants to see judgment, accountability, and the ability to operate under real-world constraints without abandoning engineering standards entirely.


---

## 🗓️ Added 2026-10-03 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-03 18:32 -->

### Q: How do you design an EKS strategy for managing and enforcing image supply-chain security — from build to runtime — across a multi-team cluster fleet?

**Model Answer:**

A mature image supply-chain strategy spans four phases: build, publish, admission, and runtime.

- **Build:** Enforce signed commits and reproducible container builds in CI (CodeBuild or GitHub Actions). Integrate Trivy or Grype to fail pipelines on HIGH/CRITICAL CVEs before images are pushed.
- **Sign and attest:** Use AWS Signer or Cosign (keyless via OIDC) to sign images and generate SBOM attestations stored alongside the image in ECR. ECR's built-in image scanning (Inspector v2) provides continuous re-scanning of already-pushed images.
- **Admission enforcement:** Deploy a Kyverno or Connaisseur policy that verifies the Cosign signature and optionally the SBOM attestation before a pod is admitted. Unsigned or unscanned images are rejected cluster-wide; exemptions require a documented, time-bounded namespace annotation.
- **Runtime:** Use Falco or Amazon GuardDuty for EKS Runtime Monitoring to detect unexpected syscalls (e.g., shell spawned inside a container, unexpected network connections) as a defence-in-depth layer for images that pass admission but are later found vulnerable.
- **Policy-as-code lifecycle:** Store Kyverno policies in Git; a platform GitOps pipeline (Argo CD) syncs them to every cluster. Policy changes go through a `audit` → `warn` → `enforce` promotion cycle to avoid breaking live workloads.
- **Key trade-off:** Keyless signing simplifies key management but depends on OIDC provider availability; consider a fallback KMS-backed key for air-gapped or highly regulated environments.

---

### Q: A production EKS cluster's VPC CNI (aws-node) DaemonSet is exhausting ENI and IP address capacity on nodes, causing new pods to remain in "ContainerCreating" indefinitely. How do you diagnose and resolve this?

**Model Answer:**

**Immediate diagnosis:**
1. `kubectl describe node <node>` — check `Allocatable` vs consumed IPs; look for the annotation `vpc.amazonaws.com/PrivateIPv4Capacity`.
2. `kubectl logs -n kube-system <aws-node-pod>` — look for `InsufficientCIDRBlocks`, `failed to allocate`, or EC2 API throttling errors.
3. Check EC2 ENI limits for the instance type (ENIs × IPs-per-ENI) and confirm the subnet has free IPs.

**Root causes and fixes:**

| Cause | Fix |
|---|---|
| Subnet IP exhaustion | Expand subnet CIDR or enable VPC CNI prefix delegation (`ENABLE_PREFIX_DELEGATION=true`) to assign /28 prefixes, multiplying available IPs per ENI |
| EC2 ENI attachment limit hit | Right-size nodes to larger instance types with higher ENI limits, or spread across more nodes via Karpenter NodePools |
| Warm pool over-provisioning | Tune `WARM_ENI_TARGET`, `WARM_IP_TARGET`, and `MINIMUM_IP_TARGET` env vars on aws-node to reduce pre-allocated but unused IPs |
| IAM throttling | Add `ec2:DescribeNetworkInterfaces` to a higher-rate limit IAM boundary or enable VPC CNI IRSA to isolate API call identity |

**Prefix delegation** is typically the highest-leverage change: a single ENI attachment yields 16 IPs per /28 prefix rather than 1, so an m5.xlarge can address ~180+ pods instead of ~58.

**Preventative controls:** CloudWatch alarm on `IPAddressesAvailable` metric per subnet; Karpenter `NodePool` constraints to bias scheduling toward nodes with available IP capacity.

---

### Q: How do you design an EKS strategy for managing cluster-level API server availability and request prioritisation when a runaway controller or batch job floods the API server with requests?

**Model Answer:**

The Kubernetes API Priority and Fairness (APF) framework (GA since 1.29) is the primary control plane:

- **FlowSchemas and PriorityLevelConfigurations:** Define FlowSchemas to classify traffic by user, service account, or verb (e.g., batch jobs → `low-priority`, platform controllers → `workload-high`). Assign corresponding PriorityLevelConfigurations with bounded concurrency shares and queue depths.
- **Default EKS hardening:** Override the `catch-all` PriorityLevelConfiguration to have a tight concurrency limit; give `system:masters` and critical controllers (`kube-controller-manager`, `kube-scheduler`) dedicated exempt or high-priority buckets.
- **Runaway detection:** Enable API server audit logs filtered on `responseStatus.code=429` and alert when any single subject's 429 rate exceeds a threshold. Ship to CloudWatch Logs Insights or OpenSearch for dashboarding.
- **IRSA-level isolation:** Runaway workloads using IRSA have distinct service accounts, making it straightforward to identify the FlowSchema subject and throttle or block them without impacting others.
- **Karpenter / controller rate limiting:** For application controllers (Argo CD, external-secrets), configure their `--qps` and `--burst` flags to safe values. Enforce these via OPA/Kyverno mutation on Deployment env vars as a guardrail.
- **Emergency break-glass:** If a controller is actively degrading the API server, `kubectl scale deployment <controller> --replicas=0` is the fastest mitigation; document this in a runbook with rollback steps.
- **EKS-specific:** EKS manages the control plane, so you cannot tune `--max-requests-inflight` directly — APF is the only lever available to cluster operators. Monitor `apiserver_flowcontrol_rejected_requests_total` in CloudWatch Container Insights.

---

### Q: Describe a situation where you had to design or justify a move from a shared multi-tenant EKS cluster to dedicated per-team clusters, or vice versa. What drove the decision and what did you learn?

**Model Answer:**

**Situation:** At a previous employer, we ran a shared EKS cluster serving ~15 product teams to minimise operational overhead. As teams grew, we encountered: noisy-neighbour CPU/memory contention despite LimitRanges, namespace-level RBAC complexity that frequently produced privilege creep, conflicting admission webhook requirements, and a single upgrade window that required coordinating 15 teams simultaneously.

**Analysis framework I used:**

| Factor | Shared Cluster | Dedicated Clusters |
|---|---|---|
| Cost | Lower (better bin-packing) | Higher (control-plane × N, node floor) |
| Blast radius | High — one bad deploy can affect all | Contained per team |
| Upgrade agility | Low — must coordinate all tenants | Each team upgrades independently |
| Operational overhead | Low for team count, high per incident | High scaling overhead, lower incident complexity |
| Compliance isolation | Hard to demonstrate hard tenancy | Clear boundary for auditors |

**Decision:** We migrated the two teams with PCI-DSS scope and the two teams whose admission webhook requirements conflicted to dedicated clusters. The remaining ~11 teams stayed on the shared cluster, but we restructured it with stricter namespace isolation, Karpenter NodePools with topology spread, and Kyverno policies replacing manual RBAC review.

**What I learned:**
- The "one cluster vs. many" decision is not binary — a tiered model (shared dev/staging, dedicated prod for regulated workloads) often gives the best cost-isolation balance.
- The hidden cost of shared clusters is incident coordination time, not just infrastructure spend; quantify this when building the business case.
- Invest in a cluster API or Crossplane-based cluster vending machine early; retrofitting one after you already have 10+ dedicated clusters is painful.


---

## 🗓️ Added 2026-10-04 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-04 18:31 -->

### Q: How do you design an EKS strategy for managing and enforcing namespace-level resource quotas and LimitRanges across a large multi-team cluster without becoming a bottleneck to team velocity?

**Model Answer:**

The core challenge is balancing governance with developer autonomy, so the approach must be both policy-driven and self-service.

- **Tiered quota profiles**: Define a small set of standard T-shirt-sized quota bundles (small/medium/large) covering CPU, memory, and object counts. Teams request a tier via a GitOps PR against a namespace manifest; admission policy (Kyverno or Gatekeeper) enforces that raw `ResourceQuota` objects cannot be created manually.
- **LimitRanges as defaults, not ceilings**: Apply cluster-wide LimitRanges via a mutating webhook to inject default `requests` and `limits` into pods that omit them, preventing the most common quota exhaustion pattern (requests at zero).
- **Automated namespace provisioning**: Use a Namespace-as-a-Service controller (e.g., Capsule, HNC, or a custom operator) that creates the namespace, ServiceAccount, RBAC, NetworkPolicy, and ResourceQuota atomically from a CRD manifest. This removes the platform team from the critical path.
- **Quota utilisation feedback loop**: Expose per-namespace quota utilisation as Prometheus metrics (via `kube-state-metrics`) and publish dashboards/alerts to team Slack channels. Teams approaching 80% utilisation receive automated notifications and a self-service upgrade path.
- **Burst headroom via priority classes**: Assign a `burstable` PriorityClass to batch workloads and a `guaranteed` class to latency-sensitive services; Cluster Autoscaler/Karpenter respects these during scale decisions, giving teams flexibility without requiring quota increases.
- **Quarterly right-sizing reviews**: Automate a report comparing quota vs. actual peak usage over 90 days; teams consistently below 40% utilisation are automatically downtiered to reclaim capacity.

The key interview signal is separating the policy enforcement layer from the provisioning layer, and making quota management self-service rather than a platform team approval gate.

---

### Q: A security audit finds that several EKS workloads are sharing a single IAM role via IRSA, granting them collectively more permissions than any individual workload needs. How do you remediate this at scale without causing service disruption?

**Model Answer:**

This is a least-privilege remediation problem that requires discovery, decomposition, and safe rollout.

**Discovery phase**: Use AWS IAM Access Analyzer and CloudTrail's `serviceEventDetails` to build a per-workload permission heatmap — which actions each pod actually called in the past 90 days. IAM Access Analyzer's policy generation feature can synthesise minimal policies from CloudTrail automatically.

**Decomposition strategy**:
- Map each distinct workload (Deployment/StatefulSet) to its own dedicated IAM role following the `cluster-namespace-serviceaccount` naming convention.
- Use the Access Analyzer-generated policy as a baseline, then add a small forward-looking buffer for operations that are seasonal or infrequent.
- Create new roles and annotate new ServiceAccounts without touching existing ones, so rollout is decoupled from remediation.

**Safe rollout**:
- Deploy new ServiceAccounts alongside existing ones; update one Deployment at a time with a canary rollout, monitoring for IAM `AccessDenied` errors in CloudWatch or application logs before proceeding.
- Use a feature flag or `configmap` to allow rapid rollback to the original shared ServiceAccount if permission gaps are discovered.

**Preventing recurrence**: Enforce via Kyverno policy that any ServiceAccount with an IRSA annotation must map to a role whose name contains the workload identifier; shared roles with IRSA annotations on multiple ServiceAccounts fail admission. Integrate IAM policy generation into the CI pipeline so teams get a least-privilege role scaffold at deployment creation time.

The interviewer wants to hear that you don't just fix the gap — you instrument for detection and build enforcement to prevent drift.

---

### Q: How do you design an EKS strategy for graceful node termination that ensures zero in-flight request loss during Spot reclamation, cluster autoscaler scale-in, or rolling node group upgrades?

**Model Answer:**

Graceful termination is a layered problem spanning AWS lifecycle hooks, Kubernetes drain mechanics, and application-level readiness.

**AWS layer**:
- For Spot, subscribe to EC2 Spot Instance Interruption Notices (2-minute warning) via the Node Termination Handler (NTH) DaemonSet. NTH cordons and drains the node the moment the notice arrives, giving the full 2 minutes for in-flight requests to complete.
- For managed node group upgrades and Cluster Autoscaler scale-in, use EC2 Auto Scaling lifecycle hooks (`autoscaling:EC2_INSTANCE_TERMINATING`) to pause termination until NTH or a custom Lambda confirms drain completion.

**Kubernetes layer**:
- Set `terminationGracePeriodSeconds` to a value larger than the P99 request duration (typically 60–120 seconds for most services), never the default 30 seconds.
- Configure `preStop` hooks with a short sleep (5–10 seconds) to absorb the delay between the pod receiving `SIGTERM` and load balancer target deregistration completing — this is the most commonly missed gap.
- Ensure `PodDisruptionBudgets` (PDBs) are defined for every critical workload so `kubectl drain` never takes more than N pods simultaneously.

**Load balancer layer**:
- Enable ALB/NLB target deregistration delay and tune it to match `terminationGracePeriodSeconds`. This ensures the load balancer stops routing new connections before the pod process exits.
- For gRPC or WebSocket workloads, implement server-side graceful shutdown that drains streams before exiting, since connection-level draining differs from HTTP/1.1.

**Validation**: Chaos-test the entire path in staging using `aws ec2 terminate-instances` against a Spot node while driving load, and assert zero 5xx errors in the load balancer access logs.

---

### Q: Describe a situation where you had to design or enforce a migration from kube-proxy iptables mode to a more scalable networking data plane (e.g., eBPF/Cilium) on a live EKS cluster. What were the risks, and how did you manage them?

**Model Answer:**

This is a high-risk, high-reward migration because the data plane change affects every packet traversing the cluster, and a misconfiguration causes total connectivity loss.

**Context and motivation**: At scale (3,000+ pods, 500+ Services), iptables rule chains become a scalability bottleneck — `kube-proxy` rule propagation latency grows O(n²) with Service count, causing transient connectivity drops during rolling deployments. The business trigger was P99 latency spikes correlating with Service churn during deployments.

**Preparation**:
- Built a parallel test cluster running Cilium in kube-proxy replacement mode, replicated all production Services and NetworkPolicies, and ran synthetic load tests validating parity.
- Audited all existing NetworkPolicy objects for constructs Cilium handles differently (e.g., `ipBlock` with exceptions), and converted them to CiliumNetworkPolicy equivalents in advance.
- Established a rollback plan: keep the managed node group running kube-proxy; if Cilium fails, drain Cilium nodes and shift workloads back.

**Migration execution**:
- Used a blue/green node group approach: new node group launched with `--skip-kube-proxy=true` and Cilium DaemonSet deployed first. Workloads migrated namespace-by-namespace by updating node selectors/taints, allowing per-team validation.
- Disabled kube-proxy on migrated nodes only; the old node group continued running kube-proxy, so both data planes coexisted during transition.
- Key risk: Cilium and kube-proxy both managing the same Service VIPs simultaneously causes undefined behaviour — strict node group separation prevented this.

**Outcome and lessons**:
- iptables rule propagation latency dropped from ~800ms to <5ms for a 600-Service cluster. The migration took 6 weeks end-to-end.
- The most important lesson: treat the CNI as a control-plane dependency equivalent to the API server — it warrants the same change management rigour, not a routine maintenance window


---

## 🗓️ Added 2026-10-05 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-05 21:48 -->

### Q: How do you design an EKS strategy for managing workload disruption budgets (PodDisruptionBudgets) at scale to prevent cascading unavailability during cluster maintenance or node recycling events?

**Model Answer:**

PodDisruptionBudgets (PDBs) are critical but easy to misconfigure at scale — overly restrictive PDBs block node drains indefinitely, while absent ones allow correlated evictions across all replicas simultaneously.

**Key design points:**
- **Enforce PDB presence via policy-as-code** (Kyverno or Gatekeeper): any Deployment or StatefulSet with `replicas > 1` must have a matching PDB with `minAvailable ≥ 1` or `maxUnavailable < 100%` before admission.
- **Detect blocking PDBs proactively**: run a scheduled job or Prometheus alerting rule that identifies PDBs where `disruptionsAllowed == 0` for longer than a configurable threshold (e.g., 15 minutes), signalling a stuck drain condition.
- **Coordinate drain ordering in Karpenter/Cluster Autoscaler**: use Karpenter's `terminationGracePeriod` and consolidation settings to spread node terminations across AZs, reducing the probability that multiple replicas share a draining node simultaneously.
- **Anti-affinity as a complementary control**: mandate pod anti-affinity rules so replicas land on different nodes, which makes a PDB of `minAvailable: 1` actually protective rather than illusory.
- **Operational runbook for stuck drains**: document and automate a time-bounded override path — after a defined escalation window, an operator can temporarily delete and recreate the PDB with approval, preserving safety without blocking indefinite maintenance.
- **Distinguish stateful vs. stateless PDB policies**: StatefulSets managing leader-election or quorum (e.g., Kafka, ZooKeeper) require stricter PDBs (`maxUnavailable: 0` during leadership transition); encode this as a separate policy variant.

The net result is that cluster maintenance windows become predictable and bounded rather than prone to hours-long hangs caused by an invisible blocking PDB.

---

### Q: A high-throughput EKS workload suddenly begins experiencing elevated TCP connection reset errors after AWS announced an underlying EC2 instance type retirement and nodes were automatically migrated. How do you diagnose and resolve this?

**Model Answer:**

Instance type migrations can subtly change NIC behaviour, ENA driver versions, kernel network stack parameters, and SR-IOV capabilities — none of which surface as Kubernetes-level events.

**Diagnosis approach:**
1. **Correlate timing**: confirm the error rate increase aligns with node replacement events by cross-referencing CloudTrail EC2 `TerminateInstances` events and Kubernetes node join timestamps.
2. **Compare instance characteristics**: check whether the new instance type uses a different NIC driver (e.g., ENA Express eligibility), has different TCP offload settings, or enforces stricter connection tracking table limits.
3. **Inspect kernel net stack parameters on new nodes**: `net.ipv4.tcp_tw_reuse`, `net.ipv4.ip_local_port_range`, `net.core.somaxconn`, and NF conntrack table size — these may differ between AMI versions if node groups were rebuilt with a new EKS-optimised AMI.
4. **Capture RSTs at the source**: use `tcpdump` or VPC Flow Logs (with TCP flag fields) to confirm whether RSTs originate from the server pod, the new node's kernel, or the AWS network fabric.
5. **Check ENA Express**: if migrated to Nitro-based instances that support ENA Express, verify whether it was inadvertently enabled/disabled on the ENI, as it changes behaviour for high-PPS workloads.

**Resolution:**
- Pin conntrack table limits and TCP stack parameters via a custom launch template `userData` bootstrap script or a DaemonSet that applies `sysctl` tuning at node start.
- If the root cause is AMI-version divergence, implement a **managed node group custom AMI pipeline** with validated sysctl baselines tested in a staging cluster before promotion.
- Add a post-migration canary test in the CI/CD pipeline that runs a sustained TCP connection load test against a new node before marking the node group healthy.

---

### Q: How do you design an EKS strategy for managing secrets rotation — including database credentials, API keys, and TLS certificates — with zero application downtime and full auditability?

**Model Answer:**

Secrets rotation in EKS is a cross-cutting concern that spans AWS Secrets Manager, the Kubernetes secret store, and application-level hot-reload capability. A naive approach that forces pod restarts on every rotation creates unnecessary disruption.

**Architecture:**
- **Use the AWS Secrets Manager CSI driver (Secrets Store CSI Driver + AWS provider)**: mount secrets as volumes rather than Kubernetes Secrets objects; the driver polls Secrets Manager and updates the mounted file automatically at a configurable `rotationPollInterval`.
- **Decouple rotation from pod restart**: applications must be designed to watch the mounted file path for changes and reload credentials without restarting. Enforce this requirement as a platform contract documented in the developer onboarding guide.
- **For workloads that cannot hot-reload**: use a sidecar pattern — a lightweight watcher sidecar detects file changes and sends a `SIGHUP` or calls a local reload API, abstracting the reload logic from the application.
- **Automate rotation schedules in Secrets Manager**: configure automatic rotation Lambdas for RDS credentials and verify the rotation Lambda holds the `secretsmanager:RotateSecret` permission scoped to specific secret ARNs only.
- **Audit trail**: every secret access is captured in CloudTrail; additionally, configure Secrets Manager resource policies to deny access from any principal outside the expected IRSA role ARN, providing an anomaly signal if credentials are accessed from an unexpected identity.
- **TLS certificates**: use cert-manager with ACM Private CA issuer for internal certificates, setting a renewal threshold at 2/3 of certificate lifetime; cert-manager rotates and triggers a rolling restart of affected pods automatically.
- **Test rotation continuously**: inject rotation events in a staging environment as part of scheduled chaos tests to validate that zero-downtime rotation actually holds before it matters in production.

---

### Q: Describe a situation where you had to design a strategy to handle EKS control plane API server rate limiting (HTTP 429 / "client-side throttling" errors) caused by a proliferation of controllers and operators running in the cluster.

**Model Answer:**

In a large platform cluster we had onboarded roughly 40 Custom Resource-backed controllers — a mix of in-house operators and third-party ones — all competing for API server bandwidth. Symptom was cascading "client-side throttling" log lines and delayed reconciliation loops, eventually causing cert-manager to miss renewals.

**Root-cause analysis:**
- Used `apiserver_request_total` and `apiserver_request_duration_seconds` metrics (available via EKS control plane logging to CloudWatch and scraped via CloudWatch Container Insights) to identify which UserAgents were consuming the highest request rates — three operators accounted for 60% of LIST calls.
- Two controllers were doing **unbounded full LIST + re-sync every 30 seconds** rather than using informers with shared caches; one was a vendor operator with no tuning options.

**Architectural response:**
- **Enforce informer-based watch patterns** for all in-house controllers: added a mandatory code-review gate requiring controllers to use `controller-runtime` with `cache.New()` rather than direct client LISTs in reconcile loops.
- **Tune resync periods**: set a cluster-wide convention of resync intervals ≥ 10 minutes for non-critical controllers; updated Helm chart values for each deployed operator accordingly.
- **API Priority and Fairness (APF)**: configured custom `PriorityLevelConfiguration` and `FlowSchema` objects to cap lower-priority operators (e.g., cost-reporting controllers) to a lower concurrency share while protecting cert-manager and Karpenter in a high-priority band.
- **Namespace-scoped RBAC for operators**: restricting operators to specific namespaces reduced the scope of LIST/WATCH calls, materially cutting request volume for operators that had previously been cluster-scoped unnecessarily.
- **Vendor escalation**: filed a support case with the vendor whose operator lacked watch support; in the interim, deployed it at a reduced replica count with a custom `--resync


---

## 🗓️ Added 2026-10-06 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-06 19:58 -->

### Q: How do you design an EKS strategy for managing node-level kernel and OS-level tuning (sysctl, ulimits, hugepages) for performance-sensitive workloads without violating Pod Security Standards?

**Model Answer:**

- For cluster-wide OS tuning, bake kernel parameters into a custom AMI using EC2 Image Builder with Amazon Linux 2023 or Bottlerocket, applying settings via `bootstrap.sh` user-data or Bottlerocket's TOML configuration — this avoids privileged pods entirely.
- For per-workload tuning, use the `allowedUnsafeSysctls` field in the pod spec (available under PSS "Baseline" for namespaced sysctls like `net.core.somaxconn`) and document which sysctls are safe versus node-wide.
- Hugepages are exposed as a schedulable resource (`hugepages-2Mi`) via the kubelet; request them explicitly in pod specs and pre-allocate them at node boot through a Bottlerocket setting or a systemd unit in a custom AMI — not via a privileged DaemonSet.
- Use Karpenter `NodeClass` or managed node group launch templates to segment tuned node pools, then apply node selectors or taints so only the workloads that require the tuning land on those nodes.
- Audit compliance with a Kyverno policy that blocks `securityContext.privileged: true` and flags unsafe sysctl usage outside approved namespaces.
- **Trade-off:** Custom AMIs increase golden-image maintenance burden; Bottlerocket's immutable OS reduces that burden but limits tuning surface — choose based on the tuning depth required.

---

### Q: A production EKS cluster's Horizontal Pod Autoscaler is oscillating — scaling up and immediately back down in rapid cycles — causing repeated pod churn and degraded service availability. How do you diagnose and resolve this?

**Model Answer:**

HPA oscillation ("thrashing") typically stems from metrics lag, aggressive scaling thresholds, or conflicting signals from multiple metrics sources.

**Diagnosis steps:**
1. `kubectl describe hpa <name>` — inspect `AbleToScale`, `ScalingLimited`, and the current/desired metric values over time.
2. Check the `kube-controller-manager` logs (via CloudWatch if control plane logging is enabled) for HPA reconciliation events.
3. Correlate pod startup latency with the metrics scrape interval — if pods take 60 s to become Ready but HPA evaluates every 15 s, it over-provisions before the new pods contribute to capacity.

**Resolutions:**
- Increase `--horizontal-pod-autoscaler-downscale-stabilization` (default 5 min) to give newly scaled pods time to absorb load before a downscale is permitted.
- Set `behavior.scaleDown.stabilizationWindowSeconds` and `scaleUp.stabilizationWindowSeconds` in the HPA `v2` spec for fine-grained control per workload.
- If using custom metrics via KEDA, ensure the scaler's polling interval and cooldown periods are tuned to match workload ramp time.
- Add `minReplicas` headroom so the HPA never scales to zero and removes the spike-sensitive lower bound.
- For CPU-based HPA, ensure requests are accurately set — HPA scales on utilisation *percentage of request*, so under-set requests cause false positives.

---

### Q: Describe a situation where you had to justify and implement an EKS control plane logging and observability strategy to satisfy a regulatory compliance requirement (e.g., PCI-DSS, SOC 2, or FedRAMP). What architectural decisions did you make and what were the hardest trade-offs?

**Model Answer:**

In a PCI-DSS scoped environment, the audit requirement mandated 12-month retention of all API server audit logs with tamper-evident storage and near-real-time alerting on privileged actions.

**Architectural decisions:**
- Enabled all five EKS control plane log types (`api`, `audit`, `authenticator`, `controllerManager`, `scheduler`) to CloudWatch Logs; these cannot be redirected elsewhere natively — CloudWatch is the only destination.
- Created a Kinesis Data Firehose subscription filter on the `/aws/eks/<cluster>/cluster` log group to stream audit events to S3 with AES-256 SSE-KMS encryption and Object Lock (WORM, compliance mode) for tamper evidence.
- Deployed a Lambda function downstream of Firehose to detect high-risk audit events (e.g., `verb=delete` on `secrets`, `impersonatedUser` fields) and publish to an SNS topic feeding the SOC team's SIEM.
- Used CloudWatch Logs Insights for ad-hoc forensic queries during incident response, with saved queries shared via Terraform for reproducibility.

**Hardest trade-offs:**
- CloudWatch Logs costs scaled non-linearly with cluster size; we reduced ingestion cost by 40% by raising the audit policy level from `RequestResponse` to `Metadata` for non-sensitive resource groups, after reviewing which fields were actually required by the QSA.
- FedRAMP additionally required that logs never leave the AWS GovCloud partition, which constrained third-party SIEM options and forced a native AWS OpenSearch Service deployment rather than the team's preferred Datadog.

---

### Q: How do you design an EKS strategy for managing and enforcing topology-aware scheduling — including AZ spread, node affinity, and pod topology spread constraints — to maximise both availability and cost efficiency simultaneously?

**Model Answer:**

Availability and cost efficiency pull in opposite directions with topology scheduling; the goal is a deliberate, workload-class-aware policy rather than a blanket rule.

**Core design:**
- Use `topologySpreadConstraints` with `topologyKey: topology.kubernetes.io/zone` and `whenUnsatisfiable: DoNotSchedule` for Tier-1 (revenue-critical) services, enforcing hard AZ spread; accept the cost of cross-AZ data transfer as a reliability premium.
- For Tier-2 batch and async workloads, switch to `whenUnsatisfiable: ScheduleAnyway` combined with a `maxSkew: 2` to allow bin-packing into cheaper spot capacity in the dominant AZ without full hard spread.
- Use Karpenter's `topology.kubernetes.io/zone` weighted node pool preferences to bias new node provisioning toward AZs with the lowest Spot interruption rate (surfaced via the EC2 Spot Interruption rate API or AWS Fault Injection data).
- Apply `podAntiAffinity` with `requiredDuringSchedulingIgnoredDuringExecution` for singleton control-plane components (e.g., one Argo CD application controller) to prevent co-location on the same node, providing both AZ and node-level blast radius reduction.
- Enforce these patterns via a Kyverno `ClusterPolicy` that mutates deployments lacking topology spread constraints in `production` namespaces, injecting the approved default, so teams benefit without needing platform expertise.
- **Cost control lever:** Enable the EKS VPC CNI's `ENABLE_PREFIX_DELEGATION` and pair with Karpenter's `consolidation` policy so under-utilised single-AZ nodes are drained and terminated after spread constraints are satisfied, reclaiming idle capacity.
- **Observability:** Export `scheduler_pending_pods` and `kube_pod_scheduler_binding_duration_seconds` to Prometheus and alert when spread constraints cause persistent pending states, which signals VPC subnet exhaustion or AZ capacity constraints requiring subnet expansion.


---

## 🗓️ Added 2026-10-07 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-07 20:24 -->

### Q: How do you design an EKS strategy for managing etcd-backed Kubernetes object bloat — such as excessive ConfigMaps, Secrets, and Events — to prevent API server degradation at scale?

**Key points an interviewer wants to hear:**

- **Root cause awareness:** etcd has a default 8 GiB storage limit; uncontrolled object proliferation (stale Helm release Secrets, unbounded Event objects, orphaned ConfigMaps) causes etcd compaction pressure and API server latency spikes.
- **Event TTL tuning:** Set `--event-ttl` on the API server (via EKS managed config where possible) to reduce Event retention; for managed EKS use external Event exporters (e.g., `kubernetes-event-exporter`) and rely on CloudWatch or OpenSearch for retention instead of etcd.
- **Helm Secret cleanup:** Enforce `--history-max` in Helm values and Argo CD projects to cap stored release Secrets; implement a CronJob or use `helm-cleanup` tooling to purge superseded revisions.
- **Quota enforcement:** Apply `ResourceQuota` on `count/configmaps`, `count/secrets`, and `count/persistentvolumeclaims` per namespace to cap object counts before they become a platform problem.
- **Monitoring signals:** Alert on etcd `etcd_mvcc_db_total_size_in_bytes` approaching 6 GiB and `apiserver_storage_objects` per resource type; these are early indicators before compaction failures surface.
- **GitOps hygiene:** In Argo CD or Flux, avoid storing large binary blobs in ConfigMaps committed to Git; redirect those to S3 or Parameter Store and reference them at runtime.
- **Compaction and defragmentation:** Understand that EKS manages etcd compaction, but customer-side object hygiene is the only lever available; document this boundary clearly in the platform runbook.

---

### Q: A blue/green EKS cluster upgrade is underway and traffic has been shifted to the green cluster, but post-cutover you observe that the green cluster's Service accounts are not inheriting the correct IRSA annotations from the blue cluster. How do you diagnose and prevent this class of migration failure?

**Key points an interviewer wants to hear:**

- **Immediate diagnosis:** Compare `kubectl get serviceaccounts -A -o yaml` output between clusters; IRSA bindings live as annotations (`eks.amazonaws.com/role-arn`) on ServiceAccount objects, not in IAM — they must be explicitly migrated, not assumed to carry over from Helm charts or manifests that omit them.
- **Common root cause:** Helm charts or Kustomize bases often omit IRSA annotations because they are environment-specific; they get applied manually or via a post-install hook in blue but are absent in green's declarative source of truth.
- **GitOps fix:** Enforce that IRSA annotations are expressed in the GitOps repository (Kustomize overlays or Helm `values.yaml` per environment), never applied ad hoc. A pre-migration checklist verifies parity between live cluster state and repo state.
- **Trust policy validation:** Even if the annotation is present, the IAM role trust policy must reference the green cluster's OIDC provider ARN; verify with `aws iam get-role --role-name <role>` and confirm `oidc.eks.<region>.amazonaws.com/id/<GREEN_OIDC_ID>` is listed.
- **Automated parity check:** Run a pre-cutover script that diffs ServiceAccount annotations between clusters and compares OIDC provider ARNs in all role trust policies referenced by those annotations; block cutover if drift is detected.
- **Token projection reminder:** After cutover, if pods started before annotation correction are still running, they hold tokens issued for the wrong audience; a rolling restart is required to force re-projection.
- **Behavioral signal:** The failure mode is silent at the pod level — AWS SDK calls return `AccessDenied`, not a Kubernetes error — so pre-cutover smoke tests must explicitly exercise IAM-dependent code paths.

---

### Q: How do you design an EKS strategy for managing and enforcing Kubernetes API deprecation across a large cluster fleet ahead of version upgrades, and how do you operationalize this at the platform team level?

**Key points an interviewer wants to hear:**

- **Detection tooling:** Deploy `pluto` or `kubent` (kube-no-trouble) in CI pipelines and as scheduled cluster scans to identify deprecated or removed API versions in live manifests, Helm releases, and GitOps repositories before an upgrade window.
- **Shift-left in CI:** Integrate `pluto` into pull-request pipelines so teams receive deprecation warnings at merge time, not at upgrade time; configure it with the target Kubernetes version to surface removals relevant to the planned upgrade.
- **Fleet-wide scanning:** Run `kubent` as a CronJob in each cluster and ship results to a central SIEM or dashboard (e.g., Grafana via CloudWatch Logs Insights); track deprecation debt across the fleet over time.
- **Platform team ownership boundary:** The platform team owns the tooling and reporting; individual product teams own remediation within a defined SLA (e.g., 60 days before the target upgrade date). Encode this in the platform operating model.
- **Helm chart governance:** Many deprecations originate in upstream Helm charts; establish a policy that charts must be pinned to versions that support the target API version before cluster upgrade proceeds.
- **Upgrade gate:** In the upgrade runbook, include an automated pre-flight check that fails the upgrade pipeline if any removed API versions are detected in the cluster; this prevents "upgrade first, fix later" patterns.
- **Admission webhook risk:** Admission webhooks using deprecated APIs can silently break during an upgrade; specifically validate webhook configurations (`ValidatingWebhookConfiguration`, `MutatingWebhookConfiguration`) reference stable API versions.

---

### Q: Describe a situation where you had to design or enforce a strategy for managing EKS node group AMI currency — balancing security patching cadence against stability — and what organizational friction you encountered.

**Key points an interviewer wants to hear:**

- **Context:** At a regulated financial services firm, EKS managed node groups were running EKS-optimized AMIs that were 90+ days behind the latest release, accumulating kernel CVEs that violated the organization's 30-day patching SLA.
- **Design approach:** Implemented a pipeline using AWS Systems Manager Automation to detect when the latest EKS-optimized AMI for a given Kubernetes version differed from the AMI in use across node groups; the pipeline triggered a staged rolling node group update (using `aws eks update-nodegroup-version`) with PDB awareness.
- **Karpenter path:** For Karpenter-managed nodes, configured `EC2NodeClass` to always reference the latest EKS-optimized AMI alias (`al2023@latest`) and set a maximum node age TTL via Karpenter's disruption policy so nodes were recycled on a defined cadence regardless of idle status.
- **Stability tension:** Teams pushed back because AMI updates triggered node replacements that caused brief scheduling disruptions; resolved this by enforcing PodDisruptionBudgets for all critical workloads and requiring teams to declare `minAvailable` before the policy took effect.
- **Organizational friction:** The security team wanted weekly AMI rotation; engineering teams wanted quarterly; negotiated a 21-day maximum AMI age enforced by an automated compliance check that blocked new deployments to non-compliant node groups after a grace period.
- **Canary pattern:** Introduced a canary node group per cluster that always ran the latest AMI; workloads not sensitive to disruption were scheduled there first, providing an early signal of AMI regressions before fleet-wide rollout.
- **Lesson:** AMI currency is primarily an organizational problem, not a technical one; the tooling is straightforward, but enforcing it requires executive sponsorship, clear SLA ownership, and automated enforcement rather than relying on voluntary compliance.


---

## 🗓️ Added 2026-10-08 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-08 20:29 -->

### Q: How do you design an EKS strategy for managing and enforcing Pod disruption and termination safety for batch and ML training workloads that cannot tolerate mid-job node preemption?

**Key points an interviewer wants to hear:**

- Batch and ML training jobs (e.g., distributed PyTorch with NCCL) treat mid-run node loss as catastrophic; the strategy must minimise both probability and blast radius.
- Use Karpenter `Disruption` budgets (`disruption.budgets`) to restrict voluntary termination windows — e.g., allow zero voluntary disruptions during business-critical training hours using cron-based budget schedules.
- Pin training node pools to On-Demand Capacity Reservations (ODCRs) or `zonal-shift`-aware dedicated node groups to eliminate Spot interruption risk for long-running jobs entirely; reserve Spot for short, checkpoint-tolerant phases.
- Enforce checkpoint-aware termination via a custom pre-stop hook or a SIGTERM handler that writes a checkpoint to S3/EFS before allowing the container to exit; pair with `terminationGracePeriodSeconds` tuned to actual checkpoint write time (can be several minutes for large models).
- Use `priorityClass` with high values and corresponding `PodDisruptionBudgets` with `maxUnavailable: 0` so cluster-level operations (node drain, upgrades) cannot evict running jobs without operator approval.
- For multi-node jobs using `Kubeflow Training Operator` or `PyTorchJob`, configure `restartPolicy: OnFailure` with a shared checkpoint path so the operator can reschedule on new nodes from the last checkpoint rather than from scratch.
- Gate node drain in CI/CD upgrade pipelines with a pre-drain check: query the Training Operator for active jobs on the target node and block drain until the job finishes or a human approves forced eviction.
- Track MTTR-per-interrupted-job as an SLI and surface it to platform and ML-infra teams to create accountability around scheduling decisions.

---

### Q: A production EKS cluster suddenly shows a sharp rise in `etcd request duration` and API server `watch` event latency. Control-plane metrics are healthy otherwise. How do you diagnose and remediate?

**Key points an interviewer wants to hear:**

- Start with the EKS control-plane CloudWatch metrics: `etcd_request_duration_seconds` histograms, `apiserver_watch_events_total`, and `apiserver_current_inflight_requests` broken down by verb. Distinguish whether the spike is read-heavy (LIST/WATCH) or write-heavy (PUT/DELETE).
- A common culprit is a LIST storm — a newly deployed controller, a misconfigured Informer without a label selector, or a rogue CI job calling `kubectl get` in a tight loop — causing etcd to serve large object dumps rather than watch streams. Check `audit logs` filtered on `verb=list` and `responseObjectCount` to identify the offending client.
- Inspect `apiserver_watch_cache_events_dispatched_total` vs `apiserver_watch_cache_capacity` — if the watch cache is frequently evicting events, watchers fall back to expensive etcd reads.
- Check object count per resource type using `kubectl get --all-namespaces -o json <resource> | jq '.items | length'` for known "bloat" resources (Events, leases, ConfigMaps). Large object counts increase etcd B-tree scan time even for well-indexed queries.
- Remediation tier 1 (immediate): identify and rate-limit or kill the offending client; add `--watch-cache-sizes` tuning if the EKS managed control plane exposes it via support case.
- Remediation tier 2 (structural): enforce server-side field selectors and label selectors on all controller Informers; split large shared clusters to reduce per-cluster etcd object count; use `APIListChunking` (pagination with `limit=500`) for batch tooling.
- For EKS specifically, you cannot directly restart etcd — open a support case if `etcd` latency does not recover after reducing API server load, as AWS may need to remediate on the managed side.
- Post-incident: add a CloudWatch alarm on p99 `etcd_request_duration_seconds > 200ms` sustained for 5 minutes and create a runbook mapping the alarm to the triage steps above.

---

### Q: How do you design an EKS strategy for managing and enforcing GPU resource allocation, isolation, and observability for multi-tenant ML workloads on the same cluster?

**Key points an interviewer wants to hear:**

- Use the **NVIDIA Device Plugin** for whole-GPU allocation (`nvidia.com/gpu: N` requests) and evaluate **MIG (Multi-Instance GPU)** partitioning on A100/H100 nodes for tenants with smaller per-job GPU needs — MIG provides hardware-level memory and compute isolation that software namespace quotas cannot match.
- Enforce GPU `ResourceQuota` per namespace (e.g., `requests.nvidia.com/gpu: 8`) so no single team monopolises the GPU node pool; pair with `LimitRange` to prevent pods from requesting GPUs without explicit declarations.
- Prevent GPU sharing contention: set `nvidia.com/gpu` as an integer resource (not fractional) unless using **time-slicing** or **MPS** explicitly. If time-slicing is enabled via the device plugin ConfigMap, document the noisy-neighbour risk and isolate time-shared pools to separate node groups from whole-GPU pools using taints.
- For observability, deploy **DCGM Exporter** as a DaemonSet and scrape GPU metrics (utilisation, memory used, SM clock, NVLink errors, XID errors) into Prometheus; build per-namespace Grafana dashboards using the `pod` and `namespace` labels DCGM attaches.
- Alert on GPU utilisation below a threshold (e.g., `gpu_utilization < 10%` sustained 15 min) per reserved GPU to surface idle allocations — a key chargeback signal in multi-tenant environments.
- Use node taints (`nvidia.com/gpu=present:NoSchedule`) and team-specific tolerations enforced by Kyverno to prevent CPU-only workloads from landing on expensive GPU nodes.
- Implement Karpenter `NodePool` objects per GPU SKU (e.g., `p4d.24xlarge`, `g5.48xlarge`) with `disruption: budgets` set to allow no voluntary disruption during training windows; use topology spread to ensure jobs spread across AZs when multi-node.
- Track GPU-hours consumed per team via DCGM metrics joined to pod labels for accurate chargeback, and review quarterly with team leads to right-size quotas.

---

### Q: Describe a situation where you had to design or enforce an EKS cluster fleet-wide incident response and forensics capability — including what data you preserved, how you contained blast radius, and what you changed architecturally afterwards.

**Key points an interviewer wants to hear:**

- **Situation**: A compromised CI/CD credential led to a malicious container being deployed to a shared EKS cluster. The pod attempted lateral movement via the Kubernetes API using a highly permissive service account token it found mounted at the default path.
- **Immediate containment**: Isolated the namespace by applying a `NetworkPolicy` denying all ingress/egress, then cordoned and drained the affected nodes to stop any kernel-level escape attempt, and revoked the service account's IRSA role in IAM to cut cloud-plane reach.
- **Forensic data preserved**: Enabled VPC Flow Logs capture for the node subnet (already on), pulled EKS audit logs from CloudWatch for the compromised service account filtered by `userAgent` and `sourceIPs` to reconstruct the API call timeline; used Falco ring-buffer events (Falco was deployed as a DaemonSet) to capture syscall sequences from the container PID namespace; took EBS snapshots of any attached volumes on affected nodes before termination.
- **Root cause**: Default automounting of service account tokens (`automountServiceAccountToken: true`) combined with a cluster-wide `ClusterRoleBinding` a team had added for debugging six months earlier and never removed.
- **Architectural changes post-incident**:
  - Set `automountServiceAccountToken: false` as the cluster default and enforced opt-in via a Kyverno mutation policy.
  - Implemented a weekly automated audit of `ClusterRoleBindings` and `RoleBindings


---

## 🗓️ Added 2026-10-09 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-09 19:59 -->

### Q: How do you design an EKS strategy for managing and enforcing FinOps practices around Spot Instance usage at scale, including handling interruption-driven cost spikes and ensuring workload suitability gates?

**Model Answer:**

- **Workload classification first:** gate Spot eligibility at the namespace or workload level using Kyverno/Gatekeeper policies — stateless, interruption-tolerant workloads (batch, background workers, non-latency-sensitive APIs) are Spot candidates; stateful or latency-critical workloads default to On-Demand.
- **Diversification as a first principle:** configure Karpenter `NodePool` or MNG with 8–12 instance types per pool across multiple families (m5, m5a, m6i, m6a, c5, c6i) and all AZs to maximise Spot capacity pools and minimise correlated interruptions.
- **Interruption pre-emption, not reaction:** deploy the AWS Node Termination Handler (NTH) or rely on Karpenter's native interruption queue (SQS + EventBridge) to drain nodes 2 minutes before reclamation, ensuring graceful pod termination and zero dropped in-flight requests.
- **Cost attribution guardrails:** tag Spot nodes distinctly (`capacity-type: spot`) and propagate tags to Cost Explorer; create per-team chargeback dashboards that surface Spot savings rates alongside interruption frequency so teams can self-regulate workload placement.
- **Spike containment:** set On-Demand baseline capacity (typically 20–30% of fleet) via Karpenter weight or MNG On-Demand base, ensuring interruption-driven re-provisioning doesn't cascade into full On-Demand fallback at scale and cause sudden cost spikes.
- **Suitability SLOs:** track interruption rate per pool in CloudWatch; if a pool exceeds a defined threshold (e.g., >5% hourly interruption rate), automated runbooks adjust instance type weights or temporarily shift the affected workload to On-Demand until Spot capacity stabilises.

---

### Q: A production EKS cluster's Vertical Pod Autoscaler (VPA) is causing repeated pod evictions and OOMKills in a feedback loop. How do you diagnose and resolve this without disabling VPA entirely?

**Model Answer:**

The root cause is typically VPA in `Auto` mode aggressively lowering memory limits based on recent low-utilisation windows, leaving pods under-provisioned for periodic bursts, which then OOMKill, causing restarts that reset resource history and perpetuate the cycle.

**Diagnosis steps:**
1. Inspect `VerticalPodAutoscaler` status (`kubectl describe vpa`) and compare `recommendation.containerRecommendations` lower-bound vs. current requests/limits.
2. Cross-reference OOMKill events with VPA recommendation timestamps — confirm limits were reduced just before the kill.
3. Check `--history-length` and `--recommender-interval` on the VPA recommender; short windows cause volatile recommendations.

**Resolution:**
- Switch impacted VPA objects to `updateMode: "Off"` immediately to stop evictions; use recommendations as advisory only while resolving.
- Set explicit `minAllowed` and `maxAllowed` resource bounds on the VPA object to prevent recommendations from dropping below a safe operational floor.
- Increase the recommender's history window (`--history-length=24h`) and tune `--recommender-interval` to reduce volatility from short-lived traffic dips.
- For bursty workloads, prefer **VPA + HPA separation**: VPA manages CPU/memory requests based on baseline, HPA handles burst scaling — never combine VPA memory management with HPA on the same metric to avoid conflicting signals.
- Introduce a `PodDisruptionBudget` to cap concurrent VPA-driven evictions and prevent fleet-wide simultaneous restarts.

---

### Q: How do you design an EKS strategy for managing and enforcing cluster-wide admission control rollout safely — ensuring new webhook policies don't cause unintended deployment failures across teams?

**Model Answer:**

- **Policy lifecycle gates — warn before enforce:** deploy new Kyverno or Gatekeeper policies in `Audit` (Kyverno: `action: Audit`) or OPA `warn` mode first; surface violations as audit events and team-facing reports for a defined soak period (typically 1–2 sprint cycles) before switching to `Enforce`.
- **Canary namespace targeting:** use `namespaceSelector` to apply new policies to a designated canary namespace containing representative workloads from each team; validate zero breakage before broadening scope to production namespaces.
- **Webhook failure policy discipline:** set `failurePolicy: Fail` only for security-critical webhooks (e.g., image registry enforcement); set `failurePolicy: Ignore` for advisory or observability webhooks so a webhook pod crash doesn't block all cluster admissions.
- **Webhook availability hardening:** run at least 2 replicas of webhook controllers with `PodAntiAffinity` across AZs, set aggressive `timeoutSeconds` (≤5s) with circuit-breaker `matchPolicy`, and exclude `kube-system` and control-plane namespaces from non-critical webhooks.
- **Pre-deployment policy simulation:** integrate `kyverno test` or `conftest` in CI pipelines so teams get policy failure feedback at PR time, not at `kubectl apply` time in production.
- **Rollback path:** version all policies in Git with tagged releases; a policy rollback is a GitOps revert + ArgoCD sync, completing in under 2 minutes without manual webhook intervention.
- **Change communication:** maintain a policy changelog published to an internal developer portal so teams aren't surprised by enforcement mode transitions.

---

### Q: Describe a situation where EKS cross-account or cross-cluster service mesh federation introduced unexpected latency or reliability problems, and how you resolved it.

**Model Answer:**

**Situation:** A platform serving multiple business units federated Istio service meshes across two EKS clusters in different AWS accounts (prod and data-platform) using Istio's `ServiceEntry` and remote secret-based endpoint discovery. After federation, inter-cluster API calls showed P99 latency increases of 200–400ms and intermittent 503s that didn't appear in single-cluster testing.

**Diagnosis:**
- Distributed tracing (Jaeger/X-Ray) revealed latency was concentrated at the Envoy sidecar egress on the calling cluster, not network transit.
- `istioctl proxy-config cluster` showed remote endpoints were being resolved via the Istio east-west gateway's external NLB DNS name, which had a 60-second DNS TTL — causing stale endpoint resolution during NLB target group rebalancing events.
- The 503s correlated with Istio control plane (Istiod) certificate rotation events; the remote cluster's Istio CA root wasn't trusted consistently because the cross-cluster remote secret had been manually rotated and the intermediate cert chain wasn't fully propagated.

**Resolution:**
- Replaced DNS-based east-west gateway discovery with static NLB IP targets registered via `ServiceEntry` with `resolution: STATIC`, eliminating DNS TTL staleness.
- Automated cross-cluster remote secret rotation using External Secrets Operator syncing Istiod CA bundles across accounts, with a validation step confirming trust chain before old secrets were deleted.
- Tuned Envoy outlier detection (`consecutiveGatewayErrors`, `interval`) on the `DestinationRule` for cross-cluster traffic to eject unhealthy endpoints faster during transient NLB rebalances.
- Introduced dedicated mesh-to-mesh latency SLOs in Grafana with alerting on P95 > 150ms, making future regressions visible before they escalate to incidents.


---

## 🗓️ Added 2026-10-10 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-10 19:07 -->

### Q: How do you design an EKS strategy for managing and enforcing cluster-wide egress traffic control to prevent data exfiltration while minimising operational friction for development teams?

**Key points an interviewer wants to hear:**

- **Layered controls:** Combine Kubernetes `NetworkPolicy` (via Cilium or Calico) for pod-level egress with AWS security group rules and VPC-level controls (NAT Gateway restrictions, VPC Endpoint policies) for infrastructure-level enforcement.
- **DNS-based egress filtering:** Deploy a DNS firewall (Route 53 Resolver DNS Firewall or an in-cluster proxy like Squid/Envoy) to allowlist FQDNs rather than raw IP ranges, since SaaS endpoints rotate IPs frequently.
- **Kyverno/Gatekeeper policies:** Enforce that every namespace must have a default-deny egress `NetworkPolicy` applied at namespace creation time via admission webhook; teams opt-in additional egress rules through GitOps PRs reviewed by the platform team.
- **Developer experience:** Publish a self-service egress allowlist request process (GitHub issue template → policy PR → automated merge after approval), with sandbox namespaces that have relaxed egress for experimentation but hard deny in production.
- **Observability:** Use Cilium Hubble or VPC Flow Logs shipped to CloudWatch/OpenSearch to alert on unexpected egress destinations; integrate with a SIEM for data-exfiltration anomaly detection.
- **Trade-off acknowledgement:** Pure IP-based `NetworkPolicy` rules break when SaaS endpoints change; DNS-based solutions add latency and a potential SPOF — size and HA the DNS firewall accordingly.

---

### Q: A production EKS cluster's pod startup latency has increased from under 5 seconds to over 90 seconds. Nodes are available and images are cached. Walk through your systematic diagnosis.

**Key points an interviewer wants to hear:**

- **Isolate the phase:** Use `kubectl describe pod` and pod condition timestamps (`Initialized`, `PodScheduled`, `ContainersReady`) to pinpoint which phase (scheduling, image pull, container init, readiness probe) is consuming time.
- **Scheduler throughput:** Check kube-scheduler logs and `scheduler_e2e_scheduling_duration_seconds` metrics; high API server list/watch latency or a full scheduling queue (caused by PodAffinity/Topology constraints that are hard to satisfy) can stall scheduling.
- **Admission webhook latency:** `MutatingAdmissionWebhook` calls are synchronous and serial; use API server audit logs and `apiserver_admission_webhook_admission_duration_seconds` to identify a slow webhook (e.g., a misconfigured Istio sidecar injector or OPA instance under load).
- **CNI initialisation:** A slow `aws-node` or CNI plugin assigning IPs (ENI warming lag, IP exhaustion) directly delays `ContainersReady`; check `aws_node` logs and VPC CNI metrics like `awscni_assigned_ip_addresses`.
- **Node-level:** Containerd or kubelet logs may reveal slow image layer decompression (even when "cached," layers can need decompression on first run), slow volume attach/mount (EBS CSI driver delays), or kubelet `syncPod` queue backlog.
- **Remediation examples:** Increase CNI warm pool (`WARM_IP_TARGET`), pre-pull images via DaemonSet, tune `failureThreshold`/`initialDelaySeconds` on readiness probes, scale or add timeout circuit-breaking to admission webhooks.

---

### Q: How do you design an EKS strategy for managing and enforcing compliance with data residency and sovereignty requirements when workloads span multiple AWS regions?

**Key points an interviewer wants to hear:**

- **Cluster topology:** Deploy dedicated EKS clusters per regulated region rather than stretching a single cluster across regions; Kubernetes control plane components and etcd must never replicate data across a sovereignty boundary.
- **IRSA and data-plane scoping:** Ensure IRSA role trust policies are scoped to specific EKS OIDC providers, and that IAM policies restrict S3/RDS/KMS actions to resources in the compliant region (`aws:RequestedRegion` condition key).
- **Admission control:** Use Kyverno or OPA/Gatekeeper policies to reject workload manifests that reference cross-region endpoints, external secrets, or image registries hosted outside the approved region; this is enforced at deploy time, not just at runtime.
- **Image registry:** Run a regional ECR in each sovereign zone; block cross-region image pulls via VPC Endpoint policy and Kyverno `allowed-image-registries` rule.
- **Logging and telemetry:** Ensure CloudWatch Logs, S3 audit trails, and any third-party observability SaaS endpoints are also within the regulated boundary; data residency often covers logs, not just primary data.
- **Evidence for auditors:** GitOps commit history, admission webhook audit logs, and AWS Config rules (`ec2:Region`, `kms:KeyOrigin`) provide a continuous compliance evidence trail for certifications like GDPR, C5, or MAS TRM.

---

### Q: Describe a situation where you had to design or justify an EKS platform's approach to progressive delivery — including canary releases and feature flags — and what architectural trade-offs you encountered.

**Key points an interviewer wants to hear:**

- **Context:** At a previous employer, a monorepo platform serving multiple product teams needed a deployment strategy that reduced blast radius for frequent releases without requiring separate clusters per environment for every team.
- **Solution chosen:** Adopted Argo Rollouts for Kubernetes-native canary and blue/green delivery, integrated with the AWS Load Balancer Controller's weighted target group feature for traffic splitting at the ALB level — removing the need for a service mesh purely for traffic management.
- **Feature flags complement:** Layered LaunchDarkly (server-side SDK) for business-logic flags so that a bad feature could be toggled off in seconds without a redeployment, decoupling deployment risk from release risk.
- **Trade-offs encountered:** Argo Rollouts' analysis templates required stable Prometheus metrics; early on, metric cardinality explosions (as in other questions) made automated canary analysis unreliable, requiring manual promotion gates as a fallback — adding toil.
- **Operational complexity:** Two rollout controllers (Argo CD + Argo Rollouts) plus ALB weight management increased the cognitive surface area for on-call engineers; invested in runbooks, status dashboards, and a "rollout health" Slack bot to compensate.
- **Outcome:** P95 incident rate from deployments dropped ~60% over two quarters; the architectural lesson was that progressive delivery is as much a cultural and observability problem as a tooling problem — the platform is only as good as the metrics you analyse against.


---

## 🗓️ Added 2026-10-11 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-11 19:19 -->

### Q: How do you design an EKS strategy for managing and enforcing Karpenter node provisioning constraints — including instance-type diversity, capacity reservations, and consolidation — without causing workload instability?

**Model Answer:**

Karpenter's flexibility is a double-edged sword: without guardrails, consolidation and aggressive binpacking can cause excessive churn. The strategy I use:

- **NodePool and EC2NodeClass design:** Define multiple NodePools scoped to workload tiers (latency-sensitive, batch, ML), each with curated `instanceFamilies` and `instanceCategories` rather than explicit instance lists, so Karpenter can diversify across generations automatically.
- **Disruption budgets on NodePools:** Use `spec.disruption.budgets` (introduced in Karpenter 0.34+) to cap the percentage of nodes Karpenter can voluntarily consolidate concurrently, preventing fleet-wide churn during business hours.
- **On-Demand Capacity Reservations (ODCR) and capacity blocks:** For GPU or latency-critical workloads, target Capacity Reservations via `karpenter.k8s.aws/capacity-type: on-demand` and the relevant reservation ID in EC2NodeClass, ensuring priority access without competing in open market.
- **Consolidation policy tuning:** Use `consolidationPolicy: WhenEmptyOrUnderutilized` with a `consolidateAfter` delay (e.g., 5–10 minutes) to avoid reacting to transient load dips; apply `do-not-disrupt` annotations on pods during critical windows such as batch finalization.
- **Drift detection governance:** Enforce AMI pinning strategies — `amiSelectorTerms` with specific aliases or SSM paths per environment — so drift-triggered replacement is predictable and tied to your release process, not Karpenter's default latest-AMI behavior.
- **Observability:** Track `karpenter_nodes_terminated_reason`, `karpenter_provisioner_scheduling_duration_seconds`, and consolidation event logs in CloudWatch; alert on node replacement rates exceeding baseline to detect runaway consolidation early.

---

### Q: A multi-team EKS cluster is exhibiting "noisy neighbor" CPU throttling — some teams' workloads are consistently throttled even though node CPU is not saturated. How do you diagnose and resolve this?

**Model Answer:**

This is a classic CFS (Completely Fair Scheduler) quota throttling problem, not a capacity problem. Diagnosis and resolution:

- **Root cause:** When `resources.limits.cpu` is set, the Linux kernel enforces CFS quota periods (default 100 ms). A container can exhaust its quota within a single period and be throttled for the remainder even if aggregate node CPU is idle — this is especially common with bursty JVM or Go workloads.
- **Diagnosis:** Use `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total` in Prometheus to identify throttled containers; correlate with `container_cpu_usage_seconds_total` to confirm under-saturation. Also check `kubectl top nodes` versus `kubectl describe node` to confirm node-level slack.
- **Resolution options:**
  - **Remove or raise CPU limits** for latency-sensitive workloads while keeping requests accurate for scheduling; use LimitRange to prevent unbounded limits on non-critical workloads by namespace.
  - **Enable CPU manager static policy** on nodes for guaranteed QoS pods that are CPU-bound, giving them exclusive cores and eliminating CFS contention.
  - **Tune CFS quota period:** On EKS with custom AMIs or Bottlerocket, reduce `cpu-cfs-quota-period` from 100 ms to 5–10 ms to make quota enforcement finer-grained and reduce burst starvation.
- **Governance:** Use VPA in recommendation mode to right-size requests so the scheduler bins workloads appropriately; enforce via Kyverno that CPU limits are absent or at a defined ratio above requests for Tier-1 services.
- **Preventive controls:** Implement namespace-level ResourceQuotas on `limits.cpu` to prevent limit sprawl, and dashboard throttling ratios per team in Grafana as part of the platform's FinOps and reliability SLAs.

---

### Q: How do you design an EKS strategy for managing and enforcing cross-cluster service discovery and traffic routing across multiple EKS clusters without relying on a service mesh?

**Model Answer:**

A service mesh is the common answer but introduces significant operational overhead. A lightweight, mesh-free approach:

- **DNS-based federation with ExternalDNS:** Deploy ExternalDNS in each cluster writing to Route 53 private hosted zones shared across cluster VPCs. Services annotated for cross-cluster exposure publish weighted or geolocation records; consumers resolve via standard DNS with TTLs tuned for failover speed.
- **AWS Cloud Map for service registry:** Register Kubernetes services as Cloud Map services using the `aws-cloud-map-mcs-controller`, which implements the Kubernetes [MCS API](https://github.com/kubernetes-sigs/mcs-api). This gives you `ServiceImport`/`ServiceExport` semantics without a mesh data plane.
- **NLB-anchored cross-cluster endpoints:** For performance-sensitive paths, expose services via internal NLBs and register NLB IPs as `ExternalName` services or headless endpoints in consuming clusters; automate this registration via a controller watching NLB target health.
- **Traffic routing and failover:** Use Route 53 Application Recovery Controller (ARC) routing controls for coarse-grained cluster-level failover; combine with weighted records for canary cross-cluster traffic shifts.
- **Security:** Enforce mTLS at the NLB/ALB layer using ACM certificates and mutual TLS listeners rather than relying on in-cluster sidecars; use security groups to restrict cross-cluster traffic to known CIDR ranges.
- **Health propagation:** Build a lightweight operator that watches Kubernetes `Endpoints` readiness and updates Route 53 health checks accordingly, so DNS failover reflects actual pod health rather than just node-level reachability.
- **Trade-offs to articulate:** This approach trades fine-grained L7 policy and observability (no per-request tracing across clusters) for simplicity and lower blast radius; document the decision and revisit when L7 cross-cluster policy becomes a hard requirement.

---

### Q: Describe a situation where you had to design or respond to an EKS control plane throttling incident caused by excessive Kubernetes API server calls from a controller or operator. What was the root cause and how did you resolve it systemically?

**Model Answer:**

**Situation:** At a previous organization, after onboarding a third-party GitOps operator (Argo CD with ~400 Applications), we began seeing `API server 429` errors and degraded reconciliation across all controllers. CloudWatch showed `apiserver_request_total` spiking on LIST and WATCH verbs.

**Root cause diagnosis:**
- The operator's default configuration performed un-paginated LIST calls on Secrets and ConfigMaps cluster-wide on every reconcile cycle — O(n×m) call volume as Applications scaled.
- Multiple instances of the operator were running without leader election properly configured, causing duplicated watch streams.
- Identified via: API server audit logs filtered for `verb=list` and `resource=secrets`, correlated with operator pod logs; used `kubectl get --raw /metrics | grep apiserver_request_duration` to confirm latency impact.

**Immediate mitigation:**
- Scaled the operator down to a single replica to eliminate duplicate watches.
- Applied `--qps` and `--burst` flags to the operator's client-go configuration to enforce rate limiting.
- Added `resourceVersion` to LIST calls to enable watch-cache serving instead of hitting etcd directly.

**Systemic resolution:**
- Implemented API Priority and Fairness (APF) with a dedicated `PriorityLevelConfiguration` for the operator's service account, capping its concurrency share so runaway calls couldn't crowd out system controllers.
- Required all operators onboarded to the platform to pass a controller review checklist: paginated LIST calls, leader election, exponential backoff, and client-go rate limit configuration documented.
- Built a Prometheus alert on `apiserver_flowcontrol_rejected_requests_total` per FlowSchema to detect throttling proactively before user impact.
- Added a load test phase in the operator onboarding pipeline that simulates scale (1000 objects) and validates call rates stay within


---

## 🗓️ Added 2026-10-12 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-12 22:23 -->

### Q: How do you design an EKS strategy for managing and enforcing workload rightsizing continuously — ensuring CPU and memory requests accurately reflect actual consumption without requiring manual intervention?

**Model Answer:**

Rightsizing is a continuous process, not a one-time event. The strategy I apply combines VPA in recommendation-only mode with custom automation to avoid the eviction feedback loops VPA causes in `Auto` mode.

- **Data collection**: Deploy VPA with `updateMode: "Off"` cluster-wide; scrape `VerticalPodAutoscalerRecommendation` objects via a CronJob or controller that writes recommendations to a central store (e.g., DynamoDB or S3).
- **Guardrails on recommendations**: Apply floor/ceiling bounds per workload class — never let VPA recommend below a safe minimum or above a node's largest available instance size. Bound CPU requests to within ±30% of the p95 rolling 14-day window to prevent thrash.
- **Automated PR/change generation**: A GitOps reconciler (Argo CD + a custom controller) converts accepted recommendations into pull requests against the team's Helm values. Teams review and merge; no manual sizing archaeology needed.
- **Goldilocks**: Use Fairwinds Goldilocks as a lightweight alternative for teams not yet on GitOps — it surfaces VPA recommendations in a UI dashboard, accelerating human review cycles.
- **Namespace-level LimitRange coupling**: Enforce LimitRanges so any pod that sneaks in without requests gets capped at a safe default, preventing unbounded resource consumption while rightsizing catches up.
- **Feedback loop**: Track actual vs. requested CPU/memory via CloudWatch Container Insights or Prometheus over rolling 30-day windows; alert when divergence exceeds a threshold, triggering a re-recommendation cycle.
- **Behavioral angle**: Frame rightsizing to teams as a reliability *and* cost initiative — over-provisioned pods create false capacity confidence and hide memory leaks; under-provisioned ones cause OOMKills. Shared cost dashboards with per-team chargebacks accelerate adoption.

---

### Q: A production EKS cluster's Service Account token projections are expiring mid-flight for long-running batch jobs, causing authentication failures against the Kubernetes API and AWS services. How do you diagnose and permanently resolve this?

**Model Answer:**

This is a classic long-running workload vs. short-lived IRSA/projected token lifetime mismatch. Projected Service Account tokens have a default expiry of 1 hour (configurable at projection time), and IRSA STS tokens derived from them inherit a short TTL by default.

**Diagnosis:**
- Inspect the pod spec's `serviceAccountToken` projection volume — check the `expirationSeconds` field. Many defaults are 3600s (1 hour).
- Review API server audit logs for `401 Unauthorized` errors tied to specific service accounts and correlate timestamps with token age.
- For IRSA: check CloudTrail for `AssumeRoleWithWebIdentity` failures; the error message will indicate token expiry.
- Confirm whether the SDKs in the workload are refreshing credentials. AWS SDK v2 (Go, Python boto3 ≥ 1.17) auto-refreshes IRSA credentials by re-reading the projected token file — if the workload uses an older SDK pinned to an early credential snapshot, it will not refresh.

**Resolution:**
1. **Extend token expiry**: In the pod spec projection, set `expirationSeconds` to a value matching the job's expected max runtime (e.g., 86400 for 24h jobs). EKS supports up to 86400s.
2. **SDK upgrade**: Mandate AWS SDK versions that support IRSA credential file re-read. Pin minimum versions in your base image policy and enforce via admission webhook.
3. **Kubernetes API clients**: Ensure `client-go` is ≥ v0.21 — it supports automatic token refresh from the projected volume mount path.
4. **Sidecar token refresher**: For legacy workloads that cannot be updated, deploy a sidecar that periodically requests a new token via `TokenRequest` API and writes it to the shared volume mount location.
5. **Kyverno/OPA policy**: Enforce a minimum `expirationSeconds` floor (e.g., 7200) on all pods annotated with `eks.amazonaws.com/role-arn`, so batch jobs are never deployed with dangerously short token windows.
6. **Long-term**: For truly long-running jobs (ML training, multi-day ETL), architect a credential vending service backed by AWS Secrets Manager that issues short-lived tokens on demand rather than relying on a single projected token lifespan.

---

### Q: How do you design an EKS strategy for managing and enforcing safe, controlled rollout of custom controllers and operators — preventing a buggy operator from destabilising the cluster?

**Model Answer:**

Custom controllers and operators carry significant blast radius — a reconcile loop bug can hammer the API server, corrupt CRDs, or delete production resources. The strategy I enforce treats operator rollout with at least as much rigour as application rollouts.

- **Operator SDK / controller-runtime best practices**: Enforce rate-limited work queues (`RateLimitingQueue`) and exponential backoff on reconcile errors. Reject operator PRs that use unbounded `requeueAfter` intervals of zero — this creates tight loops under failure conditions.
- **Dry-run / audit mode first**: Every new operator version is first deployed with a feature flag that puts it in observation-only mode — it logs what it *would* do without mutating resources. This is reviewable before promotion.
- **Dedicated operator namespace with restricted RBAC**: Scope RBAC to the minimum required API groups. Use admission webhooks to reject `ClusterRole` grants to operators unless explicitly approved by the platform team.
- **Resource quota on operator namespace**: Constrain operator pod CPU/memory so a runaway reconcile loop cannot starve other system components.
- **API priority and fairness (APF) flow schemas**: Assign operators to a named `FlowSchema` with a dedicated `PriorityLevelConfiguration` (non-exempt tier) so that operator-generated API traffic is queued and shed before it reaches critical system priorities.
- **Canary rollout with dual-version coexistence**: Use `Deployment` with a single replica for new operator versions alongside the existing version — both watch the same CRD but the new one processes only resources carrying an opt-in annotation (`operator.example.com/canary: "true"`).
- **Circuit breaker via Argo Rollouts**: Wrap operator `Deployments` in Argo Rollouts with analysis templates that check API server request rate and error rate from the operator's service account. Auto-rollback if thresholds breach within 10 minutes.
- **CRD schema validation**: Enforce structural schemas with CEL validation rules on all CRDs so the operator cannot be handed malformed objects that trigger panic paths in reconcile logic.

---

### Q: Describe a situation where EKS node group scaling correctly added capacity, but newly provisioned nodes remained in a `NotReady` state for an extended period, preventing pods from scheduling. How did you diagnose and resolve it?

**Model Answer:**

I encountered this on a large regulated-environment cluster where new nodes joined but stayed `NotReady` for 8–12 minutes, causing autoscaler-driven scale-outs to be useless during traffic spikes.

**Diagnosis steps:**
- `kubectl describe node <new-node>` showed the node stuck on `KubeletNotReady: runtime network not ready: NetworkReady=false reason:NetworkPlugin is not ready for use` — pointing to the CNI, not kubelet itself.
- Checked `aws-node` DaemonSet pod on the new node: it was in `Init:0/1` — the `aws-vpc-cni-init` init container was hanging.
- `kubectl logs` on the init container showed it was waiting on `ipamd` to attach ENIs. Correlated with CloudWatch: the ENI attachment was being throttled by the EC2 `AttachNetworkInterface` API — we were hitting the per-region per-second limit because autoscaling fired 40 nodes simultaneously.
- Secondary finding: the `aws-node` DaemonSet had `WARM_ENI_TARGET=2` and `MINIMUM_IP_TARGET=30`, causing ipamd to aggressively pre-warm IPs on every new node simultaneously, amplifying EC2 API calls.

**Resolution:**
1. **Staggered scale-out


---

## 🗓️ Added 2026-10-13 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-13 20:30 -->

### Q: How do you design an EKS strategy for managing and enforcing network-level mutual TLS (mTLS) between services at scale, without pushing certificate management complexity onto individual application teams?

**Model Answer:**

- **Service mesh as the enforcement layer:** Deploy Istio or AWS App Mesh (or increasingly Cilium with mTLS) as a cluster-wide sidecar injection layer; mTLS is enforced transparently at the data plane, requiring zero application code changes.
- **PeerAuthentication and DestinationRules at scale:** Define a cluster-wide `PeerAuthentication` policy in `STRICT` mode via GitOps; namespace-level overrides are gated through admission webhooks (Kyverno or OPA) to prevent teams from silently opting out.
- **Certificate lifecycle managed by the mesh:** The mesh control plane (e.g., Istiod using SPIFFE/SPIRE) issues short-lived workload certificates automatically, rotated every 24 hours or less — no team touches TLS material directly.
- **Observability of mTLS posture:** Export Envoy telemetry to Prometheus; alert on any cleartext traffic (`connection_security_policy="none"`) detected in the mesh to catch misconfigured or legacy workloads.
- **Gradual rollout:** Use namespace-labelling with `PERMISSIVE` mode initially, then promote to `STRICT` after confirming all intra-namespace traffic is mesh-enrolled; track rollout status via a Grafana dashboard per namespace.
- **Key trade-off:** Sidecar overhead (CPU/memory per pod, latency) is the primary cost; for high-throughput, latency-sensitive services, evaluate ambient mesh mode (Istio 1.18+) which moves the proxy out of the pod entirely.

---

### Q: A production EKS cluster is running Fargate profiles for certain workloads, but engineers report that Fargate pods are intermittently failing to start, citing "no nodes available" despite the profile matching correctly. Walk through your diagnosis and resolution approach.

**Model Answer:**

Fargate pod scheduling failures have several distinct root causes that must be systematically eliminated:

1. **Profile selector mismatch:** Verify the pod's `namespace` and all `labels` exactly match a Fargate profile selector — Fargate matching is exact, not partial; a single missing label silently falls through to EC2 nodes or fails scheduling entirely.
2. **Fargate capacity exhaustion in specific AZs:** Fargate is regional but capacity is AZ-scoped; check if pods are pinned to a specific AZ via `topologySpreadConstraints` or `nodeAffinity` and that AZ is exhausted — remove AZ pinning or spread across AZs.
3. **IAM role misconfiguration:** The Fargate pod execution role must exist and have the correct trust policy for `eks-fargate-pods.amazonaws.com`; missing permissions block the Fargate node from joining the cluster entirely.
4. **Resource request ceiling:** Fargate maps CPU/memory requests to discrete vCPU/GB combinations; requests that don't fit a valid Fargate size tier cause scheduling failure — validate requests align to supported configurations.
5. **VPC subnet capacity:** Fargate provisions an ENI per pod in the specified subnets; if subnets are exhausted of IPs, pods queue indefinitely — add subnets to the profile or reclaim addresses.
6. **Control plane events:** `kubectl describe pod` and CloudWatch EKS control plane logs will surface the explicit scheduler rejection reason; always start there before assuming capacity issues.
7. **Resolution pattern:** Fix profile/IAM/subnet issues; implement a runbook with automated CloudWatch alarms on Fargate pod pending duration >5 minutes to catch recurrence.

---

### Q: How do you design an EKS strategy for managing and enforcing cluster-level disaster recovery — including backup, restore, and RTO/RPO targets — for stateful workloads running on EKS?

**Model Answer:**

- **Separate the DR problem by layer:** Control plane (EKS manages this — AWS SLA), cluster state (ETCD objects: Deployments, CRDs, RBAC, ConfigMaps), and persistent data (EBS/EFS/RDS volumes) each have distinct backup strategies.
- **Cluster state backup with Velero:** Deploy Velero with an S3 backend; schedule full cluster-state snapshots every hour and incremental every 15 minutes; store backups cross-region with S3 replication to support region-loss DR scenarios.
- **Persistent volume snapshots:** Use Velero's CSI snapshot integration to trigger EBS CSI snapshots atomically with etcd object backups, ensuring application state and Kubernetes metadata are consistent point-in-time.
- **RTO/RPO target design:** For RPO of 15 minutes and RTO of 1 hour, a warm standby cluster in a second region with pre-provisioned node groups, Velero restore automation scripted via Step Functions, and DNS failover via Route 53 health checks is sufficient.
- **CRD and operator state:** Custom resources and their backing CRD schemas must be restored before workloads; Velero restore ordering via hooks handles this, but validate with regular DR drills that CRD version compatibility is maintained.
- **Stateful application quiescing:** For databases on EKS (e.g., Redis, Kafka), use pre-backup hooks (Velero hook annotations) to flush state to disk before snapshot to prevent corrupt restores.
- **Regular restore testing:** Automate a monthly restore into a sandboxed VPC, run application smoke tests, and report RTO achieved vs. target — untested DR plans are not DR plans.

---

### Q: Describe a situation where EKS cluster networking performed correctly under normal load but exhibited cascading failures only during a large-scale deployment rollout. What caused it and how did you resolve it?

**Model Answer:**

During a fleet-wide rolling update of 200 Deployments triggered simultaneously by a CI/CD pipeline change, we observed a cascade: new pods were stuck in `ContainerCreating`, existing pods began failing readiness checks, and within minutes several services became unavailable despite healthy nodes.

**Root cause — IP address exhaustion race:** The VPC CNI pre-warms a pool of IPs per node (`WARM_IP_TARGET`), but the simultaneous pod churn from rolling updates across hundreds of Deployments caused the warm pool to drain faster than the CNI could provision new ENI secondary IPs from EC2. New pods couldn't obtain IPs, triggering `ContainerCreating` hangs. Simultaneously, pods awaiting IP assignment delayed readiness, causing traffic to route to terminating old pods past their `terminationGracePeriodSeconds`, producing 502s at the load balancer.

**Immediate mitigation:** Paused the CI/CD rollout pipeline, increased `MINIMUM_IP_TARGET` and `WARM_IP_TARGET` on the `aws-node` DaemonSet to maintain a larger pre-warmed pool, and manually recycled CNI pods on the most-affected nodes to force ENI re-attachment.

**Structural fix:** Implemented rollout pipelining in the CI/CD system — no more than 20 Deployments updating concurrently; enforced via a Tekton pipeline with a semaphore. Migrated high-churn namespaces to prefix delegation mode (each ENI provides 16x more IPs via /28 prefixes), eliminating the warm pool bottleneck entirely.

**Process improvement:** Added a CloudWatch alarm on `awscni_assigned_ip_addresses / awscni_total_ip_addresses > 85%` per node to catch IP pressure before it becomes an outage, and integrated a pre-rollout capacity check into the deployment pipeline.


---

## 🗓️ Added 2026-10-14 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-14 19:10 -->

### Q: How do you design an EKS strategy for managing and enforcing zero-downtime certificate rotation for cluster-internal PKI — including the Kubernetes CA, etcd CA, and service-account signing keys?

**Key points an interviewer wants to hear:**

- **Scope the problem clearly**: EKS manages the control-plane CA (Kubernetes API server, etcd) — you cannot rotate those directly; you must plan around what AWS exposes vs. what you own (IRSA signing keys, admission webhook TLS, ingress TLS, mTLS leaf certs).
- **AWS-managed control plane**: EKS rotates its internal CA automatically on major version upgrades; understand that a CA rotation effectively invalidates all existing kubeconfigs and node bootstrap credentials, requiring coordinated node group replacement.
- **Workload-facing certs**: Deploy `cert-manager` with short-lived (~24h) certificates backed by an intermediate CA stored in ACM Private CA or Vault. Automate rotation via `CertificateRequest` controllers; never rely on manual renewal.
- **IRSA signing key rotation**: Coordinate with AWS support for OIDC provider key rotation; pre-stage the new public key in the JWKS endpoint before the old key expires so in-flight token validation doesn't break.
- **Admission webhook TLS**: Use `cert-manager`'s `Certificate` resource with `caBundle` injection via the `cert-manager.io/inject-ca-from` annotation so webhook configurations are automatically updated without rolling restarts of the API server.
- **Observability**: Alert on `NotAfter` within 30/7/1-day thresholds using Prometheus `x509_cert_expiry` exporter; treat any cert expiring within 7 days as a P1 incident.
- **Runbook and DR**: Maintain a tested runbook for emergency CA rotation including node group blue/green replacement, client certificate reissuance order, and rollback criteria.

---

### Q: A production EKS cluster's AWS VPC CNI is configured in prefix delegation mode, but pods on certain nodes are intermittently failing to reach endpoints outside the node's subnet. How do you diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **Understand prefix delegation**: In prefix delegation mode, the VPC CNI assigns a `/28` prefix per ENI slot rather than individual IPs, increasing pod density — but this introduces distinct failure modes around routing and ARP.
- **First check**: Confirm `ENABLE_PREFIX_DELEGATION=true` and `WARM_PREFIX_TARGET` are correctly set on the `aws-node` DaemonSet; misconfigured warm targets cause ENI attachment/detachment churn that can leave stale routes.
- **Routing table inspection**: `ip route show` and `ip rule show` on the affected node — VPC CNI uses policy-based routing per ENI; a prefix assignment that spans multiple ENIs can have asymmetric return-path routing if secondary ENI routes are not installed correctly.
- **ARP/neighbor table**: Check `ip neigh` for stale or incomplete entries. Prefix-delegated `/28` blocks mean the node must ARP-respond for 16 addresses; if the kernel `arp_ignore` or `rp_filter` sysctl is non-default (e.g., set by a DaemonSet), this breaks.
- **MTU mismatch**: Prefix delegation doesn't change MTU, but verify pods are not using a larger MTU than the ENI allows (default 9001 for jumbo frames in VPC, 1500 otherwise); misconfigured CNI config maps can leave pods with wrong MTU.
- **Node-level isolation**: Cordon and drain the affected node, force ENI detach/reattach by recycling the node, and confirm the issue follows the node or the workload.
- **Resolution path**: Pin `MINIMUM_IP_TARGET` and `WARM_IP_TARGET` to avoid thrashing; upgrade `amazon-vpc-cni` to a patched version if a known bug is present; and use VPC Flow Logs filtered to the affected prefix range to confirm whether traffic is leaving the node at all.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level chaos engineering — including controlled fault injection into networking, resource pressure, and dependency failures — without compromising cluster stability?

**Key points an interviewer wants to hear:**

- **Separate blast radius by design**: Run chaos experiments in isolated namespaces or dedicated node groups with taints/tolerations and network policies that prevent experiment traffic from leaking to production workloads.
- **Tooling selection**: AWS Fault Injection Simulator (FIS) integrates with EKS for node termination, CPU/memory stress, and network latency via SSM agents on nodes; complement with `chaos-mesh` or `litmus` for pod-level and network-level fault injection inside the cluster.
- **Experiment lifecycle governance**: Treat chaos experiments as code — stored in Git, peer-reviewed, with pre-defined steady-state hypotheses (SLO/SLI baselines) and automated abort conditions triggered by CloudWatch alarms or Prometheus rules.
- **Progressive scope**: Start with single-pod fault injection in staging, graduate to AZ-level failure simulation in production during low-traffic windows, and gate progression on demonstrated resilience at each level.
- **Network fault injection**: Use `chaos-mesh` `NetworkChaos` to simulate partition, packet loss, and latency between specific label-selected pods — validate that circuit breakers, retries, and timeouts behave as designed.
- **Resource pressure tests**: Inject CPU throttling and memory pressure via `StressChaos` to validate HPA/VPA responses and OOMKill recovery paths without triggering cluster-wide cascades.
- **Observability requirement**: Chaos experiments must be correlated in your observability platform (traces, logs, metrics) with experiment start/end markers so post-analysis is unambiguous. Integrate with Grafana annotations.
- **Behavioral signal to leadership**: Chaos engineering should produce a quarterly resilience report showing which failure modes are mitigated, which require remediation, and what the acceptable risk posture is — connecting technical practice to business continuity objectives.

---

### Q: Describe a situation where an EKS multi-cluster federation or fleet management approach you designed failed to meet operational expectations, and what you changed as a result.

**Key points an interviewer wants to hear:**

- **Set the scene honestly**: Describe a real architectural gap — for example, adopting Kubernetes Federation v2 (KubeFed) or a GitOps-based fleet model (Flux + Cluster API) that worked in theory but created operational overhead at scale, such as propagation lag, reconciliation conflicts, or insufficient per-cluster customisation support.
- **Specific failure mode**: E.g., KubeFed's federated type propagation caused a misconfigured `FederatedDeployment` template to silently roll out a broken replica count to 12 clusters simultaneously before anyone noticed, because there was no per-cluster diff visibility or staged rollout gate.
- **Root cause**: The federation layer abstracted away cluster-level state in a way that broke the GitOps single-source-of-truth contract — operators couldn't easily answer "what is actually running in cluster X right now?"
- **What changed**: Moved to a hub-and-spoke GitOps model using ArgoCD ApplicationSets with cluster generators. Each cluster had its own directory in Git, diffs were visible per-cluster, and progressive rollout was enforced by wave annotations — centralised control without a federation control plane.
- **Tradeoffs acknowledged**: The new model increased Git repository size and required disciplined directory structure conventions, but it eliminated the propagation opacity and gave SREs a clear blast radius per change.
- **Process change**: Introduced a "fleet change review" process where any change touching >3 clusters required a staged rollout plan reviewed by two senior engineers before merge.
- **Lesson**: Federation and fleet management tools solve a real problem but must be evaluated against operational visibility requirements, not just technical capability — the ability to answer "what changed, where, and when" is non-negotiable at scale.


---

## 🗓️ Added 2026-10-15 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-15 18:52 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level eBPF-based observability — including network flow visibility, syscall tracing, and security event detection — without introducing prohibitive overhead or kernel compatibility risk?

**Model Answer:**

- **Tooling selection**: Deploy Cilium or Pixie for eBPF-based network flow visibility and Tetragon or Falco (eBPF driver) for syscall-level security event detection; choose based on kernel version support (≥4.14 for basic eBPF, ≥5.x for BTF/CO-RE portability).
- **Kernel compatibility guardrails**: Enforce AMI selection via Karpenter `NodePool` constraints or managed node group launch templates to guarantee a BTF-enabled kernel; validate compatibility in CI using `bpftool feature` checks before AMI promotion.
- **Overhead management**: Scope tracing selectively — enable per-namespace or per-workload eBPF programs via Tetragon `TracingPolicy` CRDs rather than cluster-wide capture; establish CPU/memory budgets for eBPF programs and alert on `bpf_prog_run` latency spikes via node-level Prometheus exporters.
- **Data pipeline**: Stream Tetragon/Falco events to Kinesis Data Firehose → S3 + OpenSearch for retention and alerting; avoid storing raw syscall traces in-cluster to prevent etcd or local disk pressure.
- **Security policy feedback loop**: Use eBPF-derived network flow data (Hubble/Cilium) to auto-generate Kubernetes `NetworkPolicy` or Cilium `CiliumNetworkPolicy` via network policy recommender tooling, closing the gap between observed and enforced behaviour.
- **Upgrade risk**: Pin eBPF tool versions to cluster Kubernetes versions in a compatibility matrix; test eBPF program reload behaviour during node drains to avoid dropped events during rolling upgrades.
- **Behavioral framing**: Position eBPF observability as a security and reliability investment, quantifying value through mean-time-to-detect (MTTD) reduction for anomalous lateral movement events.

---

### Q: A production EKS cluster's pod-to-pod gRPC streaming calls are experiencing intermittent half-open connection hangs lasting several minutes, but TCP health checks to the same pods pass cleanly. How do you diagnose and resolve this?

**Model Answer:**

The core issue is that gRPC multiplexes streams over a single long-lived HTTP/2 connection; TCP-level health checks bypass HTTP/2 stream state entirely, so they appear healthy even when the connection is effectively dead.

- **Distinguish TCP vs. HTTP/2 health**: Switch readiness and liveness probes to gRPC health protocol (`grpc_health_v1`) using `grpc-health-probe` or Kubernetes native `grpc` probe (≥1.24); this surfaces half-open HTTP/2 connections that TCP probes miss.
- **Identify the stale connection source**: Use `ss -tnp` and `netstat` on affected pods combined with `wireshark`/`tcpdump` packet captures filtered on RST or GOAWAY frames; correlate with AWS NLB or ALB idle timeout settings (default 60 s for NLB, 60 s for ALB) against gRPC keepalive intervals.
- **Keepalive misconfiguration**: Enforce gRPC client-side `keepalive_time` and `keepalive_timeout` parameters to be shorter than any intermediary idle timeout (load balancer, NAT gateway); also configure server-side `KEEPALIVE_PERMIT_WITHOUT_CALLS`.
- **Load balancer layer**: For NLB passthrough, enable TCP keepalives at the OS level (`tcp_keepalive_time`, `tcp_keepalive_intvl`) via init container `sysctl` or node-level tuning; for ALB (which terminates HTTP/2), verify that ALB target group protocol is HTTP/2 and that the idle timeout is set higher than the longest expected stream duration.
- **Service mesh interaction**: If Envoy/Istio is in the path, validate that `upstream_http2.max_requests` and `connection_manager` idle timeouts align; Envoy's default `max_requests_per_connection` of 0 (unlimited) can cause persistent connections that age past NAT entry expiry.
- **Remediation**: Set explicit gRPC keepalive parameters in application code or service mesh configuration, align all timeout layers, and add HTTP/2 PING-based keepalive at the Envoy sidecar level; validate with load testing that no streams hang beyond 30 s under idle conditions.

---

### Q: How do you design an EKS strategy for managing and enforcing safe, progressive rollout of cluster-wide infrastructure changes — such as CNI upgrades, CoreDNS version bumps, or kube-proxy updates — across a large fleet of clusters with minimal blast radius?

**Model Answer:**

- **Fleet segmentation into rings**: Organise clusters into promotion rings (dev → canary prod → regional prod waves) using cluster metadata tags in a fleet management plane (e.g., Argo CD ApplicationSets with cluster generators, or Fleet Manager); no change reaches ring N+1 without explicit promotion gate.
- **Change packaging**: Wrap CNI, CoreDNS, and kube-proxy upgrades as versioned, tested Helm chart releases or Terraform module versions; pin all add-on versions in IaC to prevent drift, and use EKS managed add-on API where available for AWS-owned components.
- **Automated pre-flight validation**: Before applying to any cluster, run a pre-flight job: verify node kernel compatibility (e.g., CNI prefix delegation kernel reqs), check PodDisruptionBudget compliance, and validate existing add-on health; block promotion on any failure.
- **Canary node group pattern**: For CNI upgrades specifically, introduce a canary node group running the new CNI version, schedule a representative subset of workloads onto it, and validate DNS resolution, network policy enforcement, and pod-to-pod latency before draining and re-provisioning remaining node groups.
- **Observability gates**: Define SLO-based promotion gates — e.g., DNS error rate < 0.1%, pod startup latency P99 < 30 s — measured over a soak period (30–60 min minimum); automated pipeline blocks ring promotion if gates fail.
- **Rollback automation**: Store the previous add-on version in parameter store per cluster; a single pipeline trigger re-applies the prior version via `eksctl update addon` or Helm rollback; test rollback paths in staging before any production change.
- **Behavioral framing**: Present this as a platform reliability investment, citing that the majority of Kubernetes production incidents trace to infrastructure component upgrades; quantify risk reduction through mean-time-to-rollback metrics.

---

### Q: Describe a situation where you had to diagnose and resolve an EKS cluster where pod scheduling latency increased dramatically after cluster growth, and the root cause was not resource exhaustion but a Kubernetes scheduler or filter plugin performance issue.

**Model Answer:**

In a large-scale cluster that had grown to ~2,000 nodes and ~18,000 pods, engineers reported that new pods were sitting `Pending` for 30–90 seconds despite ample node capacity. The initial assumption was resource fragmentation, but node utilisation metrics showed headroom.

- **Isolating the scheduler**: Enabled scheduler verbose logging (`--v=4`) and captured `scheduler_scheduling_duration_seconds` histogram from the scheduler's `/metrics` endpoint; the P99 scheduling latency had grown from sub-second to 60+ seconds, concentrated in the `Filter` phase.
- **Plugin profiling**: Used `scheduler_framework_extension_point_duration_seconds` by plugin label to identify that a custom admission webhook-backed scheduler plugin was making a synchronous HTTP call to an external policy service on every scheduling attempt; at 18,000 pods, the plugin was serialising filter decisions across all nodes.
- **Root cause**: The custom plugin lacked result caching and was not respecting the scheduler's concurrency model; it was effectively turning an O(nodes) parallel filter pass into a sequential external RPC fan-out, consuming all scheduler goroutines.
- **Remediation**: Introduced an in-process TTL cache (30 s) for policy decisions keyed on pod label hash; moved the policy evaluation to a pre-filter step that ran once per pod rather than once per node per pod; reduced average scheduling latency to under


---

## 🗓️ Added 2026-10-16 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-16 18:36 -->

### Q: How do you design an EKS strategy for managing and enforcing IRSA (IAM Roles for Service Accounts) at scale across hundreds of microservices, including drift detection and least-privilege enforcement?

**Model Answer:**

At scale, IRSA sprawl becomes a governance problem as teams create overly permissive roles or duplicate them inconsistently. The strategy layers automation, policy, and observability:

- **Terraform/CDK module standardization:** Provide a blessed internal module that generates the OIDC trust policy, IAM role, and ServiceAccount annotation together, preventing manual drift between the three components.
- **Least-privilege generation:** Integrate IAM Access Analyzer policy generation into CI pipelines — run workloads in a staging environment, capture CloudTrail, and synthesize a minimal policy before promotion to production.
- **Drift detection:** Schedule a nightly Lambda or Step Functions job that compares live IAM role policies against the IaC state stored in S3/Terraform state; alert via SNS when out-of-band changes are detected.
- **Admission control:** Use Kyverno or OPA/Gatekeeper to enforce that every ServiceAccount referencing an IRSA annotation must have a corresponding approved IAM role ARN in an allow-list ConfigMap, blocking unapproved associations at deploy time.
- **CloudTrail → GuardDuty + Athena:** Enable GuardDuty EKS Runtime Monitoring and query Athena for any IRSA-assumed role performing actions outside its declared service boundary, triggering automated revocation via a Lambda remediation function.
- **Role-per-workload policy:** Enforce via policy-as-code that no IAM role is shared across more than one Kubernetes ServiceAccount, preventing lateral movement if a workload is compromised.

---

### Q: A production EKS cluster's CoreDNS pods are healthy, but a subset of application pods are experiencing 5–30 second DNS resolution delays intermittently. How do you systematically diagnose and resolve this?

**Model Answer:**

DNS delays of this pattern in EKS almost always trace to one of a small set of root causes — conntrack table exhaustion, UDP race conditions with iptables DNAT, or CoreDNS autoscaling lag.

**Diagnosis steps:**
1. **Confirm scope:** Use `kubectl exec` + `dig` with timing from affected pods; correlate affected nodes — if delays are node-local, the problem is on the node, not CoreDNS itself.
2. **conntrack exhaustion:** Run `conntrack -S` on the affected node and check `/proc/sys/net/netfilter/nf_conntrack_count` vs `nf_conntrack_max`. Exhaustion causes silent UDP drops, producing 5-second timeouts.
3. **UDP DNAT race (5-second timeout):** The classic EKS iptables DNAT race — two simultaneous DNS queries from the same pod get conntrack-tracked identically, one is dropped. Confirm by enabling `dmesg | grep conntrack` drops.
4. **ndots misconfiguration:** Check pod `resolv.conf`; high `ndots:5` causes up to 8 sequential search-domain queries per lookup. Reduce to `ndots:2` in pod spec or CoreDNS config.

**Resolutions:**
- Enable NodeLocal DNSCache (node-level DNS caching agent), which bypasses iptables DNAT entirely for DNS traffic, eliminating the conntrack race.
- Tune `nf_conntrack_max` via a DaemonSet-applied sysctl if NodeLocal DNS cannot be deployed immediately.
- Configure CoreDNS `autopath` plugin to short-circuit search domain expansion.
- Scale CoreDNS horizontally with `DNSAutoscaler` and add pod anti-affinity to spread replicas across AZs and nodes.

---

### Q: How do you design an EKS strategy for managing and enforcing secure, auditable, just-in-time (JIT) privileged access to cluster nodes and the Kubernetes API for operators, SREs, and incident responders?

**Model Answer:**

Permanent privileged access to EKS nodes and the API is a significant blast radius risk. A JIT model eliminates standing access while preserving incident response speed:

- **Kubernetes API access — JIT RBAC via AWS IAM Identity Center:** Map IAM Identity Center permission sets to EKS `aws-auth` ConfigMap (or access entries in the newer API) with time-bounded role assumptions. Use a lightweight approval bot (Slack → Lambda → IAM Identity Center) to grant a ClusterRole binding that expires after a TTL.
- **Node access — SSM Session Manager over EC2 Instance Connect:** Remove all SSH keypairs from nodes and block port 22 at the security group level. SREs open sessions via `aws ssm start-session`, which is fully CloudTrail-audited; no bastion host required.
- **Privileged namespace access:** Use Kyverno to enforce that `ClusterRoleBindings` granting `cluster-admin` or wildcard verbs require an annotation referencing a JIRA/ServiceNow ticket, allowing audit correlation.
- **Break-glass procedure:** Maintain a sealed break-glass IAM role in AWS Secrets Manager; access requires two-person authorization (SCP-enforced MFA + peer approval Lambda). All break-glass usage triggers a PagerDuty P1 and Slack alert.
- **Audit pipeline:** Stream EKS audit logs (API server) + CloudTrail + SSM session logs into a single S3 bucket → Athena, with a Grafana dashboard for privileged-access events, reviewed in weekly security reviews.
- **Periodic access reviews:** Use AWS IAM Access Analyzer and a weekly Lambda that lists all active `ClusterRoleBindings` and sends a digest to team leads for attestation, with auto-revocation after 14 days without re-attestation.

---

### Q: Describe a situation where EKS cluster upgrades caused unexpected application-level breakage that infrastructure tests did not catch, and how you evolved your upgrade validation strategy as a result.

**Model Answer:**

**Situation:** During an upgrade from EKS 1.23 to 1.24, the `dockershim` removal caused all workloads relying on Docker socket bind-mounts (`/var/run/docker.sock`) for log shipping sidecars to silently fail — the sidecar started but produced no output. Infrastructure-level smoke tests (node readiness, kube-system pod health, ingress reachability) all passed, and the issue only surfaced when an on-call engineer noticed log gaps in Splunk 40 minutes after cutover.

**Root cause:** The team's pre-upgrade checklist validated Kubernetes API compatibility and add-on versions but had no layer that validated application-level assumptions about the container runtime interface.

**Evolved upgrade validation strategy:**

- **Pre-upgrade static analysis:** Added a CI gate using `pluto` and a custom OPA policy that scans all workload manifests for deprecated APIs *and* known runtime-sensitive patterns (socket mounts, privileged containers, host PID) before the upgrade is approved.
- **Synthetic end-to-end tests per team:** Onboarded each platform tenant to provide a "golden path" test suite (HTTP smoke tests, log emission checks, metric emission checks) executed against a canary node group running the new Kubernetes version before the full rollout.
- **Shadow upgrade environment:** Stood up a dedicated "upgrade staging" cluster that mirrors production workloads weekly, where upgrade candidates are applied first; observed for 48 hours using automated log-volume and error-rate anomaly detection.
- **Progressive node group rollout with automated halt:** Used Karpenter NodePool labels to route 5% of pods to new-version nodes; a Datadog monitor watching per-node error rates triggers an automatic cordon of new nodes if the error rate exceeds a threshold.
- **Post-upgrade runbook baked into ADR:** Documented the incident as an Architecture Decision Record, embedding the log-emission validation step as a required checklist item in the upgrade runbook, enforced via a PR template check.


---

## 🗓️ Added 2026-10-17 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-17 17:45 -->

### Q: How do you design an EKS strategy for managing and enforcing cluster-level Pod Security Standards (PSS) migration from PodSecurityPolicy (PSP) — including audit, enforcement sequencing, and rollback safety?

**Model Answer:**

PSP was removed in Kubernetes 1.25, so migration must be deliberate and phased. The strategy:

- **Audit first:** Enable PSS in `audit` mode cluster-wide using the `pod-security.kubernetes.io/audit` namespace label before any enforcement, then pipe API server audit logs to CloudWatch or S3 and parse for policy violations per namespace.
- **Profile mapping:** Map existing PSPs to equivalent PSS profiles (`privileged`, `baseline`, `restricted`) per namespace; most application namespaces should target `baseline` or `restricted`, with `privileged` reserved only for system namespaces (e.g., `kube-system`, CNI, monitoring agents).
- **Namespace-by-namespace rollout:** Move namespaces through `warn` → `audit` → `enforce` sequentially, starting with low-risk non-production namespaces; gate each phase on zero new audit violations over a rolling window (e.g., 72 hours).
- **Kyverno/OPA bridge period:** For gaps PSS cannot cover (e.g., fine-grained volume type restrictions), implement supplemental Kyverno policies running in `audit` mode in parallel, promoting to `enforce` only after PSS enforcement is stable.
- **Rollback safety:** PSS enforcement is label-driven, so rollback is as simple as removing or downgrading the namespace label — no admission webhook CRD deletion required, making it operationally safe.
- **Operator and controller awareness:** Validate that all controllers (Helm operators, Argo CD sync jobs, Karpenter) have their own service namespaces labelled `privileged` where required to prevent reconciliation breakage during cutover.

---

### Q: A production EKS cluster's Karpenter NodePool is correctly provisioning nodes, but newly launched nodes are being immediately cordoned and drained by Karpenter within seconds before any pods schedule onto them. What is your diagnostic and remediation approach?

**Model Answer:**

This symptom — provision → cordon → drain loop — almost always points to one of a small set of root causes:

- **Immediate health check failure:** Check Karpenter controller logs (`k logs -n karpenter deploy/karpenter`) for `termination` events; look for `node not ready timeout` — if the node fails to reach `Ready` within Karpenter's `terminationGracePeriod`, it is proactively terminated. The real failure is in node bootstrap, not Karpenter logic.
- **User-data / bootstrap failure:** Inspect EC2 instance console output or SSM Session Manager on the launching instance; common causes include misconfigured `--kubelet-extra-args`, incorrect cluster endpoint in the launch template, or IMDSv2 hop-limit set to 1 blocking the VPC CNI from fetching instance metadata.
- **NodePool disruption budget misconfiguration:** A `disruption` budget set too aggressively (e.g., `maxUnavailable: 0%`) combined with a consolidation loop can immediately trigger drain of newly empty nodes if Karpenter misidentifies them as consolidation candidates before pods land.
- **Spot interruption false trigger:** If using Spot with the Node Termination Handler also installed, verify there is no duplicate interruption-notice processing — NTH and Karpenter's native interruption handling should not both be active simultaneously.
- **Remediation:** Set `--node-not-ready-taint-timeout` and `terminationGracePeriod` to values that allow full bootstrap time (typically 5–10 min for AL2, longer for Bottlerocket with pull-heavy images), and temporarily set disruption to `WhenEmpty` with a `consolidateAfter: 30s` floor. Once bootstrap succeeds consistently, restore tighter settings.

---

### Q: How do you design an EKS strategy for managing and enforcing safe multi-cluster GitOps — including preventing config drift, managing fleet-wide rollout ordering, and handling partial sync failures across hundreds of clusters?

**Model Answer:**

At scale, naive multi-cluster GitOps devolves into undetected drift and blast-radius incidents. The architecture:

- **Hub-spoke Argo CD topology:** A centralised Argo CD control plane (or a small set of regional hubs) manages `ApplicationSet` resources that template per-cluster `Application` objects; clusters are registered as Argo CD destinations using IRSA-scoped kubeconfig secrets, never static credentials.
- **Progressive delivery rings:** Cluster fleet is divided into rings (canary → regional-staging → production-wave-1 → production-wave-n) defined by cluster labels. `ApplicationSet` generators use label selectors per ring; promotion between rings is gated by health checks and automated smoke tests, enforced via Argo CD `syncPolicy.automated.prune: false` on outer rings until explicit promotion is triggered.
- **Drift detection without auto-remediation on production:** Production clusters run Argo CD in `SyncPolicy: manual` mode with `selfHeal: false`; drift is surfaced as alerts (PagerDuty/Slack) rather than silently auto-remediated, preventing runaway sync storms from a bad commit.
- **Partial sync failure handling:** Argo CD `sync waves` and `sync phases` ensure dependency ordering within a cluster; across clusters, a promotion pipeline (Argo Workflows or GitHub Actions) polls `Application` health status via the Argo CD API before advancing the ring, treating any `Degraded` or `OutOfSync` cluster as a rollout gate.
- **Config drift audit:** A separate read-only `ApplicationSet` in `diff-only` mode runs nightly and posts drift reports to a centralised S3 bucket and a Slack digest, providing compliance evidence without touching cluster state.
- **Secret management:** Cluster secrets are never stored in Git; External Secrets Operator syncs from AWS Secrets Manager per cluster, with Argo CD treating ESO `ExternalSecret` objects as the source of truth and monitoring their `Ready` condition as a health check.

---

### Q: Describe a situation where you had to diagnose and resolve an EKS upgrade failure mid-control-plane — where the API server version had been updated but managed node groups were left on the prior Kubernetes version, causing workload instability.

**Model Answer:**

This is a realistic failure mode when an automated upgrade pipeline succeeds on the control plane step but fails silently on the data plane step.

- **Symptoms observed:** After a control plane upgrade from 1.27 → 1.28, several workloads began seeing admission webhook timeouts and `kubectl` commands intermittently returned version skew warnings; some DaemonSet pods entered `CrashLoopBackOff` because their init containers relied on a `downwardAPI` field behaviour that changed between versions.
- **Root cause:** Managed node groups were still on 1.27 kubelet; Kubernetes supports N-2 version skew between kubelet and API server, but certain admission and scheduling features active on the 1.28 API server were generating node-side errors when kubelets reported capabilities the API server no longer handled the same way. Additionally, the AWS VPC CNI version pinned in the node group launch template was incompatible with the 1.28 control plane's updated CNI spec negotiation.
- **Immediate mitigation:** Cordoned all 1.27 nodes to prevent new pod scheduling; new pods were queued until node group upgrade could be safely initiated.
- **Remediation sequencing:** Upgraded the VPC CNI add-on first (via `eksctl addon upgrade`), then initiated a rolling node group upgrade using the EKS managed node group update API with `--force` suppressed to respect PDBs; validated each node batch's kubelet version before proceeding.
- **Post-incident controls added:** The upgrade pipeline was extended with a pre-flight check that blocks control plane upgrade unless a matching node group upgrade can be scheduled within the same maintenance window, and a post-upgrade canary check validates version skew across all nodes using `kubectl get nodes -o json | jq` before marking the upgrade complete.
- **Architectural lesson:** Treat EKS upgrades as a two-phase atomic operation — control plane and data plane must be sequenced within the same automated workflow with hard gates, never as independent pipeline stages.


---

## 🗓️ Added 2026-10-18 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-18 17:48 -->

### Q: How do you design an EKS strategy for managing and enforcing safe, automated EKS version upgrades across a large fleet of clusters with minimal toil and blast radius?

**Model Answer:**

The core challenge is balancing automation speed with safety gates across potentially hundreds of clusters. My strategy:

- **Tiered promotion pipeline**: Clusters are grouped into rings — sandbox → dev → staging → canary-prod → prod. Upgrades are promoted automatically only when health gates pass at each ring (error rate, latency p99, node readiness SLOs).
- **Control plane first, then data plane**: EKS control plane upgrade is applied via Terraform/CDK or the EKS API. Data plane upgrades (managed node groups or Karpenter) follow separately, with rolling node replacement respecting PDBs.
- **Pre-upgrade validation**: Run `kubectl convert` + `pluto` or `kubent` to catch deprecated API usage. Validate all add-on versions (VPC CNI, CoreDNS, kube-proxy, EBS CSI) against the target Kubernetes version compatibility matrix.
- **Automated canary health checks**: Post-upgrade, run synthetic workload tests and check Prometheus golden signals for 30–60 minutes before proceeding to the next ring.
- **Rollback posture**: EKS control plane upgrades are one-way, so rollback means traffic failover to a blue cluster. Data plane rollback uses launch template version pinning to re-provision old AMIs.
- **Add-on version management**: Use EKS Managed Add-ons with version pinning in IaC; automate add-on version bumps as a separate PR after the Kubernetes version upgrade completes.
- **Toil reduction**: Centralised upgrade orchestration via Step Functions or Argo Workflows, with Slack notifications and manual approval gates only at the prod-ring boundary.

---

### Q: A production EKS cluster is running fine, but after enabling AWS VPC CNI network policy enforcement (via the `aws-network-policy-agent`), roughly 15% of pod-to-pod traffic is being silently dropped. How do you diagnose and resolve this?

**Model Answer:**

Silent drops with the network policy agent almost always indicate policy misconfiguration or conntrack table issues rather than outright rejection. Diagnosis path:

1. **Confirm drop source**: Check `aws-network-policy-agent` pod logs for `DENY` events. Also inspect eBPF-based drop counters via `bpftool prog show` or CloudWatch Container Insights for `network_policy_dropped_packets` metric.
2. **Policy gap analysis**: Run `kubectl get networkpolicy -A` and map ingress/egress rules against the 15% failing flows. Common miss: default-deny namespaces where new services weren't added to allow-lists, or missing egress rules for DNS (UDP/TCP 53 to CoreDNS).
3. **Check `aws-node` DaemonSet version**: Network policy enforcement requires VPC CNI ≥ 1.14. If the version was upgraded but the `ENABLE_NETWORK_POLICY` env var isn't set on `aws-node`, the agent runs but policies aren't enforced consistently.
4. **Conntrack exhaustion**: High-throughput clusters can exhaust the kernel's `nf_conntrack_max`. Check `nf_conntrack_count` vs `nf_conntrack_max` via node-level metrics; if saturated, tune via DaemonSet-level sysctl or use node-level tuning via a privileged init container.
5. **Pod label mismatch**: Verify that `podSelector` labels in NetworkPolicy objects exactly match the running pod labels — a common error after label refactors.
6. **Resolution**: Fix missing policies, add DNS egress rules, upgrade CNI if needed, and tune conntrack. Use a policy simulation tool (e.g., `network-policy-api` conformance tests) before re-enabling in prod.
7. **Preventive**: Integrate policy linting (e.g., `np-guard`) into CI so policy changes are validated against a known pod topology before merge.

---

### Q: How do you design an EKS strategy for managing and enforcing stateful workload high availability — including databases, queues, and caches — running inside Kubernetes across multi-AZ topologies?

**Model Answer:**

Running stateful workloads in EKS is viable but requires deliberate HA design at every layer:

- **Pod topology spread**: Use `topologySpreadConstraints` with `topologyKey: topology.kubernetes.io/zone` and `whenUnsatisfiable: DoNotSchedule` to enforce AZ distribution of StatefulSet replicas. Combine with `podAntiAffinity` for same-node avoidance.
- **Persistent volume strategy**: Use EBS with EBS CSI and `WaitForFirstConsumer` volume binding mode so PVs are provisioned in the same AZ as the scheduled pod. For cross-AZ workloads, use EFS (NFS) or object storage offload instead of block storage.
- **StatefulSet update safety**: Set `maxUnavailable: 1` and use `OnDelete` update strategy for databases where ordered, manual failover is safer than automated rolling restart.
- **Headless services + DNS**: Use headless Services (`clusterIP: None`) so pods get stable DNS names (`pod-0.svc.namespace.svc.cluster.local`), enabling clients to target specific replicas for leader/follower routing.
- **Operator-managed HA**: Prefer operators (e.g., CrunchyData PGO for Postgres, Strimzi for Kafka, Redis Operator) that encode HA logic — leader election, replica promotion, backup — rather than hand-rolling StatefulSets.
- **Backup and restore**: Integrate Velero with CSI volume snapshots and S3 for scheduled backups. Test restore runbooks quarterly.
- **PodDisruptionBudgets**: Enforce `minAvailable: quorum-size` so node drains during upgrades don't break consensus (e.g., `minAvailable: 2` for a 3-node etcd-backed store).
- **Observability**: Export replication lag, WAL size, leader election events to Prometheus; alert on split-brain risk metrics, not just pod health.

---

### Q: Describe a situation where you had to design or respond to a cascading IAM permission failure that took down multiple EKS workloads simultaneously, and what architectural changes you made to prevent recurrence.

**Model Answer:**

**Situation**: A central IAM role used by multiple service accounts via IRSA was inadvertently modified during a Terraform refactor — a `Condition` key in the trust policy was changed, breaking the OIDC sub-claim match. This silently invalidated token assumption for 40+ service accounts across 6 namespaces simultaneously, causing workloads that depended on S3, SQS, and DynamoDB access to fail with `AccessDenied` errors within seconds of token refresh cycles.

**Immediate response**:
- Identified the root cause via CloudTrail — `AssumeRoleWithWebIdentity` calls were returning `AccessDenied` with `InvalidIdentityToken`.
- Rolled back the Terraform change restoring the trust policy `Condition` block, which restored access within one token refresh cycle (~15 minutes for cached credentials).
- Force-restarted affected pods to flush stale credential cache from the SDK.

**Architectural changes made**:
- **IRSA role per service account, not shared roles**: Enforced via OPA/Gatekeeper policy that denied ServiceAccount annotations pointing to roles trusted by more than one namespace/SA combination. This eliminated the blast radius of a single role change.
- **Trust policy change detection**: Added a CloudTrail EventBridge rule that fires an alert whenever `UpdateAssumeRolePolicy` is called on roles tagged `eks-irsa=true`.
- **IRSA role drift detection**: Scheduled Lambda that compares live IAM trust policies against Terraform state in S3, alerting on divergence.
- **Canary credential validation**: Deployed per-cluster lightweight cronjobs that continuously perform a minimal `sts:GetCallerIdentity` call using each critical service account token, feeding results to Prometheus. This would have detected the break within 1 minute rather than waiting for user-facing errors.
- **Least-privilege audit gate in CI**: Added `parliament` IAM linting and trust policy scope validation in the PR pipeline for all IAM Terraform modules.


---

## 🗓️ Added 2026-10-19 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-19 20:20 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level network egress observability and anomaly detection — including detecting unexpected external call patterns, DNS tunneling, and data exfiltration attempts at scale?

**Model Answer:**

- **Layer the detection stack**: Enable VPC Flow Logs per-ENI (not just per-VPC) and feed them into Amazon Athena or OpenSearch for pod-level correlation using the ENI-to-pod mapping exported by VPC CNI; add AWS Network Firewall or Cilium Hubble for L7 visibility including DNS query inspection.
- **DNS anomaly detection**: Deploy a DNS-aware solution (Route 53 Resolver Query Logging + GuardDuty DNS findings, or Cilium DNS policy with audit mode) to catch high-entropy domains, excessive NXDOMAIN rates, and large TXT/NULL record responses characteristic of DNS tunneling.
- **Behavioral baselining**: Use GuardDuty EKS Runtime Monitoring (eBPF-based) to establish per-workload syscall and network baselines; alert on deviations such as a pod suddenly opening raw sockets or making calls to novel external CIDR ranges.
- **Policy enforcement pipeline**: Translate approved egress patterns into Cilium or AWS Network Firewall deny-by-default rules managed via GitOps; new external destinations require a PR with a security review before approval.
- **Alerting and response**: Stream findings to Security Hub → EventBridge → Lambda to auto-isolate a suspicious pod by applying a restrictive NetworkPolicy label selector, preserving forensic state while stopping lateral movement.
- **Scale consideration**: At hundreds of nodes, Flow Log volume is enormous; use Kinesis Data Firehose with dynamic partitioning by pod label and time-bucket to make queries tractable without storing everything hot.

---

### Q: A production EKS cluster's Cluster Autoscaler is consistently making suboptimal scale-down decisions, terminating nodes that still have pods that cannot be rescheduled, causing repeated CrashLoopBackOff and PVC reattachment failures. How do you diagnose and permanently resolve this?

**Model Answer:**

The root causes are almost always one or more of: missing `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` annotations on singleton pods, PodDisruptionBudgets with `maxUnavailable: 0` on single-replica deployments blocking eviction silently, or StatefulSet pods whose PVCs are zone-locked but the Autoscaler's `--balance-similar-node-groups` logic ignores topology constraints.

**Diagnosis steps:**
1. Check Autoscaler logs for `scale down` decisions and confirm which pods it believes are safe to evict; cross-reference with actual pod annotations and PDBs.
2. Verify PVC `volumeBindingMode: WaitForFirstConsumer` and whether the replacement node is launched in the same AZ as the claimed PV — if not, the pod will stay `Pending` indefinitely.
3. Run `kubectl get events --field-selector reason=FailedScheduling` to confirm topology mismatches post-eviction.

**Permanent fixes:**
- Annotate all DaemonSet-managed and singleton stateful pods correctly; enforce this via Kyverno mutation webhook at admission time.
- Set realistic PDBs (at least `minAvailable: 1` for critical single replicas) — but pair with multi-replica deployments so the PDB doesn't permanently block scale-down.
- Migrate to **Karpenter**, which natively understands PVC topology constraints, respects `do-not-disrupt` annotations, and performs consolidation with voluntary disruption awareness rather than the Autoscaler's node-group heuristics.
- Enable `--skip-nodes-with-local-storage=true` and `--skip-nodes-with-system-pods=true` conservatively until pod placement is audited.

---

### Q: How do you design an EKS strategy for managing and enforcing multi-tenancy security isolation when multiple internal teams share a single cluster — covering network, RBAC, admission, and compute isolation without requiring per-team clusters?

**Model Answer:**

**Namespace-as-tenant boundary with hard guardrails:**
- Assign each team a dedicated namespace set; enforce naming conventions and ownership labels via Kyverno `generate` rules that auto-create NetworkPolicies, ResourceQuotas, LimitRanges, and default ServiceAccounts on namespace creation.

**RBAC:**
- Grant teams `edit` or custom roles scoped strictly to their namespaces; prohibit `ClusterRole` bindings for tenant users. Use `aws-auth` / EKS Access Entries mapped to IAM Identity Center permission sets so role assignments are auditable and revoked automatically on off-boarding.

**Network isolation:**
- Default-deny all ingress and egress at the namespace level; allow only explicitly declared cross-namespace traffic via Cilium `CiliumNetworkPolicy` or Calico GlobalNetworkPolicy reviewed by the platform team.
- Use separate security groups per node group if teams have radically different trust levels (EKS Security Groups for Pods per namespace).

**Admission and policy:**
- Enforce Pod Security Standards at `restricted` for most tenants via per-namespace labels; exceptions require a signed OPA/Kyverno policy exemption with an expiry label.
- Block cross-namespace secret access, host path mounts, and privileged containers via Gatekeeper constraints enforced cluster-wide.

**Compute isolation:**
- Use Karpenter NodePools with node taints and team-specific tolerations to ensure noisy workloads land on dedicated node classes; combine with `requiredDuringSchedulingIgnoredDuringExecution` node affinity for sensitive teams.
- Label nodes with team ownership for cost allocation via AWS resource tags propagated through Karpenter `EC2NodeClass`.

**Governance:** Run periodic `kubectl-who-can` audits and OPA audit mode scans; expose per-team dashboards in Grafana scoped to their namespace metrics via label-based Prometheus RBAC.

---

### Q: Describe a situation where a seemingly correct EKS Ingress configuration using the AWS Load Balancer Controller worked in staging but caused asymmetric routing and session affinity failures in production. How did you diagnose and fix it?

**Model Answer:**

A common real-world scenario: staging used a single-AZ ALB target group with `target-type: ip`, while production spanned three AZs with `cross-zone load balancing` disabled on the ALB (the default for ALBs created by older LBC versions). Client sessions that established on one AZ's ALB node were forwarded to pods in that AZ, but a subset of requests were routed to pods in a different AZ because the ALB's zone affinity setting was inconsistent with the application's sticky-session cookie scope.

**Diagnosis:**
- Captured ALB access logs and correlated `client_ip` + `target_ip` across requests within the same session; confirmed that ~30% of requests for a given session hit a different pod than the one holding the session state.
- Checked `aws elbv2 describe-load-balancer-attributes` and confirmed `load_balancing.cross_zone.enabled = false`.
- Reviewed the Ingress annotation set and found `alb.ingress.kubernetes.io/target-group-attributes` did not include `stickiness.enabled=true,stickiness.type=lb_cookie`.

**Fix:**
- Added stickiness annotations to the Ingress object and enabled cross-zone load balancing via `alb.ingress.kubernetes.io/load-balancer-attributes: load_balancing.cross_zone.enabled=true` — understanding the trade-off of inter-AZ data transfer cost.
- For stateless services, removed session affinity entirely and moved session state to ElastiCache, which is the correct long-term fix.
- Added a staging-to-production parity checklist enforced via a CI diff step that compares Ingress annotation sets and ALB attributes between environments before promotion, preventing recurrence.


---

## 🗓️ Added 2026-10-20 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-20 18:54 -->

### Q: How do you design an EKS strategy for managing and enforcing fine-grained network segmentation between namespaces using a combination of Kubernetes NetworkPolicy and AWS-native controls, and what are the operational trade-offs at scale?

**Model Answer:**

The layered approach combines three enforcement planes: Kubernetes NetworkPolicy (enforced by VPC CNI network policy agent or a CNI like Cilium), AWS Security Groups for Pods (SGP) for AWS-layer enforcement, and VPC-level NACLs for coarse subnet isolation.

- **Default-deny posture**: Apply a default-deny-all NetworkPolicy in every namespace at creation time via a mutating webhook or GitOps bootstrap, then explicitly allow only required flows.
- **Security Groups for Pods**: Use SGP to attach pod-level security groups for workloads that need AWS-native stateful filtering (e.g., RDS, ElastiCache), noting the ENI trunk mode requirement limits instance type choices and adds IP addressing overhead.
- **Cilium over VPC CNI policy agent**: At large scale (>500 nodes), Cilium's eBPF dataplane handles NetworkPolicy with lower CPU overhead and richer L7 policy; trade-off is operational complexity of running a custom CNI alongside AWS VPC CNI in chained mode.
- **Policy-as-code**: Store all NetworkPolicy manifests in a git repo; use Kyverno ClusterPolicy to block any namespace from being created without a corresponding default-deny policy; run policy linting (e.g., `np-guard`) in CI to detect inadvertent over-permissive rules before merge.
- **Observability gap**: NetworkPolicy drops are silent by default; enable VPC Flow Logs at ENI level and correlate with pod metadata via Lambda enrichment or Cilium Hubble to surface denied flows.
- **Key trade-off**: AWS Security Groups for Pods give AWS-managed stateful filtering but consume branch ENI capacity per node; at high pod density, prefer VPC CNI prefix delegation with pure Kubernetes NetworkPolicy enforcement to avoid ENI exhaustion.

---

### Q: A production EKS cluster's AWS ALB Ingress is intermittently returning 502 errors to clients during normal operating hours, but target group health checks are passing and pods appear healthy. How do you systematically diagnose and resolve this?

**Model Answer:**

502s from ALB with healthy targets almost always mean the ALB successfully reached the pod but received an invalid or incomplete HTTP response — not that the pod is down. Systematic diagnosis:

1. **Separate ALB 502 subtypes**: Check ALB access logs for `error_reason` field — `Target.ResponseErrorStatusCode`, `Target.ConnectionErrorFromTarget`, and `Target.Timeout` each indicate distinct root causes.
2. **Connection reset race**: The most common cause in EKS is pods terminating before ALB drains connections — the pod's HTTP server closes the keep-alive connection mid-request when the container receives SIGTERM. Fix by adding a `preStop` hook (`sleep 5`) to delay SIGTERM and setting `deregistration_delay` on the target group to allow connection draining.
3. **Keep-alive mismatch**: If the pod's server-side keep-alive timeout is shorter than the ALB's idle timeout (default 60s), the server closes a connection the ALB still considers live. Set pod's keep-alive timeout to slightly above ALB idle timeout.
4. **Response header size**: ALB has a maximum response header size (~64 KB); oversized Set-Cookie or JWT headers cause ALB to emit a 502 silently. Confirm by checking header sizes in ALB access logs.
5. **Target group protocol mismatch**: If Ingress annotation specifies HTTP but pod serves HTTP/2 only, ALB sends HTTP/1.1 and gets an invalid response. Align `alb.ingress.kubernetes.io/backend-protocol` with pod's server protocol.
6. **Validate with VPC Flow Logs + pod-level tcpdump**: Capture RST packets at the pod ENI during a 502 window to confirm whether the TCP connection was reset by the pod or the ALB.
7. **Resolution confirmation**: After applying preStop hook and aligning keep-alive timeouts, monitor `HTTPCode_Target_5XX_Count` and `TargetConnectionErrorCount` CloudWatch metrics; both should drop to zero.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level cost attribution and chargeback across dozens of teams sharing a cluster, including compute, networking, and data transfer costs?

**Model Answer:**

Cost attribution in a shared EKS cluster requires tagging, metering, and allocation across three cost domains: compute, networking, and storage.

- **Compute attribution**: Enforce mandatory `team` and `cost-center` labels on all pods via a Kyverno policy; use Kubecost (or OpenCost) to aggregate CPU and memory actual usage (not requests) per label dimension and export to a data warehouse (e.g., S3 + Athena) daily.
- **Node-level tag propagation**: Configure Karpenter NodePool with EC2 tags derived from the dominant workload's team label using `spec.template.spec.kubelet.clusterDNS` tagging and EC2 tag propagation; this allows AWS Cost Explorer to slice compute cost at the node level before Kubecost does pod-level allocation.
- **Networking cost (hardest part)**: VPC Flow Logs enriched with pod metadata (via a Lambda + ENI-to-pod mapping) can approximate cross-AZ data transfer per team; tag egress NAT Gateway traffic by source pod CIDR block to attribute data transfer charges. Alternatively, enforce AZ-affinity scheduling per team to minimise cross-AZ charges as a design-time control.
- **EBS/EFS storage**: Tag PersistentVolumes with team labels at provisioning time via a mutating webhook; reconcile PV tags to underlying EBS volumes using a controller that calls `ec2:CreateTags` on PV creation events.
- **Chargeback reporting pipeline**: Export Kubecost Allocation API output nightly to S3; join with AWS Cost and Usage Report (CUR) to reconcile Kubecost estimates against actual AWS billing; surface discrepancies (>5%) as alerts for the FinOps team.
- **Governance**: Publish per-team monthly reports; gate new namespace creation on team confirmation of a cost-center tag in their namespace annotation, enforced by an OPA/Gatekeeper constraint.

---

### Q: Describe a situation where you had to diagnose and resolve an EKS cluster where Kubernetes Events were flooding the API server, causing control plane degradation across all tenants, and explain the architectural safeguards you put in place afterward.

**Model Answer:**

**Situation**: A large batch processing team deployed a misconfigured Job controller that entered a crash-loop restart cycle across 2,000 pods simultaneously. Each pod restart generated Warning events; the event burst saturated the API server's event write path, increasing P99 API latency from 80 ms to >4 seconds cluster-wide, triggering cascading failures in unrelated controllers (HPA, Karpenter, Flux).

**Diagnosis**:
- CloudWatch Container Insights showed `apiserver_request_duration_seconds` P99 spike correlated with a sharp rise in `apiserver_storage_objects{resource="events"}`.
- `kubectl get events --all-namespaces --sort-by='.lastTimestamp'` revealed thousands of events per second from a single namespace; `kubectl top` on API server pods showed memory pressure.
- Confirmed root cause: the Job's `backoffLimit` was set to unlimited (a Kubernetes default misunderstanding) and the image pull was failing, generating a `BackOff` event on every retry.

**Immediate remediation**:
- Applied a ResourceQuota of `count/events: 500` to the offending namespace, immediately throttling new event writes.
- Deleted the misconfigured Job; API server latency recovered within 90 seconds.

**Architectural safeguards post-incident**:
1. **API Priority and Fairness (APF)**: Created a dedicated `FlowSchema` for event writes with a low `nominalConcurrencyShares` value so event floods are rate-limited without impacting higher-priority flows (Lease updates, node heartbeats).
2. **Namespace-level event quotas**: Added `count/events: 1000` to every namespace's default ResourceQuota template enforced at namespace creation via Kyverno.
3. **Event TTL tuning**: Set `--


---

## 🗓️ Added 2026-10-21 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-21 19:06 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level IPv6 migration — including dual-stack transition, service compatibility, and CNI configuration — across a large existing cluster fleet?

**Key points an interviewer wants to hear:**

- EKS IPv6 mode is set at cluster creation time and cannot be toggled post-hoc, so fleet migration requires standing up new IPv6-enabled clusters and migrating workloads rather than in-place reconfiguration; treat it as a blue/green cluster replacement at fleet scale.
- In IPv6 clusters, the VPC CNI assigns each pod a unique IPv6 address from the VPC CIDR, eliminating secondary IP exhaustion pressure — but requires the VPC and all associated subnets to have IPv6 CIDRs assigned and the relevant route tables updated.
- Audit all workloads and third-party controllers for hardcoded `0.0.0.0` binds, IPv4-literal addresses in config, and libraries that default to IPv4 — common culprits include Prometheus scrape configs, kube-proxy rules, and CNI plugins with IPv4 assumptions.
- Services exposed externally via ALB/NLB require dual-stack target group configuration; the AWS Load Balancer Controller supports `ipv6` and `dualstack` address types via annotations (`aws-load-balancer-ip-address-type: dualstack`).
- Use Istio or Cilium for mTLS and NetworkPolicy enforcement, verifying both handle IPv6 flow tables correctly — Cilium's eBPF datapath has mature dual-stack support, while older iptables-based kube-proxy modes require explicit IPv6 chains.
- Validate DNS resolution by ensuring CoreDNS returns AAAA records correctly; configure `dnsPolicy` and `ndots` carefully to avoid IPv4-first fallback latency on dual-stack resolvers.
- Gate fleet migration through a Terraform module that enforces `ip_family = ipv6` and runs integration tests (connectivity, DNS, egress to AWS services over IPv6 endpoints) before promoting a cluster to production.

---

### Q: A production EKS cluster's AWS Node Termination Handler (NTH) is correctly intercepting Spot interruption notices, but applications are still seeing dropped in-flight requests during Spot reclamation events. Walk through your systematic diagnosis and remediation approach.

**Key points an interviewer wants to hear:**

- First confirm NTH is operating in **Queue mode** (SQS-based) rather than IMDS mode — queue mode provides up to two minutes of notice via EventBridge → SQS, while IMDS mode only fires on the individual node and has no queuing guarantee across nodes.
- Verify NTH is actually cordoning and draining the node within the interruption window: check NTH pod logs for `cordon`/`drain` events and cross-reference Kubernetes node events; a common issue is the NTH pod itself being on the affected node with insufficient priority class, causing it to be evicted before completing the drain.
- Inspect whether pods have `preStop` hooks with adequate sleep durations (typically 5–15 seconds) to allow load balancer target deregistration to propagate before the process receives SIGTERM — ALB target deregistration delay defaults to 300 seconds but should be tuned to ~30 seconds for fast Spot response.
- Check that `terminationGracePeriodSeconds` on the pod spec is long enough to encompass both the `preStop` hook duration and in-flight request completion; a common misconfiguration is a 30-second grace period with a 20-second `preStop` hook, leaving only 10 seconds for actual shutdown.
- Validate that PodDisruptionBudgets are configured correctly so that NTH drain does not evict the last available replica — if the PDB blocks eviction and NTH's drain timeout expires, NTH may force-delete pods, causing hard drops.
- For gRPC or long-lived connections, ensure the upstream load balancer (ALB/NLB) is correctly propagating connection draining; NLB deregistration delay should be set explicitly and matched to typical connection lifetimes.
- Implement Karpenter's `terminationGracePeriod` on NodePool as a backstop, and consider mixed instance type pools to reduce simultaneous Spot reclamation blast radius across an availability zone.

---

### Q: How do you design an EKS strategy for managing and enforcing multi-cluster fleet observability — including unified metrics, logs, distributed traces, and alerting — without creating centralised observability bottlenecks or unbounded cost?

**Key points an interviewer wants to hear:**

- Adopt a **federated observability model**: each cluster runs local collection agents (Prometheus with remote write, Fluent Bit, OpenTelemetry Collector) that pre-aggregate or sample before forwarding to a central backend — avoiding the "ship everything" anti-pattern that causes egress cost spikes and ingest bottlenecks.
- Use **Prometheus remote write with metric relabelling** to drop high-cardinality, low-value series at the source; enforce recording rules per cluster to pre-compute SLI/SLO metrics before remote write, so the central TSDB receives only aggregated signals rather than raw scrape data.
- For logs, deploy Fluent Bit as a DaemonSet with structured log parsing and **sampling rules** (e.g., drop DEBUG-level logs for non-error paths in production) before forwarding to Amazon OpenSearch or an S3-backed solution like Athena; use lifecycle policies aggressively on S3 to control retention cost.
- Centralise **distributed tracing** via an OpenTelemetry Collector gateway deployed per cluster that batches and tail-samples spans (keeping 100% of error traces, 1–5% of success traces) before exporting to AWS X-Ray or a Jaeger/Tempo backend.
- Implement **per-cluster alerting** for latency, error rates, and saturation SLOs locally using Alertmanager with inhibition rules, reserving the central alerting layer for cross-cluster correlated incidents (e.g., AZ-wide degradation affecting multiple clusters).
- Enforce observability agent resource limits and PriorityClasses so collector DaemonSets do not compete with workload pods under node pressure; monitor the collectors themselves with a separate lightweight scrape target.
- Use AWS Managed Prometheus (AMP) workspaces per environment tier (dev/staging/prod) with cross-workspace federation queries for fleet-wide dashboards in Grafana, avoiding a single workspace that becomes a throughput or cost hotspot.

---

### Q: Describe a situation where a Kubernetes admission webhook deployed in an EKS cluster caused a cascading control plane availability incident, and explain how you diagnosed, mitigated, and prevented recurrence.

**Key points an interviewer wants to hear:**

- In a real or representative scenario: a newly deployed validating admission webhook had `failurePolicy: Fail` and a `namespaceSelector` that unintentionally matched `kube-system`; when the webhook backend became unavailable due to a misconfigured PDB blocking a rolling update, all control-plane-initiated pod mutations (including CoreDNS updates) were rejected, cascading into DNS unavailability across the cluster.
- **Diagnosis steps**: check `kubectl get validatingwebhookconfigurations` and `mutatingwebhookconfigurations` for overly broad `namespaceSelector` or `objectSelector` rules; examine API server audit logs for `admission webhook … rejected` entries; correlate webhook backend pod status with the onset of failures.
- **Immediate mitigation**: patch the webhook configuration to `failurePolicy: Ignore` using `kubectl patch` (which itself must succeed — if the API server is fully wedged, use a breakglass kubeconfig with cluster-admin bound to a non-webhook-intercepted user, or temporarily delete the webhook configuration).
- Root cause was the combination of `failurePolicy: Fail` + broad selector + no high-availability deployment for the webhook backend (single replica, no PDB, no topology spread).
- **Remediation**: redeploy the webhook backend as a minimum 3-replica deployment with a PDB (`minAvailable: 2`), topology spread across AZs, and a dedicated PriorityClass; add an explicit `namespaceSelector` excluding `kube-system` and `kube-public`.
- **Prevention**: enforce via OPA/Gatekeeper policy that any webhook configuration with `failurePolicy: Fail` must have a `namespaceSelector` excluding system namespaces; add webhook backend health


---

## 🗓️ Added 2026-10-22 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-22 19:03 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level SBOM (Software Bill of Materials) generation, storage, and policy enforcement across a large cluster fleet?

**Model Answer:**

- **Generation at build time:** Integrate SBOM generation (Syft, Trivy, or AWS Inspector SBOM export) into CI pipelines, producing CycloneDX or SPDX artifacts for every container image pushed to ECR.
- **Attestation via Sigstore/Cosign:** Attach SBOMs as OCI attestations to image digests in ECR, so the artifact travels with the image and is tamper-evident.
- **Admission enforcement:** Deploy a policy controller (Kyverno or OPA/Gatekeeper) that verifies an SBOM attestation exists and was signed by a trusted key before allowing a pod to schedule; images without a valid attestation are rejected.
- **Continuous vulnerability correlation:** Feed stored SBOMs into AWS Inspector or a third-party scanner (Grype) on a schedule to detect newly disclosed CVEs against already-deployed workloads without requiring a redeploy.
- **Centralised storage and auditability:** Store SBOMs in S3 with versioning and object lock; tag them with cluster name, namespace, and workload identity to satisfy compliance queries (SOC 2, FedRAMP).
- **Governance dashboards:** Aggregate SBOM coverage percentage and open CVE counts per team via a Security Hub custom integration, enabling FinOps-style chargeback of remediation cost to owning teams.
- **Key trade-off:** Enforcing hard-block admission on missing SBOMs requires a mature CI culture; a phased rollout starting with audit mode prevents disruption while driving adoption.

---

### Q: A production EKS cluster's aws-load-balancer-controller is healthy, but newly created Ingress objects are silently not receiving an ALB — no address is assigned and no error appears in the Ingress status. How do you systematically diagnose and resolve this?

**Model Answer:**

The absence of both an address *and* an error is the critical signal — the controller is either not reconciling the object or is failing before emitting a status update.

1. **Controller logs first:** `kubectl logs -n kube-system deploy/aws-load-balancer-controller` — look for `Reconcile` entries for the specific Ingress name; their absence means the watch or informer is not seeing the object.
2. **IngressClass mismatch:** Confirm `spec.ingressClassName: alb` is set on the Ingress and that an `IngressClass` object named `alb` with `controller: ingress.k8s.aws/alb` exists; without this match the controller ignores the object entirely.
3. **Webhook and RBAC:** Check whether a mutating/validating webhook is rejecting or mutating the Ingress before the controller sees it; also verify the controller's ServiceAccount has the necessary IRSA permissions (`elasticloadbalancing:*`, `ec2:Describe*`, `wafv2:*`, etc.).
4. **Subnet tagging:** Confirm subnets intended for the ALB carry the tag `kubernetes.io/role/elb: 1` (public) or `kubernetes.io/role/internal-elb: 1` (private); without these the controller cannot select subnets and silently skips provisioning.
5. **Annotation conflicts:** Check for deprecated annotations from the old `kubernetes-sigs/aws-alb-ingress-controller` that conflict with the new controller's expected annotation prefix (`alb.ingress.kubernetes.io/`).
6. **Resource limits on the controller pod:** A memory-constrained controller can skip reconcile loops without crashing; verify HPA or resource headroom.
7. **Resolution:** After correcting the IngressClass or subnet tags, trigger re-reconciliation by adding a benign annotation to the Ingress; the controller will pick it up and emit provisioning events within seconds.

---

### Q: How do you design an EKS strategy for managing and enforcing secure, scalable container image supply chain integrity — covering signing, verification, and provenance — across dozens of teams and hundreds of repositories?

**Model Answer:**

- **Keyless signing with Sigstore/Cosign:** Use Cosign in keyless mode backed by AWS OIDC (or GitHub Actions OIDC) so that each CI job signs images with short-lived certificates tied to the job's identity, eliminating long-lived key management.
- **ECR as the single registry:** Enforce that all images must be stored in organisation-managed ECR repositories by policy; block `imagePullPolicy: Always` from external registries via OPA/Gatekeeper or Kyverno `ClusterPolicy`.
- **Admission-time verification:** Deploy Kyverno's `verifyImages` rule or Connaisseur as a mutating+validating webhook; it verifies the Cosign signature and optionally checks provenance attestations (SLSA build level) before the pod is admitted, and it rewrites the image tag to a digest to prevent tag mutation attacks.
- **Provenance via SLSA:** Configure CI (GitHub Actions with `slsa-github-generator` or AWS CodeBuild) to produce SLSA Build Level 2+ provenance, attached as an OCI attestation alongside the image.
- **Policy tiers:** Define tiered enforcement: critical namespaces (`payments`, `auth`) require SLSA L2 + signature; standard namespaces require signature only; development namespaces are audit-only — enforced via namespace labels and Kyverno `match` selectors.
- **Golden image programme:** Maintain a curated set of hardened base images, signed and published from a central pipeline; teams inherit signing automatically by building FROM the approved base.
- **Observability:** Emit admission webhook decision events to CloudWatch and aggregate into a Security Hub custom action for compliance evidence and anomaly alerting on unsigned image admission attempts.

---

### Q: Describe a situation where a Karpenter-managed EKS cluster performed correctly at steady state but exhibited severe node churn during a rolling deployment, and explain how you diagnosed and resolved it.

**Model Answer:**

**Situation:** During a rolling deployment of a large stateless service (500+ replicas), Karpenter was simultaneously launching and terminating dozens of nodes within minutes. The deployment progress stalled at ~60% and nodes were cycling in a `NotReady`→`Ready`→`terminating` loop, causing repeated pod scheduling failures.

**Diagnosis:**
- Karpenter's `NodePool` had `spec.disruption.consolidationPolicy: WhenUnderutilized` with a very short `consolidateAfter: 30s`; while the deployment was rolling, partially filled nodes (holding only a few old-version pods) were immediately flagged as consolidation candidates and terminated before new pods could fully replace them.
- The deployment's `maxUnavailable: 25%` and `maxSurge: 25%` created a wave of partially-utilized nodes that Karpenter's consolidation loop treated as waste.
- Karpenter events showed `Consolidation: node is underutilized` firing on nodes that had only recently become underutilized due to the rolling replacement, not genuine idle waste.

**Resolution:**
1. Set `spec.disruption.consolidateAfter: 10m` to give the rolling deployment time to fill nodes before they were consolidation candidates.
2. Added a `do-not-disrupt` annotation (`karpenter.sh/do-not-disrupt: "true"`) applied by a pre-deployment Job to nodes that held live traffic pods; a post-deployment Job removed the annotation.
3. Tuned `minReadySeconds` and `readinessGate` on the Deployment so Karpenter's bin-packing considered pods truly ready before evaluating utilization.
4. Introduced a `NodePool` budget (`spec.disruption.budgets`) limiting voluntary disruptions to 10% of nodes per hour, preventing mass consolidation during peak change windows.

**Outcome:** Node churn dropped to near zero during rolling deployments, and deployment completion time normalized from 45 minutes back to the expected 8 minutes.


---

## 🗓️ Added 2026-10-23 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-23 18:53 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level graceful shutdown and SIGTERM handling to guarantee zero in-flight request loss during rolling deployments?

**Model Answer:**

Graceful shutdown failures are one of the most common sources of dropped requests during rolling deployments, and the fix spans both Kubernetes configuration and application behavior.

**Key design points:**

- **terminationGracePeriodSeconds** must be tuned per workload — set it longer than the longest expected in-flight request or connection drain time; the default 30s is often insufficient for slow drainers.
- **preStop hooks** (typically `sleep 5–15s`) compensate for the race condition between Kubernetes removing the Pod from Endpoints and the load balancer (ALB/NLB) propagating the endpoint removal — without this, traffic continues arriving after SIGTERM.
- Applications must explicitly handle SIGTERM: drain in-flight requests, stop accepting new connections, then exit cleanly. Libraries like Go's `http.Server.Shutdown()` or Node's `server.close()` are the right primitives.
- For ALB target groups, configure **deregistration delay** (default 300s, tune down to 30–60s for fast-cycling services) and verify the target group health check reflects draining state.
- Use **readinessGates** (e.g., `aws.amazon.com/target-health`) so pods are removed from ALB target groups before the rolling update proceeds further, preventing new deployments from racing ahead of deregistration.
- Enforce these patterns via OPA/Gatekeeper policies: require `preStop` hooks, minimum `terminationGracePeriodSeconds`, and reject Deployments that set `lifecycle: {}` with no hooks.
- Validate end-to-end by injecting rolling deploys under synthetic load and measuring 5xx rates and connection reset counts using ALB access logs and application-level metrics.

---

### Q: A production EKS cluster's Karpenter-provisioned nodes are consistently failing to register with the API server within the 10-minute node registration timeout, causing repeated node churn. How do you systematically diagnose and resolve this?

**Model Answer:**

Node registration failures create a churn loop — Karpenter provisions, times out, terminates, and retries — which can exhaust EC2 quotas and leave workloads unscheduled.

**Diagnosis steps:**

1. **EC2 System Log / Console Output**: Retrieve via `aws ec2 get-console-output` — reveals early bootstrap failures (disk full, cloud-init errors, user-data parse failures).
2. **SSM or direct node access**: If nodes are partially up, check `/var/log/cloud-init-output.log` and `/var/log/messages` for bootstrap script errors.
3. **Karpenter controller logs**: Look for `NodeClaim` events showing repeated `Terminating` due to registration timeout — correlate timestamps with EC2 launch events.
4. **IAM & instance profile**: Confirm the `KarpenterNodeRole` has `AmazonEKSWorkerNodePolicy`, `AmazonEC2ContainerRegistryReadOnly`, `AmazonEKS_CNI_Policy` — missing permissions are a common cause.
5. **Bootstrap config / user-data**: Validate the EKS optimized AMI bootstrap arguments — especially `--apiserver-endpoint` and `--b64-cluster-ca` — incorrect values cause `kubelet` to fail TLS handshake with the API server.
6. **Security Groups / NACLs**: Confirm nodes can reach the EKS API server endpoint on port 443 and that the cluster security group allows node-to-control-plane communication.
7. **VPC CNI initialization**: If the CNI fails to initialize (e.g., IMDS unreachable, prefix delegation misconfiguration), kubelet will register but pods never schedule, which can look like registration failure.

**Resolution**: Fix the root cause (most commonly: user-data misconfiguration, missing IAM permissions, or SG rules), then use Karpenter's `EC2NodeClass` to pin a known-good AMI ID during incident recovery, and set alerts on `karpenter_nodes_terminating` metric spikes.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level FIPS 140-2/3 compliance — including node OS, container runtime, SDK, and network transport layers?

**Model Answer:**

FIPS compliance in EKS is a layered concern — no single control achieves it; every layer from the OS kernel to the application TLS library must be addressed.

**Strategy by layer:**

- **Node OS**: Use **Amazon Linux 2023 FIPS mode** or **Bottlerocket with FIPS enabled** — these boot with a FIPS-validated kernel module (`kernel-fips`) and restrict the kernel crypto subsystem to approved algorithms. Enforce via Karpenter `EC2NodeClass` AMI selection or managed node group custom AMIs.
- **Container runtime**: `containerd` itself doesn't do crypto-heavy operations, but validate that the Go runtime it's compiled against uses BoringCrypto (AWS's FIPS-validated Go crypto module).
- **Application SDKs**: Require use of **AWS SDK for Go v2 with FIPS endpoints** or equivalent language-specific FIPS builds. Enforce via SBOM scanning (Syft + Grype) to detect non-FIPS crypto libraries at image build time.
- **Network transport**: Enable **FIPS-compliant TLS 1.2+ cipher suites** at ALB (policy `ELBSecurityPolicy-TLS13-1-2-FIPS-2023-04`), service mesh (Istio/Envoy FIPS builds), and inter-service mTLS. Disable TLS 1.0/1.1 globally.
- **EKS API server endpoint**: Use **FIPS endpoints** (`eks.us-east-1.amazonaws.com` → `eks-fips.us-east-1.amazonaws.com`) for all control plane communication.
- **Secrets and KMS**: Enforce use of FIPS-validated KMS keys (all AWS KMS operations are FIPS 140-2 validated) for envelope encryption of etcd secrets.
- **Audit and drift detection**: Use AWS Config rules + OPA policies to detect non-FIPS AMIs, non-FIPS ALB security policies, or containers with known non-compliant crypto libs; alert via Security Hub.

---

### Q: Describe a situation where EKS pod scheduling appeared correct — pods were `Running` and passing health checks — but end-to-end application latency was severely degraded due to a topology and data-locality mismatch. How did you identify and fix it?

**Model Answer:**

This scenario typically surfaces when pods are spread across AZs in ways that maximize availability at the cost of network latency — particularly painful for latency-sensitive or data-intensive workloads.

**Situation**: A high-throughput analytics service running on EKS showed p99 latency 3x baseline after a node group scaling event. Pods were `Running`, health checks passed, and HPA showed normal replica counts.

**Diagnosis**:
- Correlated latency spikes with the timing of the scaling event using CloudWatch Container Insights + X-Ray trace waterfall — identified that the slow component was inter-pod RPC calls.
- Used `kubectl get pods -o wide` to map pod-to-node-to-AZ placement — found that after scaling, producer and consumer pods landed in different AZs (`us-east-1a` vs `us-east-1c`), adding ~2ms per call which compounded across 50+ RPC hops per request.
- Additionally, the service's backing ElastiCache cluster was in `us-east-1a`, so pods in `us-east-1c` were paying cross-AZ transfer latency on every cache read.

**Fix**:
- Applied `topologySpreadConstraints` with `topologyKey: topology.kubernetes.io/zone` alongside `podAffinity` rules to co-locate producer/consumer pods in the same AZ.
- Added **Topology Aware Routing** annotations (`service.kubernetes.io/topology-mode: auto`) so kube-proxy preferentially routes to same-AZ endpoints.
- For the cache access pattern, deployed a per-AZ read replica and used client-side AZ-aware endpoint selection.
- Established a **latency regression gate** in CI that runs a synthetic


---

## 🗓️ Added 2026-10-24 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-24 17:49 -->

### Q: A production EKS cluster's Karpenter-managed nodes are running correctly, but you observe that spot interruption notices are not triggering graceful workload draining before node termination — pods are being killed abruptly. How do you diagnose and resolve this?

**Model Answer:**

Spot interruption notices arrive as EC2 instance metadata events (via the Instance Metadata Service) and as EventBridge events, giving a 2-minute warning window. Graceful draining requires a component to act on this signal — typically the **AWS Node Termination Handler (NTH)** or Karpenter's native interruption handling.

**Diagnosis steps:**
- Confirm whether Karpenter's interruption queue is configured (`--interruption-queue` flag pointing to an SQS queue subscribed to EC2 Spot interruption EventBridge events); if missing, Karpenter will not drain proactively.
- Check if NTH is deployed alongside Karpenter — running both can cause race conditions and double-drain attempts.
- Inspect Karpenter controller logs for `interruption` events and verify the SQS queue is receiving messages (`aws sqs get-queue-attributes`).
- Confirm the EC2 instance IAM role allows `sqs:ReceiveMessage`, `sqs:DeleteMessage`, and `sqs:GetQueueAttributes` on the interruption queue.
- Validate that PodDisruptionBudgets are not blocking the drain, causing it to timeout within the 2-minute window.

**Resolution:**
- Enable Karpenter's built-in interruption handling via the SQS queue — this is the preferred approach over NTH for Karpenter-managed nodes.
- Set `terminationGracePeriodSeconds` on all pods to ≤90 seconds to fit within the 2-minute window, and ensure `preStop` hooks are bounded.
- Remove NTH if Karpenter interruption handling is active to avoid conflicts.
- Add CloudWatch alarms on the SQS queue `ApproximateAgeOfOldestMessage` metric to detect processing delays.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level resource quota governance across dozens of teams and namespaces — including preventing quota exhaustion cascades, enforcing fair-share allocation, and automating quota lifecycle management?

**Model Answer:**

**Quota architecture:**
- Apply `ResourceQuota` objects per namespace enforcing limits on CPU, memory, pods, services, PVCs, and object counts; use a tiered model (small/medium/large) with team classification stored as namespace annotations.
- Pair with `LimitRange` objects to set per-container defaults and maxima, preventing unbounded containers from consuming quota silently.
- Use a quota management operator (e.g., custom controller or **Hierarchical Namespace Controller / HNC**) to propagate and inherit quota policies from parent namespaces in multi-team hierarchies.

**Preventing cascade exhaustion:**
- Implement admission webhooks that reject quota requests exceeding a soft threshold (e.g., 80% of namespace quota) unless an override annotation is present and approved.
- Separate critical system namespaces (`kube-system`, monitoring, ingress) from team namespaces with dedicated node groups or topology constraints to prevent noisy neighbors starving infrastructure components.
- Alert on namespace quota utilization >75% via Prometheus `kube_resourcequota` metrics with PagerDuty routing to team owners.

**Fair-share and lifecycle automation:**
- Integrate quota provisioning into the team onboarding IaC pipeline (Terraform + Helm) — teams request quota via pull request, reviewed and applied via GitOps.
- Implement quarterly quota right-sizing reviews using `kube_resourcequota` utilization history; automatically open PRs to reduce quota for namespaces consistently below 30% utilization.
- Use `ClusterResourceQuota` (OpenShift-style) concept or label-selector-based quota aggregation to enforce fleet-wide ceiling across all team namespaces combined.

**Trade-offs:** Strict quotas slow teams down; balance with a self-service quota increase process with lightweight approval to avoid becoming a bottleneck.

---

### Q: Describe a situation where EKS workloads were experiencing intermittent `OOMKilled` events despite pods reporting memory usage well below their configured limits in application metrics. How did you diagnose and resolve the discrepancy?

**Model Answer:**

This is a classic symptom of a mismatch between what the **application reports** as heap/RSS usage and what the **kernel's cgroup accounting** measures as container memory consumption.

**Root cause investigation:**
- Compared `container_memory_working_set_bytes` (cgroup-reported, used by the kubelet for OOM decisions) against application-internal metrics — the working set was significantly higher, including page cache, shared memory, and JVM off-heap allocations.
- Identified the JVM workload was using Metaspace and direct byte buffers not reflected in heap metrics, and Linux page cache for log-heavy workloads inflated RSS without triggering GC.
- Ran `kubectl exec` into the pod and inspected `/sys/fs/cgroup/memory/memory.usage_in_bytes` vs `/proc/meminfo` to confirm cgroup accounting included page cache.

**Resolution:**
- Increased memory limits to account for off-heap overhead (JVM: added `-XX:MaxDirectMemorySize`, `-XX:MaxMetaspaceSize` explicit caps, and set limits ~30% above heap max).
- For page-cache-heavy workloads (log shippers, Elasticsearch), added `memory.swappiness=0` at node level and switched to `memory.memsw.limit_in_bytes` awareness.
- Implemented `container_memory_working_set_bytes`-based alerts (not application-level metrics) as the authoritative OOM risk indicator in Grafana.
- Added VPA in recommendation-only mode to observe and right-size limits based on actual cgroup working set over 30 days.

**Key lesson:** Always use cgroup-sourced metrics (`working_set_bytes`) as the source of truth for Kubernetes memory limits — application-reported metrics are unreliable for limit tuning.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level OpenTelemetry (OTel) instrumentation adoption across a large polyglot microservices fleet — including trace context propagation, collector topology, and preventing observability data loss under load?

**Model Answer:**

**Instrumentation strategy:**
- Mandate OTel SDK instrumentation via auto-instrumentation where available (Java agent, Python `opentelemetry-instrument`, Node.js auto-instrumentation) deployed as init containers or via the **OTel Operator's `Instrumentation` CR** — reduces per-team burden without requiring code changes for common frameworks.
- For polyglot services where auto-instrumentation is insufficient, provide per-language starter libraries with enforced `W3C TraceContext` and `Baggage` propagation headers as the standard; reject PRs that use Zipkin B3 or proprietary headers via lint rules.
- Enforce instrumentation coverage via admission webhook that checks for the `instrumentation.opentelemetry.io/inject-*` annotation or an explicit opt-out annotation requiring justification.

**Collector topology:**
- Deploy OTel Collectors as **DaemonSet** (node-level agent) for low-latency local export, with a **Deployment-mode gateway tier** for batching, sampling, and routing to backends (Jaeger, Grafana Tempo, X-Ray).
- Separate collector pipelines: high-volume services use tail-based sampling at the gateway (retain 100% of error/slow traces, sample 1-5% of fast/successful); low-volume critical services use head-based 100% sampling.
- Use OTLP gRPC between agents and gateway for efficiency; configure `retry_on_failure`, `sending_queue` (persistent queue to disk), and `batch` processor to absorb bursts.

**Preventing data loss:**
- Size the sending queue and persistent storage on gateway collectors to buffer at least 5 minutes of peak throughput; alert on `otelcol_exporter_queue_size` approaching capacity.
- Implement backpressure from the gateway to agents via gRPC flow control — agents drop lowest-priority spans (sampled, non-error) first using a priority queue extension.
- Deploy gateway collectors with HPA on CPU/memory and PodDisruptionBudgets ensuring at least 2 replicas survive node disruption;


---

## 🗓️ Added 2026-10-25 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-25 18:06 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level secrets management at scale — including dynamic secret injection, rotation, and audit — without storing secrets in etcd?

**Model Answer:**

The core principle is to keep secrets out of Kubernetes etcd entirely by treating AWS Secrets Manager and Parameter Store as the authoritative source of truth, and using the Secrets Store CSI Driver with the AWS provider to mount secrets as ephemeral volumes at pod startup. Key design decisions include:

- **Dynamic injection:** Deploy the `secrets-store-csi-driver` with `aws-secrets-manager` provider cluster-wide via Helm; workloads reference a `SecretProviderClass` CRD that maps secret ARNs to mount paths. IRSA scopes each pod's IAM role to only the secrets it legitimately needs.
- **Automatic rotation sync:** Enable `rotation reconciler` in the CSI driver (default 2-minute poll interval); pods receive updated secret content without restart. For secrets that require process-level reload (e.g., TLS certs), add a sidecar that watches the mounted path via inotify and sends SIGHUP.
- **Synced Kubernetes Secrets (escape hatch):** For legacy workloads that require env-var injection, enable `syncSecret` in `SecretProviderClass` to create a short-lived Kubernetes Secret mirrored from Secrets Manager. Pair with a `SealedSecret` or ESO (External Secrets Operator) controller and set `deletionPolicy: Delete` so the Kubernetes Secret is removed when the workload is gone.
- **Audit trail:** Enable CloudTrail data events on Secrets Manager; correlate with Kubernetes audit logs (who created the `SecretProviderClass`, when pods mounted the secret) in a SIEM. Use OPA/Gatekeeper to enforce that no `Secret` objects of type `Opaque` are created directly in sensitive namespaces.
- **Rotation safety:** Use Secrets Manager versioning (`AWSPENDING` → `AWSCURRENT`); canary deployments validate the new credential before full rotation completes. Alert on `GetSecretValue` permission denied spikes as a leading indicator of rotation failure.

---

### Q: A production EKS cluster's AWS VPC CNI is running in custom networking mode, but pods on newly launched nodes are failing to start with `NetworkPlugin cni failed to set up pod network: add cmd: failed to assign an IP address to container`. What is your systematic diagnosis and remediation approach?

**Model Answer:**

This error in custom networking mode almost always points to ENI or IP exhaustion on the secondary subnet/security group path rather than the primary ENI. Diagnosis steps:

1. **Confirm custom networking config:** Verify `AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true` on `aws-node` DaemonSet and that `ENIConfig` CRDs exist for each AZ with correct `subnet` and `securityGroups`. A common root cause is a new node launching in an AZ for which no `ENIConfig` exists (e.g., a new AZ was added to the node group without a matching CRD).
2. **Check ENIConfig label binding:** Each node must carry the label `k8s.amazonaws.com/eniConfig=<az>` (or the auto-assignment annotation `AWS_VPC_K8S_CNI_ENICONFIG_LABEL_DEF` set to `topology.kubernetes.io/zone`). Missing labels mean `aws-node` falls back to no secondary ENI config, and IP allocation fails.
3. **Subnet IP exhaustion:** Run `aws ec2 describe-subnets` and check `AvailableIpAddressCount` for the secondary subnets referenced in `ENIConfig`. In prefix delegation mode, each ENI attachment consumes a /28 prefix (16 IPs); a /24 subnet saturates at ~16 nodes.
4. **IAM permissions:** The node role must have `ec2:CreateNetworkInterface`, `ec2:AssignPrivateIpAddresses`, and `ec2:AssignIpv6Addresses`. Missing permissions surface as throttled/denied calls in CloudTrail; `aws-node` logs show `UnauthorizedOperation`.
5. **Remediation:** Create missing `ENIConfig` CRDs, expand or add secondary subnets, correct node labels via a Karpenter `EC2NodeClass` label or node group launch template tag, and recycle affected nodes. Set `WARM_IP_TARGET` and `MINIMUM_IP_TARGET` conservatively to avoid burst exhaustion.

---

### Q: How do you design an EKS strategy for managing and enforcing cluster-wide PodDisruptionBudget (PDB) hygiene — ensuring PDBs are present, correctly sized, and never block cluster operations like node drain or upgrades?

**Model Answer:**

PDBs are a double-edged sword: absent PDBs cause availability incidents during drains; over-restrictive PDBs block node upgrades indefinitely. A mature strategy treats PDB correctness as a policy-enforced, continuously audited property:

- **Presence enforcement:** Deploy an OPA/Gatekeeper or Kyverno policy that requires any `Deployment` or `StatefulSet` with `replicas >= 2` in production namespaces to have a matching PDB. Block or warn at admission time; use `warn` mode initially to measure blast radius before switching to `deny`.
- **Sizing guardrails:** Enforce that `maxUnavailable` is never `0` when `minAvailable` equals `spec.replicas` (a budget that can never be satisfied). A policy checks `pdb.spec.minAvailable < deployment.spec.replicas` or `pdb.spec.maxUnavailable >= 1`. Single-replica workloads should be explicitly annotated as exempted or converted to multi-replica.
- **Drain safety valve:** Configure Karpenter's `disruption.budgets` in the `NodePool` to cap the number of nodes drained concurrently (e.g., `maxUnavailable: 10%`). For managed node groups, set a `maxUnavailable` in the update config. This prevents a misconfigured PDB from serializing the entire upgrade to a crawl.
- **Stale PDB detection:** PDBs whose label selectors match zero pods are silently blocking (the disruption controller will refuse eviction because it cannot confirm safety). A Prometheus rule alerts when `kube_poddisruptionbudget_status_expected_pods == 0` and `kube_poddisruptionbudget_status_disruptions_allowed == 0` simultaneously.
- **Upgrade runbook:** Before any node group upgrade, run a pre-flight check (`kubectl get pdb -A` + a script validating `disruptionsAllowed >= 1` for all PDBs) and temporarily patch any zero-allowance PDB that cannot be drained, with a post-upgrade hook to restore it.

---

### Q: Describe a situation where EKS workloads migrated from self-managed node groups to Karpenter began experiencing unpredictable scheduling latency spikes — pods taking 3–8 minutes to become `Running` — that did not occur with the old node groups. How did you diagnose and resolve it?

**Model Answer:**

This scenario is a classic cold-start vs. warm-pool mismatch. The situation arose after migrating a latency-sensitive autoscaling workload from over-provisioned managed node groups (which kept warm capacity) to Karpenter with no consolidation or over-provisioning tuning.

**Diagnosis:**
- Correlated pod `Pending` timestamps with Karpenter controller logs; confirmed the delay was split ~90 seconds EC2 launch + ~60 seconds node registration + ~90 seconds image pull, totaling ~4 minutes before the first container started. The remaining gap to 8 minutes was image pull time for a 4 GB ML model image.
- `kubectl describe node <new-node>` showed `ContainerCreating` stalled; `crictl pull` logs on the node confirmed the image was not cached (Karpenter launched a fresh instance with no pre-warmed image layer cache).
- Karpenter events showed `NodeClaim` creation to `NodeRegistered` taking 110 seconds — within normal range for the instance type — but the workload team expected sub-60-second scheduling from their managed node group experience (those nodes were always running and pre-pulled the image on launch via user data).

**Resolution:**
1. **Over-


---

## 🗓️ Added 2026-10-26 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-26 20:17 -->

### Q: A production EKS cluster's aws-node (VPC CNI) DaemonSet is healthy, but you are observing a gradual exhaustion of available secondary IP addresses on nodes despite pods not fully consuming the node's ENI capacity. How do you investigate and resolve this?

**Key diagnostic and remediation steps:**

- **Check warm pool settings:** VPC CNI maintains a warm pool of pre-allocated IPs (`WARM_IP_TARGET`, `WARM_ENI_TARGET`, `MINIMUM_IP_TARGET`). Over-aggressive defaults cause IPs to be reserved but never assigned to pods — query `kubectl describe ds aws-node -n kube-system` and review env vars.
- **Audit ENI/IP leaks:** Terminated pods can leave stale IP entries if the CNI plugin failed to clean up; inspect `aws ec2 describe-network-interfaces --filters Name=attachment.instance-id,Values=<node-id>` and cross-reference with `kubectl get pods -o wide` for that node.
- **Check ipamd logs:** `kubectl logs -n kube-system ds/aws-node -c aws-node` for errors around `AddNetworkReply`, `DEL` failures, or throttled EC2 API calls — throttling on `AssignPrivateIpAddresses` or `AttachNetworkInterface` can stall cleanup.
- **Prefix delegation interaction:** If prefix delegation (`ENABLE_PREFIX_DELEGATION=true`) is enabled, each ENI attachment now holds a /28 prefix (16 IPs); unexpected node churn or rapid pod scheduling can exhaust the subnet's CIDR range faster than expected — verify subnet has sufficient free IPs.
- **Resolution:** Tune `WARM_IP_TARGET` to a realistic value matching average pod density; enable `DISABLE_NETWORK_RESOURCE_PROVISIONING=false` checks; ensure the node termination lifecycle hook gives `ipamd` time to drain before the instance is terminated; and patch stale ENIs with automated Lambda-based cleanup triggered by EC2 state-change events.
- **Long-term:** Use `/19` or larger dedicated CNI subnets per AZ, monitor with CloudWatch metric `NetworkInterfaceUtilization`, and alert when free IPs in a subnet fall below 20%.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level horizontal scaling safety — ensuring HPA and KEDA scalers do not cause thundering-herd restarts, cascade failures, or cost explosions during traffic spikes?

**Architecture and enforcement strategy:**

- **HPA stabilization windows:** Set `scaleDown.stabilizationWindowSeconds` (default 300 s) and `scaleUp.stabilizationWindowSeconds` explicitly; use `behavior.scaleUp.policies` with `periodSeconds` and `value` to limit burst rate — e.g., allow at most 4 new replicas per 60 s regardless of metric demand.
- **KEDA scaler hygiene:** For event-driven workloads (SQS, Kafka, Prometheus), set `minReplicaCount ≥ 1` to avoid cold-start delays; use `cooldownPeriod` and `pollingInterval` tuned to your queue drain rate; audit `ScaledObject` resources via OPA/Gatekeeper to enforce minimum stabilization periods and maximum replica ceilings per namespace.
- **PodDisruptionBudget pairing:** Every HPA-managed Deployment must have a PDB guaranteeing `minAvailable ≥ 1`; validate this with a mutating webhook or CI policy gate so scale-down events never terminate all pods simultaneously.
- **Thundering-herd prevention:** Use `topologySpreadConstraints` to spread new replicas across AZs and nodes; combine with pod startup probes and `minReadySeconds` on Deployments so pods are not counted as "available" until genuinely warm — preventing HPA from immediately scaling back down.
- **Cost explosion guardrails:** Enforce `maxReplicas` via namespace-scoped LimitRanges cross-checked by OPA policies; integrate KEDA with a custom external scaler that caps scaling velocity based on current AWS Spot price or budget thresholds from AWS Budgets API.
- **Observability:** Emit HPA and KEDA scaling events to your observability platform; alert on `DesiredReplicas - ReadyReplicas > N` for more than 2 minutes as a leading indicator of a scaling storm or broken readiness probe blocking convergence.

---

### Q: Describe a situation where an EKS cluster's control plane appeared healthy but kubectl commands intermittently hung for 30–90 seconds before responding. Walk through your investigation and resolution.

**Incident narrative and methodology:**

- **Initial triage:** Confirmed API server pods were healthy via EKS console and CloudWatch `APIServer RequestCount` metrics showed no drop, but `APIServer RequestLatency p99` had spiked — indicating requests were queuing, not failing.
- **Watch and list pressure:** Identified a recently deployed third-party operator that issued unbounded `LIST` calls on `Pods` and `Events` across all namespaces without label selectors, causing large response payloads and exhausting API server watch cache memory — visible in `kube-apiserver` audit logs filtered for `verb=list` with `objectCount > 10000`.
- **Priority and fairness (APF):** Checked API Priority and Fairness flow schemas (`kubectl get flowschemas`, `kubectl get prioritylevelconfigurations`) — the operator's service account was falling into the `global-default` priority level with a concurrency share of only 5, creating a queue backlog that also delayed interactive user requests sharing the same bucket.
- **Resolution:** Patched the operator to use informers with proper cache and field selectors; created a dedicated `FlowSchema` + `PriorityLevelConfiguration` for the operator's service account with its own concurrency envelope so its LIST storms could not bleed into the `kubectl` interactive bucket.
- **Secondary finding:** Node kubelets were also doing aggressive certificate rotation polling because `rotateCertificates` combined with a short `kubelet-client-certificate` TTL was generating hundreds of `CertificateSigningRequest` creates per minute — resolved by extending the kubelet certificate TTL in the EKS managed node group's bootstrap config.
- **Preventive controls:** Added CloudWatch alarms on `APIServer RequestLatency p99 > 2s` and `etcd_request_duration_seconds p99 > 500ms`; enforced per-service-account APF flow schemas for all controllers via GitOps; added load testing of API server in the pre-production environment as part of operator release gates.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level init container and sidecar lifecycle safety — ensuring dependency ordering, crash loop prevention, and graceful coordinated shutdown?

**Design and enforcement approach:**

- **Dependency ordering with init containers:** Model hard startup dependencies (schema migrations, config fetch, Vault secret injection) as init containers with explicit `restartPolicy: Never` and idempotent logic; enforce via OPA/Gatekeeper policies that workloads with known DB-dependent images must declare a corresponding migration or readiness init container.
- **Native sidecar graduation (Kubernetes 1.29+/EKS 1.29+):** Use the promoted `initContainers` with `restartPolicy: Always` for sidecars (e.g., Envoy, OTEL Collector, Fluent Bit) so they start before app containers and, critically, terminate *after* them — eliminating the classic race condition where a logging sidecar exits before the app finishes flushing logs.
- **Crash loop prevention:** Set `startupProbe` with generous `failureThreshold` × `periodSeconds` on init containers doing slow network operations; cap init container resource requests tightly to prevent a runaway init loop from consuming node resources; use `terminationMessagePath` and `terminationMessagePolicy: FallbackToLogsOnError` to surface crash reasons without manual log diving.
- **Graceful coordinated shutdown:** Set `terminationGracePeriodSeconds` at the Pod level to be longer than the slowest sidecar drain time (e.g., Envoy's `--drain-time-s`); use a `preStop` hook on the main container to sleep briefly (typically 5 s) so Envoy finishes in-flight requests before the app exits; validate this with load tests and chaos experiments injecting pod terminations under traffic.
- **Admission enforcement:**


---

## 🗓️ Added 2026-10-27 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-27 19:48 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level topology spread constraints to guarantee high availability across zones and nodes at scale?

**Model Answer:**

Topology spread constraints are the primary mechanism, but without guardrails they are often misconfigured or omitted entirely. A robust strategy layers several controls:

- **Admission enforcement:** Deploy an OPA/Gatekeeper or Kyverno policy that requires every `Deployment`, `StatefulSet`, and `DaemonSet` with `replicas > 1` to declare at least one `topologySpreadConstraint` scoped to `topology.kubernetes.io/zone` with `whenUnsatisfiable: DoNotSchedule` (or `ScheduleAnyway` for best-effort tiers).
- **Policy library:** Maintain a curated library of constraint templates (zone spread, node spread, combined) versioned in Git; teams select the appropriate template rather than authoring raw YAML.
- **Karpenter alignment:** Ensure Karpenter NodePools cover all three (or more) AZs and carry matching zone labels; a spread constraint referencing zones that have no schedulable capacity silently falls back—alert on `FailedScheduling` events citing topology reasons.
- **Drift detection:** A weekly CI job renders all live workload specs, evaluates spread constraints against actual node topology, and files tickets for non-compliant owners.
- **Testing in staging:** Chaos experiments (pod termination per zone, AZ-level node drain) validate that spread constraints actually prevent single-zone concentration before production promotion.
- **Metrics:** Export `kube_pod_info` with node and zone labels to Prometheus; a Grafana dashboard shows per-workload AZ distribution and fires alerts when any zone holds > 60% of a deployment's replicas.

---

### Q: A production EKS cluster's Control Plane logs show a sudden flood of `certificatesigningrequests` from kubelets causing API server saturation. What is the likely root cause and how do you remediate it?

**Model Answer:**

The most common root cause is a **mass node replacement event** (Karpenter NodePool update, managed node group rolling update, or an ASG launch template change) where hundreds of nodes simultaneously bootstrap and each kubelet issues a CSR for its serving certificate via the TLS bootstrapping flow. Secondary causes include a bug in a custom node-init script causing kubelet restarts in a tight loop, or an expired cluster CA forcing all nodes to re-request certificates.

**Immediate triage:**
1. `kubectl get csr --sort-by=.metadata.creationTimestamp` — identify volume and originating nodes.
2. Check API server `apiserver_request_total` and `apiserver_current_inflight_requests` metrics; correlate with node launch timestamps.
3. Inspect kubelet logs on affected nodes for repeated `waiting for CSR to be approved` or `certificate expired` messages.

**Remediation:**
- If rolling update triggered it, pause the update (`aws eks update-nodegroup-config` with `maxUnavailable=0` or Karpenter disruption budget set to 0) to stop new node churn.
- Auto-approve non-malicious serving CSRs via `kube-controller-manager`'s `csrapproving` controller (enabled by default on EKS for `kubernetes.io/kube-apiserver-client-kubelet` signers) — verify it is running and not backlogged.
- Apply API Priority and Fairness (APF) flow schema to deprioritize CSR requests below critical workload traffic.
- Long-term: stagger node replacements (maxSurge/maxUnavailable limits, Karpenter `disruption.budgets`), and pre-warm certificate rotation before mass rollouts.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level readiness and liveness probe standards to prevent cascading failures during deployments and traffic spikes?

**Model Answer:**

Poorly configured probes are a leading cause of both deployment-time outages (liveness kills slow-starting pods) and traffic-spike cascades (readiness passes too early). The strategy covers policy, standards, and runtime observability:

- **Standards definition:** Publish an opinionated probe standard per workload tier: HTTP services must declare a `/healthz` liveness probe with `initialDelaySeconds` ≥ application p99 cold-start time, `failureThreshold` ≥ 3, and a `/readyz` readiness probe that gates on dependency health (DB connectivity, cache warm). Startup probes are mandatory for workloads with >10s cold starts.
- **Admission policy:** Kyverno `ClusterPolicy` enforces that all containers in `Running`-class workloads declare both liveness and readiness probes; violations block deployment. Warn-mode policies flag overly aggressive settings (`periodSeconds < 5`, `failureThreshold < 2`).
- **Probe correctness testing:** Staging pipeline step uses `kube-score` and custom scripts to simulate probe failure scenarios (kill dependency, inject latency) and assert the pod does not receive traffic and does not enter a restart loop.
- **Traffic guard:** Pair readiness probes with `minReadySeconds` and `progressDeadlineSeconds` on Deployments; ALB target group `deregistrationDelay` must exceed the readiness probe's worst-case propagation time to avoid 502s during rolling updates.
- **Runtime alerting:** Alert on pods with `restartCount > 5` in 10 minutes (liveness probe misconfiguration signal) and on pods cycling between `Running` and `NotReady` more than 3 times per hour (readiness flap signal).
- **Quarterly review:** Automated report of probe configurations sorted by restart frequency surfaces candidates for tuning; reviewed in a reliability guild meeting.

---

### Q: Describe a situation where an EKS cluster passed all automated compliance scans but was later found to have a significant security gap. What happened and what architectural changes did you make?

**Model Answer:**

**Situation:** A fintech cluster running CIS EKS Benchmark scans via `kube-bench` consistently scored 98%. During a purple-team exercise, the security team demonstrated that a compromised application pod in namespace `payments` could exfiltrate data by calling the EC2 Instance Metadata Service (IMDS) on the underlying node, retrieving the node's instance profile credentials, and assuming roles far beyond the pod's intended IRSA scope.

**Why scans missed it:** `kube-bench` validated that IMDSv2 was required (`HttpTokens: required`) on the launch template—which was true—but the application container was still able to call IMDS because the node's IMDSv2 hop limit was set to `2`, allowing pod-level access. The benchmark only checked `HttpTokens`, not `HttpPutResponseHopLimit`.

**Root cause:** Default EKS managed node group launch templates set `HttpPutResponseHopLimit=2` to support Docker-in-Docker use cases; the team had not overridden this.

**Remediation and architectural changes:**
1. Immediately patched all node launch templates to `HttpPutResponseHopLimit=1`, rolling out via managed node group updates; this blocks IMDS access from pods while preserving node-level access.
2. Added a compliance-as-code check (AWS Config custom rule + Terraform policy-as-code in CI) specifically asserting `HttpPutResponseHopLimit == 1` on every launch template used by EKS node groups.
3. Deployed a network policy (using VPC CNI network policy) blocking egress to `169.254.169.254/32` from all namespaces except `kube-system`.
4. Extended the purple-team exercise scope to include IMDS abuse, IRSA token theft, and etcd snapshot access as explicit test cases in the quarterly adversarial review cycle.
5. Published an internal post-mortem emphasizing that benchmark compliance scores are necessary but not sufficient—threat-model-driven adversarial testing must complement them.


---

## 🗓️ Added 2026-10-28 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-28 20:04 -->

### Q: A production EKS cluster's etcd-backed API server is showing increasing p99 request latency (>2 seconds) during peak hours, yet node count and workload count have not significantly changed. How do you diagnose and resolve this?

**Diagnosis approach:**
- Enable and review API server audit logs (via CloudWatch Logs) for high-volume callers — look for controllers, operators, or custom workloads performing excessive LIST/WATCH calls without proper label selectors (i.e., unfiltered watches on large resource sets).
- Check CloudWatch metrics `apiserver_request_duration_seconds` broken down by verb and resource; LIST on large collections (Pods, Events, ConfigMaps) is the most common culprit.
- Inspect `apiserver_watch_events_total` and `etcd_object_counts` — runaway Event objects or unbounded CRD instance growth dramatically inflates etcd response sizes.
- Use `kubectl top` and `kubectl get --raw /metrics` to examine `etcd_request_duration_seconds_bucket` and identify slow etcd operations vs. slow API server processing.

**Resolution strategies:**
- Add `--event-ttl` tuning (default 1h) and enforce namespace-level ResourceQuotas on Events via a custom admission webhook.
- Refactor LIST-heavy controllers to use informers with shared caches rather than direct API polling.
- Enable API Priority and Fairness (APF) `FlowSchema` and `PriorityLevelConfiguration` objects to rate-limit low-priority callers (e.g., CI tooling) without starving critical system components.
- For persistent etcd bloat, compact and defragment etcd via AWS Support on managed control planes — and set up CloudWatch alarms on `etcd_db_total_size_in_bytes`.
- Long-term: audit all installed operators for controller-runtime cache scope and restrict watched namespaces where full-cluster watches are unnecessary.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level GPU resource allocation, isolation, and observability at scale — including time-slicing, MIG partitioning, and cost attribution?

**Provisioning and isolation:**
- Use Karpenter NodePool with `nvidia.com/gpu` resource requirements and instance-type constraints (p3, p4d, g5) matched to workload profiles; label nodes by GPU model for precise scheduling via `nodeAffinity`.
- For multi-tenant GPU sharing, deploy the NVIDIA Device Plugin with time-slicing configuration (`nvidia.com/gpu: N` replicas per physical GPU) via ConfigMap; for A100 instances, prefer MIG partitioning (e.g., `1g.5gb` profiles) to provide hard memory isolation between tenants.
- Enforce GPU quotas per namespace via ResourceQuota (`requests.nvidia.com/gpu`) and pair with a validating webhook that rejects GPU workloads lacking explicit `limits.nvidia.com/gpu` declarations to prevent unbounded allocation.

**Observability and cost attribution:**
- Deploy DCGM Exporter as a DaemonSet on GPU nodes and scrape metrics (GPU utilization, memory used, SM occupancy, NVLink throughput) into Prometheus; surface via Grafana dashboards scoped per namespace/team label.
- Enrich node labels with team/cost-center tags propagated via Karpenter NodeClass EC2 tags; use Kubecost or OpenCost to join GPU-hour consumption with AWS pricing for per-team chargeback.
- Alert on GPU utilization <10% sustained over 30 minutes to identify idle reserved GPU pods consuming expensive capacity, and integrate with a Slack/Jira workflow to prompt rightsizing.

**Safety guardrails:**
- Gate GPU workload scheduling via a Gatekeeper OPA policy requiring a `gpu-workload-approved` annotation set only by platform team admission; prevents ad-hoc GPU requests from inflating costs.
- Use PodDisruptionBudgets and `preemptionPolicy: Never` for long-running training jobs to prevent Karpenter consolidation from evicting multi-hour runs mid-epoch.

---

### Q: Describe a situation where EKS workloads using AWS Secrets Manager via the Secrets Store CSI Driver began experiencing intermittent pod startup failures in production. How did you diagnose and resolve it?

**Situation:** A payments service using the Secrets Store CSI Driver (`secrets-store.csi.k8s.io`) with the AWS provider began seeing pods stuck in `ContainerCreating` for 2–8 minutes during peak deployment windows, causing SLA breaches.

**Diagnosis:**
- `kubectl describe pod` showed the CSI driver volume mount timing out; the event log contained `failed to fetch secret from Secrets Manager: ThrottlingException`.
- AWS CloudTrail confirmed `GetSecretValue` calls from the IRSA-bound service account were hitting the default Secrets Manager regional TPS limit (10,000 TPS per region, but per-secret limits apply at a lower tier for burst).
- The spike coincided with a large deployment rollout where 200+ pod replicas were starting simultaneously, each fetching the same secret independently on mount.
- CSI driver logs (`kubectl logs -n kube-system -l app=secrets-store-csi-driver`) confirmed no caching was enabled — every pod mount triggered a live API call.

**Resolution:**
- Enabled the CSI driver's `rotation-poll-interval` and set `SecretProviderClass` with `refreshInterval` to allow the driver to cache secret values node-locally, reducing per-pod API calls to one per node per interval.
- Implemented a staggered rollout strategy (maxSurge 10%, maxUnavailable 0%) to spread pod starts over time, reducing simultaneous secret fetches.
- Created a thin Kubernetes Secret syncing sidecar pattern: the CSI driver syncs the secret to a native Kubernetes Secret (using `secretObjects` in `SecretProviderClass`), and subsequent pods consume the K8s Secret directly — eliminating per-pod AWS API calls entirely for non-rotation-sensitive workloads.
- Added CloudWatch alarms on `SecretsManager` `ThrottleCount` metric scoped to the cluster's IAM role prefix as an early warning.

---

### Q: How do you design an EKS strategy for managing and enforcing cluster-wide API server admission webhook hygiene — ensuring webhooks do not become single points of failure or introduce latency regressions?

**Reliability architecture:**
- All `MutatingWebhookConfiguration` and `ValidatingWebhookConfiguration` objects must declare `failurePolicy: Fail` only for security-critical webhooks (e.g., OPA Gatekeeper, Kyverno policy enforcement); non-critical webhooks (cost labeling, annotation enrichment) must use `failurePolicy: Ignore` to prevent cluster-wide pod scheduling disruption if the webhook backend is unavailable.
- Set `timeoutSeconds` conservatively (≤5s for validating, ≤3s for mutating) and configure webhook backends as Deployments with PodDisruptionBudgets, anti-affinity across AZs, and HPA to handle admission burst during large rollouts.
- Use `namespaceSelector` and `objectSelector` to scope webhooks narrowly — a webhook watching all namespaces on all resource types is a correctness risk and a latency risk; exclude `kube-system` and critical add-on namespaces explicitly.

**Observability and governance:**
- Instrument webhook backends with histograms on admission decision latency; surface via Prometheus/Grafana and alert if p99 exceeds 1 second — API server adds webhook latency directly to user-facing request latency.
- Add a CI/CD gate that runs `kubectl apply --dry-run=server` against a staging cluster with all webhooks active before promoting any webhook configuration change to production, catching unintended scope expansions.
- Maintain a webhook inventory in Git (GitOps-managed via Flux/ArgoCD); any new `MutatingWebhookConfiguration` or `ValidatingWebhookConfiguration` requires a platform team PR review verifying scope, failure policy, timeout, and HA configuration of the backend.
- Periodically run a chaos test (using a controlled experiment) that terminates all webhook backend pods during off-peak hours to validate `failurePolicy: Ignore` webhooks truly degrade gracefully and `failurePolicy: Fail` webhooks surface alerts without causing unrecoverable cluster state.


---

## 🗓️ Added 2026-10-29 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-29 20:03 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes event-driven autoscaling (KEDA) safely at scale — including scaler hygiene, scaling floor/ceiling governance, and preventing runaway scaling cascades?

**Model Answer:**

- **Scaler governance via policy:** Enforce allowed scaler types (Kafka, SQS, Prometheus, etc.) and required `minReplicaCount`/`maxReplicaCount` bounds using OPA/Gatekeeper or Kyverno policies — reject `ScaledObjects` with `maxReplicaCount` above a namespace-level cap or with `minReplicaCount: 0` for latency-sensitive services.
- **HPA coexistence guard:** Block simultaneous HPA and KEDA `ScaledObject` targeting the same workload via admission webhook; KEDA manages its own HPA under the hood, and a duplicate HPA causes conflicting scaling decisions.
- **Scaler credential isolation:** Each KEDA `TriggerAuthentication` must reference a namespace-scoped IRSA or ExternalSecret; block `ClusterTriggerAuthentication` for team workloads to prevent cross-tenant credential leakage.
- **Cooldown and polling hygiene:** Mandate `pollingInterval ≥ 15s` and `cooldownPeriod ≥ 60s` in policy to prevent thrashing; for SQS scalers, require `scaleOnInFlight: false` where job idempotency is unverified.
- **Runaway cascade prevention:** Set per-namespace `ResourceQuota` on pod count; Karpenter `NodePool` limits act as a secondary ceiling so a runaway `ScaledObject` cannot exhaust cluster capacity.
- **Observability:** Export KEDA operator metrics (`keda_scaler_metrics_value`, `keda_scaled_object_errors`) to Prometheus; alert on sustained scaler errors or on replicas hitting `maxReplicaCount` for more than 5 minutes (capacity planning signal).
- **Chaos validation:** Periodically inject artificial queue depth spikes in staging to verify scaling ceilings hold and that downstream dependencies (databases, external APIs) are protected by circuit breakers before KEDA scales into them.

---

### Q: A production EKS cluster's Kubernetes API server audit logs show a sustained, high-volume stream of `PATCH` requests against `leases.coordination.k8s.io` from a single controller, causing API server request queue saturation. How do you diagnose and resolve this?

**Model Answer:**

The `coordination.k8s.io/v1` Lease resource is used for leader election and node heartbeats; an abnormal PATCH flood almost always points to one of three causes: a controller stuck in a tight leader-election retry loop, a broken node heartbeat path, or a misbehaving custom controller.

**Diagnosis steps:**
1. Parse audit logs filtering `verb=patch`, `resource=leases` — extract `user.username` / `serviceAccountName` and `objectRef.name` to identify the specific controller and which Lease object is being hammered.
2. Check if the Lease's `holderIdentity` is toggling rapidly — a sign that two replicas of a controller are fighting for leadership, often due to a misconfigured `leaseDuration`/`renewDeadline`/`retryPeriod` triple.
3. If the source is `system:node:<name>`, the kubelet's lease renewal is broken — check the node's kubelet logs for `failed to update node lease` and verify VPC DNS / API server endpoint reachability from that node.
4. Correlate with API server `apiserver_request_total` and `apiserver_current_inflight_requests` metrics to quantify queue pressure.

**Resolution:**
- For a misbehaving custom controller: patch its `Deployment` to scale to 0 immediately to stop the flood, then fix `leaseDuration` (typically 15s), `renewDeadline` (10s), `retryPeriod` (2s) per upstream defaults.
- Apply a `PriorityLevelConfiguration` (APF) to rate-limit lease PATCH requests from that `ServiceAccount` to protect other API consumers while the fix is deployed.
- For node heartbeat issues: cordon and drain the affected node, recycle it, and verify kubelet config `nodeStatusUpdateFrequency` and `nodeLeaseDurationSeconds` match cluster defaults.
- Post-incident: add an alert on `rate(apiserver_audit_event_total{resource="leases",verb="patch"}[1m]) > threshold` segmented by user.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level data-plane traffic observability using AWS VPC flow logs, combined with Kubernetes context enrichment, to enable per-workload network forensics?

**Model Answer:**

- **VPC Flow Logs → Kubernetes context gap:** Flow logs capture IP-level traffic but are pod-IP-unaware natively; bridge this by building a continuous IP-to-pod mapping pipeline — stream ENI/pod IP assignments from the VPC CNI (via `aws-node` or Karpenter node events) into a lookup store (DynamoDB or OpenSearch), keyed by `(srcIP, timestamp_range) → {namespace, pod, node, workloadName}`.
- **Enrichment pipeline:** Publish VPC Flow Logs to S3 or CloudWatch Logs, then use a Lambda or Kinesis Data Firehose processor that joins each flow record against the IP-to-pod mapping table, emitting enriched records with `k8s.namespace`, `k8s.workload`, and `k8s.node` dimensions into OpenSearch or S3 for Athena queries.
- **Per-workload dashboards:** Build Grafana or OpenSearch dashboards showing per-namespace/per-workload bytes-in, bytes-out, unique destination IPs, and reject-action flows — the latter indicates NetworkPolicy or security group rule hits, valuable for both operations and compliance.
- **Anomaly detection:** Feed enriched flows into GuardDuty (which now natively supports EKS runtime and network signals) and add custom Athena scheduled queries to detect workloads communicating with new external CIDRs or exhibiting sudden egress volume spikes.
- **Forensic retention:** Store raw flow logs in S3 Intelligent-Tiering with a 13-month retention policy (common compliance requirement); enriched metadata in OpenSearch with 90-day hot retention; configure index lifecycle management to roll to cold/frozen tiers.
- **Governance:** Enforce via SCP that all EKS VPCs have flow logs enabled at `ALL` traffic level and published to a centralized security account S3 bucket, preventing teams from disabling them.
- **Operational tooling:** Maintain a runbook that uses Athena queries parameterized by pod name + time window to reconstruct full network conversation history during a security incident, including lateral movement detection across namespace boundaries.

---

### Q: Describe a situation where an EKS cluster upgrade from a minor version (e.g., 1.28 → 1.29) caused a previously healthy admission webhook to begin silently rejecting legitimate workload mutations, resulting in deployment failures that bypassed standard rollout monitoring.

**Model Answer:**

**Situation:** During a 1.28 → 1.29 upgrade on a multi-team production cluster, several teams began reporting that new `Deployment` rollouts completed the `kubectl apply` step without error but pods were never created — `ReplicaSets` showed 0 ready replicas and no events, which meant standard deployment progress monitors reported success.

**Root cause:** A mutating admission webhook (injecting Vault sidecar) had `failurePolicy: Fail` and a `matchPolicy: Equivalent` configuration. Kubernetes 1.29 changed the internal serialization version for certain `apps/v1` subfields; the webhook's deserialization library (an older version of `k8s.io/client-go`) could not parse the new API request body format, returning a 500 — causing the API server to treat the mutation as failed and silently drop the object creation without surfacing an event visible to the deploying team.

**Detection:** The break was found by correlating API server audit logs (`annotations.admission.webhook.admission.k8s.io/mutated` absent for expected webhook) with the webhook server's own logs showing deserialization panics — two data sources teams were not routinely monitoring.

**Resolution:**
- Immediately patched the webhook


---

## 🗓️ Added 2026-10-30 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-30 19:50 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level pod security context hardening at scale — including `seccompProfile`, `capabilities`, `runAsNonRoot`, and `readOnlyRootFilesystem` — across hundreds of namespaces without breaking existing workloads?

**Model Answer:**

Start by auditing the current state using `kubectl get pods -A -o json` piped through tools like `kubescape` or `polaris` to baseline which workloads violate target security context standards. Enforce standards progressively using Kubernetes Pod Security Standards (`restricted` mode) at the namespace level, beginning with `warn` and `audit` modes before switching to `enforce` — this surfaces violations without breakage.

- Use OPA Gatekeeper or Kyverno to enforce granular policies beyond what PSS covers (e.g., specific seccomp profiles, capability allowlists), with `exclude` rules for legacy namespaces during migration windows.
- Deliver approved `seccompProfile: RuntimeDefault` or custom profiles via node-level seccomp directories mounted by DaemonSet, and validate enforcement via Falco runtime alerts.
- For `readOnlyRootFilesystem`, work with application teams to redirect writable paths to `emptyDir` or ephemeral volumes — automate detection of filesystem writes via eBPF tracing (Tetragon) during staging.
- Gate CI/CD pipelines with `conftest` or Kyverno CLI to reject non-compliant manifests before merge.
- Track remediation progress per namespace in a dashboard (e.g., Grafana + OPA audit results exported as metrics) so teams have SLA accountability.
- Behavioral angle: Frame the rollout as a platform enablement program, not a security mandate — provide golden path Helm chart templates that are pre-hardened so teams adopt correct patterns by default.

---

### Q: A production EKS cluster's cross-AZ pod-to-pod traffic costs are significantly higher than expected, despite Topology Aware Routing being enabled. Walk through how you diagnose and resolve this.

**Model Answer:**

Topology Aware Routing (TAR) relies on the `EndpointSlice` controller annotating endpoints with zone hints, but several conditions silently disable it: if endpoint count is too low per zone, if zone imbalance exceeds a threshold, or if the `service.kubernetes.io/topology-mode: Auto` annotation is missing or overridden. Start by inspecting `EndpointSlices` with `kubectl get endpointslices -o yaml` and verify `hints.forZones` is populated on each endpoint.

- Check kube-proxy or AWS VPC CNI (if using native routing) logs for warnings like "topology aware routing disabled due to insufficient endpoints per zone."
- Use VPC Flow Logs or the AWS Cost Explorer "Data Transfer" dimension filtered by AZ to confirm which specific service-to-service flows are crossing AZ boundaries.
- If TAR hints are absent, the fix is ensuring at least 3 replicas spread across 3 AZs and that `topologySpreadConstraints` align with the service's zone distribution.
- For AWS Load Balancer Controller-fronted services, ensure target group zone affinity (`aws-load-balancer-target-group-attributes: load_balancing.cross_zone.enabled=false`) is set correctly at the NLB/ALB level.
- Consider Istio or AWS App Mesh locality-weighted load balancing as an alternative that gives finer-grained control with explicit priority/failover semantics.
- After fixes, validate with a synthetic traffic test and re-examine Flow Logs to confirm intra-AZ traffic percentage has increased before closing the incident.

---

### Q: Describe a situation where EKS workloads using IAM Roles for Service Accounts (IRSA) worked correctly in one AWS region but silently failed in a newly launched region, causing AWS SDK calls to return `AccessDenied` errors despite identical Terraform configurations.

**Model Answer:**

This failure pattern almost always traces to the OIDC provider ARN mismatch or the IAM trust policy referencing the wrong OIDC issuer URL. Each EKS cluster has a unique OIDC issuer URL (even if cluster names match across regions), and the IAM role trust policy's `StringEquals` condition on `token.actions.githubusercontent.com` or the cluster's OIDC URL must exactly match the new cluster's issuer.

- **Root cause I encountered:** Terraform modules used a hardcoded OIDC provider ARN from the source region rather than computing it dynamically from `aws_eks_cluster.cluster.identity[0].oidc[0].issuer` — the new region's cluster registered a different OIDC thumbprint, and the IAM OIDC provider was never created in the new region's AWS account.
- Verified by running `aws iam list-open-id-connect-providers` in the target region — the provider was absent.
- Fix: Added a `aws_iam_openid_connect_provider` resource per region in Terraform, feeding the thumbprint from an HTTPS TLS certificate retrieval data source; trust policies were updated to reference the correct per-region provider ARN.
- Additionally audited for the `sts:AssumeRoleWithWebIdentity` condition using `aws:RequestedRegion` which can block cross-region STS calls if set incorrectly in SCPs.
- Post-fix: Added a Terraform test (`terratest`) that asserts OIDC provider existence in every target region as a deployment gate.
- Behavioral lesson: Cross-region expansion of EKS often exposes implicit regional dependencies that single-region Terraform modules paper over — build explicit regional resource creation into your module contract.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes API client rate-limit safety — preventing individual controllers, operators, or application pods from exhausting API server request quotas and causing cluster-wide control-plane degradation?

**Model Answer:**

API server overload from misbehaving clients is a class-1 reliability risk in large EKS clusters. The strategy operates across detection, prevention, and architectural layers:

**Detection:**
- Enable API server audit logs and ship them to CloudWatch Logs Insights or OpenSearch; query for top `userAgent` + `verb` + `resource` combinations by request count per minute to identify abusive clients.
- Expose `apiserver_request_total` and `apiserver_current_inflight_requests` metrics via CloudWatch Container Insights or a Prometheus scrape of the managed control plane proxy endpoint; alert when inflight requests exceed 70% of the `--max-requests-inflight` limit (default 400).

**Prevention:**
- Enforce client-side rate limiting by auditing all in-cluster controllers and operators for `client-go` `QPS` and `Burst` settings; set sane defaults (e.g., QPS≤50, Burst≤100) in Helm chart values and validate via OPA/Kyverno on controller Deployment manifests.
- Use Kubernetes Priority and Fairness (APF) — configure `FlowSchemas` and `PriorityLevelConfigurations` to bucket workloads (e.g., system controllers, user operators, application pods) with guaranteed shares and queue limits so no single flow starves others.
- Restrict application pods from directly calling the API server unless necessary; use RBAC to limit `ServiceAccount` permissions and deploy sidecar proxies (e.g., `kube-rbac-proxy`) that enforce per-client rate limits before requests reach the API.

**Architecture:**
- Offload read-heavy patterns (e.g., config watching) to dedicated caches using `SharedInformerFactory` or operator-sdk's cached client — never raw `List` calls in hot loops.
- For multi-tenant clusters, assign each tenant's operators to distinct `FlowSchema` buckets with metered quotas enforced at the APF layer.
- Regularly run `kubectl get --raw /debug/api_priority_and_fairness/dump_priority_levels` to inspect live queue depths and tune `PriorityLevelConfiguration` limits proactively.


---

## 🗓️ Added 2026-10-31 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-31 19:04 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes resource requests and limits auto-rightsizing — including VPA adoption, safety guardrails, and continuous feedback loops?

**Key points an interviewer wants to hear:**

- Deploy **Vertical Pod Autoscaler (VPA)** in `Off` or `Initial` mode first to gather recommendations without live mutations; use `Auto` mode only after validating recommendation quality per workload class (stateless vs. stateful).
- Integrate VPA recommendation data into a **GitOps feedback loop**: a controller (or custom operator) reads VPA `status.recommendation` and opens PRs against Helm values, allowing human review before merging to production.
- Enforce **minimum and maximum bounds** via VPA `resourcePolicy.containerPolicies` to prevent runaway recommendations; pair with `LimitRange` objects per namespace to provide a secondary backstop.
- For workloads where VPA restarts are unacceptable (e.g., low-replica stateful sets), use VPA in `Off` mode and export recommendations to Grafana/CloudWatch dashboards as advisory metrics for platform engineers.
- Run **Goldilocks** (Fairwinds) as a visualization layer across namespaces to give teams a self-service view of rightsizing opportunities, reducing the toil burden on the platform team.
- Gate VPA `Auto` mode adoption using a **MutatingWebhookConfiguration** policy (via OPA/Kyverno): only allow VPA mutation for workloads that carry an explicit opt-in annotation and have ≥2 replicas, preventing single-replica downtime.
- Define SLOs around rightsizing: target <5% OOMKilled rate and <10% CPU throttling ratio per service, measured in Prometheus, with alerts that trigger a rightsizing review cycle.

---

### Q: A production EKS cluster's Service Account Token Volume Projection (OIDC-based IRSA) tokens are intermittently rejected by the AWS STS `AssumeRoleWithWebIdentity` call — pods are failing with `InvalidIdentityToken` errors despite correct IAM role trust policies. How do you diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **First check clock skew**: `InvalidIdentityToken` from STS most commonly means the JWT `iat`/`exp` claims are outside STS's acceptable window (±5 minutes). Validate NTP/chrony status on nodes with `chronyc tracking`; EC2 instances should use the Amazon Time Sync Service (`169.254.169.123`).
- Inspect the projected token's actual content: `kubectl exec` into a failing pod and decode the token at `/var/run/secrets/eks.amazonaws.com/serviceaccount/token` with `jwt decode` to compare `iss`, `aud`, and expiry claims against what EKS OIDC is expected to emit.
- Verify the **EKS OIDC provider endpoint** is reachable and its thumbprint matches the IAM OIDC provider configuration in the AWS account; a thumbprint mismatch after a root CA rotation by EKS causes silent rejections.
- Check `expirationSeconds` on the projected volume — if set too aggressively short (e.g., 600s), kubelet token rotation races with the STS call window, especially under high pod churn. Set to ≥86400s for most workloads.
- Review **STS regional endpoint usage**: pods should call `sts.<region>.amazonaws.com` (regional endpoint) rather than the global endpoint to avoid cross-region latency and quota issues; configure via `AWS_STS_REGIONAL_ENDPOINTS=regional` environment variable in pod specs.
- If the issue is intermittent and correlated with node replacement (Karpenter/node groups), verify that new nodes join with the correct `--hostname-override` and that kubelet's OIDC token signing path is consistent — node bootstrap script errors can cause token issuer mismatch.
- Remediate systematically: enforce NTP via a DaemonSet health check, pin `expirationSeconds`, and add a CloudWatch alarm on STS `InvalidIdentityToken` error rate scoped to your EKS role ARNs.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes scheduler extender and custom scheduling logic — including bin-packing, workload-aware placement, and safe scheduler customization at scale?

**Key points an interviewer wants to hear:**

- Prefer **Kubernetes Scheduling Framework plugins** (in-tree via `KubeSchedulerConfiguration`) over deprecated scheduler extenders for new logic; extenders add HTTP round-trip latency per scheduling cycle and are a scaling bottleneck at high pod churn rates.
- For bin-packing (cost reduction), switch the default scoring plugin from `LeastAllocated` to **`MostAllocated`** via `KubeSchedulerConfiguration` `pluginConfig`; validate against your Karpenter/CA node provisioning logic to ensure it doesn't conflict with consolidation behaviors.
- Deploy a **secondary scheduler** for specialized workloads (e.g., ML batch jobs, GPU workloads) using a separate `Deployment` with a distinct `schedulerName`; this isolates custom scheduling risk from the default scheduler serving production traffic.
- Use **`NodeAffinity`, `TopologySpreadConstraints`, and `PodAffinity`** as the first line of placement control before writing custom logic — most placement requirements can be expressed declaratively and are enforced without scheduler modification.
- Enforce `schedulerName` correctness at admission time using Kyverno policies: prevent arbitrary workloads from opting into custom schedulers without an explicit platform-team approval label, avoiding accidental misconfiguration.
- Monitor scheduler health via its `/metrics` endpoint: track `scheduler_scheduling_duration_seconds` p99, `scheduler_pending_pods`, and `scheduler_framework_extension_point_duration_seconds` per plugin — set alerts for p99 >500ms as an indicator of extender or plugin pathology.
- Test custom scheduler logic in a **staging cluster with production-representative load** using tools like `kube-scheduler-simulator` before rollout; roll out changes via a secondary scheduler first, migrate a canary workload, then promote.

---

### Q: Describe a situation where EKS cluster upgrades were executed successfully at the control plane level but caused widespread workload disruption due to deprecated API version removals. How did you detect, remediate, and prevent recurrence?

**Key points an interviewer wants to hear:**

- **Detection**: The disruption surfaced as Helm release failures and GitOps sync errors post-upgrade, with errors like `no kind "Ingress" is registered for version "networking.k8s.io/v1beta1"`. Audit logs and Helm history confirmed manifests still used removed API versions.
- **Root cause**: Teams had not run pre-upgrade API deprecation scans; the control plane upgrade (e.g., 1.21→1.22) silently removed `networking.k8s.io/v1beta1/Ingress` and `rbac.authorization.k8s.io/v1beta1`, which many Helm charts still referenced.
- **Immediate remediation**: Used `kubectl convert` and Helm `helm-mapkubeapis` plugin to rewrite stored manifests in-cluster; re-ran `helm upgrade` with corrected chart versions; for GitOps (ArgoCD/Flux), patched application manifests in source repos and force-synced.
- **Tooling adopted for prevention**: Integrated **`pluto`** (Fairwinds) and **`kubent`** (kube-no-trouble) into the CI pipeline to scan all Helm charts, raw manifests, and Helm release secrets in-cluster against the target Kubernetes version's removed/deprecated API list — failing the pipeline before any upgrade is approved.
- **Process change**: Established a mandatory **upgrade readiness gate**: 30 days before a planned control plane upgrade, all teams receive a deprecation report; platform engineering blocks the upgrade in the change management system until all deprecated API usage is resolved.
- **Behavioral/cultural change**: Created an internal ADR (Architecture Decision Record) mandating that all Helm chart upgrades pin to `v1` (stable) API versions and that chart authors run `pluto` locally via a pre-commit hook.
- **Ongoing governance**: Added a Kyverno `ClusterPolicy` in `audit` mode that warns on admission of manifests using any API version flagged as deprecated in the next two Kubernetes minor versions


---

## 🗓️ Added 2026-11-01 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-01 19:21 -->

### Q: A production EKS cluster's Karpenter-managed nodes are launching successfully, but you observe that a significant percentage of pods are landing on nodes that are immediately over-committed on memory within minutes of node registration. How do you diagnose and resolve this?

**Key diagnostic steps and resolution:**

- **Root cause vectors:** Karpenter bin-packs based on pod *requests*, not actual usage. If requests are set too low relative to real consumption, nodes appear schedulable but are immediately over-committed at the OS level.
- **Diagnosis:** Cross-reference `kubectl top nodes` actual usage vs. `kubectl describe node` allocatable/requested ratios; check Karpenter's `NodeClaim` events for the instance types selected and their allocatable memory after OS/DaemonSet reservation overhead.
- **DaemonSet overhead miscalculation:** Karpenter must account for DaemonSet resource requests when simulating bin-packing. Validate that all DaemonSets have accurate resource requests — unset or zero requests cause Karpenter to undercount overhead, leading to over-commitment at scheduling time.
- **Instance type selection:** If `NodePool` allows too many small instance types, Karpenter may pack many pods onto a small node; restrict instance families or set `minMemory` constraints to avoid pathological packing.
- **Resolution path:** Enforce accurate resource requests via VPA recommendation + OPA/Gatekeeper policy; configure Karpenter `kubeletConfig.systemReserved` and `kubeReserved` to correctly model non-pod memory; add `NodePool` weight or `limits` to preference larger instance types for memory-heavy workloads.
- **Preventive guardrails:** Implement VPA in `Audit` mode with alerting on pods whose actual usage exceeds requests by >150%; add Prometheus alerts on `kube_node_status_allocatable{resource="memory"}` vs. scheduled request sum per node.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes leader election safety — ensuring distributed controllers and operators do not experience split-brain or thundering-herd leader churn that causes production instability?

**Architecture and enforcement approach:**

- **Understand the mechanism:** Kubernetes leader election uses `Lease` objects (or older `ConfigMap`/`Endpoints`). Churn happens when lease duration, retry period, and renew deadline are poorly tuned or when API server latency spikes cause false lease expiry.
- **Standardized tuning policy:** Enforce via OPA/Gatekeeper or a custom admission webhook that validates leader election flags (`--leader-elect-lease-duration`, `--leader-elect-renew-deadline`, `--leader-elect-retry-period`) on known controller Deployments. AWS-recommended baseline: lease=15s, renew=10s, retry=2s — deviate only with documented justification.
- **Thundering-herd prevention:** When many replicas compete simultaneously (e.g., after a node failure), jitter in retry-period prevents simultaneous storms. Confirm operators use `k8s.io/client-go/tools/leaderelection` with jitter enabled; reject homegrown election loops via code review gates.
- **API server latency protection:** Leader election failures spike during API server pressure. Implement HPA/VPA on CoreDNS and monitor `apiserver_request_duration_seconds` p99; if it exceeds renew-deadline, false leader flips are guaranteed.
- **Multi-replica safety:** For critical operators (e.g., cert-manager, external-dns), run exactly 2 replicas across AZs with PDBs ensuring 1 always running; avoid 1-replica deployments that have zero HA, and avoid >3 replicas that amplify election noise.
- **Observability:** Alert on `leader_election_master_status` metric transitions > N per hour; correlate with API server audit logs for `leases` resource PATCH storms; use Prometheus `rate()` on lease updates to surface unhealthy controllers.
- **GitOps enforcement:** Codify approved leader election configurations in Helm chart defaults and block arbitrary overrides via OPA policies in CI pipelines.

---

### Q: Describe a situation where EKS workloads relying on AWS EFS (via the EFS CSI Driver) began experiencing severe I/O latency and mount failures intermittently. How did you diagnose it, and what architectural changes did you implement?

**Situation and diagnosis:**

- **Initial symptoms:** Pods reported `Input/output error` or hung in `ContainerCreating` with `MountVolume.SetUp failed`; others that were already running saw p99 file operation latency jump from <10ms to >5 seconds intermittently.
- **EFS CSI Driver investigation:** Checked `efs-csi-node` DaemonSet logs — found repeated `DescribeMountTargets` and `DescribeFileSystems` API calls throttled by EFS service; the driver was retrying aggressively, causing a backoff storm across hundreds of pods mounting simultaneously during a rolling deployment.
- **NFS connection exhaustion:** EFS uses NFSv4.1; each mount consumes a connection slot per mount target per AZ. With prefix-delegation CNI and dense pod counts per node, the per-mount-target connection limit was approached; confirmed via CloudWatch EFS `ClientConnections` metric.
- **Mount target AZ alignment:** Discovered several pods were mounting via a mount target in a different AZ due to a misconfigured `StorageClass` that lacked the `az` topology key, incurring cross-AZ NFS traffic and additional latency.

**Architectural remediation:**

- Switched `StorageClass` to use topology-aware provisioning with `volumeBindingMode: WaitForFirstConsumer` and added EFS mount target per AZ.
- Enabled EFS Access Points per team/namespace to provide isolation and reduce blast radius.
- Implemented a `ReadOnlyMany` access pattern for shared static assets, reducing active writer contention.
- Added exponential backoff + jitter in mount retry logic via EFS CSI Driver `mountOptions`; set `tls` and `iam` mount options explicitly to avoid negotiation overhead.
- Established CloudWatch alarms on EFS `PercentIOLimit` > 80% and `BurstCreditBalance` depletion to catch saturation before it causes failures.
- For latency-sensitive workloads, migrated to EBS (`gp3`) with `ReadWriteOnce` semantics, using EFS only for genuinely shared, throughput-tolerant workloads.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes finalizer hygiene — preventing stuck namespace deletions, orphaned cloud resources, and finalizer-related deadlocks in production?

**Strategy and enforcement design:**

- **Risk framing:** Finalizers on namespaces, PVCs, or custom resources that reference unavailable controllers cause indefinite blocking — a deleted namespace with a stuck finalizer can orphan all its resources and block GitOps reconciliation loops indefinitely.
- **Admission control:** Deploy an OPA/Gatekeeper or Kyverno policy that restricts which controllers may register which finalizers; block unknown or non-approved finalizer strings on Namespace, PVC, and CRD-backed resources at creation time.
- **Operator hygiene standards:** Require all internal operators to implement finalizer removal as idempotent and to handle the case where the external resource (e.g., an AWS resource) no longer exists — never block removal on a 404 from an AWS API; treat it as already cleaned up.
- **Deadlock detection:** Build a Prometheus-based alert that fires when any resource has had a non-empty `.metadata.finalizers` list for >N minutes in a `Terminating` state; surface this to on-call via PagerDuty with the specific resource and finalizer string.
- **Runbook for stuck resources:** Maintain a documented, access-controlled runbook for manual finalizer patching (`kubectl patch ... -p '{"metadata":{"finalizers":[]}}'`) requiring SRE approval, with the action audit-logged via CloudTrail through the EKS API server audit logs.
- **CRD lifecycle governance:** When deprecating a CRD, require a migration plan that includes finalizer draining before the controller is removed; enforce this in the platform team's change management process to prevent controller removal leaving zombie finalizers.
- **Testing:** Include finalizer-stuck scenarios in chaos engineering runbooks — deliberately terminate a controller while resources are deleting —


---

## 🗓️ Added 2026-11-02 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-02 22:59 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes NetworkPolicy-to-security-group (SGPP) migration — ensuring pods transition from namespace-level network controls to fine-grained Security Group per Pod (SGPP) isolation without traffic disruption?

**Key points an interviewer wants to hear:**

- **Assessment phase:** Audit all existing NetworkPolicies and identify workloads (Deployments, StatefulSets) that warrant per-pod SG isolation — typically those with direct RDS, ElastiCache, or MSK connectivity requirements where CIDR-based rules are insufficient.
- **Prerequisite enforcement:** Validate that all target node instance types support the `--enable-pod-eni` trunk interface feature; use a Karpenter or managed node group label requirement to ensure SGPP-capable instance families (e.g., `m5`, `c5`, excluding `t3`) are used for enrolled workloads.
- **Incremental rollout:** Annotate pods with `vpc.amazonaws.com/pod-eni: "true"` on a per-Deployment basis; shadow-mode test by running SGPP pods alongside namespace-policy-protected pods and validating connectivity with `netshoot` probes before removing legacy rules.
- **Admission control:** Deploy an OPA/Kyverno policy that enforces: (a) SGPP-enabled workloads must not simultaneously declare host-network mode, and (b) the correct `SecurityGroupPolicy` CRD exists before the annotated Deployment becomes Ready.
- **Capacity awareness:** Track branch ENI limits per node (e.g., `m5.xlarge` supports 14 branch ENIs); integrate a Kyverno check or custom admission webhook that rejects SGPP pod admission if the node's branch ENI capacity would be exceeded.
- **Observability:** Emit CloudWatch metrics on `SecurityGroupPolicy` reconcile errors and VPC CNI branch ENI allocation failures; alert on non-zero error rates to catch misconfigured CRDs before they silently block pod startup.
- **Rollback posture:** Maintain namespace-level NetworkPolicies in parallel until SGPP is validated; use a feature flag (label selector) on `SecurityGroupPolicy` objects to toggle enrollment without redeployment.

---

### Q: A production EKS cluster's Kubernetes Jobs and CronJobs are completing successfully per status, but downstream systems report missing or duplicated data artifacts — how do you systematically diagnose and remediate idempotency and exactly-once execution failures at the Job level?

**Key points an interviewer wants to hear:**

- **Root cause categories:** The issue is almost always one of: (a) `completions`/`parallelism` misconfiguration causing multiple pod replicas processing the same work unit, (b) Job controller restart mid-run creating a second Job Pod after a node failure (default `restartPolicy: OnFailure` + non-idempotent code), or (c) CronJob `concurrencyPolicy: Allow` permitting overlapping runs.
- **Immediate triage:** Cross-reference `.status.succeeded` count with actual artifact count in the downstream system; pull pod logs for all pods under the Job (including previously terminated ones via `kubectl logs --previous`) to identify duplicate execution windows; check Job controller events for `BackoffLimitExceeded` or pod recreation events.
- **CronJob concurrency fix:** Set `concurrencyPolicy: Forbid` for non-reentrant jobs; add a `startingDeadlineSeconds` to prevent missed-schedule backfill storms that can trigger multiple simultaneous runs after cluster disruption.
- **Idempotency enforcement in code:** Require all Job workloads to implement write-once semantics using conditional writes (S3 `If-None-Match`, DynamoDB conditional expressions, or database upserts with deduplication keys) — treat the Kubernetes Job guarantee as at-least-once, never exactly-once.
- **Pod failure policy (Kubernetes 1.26+):** Use `podFailurePolicy` with `action: Ignore` for transient infrastructure errors and `action: FailJob` for application-level errors to prevent unnecessary retries that amplify duplication.
- **Observability:** Instrument Jobs to emit a unique `run_id` (e.g., Job UID + attempt index via `JOB_COMPLETION_INDEX` env var) into all output artifacts; downstream consumers validate run_id uniqueness to detect duplicates before committing.
- **GitOps enforcement:** Add a CI lint step (conftest/OPA) that rejects CronJob manifests missing `concurrencyPolicy: Forbid` or `Forbid`-equivalent logic, and flags Jobs with `restartPolicy: OnFailure` without documented idempotency rationale.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes admission control layering — ensuring Validating and Mutating Webhooks from multiple controllers (Kyverno, OPA Gatekeeper, Istio, AWS ACK) compose safely without conflict, performance degradation, or silent policy gaps?

**Key points an interviewer wants to hear:**

- **Webhook inventory and ordering:** Maintain a GitOps-managed registry of all `MutatingWebhookConfiguration` and `ValidatingWebhookConfiguration` objects; use `reinvocationPolicy: IfNeeded` on mutating webhooks selectively to handle cases where Kyverno mutations must be visible to Istio's sidecar injector, and explicitly document the dependency order.
- **Conflict detection:** Run a periodic CI job using `kubectl diff` plus a synthetic test manifest library to detect when two mutating webhooks set conflicting values on the same field (e.g., Kyverno setting `securityContext.runAsUser` vs. an Istio webhook overriding it); alert on detected divergence.
- **Failure mode governance:** Audit all webhooks for `failurePolicy` settings — enforce `Ignore` only for non-security-critical webhooks (e.g., cost annotation injectors) and `Fail` for security-critical ones (PSS, image signing); document exceptions with approved rationale in Git.
- **Performance SLOs:** Instrument webhook p99 latency via API server audit logs (`responseStatus`, `requestReceivedTimestamp`); set a policy that any webhook exceeding 500ms p99 triggers a PagerDuty alert and automated review; use `timeoutSeconds` on each webhook to bound worst-case API server latency impact.
- **Namespace scoping and selector hygiene:** Scope webhooks to the minimum necessary namespace/label selectors; prevent webhook sprawl by requiring all new webhook registrations to go through an approval workflow that checks for selector overlap with existing webhooks.
- **Testing pipeline:** Maintain a webhook integration test suite (using `envtest` or a dedicated kind cluster) that replays representative manifests through the full webhook chain after any controller upgrade; gate EKS add-on upgrades (Kyverno, Gatekeeper) on passing this suite.
- **Silent gap detection:** Use Kyverno's `audit` mode to continuously scan existing resources for policy violations that `enforce` mode would have blocked — this surfaces gaps where webhook bypasses occurred (e.g., direct etcd writes, controller-created resources skipping admission).

---

### Q: Describe a situation where an EKS cluster's node group rolling update (AMI refresh) completed without errors, but a subset of workloads experienced elevated error rates for 10–20 minutes per node replacement cycle — how did you diagnose and permanently fix the disruption pattern?

**Key points an interviewer wants to hear:**

- **Symptom pattern:** Errors were correlated precisely with node drain events; `kubectl drain` was completing successfully, but pods on the draining node were receiving in-flight requests for several seconds after being marked `Terminating` because the ALB target group deregistration lagged behind pod termination.
- **Root cause — deregistration race:** The ALB target group health check deregistration delay was set to 300 seconds default, but pods were receiving `SIGTERM` and exiting within 5 seconds; the load balancer continued routing traffic to the terminating pod's IP for the remaining deregistration window, receiving connection refused errors.
- **Secondary issue — PDB interaction:** Several Deployments had `maxUnavailable: 0` PDBs but only 1 replica, making `kubectl drain` block indefinitely until PDB violations were force-overridden by the node group update timeout, causing abrupt pod termination rather than graceful drain.
- **Fix 1 — Graceful shutdown alignment:** Added a


---

## 🗓️ Added 2026-11-03 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-03 20:46 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes ConfigMap and Secret hot-reload safety — ensuring applications consuming dynamic configuration do not enter split-brain or partial-reload states during updates?

**Key points an interviewer wants to hear:**

- **Root cause of split-brain**: Kubernetes propagates ConfigMap/Secret changes to mounted volumes asynchronously (kubelet sync period + cache TTL, default ~1–2 min), meaning different pods or even different containers within the same pod may observe different config versions simultaneously during a rollout.
- **Immutable ConfigMaps/Secrets by default**: Adopt a versioned naming convention (`config-v42`) and reference specific versions in Deployment specs; config changes trigger a Deployment rollout rather than in-place mutation, eliminating split-brain entirely for the common case.
- **Hot-reload where required**: For workloads that legitimately require hot-reload (e.g., Prometheus, Envoy), use a sidecar watcher (e.g., `config-reloader`, `stakater/Reloader`) that sends `SIGHUP` only after the full file sync is confirmed, and validate the new config before signaling.
- **Admission control**: Use OPA/Gatekeeper or Kyverno policies to block direct mutation of live ConfigMaps consumed by running Deployments; require version bumps to go through GitOps pipelines.
- **Observability**: Instrument applications to expose a `/config-version` or equivalent metric/endpoint; alert when two pods of the same Deployment report differing config hashes for more than N minutes.
- **Secrets rotation safety**: For AWS Secrets Manager via Secrets Store CSI Driver with rotation enabled, pin `SecretProviderClass` to a specific secret version ARN in production, promoting new versions through a staged rollout rather than allowing background auto-rotation to hit all pods simultaneously.
- **Testing**: Include a chaos-engineering step in CI/CD that deliberately triggers a ConfigMap update mid-rollout and validates that no pod serves a mixed config state using integration tests.

---

### Q: A production EKS cluster's Kubernetes API server begins returning `429 Too Many Requests` to all clients during a planned GitOps reconciliation wave. How do you diagnose root cause, remediate the immediate incident, and redesign to prevent recurrence?

**Key points an interviewer wants to hear:**

- **Immediate triage**: Check API server audit logs and `apiserver_request_total` / `apiserver_current_inflight_requests` metrics; identify which user-agent/SA is generating the flood — typically Flux/ArgoCD reconcile loops all firing simultaneously.
- **Short-term remediation**: Temporarily increase `--max-requests-inflight` and `--max-mutating-requests-inflight` on the managed control plane (via EKS support escalation or by reducing load); pause the GitOps controller's reconciliation interval or scale it down to drain the queue.
- **Root cause**: A large-fleet GitOps wave causes O(N) LIST/WATCH and PATCH calls simultaneously; compounded if controllers are not using `server-side apply` (which is cheaper) and are instead doing GET-then-PATCH cycles.
- **Architectural fix — sharding**: Shard GitOps controllers by namespace or application set; run multiple ArgoCD Application Controllers with shard-aware scheduling so reconcile load is distributed.
- **Flow control (APF)**: Configure Kubernetes API Priority and Fairness (`FlowSchema` + `PriorityLevelConfiguration`) to carve out a lower-priority queue for GitOps controllers, protecting critical system traffic (kubelet, kube-controller-manager) from being starved.
- **Staggered reconciliation**: Introduce jitter in reconcile intervals (ArgoCD's `--self-heal-timeout-seconds` with jitter, Flux's `interval` spread across ApplicationSets); avoid all controllers waking up at the same second.
- **Caching and informers**: Ensure controllers use shared informer caches and avoid raw API calls inside hot loops; enforce this via code review and linting (e.g., `controller-runtime` best practices).
- **Load testing**: Add a pre-production GitOps load test that simulates a full fleet reconcile wave and validates that APF queuing metrics stay within safe bounds.

---

### Q: Describe a situation where EKS workloads using Amazon RDS via IAM database authentication (token-based) began experiencing intermittent authentication failures, even though the pods' IRSA roles had the correct `rds-db:connect` permission. How did you diagnose and resolve it?

**Key points an interviewer wants to hear:**

- **Symptom pattern**: Auth failures were intermittent and correlated with high pod churn (scale-out events) or token cache exhaustion — not a steady-state failure, which immediately ruled out IAM policy misconfiguration.
- **RDS IAM token TTL**: RDS IAM authentication tokens are valid for only **15 minutes**; applications that cached the token at startup and reused it without refresh would begin failing after the token expired — a classic long-lived connection + cached token anti-pattern.
- **IRSA token freshness**: Additionally, the projected OIDC service account token used by the AWS SDK to call STS has its own expiry (default 24 h, can be as low as 1 h); on pods that were running for extended periods, the AWS SDK's credential refresh cycle was hitting a race with the token file rotation.
- **Diagnosis steps**: Correlated `psql`/`mysql` error timestamps with pod age and token issuance time; enabled AWS SDK debug logging to capture STS `AssumeRoleWithWebIdentity` call failures; confirmed the token file on disk had been rotated but the application's file descriptor was still pointing to the old inode (a known issue with some SDKs that read the file once).
- **Resolution**: Updated the application's database connection library to call `generate-db-auth-token` (or the SDK equivalent) before each new connection acquisition rather than at startup; ensured the AWS SDK was configured to re-read the token file on each credential refresh (not cache the file descriptor).
- **Preventive controls**: Added a Prometheus metric for database connection auth failure rate with an alert threshold; implemented connection pool health-check probes that force token refresh before the 15-minute window; documented the pattern in internal runbooks.
- **Behavioral note**: Communicated the root cause to the application team without blame, ran a post-mortem, and added this token-refresh requirement to the EKS platform onboarding checklist.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node affinity and taint/toleration governance at scale — preventing scheduling misconfigurations that cause workloads to land on incorrect node classes, violate cost boundaries, or break compliance isolation?

**Key points an interviewer wants to hear:**

- **Policy-as-code enforcement**: Use Kyverno or OPA/Gatekeeper to validate that workloads targeting specific node classes (e.g., GPU nodes, compliance-scoped nodes, Spot-only pools) carry both the correct `nodeSelector`/`nodeAffinity` **and** the corresponding toleration — rejecting half-configured workloads at admission time.
- **Taint-driven isolation**: Apply mandatory taints to sensitive node classes (e.g., `compliance=pci:NoSchedule`, `hardware=gpu:NoSchedule`); only workloads that explicitly tolerate and request these nodes can land there, preventing accidental co-tenancy.
- **Karpenter NodePool scoping**: Use Karpenter's `NodePool` with `taints` and `labels` to ensure auto-provisioned nodes for specific workload classes are labeled/tainted correctly from birth; `NodePool` selectors prevent cross-class provisioning drift.
- **Cost boundary enforcement**: Map node classes to AWS instance families via Karpenter `NodePool` `requirements`; use admission policies to block Deployments from requesting instance families above their team's approved tier (e.g., prevent general workloads from requesting `p4d` GPU instances).
- **Drift detection**: Periodically run a `kubectl` or Kubernetes API query (via a CronJob or Falco rule) to detect pods running on nodes whose labels don't match the pod's declared `nodeAffinity`; alert on drift caused by label changes post-scheduling.
- **Developer experience**: Provide a curated set of `nodeSelector` label presets via Helm chart defaults and documented profiles; teams choose a profile (`batch-spot`, `web-on-demand`, `ml-gpu


---

## 🗓️ Added 2026-11-04 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-04 21:03 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level cross-cluster service discovery and traffic routing — including failover between clusters in different AWS regions?

**Model Answer:**

Multi-cluster service discovery on EKS typically combines AWS Route 53, AWS Global Accelerator, and a service mesh or gateway layer:

- **Control-plane federation**: Use AWS Cloud Map or external-dns with Route 53 weighted/latency routing records so each cluster registers its services; a mesh like Istio (with multi-cluster `ServiceEntry` resources) or Linkerd multicluster extension handles east-west traffic without traversing the public internet via VPC Peering or Transit Gateway.
- **Health-aware failover**: Route 53 health checks backed by ALB target-group health endpoints trigger automatic DNS failover; p99 latency or error-rate alarms in CloudWatch trigger Route 53 policy weight updates via Lambda or Terraform automation.
- **Active-active vs. active-passive**: For stateless workloads, prefer active-active with latency routing; for stateful workloads (e.g., RDS Global Database), enforce active-passive with leader-aware DNS to prevent split-brain writes.
- **GitOps propagation**: Argo CD ApplicationSets with cluster generators ensure the same service manifests are promoted to both clusters, and Argo Rollouts analysis templates validate the target cluster before shifting traffic weight.
- **Observability**: Correlate traces across clusters using a shared OTel collector endpoint and consistent `cluster` resource attribute; alert on cross-cluster latency differentials that indicate silent failover loops.
- **Testing**: Conduct regular chaos-engineering drills (AWS FIS + Gremlin) to validate RTO/RPO against documented SLAs; ensure connection-draining windows on the primary cluster prevent in-flight request loss.

---

### Q: A production EKS cluster's CoreDNS pods are healthy, but workloads are reporting intermittent DNS resolution failures and elevated NXDOMAIN rates. How do you systematically diagnose and resolve this?

**Model Answer:**

Intermittent DNS failures with healthy CoreDNS pods usually point to capacity, ndots, or VPC resolver throttling rather than a CoreDNS crash:

1. **Metrics first**: Check the `coredns_dns_requests_total`, `coredns_dns_responses_total{rcode="NXDOMAIN"}`, and `coredns_forward_request_duration_seconds` dashboards; a rising NXDOMAIN rate often correlates with ndots-triggered absolute FQDN search failures, not genuine missing records.
2. **ndots misconfiguration**: Kubernetes default `ndots:5` causes each short name to generate 5+ DNS queries against the search list before falling back to the absolute name; workloads making many external calls (e.g., HTTP clients) can saturate CoreDNS. Fix by explicitly appending `.` to FQDNs in code or lowering `ndots` per-Pod via `dnsConfig`.
3. **VPC resolver throttling**: Each EC2 instance is limited to 1,024 PPS to the VPC resolver (169.254.169.253). On dense nodes, CoreDNS pods forwarding upstream queries can saturate this. Solution: deploy CoreDNS with `NodeLocal DNSCache` (node-local-dns DaemonSet) to cache upstream responses per node and dramatically reduce PPS to the VPC resolver.
4. **CoreDNS under-provisioning**: Increase CoreDNS replica count and set a PDB; use HPA based on CPU or the `coredns_dns_requests_total` metric via KEDA; ensure affinity spreads replicas across AZs.
5. **Connection tracking exhaustion**: High-throughput clusters can exhaust the kernel `conntrack` table for UDP DNS; tune `/proc/sys/net/netfilter/nf_conntrack_max` on nodes or switch CoreDNS to TCP with `prefer_udp false` in the forward plugin.
6. **Validate fix**: After deploying NodeLocal DNSCache, confirm per-node PPS drops below threshold using VPC Flow Logs and node-level `conntrack -S` counters; set a DNS error-rate SLO alert at <0.1% NXDOMAIN for internal FQDNs.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes RBAC hygiene at scale — including detecting privilege escalation paths, automating role reviews, and preventing over-permissioned service accounts?

**Model Answer:**

RBAC hygiene at scale requires policy-as-code, continuous graph analysis, and automated review workflows:

- **Least-privilege IRSA baseline**: Every workload gets a dedicated ServiceAccount bound to a scoped IAM role via IRSA; wildcard `*` verbs or resources in ClusterRoles are blocked by an OPA/Gatekeeper policy at admission time, failing the deployment.
- **Privilege escalation graph analysis**: Integrate tools like `rbac-police`, `KubeHound`, or Steampipe's Kubernetes plugin into CI and nightly scheduled jobs; they model the RBAC graph and surface paths where a compromised pod can escalate to `cluster-admin` (e.g., via `create pods/exec` + permissive ClusterRoleBinding).
- **Automated review workflow**: Emit all RBAC object changes to an S3-backed audit pipeline (via API server audit logs → Kinesis → Lambda); weekly Jira tickets are auto-created for any ClusterRoleBinding referencing a human user older than 90 days without a renewal annotation, forcing access recertification.
- **Namespace-scoped by default**: Enforce via policy that no workload ServiceAccount receives a ClusterRole unless it has an approved annotation and is in an `ops` namespace; application teams get only Roles scoped to their namespace.
- **Aggregated ClusterRoles**: Use Kubernetes aggregated ClusterRoles (`aggregationRule`) to compose fine-grained roles; avoids copy-paste drift and allows platform teams to centrally extend permissions without touching each team's manifests.
- **Detection in runtime**: Deploy Falco rules for `k8s_audit` events matching `create/update clusterrolebindings` or `exec into pods` from non-CI identities; alert to PagerDuty within seconds of a suspicious escalation attempt.
- **Metrics**: Track the count of ClusterRoleBindings, wildcard rules, and over-permissioned ServiceAccounts as platform KPIs; regression in these metrics blocks environment promotion in the GitOps pipeline.

---

### Q: Describe a situation where EKS workloads began experiencing sudden, partial network connectivity failures — some pods could reach external endpoints but others on the same node could not — and how you identified and resolved the root cause.

**Model Answer:**

This pattern — node-scoped, pod-selective connectivity failure — is a strong indicator of IP address or ENI attachment exhaustion on specific nodes rather than a cluster-wide networking issue:

**Symptoms observed**: A subset of pods on certain nodes failed outbound TCP connections with `connection timed out`, while pods on other nodes and all pods on the affected nodes that were scheduled earlier remained connected. `kubectl exec` into affected pods confirmed no route to external IPs; `kubectl exec` into healthy pods on the same node succeeded.

**Diagnosis**:
- Ran `aws ec2 describe-network-interfaces --filters "attachment.instance-id=<node>"` and found the node had reached its ENI + secondary IP limit for the instance type (e.g., `m5.large` supports max 3 ENIs × 10 IPs = 29 secondary IPs).
- VPC CNI logs (`kubectl logs -n kube-system aws-node-<id>`) showed `failed to assign an IP address to container` errors with error code `InsufficientFreeAddressesInSubnet` on some entries and `MaxENILimitReached` on others.
- Confirmed the subnet associated with that AZ had fewer than 20 free IPs remaining; the other two AZ subnets were healthy — a capacity imbalance caused by earlier Karpenter launching multiple large-pod workloads into one AZ due to a missing topology spread constraint.

**Resolution**:
1. **Immediate**: Cordoned affected nodes and triggered pod rescheduling to healthy nodes; expanded the exhausted subnet CIDR via a secondary CIDR block attached to the VPC, then associated a new subnet with the existing route table.
2. **Short-term**:


---

## 🗓️ Added 2026-11-05 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-05 21:20 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level mutual TLS (mTLS) at scale — including certificate lifecycle, identity bootstrapping, and observability across hundreds of services?

**Model Answer:**

- **Service mesh as the foundation:** Deploy Istio or AWS App Mesh (or Linkerd for lower overhead) cluster-wide, enforcing `STRICT` PeerAuthentication mode via policy so plaintext traffic is rejected at the data plane rather than relying on application code.
- **Certificate lifecycle automation:** Integrate with cert-manager backed by AWS Private CA (ACM PCA) as the SPIFFE-compatible issuer; configure short-lived certificate TTLs (1–24 hours) with automatic rotation, eliminating long-lived credential risk.
- **Identity bootstrapping:** Bind workload identity to Kubernetes Service Accounts via SPIFFE SVIDs — each pod receives a cryptographic identity scoped to its namespace and service account, not its IP, making identity portable across rescheduling events.
- **Policy layering:** Enforce AuthorizationPolicies at the mesh level alongside Kubernetes NetworkPolicy at the CNI level — defense in depth so a misconfigured mesh policy doesn't leave the network path open.
- **Observability:** Instrument Envoy sidecar mTLS handshake metrics (`ssl_handshake_errors`, `ssl_connection_error`) in Prometheus and surface per-service mTLS coverage dashboards; alert when any workload drops below 100% mTLS traffic ratio.
- **Admission control enforcement:** Use OPA/Gatekeeper or Kyverno to prevent Service or Deployment creation unless the namespace has the required sidecar injection label and a matching PeerAuthentication policy, preventing misconfigurations from reaching production.
- **Migration path:** Use `PERMISSIVE` mode per namespace during rollout, track coverage via Kiali or the mesh control plane API, and graduate namespaces to `STRICT` on a gated schedule with automated rollback if error rates spike.

---

### Q: A production EKS cluster's Persistent Volume Claims backed by AWS EBS (via the EBS CSI Driver) are becoming stuck in `Terminating` state for extended periods after pod deletion. How do you diagnose and resolve this?

**Model Answer:**

The root cause is almost always a **volume attachment finalizer** (`kubernetes.io/pvc-protection` or the CSI external-attacher finalizer) not being cleared because the detach workflow is blocked.

**Diagnosis steps:**
1. `kubectl describe pvc <name>` — check finalizers list and events for detach errors.
2. `kubectl logs -n kube-system` for `ebs-csi-controller` pods — look for `DescribeVolumes` or `DetachVolume` API errors (e.g., `VolumeInUse`, throttling, or IAM permission denials).
3. Check the node the volume was last attached to — if the node was forcibly terminated (spot interruption, `kubectl delete node`), the kubelet never issued the detach, leaving the VolumeAttachment object in a stuck state.
4. `kubectl get volumeattachment` — if the attachment object persists for a node that no longer exists, the external-attacher is waiting for confirmation it can't get.

**Resolution:**
- For orphaned VolumeAttachment objects from deleted nodes: manually delete the VolumeAttachment object; the CSI driver will then issue a force-detach via EC2 API.
- If the volume is still in-use on a live node, ensure the pod fully terminated before deletion completes — check for zombie processes holding the mount.
- **Preventive design:** Enable the EBS CSI driver's node-level detach on node shutdown via the `--feature-gates=CSIMigration` flag; implement PodDisruptionBudgets and graceful termination to allow orderly unmounting; use `volumeBindingMode: WaitForFirstConsumer` to avoid cross-AZ attachment issues.
- Audit IAM role attached to the EBS CSI controller's IRSA for `ec2:DetachVolume` permission — missing permissions are a common silent failure.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes API deprecation safety — ensuring that workloads and infrastructure-as-code are proactively validated against upcoming EKS version upgrades?

**Model Answer:**

- **Static analysis in CI:** Integrate `pluto` and `kubent` (kube-no-trouble) into CI/CD pipelines to scan all Helm charts, Kustomize manifests, and raw YAML against the target Kubernetes version's deprecation matrix — fail the pipeline if deprecated APIs are detected.
- **Cluster-side detection:** Run `kubent` as a CronJob against the live cluster to detect in-use deprecated API versions from API server audit logs and resource discovery, generating reports consumed by an alerting channel.
- **Helm chart governance:** Enforce minimum chart versions via OPA/Gatekeeper or Kyverno admission policies that reject Helm-deployed resources using known deprecated apiVersions; maintain an internal Helm chart compatibility matrix tied to EKS versions.
- **Upgrade rehearsal environments:** Maintain a non-production cluster one minor version ahead of production; promote workloads there first and use automated smoke tests to surface runtime API incompatibilities before production upgrade.
- **API server audit log monitoring:** Enable EKS control plane audit logs and stream them to CloudWatch or S3; use Athena queries or a SIEM to detect `k8s.io/deprecated` annotations in audit events, which the API server emits when deprecated APIs are called.
- **Operator and CRD governance:** Track CRD apiVersions for all operators (e.g., cert-manager, Karpenter, AWS Load Balancer Controller) against their compatibility matrices with each EKS version; require operator upgrades to be tested in the rehearsal cluster before the control plane upgrade.
- **Communication and ownership:** Assign API deprecation remediation tickets to workload owners with SLAs tied to the upgrade schedule; block the production upgrade in the change management process until all deprecated API usage is resolved.

---

### Q: Describe a situation where EKS workloads began experiencing sudden, unexplained latency spikes correlated with Kubernetes node scale-out events triggered by Cluster Autoscaler or Karpenter. How did you diagnose and resolve it?

**Model Answer:**

**Scenario:** During peak traffic, Cluster Autoscaler launched new nodes and scheduled pods onto them, but for 90–180 seconds after pods reported `Running`, they served requests with p99 latency 5–10x above baseline before returning to normal.

**Diagnosis:**
1. Correlated latency spikes in APM (Datadog/X-Ray) with Kubernetes events showing new node registrations and pod scheduling — timing matched exactly.
2. Inspected ALB target group registration delays: new pod IPs were registering in the target group but ALB health checks required 3 consecutive passes (default 30-second intervals) before the target was marked healthy, yet the Kubernetes readiness probe was passing sooner, causing traffic to reach pods before the ALB considered them healthy — but the real issue was the inverse: pods were receiving traffic from internal service mesh routing before they had fully warmed up JVM/connection pools.
3. Used `kubectl describe endpoints` and VPC Flow Logs to confirm traffic was reaching new pod IPs immediately upon readiness.
4. Identified that the application (a Java service) required ~60 seconds of JVM JIT warmup and connection pool priming before it could serve at target throughput.

**Resolution:**
- Implemented a **startup probe** with a longer `initialDelaySeconds` to prevent readiness from passing before the application was truly ready.
- Added a **custom readiness endpoint** in the application that only returned 200 after the connection pool reported `minIdle` connections established and a synthetic internal request completed successfully.
- Configured **preStop hooks** with a sleep matching the ALB deregistration delay to handle the shutdown path symmetrically.
- For Karpenter, enabled **warm pools** (via EC2 Fleet) for predictable base capacity to reduce cold-start frequency during scaling events.
- Established a latency regression alert specifically scoped to new pod IPs to catch future warmup issues before they affect broad traffic.


---

## 🗓️ Added 2026-11-06 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-06 20:41 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod disruption and eviction safety during cluster-wide node recycling events — including Karpenter drift remediation, managed node group AMI refreshes, and voluntary evictions triggered by Cluster Autoscaler?

**Key points an interviewer wants to hear:**

- **PDB as the foundational gate:** Every stateful and traffic-serving workload must declare a `PodDisruptionBudget` with `maxUnavailable: 0` or `minAvailable` matching minimum viable replica count; enforce this via OPA/Gatekeeper policy that blocks Deployment/StatefulSet creation without a corresponding PDB.
- **Eviction API respect:** Confirm all node recycling paths (Karpenter `--disruption` controller, managed node group drain, Cluster Autoscaler) use the Eviction API, not raw `DELETE` on pods, so PDBs are honored; Karpenter's `Disruption` budgets add a second layer for fleet-level concurrency control.
- **Coordinated drain sequencing:** Use `kubectl drain --grace-period` matching the longest workload `terminationGracePeriodSeconds`; set Karpenter `disruption.budgets` to limit simultaneous node replacements to a safe percentage (e.g., 10% of fleet) during business hours via time-window expressions.
- **Readiness gates for safe traffic cut-over:** Implement pod readiness gates tied to ALB/NLB target health so eviction only proceeds after the replacement pod is confirmed in-service by the load balancer, eliminating the gap between pod `Running` and actual traffic readiness.
- **Alerting on stalled evictions:** Monitor `karpenter_disruption_blocked_node_pool_total` and `evictions_blocked_by_pdb` metrics; alert when evictions are blocked >10 minutes, which surfaces misconfigured PDBs that could stall an entire AMI rollout.
- **Chaos validation:** Periodically run `kube-chaos` or `AWS Fault Injection Simulator` node termination experiments in pre-prod to verify PDBs hold under realistic concurrent disruption load before each EKS minor version upgrade cycle.

---

### Q: A production EKS cluster's Kubernetes control plane metrics show a sustained rise in `apiserver_current_inflight_requests` for `WATCH` requests, eventually causing API server timeouts for controllers and operators. How do you diagnose and remediate this?

**Key points an interviewer wants to hear:**

- **Root cause pattern:** Excessive `WATCH` requests typically originate from controllers or operators that reconnect in a tight loop (e.g., after frequent `410 Gone` responses when the API server's watch cache is overwhelmed or etcd compaction lags), or from too many independent informers watching high-churn resources like `Pods` or `Endpoints`.
- **Diagnosis:** Query `apiserver_current_inflight_requests{request_kind="WATCH"}` broken down by `user` and `resource` via CloudWatch Container Insights or Prometheus; cross-reference with API audit logs to identify the top principals and resource types generating watches.
- **Controller consolidation:** Ensure all custom operators use `controller-runtime` shared informer caches rather than creating per-controller watches; audit Helm-deployed operators for redundant CRD watches and upgrade to versions that use `SharedIndexInformer`.
- **Watch cache tuning:** For EKS, the managed control plane automatically sizes the watch cache, but reducing unnecessary watch scopes (adding `fieldSelector` or `labelSelector` to narrow watch scope) significantly reduces server-side fan-out.
- **Request priority and fairness (APF):** Configure `PriorityLevelConfiguration` and `FlowSchema` objects to place watch-heavy operators in a lower-priority bucket, protecting leader-election and admission-critical flows from starvation during watch storms.
- **Remediation:** Rolling-restart the offending operators to clear reconnection storms; consider deploying a `ListWatcher` rate limiter via `--kube-api-qps` and `--kube-api-burst` flags on operator deployments; add HPA or replicas only after cache-sharing is confirmed.
- **Long-term:** Instrument operators with `reflector_watch_duration_seconds` metrics; set SLO alerts on watch request saturation before it impacts admission latency.

---

### Q: Describe a situation where an EKS multi-tenant cluster's namespace-scoped teams began experiencing cross-namespace data access due to a misconfigured Kubernetes service account and IRSA binding. How did you detect it, contain it, and redesign the guardrails?

**Key points an interviewer wants to hear:**

- **Situation:** A team's application ServiceAccount was bound to an IAM role via IRSA annotation, but the IAM role's trust policy used an overly broad OIDC condition (`StringLike` with a wildcard namespace), allowing ServiceAccounts in other namespaces to also assume the role and access the same S3 bucket containing another team's data.
- **Detection:** AWS CloudTrail showed `AssumeRoleWithWebIdentity` calls from unexpected EKS pod OIDC subjects (different namespace prefixes); GuardDuty's IAM finding `UnauthorizedAccess:IAMUser/TorIPCaller` was a secondary signal; the primary catch was a weekly IAM access analyzer report flagging the wildcard trust condition.
- **Containment:** Immediately scoped the trust policy to the exact `system:serviceaccount:<namespace>:<name>` subject; rotated any long-lived credentials in the S3 bucket policy; revoked existing STS sessions via IAM policy condition `aws:TokenIssueTime`.
- **Root cause:** The IRSA trust policy template in the team's Terraform module used `StringLike` with `sts.amazonaws.com:sub: system:serviceaccount:*:app-sa` instead of `StringEquals` with the fully qualified namespace and name.
- **Redesign:** Enforced IRSA trust policy generation through a centralized Terraform module that always uses `StringEquals` and parameterizes namespace and service account name; added an OPA policy in CI that rejects IAM role PRs containing wildcard OIDC subjects; enabled IAM Access Analyzer at the organization level to continuously validate trust policies.
- **Behavioral takeaway:** Instituted quarterly IRSA trust policy audits and added `aws iam simulate-principal-policy` checks in the GitOps pipeline for every IRSA role change, turning a manual review into an automated gate.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes ephemeral container and debug access policies — ensuring developers can perform live pod debugging without compromising runtime security posture or violating compliance requirements?

**Key points an interviewer wants to hear:**

- **Ephemeral container gating:** Enable the `EphemeralContainers` feature gate (GA in 1.25+) but restrict who can invoke `kubectl debug` via RBAC — create a dedicated `ClusterRole` with only `pods/ephemeralcontainers` sub-resource `update` verb, bound to developers via `RoleBinding` scoped to non-production namespaces by default.
- **Image allowlisting:** Use an OPA/Gatekeeper or Kyverno policy that intercepts `EphemeralContainers` admission and validates the debug image against an approved registry allowlist (e.g., only images from `internal-registry/debug-tools:*`), preventing arbitrary image injection into running pods.
- **No privilege escalation:** Enforce that ephemeral containers cannot set `securityContext.privileged: true`, `capabilities.add`, or `runAsUser: 0` via admission policy; this prevents using debug sessions as a privilege escalation vector even if the target pod runs as root.
- **Audit and session logging:** Route `kubectl exec` and ephemeral container API calls to CloudTrail via EKS API audit logs with `RequestResponse` level logging; integrate with a session recording solution (e.g., Teleport or AWS Systems Manager Session Manager for node-level access) to maintain a tamper-evident transcript for compliance.
- **Production access workflow:** For production namespaces, require a just-in-time (JIT) approval workflow — a Slack/PagerDuty-integrated operator grants a time-boxed `RoleBinding` for `pods/ephemeralcontainers` only after incident manager approval, automatically revoked after TTL via a controller watching binding annotations.
- **Distro


---

## 🗓️ Added 2026-11-07 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-07 19:15 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes VerticalPodAutoscaler (VPA) adoption at scale — including safe interaction with HPA, admission risk, and resource recommendation governance?

**Key points an interviewer wants to hear:**

- **Operational mode discipline:** Run VPA in `Off` or `Initial` mode for most workloads initially; reserve `Auto` (which triggers pod evictions) only for stateless, disruption-tolerant workloads protected by PDBs and appropriate `minReplicas`.
- **HPA/VPA conflict prevention:** Never combine VPA CPU/memory targeting with HPA CPU/memory-based scaling simultaneously — use VPA for resource sizing and HPA for replica scaling driven by custom or external metrics (e.g., SQS depth via KEDA), enforced via OPA/Kyverno policies.
- **Admission risk:** VPA's `MutatingAdmissionWebhook` can delay pod scheduling if the VPA admission controller is unavailable; set `failurePolicy: Ignore` on the webhook and ensure VPA admission controller is replicated and covered by a PDB.
- **Recommendation governance:** Scrape VPA `VerticalPodAutoscaler` status objects via a custom controller or Prometheus exporter; alert when recommended requests deviate >30% from current values, triggering a GitOps PR for human review before applying.
- **Namespace-scoped rollout:** Use a label-driven opt-in model — VPA objects are only created for namespaces with `vpa-enabled: "true"`, enforced by a Kyverno policy that blocks VPA objects in unlabeled namespaces.
- **History and cold-start:** VPA requires sufficient metrics history (default 8 days via Prometheus); for new deployments, seed initial requests from benchmarking pipelines rather than relying on cold VPA recommendations.
- **Audit trail:** Capture VPA-driven pod restarts as a custom metric and correlate with application error rates to detect cases where VPA recommendations cause latency regressions at startup.

---

### Q: A production EKS cluster's AWS Load Balancer Controller is correctly provisioning NLBs, but you observe that pod IP targets registered in target groups become stale during rapid Karpenter scale-in events, causing brief periods of connection errors to end users. How do you diagnose and permanently resolve this?

**Key points an interviewer wants to hear:**

- **Root cause:** Karpenter terminates nodes faster than the NLB target group deregistration delay allows; pods are killed before NLB health checks mark them unhealthy and drain in-flight connections, resulting in TCP RSTs or HTTP 502s.
- **Immediate diagnosis:** Correlate Karpenter `NodeClaim` termination timestamps with NLB access log 502/connection-error timestamps; check `aws_load_balancer_controller` logs for target deregistration events and timing.
- **Target deregistration delay:** Increase `target-group-attributes: deregistration_delay.timeout_seconds` on the TargetGroupBinding or Ingress annotation to match or exceed your average request duration (e.g., 60–90 seconds for long-lived requests).
- **Pod lifecycle coupling:** Add a `preStop` hook with a sleep equal to or slightly greater than the deregistration delay so the pod remains alive and continues draining connections before the kubelet sends SIGTERM — this is the most reliable fix.
- **NLB termination protection:** Enable `connection_termination.enabled=false` (default) and `preserve_client_ip.enabled` carefully; for TCP NLBs ensure `proxy_protocol_v2` is consistent end-to-end to avoid health-check mismatches.
- **Karpenter disruption budget:** Use `Disruption.budgets` in Karpenter `NodePool` to cap simultaneous node terminations (e.g., max 1 node per 2 minutes) during scale-in, reducing blast radius.
- **Validation:** Use a synthetic traffic generator (e.g., k6) during a controlled scale-in and assert zero 5xx errors; alert on NLB `UnHealthyHostCount` spikes correlating with Karpenter node termination events.

---

### Q: Describe a situation where an EKS cluster's GitOps pipeline (Argo CD) was operating normally, but a subset of production workloads silently drifted from their desired state without Argo CD detecting or alerting on the drift. Walk through your investigation and the architectural changes you made.

**Key points an interviewer wants to hear:**

- **Scenario:** Argo CD showed all Applications as `Synced` and `Healthy`, but a network policy and a ConfigMap had been mutated in-cluster by an operator-driven admission webhook that normalized fields Argo CD does not diff correctly (e.g., adding default `matchLabels` to NetworkPolicy selectors), causing silent behavioral drift.
- **Investigation:** Enabled Argo CD's `server.diff.server.side` (server-side diff) mode and immediately surfaced the deltas; also ran `kubectl diff -f` against rendered manifests to confirm discrepancies not visible in client-side diff.
- **Root cause:** Argo CD's default client-side diff ignores fields added by admission webhooks or defaulting webhooks (e.g., `protocol: TCP` auto-added to container ports); these appeared `Synced` because the diff engine normalized them away.
- **Fixes:** Switched all Applications to server-side apply (`syncOptions: [ServerSideApply=true]`) so Argo CD is the field manager and drift from other managers is detected and surfaced as `OutOfSync`; enabled `ignoreDifferences` only for explicitly allowed system-managed fields (e.g., `status`, `caBundle` on webhooks).
- **Alerting:** Deployed `argocd-notifications` with Slack/PagerDuty alerts on `OutOfSync` and `Degraded` states; added a Prometheus alert on `argocd_app_info{sync_status!="Synced"}` persisting >5 minutes.
- **Governance layer:** Added a Kyverno audit policy that independently validates critical resources (NetworkPolicies, RBAC) against a known-good policy library, providing a second detection path independent of Argo CD's sync state.
- **Behavioral outcome:** Server-side apply with field manager ownership eliminated the class of silent drift; subsequent webhook-driven mutations now surface as `OutOfSync` within one reconciliation cycle.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod scheduling latency SLOs — ensuring that pods consistently schedule within acceptable time bounds and that scheduling failures are detected, alerted on, and auto-remediated?

**Key points an interviewer wants to hear:**

- **SLO definition:** Define scheduling latency as the delta between pod `creationTimestamp` and the `PodScheduled` condition `lastTransitionTime`; set SLOs by workload class (e.g., P99 < 30s for batch, P99 < 10s for user-facing services).
- **Metrics instrumentation:** Expose `kube_pod_status_scheduled` and `kube_pod_status_unschedulable` via kube-state-metrics; instrument `scheduler_scheduling_duration_seconds` histogram from the EKS control plane metrics endpoint (if enabled) or via Prometheus remote write.
- **Alerting:** Alert on `kube_pod_status_unschedulable > 0` for any pod in a user-facing namespace persisting >2 minutes; alert on P99 scheduling latency breaching SLO thresholds using Prometheus recording rules.
- **Root cause taxonomy:** Distinguish between resource-pressure unschedulability (insufficient CPU/memory — trigger Karpenter scale-out), taint/affinity mismatches (misconfiguration — trigger GitOps PR), and PVC topology constraints (EBS AZ binding — alert and optionally migrate PVC).
- **Karpenter integration:** Ensure Karpenter `NodePool` coverage is broad enough that any unschedulable pod triggers node provisioning within seconds; tune `--batch-idle-duration` and `--batch-max-duration` to balance provisioning latency against over-provisioning.
- **Proactive capacity:** Use Karpenter's `Disruption.consolidateAfter` and over-provisioning via low-priority pause pods (placeholder technique) to maintain a buffer of schedulable headroom, keeping scheduling latency near-


---

## 🗓️ Added 2026-11-08 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-08 19:19 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod security admission (PSA) migration from PodSecurityPolicy (PSP) — ensuring zero-disruption cutover at scale across dozens of teams?

**Key points an interviewer wants to hear:**

- **Audit-first rollout:** Enable PSA in `audit` mode on all namespaces before enforcing, surfacing violations in API server audit logs without blocking workloads; use `kubectl label` dry-run automation to predict enforcement impact per namespace.
- **Namespace-level labeling strategy:** Assign `pod-security.kubernetes.io/enforce`, `warn`, and `audit` labels per namespace based on workload risk tier (restricted → baseline → privileged), driven by OPA/Kyverno policy that prevents teams from self-labeling to a weaker standard.
- **PSP parity mapping:** Systematically map each existing PSP (allowedCapabilities, hostPID, fsGroup, seccomp, etc.) to its PSA equivalent or to a Kyverno/OPA supplementary policy, since PSA is coarser-grained and gaps require admission webhook coverage.
- **Phased cutover:** Enforce `baseline` cluster-wide first (least disruption), then tighten individual namespaces to `restricted` after workload owners remediate; use a tracking sheet in a Git repo owned by platform engineering.
- **Breaking-change guardrails:** Admission webhooks (Kyverno `validate` rules) enforce that new Deployments declare `securityContext.runAsNonRoot`, drop `ALL` capabilities, and set `readOnlyRootFilesystem` before namespace enforcement is promoted to `restricted`.
- **Rollback path:** Keep PSPs active in parallel until all namespaces are enforced; EKS supports both simultaneously until the PSP admission plugin is removed, giving a safe dual-enforcement window.
- **Observability:** Pipe API server audit logs to CloudWatch Logs Insights; build dashboards counting PSA warn/audit events by namespace and workload to track remediation velocity.

---

### Q: A production EKS cluster's Cluster Autoscaler is consistently failing to scale down underutilized nodes even though pods have been evicted and nodes appear empty. How do you diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **Check CA logs first:** `kubectl logs -n kube-system deployment/cluster-autoscaler` will show explicit "scale-down blocked" reasons per node — most commonly: a pod with no controller (bare pod), a pod with a local PV, a DaemonSet pod preventing emptiness determination, or a PDB blocking eviction.
- **Bare / system pods:** Pods lacking an owning ReplicaSet/Deployment (e.g., manually created debug pods, static pods, mirror pods) block scale-down; audit with `kubectl get pods --all-namespaces -o json | jq` filtering for pods with no `ownerReferences`.
- **PDB deadlock:** A PDB with `minAvailable` equal to current replica count prevents eviction; verify with `kubectl get pdb --all-namespaces` and cross-reference replica counts — common during low-traffic periods where replicas have already been reduced by HPA.
- **Local storage annotation:** Pods using `emptyDir` or `hostPath` are not evicted by default; set `--skip-nodes-with-local-storage=false` in CA flags only after confirming workloads are tolerant, or move workloads to PVCs.
- **Node annotations blocking scale-down:** Check for `cluster-autoscaler.kubernetes.io/scale-down-disabled: "true"` annotation placed manually or by automation on nodes intended for investigation.
- **Node group min/max boundaries:** Confirm the ASG min capacity is not equal to current node count, locking scale-down at the ASG layer regardless of CA decisions.
- **Resolution:** Fix root causes (remove stale bare pods, correct PDB ratios, adjust CA flags), then validate by watching `cluster_autoscaler_scaled_down_nodes_total` metric in CloudWatch Container Insights.

---

### Q: Describe a situation where an EKS cluster's cross-availability-zone traffic costs unexpectedly tripled after a platform team migrated from ClusterIP services to AWS Load Balancer Controller-managed internal NLBs with IP mode. How did you identify the cause and redesign the traffic path?

**Key points an interviewer wants to hear:**

- **Root cause — NLB IP mode and AZ symmetry:** NLB in IP target mode sends each connection to a specific pod IP regardless of which AZ the client is in; without topology-aware routing, 2/3 of traffic crossing AZ boundaries is expected at equal pod distribution, tripling cross-AZ data transfer charges.
- **Identification:** Correlated the cost spike with the NLB migration date in AWS Cost Explorer (filtering by `DataTransfer-Regional-Bytes`); confirmed cross-AZ flow volume using VPC Flow Logs aggregated in Athena, grouping by source/destination subnet.
- **Topology Aware Routing (TAR):** Enabled Kubernetes Topology Aware Routing (`service.kubernetes.io/topology-mode: auto`) on internal Services so kube-proxy prefers endpoints in the same AZ as the client pod, dramatically reducing cross-AZ hops.
- **NLB Availability Zone affinity:** Set the NLB annotation `service.beta.kubernetes.io/aws-load-balancer-target-group-attributes: target_failover.on_deregistration=no_rebalance` and enabled cross-zone load balancing selectively — keeping it disabled so the NLB itself does not rebalance across AZs unnecessarily.
- **Pod topology spread:** Enforced `topologySpreadConstraints` on all backend Deployments to guarantee roughly equal pod counts across AZs, which is a prerequisite for TAR to work effectively (skewed distribution causes TAR to fall back to cluster-wide routing).
- **Outcome:** Cross-AZ traffic dropped by ~65%; remaining cross-AZ traffic was attributable to intentional cross-AZ calls and failover scenarios, which were accepted and budgeted.
- **Ongoing governance:** Added a Kyverno policy that warns when a Service targeting high-throughput workloads lacks the topology-mode annotation, surfaced in CI via dry-run admission.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-cluster GitOps consistency — ensuring that configuration drift, out-of-band changes, and rollout sequencing are detected and remediated automatically across a fleet of clusters?

**Key points an interviewer wants to hear:**

- **Fleet-wide GitOps engine:** Deploy Flux or ArgoCD in a hub-and-spoke model — a management cluster runs ArgoCD ApplicationSets that target spoke EKS clusters via kubeconfig secrets or Cluster API references, ensuring every cluster's desired state is declared in Git and continuously reconciled.
- **Drift detection and alerting:** ArgoCD's `OutOfSync` status and Flux's `drift detection` (enabled via `--watch-all-namespaces`) emit Prometheus metrics (`argocd_app_info{sync_status="OutOfSync"}`); alert on sustained drift >5 minutes to PagerDuty, and publish a drift inventory dashboard in Grafana.
- **Out-of-band change prevention:** Admission webhooks (Kyverno `validate` rules) block direct `kubectl apply` mutations to GitOps-owned resources (identified by `app.kubernetes.io/managed-by: argocd` label) in production namespaces, funneling all changes through Git PRs.
- **Rollout sequencing across clusters:** Use ArgoCD's `SyncWaves` and `ApplicationSet` with a `progressive rollout` strategy (canary → staging → prod-region-1 → prod-region-2), gating promotion on health checks and integration test Jobs completing successfully in the previous wave.
- **Config parity enforcement:** A nightly CI job diffs rendered Helm/Kustomize manifests across cluster tiers using `helm template` + `kustomize build`, flagging namespace-level overrides that deviate from the fleet baseline; results posted to a Slack channel owned by platform engineering.
- **Secret hygiene in GitOps:** Secrets never stored in Git; instead, ExternalSecrets Operator syncs from AWS Secrets Manager, and ArgoCD health checks validate `SecretStore` connectivity as part of Application health, blocking sync if the store is unreachable


---

## 🗓️ Added 2026-11-09 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-09 23:41 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes graceful shutdown and SIGTERM handling safety — ensuring zero dropped in-flight requests during rolling deploys and node replacements?

**Model Answer:**

Graceful shutdown failures are one of the most common sources of hidden production errors during deployments. The strategy layers several complementary mechanisms:

- **`terminationGracePeriodSeconds` governance:** Enforce via OPA/Gatekeeper that all Deployments declare an explicit `terminationGracePeriodSeconds` appropriate to their p99 request duration plus a safety buffer (typically 60–90 s for HTTP services); reject pods defaulting to 30 s without justification.
- **`preStop` sleep hook:** Mandate a `preStop: exec: sleep N` hook (5–15 s) for all HTTP workloads to absorb the race condition between Kubernetes removing the endpoint from `kube-proxy`/CNI and the SIGTERM reaching the container — this is the single most common cause of 502s during deploys.
- **SIGTERM handler validation:** Require application teams to instrument a `/healthz` liveness probe that returns non-200 immediately on SIGTERM receipt, and validate via integration tests that the process drains in-flight requests before exiting.
- **NLB/ALB deregistration delay alignment:** Set the ALB/NLB target group `deregistration_delay` to match or exceed `terminationGracePeriodSeconds` via the AWS Load Balancer Controller annotation (`alb.ingress.kubernetes.io/target-group-attributes`), preventing the LB from sending new requests to draining targets.
- **Rolling update `maxUnavailable: 0` + `minReadySeconds`:** Enforce `maxUnavailable: 0` and a `minReadySeconds` ≥ 10 s on all critical Deployments to ensure replacement pods are fully healthy before old pods receive SIGTERM.
- **PodDisruptionBudget enforcement:** Pair with PDBs so voluntary evictions (node drain, Karpenter consolidation) respect minimum availability during drain windows.
- **Observability:** Track `http_server_requests_in_flight` during deploy windows and alert on any 5xx spikes correlated with pod termination events using Prometheus + deployment markers.

---

### Q: A production EKS cluster's IAM Roles for Service Accounts (IRSA) is correctly configured, but specific pods intermittently receive `AccessDenied` from AWS APIs despite having the correct IAM policy attached. How do you diagnose and resolve this?

**Model Answer:**

This pattern — correct configuration, intermittent denial — narrows to a small set of causes:

1. **Token audience/expiry mismatch:** The projected OIDC token has a default 24 h TTL but AWS STS `AssumeRoleWithWebIdentity` requires a fresh token. Confirm the `aws-sdk` or `boto3` version respects the token file's `expiry` field; older SDK versions cache credentials without refreshing. Upgrade SDKs and set `AWS_ROLE_SESSION_DURATION` appropriately.
2. **STS regional endpoint vs. global endpoint:** Global STS (`sts.amazonaws.com`) can return stale tokens during regional brownouts. Enforce `AWS_STS_REGIONAL_ENDPOINTS=regional` and annotate the pod's IAM role with the regional STS endpoint to avoid cross-region token validation failures.
3. **Trust policy `Condition` drift:** Validate that the OIDC provider thumbprint in IAM hasn't drifted — AWS rotates the EKS OIDC issuer certificate periodically. Run `aws iam list-open-id-connect-providers` and compare thumbprints; re-register if mismatched.
4. **IAM policy propagation lag:** New policy attachments can take up to 60 s to propagate globally; intermittent denials immediately post-deployment are expected. Implement exponential backoff with jitter in all AWS SDK calls.
5. **SCPs or permission boundaries:** Inspect AWS Organizations SCPs and any IAM permission boundaries on the role — `AccessDenied` from an SCP appears identical to a policy denial in CloudTrail. Check `cloudtrail:errorCode=AccessDenied` with `serviceControlPolicy` in the event detail.
6. **Confirm via CloudTrail:** Filter CloudTrail for `AssumeRoleWithWebIdentity` calls from the affected pod's node IP and cross-reference with `errorMessage` to confirm whether the denial is at the assume-role step or at the downstream API call.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes image supply chain security — including image signing, provenance verification, and runtime policy enforcement at scale?

**Model Answer:**

Image supply chain attacks (e.g., SolarWinds, compromised base images) are a top threat vector for Kubernetes clusters. A defense-in-depth strategy covers the full image lifecycle:

- **Signing with Sigstore/Cosign:** Require all images to be signed at CI pipeline exit using Cosign with keys stored in AWS KMS. Signatures and SBOMs are stored in the same ECR repository as OCI artifacts alongside the image manifest.
- **Admission-time verification:** Deploy **Kyverno** or **Connaisseur** as a validating webhook that verifies Cosign signatures against the KMS public key before any pod is scheduled. Unsigned or signature-mismatched images are rejected with a descriptive audit event.
- **ECR immutable tags + lifecycle policies:** Enforce ECR immutable tags per repository to prevent tag overwriting. Use ECR lifecycle policies to expire untagged images and limit attack surface from stale layers.
- **ECR Enhanced Scanning (Inspector):** Enable Amazon Inspector v2 continuous scanning on all ECR repositories; integrate findings into your CI gate so images with CRITICAL CVEs above a threshold are blocked from promotion to production ECR.
- **SBOM generation and attestation:** Generate CycloneDX or SPDX SBOMs at build time using Syft, attach as Cosign attestations, and store in ECR. Use Grype in admission or CI to query SBOMs for known vulnerable packages.
- **Runtime enforcement with Falco:** Deploy Falco with custom rules to detect unexpected binary execution, container drift (new files written to image layers), and privilege escalation at runtime — covering attacks that bypass image-time checks.
- **Policy-as-code for allowed registries:** Enforce via OPA/Kyverno that pods may only reference images from approved ECR repositories (private, account-scoped), blocking `docker.io` or unverified public registry pulls.
- **Audit and drift detection:** Periodically reconcile running pod image digests against the expected signed digest using a CronJob + Falco/admission audit trail to detect image substitution post-admission.

---

### Q: Describe a situation where an EKS cluster's Karpenter consolidation aggressively evicted pods during a business-critical batch processing window, causing job failures that weren't protected by PodDisruptionBudgets. How did you resolve it and prevent recurrence?

**Model Answer:**

**Situation:** A nightly ETL batch workload running as Kubernetes Jobs experienced repeated pod evictions as Karpenter's consolidation logic identified the nodes as underutilized mid-job (CPU spiked for ~10 min then dropped to ~5% while awaiting I/O). PDBs weren't applied to Jobs (they're not covered by default PDB tooling), and Karpenter evicted nodes treating idle-looking pods as safe targets.

**Diagnosis:**
- Karpenter logs showed `consolidation: evicting pod` events correlated exactly with job failures.
- The batch pods had no `do-not-disrupt` annotation and no PDB, so Karpenter's consolidation treated them as freely evictable.
- The Jobs lacked `restartPolicy: OnFailure` with proper retry logic, so evicted pods didn't restart cleanly.

**Immediate remediation:**
- Annotated batch Job pod templates with `karpenter.sh/do-not-disrupt: "true"` to signal Karpenter to skip consolidation for these pods — this is the canonical Karpenter mechanism for protecting non-disruptable workloads.
- Added `restartPolicy: OnFailure` with `backoffLimit: 3` to all Jobs as a short-term safety net.

**Structural fixes:**
- Created a dedicated Karpenter


---

## 🗓️ Added 2026-11-10 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-10 21:11 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes network egress control — ensuring pods cannot exfiltrate data to unauthorized external endpoints while minimizing operational friction?

**Model Answer:**

A layered egress control strategy combines multiple enforcement points rather than relying on any single mechanism:

- **NetworkPolicy (Calico or VPC CNI network policy):** Enforce default-deny egress at namespace level via admission webhook; teams must explicitly declare allowed external CIDRs or FQDN-based rules (Calico DNS policy).
- **AWS Security Groups for Pods (SGP):** Assign pod-level SGs that enforce AWS-native outbound rules; use this for coarse-grained control (e.g., allow only VPC endpoints and specific partner IPs), keeping tight alignment with your security group change-control process.
- **Centralized NAT / proxy egress:** Route all external traffic through a managed HTTP forward proxy (e.g., Squid on EC2 or AWS Network Firewall) so FQDN allowlisting is enforced at a choke point, capturing all protocols that NetworkPolicy misses (e.g., DNS-over-TLS, raw TCP).
- **AWS Network Firewall domain lists:** Deploy stateful domain-based rules on the VPC egress route to catch traffic bypassing the proxy; alert on violations via CloudWatch/SIEM.
- **Policy-as-code for drift prevention:** OPA/Gatekeeper constraints reject Deployment specs that omit required egress NetworkPolicy labels; Kyverno generates a default-deny NetworkPolicy in every new namespace.
- **Observability:** VPC Flow Logs + AWS VPC CNI metadata enrichment labels flows with pod identity; feed into Athena or OpenSearch for anomaly detection on new destination IPs.
- **Trade-off awareness:** SGP per-pod granularity comes at the cost of ENI scaling limits; for high-pod-density nodes, prefer NetworkPolicy + proxy over SGP to avoid hitting the branch ENI ceiling.

---

### Q: A production EKS cluster's Kubernetes control plane upgrade to a new minor version is blocked because several ValidatingWebhookConfigurations have `failurePolicy: Fail` and their backends are unresponsive during the maintenance window. How do you diagnose and recover safely?

**Model Answer:**

The root cause is that the API server cannot mutate or validate resources it needs to reconcile during upgrade (e.g., node objects, leases) because webhooks with `failurePolicy: Fail` are timing out and blocking requests.

**Diagnosis:**
- Pull API server audit logs filtered on `responseStatus.code=500` or `timeout`; identify which webhook configurations are involved.
- Run `kubectl get validatingwebhookconfigurations -o json | jq '.items[] | select(.webhooks[].failurePolicy=="Fail") | .metadata.name'` to enumerate all risky webhooks.
- Check webhook service/endpoint health: `kubectl get endpoints -n <ns> <svc>` and confirm pod readiness.

**Recovery steps:**
1. **Patch non-critical webhooks to `failurePolicy: Ignore`** temporarily using `kubectl patch` or a maintenance-mode script tracked in Git — scope to only those webhooks whose backends are unhealthy.
2. **Scale up webhook backend Deployments** if they have zero replicas; ensure PodDisruptionBudgets allow at least one replica during control plane drain.
3. **Add `namespaceSelector` or `objectSelector` exclusions** for `kube-system` namespace on all webhooks — this is a prerequisite that should have been enforced pre-upgrade via policy.
4. After upgrade completes, restore `failurePolicy: Fail` and validate webhook backends are healthy with synthetic admission test requests.

**Prevention:** Enforce via OPA/Gatekeeper that all webhooks scoping `kube-system` resources must have `failurePolicy: Ignore`; add a pre-upgrade runbook gate that checks all webhook endpoint health before triggering the EKS managed upgrade API call.

---

### Q: Describe a situation where EKS workloads using Amazon SQS via IRSA began experiencing sustained message processing failures during an AWS regional brownout, and how you architected a resilient recovery strategy.

**Model Answer:**

**Situation:** During an us-east-1 partial SQS control-plane brownout, pods with correctly configured IRSA were failing `ReceiveMessage` calls intermittently — SQS data-plane operations were degraded, and IRSA token refreshes to STS were also experiencing elevated latency, compounding the issue.

**Root cause analysis:**
- STS regional endpoint (`sts.us-east-1.amazonaws.com`) was intermittently slow, causing IRSA token refreshes to time out; SDK credential providers were not falling back gracefully.
- Application SQS clients lacked adequate retry configuration (exponential backoff with jitter), so they fast-failed rather than absorbing the brownout.
- No dead-letter queue (DLQ) alarm threshold was set, so message accumulation went undetected for 18 minutes.

**Architectural remediation:**
- **STS regional endpoint pinning:** Configure the AWS SDK to use regional STS endpoints and enable `AWS_STS_REGIONAL_ENDPOINTS=regional`; regional endpoints are more isolated than the global endpoint.
- **SDK retry tuning:** Set adaptive retry mode in all AWS SDKs (available in SDK v2+), which uses a client-side token bucket to avoid thundering-herd retries during brownouts.
- **SQS consumer circuit breaker:** Implement a circuit breaker (e.g., via resilience4j or a custom Go implementation) that backs off consumer polling when error rates exceed threshold, reducing load on a degraded SQS endpoint.
- **Multi-region message fan-out:** For critical queues, replicate messages to a standby SQS queue in us-west-2 via EventBridge Pipes; consumers fail over via Route 53 health-check-driven parameter store flag read at startup.
- **DLQ + CloudWatch alarm:** Set DLQ `ApproximateNumberOfMessagesVisible > 0` alarm with 1-minute period to detect processing failures within the first polling cycle.
- **Behavioral:** Added this scenario to the game day runbook and chaos engineering suite using AWS Fault Injection Simulator to inject STS latency periodically.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes container resource `requests` to `limits` ratio policies — preventing both resource starvation and node-level CPU throttling at scale?

**Model Answer:**

The core tension is between over-provisioning (limits >> requests inflates scheduling headroom costs) and over-constraining (limits ≈ requests causes CPU throttling and OOMKills for bursty workloads). A principled strategy addresses both:

- **Ratio policy via admission control:** Use Gatekeeper ConstraintTemplate or Kyverno ClusterPolicy to enforce that `limits/requests` ratio for CPU stays within a configurable band (e.g., CPU limit ≤ 4× request; memory limit ≤ 1.5× request for stateless services). Namespaces serving ML batch jobs get a looser policy via label-based exclusion.
- **LimitRange as a safety net:** Define namespace-level `LimitRange` objects that set default requests/limits and cap max limits, catching workloads that omit resource specs entirely — enforced via GitOps with Flux/ArgoCD.
- **VPA in recommendation mode:** Run VPA controllers in `Off` mode cluster-wide to gather right-sizing data without automatic mutation; export VPA recommendations to a Grafana dashboard and weekly Slack digest so teams can self-service tune.
- **CPU throttling observability:** Deploy cAdvisor metrics (`container_cpu_throttled_seconds_total`) with a recording rule and alert at >25% throttle ratio sustained over 5 minutes; this surfaces limits that are too tight before they cause latency SLO breaches.
- **QoS class awareness:** Educate teams that setting equal requests and limits creates `Guaranteed` QoS (eviction-safe) versus `Burstable`; for latency-sensitive services prefer Guaranteed with right-sized values derived from VPA recommendations.
- **Chargeback alignment:** Tag workload cost allocation using Kubecost; teams with high `limit/request` ratios pay for the unused reserved headroom, creating financial incentive to right-size.
- **Continuous enforcement review:** Quarterly policy review cycle adjust


---

## 🗓️ Added 2026-11-11 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-11 21:43 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes stateful workload (StatefulSet) upgrade safety — ensuring zero data loss and controlled rollouts for databases and quorum-based systems running on EKS?

**Key points an interviewer wants to hear:**

- **Partition-based rolling updates**: Set `spec.updateStrategy.rollingUpdate.partition` to the total replica count before an upgrade, then decrement it one pod at a time, validating quorum health (e.g., Patroni primary promotion, Kafka ISR, etcd member health) between each step rather than relying on Kubernetes' default automated rollout.
- **PodDisruptionBudgets tuned to quorum math**: For a 3-node quorum system, set `minAvailable: 2`; for 5-node, `minAvailable: 3` — ensuring Kubernetes node lifecycle operations (Karpenter consolidation, node drains) cannot simultaneously remove enough replicas to lose quorum.
- **Pre-upgrade snapshot gates via admission or CI**: Use a Validating Webhook or a pre-upgrade Job that asserts a successful, recent EBS/EFS snapshot or application-level backup exists before any image tag change is merged, enforcing backup-before-upgrade as a hard policy gate.
- **Persistent Volume migration hygiene**: Pin `volumeClaimTemplates` storage class to one with `WaitForFirstConsumer` and topology-aware scheduling; use `allowVolumeExpansion: true` and test PV expansion in staging before production to avoid pods stuck in `ContainerCreating` due to AZ mismatch after node replacement.
- **Readiness gates tied to application-level health**: Replace generic TCP readiness probes with application-specific ones (e.g., Postgres `pg_isready`, Kafka `kafka-broker-api-versions`) so a pod is only declared Ready — and traffic routed to it — after the stateful application has fully joined the cluster or completed WAL replay.
- **Observability checkpoints**: Instrument CloudWatch alarms or Prometheus rules on replication lag, ISR count, or raft term changes; wire these alarms into the deployment pipeline as a blocking check so automated rollouts pause on detected replication divergence.
- **Behavioral framing**: "On a Cassandra migration we reduced partition from 6 to 0 over six hours with a human approval gate at each decrement, using a nodetool status check as the gate condition — this surfaced a compaction backlog on node 4 that would have caused data inconsistency if the rollout had continued automatically."

---

### Q: A production EKS cluster's Kubernetes control plane begins logging sustained `etcd cluster is unavailable` errors during a large-scale Secret and ConfigMap reconciliation storm triggered by an external secrets operator. How do you diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **Immediate triage**: Check EKS control plane logs (CloudWatch log group `/aws/eks/<cluster>/cluster`, log stream `etcd`) for `mvcc: database space exceeded`, `request timed out`, or `leader changed` signals; distinguish between etcd storage exhaustion, leader instability, and pure write amplification causing latency to exceed the 5-second etcd election timeout.
- **Write amplification root cause**: External Secrets Operator (ESO) or Sealed Secrets with aggressive `refreshInterval` values (e.g., 1 second) generates one `Secret` PATCH per secret per interval per pod; with hundreds of secrets, this saturates the etcd write path; query API server audit logs filtering on `resource=secrets`, `verb=patch/update` to quantify RPS per service account.
- **Immediate mitigation**: Increase ESO `refreshInterval` to 1–5 minutes; deploy a `ResourceQuota` on `secrets` count per namespace; apply `--max-requests-inflight` and `--max-mutating-requests-inflight` awareness by checking current utilization via `apiserver_current_inflight_requests` metric; consider temporarily pausing ESO's `ExternalSecret` CRD reconciliation by scaling the operator to zero replicas.
- **etcd compaction and defragmentation**: EKS manages etcd automatically, but you can trigger relief by reducing the object churn rate — fewer writes means compaction keeps pace; request AWS support if `etcd_db_total_size_in_bytes` is approaching the 8 GiB limit.
- **Structural fix**: Move non-sensitive configuration to ConfigMaps with longer TTLs; use ESO's `Secret Store` caching mode; implement a Validating Webhook that rejects `ExternalSecret` resources with `refreshInterval < 60s` in production namespaces.
- **Prevention**: Alert on `etcd_object_counts` by resource type (Prometheus metric or CloudWatch); set a budget of maximum secrets per namespace enforced by OPA/Gatekeeper; run load tests simulating operator reconciliation storms in staging before deploying new operator versions.

---

### Q: Describe a situation where an EKS cluster's AWS Load Balancer Controller–managed Application Load Balancers began accumulating stale target group registrations, causing intermittent 502 errors after frequent pod churn from Karpenter consolidation. How did you identify and resolve the systemic issue?

**Key points an interviewer wants to hear:**

- **Symptom pattern**: 502s were intermittent and correlated with Karpenter consolidation windows (every 10–30 minutes); ALB access logs showed `502 Target.DeregistrationInProgress` and `Target.FailedHealthChecks` for IPs that no longer existed in the VPC, confirming stale target registrations.
- **Root cause**: The ALB Controller's target deregistration path depends on pod `Terminating` lifecycle events propagating before the ALB stops sending traffic; Karpenter's aggressive node termination (especially with `terminationGracePeriodSeconds` < ALB connection draining timeout) meant pods were killed before ALB finished draining; in `IP` target mode, each pod IP is registered directly, so high pod churn created a lag between Kubernetes state and ALB target group state.
- **Diagnosis steps**: Cross-referenced ALB Controller logs (`kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller`) for `TargetGroup deregistration` timing; compared pod termination timestamps from API server audit logs against ALB CloudTrail `DeregisterTargets` API calls; confirmed draining timeout was 300 seconds but Karpenter's `terminationGracePeriodSeconds` was 30 seconds.
- **Immediate fix**: Set ALB annotation `alb.ingress.kubernetes.io/target-group-attributes: deregistration_delay.timeout_seconds=30` to match the pod termination window, reducing the stale registration window; added a `preStop` hook with a `sleep 10` to allow the ALB to route traffic away before the pod's SIGTERM handler began.
- **Systemic fix**: Implemented Karpenter `NodePool` with `terminationGracePeriodSeconds: 120` aligned to the application's actual shutdown time plus connection draining buffer; enabled ALB `slow_start.duration_seconds` for gradual ramp-up on new pod registrations to avoid 502s on new pod registration too.
- **Monitoring**: Added CloudWatch alarm on ALB `HTTPCode_Target_5XX_Count` with 1-minute evaluation; Prometheus alert on `aws_alb_target_response_time_p99 > 2s` during Karpenter consolidation windows as an early warning.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cost attribution and chargeback at scale — ensuring per-team, per-service AWS spend is accurately measured, reported, and enforced with guardrails across a large multi-tenant EKS cluster?

**Key points an interviewer wants to hear:**

- **Labeling taxonomy as the foundation**: Mandate Kubernetes labels (`team`, `service`, `env`, `cost-center`) on all workload resources via a Validating Webhook (OPA/Gatekeeper `ConstraintTemplate`) that rejects Deployments, StatefulSets, and Jobs missing required labels; propagate these labels to pods so cost tools can correlate pod-hour spend to business owners.
- **Node-level cost attribution with Kubecost or OpenCost**: Deploy Kubecost or the CNCF OpenCost project, which integrates with AWS Pricing API and


---

## 🗓️ Added 2026-11-12 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-12 21:43 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod preemption and priority class hygiene — ensuring critical workloads always get resources without enabling priority abuse across teams?

**Model Answer:**

- Define a small, governed set of `PriorityClass` objects (e.g., `system-critical`, `high`, `medium`, `low-batch`) managed via GitOps; never allow teams to create their own PriorityClasses by enforcing RBAC that restricts `priorityclasses` create/update to platform admins only.
- Use an OPA/Gatekeeper or Kyverno policy to allowlist which PriorityClass values each namespace may assign — a batch team cannot claim `system-critical` even if the object exists cluster-wide.
- Set a cluster-wide default PriorityClass so unspecified workloads land at a known, non-zero baseline rather than 0, preventing accidental preemption of batch jobs by default pods.
- Reserve the `system-node-critical` and `system-cluster-critical` built-in classes exclusively for DaemonSets and control-plane add-ons; audit weekly for any non-platform pods claiming these.
- Instrument scheduling events: alert on `kubectl get events --field-selector reason=Preempting` spikes; correlate preemption victims against their priority class to detect misconfiguration quickly.
- Document the trade-off: overly broad use of high-priority classes defeats the purpose and can starve node-critical DaemonSets, so policy gates are the enforcement backstop, not team trust.

---

### Q: A production EKS cluster's AWS VPC CNI (amazon-vpc-cni) is exhausting ENI and secondary IP capacity on nodes during a traffic surge, causing new pods to remain in `ContainerCreating` with "failed to assign an IP address" errors. How do you diagnose and remediate this in real time, and what architectural changes prevent recurrence?

**Model Answer:**

**Immediate diagnosis:**
- Check `kubectl describe node <node>` for `vpc.amazonaws.com/pod-count` and compare against the instance type's ENI × IPs-per-ENI limit (documented in the VPC CNI GitHub).
- Inspect `ipamd` logs: `kubectl logs -n kube-system -l k8s-app=aws-node -c aws-node` for `InsufficientCidrBlocks`, `no free IP` or `AssignPrivateIpAddresses throttled` errors.
- Verify the VPC subnet still has available IPs: `aws ec2 describe-subnets --subnet-ids <id>` — subnet exhaustion is a separate but similar failure mode.

**Immediate remediation:**
- If the node limit is the bottleneck, Karpenter or Cluster Autoscaler should already be adding nodes; if not, check for Karpenter budget limits or CA scale-down lock preventing new nodes.
- Temporarily increase `WARM_IP_TARGET` / `MINIMUM_IP_TARGET` environment variables on `aws-node` DaemonSet to allow ipamd to pre-warm more IPs, but recognize this increases IP consumption per node.
- As a fast path, cordon and drain overloaded nodes to redistribute scheduling pressure to new nodes that join with fresh ENI capacity.

**Architectural prevention:**
- Enable **prefix delegation** (`ENABLE_PREFIX_DELEGATION=true`) on Nitro-based instances, multiplying available pod IPs per ENI from ~15 to ~256 without increasing ENI count.
- Right-size node instance types; memory/CPU-optimized instances with high ENI limits (e.g., `m6i.4xlarge`) better match dense pod packing requirements.
- Use multiple, properly sized subnets per AZ with `/22` or larger CIDR blocks, and monitor free IP count via CloudWatch VPC metrics with alarms at 20% remaining.
- Consider **custom networking** to separate pod IPs onto secondary subnets, decoupling pod IP space from the primary node subnet.

---

### Q: Describe a situation where an EKS cluster's Horizontal Pod Autoscaler was scaling correctly based on CPU metrics, but a downstream service experienced cascading failures during scale-out events. Walk through your investigation and the architectural safeguards you put in place.

**Model Answer:**

In a previous role, HPA was correctly scaling a stateless API service from 5 to 40 replicas under load, but the downstream PostgreSQL RDS proxy was rejecting connections during the ramp-up, causing 503s that fed back into the load signal and triggered further scaling — a classic autoscaling death spiral.

**Investigation:**
- Correlated HPA scale events (`kubectl describe hpa`) timestamps with RDS Proxy `DatabaseConnectionRequests` and `ClientConnectionsReceived` CloudWatch metrics — connection count spiked 8× in under 90 seconds.
- Identified that each new pod opened its connection pool eagerly (pool min-size = 10), so 35 new pods simultaneously established ~350 new connections, overwhelming the proxy's `MaxConnectionsPercent` setting.
- Application logs confirmed `connection pool exhausted` errors starting 15 seconds after each scale event.

**Architectural safeguards implemented:**
1. **HPA scale-up stabilization**: Set `behavior.scaleUp.stabilizationWindowSeconds=120` and limited `policies` to add a maximum of 4 pods per 60 seconds, slowing the ramp rate without affecting scale-down agility.
2. **Lazy connection pool initialization**: Changed the application to open connections on first request, not at startup, reducing the connection surge per new pod.
3. **RDS Proxy connection limits**: Tuned `MaxConnectionsPercent` with headroom and enabled connection pinning awareness in the app.
4. **KEDA `ScaledObject` cooldown**: Migrated to KEDA with a custom scale-up cooldown and a stabilization window tied to p99 latency rather than raw CPU, giving a more accurate load signal.
5. **Circuit breaker at the client**: Added Resilience4j circuit breaker so upstream callers shed load rather than compounding retry storms during the brief instability window.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes Secret encryption at rest and in transit — ensuring Secrets are never stored unencrypted in etcd, never logged, and rotated safely without workload disruption?

**Model Answer:**

**Encryption at rest:**
- Enable EKS envelope encryption for Kubernetes Secrets using an AWS KMS Customer Managed Key (CMK) at cluster creation; this wraps the etcd data encryption key with KMS so Secrets are never stored in plaintext in etcd.
- Apply a KMS key policy that restricts `kms:Decrypt` to the EKS control plane IAM role only, and enable KMS CloudTrail logging to audit every Secret decryption event.
- For brownfield clusters, enable encryption post-creation via `aws eks associate-encryption-config`, then run `kubectl get secrets -A -o json | kubectl replace -f -` to force re-encryption of all existing Secrets under the new CMK.

**Prevention of Secret exposure in logs and manifests:**
- Enforce via Kyverno policy that no `env` or `envFrom` fields reference Secret values directly in logged admission requests; require all Secret consumption to go through volume mounts or the Secrets Store CSI Driver.
- Configure API server audit policy to `omit` `requestObject` and `responseObject` for `secrets` resource verbs, preventing Secret values from appearing in CloudWatch Logs audit trails.
- Block `kubectl get secret -o yaml` in production namespaces by restricting `get` verb on `secrets` to break-glass roles only, enforced via RBAC and audited with Falco rules.

**Safe rotation without workload disruption:**
- Use the **Secrets Store CSI Driver with AWS Secrets Manager** as the authoritative store; set a `rotationPollInterval` on `SecretProviderClass` so the CSI driver picks up new secret versions automatically without pod restarts.
- For Kubernetes-native Secrets, use External Secrets Operator (ESO) to sync from Secrets Manager; ESO will update the Secret object, and workloads consuming it via volume mounts receive the new value on the next kubelet sync cycle (no restart required), while env-var-based workloads require a rolling restart — which is another reason to enforce volume-mount consumption.
- Implement a rotation runbook that includes: (1) pre-rotate validation in


---

## 🗓️ Added 2026-11-13 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-13 21:10 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes HorizontalPodAutoscaler (HPA) safety — ensuring autoscaling decisions don't destabilize production services during rapid demand spikes or scale-down events?

**Key points an interviewer wants to hear:**

- **Stabilization windows**: Configure `scaleDown.stabilizationWindowSeconds` (default 300 s) and `scaleUp.stabilizationWindowSeconds` to prevent thrashing; tune per workload SLO, not globally.
- **Scaling policies**: Use `selectPolicy: Max` for scale-up (fastest growth wins) and `selectPolicy: Min` for scale-down (most conservative wins); set `periodSeconds` and `percent`/`pods` limits to cap the rate of change per evaluation cycle.
- **Custom and external metrics**: Prefer application-level metrics (queue depth via KEDA, RPS via Prometheus Adapter) over raw CPU to get leading indicators; raw CPU is a lagging signal and causes late, overshooting scale-ups.
- **Floor and ceiling guardrails**: Enforce `minReplicas` ≥ 2 (or ≥ AZ count) and `maxReplicas` via OPA/Kyverno policies so no team accidentally sets `minReplicas: 0` on a critical service.
- **PDB coordination**: HPA scale-down is subject to PodDisruptionBudget; ensure `maxUnavailable` and `minAvailable` on the PDB are consistent with the HPA's minimum so evictions don't breach availability targets.
- **Conflict prevention**: Prohibit simultaneous HPA and VPA in `Auto`/`InPlaceOrRecreate` mode on the same target — use VPA in `Off` or `Initial` mode for right-sizing recommendations, then feed results into HPA resource requests via GitOps.
- **Observability**: Alert on `kube_horizontalpodautoscaler_status_condition{condition="ScalingLimited"}` to detect when HPA is capped by `maxReplicas` or Cluster Autoscaler node headroom, surfacing capacity planning gaps before they become incidents.

---

### Q: A production EKS cluster's AWS VPC CNI is reporting `ipamd` errors — specifically `InsufficientFreeAddressesInSubnet` — causing new pods to remain in `ContainerCreating` indefinitely. How do you diagnose and resolve this?

**Diagnosis steps:**

1. **Confirm the signal**: `kubectl describe pod <pod>` shows `failed to assign an IP address`; `kubectl logs -n kube-system aws-node-<node>` shows `InsufficientFreeAddressesInSubnet` from `ipamd`.
2. **Check subnet exhaustion**: In the AWS Console or via `aws ec2 describe-subnets`, inspect `AvailableIpAddressCount` for each AZ's pod subnet — confirm which subnets are at or near exhaustion.
3. **Review ENI and IP demand**: `kubectl get node -o json | jq` to correlate node count × (max ENIs × secondary IPs per ENI) against subnet CIDR size; check whether WARM_IP_TARGET / MINIMUM_IP_TARGET tuning is over-pre-allocating.

**Resolution path:**

- **Short-term**: Reduce `WARM_IP_TARGET` and `MINIMUM_IP_TARGET` environment variables in the `aws-node` DaemonSet to lower idle IP pre-allocation; restart `ipamd` pods to reclaim unused addresses.
- **Custom networking**: Enable VPC CNI custom networking (`AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true`) to redirect pod IPs to dedicated, larger secondary subnets while nodes keep their primary ENIs in the original subnet — avoids exhausting node subnets.
- **Prefix delegation**: Enable `ENABLE_PREFIX_DELEGATION=true` (requires Nitro instances) to assign /28 prefixes per ENI, multiplying available IPs by 16× without adding subnets.
- **Long-term**: Right-size subnets at VPC design time (minimum /20 per AZ for pods), use separate pod subnets from node subnets, and add CloudWatch alarms on `AvailableIpAddressCount < threshold` to get ahead of exhaustion.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes Service Account token security — including short-lived token rotation, least-privilege IRSA scoping, and preventing token misuse across namespaces?

**Key architectural points:**

- **Projected service account tokens (PSAP)**: Ensure all pods mount tokens via `serviceAccountToken` volume projection with an explicit `expirationSeconds` (≤ 3600 s); disable legacy auto-mount globally using `automountServiceAccountToken: false` at the namespace's default ServiceAccount, then opt in per workload.
- **IRSA least-privilege scoping**: Each microservice gets its own dedicated IAM role with an OIDC trust policy scoped to `system:serviceaccount:<namespace>:<serviceaccount>` — never share roles across namespaces or teams; audit with AWS IAM Access Analyzer.
- **Namespace isolation enforcement**: Use Kyverno or OPA Gatekeeper policies to block ServiceAccount objects from being created without an explicit IRSA annotation, and to prevent cross-namespace role bindings that could allow token projection into unrelated pods.
- **Token audience restriction**: Set explicit `audiences` in projected token volumes matching only the intended AWS STS audience (`sts.amazonaws.com`) or in-cluster service; this prevents a token stolen from one context from being replayed against a different service.
- **Audit and detection**: Enable Kubernetes audit logging for `create/get` on `serviceaccounts/token`; ship to CloudWatch Logs Insights and alert on tokens requested by unexpected principals or at unusual rates (potential exfiltration).
- **Secret zero elimination**: Prohibit long-lived IAM access keys in pods via SCP and Kyverno — IRSA short-lived tokens should be the only credential path; run AWS Config rule `iam-no-inline-policy` and periodic IAM credential reports.
- **Rotation validation**: Use `kubectl auth can-i` and AWS CloudTrail to periodically validate that service accounts can only assume their intended roles and that token refresh flows are functioning before expiry windows close.

---

### Q: Describe a situation where an EKS cluster's Karpenter-managed nodes began launching in incorrect Availability Zones, causing StatefulSet pods to be unable to reattach their EBS-backed PersistentVolumes and remain in a `Pending` state.

**Situation:**
After a Karpenter NodePool topology change (removing an explicit AZ constraint), new nodes began launching in the lowest-cost AZ regardless of where existing PVCs had been provisioned. StatefulSet pods with `volumeClaimTemplates` backed by `gp3` EBS volumes could not reschedule because EBS volumes are AZ-scoped, leaving pods `Pending` with `volume node affinity conflict`.

**Diagnosis:**
- `kubectl describe pod <pod>` showed `node(s) had volume node affinity conflict` — the scheduler couldn't find a node in `us-east-1a` where the PVC resided.
- `kubectl get pv <pv> -o yaml` confirmed `nodeAffinity.required` pinned the volume to `us-east-1a`.
- Karpenter logs showed the new NodePool lacked `topology.kubernetes.io/zone` requirements, so Karpenter launched nodes wherever spot capacity was cheapest.

**Resolution:**
- **Immediate**: Cordoned and drained the misplaced nodes; Karpenter re-launched replacements after adding an explicit `karpenter.sh/capacity-type` and `topology.kubernetes.io/zone` requirement matching the zones where PVCs existed.
- **StatefulSet AZ pinning**: Added `volumeBindingMode: WaitForFirstConsumer` (already default for `gp3` StorageClass) — confirmed it was not being overridden; added pod `topologySpreadConstraints` to pin StatefulSet replicas per AZ.
- **NodePool hardening**: Defined per-AZ NodePools for stateful workloads with explicit zone requirements; used a separate NodePool without zone constraints only for stateless workloads.
- **Preventive guardrails


---

## 🗓️ Added 2026-11-14 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-14 19:41 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes topology spread constraints to achieve true multi-AZ resilience without sacrificing scheduling throughput?

**Model Answer:**

Topology spread constraints are the primary mechanism, but naive configurations cause scheduling failures at scale. The strategy covers several layers:

- **Baseline policy via admission:** Use OPA/Gatekeeper or Kyverno to inject or validate `topologySpreadConstraints` at the namespace or workload tier level, enforcing a minimum `maxSkew` (typically 1 or 2) across `topology.kubernetes.io/zone` for all Deployment and StatefulSet pods with `replicas > 1`.
- **WhenUnsatisfiable tuning:** Use `DoNotSchedule` only for critical, latency-sensitive workloads; use `ScheduleAnyway` for batch or best-effort tiers to avoid scheduling deadlock when AZ node capacity is temporarily asymmetric.
- **Karpenter integration:** Ensure Karpenter NodePools span all target AZs with equal weight; a topology spread constraint requesting zone balance is useless if the provisioner only targets one or two AZs. Set `consolidationPolicy: WhenEmpty` carefully to avoid Karpenter consolidating nodes into fewer AZs.
- **Label hygiene:** Validate that all nodes carry the standard `topology.kubernetes.io/zone` label; custom AMIs or bootstrap scripts that strip well-known labels silently break zone-awareness.
- **Scheduling throughput:** At >1,000 pods/min scheduling rates, complex spread constraints add measurable kube-scheduler latency. Mitigate by keeping constraint selectors narrow (`labelSelector` scoped to the specific workload) rather than broad cluster-wide matchers.
- **Canary validation:** Run periodic synthetic pod scheduling tests per namespace to assert AZ distribution via `kubectl get pods -o wide` aggregation, feeding results into an SLO dashboard alongside AZ-level error budgets.

---

### Q: A production EKS cluster's AWS Node Termination Handler (NTH) is correctly deployed, but Spot Instance interruptions are still causing abrupt pod terminations without graceful drain. How do you diagnose and resolve this?

**Model Answer:**

The most common root cause is a mismatch between NTH's operating mode and the node lifecycle event path:

1. **Mode mismatch:** NTH supports two modes — IMDS (instance metadata polling) and Queue (SQS-based EventBridge events). If NTH is running in IMDS mode but nodes are launched by Karpenter (which uses `aws-node-termination-handler` queue-mode events natively via its own interruption handling), NTH may not receive the event in time or at all. Confirm which mode is active via NTH's `--enable-sqs-termination` flag and pod logs.
- **Karpenter native interruption:** Karpenter ≥0.19 has built-in Spot interruption handling via its own SQS queue; deploying NTH alongside it in queue mode causes duplicate drain attempts and race conditions. Remove NTH entirely if Karpenter is the node provisioner.
2. **IAM permissions:** Verify the NTH DaemonSet's service account has `sqs:ReceiveMessage`, `sqs:DeleteMessage`, and `ec2:DescribeInstances` permissions; missing permissions cause silent queue-read failures.
3. **SQS queue subscription:** Confirm the EventBridge rule targets the correct SQS queue ARN and that the queue policy allows `events.amazonaws.com` as a principal. Missing queue policy is a frequent misconfiguration.
4. **cordon-and-drain timing:** The Spot interruption notice is 2 minutes. Validate that workload `terminationGracePeriodSeconds` + application SIGTERM handling completes within ~90 seconds to leave buffer for node drain and AWS deregistration.
5. **PodDisruptionBudget conflicts:** A PDB with `minAvailable` equal to current replicas blocks drain indefinitely. NTH will log `eviction failed due to PDB` — resolve by either relaxing PDBs or enabling NTH's `--ignore-daemon-sets-on-node-drain` and `--force-drain-timeout` flags appropriately.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes network policy at scale across hundreds of namespaces using a GitOps-driven, auditable approach?

**Model Answer:**

At hundreds-of-namespaces scale, hand-crafted NetworkPolicy per team becomes unmanageable. The architecture layers policy generation, enforcement, and audit:

- **Policy-as-code templates:** Store parameterized NetworkPolicy templates in a central GitOps repository (Flux or ArgoCD). Namespace onboarding automation (a Helm chart or Crossplane Composition) renders namespace-specific policies from templates, ensuring every namespace gets a default-deny-all ingress/egress baseline plus whitelisted egress to CoreDNS and AWS metadata.
- **Cilium as the enforcement engine:** Replace the default VPC CNI network policy enforcement with Cilium in `chaining` or `flannel` mode (or full Cilium CNI) to gain L7 policy, `CiliumNetworkPolicy` CRDs for DNS-aware egress, and Hubble for real-time flow visibility — capabilities absent from vanilla VPC CNI NetworkPolicy.
- **Policy validation in CI:** Use `netpol-validator` or `kube-policy-advisor` in pull-request pipelines to syntax-check policies and simulate traffic matrices before merge.
- **OPA/Kyverno guardrails:** Enforce that every namespace contains at least one default-deny NetworkPolicy via a Kyverno ClusterPolicy `validate` rule; block namespace creation if the GitOps onboarding PR hasn't applied the base policy set.
- **Audit and drift detection:** Run periodic `kubectl get networkpolicy -A` exports compared against GitOps desired state; alert on out-of-band policies or missing baselines. Hubble's flow audit log feeds a SIEM for compliance evidence.
- **Egress FQDN control:** Use `CiliumNetworkPolicy` DNS egress rules (`toFQDNs`) for SaaS dependencies rather than IP-range-based rules, which drift as providers change IPs; this removes manual IP-list maintenance from team backlogs.

---

### Q: Describe a situation where EKS workloads began experiencing intermittent `context deadline exceeded` errors when calling AWS service APIs, but all AWS service health dashboards showed green. How did you identify and resolve the root cause?

**Model Answer:**

This scenario typically points to a data-plane or VPC-level issue invisible to AWS service health dashboards:

**Investigation steps:**

1. **Correlate timing:** Cross-referenced the error timestamps with node-level metrics — the spikes correlated precisely with Cluster Autoscaler scale-out events, suggesting a network path disruption during node provisioning.
2. **NAT Gateway bottleneck:** Checked VPC NAT Gateway CloudWatch metrics (`ConnectionAttemptCount`, `PacketsDropCount`, `ErrorPortAllocation`). Found `ErrorPortAllocation` spiking during scale-out as hundreds of new pods simultaneously initiated HTTPS connections to AWS endpoints, exhausting NAT Gateway port allocation (65,535 concurrent connections per NAT Gateway per destination IP).
3. **Resolution — VPC Endpoints:** Deployed AWS PrivateLink VPC Interface Endpoints for the affected services (S3, STS, ECR, Secrets Manager, CloudWatch). This eliminated NAT Gateway traversal for intra-AWS API calls, removed the port exhaustion vector, and reduced per-call latency by ~15ms.
4. **Resolution — endpoint expansion:** For services without PrivateLink support, added a second NAT Gateway in each AZ and distributed pod egress across them via route table segmentation, horizontally scaling port capacity.
5. **SDK retry tuning:** Identified that some SDKs used aggressive exponential backoff with `MaxAttempts=1`, amplifying the user-visible error rate. Increased `MaxAttempts` to 3 with jitter as a short-term mitigation while endpoints were provisioned.
6. **Preventive monitoring:** Added CloudWatch alarms on `ErrorPortAllocation > 0` per NAT Gateway and built a runbook linking the alarm to the VPC Endpoint expansion playbook, ensuring future scale events are handled proactively.


---

## 🗓️ Added 2026-11-15 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-15 20:07 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node-level kernel and OS parameter tuning (sysctl) safely across heterogeneous node groups?

**Key points an interviewer wants to hear:**

- **Safe vs. unsafe sysctls**: Kubernetes classifies sysctls as *safe* (namespaced, no cross-pod blast radius — e.g., `net.ipv4.tcp_keepalive_time`) and *unsafe* (node-scoped — e.g., `vm.max_map_count`). Safe sysctls can be set via `pod.spec.securityContext.sysctls`; unsafe ones require the kubelet `--allowed-unsafe-sysctls` flag on each node group.
- **Node group customization**: Use EKS managed node group launch templates or Karpenter `EC2NodeClass` `userData` to inject `kubelet` configuration overrides and `sysctl` commands via a bootstrap script or AL2/Bottlerocket settings, keeping node-class-specific tuning scoped to the correct node pools.
- **Admission control enforcement**: Deploy an OPA/Gatekeeper or Kyverno policy that whitelists only the approved sysctl keys per namespace tier (e.g., only Elasticsearch workloads in `data-plane` namespace may request `vm.max_map_count`), preventing arbitrary unsafe tuning from propagating cluster-wide.
- **Bottlerocket preference**: For security-sensitive clusters, prefer Bottlerocket nodes; its toml-based settings API (`settings.kernel.sysctl`) lets you version-control OS parameters in a GitOps pipeline with explicit audit trails rather than raw `userData` scripts.
- **Testing pipeline**: Gate sysctl changes behind a canary node group promotion pipeline — apply, run node conformance + application smoke tests, then roll forward — to avoid silent kernel regression across a fleet.
- **Observability**: Emit node-level metrics (via `node_exporter` or CloudWatch Agent) and correlate sysctl tuning changes with application latency/throughput dashboards so rollback decisions are data-driven.

---

### Q: A production EKS cluster's AWS Application Load Balancer (ALB) suddenly starts returning `502 Bad Gateway` responses for a subset of paths during a high-traffic event. Pod health checks are passing. How do you systematically diagnose and resolve this?

**Diagnosis approach:**

1. **Isolate the scope**: Determine whether 502s are path-specific, target-group-specific, or AZ-specific by querying ALB access logs in S3 (field: `elb_status_code`, `target_status_code`, `target_processing_time`). A `target_status_code` of `-` means the ALB couldn't establish a TCP connection; a `502` with a valid target code means the backend sent a malformed HTTP response.
2. **Target group registration lag**: During scale-out events, new pod IPs may be registered in the target group but not yet passing health checks — ALB continues to route to them. Verify with `aws elbv2 describe-target-health`; look for `initial` or `unhealthy` states co-incident with the event window.
3. **Keep-alive mismatch**: A common EKS 502 root cause — the application closes the connection slightly before ALB's idle timeout. ALB sends a request on what it thinks is a live connection, gets a TCP RST, and returns 502. Fix by setting the application server's keep-alive timeout to 5–10 seconds *above* the ALB idle timeout (default 60 s).
4. **Pod `readinessGate` / deregistration timing**: If `aws-load-balancer-controller` target-group binding is used, ensure pods have `readinessGate: target-health.elbv2.k8s.aws/v1beta1` so the pod is not marked Ready until the target is healthy, preventing premature traffic.
5. **Response size / header limits**: Check if 502s correlate with specific large responses; ALB has a 1 MB response header limit. Review application logs for oversized headers (e.g., JWT or cookie bloat).
6. **Resolution**: Tune server keep-alive timeouts, add readiness gates, and if traffic surge caused target registration lag, pre-warm targets or switch to IP mode with a faster health check interval (`HealthCheckIntervalSeconds: 10`, `HealthyThresholdCount: 2`).

---

### Q: How do you design an EKS multi-account, multi-region disaster recovery (DR) strategy that meets an RTO of 15 minutes and RPO of 5 minutes for stateful Kubernetes workloads?

**Key architectural decisions:**

- **Control plane**: EKS control plane is regional and AWS-managed; DR means pre-provisioning a *warm standby* cluster in the DR region (not cold, given 15-minute RTO). Use Terraform/CDK with identical cluster configurations stored in Git; apply continuously via GitOps so the standby cluster stays config-synchronized.
- **Stateful data replication**: For EBS-backed workloads, use **AWS Backup cross-region copy** with 5-minute snapshot schedules and EBS fast snapshot restore in the DR region. For RDS/Aurora, use Global Database (sub-second replication, <1 min RPO). For self-managed stores (Kafka, Cassandra), deploy **Velero** with Restic/Kopia to S3 Cross-Region Replication for PVC-level backups.
- **GitOps state synchronization**: Run ArgoCD or Flux in both regions watching the same Git repo. The standby cluster runs in `Suspended` sync mode; on failover, resume sync to rapidly converge application state without manual manifest re-application.
- **Traffic failover**: Use Route 53 health checks with latency or failover routing. ALB/NLB endpoints in the DR region are pre-warmed (idle, scaled to minimum). During failover, update Route 53 weighted records (automated via Lambda triggered by CloudWatch alarm or AWS FIS experiment runbook).
- **IAM and secrets**: IRSA OIDC providers must be pre-configured in the DR account. Secrets Manager cross-region replication ensures secrets are available without manual intervention.
- **DR drill automation**: Implement quarterly automated failover drills using AWS Resilience Hub to validate RTO/RPO against defined thresholds, with runbook automation in SSM to execute the failover sequence, generate a report, and fail back automatically.
- **Tradeoff**: Warm standby costs ~40–60% of production; evaluate active-active with weighted routing if cost is a concern, though it increases operational complexity for stateful workloads.

---

### Q: Describe a situation where Karpenter-provisioned nodes using custom AMIs began failing to join the EKS cluster intermittently, with no errors visible in EC2 instance launch logs. How did you diagnose and resolve it?

**Situation**: After migrating from EKS-optimized Amazon Linux 2 AMIs to a hardened custom AMI built via EC2 Image Builder, approximately 15% of Karpenter-launched nodes failed to register with the cluster, causing pending pods and Karpenter to continuously launch replacement nodes — compounding the problem.

**Diagnosis steps**:
1. **EC2 System Log**: Retrieved instance console output via `aws ec2 get-console-output` for a failing instance. This showed `bootstrap.sh` completing successfully but `kubelet` failing with `x509: certificate signed by unknown authority` — indicating the node couldn't validate the EKS API server certificate.
2. **CA bundle mismatch**: The custom AMI's `/etc/eks/ca.crt` was baked in at build time from a cluster that had since rotated its certificate authority. Karpenter injects the cluster CA via `userData`, but the bootstrap script was using a pre-baked CA path instead of the injected one.
3. **UserData inspection**: Decoded the base64 `userData` from a Karpenter-launched instance (via EC2 `describe-instances`) and confirmed the `--b64-cluster-ca` argument was correctly injected but the bootstrap script's pre-baked CA was taking precedence due to a conditional in the custom AMI's `bootstrap.sh` override.
4. **IMDSv2 investigation**: Separately confirmed that IMDSv2 was enforced (`HttpTokens: required`) and the bootstrap script was updated to use it — ruling out metadata service issues.

**Resolution**:


---

## 🗓️ Added 2026-11-16 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-16 23:38 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod identity migration from IRSA to EKS Pod Identity — covering rollout, compatibility, and security posture improvements?

**Model Answer:**

EKS Pod Identity (introduced in late 2023) simplifies the IRSA model by removing the OIDC federation dependency and instead using an in-cluster agent (`eks-pod-identity-agent` DaemonSet) that vends credentials via a localhost endpoint, similar to EC2 instance metadata.

**Migration strategy:**

- **Phased rollout:** Install the `eks-pod-identity-agent` add-on first; it is non-disruptive and coexists with IRSA. Migrate non-critical workloads first, then critical ones, keeping IRSA trust policies intact until fully cut over.
- **IAM association model:** Replace OIDC trust policies with `aws eks create-pod-identity-association`, scoping to `namespace/serviceaccount` pairs — this removes the per-cluster OIDC thumbprint rotation burden.
- **Security posture improvements:** Pod Identity tokens are audience-scoped to `pods.eks.amazonaws.com`, have a 1-hour TTL with automatic rotation by the agent, and are never mounted as projected volumes, reducing exposure from compromised node filesystems.
- **Compatibility gates:** Pod Identity requires EKS 1.24+ and the agent add-on; it does not yet support Windows nodes or Fargate (as of 2024), so those workloads must retain IRSA. Enforce via OPA/Kyverno policies that gate Pod Identity use to supported node types.
- **Drift prevention:** Use GitOps to manage `PodIdentityAssociation` resources via the AWS Controllers for Kubernetes (ACK) or Terraform, ensuring IAM associations are version-controlled alongside workload manifests.
- **Observability:** CloudTrail records `AssumeRoleForPodIdentity` calls; alert on unexpected role assumption or spikes indicating misconfigured service accounts.

The key interview point is articulating *why* Pod Identity improves on IRSA (no OIDC thumbprint management, simpler trust policies, shorter-lived credentials) while being clear on current feature gaps.

---

### Q: A production EKS cluster running Fargate workloads is experiencing unpredictable pod evictions under moderate load. Describe how you would diagnose and resolve this.

**Model Answer:**

Fargate pods are evicted when they exceed the vCPU/memory limits of their allocated Fargate profile size, since each pod runs on a dedicated micro-VM with no node-level buffer. The root cause is almost always resource over-commitment or profile misconfiguration.

**Diagnosis steps:**

1. **Examine eviction events:** `kubectl describe pod <pod>` — Fargate evictions show `OOMKilled` or `Evicted` with reason `The node was low on resource: memory` referencing the underlying Fargate node, not a shared node.
2. **Check actual consumption vs. requests:** Fargate allocates the pod's vCPU/memory based on the *sum of all container requests + 256 MiB overhead*; if requests are under-set, the allocated Fargate size is too small for actual usage. Use CloudWatch Container Insights or `kubectl top pod` to compare.
3. **Fargate profile sizing tiers:** Fargate silently rounds up to the nearest valid vCPU/memory combination (e.g., 0.25 vCPU/0.5 GB → 0.5 vCPU/1 GB). If the actual workload exceeds even the rounded-up tier, eviction occurs.
4. **Init container resource accounting:** Init container requests count toward the pod's allocation ceiling; oversized init containers can inflate the allocated tier but undersized ones can trigger eviction if the runtime spike exceeds limits.

**Resolution:**

- Tune container `requests` to accurately reflect P95 consumption; Fargate uses requests (not limits) for sizing.
- Use VPA in recommendation mode to gather right-sizing data, then bake correct requests into manifests.
- For bursty workloads, set `requests` closer to peak usage since Fargate has no node-level headroom to absorb spikes.
- If the workload is inherently bursty beyond Fargate's sizing model, evaluate migrating to managed node groups with Karpenter, which provides more flexible bin-packing.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes control plane audit log–driven threat detection — integrating with AWS security services at scale across hundreds of clusters?

**Model Answer:**

EKS control plane audit logs, when enabled via the EKS logging configuration, stream to CloudWatch Logs and capture every API server request with user identity, resource, verb, and response code — forming the backbone of Kubernetes threat detection.

**Architecture:**

- **Enable audit logs cluster-wide:** Use Terraform/CDK to enforce `enabledTypes: [audit, authenticator]` on every cluster at provisioning time; enforce via AWS Config custom rule or SCP that flags clusters with audit logging disabled.
- **Route to centralized SIEM:** Use CloudWatch Logs subscription filters to stream audit logs to a central Kinesis Data Firehose, then to S3 + OpenSearch or a third-party SIEM (Splunk, Datadog). Normalize across clusters using cluster name as a log field.
- **Amazon GuardDuty EKS Protection:** Enable GuardDuty EKS Audit Log Monitoring, which provides managed threat intelligence over audit logs (e.g., detecting `EKS:AnonymousAccessGranted`, `Kubernetes:SuccessfulAnonymousAccess`, privilege escalation patterns) without custom rule authoring.
- **Custom detection rules:** Layer custom CloudWatch Metric Filters or SIEM rules for: `exec` into privileged pods, `create` of `ClusterRoleBinding` to `cluster-admin`, mass `secret get` operations, and service account token creation outside CI/CD pipelines.
- **Response automation:** Use EventBridge rules triggered by GuardDuty findings to invoke Lambda functions that quarantine compromised service accounts (patch RBAC, revoke IRSA associations) or cordon affected nodes.
- **Retention and compliance:** Enforce 90-day hot retention in CloudWatch + 1-year cold in S3 Glacier via lifecycle policies; tag logs with cluster owner for compliance reporting.

The key differentiator is combining GuardDuty's managed ML-based detection with custom rules for environment-specific threat patterns, with automated remediation loops rather than purely alerting.

---

### Q: Describe a situation where an EKS cluster's AWS EBS CSI Driver–managed volumes began experiencing "volume attachment timeout" failures during rapid scale-out events, and how you resolved it.

**Model Answer:**

**Situation:** During a Black Friday scale-out event, EBS CSI Driver pods were logging `WaitForAttach: attachment timeout` errors. New pods requiring EBS volumes remained in `ContainerCreating` for 5–10 minutes before eventually succeeding or failing, causing SLA breaches.

**Diagnosis:**

1. **EC2 API rate limiting:** Checked CloudTrail for `AttachVolume` and `DescribeVolumes` calls; found `RequestLimitExceeded` errors — the EBS CSI controller was issuing hundreds of attach calls simultaneously as Karpenter launched a large node batch.
2. **Controller replica count:** The EBS CSI controller was running as a single replica (`Deployment` with `replicas: 1`), serializing all attachment operations through one goroutine pool.
3. **Node availability zone mismatch:** Some pods were scheduled to nodes in a different AZ than their EBS volume's AZ (volumes are AZ-scoped), causing attachment to fail entirely and triggering fallback retries that consumed API quota.
4. **`VolumeAttachLimit` per node:** Some instance types (e.g., `m5.large`) have a default limit of 25 EBS volumes; nodes were approaching this limit, causing queuing at the driver level.

**Resolution:**

- **Scale EBS CSI controller:** Increased controller replicas to 3 with pod anti-affinity across AZs to increase parallelism and provide HA.
- **AZ-pinned scheduling:** Enforced `volumeBindingMode: WaitForFirstConsumer` on StorageClasses (already set, but a legacy StatefulSet was using an old `Immediate`-binding class)


---

## 🗓️ Added 2026-11-17 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-17 22:46 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod networking performance — ensuring consistent, low-latency, high-throughput pod-to-pod communication at scale using AWS VPC CNI and related tooling?

**Key points an interviewer wants to hear:**

- **CNI tuning:** Enable `ENABLE_PREFIX_DELEGATION=true` and `WARM_PREFIX_TARGET` to reduce ENI thrashing and improve IP allocation speed; set `MINIMUM_IP_TARGET` and `WARM_IP_TARGET` per node class based on workload density profiling.
- **Instance selection:** Choose network-optimized instance families (e.g., `c6gn`, `m6i`, `r6i`) with sufficient network bandwidth and ENI limits; use Karpenter `NodePool` requirements to enforce these constraints and avoid "noisy neighbor" ENI contention.
- **Pod bandwidth QoS:** Annotate pods with `kubernetes.io/ingress-bandwidth` and `kubernetes.io/egress-bandwidth` via the bandwidth CNI plugin chained to the VPC CNI, enforcing per-pod traffic shaping for latency-sensitive workloads.
- **Topology awareness:** Combine `topologySpreadConstraints` with `podAffinity` to co-locate communicating pods within the same AZ, eliminating cross-AZ latency and cost; use `Service` `trafficDistribution: PreferClose` (Kubernetes 1.31+) or topology-aware routing.
- **Observability:** Deploy VPC Flow Logs with per-ENI granularity, instrument pods with eBPF-based tooling (e.g., Cilium Hubble or Pixie) for real-time pod-to-pod latency histograms, and alert on p99 RTT thresholds via CloudWatch or Prometheus.
- **Policy enforcement:** Use OPA/Gatekeeper or Kyverno to mandate bandwidth annotations on latency-sensitive namespaces and block scheduling on instance types below a minimum network baseline, enforced at admission time.

---

### Q: A production EKS cluster's AWS Secrets Manager and SSM Parameter Store integration via the Secrets Store CSI Driver is functioning correctly, but you observe that secret rotation events are not being reflected in running pods — secrets remain stale until pod restart. How do you diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **Root cause — rotation poll interval:** The Secrets Store CSI Driver's `--rotation-poll-interval` defaults to 2 minutes but can be misconfigured or disabled; verify the `secrets-store-csi-driver` DaemonSet args and confirm the value matches your rotation frequency requirement.
- **SecretProviderClass sync:** Confirm `syncSecret.enabled=true` in the Helm chart values; without this, Kubernetes `Secret` objects synced from the provider are not updated on rotation, so pods consuming the `Secret` via `envFrom` or `env.valueFrom` see the old value.
- **Environment variable limitation:** Pods consuming secrets as environment variables (`env:`) never see rotated values without a restart — this is a Kubernetes-level constraint. The fix is to mount secrets as files and implement application-side inotify/file-watch logic (e.g., using Viper, AWS SDK's auto-refresh, or a sidecar watcher) to reload on change.
- **Mounted volume refresh:** With file-based mounts, the CSI Driver does update the volume on each rotation poll cycle; verify by `exec`-ing into a pod and `cat`-ing the mounted file after a rotation event — if stale, check the DaemonSet logs for provider errors (e.g., IRSA permission denied on `GetSecretValue`).
- **Rollout strategy:** For secrets that cannot be reloaded in-process, deploy a controller such as Reloader (Stakater) that watches the synced Kubernetes `Secret` and triggers rolling restarts of affected `Deployment`/`StatefulSet` resources on change.
- **Alerting:** Create a CloudWatch alarm or Prometheus alert that fires when the age of the mounted secret value (tracked via a custom metric or log scrape) exceeds `rotation_period + 2 × poll_interval`, providing an SLO-aligned freshness guarantee.

---

### Q: Describe a situation where an EKS cluster's Kubernetes control plane began logging high rates of `watch chan buffer full` and `watch event chan is full` warnings, correlating with delayed reconciliation in controllers. Walk through your diagnosis and remediation.

**Key points an interviewer wants to hear:**

- **Symptom pattern:** Controllers (e.g., ArgoCD application-controller, Flux, custom operators) reported reconciliation loops taking 10–30× longer than baseline; `kubectl get events` showed stale state, and `kube-apiserver` logs contained `watch chan buffer full` for specific resource types.
- **Root cause — watch buffer overflow:** The API server's per-watcher channel buffer (default 100 events) was overflowing because a controller was processing watch events too slowly relative to the event production rate — typically caused by a CPU-starved controller pod or a burst of resource churn (e.g., mass Karpenter node churn or a GitOps sync storm).
- **Diagnosis steps:** Correlated `apiserver_watch_events_dropped_total` metric spikes with controller pod CPU throttling metrics (`container_cpu_throttled_seconds_total`); confirmed the specific resource type (e.g., `pods`, `nodes`) via the `resource` label on the dropped events metric.
- **Short-term remediation:** Increased controller pod CPU `requests`/`limits` to eliminate throttling; tuned ArgoCD `--status-processors` and `--operation-processors` to reduce per-event processing time; added `priorityClassName: system-cluster-critical` to critical controllers.
- **Structural fix:** Partitioned high-churn resource watches using `labelSelector`-scoped informers to reduce per-controller event volume; enabled `APIServerCaching` and ensured controllers used the informer cache (not direct API calls) for reads, reducing watch re-establishment load.
- **Prevention:** Added `apiserver_watch_events_dropped_total > 0` as a P2 alert; established controller pod resource budgets enforced via LimitRange and reviewed during capacity planning, with load testing of watch throughput before deploying new operators.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster upgrade safety — ensuring zero application downtime and zero SLO breaches across control plane and data plane upgrades for hundreds of services?

**Key points an interviewer wants to hear:**

- **Upgrade sequencing:** Always upgrade the EKS control plane first, then managed node groups or Karpenter node pools; enforce a maximum version skew of N-2 between the control plane and nodes per the Kubernetes support policy, tracked via a compliance check in CI.
- **Pre-upgrade validation gate:** Run `kube-no-trouble` (kubent), `pluto`, and AWS EKS upgrade insights API to enumerate deprecated/removed API usage across all deployed manifests, Helm charts, and CRDs; block the upgrade pipeline if any findings exist above a severity threshold.
- **PodDisruptionBudget enforcement:** Mandate PDBs for all Deployments and StatefulSets with `minAvailable ≥ 1` or `maxUnavailable: 0` via an OPA/Gatekeeper policy; validate PDB coverage in the pre-upgrade gate by diffing all workload resources against PDB selectors.
- **Data plane rolling strategy:** For managed node groups, use `updateConfig.maxUnavailable: 1` and validate readiness probes are correctly configured to prevent traffic routing to unready pods during node drain; for Karpenter, pin node pool AMI version using `amiSelectorTerms` with a tested AMI ID and roll forward by expiring existing nodes with `kubectl annotate node … karpenter.sh/do-not-disrupt=false`.
- **Canary upgrade pattern:** Upgrade a non-production cluster (staging) 48 hours ahead of production; run a full synthetic traffic suite and monitor SLI dashboards; require explicit sign-off from service owners via a change management gate before the production pipeline proceeds.
- **Rollback strategy:** EKS control plane downgrades are not supported; mitigate by maintaining a parallel "blue" node group on the previous version until the upgraded "green" group passes a 24-hour burn-in window; keep Velero backups of all C


---

## 🗓️ Added 2026-11-18 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-18 22:28 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes custom resource definition (CRD) lifecycle safety — ensuring CRD schema evolution, version migration, and removal do not break running operators or dependent workloads at scale?

**Key points an interviewer wants to hear:**

- **Structural schema versioning**: Always define CRDs with `spec.versions[]` supporting multiple served versions simultaneously; use `x-kubernetes-preserve-unknown-fields: false` with strict OpenAPI v3 validation per version to catch breaking schema changes at admission time, not at runtime.
- **Conversion webhooks for multi-version coexistence**: Deploy a conversion webhook (using controller-runtime's conversion scaffolding) whenever storage version changes, ensuring in-flight objects stored under the old version are transparently upgraded before the old version is removed from `served: true`.
- **Migration pipeline before deprecation**: Before marking a version `served: false`, run a storage migration job (`kubectl get <crd> --all-namespaces -o json | kubectl apply -f -`) to re-persist all objects under the new storage version; validate via `etcdctl` object count parity and operator controller reconcile-loop metrics.
- **CRD upgrade GitOps gating**: Treat CRD manifests as a separate, ordered GitOps layer (e.g., ArgoCD App-of-Apps with sync waves) deployed before operator Deployments; use `argocd.argoproj.io/sync-wave: "-10"` to guarantee CRDs are established before any dependent resource is applied.
- **Operator compatibility matrix enforcement**: Maintain a compatibility table (CRD version × operator version) in the platform wiki; enforce via OPA/Gatekeeper policies that reject operator image tags not certified against the current CRD storage version.
- **Removal safety gate**: Never remove a CRD until all `status.storedVersions` entries for the deprecated version are cleared, confirmed by a CI pipeline check against the EKS API server's CRD status endpoint, preventing orphaned etcd data.
- **Canary validation**: Promote CRD schema changes through dev → staging → prod clusters with a mandatory 24-hour soak period in staging, monitoring controller reconcile error rates and webhook rejection counts in CloudWatch before promoting.

---

### Q: A production EKS cluster's AWS Fargate-scheduled pods are intermittently failing to start with `Pending` status and the event message `no Fargate profile matched`, even though the pods appear to satisfy existing profile selectors. How do you diagnose and resolve this?

**Diagnosis steps:**

1. **Profile selector audit**: Retrieve all Fargate profiles via `aws eks list-fargate-profiles` and `describe-fargate-profile`; compare each profile's `selectors` (namespace + label map) against the pod's metadata exactly — Fargate matching is AND-logic on labels and exact namespace, with no wildcard support.
2. **Label mutation timing**: Check if a mutating admission webhook (e.g., Istio, OPA, or a custom injector) is adding or stripping labels *after* the Fargate scheduler evaluates the pod spec; Fargate profile matching occurs at pod creation on the kube-scheduler path, so post-creation mutations do not retroactively re-match.
3. **Profile quota and regional limits**: Verify the account has not hit the default limit of 10 Fargate profiles per cluster per region; `aws eks describe-fargate-profile` on recently created profiles may reveal `DEGRADED` status indicating a backend provisioning issue resolvable by deleting and recreating the profile.
4. **Namespace existence race**: Confirm the target namespace exists *before* pod creation — Fargate profiles reference namespaces by string, and pods created in a namespace that doesn't yet have a matching profile evaluated at scheduling time will permanently stay Pending without re-evaluation.

**Resolution:**

- Align pod labels and namespace precisely to a profile selector; add a dedicated profile if a new label set is needed.
- If a webhook is stripping labels, add the pod's namespace to the webhook's `namespaceSelector` exclusion list or reorder webhook invocation.
- For quota issues, consolidate profiles using broader label selectors or request a service quota increase via AWS Support.
- Add a CI validation step that dry-runs pod specs against profile selectors before deployment, using a custom script or OPA rego rule.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes observability pipeline resilience — ensuring metrics, logs, and traces remain available during node failures, control plane disruptions, and high-cardinality load spikes without data loss or alert blindness?

**Key points an interviewer wants to hear:**

- **Daemonset-based collection with local buffering**: Deploy log collectors (Fluent Bit) and metrics agents (CloudWatch Agent or ADOT Collector) as DaemonSets with host-path or emptyDir buffers and retry/backpressure configured; this decouples collection availability from control plane health and absorbs downstream sink unavailability.
- **ADOT Collector StatefulSet for traces/metrics aggregation**: Run the OpenTelemetry Collector in a StatefulSet with persistent storage for the file exporter as a crash buffer; use Kubernetes headless service for peer-to-peer load balancing between collector replicas to handle high-cardinality spikes without a single-node bottleneck.
- **PodDisruptionBudgets and topology spread for collectors**: Enforce `minAvailable: 1` PDBs on aggregator-tier collectors and topology spread constraints across AZs so node group rolling updates never simultaneously evict all aggregator pods.
- **High-cardinality protection at the pipeline**: Configure Prometheus recording rules and metric relabeling (`metric_relabel_configs`) to drop or aggregate high-cardinality labels (e.g., pod UID, request ID) before remote write; use Amazon Managed Prometheus (AMP) alerting rules for `prometheus_remote_storage_failed_samples_total` to detect pipeline backpressure early.
- **Control plane log decoupling**: EKS control plane logs (API server, scheduler, controller-manager) are shipped by AWS directly to CloudWatch Logs, independent of data-plane health; ensure CloudWatch Log metric filters and alarms are in place so control plane visibility survives all data-plane failures.
- **Alert-on-absence strategy**: Instrument a heartbeat metric (a constant-value metric emitted every 30s by each collector pod) and alert in AMP/CloudWatch when that metric is absent for >2 scrape intervals, providing meta-observability of the pipeline itself.
- **Multi-region sink failover**: Configure Fluent Bit's output with a primary CloudWatch/S3 destination and a secondary S3 cross-region bucket as a fallback, preventing log loss during a regional service disruption.

---

### Q: Describe a situation where an EKS cluster's AWS Load Balancer Controller–managed ALB began routing a disproportionate share of traffic to newly launched pods immediately after a deployment rollout, causing error spikes before those pods were fully warmed up. How did you diagnose and fix it?

**Situation:**
A Blue/Green deployment via Argo Rollouts on EKS replaced 100% of pods within 90 seconds. Within the first 2 minutes of cutover, ALB target group metrics showed new pod targets receiving full production traffic while `5xx` error rates spiked 15%, then self-resolved. CloudWatch Container Insights showed CPU and JVM heap spiking on new pods during that window.

**Diagnosis:**
- ALB target group deregistration delay was 300s, but *registration* had no corresponding warm-up delay; new pod IPs were marked `healthy` by the ALB health check (a shallow `/ping` returning 200 immediately) before the JVM application cache and connection pool were initialized.
- Argo Rollouts `analysis` step passed because it measured error rate over a 60s window that started *after* the spike subsided.
- `kubectl describe targetgroupbinding` confirmed the Load Balancer Controller registered new pod IPs the moment they passed `readinessProbe`, which was also a shallow HTTP check.

**Fix:**
1. **Deepened readiness probe**: Changed the readiness probe endpoint to `/readyz` which internally validates cache warm-up and DB connection pool availability, delaying pod readiness by ~45s until the application was genuinely ready.
2. **Slow-start duration on target group**: Added `alb.ingress.kubernetes.io/target-group-attributes: slow_start.duration_seconds=60`


---

## 🗓️ Added 2026-11-19 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-19 22:33 -->

### Q: A production EKS cluster's AWS EFS-backed PersistentVolumes are experiencing severe I/O latency spikes — read/write operations that normally complete in <5 ms are now taking 2–10 seconds — but the EFS filesystem appears healthy in the console. How do you diagnose and resolve this?

**Key diagnostic steps and resolution:**

- **EFS throughput mode mismatch:** The first suspect is Bursting Throughput mode exhaustion. EFS bursting uses a credit bucket; when credits are depleted, throughput drops to the baseline (100 KB/s per GB stored). Check the `BurstCreditBalance` CloudWatch metric — if it's near zero, migrate to Elastic or Provisioned Throughput mode.
- **NFS client mount options:** Inspect the mount options used by the EFS CSI Driver (typically `nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2`). Suboptimal `rsize`/`wsize` or `soft` mounts can cause latency and silent retries.
- **EFS CSI Driver and node-level NFS daemon:** Check CSI driver pod logs for mount errors; also inspect `dmesg` and `/proc/mounts` on affected nodes. Stale NFS mounts after node recycling (Karpenter or managed node group refresh) can hold open file handles causing locking delays.
- **Connection scaling:** EFS scales throughput based on the number of connected clients and mount targets per AZ. Ensure each AZ has its own mount target, and workloads mount via the AZ-local DNS endpoint (using `mountTargetDnsName` per zone) to avoid cross-AZ NFS traffic.
- **Access Point concurrency:** If multiple pods are sharing a single EFS Access Point writing to the same directory tree, inode-level locking contention can cause latency. Distribute workloads across separate Access Points or separate directory paths.
- **Resolution path:** Switch to Elastic Throughput, enforce AZ-local mount targets, validate CSI mount options, and add CloudWatch alarms on `PercentIOLimit` (>90% signals saturation). For write-heavy workloads, reconsider EFS vs. EBS or Amazon FSx for Lustre depending on the access pattern.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-tenancy isolation — ensuring strong boundaries between teams sharing a cluster without requiring separate clusters per tenant?

**Architecture and enforcement layers:**

- **Namespace-per-tenant as the baseline unit:** Assign each tenant a dedicated namespace with ResourceQuotas, LimitRanges, and NetworkPolicies (default-deny ingress/egress with explicit allow rules). Use namespace labels to drive policy selectors consistently.
- **RBAC scoped to namespace:** Create tenant-specific Roles and RoleBindings rather than ClusterRoles. Use IAM identity federation (SSO → IAM → `aws-auth` ConfigMap or EKS Access Entries) to map team identities to Kubernetes groups, preventing privilege escalation across namespaces.
- **Admission control enforcement:** Deploy OPA/Gatekeeper or Kyverno with policies that (a) prevent pods from running as root or disabling seccomp, (b) enforce image registry allowlists per namespace, and (c) block hostPath, hostNetwork, and hostPID usage.
- **Network isolation:** Combine Kubernetes NetworkPolicy (Calico or VPC CNI network policy) with Security Group per Pod (SGP) to enforce L3/L4 isolation. For strict tenants, SGP provides AWS-level firewall rules independent of CNI policy enforcement gaps.
- **Node isolation for noisy-neighbor sensitive tenants:** Use dedicated node groups or Karpenter NodePools with taints/tolerations to schedule sensitive tenants onto dedicated nodes, preventing CPU/memory noisy-neighbor issues without full cluster separation.
- **Cost and audit separation:** Apply consistent `team=<tenant>` labels; use Kubecost or AWS Cost Allocation Tags to generate per-tenant chargeback. Enable EKS control plane audit logs filtered by namespace for per-tenant compliance evidence.
- **Trade-off acknowledgment:** Single-cluster multi-tenancy reduces operational overhead and cost but increases blast radius risk. For tenants with strict regulatory separation (PCI vs. non-PCI), separate clusters remain appropriate even with this stack.

---

### Q: Describe a situation where an EKS cluster's Karpenter-managed nodes began accumulating a large number of "Not Ready" nodes that were neither terminated nor replaced, causing scheduling failures for new pods. How did you diagnose and remediate?

**Situation and diagnosis:**

- **Symptom pattern:** Nodes appeared in `kubectl get nodes` as `NotReady` but Karpenter's controller was not terminating them, and new pod scheduling was failing because the scheduler attempted to place pods on the `NotReady` nodes before timing out.
- **Root cause investigation:** Inspected Karpenter controller logs and found the nodes were in a `deprovisioning` state but blocked because the `node.kubernetes.io/not-ready:NoExecute` taint eviction was waiting on pods with no PodDisruptionBudget (PDB) but with `terminationGracePeriodSeconds: 3600` — an overly long grace period set by an earlier team to handle batch job draining.
- **Secondary contributor:** The Karpenter `terminationGracePeriod` on the NodePool was not configured, so Karpenter waited indefinitely for pods to drain before terminating the EC2 instance. Meanwhile the EC2 health check had already failed the instances, but Karpenter's reconcile loop held the node object.
- **Remediation steps:**
  - Set a `terminationGracePeriod` on the Karpenter NodePool resource (e.g., `10m`) to cap the maximum drain wait time.
  - Identified the batch pods with excessive grace periods and reduced them to 300s, coordinating with the batch team to verify job checkpointing handled the shorter window.
  - Added a `kubectl drain --force --ignore-daemonsets --delete-emptydir-data` safety runbook for manual recovery of stuck nodes.
  - Enabled CloudWatch alarms on Karpenter's `karpenter_nodes_not_ready` metric to alert within 5 minutes when stuck nodes accumulate.
- **Preventive design:** Enforce maximum `terminationGracePeriodSeconds` via a Kyverno policy (e.g., cap at 600s for non-batch namespaces), and require all long-running batch jobs to use a dedicated NodePool with explicit drain budgets.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes readiness and liveness probe correctness — ensuring probes are neither too aggressive (causing cascading restarts) nor too lenient (masking unhealthy pods)?

**Design principles and enforcement:**

- **Probe semantic separation:** Liveness probes should only detect deadlock or unrecoverable states — not transient load. Readiness probes control traffic inclusion and should reflect the pod's ability to serve requests. Startup probes should absorb slow initialization, removing the pressure to inflate `initialDelaySeconds` on liveness probes.
- **Conservative default thresholds:** Establish org-wide baseline defaults via a Kyverno or OPA mutating webhook: `initialDelaySeconds: 10`, `periodSeconds: 15`, `failureThreshold: 3`, `timeoutSeconds: 5`. Prevent `failureThreshold: 1` on liveness (triggers restart after a single slow response).
- **Admission policy enforcement:** Use a validating webhook to reject configurations where `liveness.failureThreshold * liveness.periodSeconds < 30s` (too aggressive), or where no readiness probe is defined for Services with an `Endpoints` selector (masking unhealthy pods silently).
- **Cascading restart prevention:** Track `kube_pod_container_status_restarts_total` via Prometheus/CloudWatch Container Insights. Alert when restart rate exceeds 2/hour per pod. Correlate restarts with probe type using audit logs and events (`kubectl describe pod`).
- **Probe endpoint design guidance:** Require application teams to implement a `/healthz` liveness endpoint that returns 200 only if the process is not deadlocked (no dependency checks), and a `/readyz` readiness endpoint that validates downstream dependency connectivity (DB, cache) before returning 200. Document this contract in


---

## 🗓️ Added 2026-11-20 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-20 22:06 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes admission control webhook (MutatingAdmissionWebhook / ValidatingAdmissionWebhook) reliability — ensuring webhooks never become a single point of failure for the control plane?

**Key points an interviewer wants to hear:**

- Deploy all admission webhooks with **`failurePolicy: Fail`** only for security-critical gates (e.g., image signing); use **`failurePolicy: Ignore`** for non-critical mutation webhooks, with compensating controls elsewhere.
- Run webhook pods with **PodDisruptionBudgets**, anti-affinity across AZs, and a minimum of 3 replicas; use Karpenter node pools with `topologySpreadConstraints` to prevent co-location.
- Set aggressive but realistic **`timeoutSeconds`** (≤5 s) on every webhook; slow webhooks that exceed the timeout can stall all API server requests in that resource scope.
- Scope `namespaceSelector` and `objectSelector` as tightly as possible — exclude `kube-system` and infrastructure namespaces from non-essential webhooks to protect bootstrapping paths during outages.
- Implement **canary webhook rollout**: deploy a new webhook version in shadow mode (log-only MutatingWebhook returning unmodified objects) alongside the existing one, validate behavior in staging before promoting.
- Alert on `apiserver_admission_webhook_rejection_count` and `apiserver_admission_step_admission_duration_seconds_bucket` histograms in CloudWatch/Prometheus; set SLO burn-rate alerts on webhook latency p99 > 2 s.
- Periodically inject synthetic API calls via a dedicated test namespace to smoke-test webhook availability as a black-box synthetic monitor.
- Document and rehearse the **emergency bypass runbook**: temporarily patching `webhookClientConfig` to point to a no-op stub endpoint in a production incident, with compensating audit-log review afterward.

---

### Q: A production EKS cluster's Kubernetes scheduler is reporting high `schedule_attempts_total{result="unschedulable"}` rates, yet `kubectl describe pod` shows only "0/N nodes are available" with no specific constraint details. Walk me through your full diagnosis and resolution process.

**Key points an interviewer wants to hear:**

- Increase scheduler verbosity temporarily (`--v=4`) via EKS managed add-on configuration override, or instrument the **Scheduler Extender / plugin framework logs** to surface per-node predicate failure reasons in structured form.
- Run `kubectl get events --field-selector reason=FailedScheduling -A` and correlate timestamps with HPA/Karpenter scale-out events to determine whether this is a **transient burst gap** or a structural deficit.
- Inspect `kubectl describe nodes` for resource pressure: check not just CPU/memory **allocatable vs. requested** but also **extended resources** (e.g., `nvidia.com/gpu`, `vpc.amazonaws.com/pod-eni`) and ephemeral storage limits.
- Cross-check **taints and tolerations** exhaustively — a recently applied node taint (e.g., during a node group AMI rollout) that lacks a corresponding workload toleration is a common silent culprit.
- Verify **PodTopologySpread and podAffinity constraints** are satisfiable given current node topology; constraints written assuming ≥3 AZs fail silently if a node group is zone-skewed.
- Use the **Kubernetes Scheduling Framework's `nominatedNodeName`** field and the preemption pipeline: confirm whether high-priority pods are preempting correctly or whether `PodDisruptionBudget` blocks are preventing preemption from completing.
- For Karpenter-managed clusters, check that the `NodePool` / `EC2NodeClass` combination can satisfy the pending pod's resource and scheduling constraints; mismatched `instanceCategory` or missing instance family in the allowlist is a frequent root cause.
- Resolution typically involves one or more of: relaxing topology spread `whenUnsatisfiable` to `ScheduleAnyway`, expanding Karpenter instance family allowlists, correcting taint/toleration mismatches, or adding capacity in the constrained AZ.

---

### Q: Describe a situation where an EKS cluster's service mesh (AWS App Mesh or Istio on EKS) sidecar injection began causing widespread pod scheduling failures and OOMKilled events cluster-wide during a high-traffic event. How did you identify and resolve it?

**Key points an interviewer wants to hear:**

- **Detection**: alerts fired on simultaneous OOMKilled restarts across dozens of unrelated services; `kubectl top pods` showed sidecar containers (`envoy` / `proxyv2`) consistently at memory limits while application containers were stable.
- **Root cause**: a mesh control plane upgrade had pushed a new sidecar image with higher base memory footprint; the `MutatingWebhook` injected the new proxy with **unchanged resource requests/limits** that were sized for the old image, leading to memory pressure and eventual OOM.
- During the traffic spike, Karpenter provisioned new nodes; every new pod received the heavier sidecar, pushing nodes past their allocatable memory ceiling and triggering a **cascading eviction wave**.
- **Immediate mitigation**: patched the injection webhook's `ConfigMap` / `MeshConfig` to increase sidecar memory limits to `256Mi` → `512Mi` and annotated critical namespaces with `sidecar.istio.io/proxyCPU` / `sidecar.istio.io/proxyMemory` overrides to unblock scheduling.
- **Rolling fix**: performed a rolling restart of affected deployments so pods picked up corrected sidecar resource specs; verified with `kubectl describe pod` that sidecar containers showed updated limits before decommissioning old pods.
- **Systemic remediation**: introduced a **VPA recommendation job** that runs on a canary namespace post-mesh-upgrade, requiring measured sidecar resource usage to be reflected in the injection webhook defaults before cluster-wide rollout.
- Added a **pre-upgrade integration test** in CI that deploys a sample pod into a staging cluster after mesh upgrades and asserts sidecar memory request/limit ratios are within defined bounds, blocking promotion if violated.
- Established separate **PriorityClasses** for sidecar containers vs. application containers so that in future memory pressure scenarios, proxies are evicted before business-critical application processes.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes control plane API server endpoint access security — ensuring private endpoint configurations, `aws-auth` / access entry hygiene, and blast-radius containment are production-grade?

**Key points an interviewer wants to hear:**

- **Endpoint mode**: enforce **private-only** API server endpoints for all production clusters; public endpoint access is permitted only in development clusters with an explicit IP allowlist (`publicAccessCidrs`) restricted to corporate egress IPs and bastion ranges, enforced via AWS Config rule `eks-endpoint-no-public-access`.
- Use **AWS EKS Access Entries** (the successor to `aws-auth` ConfigMap) managed via Terraform/CDK; treat `aws-auth` as legacy and migrate proactively — the ConfigMap's lack of audit trail and its single-writer model are operational risks at scale.
- Enforce **least-privilege RBAC bindings** per access entry: CI/CD service roles receive `edit` on specific namespaces, never `cluster-admin`; human break-glass roles are time-bound via IAM Identity Center permission sets with automatic expiry and CloudTrail alerting.
- Implement **SCPs at the AWS Organization level** preventing `eks:UpdateClusterConfig` from disabling private endpoint or re-enabling public access without MFA and an approved Change Management ticket; this acts as a hard guardrail independent of cluster-level controls.
- Route all in-cluster API server traffic through **VPC endpoints** (`com.amazonaws.<region>.eks`) to avoid traversal of the public internet even on private-endpoint clusters; validate with VPC Flow Logs that no API server traffic egresses the VPC.
- Audit `aws-auth` / access entries continuously with a **Kubernetes controller** (or OPA Gatekeeper policy) that alerts when new `cluster-admin` bindings or wildcard group mappings are added outside of the approved GitOps pipeline.
- Instrument CloudTrail for `eks:DescribeCluster`, `eks:AccessKubernetesApi`, and Kubernetes audit logs for `


---

## 🗓️ Added 2026-11-21 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-21 20:46 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes control plane request throttling and API priority-and-fairness (APF) configuration at scale?

**Key points an interviewer wants to hear:**

- **Understand APF mechanics**: Kubernetes API Priority and Fairness (enabled by default since 1.20) replaces the old `--max-requests-inflight` flags with `FlowSchema` and `PriorityLevelConfiguration` objects that classify and queue API requests into priority buckets.
- **Audit before tuning**: Start by analyzing `apiserver_flowcontrol_*` Prometheus metrics (seats occupied, queue depth, rejected requests, dispatch latency) per flow schema to identify which principals or request types are consuming disproportionate capacity.
- **Segment by workload class**: Define custom `FlowSchema` objects to route operator controllers, CI/CD agents (e.g., Flux, ArgoCD), monitoring scrapers, and user-facing automation into distinct `PriorityLevelConfiguration` tiers with appropriate concurrency shares and queue depths.
- **Protect the control plane from runaway automation**: Apply lower `NominalConcurrencyShares` and `LimitResponse: Reject` to batch or bulk-list workloads; protect critical system flows (node lifecycle, kubelet, kube-controller-manager) with elevated `Exempt` or high-priority levels.
- **GitOps-manage APF objects**: Store `FlowSchema` and `PriorityLevelConfiguration` manifests in Git; use OPA/Gatekeeper policies to prevent direct cluster edits and ensure defaults are never accidentally removed.
- **Throttle clients before the API server does**: Tune client-side QPS/burst limits in controllers and automation tooling (`--kube-api-qps`, `--kube-api-burst`) and enforce `resourcequota` on `requests.cpu` for controllers running as pods.
- **Alert on sustained starvation**: Set Alertmanager rules on `apiserver_flowcontrol_rejected_requests_total` and `apiserver_flowcontrol_request_wait_duration_seconds_bucket` p99 > threshold to catch priority inversions before they cause cascading failures.

---

### Q: A production EKS cluster's AWS VPC CNI is reporting intermittent `pod sandbox creation failed` errors specifically on nodes that were recently recycled by Karpenter. How do you systematically diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **Correlate timing**: Check whether errors occur exclusively in the first few minutes after node join, suggesting the VPC CNI `ipamd` daemon is still warming up its IP pool before the kubelet begins scheduling pods.
- **Inspect ipamd warm pool state**: SSH to the node (or use SSM Session Manager) and query `curl localhost:61679/v1/enis` and `/v1/addresses` to verify whether `ipamd` has successfully attached ENIs and pre-allocated secondary IPs before pods were placed.
- **Check CNI plugin race condition**: Review `aws-node` DaemonSet logs for `add cmd: failed to assign an IP address to container` — this often indicates Karpenter marked the node Ready before `ipamd` finished warming, allowing the scheduler to place pods prematurely.
- **Tune warm pool parameters**: Increase `WARM_IP_TARGET`, `MINIMUM_IP_TARGET`, and `WARM_ENI_TARGET` environment variables on the `aws-node` DaemonSet to ensure IPs are pre-allocated faster; consider enabling `ENABLE_PREFIX_DELEGATION` to speed up IP availability on larger instance types.
- **Add a node readiness gate**: Use Karpenter's `startupTaints` or a custom node readiness controller that removes a taint only after `ipamd` reports a healthy IP pool, preventing premature pod scheduling.
- **Validate instance type ENI limits**: Confirm the selected instance types (from Karpenter `NodePool`) have sufficient ENI and IP-per-ENI capacity for the expected pod density; `m5.large` supports far fewer IPs than `m5.4xlarge`.
- **Post-fix validation**: Deploy a PodDisruptionBudget-safe rolling replacement of the affected node group and confirm zero `sandbox creation failed` events using a synthetic canary that schedules pods immediately after node join.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes operator lifecycle — ensuring CRD-owning operators are upgraded safely without breaking existing custom resources?

**Key points an interviewer wants to hear:**

- **Version skew policy**: Establish a documented compatibility matrix for each operator (e.g., cert-manager, Strimzi, Prometheus Operator) mapping operator versions to supported CRD API versions and Kubernetes minor versions; treat operator upgrades with the same rigor as control plane upgrades.
- **CRD conversion webhooks for multi-version support**: For operators that evolve CRD schemas across API versions, implement conversion webhooks that translate stored objects between versions, allowing a gradual rollout without forced CR migrations.
- **Dry-run CR validation before upgrade**: Before upgrading an operator, run `kubectl apply --dry-run=server` against existing CRs using the new CRD schema to surface validation failures that would otherwise cause reconciliation loops post-upgrade.
- **Progressive delivery for operator rollout**: Deploy operator upgrades via a phased approach — upgrade in non-production clusters first, validate CR reconciliation health using Golden Signal dashboards, then proceed to production using a GitOps PR-gated pipeline.
- **Backup CRs before destructive schema changes**: Use Velero or a custom `kubectl get <crd> -A -o yaml` snapshot stored in S3 before any upgrade that modifies stored fields, enabling rollback by re-applying the previous CRD version and CR manifests.
- **Alert on reconciliation error rates**: Instrument `controller_runtime_reconcile_errors_total` per controller name in Prometheus; set alerts that fire if error rates spike within 5 minutes of an operator upgrade, triggering an automated rollback via Argo Rollouts or Flux's `suspend` mechanism.
- **Governance via OPA**: Enforce a policy that blocks operator Deployment upgrades in production unless a companion `OperatorUpgradeApproval` custom resource (or equivalent approval annotation) is present, creating a mandatory human-in-the-loop gate.

---

### Q: Describe a situation where an EKS cluster's Horizontal Pod Autoscaler began oscillating — rapidly scaling up and down repeatedly — causing instability for a latency-sensitive production service. How did you diagnose and stabilize it?

**Key points an interviewer wants to hear:**

- **Identified the oscillation pattern**: Observed in Datadog/CloudWatch that replica counts were cycling between min and max every 2–3 minutes; correlated with CPU metric spikes from the custom metrics adapter (KEDA or Prometheus Adapter) reporting stale or bursty metric windows.
- **Root cause — metric resolution mismatch**: The HPA evaluation period (15s default) was polling a Prometheus-backed custom metric (`requests_per_second`) scraped every 60s, causing the HPA to react to stale burst values and over-scale, then under-scale as the metric normalized.
- **Secondary cause — missing stabilization windows**: The HPA `scaleDown.stabilizationWindowSeconds` was left at the default 300s but `scaleUp.stabilizationWindowSeconds` was 0, meaning scale-up was near-instantaneous while scale-down was delayed, compounding the oscillation.
- **Immediate mitigation**: Patched the HPA with explicit stabilization windows (`scaleUp: 60s`, `scaleDown: 300s`) and `policies` with `periodSeconds` and `value` limits to cap the number of replicas changed per evaluation cycle, dampening the oscillation within minutes.
- **Metric pipeline fix**: Aligned the Prometheus scrape interval and Prometheus Adapter `resyncPeriod` to 15s to match HPA polling frequency; replaced the raw `rate()` metric with a 2-minute average (`avg_over_time`) to smooth burst noise.
- **Long-term architectural change**: Migrated latency-sensitive autoscaling to KEDA with a Prometheus scaler using a pre-smoothed metric query and introduced a `minReplicas` floor sized to handle p95 baseline load without autoscaling intervention, reducing HPA trigger frequency by 80%.
- **Behavioral lesson**: Presented a post-incident review establishing a policy


---

## 🗓️ Added 2026-11-22 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-22 20:55 -->

### Q: A production EKS cluster's CoreDNS pods are healthy, but workloads intermittently report DNS resolution failures under high request load. How do you diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **Symptom triage:** Distinguish between NXDOMAIN (name doesn't exist), SERVFAIL (resolver error), and timeout (capacity/network) by capturing `dnspython` or `dig` traces from within the failing pods and correlating with CoreDNS metrics (`coredns_dns_requests_total`, `coredns_dns_responses_total`, error rates).
- **Conntrack table exhaustion:** The most common EKS root cause is Linux conntrack table saturation on nodes due to UDP/5053 flows. Check `nf_conntrack_count` vs `nf_conntrack_max` on the node and cross-reference with VPC CNI's `ENABLE_PREFIX_DELEGATION` settings and node density.
- **CoreDNS scaling:** Under high QPS, default CoreDNS replica counts and resource limits are frequently undersized. Scale replicas, set appropriate `requests`/`limits`, and enable the `autopath` plugin to reduce upstream fan-out for search-domain queries (up to 6 DNS lookups per single unqualified name).
- **NodeLocal DNSCache:** Deploy NodeLocal DNSCache (a DaemonSet running a local DNS cache on each node) to cut CoreDNS load dramatically, reduce average latency, and bypass conntrack entirely for cache hits by using a link-local IP.
- **ndots tuning:** Set `ndots: 2` (or use FQDN with trailing dot in service names) in pod `dnsConfig` to minimize unnecessary search-domain expansions per lookup.
- **Topology-aware routing:** Use `topologySpreadConstraints` to distribute CoreDNS pods evenly across AZs and nodes, preventing a single node's failure from concentrating DNS traffic.
- **Alerting:** Instrument CoreDNS with Prometheus alerts on `coredns_dns_responses_total{rcode="SERVFAIL"}` rate and p99 latency so issues surface before users notice.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes RBAC hygiene at scale — ensuring least-privilege, detecting privilege escalation, and automating remediation across hundreds of namespaces?

**Key points an interviewer wants to hear:**

- **Policy-as-code baseline:** Codify all ClusterRoles, Roles, ClusterRoleBindings, and RoleBindings in Git (GitOps via Flux/ArgoCD). No manual `kubectl apply` to RBAC resources is permitted; PRs require approval and policy lint (e.g., `rbac-lookup`, `kubectl-who-can` in CI).
- **Least-privilege by default:** Provide teams with a curated library of pre-approved Role templates (read-only, deploy-only, debug-only). Block wildcard verbs (`*`) and wildcard resources (`*`) cluster-wide using an OPA Gatekeeper or Kyverno policy enforced at admission.
- **Privilege escalation detection:** Use AWS CloudTrail (EKS control-plane audit logs) forwarded to CloudWatch or S3/Athena. Write detection rules for high-risk API calls: `create`/`update` on `roles`, `clusterroles`, `rolebindings`, `clusterrolebindings`, `secrets`, and `serviceaccounts`. Alert via EventBridge → SNS → PagerDuty.
- **RBAC drift detection:** Run scheduled jobs (CronJob or CodePipeline) using `kubectl auth can-i --list` or `rbac-audit` tooling to compare live cluster state against GitOps source of truth; open automated PRs or trigger rollback on divergence.
- **Namespace isolation for multi-tenancy:** Assign each tenant a dedicated namespace with a RoleBinding scoped only to that namespace. Use Hierarchical Namespace Controller (HNC) to cascade read-only roles to child namespaces without requiring ClusterRole grants.
- **Periodic access reviews:** Integrate with AWS IAM Access Analyzer and internal identity governance tooling to quarterly review `aws-auth` ConfigMap (or EKS Access Entries) bindings, flagging stale users and cross-account principals.
- **Break-glass process:** Maintain a tightly audited emergency ClusterAdmin RoleBinding activated via a Secrets Manager–gated automation with mandatory CloudTrail alerting and auto-revocation after a TTL.

---

### Q: Describe a situation where an EKS cluster's AWS EBS CSI Driver–managed volumes began hitting the per-node volume attachment limit during a scale-out event, causing pods to remain Pending. How did you diagnose and resolve it?

**Key points an interviewer wants to hear:**

- **Root cause:** AWS EC2 instance types have hard per-instance EBS volume attachment limits (e.g., `m5.xlarge` supports up to 25 attachments, nitro instances up to 28, with NVMe namespace limits varying). During rapid Karpenter/CA scale-out, pods requiring PVCs were scheduled onto nodes that had already reached their attachment ceiling; new `VolumeAttachment` objects remained in `Attaching` state indefinitely.
- **Diagnosis signals:** Observed `FailedAttachVolume` events (`VolumeAttachmentStuck`), EBS CSI controller logs showing `AttachVolume.Attach failed`, and node-level `kubectl describe node` output showing attachment count near the limit. Cross-referenced EC2 `DescribeInstanceTypes` to confirm the per-instance maximum.
- **Immediate mitigation:** Cordoned saturated nodes and allowed the scheduler to place new pods on fresh nodes with available attachment headroom. Temporarily relaxed Karpenter `consolidation` to prevent saturated nodes from receiving additional pods.
- **Structural fix:** Switched high-volume-density workloads from one-PVC-per-pod patterns to shared EFS-backed volumes where access mode `ReadWriteMany` was acceptable. For EBS-dependent workloads, introduced `nodeAffinity` rules on PVCs (via StorageClass `volumeBindingMode: WaitForFirstConsumer`) to co-locate volumes with correct node types.
- **Karpenter node selection:** Added `karpenter.k8s.aws/instance-family` and minimum resource constraints to NodePool specs to prefer instance types with higher attachment limits (e.g., `m5.4xlarge` or `r6i` families) for stateful workloads.
- **Monitoring:** Deployed a CloudWatch metric alarm on `VolumeAttachmentCount` per instance (derived from EBS CSI metrics and EC2 describe calls) to alert before the ceiling is reached, giving headroom for proactive node provisioning.

---

### Q: Behavioral — You are asked to lead a migration of a large, monolithic EKS cluster shared by 20 teams into a fleet of smaller, team-owned EKS clusters. How do you approach the technical and organizational challenges?

**Key points an interviewer wants to hear:**

- **Discovery and dependency mapping first:** Before writing a single Terraform module, run a thorough audit: inter-namespace service calls, shared ingress controllers, shared RDS/ElastiCache endpoints, cross-team IAM roles, and shared monitoring infrastructure. Use network policy logs and service mesh telemetry to map actual traffic flows, not assumed ones.
- **Define the target operating model:** Decide between full autonomy (each team owns their cluster, its add-ons, and its upgrade cycle) versus a platform-team–managed fleet using a shared toolchain (Terraform modules, Helm chart library, ArgoCD App-of-Apps). Present trade-offs to leadership — autonomy reduces blast radius but increases operational overhead per team.
- **Migration sequencing by blast radius:** Migrate stateless, low-traffic workloads first to validate the new cluster bootstrap pipeline and GitOps patterns. Defer teams with complex stateful workloads, high QPS, or tight cross-team dependencies to later phases.
- **Shared services plane:** Establish a central "platform" cluster or shared AWS services (ALB, Route 53, ECR, ACM, Secrets Manager) that all team clusters consume via VPC peering or AWS PrivateLink, avoiding duplication of expensive shared infrastructure.
- **Cost governance from day one:** Instrument each new cluster with Kubecost or AWS Cost Explorer tags at cluster level so teams own their cloud spend immediately — a key cultural


---

## 🗓️ Added 2026-11-24 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-24 01:59 -->

### Q: A production EKS cluster's AWS VPC CNI is configured with `ENABLE_PREFIX_DELEGATION=true`, but after a recent node fleet expansion you observe that new pods are stuck in `ContainerCreating` with the error `failed to allocate IPv4 address: no available addresses`. Describe how you systematically diagnose and resolve this.

**Model Answer:**

**Immediate triage:**
- SSH/SSM into an affected node and inspect `ipamd` logs: `kubectl logs -n kube-system aws-node-<id> -c aws-node | grep -E "error|prefix|WARN"` — look for prefix allocation failures or EC2 API throttling errors.
- Check `aws ec2 describe-network-interfaces` for the node's ENIs to confirm whether `/28` prefixes were actually assigned or if the attachment limit was reached.

**Root causes to investigate:**
1. **Subnet exhaustion for prefix-sized blocks** — prefix delegation carves `/28` blocks (16 IPs each) from the subnet; a subnet with only scattered free IPs may lack enough contiguous space even if total free IPs appear sufficient. Use `aws ec2 get-subnet-cidr-reservations` and check subnet free-IP fragmentation.
2. **EC2 instance ENI/prefix limits** — each instance type has a maximum number of ENIs and a maximum number of prefixes per ENI. Validate the node's instance type limits against `WARM_PREFIX_TARGET`, `MINIMUM_IP_TARGET`, and `WARM_IP_TARGET` Helm values.
3. **IAM permissions** — the VPC CNI needs `ec2:AssignIpv6Addresses`, `ec2:AssignPrivateIpAddresses`, and `ec2:CreateNetworkInterface` on the node role; a recent SCPs tightening could block prefix delegation API calls.
4. **`ipamd` warm-pool not replenishing** — if the EC2 API is throttling `AssignPrivatePrefixes`, ipamd backs off silently; watch the `awscni_add_ip_req_count` and `awscni_assigned_ip_per_cidr` CloudWatch Container Insights metrics.

**Resolution steps:**
- Add new, larger subnets to the node groups and annotate them with `k8s.amazonaws.com/eniConfig` if using custom networking; this gives ipamd fresh address space for `/28` allocations.
- Tune `WARM_PREFIX_TARGET=1` and `MINIMUM_IP_TARGET` conservatively to reduce aggressive pre-allocation that exhausts subnets faster.
- If fragmentation is irreversible short-term, temporarily revert `ENABLE_PREFIX_DELEGATION=false` via a DaemonSet rolling update and migrate nodes to subnets with sufficient space before re-enabling.
- Long-term, enforce subnet sizing discipline (minimum `/23` per AZ per cluster) in your VPC module and add a CloudWatch alarm on `subnet_available_ip_count` with a threshold of 20% free capacity.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node affinity, taint, and toleration governance at scale — ensuring teams cannot accidentally or maliciously schedule sensitive or cost-optimized workloads onto wrong node classes?

**Model Answer:**

**Governance model:**
- Define a **node taxonomy** with well-known labels: `node.company.io/class=spot|on-demand|gpu|arm64|regulated` and `node.company.io/environment=prod|staging`. Apply these via Karpenter `NodePool` labels or managed node group launch templates so labels are injected at bootstrap and cannot be overridden by workloads.
- Taint dedicated node classes (e.g., GPU nodes, regulated/PCI nodes) with `NoSchedule` taints (`node.company.io/class=regulated:NoSchedule`) so only explicitly tolerated workloads land there.

**Admission enforcement:**
- Deploy a **Kyverno** (or OPA/Gatekeeper) policy that:
  - Prevents any pod from adding tolerations to regulated taints unless the pod's ServiceAccount is in an approved namespace allowlist stored in a ConfigMap updated via GitOps.
  - Requires `nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution` rules on pods targeting specific classes to prevent broad wildcard scheduling.
- Use a `ClusterPolicy` in `enforce` mode (not `audit`) for regulated taint tolerations; `audit` mode for cost-class constraints with weekly violation reports to team leads.

**Karpenter-side controls:**
- Each `NodePool` sets `spec.template.spec.taints` and scoped `nodeClassRef`, and uses `spec.limits` for resource caps per pool. Teams reference pools via `nodeSelector` only — direct NodePool manipulation is restricted to platform RBAC roles.
- Enable Karpenter's `weight`-based NodePool preference to bias spot-tolerating workloads toward spot pools without requiring teams to write complex affinity rules.

**Operational guardrails:**
- Publish a **self-service NodePool catalog** in an internal developer portal; teams request access to pools via a Backstage workflow that patches the Kyverno allowlist through a PR, enforcing audit trail.
- Run a weekly `kyverno generate` job to auto-report all pods violating the affinity/taint policy matrix and feed results into a Jira epic per team.
- Gate CI pipelines with `kyverno apply --policy` dry-run checks on Kubernetes manifests before merge.

---

### Q: Describe a situation where an EKS cluster running Istio as a service mesh began exhibiting a cascade of `upstream connect error or disconnect/reset before headers — reset reason: connection failure` errors after a routine Istio control-plane upgrade, even though data-plane proxies appeared healthy.

**Model Answer:**

**What happened:**
During an Istio upgrade from 1.17 to 1.18 on EKS, the Istiod control plane was upgraded first, but a large cohort of sidecar proxies was still running the older Envoy version. The mismatch triggered a breaking change in the `EnvoyFilter` API — specifically, the `HTTP_INSPECTOR` filter chain match semantics changed, causing proxies to misparse HTTP/2 upgrade headers for gRPC services, resulting in connection resets.

**Diagnosis steps:**
1. Cross-referenced `istioctl version` output for pilot vs. all proxies; found ~40% of pods still on 1.17.x proxy.
2. Enabled Envoy debug logging on affected pods (`kubectl exec -it <pod> -c istio-proxy -- curl -XPOST localhost:15000/logging?connection=debug`) — logs showed `invalid HTTP/1.1 request received on HTTP/2 connection` errors.
3. Checked `istio-proxy` container image tags in affected deployments — they had not been restarted post-upgrade, so no sidecar re-injection had occurred.
4. Reviewed the Istio upgrade notes and found the `EnvoyFilter` deprecation notice for `HTTP_INSPECTOR` match in 1.18 release.

**Resolution:**
- Triggered rolling restarts across all namespaces in dependency order: `kubectl rollout restart deployment -n <ns>` via a scripted topology-aware sequence (databases → stateful services → stateless services).
- Added a post-upgrade CI gate: `istioctl proxy-status | awk '{print $6}' | sort -u` — fail the pipeline if more than one unique version appears across the mesh.
- Adopted **Istio's canary upgrade pattern** (run two Istiod revisions simultaneously using `istio.io/rev` labels) for all future upgrades so proxy version drift is controlled, not accidental.
- Updated the platform runbook: data-plane rollout must complete within 30 minutes of control-plane upgrade, enforced by an alert on the `pilot_xds_push_time` histogram skew across proxy versions.

---

### Q: Behavioral — Your organization's security team mandates that all EKS workloads must pass a CIS Kubernetes Benchmark Level 2 audit within 90 days, but the platform team's capacity is limited and 15 development teams own their own namespaces. How do you structure and execute this program?

**Model Answer:**

**Framing and prioritization:**
- Run `kube-bench` against the EKS control plane (using the EKS-


---

## 🗓️ Added 2026-11-24 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-24 23:44 -->

### Q: A production EKS cluster's AWS CloudWatch Container Insights metrics show correct node-level CPU and memory, but workload-level (pod and container) metrics are completely missing. How do you systematically diagnose and resolve this?

**Key diagnostic and resolution steps:**

- **Verify the CloudWatch agent DaemonSet** (`amazon-cloudwatch-observability` or legacy `cloudwatch-agent`) is running on all nodes and not crash-looping — missing pod metrics often trace to a DaemonSet scheduling failure (taints without tolerations, insufficient resources, or node selector mismatch).
- **Check the agent ConfigMap** (`cwagentconfig`) to confirm `"metrics_collection_interval"` and the `"kubernetes"` stanza with `"enhanced_container_insights": true` are present and syntactically valid; a silent ConfigMap parse error causes the agent to fall back to node-only collection.
- **Inspect IRSA / node IAM permissions** — the agent needs `CloudWatchAgentServerPolicy` and, if using IRSA, the service account annotation and the OIDC trust relationship must be correct; a permissions gap causes metric PUT calls to fail silently.
- **Examine agent logs** (`kubectl logs -n amazon-cloudwatch`) for `"ErrorCode: AccessDeniedException"`, `"failed to list pods"`, or cgroup v2 incompatibility messages — EKS 1.29+ on AL2023 uses cgroup v2, and older agent versions cannot parse those paths, dropping pod-level metrics.
- **Validate Kubernetes RBAC** — the agent's ServiceAccount needs a ClusterRole with `get/list/watch` on `pods`, `nodes`, `namespaces`, and `resourcequotas`; a missing ClusterRoleBinding silently prevents pod discovery.
- **Resolution path:** upgrade to the latest `amazon-cloudwatch-observability` add-on, reconcile IRSA, patch the ConfigMap, and verify metrics flow in Container Insights within 2–3 minutes; add a Prometheus scrape path as a fallback SLO safety net.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes resource quota and LimitRange governance at scale — ensuring teams cannot starve shared infrastructure components, while preserving developer agility?

**Design pillars:**

- **Namespace-scoped ResourceQuotas per team tier** — define three quota tiers (small / medium / large) codified in Helm chart values or Crossplane compositions; Argo CD applies them at namespace creation so no namespace ever starts quota-free.
- **LimitRanges as the developer safety net** — set `default` and `defaultRequest` for CPU/memory so pods without explicit requests still get sensible values; set `max` to prevent runaway single-pod allocations without requiring every developer to be a resource expert.
- **Protect system namespaces explicitly** — `kube-system`, `karpenter`, `monitoring`, and CSI namespaces get a dedicated node group with dedicated taints; ResourceQuotas are not applied there, and PriorityClass `system-cluster-critical` ensures they win preemption contests.
- **Admission control enforcement** — a Kyverno `ClusterPolicy` enforces that every Deployment/StatefulSet declares non-zero `requests` and `limits`; violations fail open in audit mode for 30 days then flip to enforce, giving teams a migration window.
- **Quota utilization observability** — scrape `kube_resourcequota` metrics via kube-state-metrics, alert at 80% utilization, and publish a self-service Grafana dashboard per namespace so teams see their headroom without filing tickets.
- **Quota change workflow** — teams submit a PR to a central GitOps repo; a quota-request GitHub Actions workflow validates the ask against cluster capacity model (Karpenter simulated cost) and auto-approves within defined bands, escalating only outliers to the platform team.
- **Trade-off awareness:** overly tight quotas increase toil and cause surprise `Forbidden` errors during incidents; tune defaults quarterly using VPA recommendation data to stay accurate without manual overhead.

---

### Q: Describe a situation where an EKS cluster's Karpenter-managed spot fleet began consistently choosing instance types that caused GPU workload pod scheduling failures despite correct node selectors. Walk through your diagnosis and resolution.

**Situation:** A machine-learning team's GPU inference pods remained `Pending` for 20+ minutes despite Karpenter provisioning new nodes rapidly; `kubectl describe pod` showed `0/N nodes are available: N Insufficient nvidia.com/gpu`.

**Diagnosis steps:**
1. Examined Karpenter `NodePool` spec — `requirements` listed `instance-category: g` but omitted explicit `instance-generation` constraints; Karpenter was selecting `g3` (older NVIDIA M60) instances which the NVIDIA device plugin does not expose as `nvidia.com/gpu` without a custom driver AMI.
2. Checked `NodeClaim` events — nodes joined the cluster and passed `Ready`, but `kubectl describe node` showed no `nvidia.com/gpu` allocatable capacity, confirming the driver/plugin was not initializing correctly on those AMI + instance combinations.
3. Reviewed the NVIDIA device plugin DaemonSet tolerations — it tolerated `nvidia.com/gpu=present:NoSchedule`, but the taint was only applied by a node feature discovery (NFD) label webhook that itself had a bug where it was not labeling `g3` instances correctly.
4. Traced NFD logs — `nfd-worker` was filtering instance metadata incorrectly because a regex in the NFD config excluded "legacy" GPU SKUs.

**Resolution:**
- Added `instance-generation: ["4","5"]` requirement to the Karpenter `NodePool` to exclude `g3`; Karpenter deprioritizes spot families that cannot fulfill requirements.
- Fixed the NFD regex and re-labeled existing nodes; GPU capacity became visible within 60 seconds.
- Added a Kyverno policy that prevents GPU `NodePool` specs from omitting `instance-generation`, preventing recurrence.
- **Lesson:** Karpenter instance-type flexibility is a strength but requires explicit exclusion of legacy families when driver compatibility is a hard constraint.

---

### Q: Behavioral — Your organization's VP of Engineering asks you to reduce EKS infrastructure costs by 40% within one quarter without degrading availability SLOs. How do you approach this, and what trade-offs do you communicate upfront?

**Approach:**

- **Baseline first** — instrument Kubecost or AWS Cost and Usage Reports with EKS split-cost allocation enabled; within week one, produce a namespace/team/workload cost breakdown to identify the top 10 cost drivers (typically oversized nodes, right-sizing gaps, cross-AZ traffic, idle dev clusters).
- **Quick wins (weeks 1–4):** convert stateless workloads to Spot via Karpenter weighted node pools (typically 60–70% compute savings on eligible workloads); enable Karpenter consolidation with `consolidationPolicy: WhenUnderutilized`; right-size obvious outliers identified from VPA recommendations.
- **Medium-term (weeks 5–10):** migrate batch and non-latency-sensitive jobs to Fargate Spot; enforce `requests`/`limits` parity policies to stop bin-packing failures that waste node capacity; topology-aware routing to cut cross-AZ data transfer (often 15–20% of total EKS bills in large clusters).
- **Dev/staging savings:** implement automated cluster scale-to-zero schedules outside business hours using KEDA or a cron-based Cluster Autoscaler override; this alone can recover 30–40% of non-prod spend.
- **Trade-offs communicated upfront:**
  - Spot interruptions increase p99 latency events; workloads need graceful shutdown and must be stateless or use NTH — not all teams are ready.
  - Consolidation increases scheduling sensitivity; a poorly-set `PodDisruptionBudget` can cause availability incidents during node consolidation cycles.
  - 40% in one quarter is aggressive; a realistic phased target is 25% in Q1, 40% by end of Q2, with availability SLOs contractually unchanged.
- **Governance:** publish a weekly cost scorecard per team; make savings visible and gamified rather than top-down mandated to sustain behavioral change.


---

## 🗓️ Added 2026-11-25 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-25 23:28 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes VerticalPodAutoscaler (VPA) adoption at scale — ensuring right-sizing without causing availability disruptions across hundreds of deployments?

**Key points an interviewer wants to hear:**

- Deploy VPA in **Recommendation-only mode** (`updateMode: Off`) initially across all namespaces; harvest recommendations via a custom exporter (e.g., scrape `kubectl get vpa -o json`) into Grafana/Prometheus dashboards so teams can act without automated restarts.
- Gate promotion to `updateMode: Auto` or `Initial` only for workloads that have passed a readiness review: they must have `minReplicas ≥ 2`, a valid PodDisruptionBudget, and liveness/readiness probes — enforced via OPA/Kyverno policy.
- Configure `resourcePolicy.containerPolicies` with sane `minAllowed`/`maxAllowed` bounds per container to prevent VPA from recommending absurdly large or near-zero values that destabilize scheduling.
- **Never run VPA + HPA on the same CPU/memory metric simultaneously**; use HPA on custom or external metrics (RPS, queue depth) while VPA handles resource right-sizing to avoid control-loop conflicts.
- Integrate VPA recommendations into the GitOps pipeline: a weekly automation PR updates `requests`/`limits` in Helm values files with the VPA p50/p90 recommendation, requiring team approval before merge — giving teams ownership without manual toil.
- Track `LimitRange` and `ResourceQuota` interactions: VPA-updated pods must still fit within namespace quotas; alert when VPA recommendations would exceed quota headroom.
- Measure success via `requests-to-actual-usage ratio` per namespace monthly; set an org-wide target (e.g., CPU ratio < 2×) and report against it in engineering all-hands.

---

### Q: A production EKS cluster's AWS CloudWatch Container Insights is showing healthy node metrics, but Karpenter is not consolidating or terminating nodes it previously provisioned — nodes remain "Ready" and underutilized for hours. How do you diagnose and resolve this?

**Diagnosis steps:**

1. **Check Karpenter controller logs** (`kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter`) for `consolidation is disabled`, `cannot disrupt`, or `pod has do-not-disrupt annotation` messages — the most common root cause.
2. **Inspect `NodePool` spec**: verify `disruption.consolidationPolicy` is set to `WhenUnderutilized` (not `WhenEmpty`) and `disruption.consolidateAfter` is not set to `Never` or an excessively long duration.
3. **Enumerate blocking pods**: Karpenter skips nodes with pods that have `karpenter.sh/do-not-disrupt: "true"` annotations, pods without owning controllers (naked pods), pods with `emptyDir` volumes, or pods blocked by a `PodDisruptionBudget` at `maxUnavailable: 0`.
4. **Check PDB health**: a misconfigured PDB where `minAvailable` equals the current replica count blocks all evictions — `kubectl get pdb -A` and cross-reference with pod counts.
5. **Verify RBAC and SQS permissions**: Karpenter requires SQS queue access for interruption handling and EC2 permissions (`ec2:TerminateInstances`) — missing permissions silently prevent termination.
6. **NodePool `weight` and limits**: if the `NodePool` has a `limits.cpu` or `limits.memory` cap already breached, Karpenter may refuse to re-provision replacement nodes and therefore won't initiate consolidation that requires a replacement.

**Resolution:**
- Remove or scope `do-not-disrupt` annotations to only genuinely stateful workloads.
- Fix PDBs to allow at least one pod unavailable (`maxUnavailable: 1` or `minAvailable` < replica count).
- Attach the correct IAM policy (e.g., `karpenter-controller` policy with `ec2:TerminateInstances`, `sqs:*` on the interruption queue) to the Karpenter IRSA role.
- Set a reasonable `consolidateAfter` (e.g., `30s` to `5m`) in the `NodePool` disruption block.

---

### Q: Behavioral — Your team has just completed a major EKS platform upgrade and a business-critical service owned by another team is now experiencing elevated error rates. The other team's lead publicly blames the platform team. How do you handle it?

**What interviewers want to hear:**

- **Immediate ownership of the incident response**: regardless of blame, join the incident call, provide all recent change logs (upgrade changesets, component version deltas), and offer platform team resources to help diagnose — de-escalate by acting, not defending.
- **Separate the incident from the retrospective**: during the outage, focus 100% on restoring service; explicitly say "let's establish root cause after we're stable" to prevent the blame dynamic from slowing remediation.
- **Transparent communication up the chain**: proactively brief your own manager and the other team's manager with factual status updates — prevents the conflict from escalating politically while you're heads-down.
- **Post-incident blameless retrospective**: facilitate a joint RCA using a structured format (timeline, contributing factors, contributing system behaviors) — if the upgrade did cause the regression, own it clearly and document what pre-upgrade compatibility testing or canary validation was missed.
- **Systemic fixes**: propose a cross-team upgrade validation protocol — e.g., a mandatory "platform consumer validation window" where application teams run smoke tests in staging before production cutover, with explicit sign-off.
- **Relationship repair**: follow up 1:1 with the other team lead after the dust settles; acknowledge the impact on their team and discuss how to build shared confidence in future platform changes — platform credibility is built over time through reliability and collaboration.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes external traffic ingress security — ensuring WAF integration, TLS termination policy, and ingress controller blast-radius containization across hundreds of services?

**Key design decisions:**

- **Dedicated ingress controller tiers by blast radius**: run separate AWS Load Balancer Controller–managed ALBs (or ingress-nginx instances) per security classification — one for public-internet traffic, one for internal/B2B, one for admin — each in its own namespace with its own IRSA role and IAM scope, so a misconfiguration in one tier cannot affect others.
- **WAF integration**: annotate public ALB Ingresses with `alb.ingress.kubernetes.io/wafv2-acl-arn` pointing to an AWS WAFv2 WebACL with managed rule groups (AWS Core, Known Bad Inputs, SQL injection) plus custom rate-based rules; enforce this annotation via Kyverno policy — any public Ingress without a valid WAF ARN is rejected at admission.
- **TLS termination policy**: enforce TLS 1.2+ minimum via `alb.ingress.kubernetes.io/ssl-policy: ELBSecurityPolicy-TLS13-1-2-2021-06`; use ACM certificates with auto-rotation; Kyverno `ClusterPolicy` rejects any Ingress with `http` listeners unless explicitly annotated for redirect-only (`alb.ingress.kubernetes.io/actions.redirect`).
- **Certificate management at scale**: deploy cert-manager with IRSA-backed Route 53 DNS-01 solver for wildcard and SAN certificates; use `Certificate` CRDs in a dedicated `cert-system` namespace and cross-namespace secret sharing via `ClusterSecretStore` (External Secrets Operator) so application namespaces consume certs without needing cert-manager RBAC.
- **IngressClass isolation**: define separate `IngressClass` resources (`public`, `internal`, `admin`) with `spec.controller` pointing to controller-tier–specific deployments; Kyverno prevents application teams from using `IngressClass: public` unless their namespace carries a label `traffic-tier: public` approved by the security team.
- **Observability**: enable ALB access logging to S3 with Athena queries for top offenders; pipe WAF sampled requests to CloudWatch Logs Insights; set alarms on `4xxCount


---

## 🗓️ Added 2026-11-26 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-26 23:29 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes PodDisruptionBudget (PDB) correctness at scale — ensuring PDBs are neither too restrictive to block cluster operations nor too permissive to allow availability loss?

**Key design pillars:**

- **Policy-as-code enforcement:** Deploy an OPA/Gatekeeper or Kyverno policy that requires every Deployment/StatefulSet with `replicas > 1` to have an associated PDB; reject workloads without one at admission time, and generate PDBs automatically for lower-priority workloads via a mutating webhook.
- **Correctness guardrails:** Enforce that `maxUnavailable` is never `0` and `minAvailable` is never equal to the replica count simultaneously — both conditions make the workload eviction-proof and block node drains and Karpenter consolidation indefinitely.
- **Automated audit loop:** Run a nightly CronJob (or Flux reconciler) that cross-references all PDBs against current replica counts, flagging any where `minAvailable >= currentReplicas`; pipe results to a PagerDuty alert or GitHub issue for the owning team.
- **Karpenter / cluster-autoscaler alignment:** Configure Karpenter's `expireAfter` and disruption budgets at the `NodePool` level as a second layer; treat cluster-level disruption budgets as coarse guardrails, workload PDBs as fine-grained ones.
- **Upgrade safety gate:** In the CI/CD pipeline's pre-upgrade stage, run `kubectl drain --dry-run` against a representative node and fail the pipeline if any PDB blocks eviction, forcing teams to fix it before the cluster upgrade proceeds.
- **Documentation contract:** Publish a golden-path PDB template per workload tier (critical, standard, batch) in the internal developer portal so teams can self-serve without under- or over-specifying budgets.

---

### Q: A production EKS cluster's AWS Network Load Balancer (NLB) managed by the AWS Load Balancer Controller is intermittently dropping connections for a gRPC streaming service during Karpenter-triggered node replacements. How do you diagnose and resolve this?

**Likely root causes and diagnostic steps:**

1. **Target deregistration lag:** NLB keeps targets registered for the full `deregistrationDelay` (default 300 s) but may still route new connections to a draining target; for gRPC streaming, long-lived connections are abruptly reset when the pod is killed before the stream completes.
2. **Confirm via metrics:** Check `TargetResponseTime`, `UnHealthyHostCount`, and `ActiveFlowCount` in CloudWatch for the NLB target group during node replacement windows; correlate timestamps with Karpenter `NodeClaim` deletion events in CloudTrail.
3. **Missing preStop hook:** Verify pods have a `preStop` hook that sends a gRPC `GOAWAY` frame (or sleeps long enough for clients to reconnect) before the container receives `SIGTERM`; without it, the server terminates before clients can migrate.
4. **Fix deregistration timing:** Set `service.beta.kubernetes.io/aws-load-balancer-target-group-attributes: deregistration_delay.timeout_seconds=30` and ensure the pod's `terminationGracePeriodSeconds` is at least equal to that value plus the gRPC drain time.
5. **Enable connection draining awareness:** Use the annotation `service.beta.kubernetes.io/aws-load-balancer-target-group-attributes: stickiness.enabled=false` and confirm client-side retry/reconnect logic in the gRPC library handles `GOAWAY` gracefully.
6. **Karpenter disruption budget:** Set a `NodePool` disruption budget limiting concurrent replacements to 1 node at a time for the node group serving this workload, reducing the blast radius per replacement event.
7. **Validation:** Replay load with `ghz` or a gRPC load generator while triggering a manual node drain in staging; verify zero stream resets after all mitigations are applied.

---

### Q: Behavioral — Your organization has decided to consolidate three independently managed EKS clusters (owned by three separate product teams) into a single shared platform cluster. Each team has different security requirements, release cadences, and SLAs. How do you lead this initiative?

**Approach:**

- **Discovery and stakeholder alignment first:** Run a structured interview with each team's tech lead to capture their blast-radius tolerance, compliance requirements (PCI, SOC 2, etc.), release frequency, and hard dependencies; document these as non-negotiables before proposing any architecture.
- **Multi-tenancy model selection:** Based on requirements, propose a namespace-per-team model with Hierarchical Namespace Controller (HNC) for teams with similar security posture, and dedicated node pools (via Karpenter `NodePool` label selectors + taints) for the team with stricter isolation needs — avoiding the cost of full cluster separation while preserving runtime isolation.
- **Governance before migration:** Establish a platform team charter, SLA tiers, and an RFC process for breaking changes; each product team nominates a platform liaison who reviews change proposals before rollout.
- **Phased migration with escape hatch:** Migrate the lowest-risk team first, run both clusters in parallel for 30 days with traffic mirroring, and define explicit rollback criteria (error rate threshold, latency SLO breach) that automatically trigger reversion.
- **Shared services design:** Deploy shared ingress (AWS LBC + ALB), observability (ADOT + AMP + Grafana), and secrets management as platform-owned addons; product teams consume them via CRDs and annotations, never modifying platform components directly.
- **Success metrics:** Track mean-time-to-provision a new namespace, per-team cost visibility via Kubecost labels, and incident rate pre/post consolidation; present a 90-day post-migration report to VP Engineering with concrete cost and operational wins.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes init container and sidecar container security — ensuring they do not introduce privilege escalation, secret leakage, or unexpected network paths?

**Key design pillars:**

- **Admission-time enforcement:** Extend OPA/Gatekeeper or Kyverno policies to cover init containers and (Kubernetes 1.29+) native sidecar containers explicitly — many policy frameworks historically only evaluated `containers[]`, leaving `initContainers[]` as a blind spot for `privileged: true` or `hostPath` mounts.
- **Image provenance:** Enforce that init container images are pulled from the same approved ECR registry and pass the same Cosign signature and Trivy scan gates as primary containers; block `initContainers` referencing public Docker Hub images via admission policy.
- **Least-privilege security context:** Require `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, and a non-root `runAsUser` for every init container; init containers that perform bootstrapping (e.g., copying configs) must mount only the specific Secret or ConfigMap volume they need, not the entire `/etc` or service account token path.
- **Secret leakage prevention:** Audit init containers that consume Secrets and ensure those Secrets are not also mounted into the primary container unless explicitly required; use scoped Kubernetes RBAC so the pod's service account cannot read Secrets beyond its declared needs.
- **Network path auditing:** For Istio/App Mesh deployments, confirm the `istio-proxy` or `aws-appmesh-envoy` sidecar is injected after init containers complete and that init containers do not bypass mTLS by making external calls before the proxy is running — use `holdApplicationUntilProxyStarts: true` in Istio mesh config to close this window.
- **Runtime detection:** Configure Falco rules to alert on `execve` syscalls inside init containers post-startup (indicating a container that did not terminate as expected) and on any init container spawning a shell, which signals a compromised bootstrapping image.
- **Periodic drift detection:** Run `kube-score` or `polaris` in the CI pipeline and as a scheduled cluster audit, explicitly scoring init container security contexts alongside primary containers, with score regressions blocking merges.


---

## 🗓️ Added 2026-11-27 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-27 23:12 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes graceful shutdown and SIGTERM handling to ensure zero-downtime rolling deployments at scale?

**Model Answer:**

Graceful shutdown failures are a leading cause of dropped connections during rolling deployments. The strategy covers four layers:

- **Application layer:** Enforce that all containers handle SIGTERM by completing in-flight requests before exiting. Use `preStop` lifecycle hooks (typically a `sleep 5–15s`) to delay SIGTERM delivery until the endpoint is removed from kube-proxy and load balancer target groups, closing the race between pod deletion and traffic draining.
- **Deployment spec:** Set `terminationGracePeriodSeconds` to a value larger than the longest expected request duration plus the `preStop` sleep. Use `minReadySeconds` and `maxUnavailable: 0` / `maxSurge: 1` to ensure new pods are healthy before old ones terminate.
- **ALB/NLB integration:** Configure `deregistrationDelay` on target groups (via AWS Load Balancer Controller annotations) to match or exceed the pod's grace period, preventing the load balancer from sending traffic to terminating pods.
- **Policy enforcement:** Use OPA/Gatekeeper or Kyverno policies to reject Deployments missing `preStop` hooks or with `terminationGracePeriodSeconds` below a minimum threshold. Validate in CI pipelines before admission.
- **Observability:** Track `container_last_termination_reason` in Container Insights; alert on `OOMKilled` and `Error` reasons, which indicate the grace period was insufficient or the app ignored SIGTERM.

---

### Q: A production EKS cluster running Istio as a service mesh begins experiencing a sudden surge in `upstream connect error or disconnect/reset before headers` 503 responses between specific services, but pod health checks and node metrics appear normal. How do you systematically diagnose and resolve this?

**Model Answer:**

This error pattern typically indicates Envoy sidecar–level connection failures rather than application failures. Systematic diagnosis:

1. **Isolate the direction:** Identify whether the 503s originate on the client-side Envoy (outbound cluster) or server-side Envoy (inbound listener) using `kubectl exec` into the affected pod and running `curl -s localhost:15000/stats | grep upstream_cx_destroy_remote_with_active_rq` — a rising counter confirms the server is resetting connections.
2. **Check Envoy cluster health:** Query `localhost:15000/clusters` on the client pod to verify the upstream endpoints are marked healthy; unhealthy endpoints indicate a failed health check that doesn't match Kubernetes readiness.
3. **Inspect connection pool exhaustion:** 503s with `overflow` in Envoy stats (`upstream_rq_pending_overflow`) point to Istio `DestinationRule` connection pool limits (e.g., `http1MaxPendingRequests`, `maxRequestsPerConnection`) being too aggressive for the traffic surge — raise limits or add circuit-breaker tuning.
4. **Check mTLS policy mismatches:** A `PeerAuthentication` set to `STRICT` on the server namespace while the client namespace has no `DestinationRule` forcing TLS causes reset-before-headers; validate with `istioctl authn tls-check`.
5. **Control plane lag:** If `istiod` is under CPU pressure, Envoy xDS updates lag, leaving stale endpoints; check `istiod` HPA metrics and `pilot_xds_push_time` histogram.
6. **Resolution path:** Tune DestinationRule connection pools, fix mTLS policy alignment, scale `istiod`, and add `EnvoyFilter` retry policies for idempotent routes as a short-term mitigation.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes Jobs and CronJobs at scale — ensuring reliability, idempotency, resource governance, and preventing cluster destabilization from job storms?

**Model Answer:**

At scale, unmanaged Jobs and CronJobs are a significant source of cluster instability. The strategy:

- **Resource governance:** Enforce via Kyverno/Gatekeeper that all Jobs set `activeDeadlineSeconds`, `backoffLimit`, and explicit `resources.requests/limits`; reject submissions missing these fields in admission. Apply namespace-level `ResourceQuota` with `count/jobs.batch` to cap total jobs per tenant.
- **Concurrency and idempotency:** Set `concurrencyPolicy: Forbid` or `Replace` on CronJobs where overlapping runs would cause data corruption. Require application-level idempotency keys and enforce `completions`/`parallelism` ratios via policy to prevent runaway parallel job scaling.
- **Job storms:** Use `startingDeadlineSeconds` to discard missed CronJob runs rather than allowing backfill storms on cluster restart. Implement a `JobSet` controller (Kubernetes SIG-Apps) or custom operator for large fan-out workloads to throttle pod creation rate.
- **Cleanup hygiene:** Set `ttlSecondsAfterFinished` on all Jobs (enforced via Mutating Webhook default injection) to prevent accumulation of completed Job objects, which bloat etcd and slow list operations.
- **Node isolation:** Use dedicated Karpenter `NodePool`s with taints for batch workloads so job storms don't evict latency-sensitive services; set lower PriorityClass for batch jobs (`batch-priority`) below `system-cluster-critical`.
- **Observability:** Export `kube_job_failed` and `kube_cronjob_next_schedule_deviation` metrics to Prometheus; alert on consecutive failures and missed schedules; use Argo Workflows or AWS Step Functions for complex DAG jobs requiring auditability.

---

### Q: Behavioral — Your organization's platform team owns a shared EKS cluster used by 15 product teams. A major incident occurs because a single team's misconfigured CronJob consumed all available IP addresses in the VPC subnet, causing new pods across all teams to fail scheduling. How do you lead the post-incident response and design systemic safeguards to prevent recurrence?

**Model Answer:**

**Incident response leadership:**
- Immediately cordon the offending namespace by applying a `ResourceQuota` with `pods: 0` to halt further pod creation from that team while restoring scheduling capacity for others.
- Coordinate with the VPC/networking team to evaluate subnet expansion (adding a secondary CIDR via VPC CNI custom networking) or reclaiming IP addresses from terminated pods stuck in `Terminating`.
- Communicate blast-radius impact to all 15 teams within 30 minutes via established incident channel with ETA for resolution.

**Post-incident blameless review:**
- Conduct a blameless post-mortem within 48 hours; document the contributing factors: absent pod count quotas, no subnet IP utilization alerting, and no peer review gate on CronJob `parallelism` changes.

**Systemic safeguards:**
- **Quota enforcement:** Retroactively apply `ResourceQuota` with `pods`, `count/jobs.batch`, and `requests.cpu/memory` to all existing namespaces; block namespace creation without quotas via admission policy.
- **Subnet monitoring:** Create CloudWatch alarms on `aws_vpc_subnet_available_ip_count` falling below a threshold (e.g., 20% free); page the platform team before exhaustion.
- **Network isolation:** Migrate high-parallelism batch workloads to dedicated node groups in separate subnets so a job storm cannot exhaust shared pod networking capacity.
- **Change governance:** Require PR review and platform team approval for any `parallelism > 10` or `completions > 100` CronJob/Job changes via a GitOps pipeline policy gate.
- **Broader lesson:** Treat IP address space as a finite cluster resource with the same governance rigor as CPU and memory; include subnet capacity in quarterly platform capacity reviews.


---

## 🗓️ Added 2026-11-28 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-28 22:01 -->

### Q: A production EKS cluster running Karpenter suddenly begins provisioning nodes that are significantly over-provisioned — single small pods are landing on large, expensive instance types — causing AWS costs to spike. How do you diagnose and resolve this?

**Key diagnostic steps:**

- Inspect Karpenter `NodePool` (or v1alpha5 `Provisioner`) `spec.requirements` — overly broad `instance-category`, `instance-size`, or missing `karpenter.k8s.aws/instance-cpu` / `instance-memory` constraints allow the scheduler to pick arbitrarily large instances.
- Check whether `consolidationPolicy` and `consolidateAfter` are set; if consolidation is disabled or has a very long TTL, bloated nodes persist indefinitely.
- Review pod `requests` accuracy — if pods have inflated CPU/memory requests (e.g., requests >> actual usage), Karpenter's bin-packing logic will legitimately select large nodes because it schedules against requests, not actual usage.
- Examine `topologySpreadConstraints` or `podAntiAffinity` rules; overly strict spread rules can force Karpenter to open one node per pod, each sized to the pod's requests.

**Resolution:**

- Tighten `NodePool` requirements with explicit `instance-size` allow-lists (e.g., `[small, medium, large]`) matched to your workload profiles, and use multiple NodePools for different workload tiers.
- Enable `consolidation: { enabled: true }` with a short `consolidateAfter` window (e.g., 30s) so Karpenter actively right-sizes the fleet.
- Use VPA in recommendation mode to right-size pod requests, eliminating the root cause of over-provisioned node selection.
- Add `karpenter.sh/do-not-disrupt` selectively only where truly needed to avoid blocking consolidation across the cluster.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes image supply chain security — ensuring only trusted, scanned, and signed container images are admitted into production clusters at scale?

**Core pillars of an image supply chain security strategy:**

- **Image signing and verification** — Adopt Sigstore/Cosign to sign images at CI pipeline completion. Deploy a policy engine (OPA Gatekeeper with a custom `ConstraintTemplate` or Kyverno `VerifyImages` policy) on every EKS cluster as an admission webhook that rejects pods referencing unsigned or unverified images.
- **Vulnerability scanning gates** — Integrate Amazon ECR's native image scanning (enhanced scanning via Amazon Inspector) or Trivy into the CI/CD pipeline; block image promotion to the production ECR repository if critical/high CVEs exceed a defined threshold. Use ECR repository policies to prevent direct pushes that bypass CI.
- **Immutable image references** — Enforce digest-pinned image references (`image: repo@sha256:…`) via admission policy, prohibiting mutable tags like `latest` or branch names in production namespaces.
- **Registry allow-listing** — Kyverno or Gatekeeper policies restrict pod specs to approved registries (your private ECR, approved mirrors), blocking Docker Hub or arbitrary public registries.
- **SBOM generation and storage** — Generate a Software Bill of Materials (Syft/Trivy) at build time, attach it to the image in ECR, and periodically re-scan stored SBOMs with Amazon Inspector for newly disclosed CVEs affecting already-deployed images.
- **Runtime enforcement** — Complement admission-time controls with Falco or Amazon GuardDuty EKS Runtime Monitoring to detect execution of unexpected binaries inside containers, catching threats that pre-admission scanning misses.
- **GitOps promotion gates** — In ArgoCD or Flux, enforce that only images present in a signed, audited image policy manifest can be synced to production; image update automation writes digest-pinned references and raises a PR, maintaining a full audit trail.

---

### Q: Behavioral — You are a senior EKS architect at a company where three separate business units each insist on owning their own AWS accounts and EKS clusters, but the CISO has mandated centralized visibility into Kubernetes control plane audit logs, runtime security events, and network flows across all clusters. How do you satisfy both organizational autonomy and centralized security observability?

**Situation framing:** This is a classic federated ownership vs. centralized governance tension. The solution must not require BUs to cede cluster ownership while still giving the security team a single pane of glass.

**Architectural approach:**

- Deploy a **hub-and-spoke log aggregation model**: each BU account ships EKS control plane audit logs (enabled via EKS logging to CloudWatch Logs) to a centralized Security account using CloudWatch cross-account log subscriptions or Kinesis Data Firehose delivery to a central S3 security lake (governed by AWS Lake Formation).
- Enable **Amazon GuardDuty EKS Protection** in every account via AWS Organizations delegated administrator, centralizing findings into the security account's GuardDuty master without requiring BU teams to change cluster configs.
- For VPC Flow Logs covering pod-level traffic, enable flow logs on each VPC and stream to the central S3 lake; use Amazon Athena or a SIEM (Splunk, Datadog) for cross-account querying.
- For runtime security (syscall-level), deploy Falco as a DaemonSet in each cluster (managed via a shared Helm chart in a central GitOps repo BUs pull from), with Falco alerts routed to Amazon EventBridge, which forwards to the central security account via cross-account event bus rules.
- Establish **AWS Organizations SCPs** to prevent BU accounts from disabling CloudTrail, GuardDuty, or EKS control plane logging — enforcing the baseline without requiring BUs to actively maintain it.
- Publish a "security add-on" Terraform module that BUs consume as part of their cluster bootstrap; this creates a consistent, auditable configuration, and the security team owns the module versioning.

**Outcome:** BUs retain full cluster ownership and operational autonomy; the CISO gets centralized, tamper-resistant visibility — the two goals are complementary, not conflicting, once the data plane is federated but the observability plane is centralized.

---

### Q: A production EKS cluster's AWS VPC CNI is operating in prefix delegation mode, but pods on recently launched nodes intermittently fail with `failed to assign an IP address to container` errors within seconds of node join, before the node has accepted significant pod load. How do you diagnose and resolve this?

**Understanding the failure mode:** In prefix delegation mode, the VPC CNI (`ipamd`) pre-warms `/28` IPv4 prefixes on ENIs at node startup. The error appearing immediately suggests the warm-pool is not ready by the time the scheduler places pods.

**Diagnostic steps:**

- SSH to or exec into the `aws-node` DaemonSet pod on the affected node; run `aws-cni-support.sh` and inspect `ipamd` logs for `InsufficientCidrBlocks`, prefix attachment failures, or EC2 API throttling errors during node bootstrap.
- Check whether the VPC subnets have available `/28`-aligned CIDR space — prefix delegation requires the subnet to have contiguous free `/28` blocks; fragmented subnets with many small allocations may have no available prefixes even if individual IPs appear free.
- Inspect VPC CNI environment variables: `WARM_PREFIX_TARGET`, `MINIMUM_IP_TARGET`, and `WARM_IP_TARGET` — misconfigured low values cause `ipamd` to request prefixes lazily rather than pre-warming enough capacity before pods are scheduled.
- Verify that the node's IAM role has `ec2:AssignIpv6Addresses`, `ec2:AssignPrivateIpAddresses`, and `ec2:CreateNetworkInterfacePermission` — missing permissions silently block prefix attachment.
- Check EC2 `AssignPrivateIpAddresses` API CloudTrail events for `RequestLimitExceeded` throttling during cluster scale-out bursts.

**Resolution:**

- Set `WARM_PREFIX_TARGET=1` and `MINIMUM_IP_TARGET` to a value covering expected burst pod density per node, so `ipamd` pre-allocates prefixes before pods arrive.
- If subnets are fragmented, create new dedicated subnets sized at `/24` or larger with no existing allocations, and update the Karpenter NodePool or


---

## 🗓️ Added 2026-11-29 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-29 22:01 -->

### Q: A production EKS cluster's etcd is showing high latency alerts via the control plane metrics exposed through CloudWatch, and API server requests are beginning to queue — how do you diagnose and remediate this?

**Model Answer:**

EKS manages etcd as a fully managed component, so direct etcd access is unavailable, but the control plane metrics endpoint (enabled via CloudWatch) exposes `etcd_request_duration_seconds`, `etcd_db_total_size_in_bytes`, and `apiserver_request_duration_seconds` which are your first diagnostic signals. High etcd latency almost always traces to one of three root causes: excessive object churn (too many Events, too many short-lived objects), database size bloat, or API server request storms amplifying write contention.

**Diagnosis steps:**
- Query `kubectl get --raw /metrics | grep etcd_object_counts` or use CloudWatch Metrics Insights to identify which resource types dominate object count — Events are frequently the culprit
- Inspect API server audit logs in CloudWatch Logs for high-frequency LIST/WATCH calls against large resources; a misbehaving controller or kubectl debug loop is a common cause
- Check `etcd_db_total_size_in_bytes` trend — sustained growth without compaction relief signals object accumulation
- Use `kubectl get events --all-namespaces --sort-by='.lastTimestamp'` to identify runaway event producers

**Remediation:**
- Deploy a TTL controller or configure `--event-ttl` equivalents via admission; for EKS, install `kube-event-ttl` or use a `CronJob` to prune old events
- Tune controllers producing excessive object churn — reduce reconcile frequency, add predicate filters to watch only relevant resources
- Implement API Priority and Fairness (APF) `FlowSchema` and `PriorityLevelConfiguration` objects to throttle low-priority LIST storms before they saturate etcd write paths
- For persistent bloat, engage AWS Support to request a manual compaction/defrag cycle; proactively keep object counts well below the ~8 GB recommended etcd DB ceiling by enforcing namespace-level resource quotas

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes StatefulSet operational safety — ensuring storage continuity, ordered scaling, and zero data-loss upgrades at scale?

**Model Answer:**

StatefulSets introduce operational complexity that Deployments do not: PVC lifecycle is decoupled from pod lifecycle, ordered rollout semantics can stall upgrades, and storage class misconfiguration can cause silent data loss. A mature strategy addresses each layer:

**Storage continuity:**
- Use `volumeClaimTemplates` with a `StorageClass` that sets `reclaimPolicy: Retain`; never use `Delete` for stateful production workloads
- Enforce this via OPA Gatekeeper or Kyverno policy that rejects StatefulSets referencing StorageClasses with `reclaimPolicy: Delete` unless explicitly annotated as ephemeral
- For EBS-backed StatefulSets, enforce `volumeBindingMode: WaitForFirstConsumer` to ensure volumes are provisioned in the same AZ as the scheduled pod, preventing cross-AZ mount failures with Karpenter's multi-AZ node provisioning

**Ordered scaling safety:**
- Use `podManagementPolicy: OrderedReady` (default) for databases and coordination-sensitive workloads; `Parallel` only for stateless-like StatefulSets where ordering is irrelevant
- Set `maxUnavailable: 1` in `updateStrategy.rollingUpdate` and validate that readiness probes reflect actual application readiness (not just process start), so the rollout controller waits for true quorum before proceeding

**Zero data-loss upgrades:**
- Implement pre-upgrade hooks (Helm `pre-upgrade` hooks or Argo Rollouts analysis steps) that run consistency checks — e.g., verify Kafka ISR count or Cassandra nodetool status — before allowing the rollout to proceed
- Configure PodDisruptionBudgets with `maxUnavailable: 0` for single-replica StatefulSets and `maxUnavailable: 1` for ≥3 replica quorum systems; pair with `minAvailable` calculated from quorum requirements
- Backup PVCs via Velero with Restic or AWS Backup for EBS snapshots before any StatefulSet version upgrade in production

**Governance at scale:**
- Tag all StatefulSet-associated PVCs with cost/team labels enforced by admission webhooks; alert on orphaned PVCs (PVCs with no bound pod for >24h) using a Prometheus query on `kube_persistentvolumeclaim_status_phase`

---

### Q: Behavioral — Your organization is adopting EKS at scale and a VP asks you to establish an internal "EKS platform maturity model" that engineering teams can self-assess against and use as a roadmap. How do you approach designing and driving adoption of this model?

**Model Answer:**

I would structure the maturity model around five domains — Security, Reliability, Cost, Operational Excellence, and Developer Experience — mirroring the AWS Well-Architected Framework but grounded in EKS-specific controls. Each domain gets four maturity levels (Initial, Defined, Managed, Optimized) with concrete, binary checkpoints rather than subjective scoring, so teams can self-assess honestly.

**Design approach:**
- Convene a working group with representatives from platform engineering, security, finance, and two or three application teams at different maturity stages; their input ensures the model reflects real-world pain rather than theoretical ideals
- Anchor each checkpoint to an observable artifact: a Gatekeeper policy file, a Karpenter NodePool YAML, a Grafana dashboard URL, a runbook link — not "we have monitoring" but "this dashboard ID exists and is reviewed weekly"
- Publish the model as a versioned internal doc (Confluence or a Git repo) so teams can track progress over releases

**Driving adoption:**
- Make Level 1 (Initial→Defined) a prerequisite for production launch sign-off, enforced via the platform team's cluster onboarding checklist
- Create a quarterly "EKS Maturity Review" where teams self-assess, platform engineers spot-check, and results are shared (anonymized if needed) with engineering leadership to create positive peer pressure without blame
- Tie Level 3+ (Managed) achievement to concrete incentives: priority access to new platform features, reduced platform team on-call burden for that cluster, or public recognition in engineering all-hands

**Lessons from experience:**
- Avoid making the model too granular at launch — 10 clear checkpoints per domain beats 50 ambiguous ones; teams disengage from complexity
- Revisit and version the model every 6 months as EKS capabilities evolve (e.g., Pod Identity replacing IRSA changes the security domain checkpoints)

---

### Q: A production EKS cluster running the AWS Load Balancer Controller suddenly shows that newly created Ingress resources are not provisioning ALBs — existing ALBs continue to function, but no new ones are created. How do you systematically diagnose and resolve this?

**Model Answer:**

The fact that existing ALBs are healthy but new provisioning is broken immediately narrows the fault domain to the controller's reconciliation loop, IAM permissions, or AWS service limits — not the data plane.

**Immediate triage:**
- Check AWS Load Balancer Controller pod logs: `kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller --tail=200`; look for `Reconciler error`, `AccessDenied`, `ValidationError`, or `LimitExceeded` messages
- Verify controller pod is running and not in a crashloop — a recent Helm upgrade or ConfigMap change may have introduced a bad flag
- Confirm the Ingress class annotation (`kubernetes.io/ingress.class: alb` or `spec.ingressClassName: alb`) is correct on the new resources; a class mismatch means the controller silently ignores the Ingress

**IAM and permissions:**
- The controller uses IRSA; run `aws sts get-caller-identity` from within the controller pod or check the IRSA role's trust policy hasn't drifted — a re-creation of the service account breaks the OIDC annotation
- Validate the IAM policy attached to the IRSA role still contains all required actions (e.g., `elasticloadbalancing:CreateLoadBalancer`, `ec2:


---

## 🗓️ Added 2026-12-01 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-01 05:29 -->

### Q: A production EKS cluster's Kubernetes scheduler is leaving pods in `Pending` state for several minutes even though `kubectl get nodes` shows ample allocatable CPU and memory. How do you systematically diagnose and resolve this?

**Key diagnostic steps and resolution:**

- **Start with `kubectl describe pod <pending-pod>`** — the Events section will surface the exact scheduler rejection reason: unmet node affinity/taints, insufficient resource fragments, PVC binding failures, or topology spread constraint violations.
- **Check for resource fragmentation**: nodes may show aggregate free capacity but no single node has enough contiguous allocatable resources for the pod's request; solution is to right-size requests or allow Karpenter/CA to provision a node with the right shape.
- **Verify PVC/StorageClass binding**: if the pod mounts an EBS-backed PVC, the PVC must be in the same AZ as the scheduled node; a `WaitForFirstConsumer` volume binding mode is required, and a missing or mis-labeled StorageClass can stall binding indefinitely.
- **Inspect topology spread constraints and PDB interactions**: overly strict `maxSkew` values combined with uneven node distribution across AZs can make all nodes ineligible; relax constraints or add nodes in under-represented zones.
- **Check scheduler throughput**: under very high pod creation rates, the kube-scheduler queue can back up; review `scheduler_pending_pods` and `scheduling_attempt_duration_seconds` metrics in CloudWatch or Prometheus; EKS's managed control plane auto-scales schedulers, but API server throttling can indirectly slow scheduling.
- **Examine IRSA / admission webhook latency**: a slow MutatingWebhook (e.g., Secrets Store CSI, service mesh injector) blocks the pod from being admitted before scheduling even begins; check webhook timeout settings and add `failurePolicy: Ignore` for non-critical webhooks.
- **Resolution pattern**: fix the root constraint (node shape, AZ spread, PVC AZ, taint), and add a Karpenter `NodePool` or Cluster Autoscaler node group that explicitly covers the missing capacity shape to prevent recurrence.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes NetworkPolicy at the egress layer — ensuring pods cannot exfiltrate data to unexpected external endpoints — while maintaining developer velocity?

**Design pillars:**

- **Choose a CNI that enforces egress NetworkPolicy**: AWS VPC CNI alone does not enforce NetworkPolicy; pair it with a policy enforcement engine — Calico (eBPF or iptables), Cilium, or AWS's own Network Policy Controller (GA in EKS 1.29+) which enforces v1 NetworkPolicy natively using eBPF.
- **Default-deny egress at the namespace level**: deploy a baseline `NetworkPolicy` in every namespace that denies all egress, then layer explicit allow policies for DNS (UDP/TCP 53 to CoreDNS), required internal services, and approved external CIDRs/ports via GitOps.
- **Use FQDN-based egress policies for external endpoints** (Cilium `CiliumNetworkPolicy` with `toFQDNs`, or Calico's DNS policy): this avoids maintaining brittle IP CIDR lists as AWS service endpoints rotate.
- **Integrate with AWS Network Firewall or a transparent HTTP proxy (e.g., Squid behind a VPC endpoint)** for Layer-7 egress inspection; NetworkPolicy operates at L3/L4 only — TLS SNI or FQDN filtering at L7 requires a dedicated egress gateway.
- **Enforce policy correctness via admission**: use OPA/Gatekeeper or Kyverno to require that every new Deployment's namespace already has an egress NetworkPolicy; block namespaces with `allow-all-egress` policies in production via policy-as-code in CI.
- **Maintain developer velocity** by providing a self-service Backstage/Internal Developer Portal workflow where teams request egress allow-list additions via PR, which are reviewed and merged by the platform team, triggering ArgoCD to apply updated NetworkPolicies — avoiding manual ticket queues.
- **Observe before enforcing**: use Cilium's `hubble observe` or the AWS Network Policy Controller's flow logs to generate a baseline of actual egress flows in a new namespace before switching from `Audit` to `Enforce` mode, preventing unexpected breakage.

---

### Q: Behavioral — Your organization is running a large EKS fleet and a post-incident review reveals that three separate major outages in the past six months were all caused by misconfigured Kubernetes resource requests and limits. How do you lead the initiative to permanently eliminate this class of failure?

**Strong answer structure (situation → insight → action → outcome):**

- **Acknowledge systemic root cause**: individual misconfiguration is a process and tooling failure, not a people failure; the goal is to make correct configuration the path of least resistance.
- **Instrument the current state first**: deploy Goldilocks (VPA in recommendation mode) across all namespaces to generate data-driven request/limit recommendations per workload; publish a dashboard so teams can self-identify misconfigurations before they cause incidents.
- **Enforce guardrails via admission control**: implement Kyverno or OPA/Gatekeeper policies that (a) require all containers to have CPU and memory requests set, (b) enforce a maximum limit:request ratio (e.g., memory limit ≤ 2× request) to prevent noisy-neighbor OOM evictions, and (c) block `cpu limit: 0` (unlimited CPU) in production namespaces.
- **Apply LimitRange defaults as a safety net**: configure namespace-level LimitRanges with sane defaults so that pods without explicit requests still get reasonable values, preventing unbounded resource consumption.
- **Integrate into the developer workflow**: add a `helm lint` + Datree/Conftest policy check to every CI pipeline that fails the build if resource fields are absent or violate policy; this catches misconfigs at PR time, not at deploy time.
- **Run quarterly "resource hygiene" reviews**: use the Goldilocks dashboard and `kubectl-resource-capacity` to identify chronically over- or under-provisioned workloads; track the fleet-wide ratio of requested vs. actual utilization as a KPI reported to engineering leadership.
- **Outcome framing**: the combination of enforce-at-admission + recommend-via-VPA + measure-continuously creates a closed-loop system; the goal is zero recurrence of this outage class within two quarters, validated by the incident retrospective cadence.

---

### Q: How do you design an EKS strategy for managing and enforcing cluster-level and workload-level Kubernetes secret hygiene — ensuring Kubernetes Secrets are never stored in plaintext in etcd, never committed to Git, and are rotated automatically — across a fleet of clusters?

**Design pillars:**

- **Encrypt Secrets at rest in etcd with a KMS envelope key**: enable EKS envelope encryption using a customer-managed AWS KMS key at cluster creation (or enable it post-creation via `aws eks associate-encryption-config`); this ensures that even raw etcd backups are useless without KMS access, and KMS key policies provide an additional IAM-level access boundary.
- **Eliminate Kubernetes Secrets for sensitive data where possible**: prefer AWS Secrets Manager or SSM Parameter Store as the authoritative secret store; mount secrets into pods via the Secrets Store CSI Driver with IRSA-scoped permissions, so the secret value never persists as a Kubernetes Secret object unless explicitly synced (disable sync to Kubernetes Secret when not needed by downstream consumers).
- **Prevent Secrets from reaching Git with pre-commit hooks and CI scanning**: enforce `detect-secrets` or `truffleHog` as a pre-commit hook and a CI pipeline step; additionally, use OPA/Gatekeeper to reject any ConfigMap or Secret manifest submitted via kubectl that contains high-entropy string patterns.
- **Enforce RBAC least privilege on `secrets` resources**: audit and restrict `get`/`list`/`watch` on `secrets` via Kyverno ClusterPolicy; `list` on secrets in a namespace is as dangerous as `get` because it returns all secret values; prefer projected ServiceAccount tokens over long-lived secret-based tokens.
- **Automate rotation end-to-end**: configure AWS Secrets Manager rotation Lambdas for database credentials and API keys; the Secrets Store CSI Driver polls for updated secret values on a configurable interval (`rotationPollInterval`) and updates the in-pod volume mount without pod restart; for cases requiring


---

## 🗓️ Added 2026-12-02 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-02 12:51 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes HorizontalPodAutoscaler (HPA) correctness at scale — ensuring scaling decisions are based on meaningful, application-aware metrics rather than raw CPU/memory alone?

**Key points an interviewer wants to hear:**

- **Custom and external metrics pipelines:** Deploy KEDA (Kubernetes Event-Driven Autoscaling) alongside or instead of vanilla HPA to drive scaling from business-meaningful signals — SQS queue depth, Kafka consumer lag, RPS from Prometheus, or DynamoDB throttle counts — using KEDA ScaledObjects with appropriate `pollingInterval` and `cooldownPeriod`.
- **Metrics Adapter layer:** For native HPA v2, deploy the Prometheus Adapter or the AWS CloudWatch Metrics Adapter so `HorizontalPodAutoscaler` resources can reference `custom.metrics.k8s.io` or `external.metrics.k8s.io` endpoints; validate adapter scrape targets in CI.
- **Stabilization windows and behavior tuning:** Explicitly configure `spec.behavior.scaleDown.stabilizationWindowSeconds` (e.g., 300 s) and `scaleUp` policies to prevent thrashing; treat these as required fields enforced by an OPA/Gatekeeper policy on HPA objects.
- **Minimum replica floor tied to PDB:** Enforce via policy that every HPA-managed Deployment has a matching PodDisruptionBudget with `minAvailable ≥ 1`, preventing scale-down from violating availability guarantees.
- **Load-testing gate in CI/CD:** Run k6 or Locust synthetic load tests in a staging EKS cluster and assert that HPA reaches the expected replica count within a defined time window before promoting to production.
- **Observability:** Export `kube_horizontalpodautoscaler_status_*` metrics (desired, current, min, max replicas, `ScalingLimited` condition) to Grafana dashboards; alert on prolonged `ScalingLimited=true` which signals the HPA ceiling is artificially capping needed capacity.
- **Right-sizing HPA targets relative to VPA:** Run VPA in recommendation-only mode in parallel to keep `targetAverageUtilization` thresholds calibrated to actual container sizing, avoiding a situation where over-requested pods trigger HPA too late.

---

### Q: A production EKS cluster's IAM Roles for Service Accounts (IRSA) token mounts are suddenly causing pods to fail AWS API calls with `ExpiredTokenException` — the pods are long-running and the token TTL has elapsed. How do you diagnose and resolve this?

**Diagnosis steps:**

1. Inspect the projected `serviceAccountToken` volume in the pod spec; note the `expirationSeconds` value — EKS defaults to 86 400 s (24 h) but the kubelet refreshes it at 80% of TTL, so tokens should auto-rotate.
2. Check whether the application is **caching the token at startup** (reading `/var/run/secrets/eks.amazonaws.com/serviceaccount/token` once and storing it in memory) rather than re-reading it on each AWS SDK call — this is the most common root cause.
3. Confirm the AWS SDK version: SDKs earlier than AWS SDK for Go v2 / Python boto3 1.9+ / Java SDK 2.x do not natively re-read the token file; they require `WebIdentityTokenFileCredentialsProvider` with file re-read on each credential refresh.
4. Verify kubelet is healthy on the node and that the token refresh controller is not backlogged (check `kubelet` logs for `serviceaccount_token` controller errors).

**Resolution:**

- **Short-term:** Roll the affected pods to force new token projection; set `expirationSeconds` to a shorter window (e.g., 3 600 s) to surface the issue faster in staging.
- **Long-term:** Mandate via admission webhook or Helm chart standards that all applications use a supported AWS SDK version with `WebIdentityTokenFileCredentialsProvider` configured to re-read the token file. Add a CI lint rule checking `aws-sdk` dependency versions.
- **Migration path:** Evaluate EKS Pod Identity (the newer IMDS-based model) which eliminates the token file entirely and removes this class of expiry bug; plan IRSA → Pod Identity migration for affected workloads.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes topology spread constraints — ensuring pods are distributed correctly across Availability Zones and nodes to meet both availability and cost objectives?

**Key points an interviewer wants to hear:**

- **Mandatory baseline constraints via Mutating Webhook:** Inject a default `topologySpreadConstraint` targeting `topology.kubernetes.io/zone` with `maxSkew: 1` and `whenUnsatisfiable: ScheduleAnyway` for all Deployments that do not explicitly define one; use `DoNotSchedule` only for stateless, latency-insensitive tiers where strict spread is worth the scheduling failure risk.
- **Node-level spread for large Deployments:** Add a second constraint targeting `kubernetes.io/hostname` with a higher `maxSkew` (e.g., 2) to prevent all replicas from landing on the same node even within an AZ, complementing rather than replacing PodAntiAffinity.
- **Karpenter AZ-aware provisioning:** Configure Karpenter `NodePool` with `topology.kubernetes.io/zone` balanced across all AZs in the region; align EBS volume AZ provisioning with the zone selected by the scheduler using `volumeBindingMode: WaitForFirstConsumer` on StorageClasses.
- **Cost objective balance:** Use `ScheduleAnyway` for non-critical workloads so the scheduler does not block pod placement when one AZ has transiently fewer nodes, allowing Karpenter to provision into cheaper Spot capacity rather than forcing On-Demand in a constrained AZ.
- **Policy enforcement:** OPA/Gatekeeper `ConstraintTemplate` validates that production-tier Deployments (labeled `tier=production`) define at least one zone-level spread constraint; CI runs `kube-score` or `polaris` to catch violations before merge.
- **Observability:** Track `scheduler_pending_pods` and `kube_pod_info` by node/zone in Grafana; alert when zone imbalance ratio exceeds 2× across the fleet, indicating drift from expected topology.
- **Stateful workload nuance:** For StatefulSets backed by zonal EBS volumes, spread constraints must be scoped carefully — per-AZ replica sets with zone-locked PVCs are preferable over cross-AZ spread to avoid unschedulable pods when a PVC exists in a zone with no capacity.

---

### Q: Behavioral — Your organization's platform team is asked to onboard a new business-critical team onto a shared EKS cluster, but that team's security review mandates complete cryptographic isolation of their Kubernetes Secrets from all other tenants, including platform administrators. How do you approach this?

**What a strong answer covers:**

- **Acknowledge the genuine tension:** A shared cluster's etcd stores all Secrets encrypted under a single KMS key by default (via EKS envelope encryption), meaning anyone with etcd or KMS access — including platform admins — can theoretically decrypt any Secret. This is a legitimate concern for high-compliance tenants.
- **Present the architectural options honestly:** True cryptographic isolation at the Secret level within a single cluster is not achievable with standard Kubernetes; the realistic options are (a) a dedicated cluster for the tenant, (b) externalizing secrets entirely to AWS Secrets Manager with per-tenant KMS CMKs and IRSA-scoped IAM policies, or (c) using a Vault Enterprise namespace with a tenant-specific seal.
- **Recommended path — External Secrets Operator + per-tenant CMK:** The team's workloads reference `ExternalSecret` CRDs that pull from AWS Secrets Manager paths namespaced to their team, encrypted under a CMK whose key policy explicitly denies all IAM principals outside the tenant's AWS account and the ESO service role. Kubernetes Secrets are ephemeral and short-lived in-cluster, reducing the etcd exposure window.
- **RBAC and audit controls:** Even with external secrets, enforce namespace-scoped RBAC so platform admins cannot `get`/`list` Secrets in the tenant namespace; demonstrate this boundary via


---

## 🗓️ Added 2026-12-03 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-03 17:00 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod security standards (PSS) at scale — ensuring all workloads meet required security profiles without breaking existing deployments during enforcement rollout?

**Key points an interviewer wants to hear:**

- **Graduated rollout via PSS modes**: Kubernetes PSS (enforced via the built-in `PodSecurity` admission controller) supports three modes — `audit`, `warn`, and `enforce`. Roll out in `audit`→`warn`→`enforce` order per namespace, with weeks between stages, using `pod-security.kubernetes.io/audit`, `warn`, and `enforce` labels.
- **Namespace classification**: Classify namespaces into profiles (`privileged`, `baseline`, `restricted`) based on workload requirements. Infrastructure namespaces (CNI, CSI, monitoring) often need `privileged`; product workloads should target `restricted`.
- **Policy-as-code enforcement via OPA/Gatekeeper or Kyverno**: Augment PSS with Gatekeeper ConstraintTemplates or Kyverno policies to cover gaps PSS doesn't address (e.g., disallowing specific capabilities, enforcing seccomp profiles beyond the standard profiles).
- **Audit log–driven violation discovery**: Before enforcement, mine Kubernetes audit logs and Container Insights to identify all PSS violations in `audit` mode; build a remediation backlog and assign owners with SLAs.
- **Exemptions pipeline**: Define a formal exemption process — runtime classes, namespace-level exemptions, or Gatekeeper exclusions — with time-bounded approvals reviewed quarterly.
- **GitOps enforcement**: Store PSS namespace labels and policy resources in a GitOps repository (Flux/ArgoCD); any manual label removal triggers a drift alert and auto-reconciliation.
- **Break-glass and rollback**: Maintain a documented procedure to revert namespace labels to `warn` during a P1 incident caused by PSS blocking a critical deployment, with an automatic re-enforcement scheduled within 24 hours post-resolution.

---

### Q: A production EKS cluster running Karpenter begins provisioning `m5.metal` bare-metal nodes for small batch workloads that only request 100m CPU and 128Mi memory — how do you diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **Root cause — NodePool/NodeClass misconfiguration**: The most common cause is a Karpenter `NodePool` with an overly broad `instance-category` or `instance-type` requirement that includes `metal` tier instances, combined with no explicit exclusion of bare-metal families.
- **Check Karpenter scheduling decisions**: Inspect Karpenter controller logs (`kubectl logs -n karpenter`) for the provisioning decision rationale. The `karpenter.sh/capacity-type` and `node.kubernetes.io/instance-type` well-known labels in `NodePool` requirements drive selection.
- **Explicitly exclude bare-metal**: Add `karpenter.k8s.aws/instance-category: {NotIn: [metal]}` or use `karpenter.k8s.aws/instance-hypervisor: {In: [nitro]}` to restrict to virtualized instances only.
- **Pod-level `nodeSelector` or `nodeAffinity`**: For batch workloads, add explicit `nodeSelector` for instance size family to prevent Karpenter from considering oversized nodes.
- **Consolidation policy**: Enable `consolidationPolicy: WhenUnderutilized` with a short `consolidateAfter` window so over-provisioned nodes are reclaimed quickly even if they slip through.
- **Cost guardrails**: Integrate `kubecost` or AWS Cost Anomaly Detection with a budget alert so bare-metal node provisioning triggers an immediate alert before costs accumulate.
- **Testing**: Validate NodePool changes in a staging cluster using `karpenter-tools` drift simulation before promoting to production.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes service account token hygiene — ensuring short-lived, audience-scoped IRSA tokens, preventing long-lived token secrets, and automating rotation and revocation at scale?

**Key points an interviewer wants to hear:**

- **Disable auto-mounted legacy tokens**: Set `automountServiceAccountToken: false` at the `ServiceAccount` and `Pod` spec level by default; enforce via a Kyverno `ClusterPolicy` or Gatekeeper constraint that blocks any pod mounting a legacy `kubernetes.io/service-account-token` Secret type.
- **Mandate IRSA with bounded audiences**: All service accounts needing AWS API access must use IRSA annotations (`eks.amazonaws.com/role-arn`). Configure the OIDC token with a short `expirationSeconds` (e.g., 3600 s) and an explicit `audience` matching the AWS STS endpoint, preventing token reuse across services.
- **Detect and remediate long-lived secrets**: Run a recurring CronJob or Falco rule that scans for `Secret` resources of type `kubernetes.io/service-account-token` created after a cutoff date; alert and auto-delete with an audit trail.
- **EKS Pod Identity as forward path**: For EKS 1.29+, migrate workloads to EKS Pod Identity (no OIDC federation overhead, per-pod credential isolation) using the `eks-pod-identity-agent` DaemonSet, treating IRSA as a migration-phase fallback.
- **Rotation automation**: For non-IRSA tokens (e.g., CI agents), store in AWS Secrets Manager with a rotation Lambda; inject via Secrets Store CSI Driver so pods always receive current credentials without restarts.
- **Audit and drift detection**: Enable Kubernetes audit logs filtered on `verb=create, resource=secrets, subresource=token` and pipe through CloudWatch Logs Insights to detect any manual `TokenRequest` or secret creation outside approved pipelines.
- **Quarterly access reviews**: Enumerate all service accounts with AWS role bindings; use AWS IAM Access Analyzer to flag overly permissive roles and enforce least privilege with automated Jira remediation tickets.

---

### Q: Behavioral — Your team discovers that a critical EKS platform component (the VPC CNI) has a CVE rated 9.8 (Critical) with a known exploit in the wild. The fix requires a managed add-on upgrade that will trigger a rolling restart of all CNI pods across a 500-node production cluster used by 30 teams. Walk me through how you lead this response end-to-end.

**Key points an interviewer wants to hear:**

- **Immediate triage and blast radius assessment**: Within the first 30 minutes, confirm CVE applicability to your specific VPC CNI version (`kubectl describe daemonset aws-node -n kube-system`), determine exploitability conditions (network-accessible, requires pod exec, etc.), and assess whether any existing network controls (security groups, NACLs) partially mitigate the attack vector while patching proceeds.
- **War-room activation**: Stand up an incident bridge with platform team leads, security, and change management. Assign roles — incident commander, comms lead, technical lead — following your existing incident runbook. Set a 2-hour decision checkpoint.
- **Stakeholder communication**: Draft a customer advisory to all 30 team leads within 60 minutes: CVE severity, expected impact (brief CNI pod restart, negligible for healthy workloads with PDBs), maintenance window, and rollback plan. Transparency builds trust.
- **Pre-upgrade validation**: In a lower environment, execute the managed add-on upgrade (`aws eks update-addon`) and observe CNI pod rolling restart behavior. Verify no IP allocation disruption and no pod evictions exceeding PDB limits.
- **Staged production rollout**: Use node group–level canary approach — upgrade CNI on a small node group first, monitor for 15 minutes via CloudWatch Container Insights and VPC Flow Logs, then proceed cluster-wide. Prepare a rollback command (`aws eks update-addon --resolve-conflicts OVERWRITE` to prior version).
- **Post-incident**: File a formal post-incident review within 48 hours covering detection lag (why was CVE not caught by your vulnerability scanning pipeline?), response timeline, and systemic improvements — e.g., subscribing to `eks-updates` SNS topic, integrating Amazon Inspector for add-on CVE alerting, and establishing a formal patch SLA policy (Critical: 24 h, High: 72 h).
- **Process hardening**: Advocate for


---

## 🗓️ Added 2026-12-04 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-04 22:19 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster autoscaling coexistence — ensuring Karpenter and Cluster Autoscaler do not conflict when both are present during a migration period?

**Key points an interviewer wants to hear:**

- **Phased ownership boundaries:** Partition node groups so Cluster Autoscaler (CA) exclusively manages legacy managed node groups (via `cluster-autoscaler.kubernetes.io/safe-to-evict` and node group tags) while Karpenter owns its own `NodePool`-scoped nodes; ensure CA's `--node-group-auto-discovery` selector tags never match Karpenter-provisioned nodes.
- **Taint-based workload steering:** Apply a dedicated taint (e.g., `scheduling.sh/karpenter=true:NoSchedule`) to Karpenter NodePools and add tolerations only to workloads being migrated, preventing CA from competing to place the same pods.
- **Disable CA scale-down on Karpenter nodes:** Set the `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` annotation and ensure Karpenter's `consolidationPolicy` owns deprovisioning of its own nodes; CA must not attempt to drain them.
- **Single source of truth for metrics:** Route all scaling-relevant Prometheus metrics (pending pods, node utilization) to a shared dashboard; alert on any node created by an unexpected scaler using node label `karpenter.sh/nodepool` vs. CA-managed labels.
- **Graduated cut-over plan:** Migrate one workload namespace at a time, verify Karpenter handles full lifecycle, then remove the corresponding CA node group. Never run both scalers targeting the same instance type family in the same AZ simultaneously.
- **Operational guard-rails:** Use an OPA/Gatekeeper policy to reject any new `NodeGroup` creation that would overlap with an active Karpenter `NodePool` instance-type list, preventing accidental re-introduction of CA control.

---

### Q: A production EKS cluster's AWS VPC CNI is showing `ipamd` running out of available IP addresses on nodes even though the VPC CIDR has significant free space — pods remain `Pending`. How do you diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **Distinguish node-level vs. VPC-level exhaustion:** SSH to or exec into the ipamd pod and run `aws-cni-support.sh`; check `kubectl describe node` for `vpc.amazonaws.com/pod-eni` and `vpc.amazonaws.com/eni` allocatable counts. If the VPC CIDR is free, the problem is per-node ENI/IP slot exhaustion, not VPC-wide.
- **ENI and IP slot arithmetic:** Each instance type has a hard cap on ENI count and secondary IPs per ENI (from EC2 instance limits). With prefix delegation disabled, `WARM_ENI_TARGET` and `WARM_IP_TARGET` env vars cause ipamd to pre-warm aggressively; verify node instance type and calculate `max_pods = (ENIs × (IPs_per_ENI − 1)) + 2`.
- **Prefix delegation misconfiguration:** If prefix delegation is enabled (`ENABLE_PREFIX_DELEGATION=true`) but the subnet lacks `/28` prefix availability (subnet is fragmented), ipamd silently falls back or errors. Check ipamd logs for `failed to allocate prefix` and use the VPC subnet CIDR visualizer to confirm contiguous `/28` space.
- **Subnet-level IP exhaustion masking:** Even with VPC space free, if the specific subnets tagged for the node group are small and exhausted, pods stay `Pending`. Verify with `aws ec2 describe-subnets` for `AvailableIpAddressCount` on each AZ subnet the node group uses.
- **Immediate mitigation:** Add secondary CIDR blocks (e.g., `100.64.0.0/16` RFC 6598) to the VPC and new subnets in each AZ; configure `ENI_CONFIG_LABEL_DEF` with `ENIConfig` CRDs per AZ. This is the standard EKS scale-out pattern for IP-exhausted clusters.
- **Long-term remediation:** Enable prefix delegation with properly sized subnets, tune `MINIMUM_IP_TARGET` and `WARM_PREFIX_TARGET`, and enforce subnet sizing standards (minimum `/23` per AZ) via AWS Config rules applied at account level.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cost attribution and chargeback — ensuring per-team, per-environment, and per-workload cloud cost visibility at the namespace and pod level on shared clusters?

**Key points an interviewer wants to hear:**

- **Labeling taxonomy as the foundation:** Enforce mandatory labels (`team`, `env`, `app`, `cost-center`) on all pods via a Gatekeeper `ConstraintTemplate`; without consistent labels, cost tools cannot slice accurately. Validate label presence at admission time, not post-hoc.
- **Kubecost or OpenCost deployment:** Deploy Kubecost (or the CNCF OpenCost project) with Prometheus as backend; configure it to read AWS Spot and On-Demand pricing from the AWS Pricing API and correlate with actual EC2, EBS, EFS, and data-transfer costs via the AWS Cost and Usage Report (CUR) S3 export.
- **Namespace-to-team mapping:** Map namespaces 1:1 or N:1 to cost centers; expose per-namespace reports via Kubecost's `/allocation` API. Feed these into a Grafana dashboard or push aggregated CSV reports to S3 for finance team consumption.
- **Shared resource overhead allocation:** Decide on an overhead model — proportional (shared system pods charged proportionally to namespace CPU/memory consumption) or fixed (platform tax billed equally per team). Document the model in a cost governance charter so teams cannot dispute methodology.
- **AWS-native layering:** Use AWS Cost Allocation Tags (`kubernetes.io/cluster/<name>`, `karpenter.sh/nodepool`) mapped to AWS-level tags on EC2 instances; this provides a cross-check between Kubecost in-cluster accounting and the AWS billing console.
- **Chargeback workflow:** Publish monthly per-team reports, trigger Slack alerts when a team's projected monthly cost exceeds a threshold, and enforce ResourceQuota as a hard cost ceiling backstop. Tie chargeback data to quarterly planning cycles with engineering leads.
- **Continuous accuracy validation:** Reconcile Kubecost totals against the CUR monthly; acceptable variance is <5%. Drift above that signals missing labels or untracked shared resources (e.g., NAT Gateway egress, cross-AZ traffic).

---

### Q: Behavioral — You are a senior EKS architect and a critical production deployment fails during a planned maintenance window because a mutating admission webhook your team owns introduced an unexpected container environment variable that overrode an application secret, causing authentication failures at 2 AM. Walk me through how you handled it and what you changed structurally afterward.

**Key points an interviewer wants to hear:**

- **Immediate incident response:** Describe triaging quickly by correlating the deployment timestamp with the webhook invocation logs in CloudWatch (audit log `mutatingwebhookconfigurations` entries), isolating the specific mutation, and rolling back the deployment within the RTO window — not by disabling the webhook broadly, which would have unknown blast radius.
- **Root cause clarity:** The webhook lacked a `namespaceSelector` or `objectSelector` to scope its mutations; a code change had introduced a generic env-var injection for all pods without adequate integration testing against the specific application's secret naming convention.
- **Blameless postmortem leadership:** Facilitated a postmortem within 48 hours, invited both the platform team and the application team, focused on systemic failures (no staging parity, no webhook dry-run testing, inadequate change communication) rather than individual blame.
- **Structural changes implemented:**
  - Added `reinvocationPolicy: IfNeeded` and strict `objectSelector` label filters so the webhook only mutates explicitly opted-in pods.
  - Built a webhook integration test suite (using `kwok` or a local kind cluster) that runs against representative pods from every major application team before any webhook change is promoted.
  - Established a "webhook change freeze" policy during scheduled maintenance windows unless the change is specifically part of that window's


---

## 🗓️ Added 2026-12-05 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-05 22:09 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod topology and zone-aware routing — ensuring traffic stays within the same availability zone to reduce cross-AZ data transfer costs without sacrificing availability?

**Model Answer:**

The core mechanism is Kubernetes **Topology Aware Routing** (formerly Topology Aware Hints), enabled via the `service.kubernetes.io/topology-mode: Auto` annotation on Services, which instructs kube-proxy or the CNI to prefer endpoints in the same AZ as the caller. Pair this with **topology spread constraints** (`topologyKey: topology.kubernetes.io/zone`) on Deployments so replicas are distributed across AZs rather than concentrated, giving the routing hints valid local endpoints to use. For Istio-based clusters, configure `DestinationRule` with `localityLbSetting` to weight traffic toward same-region/same-zone endpoints with an outlier-detection fallback. Use **AWS VPC CNI's** `ENABLE_PREFIX_DELEGATION` together with per-AZ node groups or Karpenter `topologySpreadConstraints` to ensure each AZ has adequate IP capacity. Enforce the pattern at the platform layer with an OPA/Gatekeeper policy that warns or blocks Services missing the topology annotation for cost-sensitive namespaces. Monitor effectiveness by tagging CloudWatch `DataTransfer` metrics per AZ and correlating with Kubecost's network cost allocation. The key trade-off: if one AZ loses all healthy pods for a service, traffic must still cross AZs, so tune `minDomains` and `whenUnsatisfiable: ScheduleAnyway` to maintain availability as the safety valve.

---

### Q: A production EKS cluster's Karpenter node provisioner is successfully launching nodes, but new pods remain `ContainerCreating` for 3–5 minutes after the node reaches `Ready` state — how do you systematically diagnose and resolve this?

**Model Answer:**

Start with `kubectl describe pod <pod>` — the most common cause at this stage is a slow image pull, so check whether the node is pulling a large image cold from ECR with no local cache. Enable **ECR pull-through cache** and pre-populate AMI-baked images for critical workloads to eliminate cold-pull latency. If the event shows `MountVolume.WaitForFirstConsumer`, the EBS CSI Driver is waiting for a volume to attach — verify `volumeBindingMode: WaitForFirstConsumer` on the StorageClass and that the PVC AZ matches the node AZ (Karpenter must be constrained via `topology.kubernetes.io/zone`). If the bottleneck is the **VPC CNI `ipamd`** assigning an IP — check `ipamd` logs for `add_network` latency; on prefix-delegation mode, a cold node may need to allocate a new `/28` prefix, adding seconds. Slow Secrets Store CSI Driver mounts (Secrets Manager API calls timing out) show up as `failed to sync secret store` in events — set aggressive timeouts and ensure the node's IRSA role has correct permissions before the pod lands. For sidecar injection scenarios, an overloaded webhook or one missing `failurePolicy: Ignore` on `timeoutSeconds` can stall the admission chain. Instrument with **AWS X-Ray or OpenTelemetry** traces on the CSI and webhook paths, and set Karpenter `startupTaints` so pods do not schedule until DaemonSets (CNI, CSI node plugin) are ready, using a post-start lifecycle hook or a node readiness custom condition.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes control plane audit log–driven threat detection — ensuring API server audit events are operationalized for real-time security alerting at scale?

**Model Answer:**

EKS publishes control plane **audit logs** to CloudWatch Logs (`/aws/eks/<cluster>/cluster`) when enabled in the cluster logging configuration; enable at minimum `audit` and `authenticator` log types. Stream these logs into a **Kinesis Data Firehose → S3 / OpenSearch** pipeline for scalable querying, or use **Amazon Security Lake** (OCSF normalization) to consolidate with other AWS log sources. Deploy **Amazon GuardDuty EKS Protection**, which natively consumes EKS audit logs and surfaces findings like `Execution:Kubernetes/ExecInPod`, `PrivilegeEscalation:Kubernetes/PrivilegedContainer`, and anomalous API call patterns without custom rule authoring. For custom detections, write **CloudWatch Metric Filters** or **EventBridge rules** targeting high-signal audit events: `create`/`delete` on ClusterRoleBinding, `exec` into pods in sensitive namespaces, and `update` on `aws-auth` ConfigMap. Integrate findings into your SIEM (Splunk, Security Hub) via EventBridge → SNS → Lambda normalization. Enforce audit policy granularity with a custom `--audit-policy-file` — EKS managed control plane does not expose this directly, so compensate by enriching audit logs post-hoc with Falco running as a DaemonSet for kernel-level syscall correlation. Gate cluster access reviews quarterly: use audit log analysis to surface service accounts and IAM principals making zero API calls and remove them, closing the blast radius of credential theft.

---

### Q: Behavioral — Your organization's security and compliance team issues a mandate requiring that all EKS workloads achieve SOC 2 Type II and PCI-DSS compliance within six months. You are the lead EKS architect. Walk through how you structure and execute this program.

**Model Answer:**

I begin with a **gap assessment** by mapping SOC 2 Trust Service Criteria and PCI-DSS requirements (particularly Req. 2, 6, 7, 8, 10, 11) to EKS control surfaces: node hardening, network segmentation, secrets management, audit logging, and change management. I engage the compliance team early to establish a shared control responsibility matrix — AWS manages the EKS control plane, we own the data plane and application layer. The first 30 days focus on quick wins: enabling EKS control plane audit logs, GuardDuty EKS Protection, enforcing Pod Security Standards at `restricted` level, and rotating all long-lived IAM credentials to IRSA. For network segmentation (PCI scope reduction), I isolate cardholder data environment workloads into dedicated node groups in a dedicated VPC with strict NetworkPolicies and no cross-namespace communication. I implement **CIS EKS Benchmark** scanning via `kube-bench` as a Kubernetes Job in CI and in-cluster nightly, with findings tracked as JIRA tickets with SLA ownership. Secrets are migrated entirely to Secrets Manager via the Secrets Store CSI Driver, with automatic rotation and no plaintext in ConfigMaps. For audit evidence, I build automated compliance dashboards in Security Hub and schedule quarterly access reviews. The hardest part is cultural: I run working sessions with each product team, treating compliance controls as paved-road platform features (pre-built Terraform modules, Helm chart defaults) rather than burdens, which accelerates adoption and avoids shadow IT workarounds that create audit findings.


---

## 🗓️ Added 2026-12-06 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-06 22:15 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster upgrade safety — ensuring zero-downtime control plane and data plane upgrades across a large multi-team fleet?

**Model Answer:**

Cluster upgrades on EKS require a layered, phased approach to avoid downtime:

- **Control plane first:** EKS upgrades the control plane in-place with no downtime, but you must validate that all add-ons (CoreDNS, kube-proxy, VPC CNI, EBS CSI) are version-compatible with the target Kubernetes minor version *before* initiating the upgrade; use `aws eks describe-addon-versions` to confirm.
- **Skew policy enforcement:** Kubernetes supports only a one-minor-version skew between control plane and nodes; enforce this by upgrading managed node groups or Karpenter `EC2NodeClass` AMI families immediately after the control plane, never allowing drift beyond one version.
- **Pre-upgrade validation gate:** Run automated pre-flight checks (e.g., Pluto for deprecated API detection, `kubectl deprecations`, or Fairwinds Insights) in CI pipelines against all manifests and Helm charts to catch removed API versions (e.g., `policy/v1beta1 PodSecurityPolicy`, `networking.k8s.io/v1beta1 Ingress`) before upgrade day.
- **Canary cluster pattern:** Maintain a non-production "shadow" cluster one version ahead; application teams validate workloads there on a defined schedule before the production upgrade window.
- **Node rollout strategy:** For managed node groups, use `UPDATE_CONFIG` with `maxUnavailable` set to a low percentage; for Karpenter, update the `amiSelectorTerms` to the new EKS-optimized AMI and trigger rolling drift via `kubectl annotate nodepool`; PDBs protect workloads during node drain.
- **Add-on sequencing:** Upgrade CoreDNS and kube-proxy first (they affect cluster-wide networking), then VPC CNI, then storage CSI drivers, then cluster-level operators (cert-manager, external-dns); use GitOps pipelines to enforce ordering.
- **Rollback posture:** EKS control plane downgrades are not supported; your rollback plan must be a parallel cluster with traffic shifted at the DNS/NLB layer, reinforcing the value of blue/green cluster topology for critical environments.

---

### Q: A production EKS cluster's Karpenter-managed nodes are being terminated before pods complete long-running batch jobs — jobs are failing mid-execution even though `terminationGracePeriodSeconds` is set high. What is your diagnosis and remediation approach?

**Model Answer:**

This is a classic interaction between Karpenter's consolidation/expiry logic and batch workload lifecycle:

- **Root cause — Karpenter disruption budget not configured:** By default, Karpenter's consolidation will drain and terminate nodes regardless of running pod duration; the `NodePool` `disruption` block must specify `consolidateAfter`, `expireAfter`, and critically a `budgets` stanza limiting how many nodes can be disrupted concurrently and during what time windows.
- **`do-not-disrupt` annotation:** For long-running batch pods, the application controller or job template should apply the annotation `karpenter.sh/do-not-disrupt: "true"` to the pod; Karpenter will not voluntarily evict that node while such a pod is running — this is the most direct fix.
- **Spot interruption vs. consolidation confusion:** Distinguish whether termination is due to Spot reclaim (Node Termination Handler publishes a 2-minute warning event; check CloudTrail for `SpotInstanceInterruptionWarning`), voluntary consolidation, or `expireAfter` TTL; each requires a different remedy.
- **`terminationGracePeriodSeconds` misconception:** This field controls how long the kubelet waits *after SIGTERM* before SIGKILL — it does not prevent Karpenter from initiating node drain; if grace period exceeds the drain timeout configured on the node, the pod will still be killed.
- **Job restart policy:** Ensure batch jobs use `restartPolicy: OnFailure` or the controlling framework (Argo Workflows, Volcano) supports checkpointing; `do-not-disrupt` prevents voluntary eviction but Spot interruptions remain involuntary — jobs must be resumable.
- **NodePool `expireAfter` tuning:** If nodes are expiring on a TTL (e.g., 24h for compliance), set `expireAfter` to a value safely longer than the maximum expected job duration, or scope batch workloads to a dedicated `NodePool` with a longer TTL and no consolidation.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes egress traffic control to external AWS services — ensuring workloads access only authorized AWS APIs, reducing blast radius of compromised pods, and meeting compliance requirements?

**Model Answer:**

Controlling pod-to-AWS-service egress requires layering network controls, IAM, and observability:

- **VPC Endpoints as the primary control surface:** Deploy Interface VPC Endpoints (PrivateLink) for all AWS services workloads require (S3, STS, ECR, Secrets Manager, etc.) and enforce `aws:SourceVpc` or `aws:SourceVpce` conditions in endpoint policies to restrict which VPCs and principals can call through each endpoint; this keeps traffic off the public internet entirely.
- **NetworkPolicy for pod-level egress:** Use Cilium or Calico to enforce `NetworkPolicy` egress rules at the pod level — restrict pods to only the CIDR ranges of the specific VPC endpoint ENIs or the VPC endpoint DNS names; this prevents a compromised pod from reaching arbitrary internet endpoints.
- **IRSA least privilege:** Each workload's IAM role should permit only the specific `s3:GetObject` / `secretsmanager:GetSecretValue` actions on specific resource ARNs; combine with an SCP at the AWS Organization level using `aws:PrincipalTag` conditions to prevent privilege escalation even if a role is stolen.
- **DNS-based egress filtering:** Deploy a filtering DNS resolver (Route 53 Resolver DNS Firewall, or a Squid/mitmproxy in a dedicated egress VPC) to block resolution of non-allowlisted FQDNs; this catches traffic that bypasses IP-based NetworkPolicy via dynamic endpoints.
- **Cilium FQDN policies:** If using Cilium, `CiliumNetworkPolicy` supports `toFQDNs` rules — pods can be restricted to `*.s3.amazonaws.com` and `sts.amazonaws.com` explicitly, enforced at the eBPF layer with DNS interception.
- **Audit and compliance:** Enable VPC Flow Logs and Route 53 Resolver query logs shipped to CloudWatch/S3; use Athena or Security Lake to alert on any pod communicating with non-approved CIDRs; this satisfies PCI-DSS and SOC 2 egress control requirements.
- **Mutual enforcement with Kyverno/OPA:** Enforce via admission policy that all Deployments declare a specific label mapping to an approved egress profile, which the NetworkPolicy automation controller uses to reconcile the correct egress rules per namespace.

---

### Q: Behavioral — Your organization's platform team is under pressure to support 50 teams on EKS, but your current cluster onboarding process takes two weeks per team and is entirely manual. How do you redesign the process, and how do you get organizational buy-in?

**Model Answer:**

This is a platform engineering maturity and organizational change problem as much as a technical one:

- **Diagnose the bottleneck first:** Map the current two-week process step-by-step — typically the delays are in IAM role creation, namespace provisioning, network CIDR allocation, secrets access approvals, and security review sign-offs, not the Kubernetes configuration itself; attack the longest-pole items with automation first.
- **Self-service onboarding platform:** Build a "cluster vending" abstraction — a Git-based onboarding form (a YAML PR to a central `teams` repository) that triggers a GitOps pipeline (Argo CD ApplicationSet or Terraform with Atlantis) to provision the namespace, ResourceQuota, LimitRange, NetworkPolicy, IRSA roles, and Argo CD `AppProject` atomically; target <30 minutes end-to-end.


---

## 🗓️ Added 2026-12-08 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-08 03:59 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes persistent volume lifecycle — ensuring storage provisioning, reclaim policies, and cross-AZ attachment behavior do not cause data loss or availability incidents at scale?

**Key points an interviewer wants to hear:**

- **StorageClass design**: Define per-environment StorageClasses with explicit `reclaimPolicy: Retain` for production StatefulSets and `Delete` only for ephemeral/dev workloads; never rely on the default class for critical data.
- **Cross-AZ pinning**: EBS volumes are AZ-scoped, so configure `volumeBindingMode: WaitForFirstConsumer` on all EBS-backed StorageClasses to ensure volumes are provisioned in the same AZ as the scheduling node, preventing unattachable PVCs after node failure.
- **Topology-aware scheduling**: Pair `WaitForFirstConsumer` with pod topology spread constraints and node affinity so that StatefulSet replicas land in predictable AZs and failover doesn't cross AZ boundaries unexpectedly.
- **PVC protection and audit**: Enable the `PVCProtection` admission plugin (on by default in modern EKS) and set up CloudWatch/Prometheus alerts on PVCs stuck in `Terminating` or `Pending` for more than a threshold period.
- **Snapshot and backup policy**: Enforce regular EBS snapshots via AWS Data Lifecycle Manager or Velero with Restic/CSI snapshot hooks; validate restores in a staging cluster quarterly.
- **Multi-AZ stateful workloads**: For true HA, design toward EFS (ReadWriteMany) for shared data or replicated databases (RDS, Aurora) rather than attempting multi-attach EBS, which is limited to `io1/io2` and requires application-level coordination.
- **Orphaned volume detection**: Run a periodic Lambda or Kubernetes job that cross-references AWS EBS volumes tagged by the CSI driver against live PV objects to detect and flag unattached volumes accumulating cost or holding sensitive data.

---

### Q: A production EKS cluster's Kubernetes control plane suddenly begins returning `HTTP 429 Too Many Requests` errors to all kubeconfig-authenticated operators and CI/CD pipelines simultaneously, but workload pods appear healthy — how do you diagnose and resolve this?

**Diagnosis approach:**

1. **Identify the source**: Check CloudWatch EKS control plane audit logs filtered on `verb=*` and `responseStatus.code=429` — look for which `userAgent` or `username` is generating the flood; a runaway CI/CD pipeline, a misconfigured controller, or a `kubectl` script loop is the typical culprit.
2. **API Priority and Fairness (APF)**: In EKS 1.20+, APF replaces the old `--max-requests-inflight` flags. Query `kubectl get flowschemas` and `kubectl get prioritylevelconfigurations` to see which priority bucket is saturated; `kubectl get --raw /metrics | grep apiserver_flowcontrol` gives per-queue depth and throttle rates.
3. **Isolate the offending principal**: If a single service account or IAM role is responsible, immediately revoke or rate-limit it at the IAM policy level (add a condition restricting calls per second) while the root cause is fixed.
4. **Control plane metrics**: In CloudWatch Container Insights, check `apiserver_request_total` by verb and resource — look for LIST calls on large resource types (Pods, Endpoints, ConfigMaps) indicating missing watch/cache usage.

**Resolution and prevention:**

- Fix the offending client: replace `list` polling with `watch` streams; use `informers` in custom controllers rather than raw REST calls.
- Create a dedicated `FlowSchema` and `PriorityLevelConfiguration` for CI/CD service accounts with an appropriate concurrency share and queuing limit so they cannot starve operators.
- Implement per-team kubeconfig access via distinct IAM roles so throttling attribution is unambiguous in audit logs.
- Add a CloudWatch Alarm on `429` rate thresholds with an SNS page before the cluster becomes fully operator-inaccessible.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-cluster service discovery and traffic routing — ensuring applications can reliably reach services across cluster boundaries without hardcoding endpoints?

**Key points an interviewer wants to hear:**

- **AWS Cloud Map + ExternalDNS**: Register services into Cloud Map namespaces and use ExternalDNS to sync Kubernetes Service/Ingress objects automatically; consuming clusters resolve cross-cluster services via Route 53 private hosted zones, keeping DNS as the single source of truth.
- **Submariner or Cilium Cluster Mesh**: For pod-to-pod routable overlay networking across clusters, Submariner establishes IPSec tunnels between VPCs and federates `ServiceImport`/`ServiceExport` objects via the MCS (Multi-Cluster Services) API; Cilium Cluster Mesh does the same at the eBPF layer with lower overhead.
- **MCS API (KEP-1645)**: Adopt the `ServiceExport` / `ServiceImport` model as the Kubernetes-native abstraction; this decouples the implementation (Submariner, Cilium, or a service mesh) from the application and avoids proprietary lock-in.
- **Service mesh federation**: Istio's `ServiceEntry` with `MESH_INTERNAL` locality or AWS App Mesh virtual nodes can bridge clusters by pointing to NLB endpoints; combined with mTLS, this gives encrypted, authenticated cross-cluster traffic.
- **Latency and locality awareness**: Tag services with AWS region/AZ topology labels and configure weighted routing or failover policies in Route 53 or the mesh control plane so cross-cluster calls prefer the local cluster unless a failure threshold is crossed.
- **Governance**: Require teams to declare exports via GitOps (Argo CD ApplicationSet); a Kyverno policy denies `ServiceExport` objects that lack owner and SLA annotations, ensuring the cross-cluster service catalog remains auditable.
- **Health and observability**: Instrument cross-cluster calls with Prometheus `histogram` metrics at the mesh layer and create dashboards that break down p99 latency and error rate by source/destination cluster pair.

---

### Q: Behavioral — Your organization's platform team is asked to evaluate whether to consolidate workloads from six small, underutilized EKS clusters (one per team) into two larger shared clusters — how do you lead that evaluation and what is your recommendation framework?

**Key points an interviewer wants to hear:**

- **Structured data gathering first**: Collect 90-day utilization data (CPU/memory request vs. actual, node count, peak vs. average) per cluster using CloudWatch Container Insights and Kubecost; quantify the waste — often 50–60% of node capacity sits idle in team-siloed clusters.
- **Isolation requirements analysis**: Interview each team on compliance posture (PCI, HIPAA), blast-radius tolerance, release cadence, and network segmentation needs; teams with hard regulatory boundaries or incompatible upgrade schedules are strong candidates to remain isolated.
- **Multi-tenancy cost-benefit**: Model the shared cluster savings (fewer control planes at ~$0.10/hr each, better bin-packing, shared add-on overhead) against the engineering investment in namespace isolation, RBAC, NetworkPolicy, and admission control hardening needed to safely share.
- **Risk framing**: Present the "noisy neighbor," "shared fate upgrade," and "incident blast radius" risks explicitly to stakeholders — a single misconfigured workload or a failed addon rollout can affect all tenants; not just one.
- **Hybrid recommendation**: Typically the right answer is neither extreme — consolidate low-risk, non-regulated dev/staging workloads onto one shared cluster with strong multi-tenancy controls, while keeping production clusters team-grouped or workload-grouped by criticality tier.
- **Migration path**: If consolidating, sequence migrations by risk (lowest first), use Kyverno/OPA policies to enforce tenant isolation from day one, and instrument per-namespace cost dashboards (Kubecost namespaces) so each team retains cost accountability visibility.
- **Decision log**: Document the recommendation as an Architecture Decision Record (ADR) with explicit constraints, assumptions, and revisit triggers (e.g., "re-evaluate if any team exceeds 30% of shared cluster capacity"), ensuring the decision is durable and revisitable.


---

## 🗓️ Added 2026-12-09 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-09 01:09 -->

### Q: A production EKS cluster's nodes are cycling through `Ready` → `NotReady` → `Ready` repeatedly, but control plane metrics look healthy and no application alerts have fired yet. How do you systematically diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **Isolate the scope first**: determine whether the flap is on a single node, a node group, or cluster-wide, and correlate timing with Karpenter/ASG lifecycle events, instance replacements, or spot interruptions via CloudTrail and EC2 instance metadata.
- **Check kubelet health**: SSH into a flapping node (or use SSM Session Manager) and inspect `journalctl -u kubelet --since "10 minutes ago"` for PLEG (Pod Lifecycle Event Generator) errors, cgroup driver mismatches, or lease renewal failures that cause the node controller to mark the node `NotReady`.
- **Examine node lease objects**: `kubectl get lease -n kube-node-lease <node>` — a node that cannot renew its lease within `node-monitor-grace-period` (default 40 s) transitions to `NotReady`; this often indicates kubelet → API server network disruption, not a true node failure.
- **VPC/ENI layer**: intermittent `NotReady` on specific AZs can trace back to VPC endpoint throttling or security-group rule changes blocking kubelet-to-API-server traffic (port 443); verify with VPC Flow Logs.
- **Resource pressure**: inspect `kubectl describe node` for `MemoryPressure`, `DiskPressure`, or `PIDPressure` conditions; a node under eviction pressure can temporarily lose readiness while the kubelet sheds pods.
- **Resolution path**: patch the root cause (kubelet configuration, instance type with insufficient inotify limits, network rule, or over-scheduled node), then add a CloudWatch alarm on the `node_status_condition` metric and a Karpenter disruption budget to prevent cascading replacement before diagnosis is complete.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes admission control at scale — ensuring every new webhook (ValidatingWebhookConfiguration / MutatingWebhookConfiguration) added by platform or product teams is itself safe, versioned, and cannot become a cluster availability single point of failure?

**Key points an interviewer wants to hear:**

- **Webhook registration governance**: require all webhook configurations to be deployed via GitOps (Flux/ArgoCD) with mandatory PR review; a Kyverno or OPA/Gatekeeper policy blocks any `ValidatingWebhookConfiguration` or `MutatingWebhookConfiguration` that lacks a `failurePolicy: Ignore` annotation unless explicitly exempted by the platform team.
- **Fail-open vs. fail-closed decision matrix**: critical mutation webhooks (e.g., Istio sidecar injection, secrets injection) must justify `failurePolicy: Fail` in a documented risk register; all others default to `Ignore` to prevent a webhook outage from blocking all API traffic.
- **Timeout and namespaceSelector hardening**: enforce a maximum `timeoutSeconds: 5` via policy and require every webhook to exclude `kube-system` and `kube-public` via `namespaceSelector` so control-plane components are never blocked.
- **High-availability webhook deployments**: webhooks must be `Deployment` replicas ≥ 2, spread across AZs with PDBs, and backed by a Kubernetes `Service` (not an external endpoint) to benefit from load balancing.
- **Canary rollout and testing**: use `objectSelector` or `namespaceSelector` to roll out new webhooks to a staging namespace first; run synthetic admission tests (e.g., `kubectl apply --dry-run=server`) in CI before promoting.
- **Observability**: instrument webhook latency and rejection rates via API server audit logs and Prometheus `apiserver_admission_webhook_*` metrics; alert on p99 latency > 3 s or error rate > 1% to catch degrading webhooks before they impact availability.

---

### Q: Behavioral — Your organization runs a regulated EKS workload that must achieve a 4-hour RTO and 1-hour RPO for a full cluster loss in a single AWS region. The business asks you to design and validate this. Walk me through how you approached it.

**Key points an interviewer wants to hear:**

- **Started with a threat model**: defined "full cluster loss" scenarios — accidental deletion, region-impacting event, catastrophic misconfiguration — and mapped each to a recovery path before touching tooling.
- **Control-plane recovery**: EKS managed control plane is regional and AWS-managed, so cluster recreation (via Terraform/CDK stored in a separate AWS account) is the primary recovery action; measured recreation time empirically at ~8–12 minutes.
- **Data plane recovery automation**: stored all cluster manifests, Helm values, and Kustomize overlays in a Git repository in a separate region; Flux bootstrap from a fresh cluster can restore all platform components in < 30 minutes.
- **Stateful data**: EBS volumes are snapshotted every 15 minutes via AWS Backup with cross-region copy to meet 1-hour RPO; EFS with replication to a secondary region for shared persistent data.
- **Secrets and configuration**: AWS Secrets Manager and Parameter Store values are replicated cross-region; IRSA OIDC provider is recreated as part of the Terraform cluster module.
- **Game-day validation**: ran a quarterly chaos exercise — deleted the production cluster in a staging environment that mirrored prod — and timed each recovery step, finding that manual DNS cutover was the longest step, which we automated via Route 53 health checks and weighted routing, bringing total RTO to under 2.5 hours.
- **Documentation artifact**: produced a runbook with explicit CLI commands and ownership assignments; RTO/RPO results were submitted to the compliance audit as evidence.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes container resource rightsizing at scale — ensuring teams don't chronically over-provision requests while also preventing under-provisioning that causes OOMKills and throttling?

**Key points an interviewer wants to hear:**

- **Baseline observability**: deploy VPA in `Off` or `Recommendation` mode cluster-wide so every Deployment, StatefulSet, and DaemonSet receives `LowerBound`, `Target`, and `UpperBound` recommendations without automatic mutation; expose these via a Grafana dashboard per namespace.
- **Mandatory LimitRange and ResourceQuota**: apply namespace-scoped `LimitRange` objects via a Kyverno `ClusterPolicy` at namespace creation time, enforcing minimum/maximum CPU and memory per container and a `defaultRequest`/`defaultLimit` to catch workloads with no resource spec at all.
- **Chargeback-driven accountability**: surface per-workload cost and waste metrics (actual vs. requested) using Kubecost or OpenCost; send weekly Slack digests to team channels showing top 5 most over-provisioned deployments, creating social pressure without mandating immediate changes.
- **OOMKill and throttling alerts**: alert on `container_oom_events_total > 0` and CPU throttling ratio `container_cpu_cfs_throttled_seconds_total / container_cpu_cfs_periods_total > 0.25` for sustained periods; these trigger a "resource review" workflow where the team must update requests within two sprints.
- **Progressive automation**: for stateless Deployment workloads with stable traffic patterns, enable VPA `Auto` mode in a lower environment and promote recommendations to production via a GitOps PR automatically generated by a custom controller that respects a minimum 7-day recommendation stability window.
- **Guard rails against under-provisioning**: policy blocks any container with `requests.memory < 32Mi` or `requests.cpu < 10m` to prevent gaming the system; QoS class `Guaranteed` is required for all latency-sensitive workloads and enforced via admission policy.


---

## 🗓️ Added 2026-12-10 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-10 05:28 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-tenancy network isolation — ensuring that tenant namespaces cannot reach each other's services, control plane components, or the node metadata endpoint?

**Model Answer:**

- **Default-deny NetworkPolicy per namespace:** Deploy a default-deny-all ingress and egress NetworkPolicy in every tenant namespace at provisioning time via a Namespace controller or GitOps pipeline, then layer explicit allow rules per workload.
- **Node metadata endpoint restriction:** Use a NetworkPolicy (or VPC CNI's `iptables`-based IMDSv2 hop-limit enforcement) to block pods from reaching `169.254.169.254`; enforce IMDSv2 with `HttpPutResponseHopLimit=1` on the node launch template so container-originated requests are dropped at the hypervisor.
- **CNI-level enforcement:** Use VPC CNI with Calico or Cilium as a network policy engine for DNS-aware and CIDR-scoped egress policies, since vanilla VPC CNI only enforces ingress within the cluster; Cilium's `CiliumNetworkPolicy` supports L7 filtering and cluster-scoped `ClusterwideCiliumNetworkPolicy`.
- **Namespace-scoped DNS:** Restrict CoreDNS so that cross-namespace service discovery is blocked via NetworkPolicy on port 53 egress except to `kube-system` CoreDNS pods, supplemented by `dnsConfig` overrides to prevent wildcard resolution leaking service names.
- **RBAC isolation:** Pair network isolation with RBAC so tenants cannot `exec`, `port-forward`, or read Secrets in adjacent namespaces; audit with `kubectl-who-can` and enforce via OPA/Gatekeeper policy.
- **Validation:** Regularly run a network reachability test harness (e.g., `netassert` or custom Jobs) that attempts cross-tenant connections and asserts failures — gate cluster upgrades on these passing.

---

### Q: A production EKS cluster's pods using the AWS EFS CSI Driver are intermittently failing to mount volumes, with `mount.nfs: Connection timed out` errors appearing only on nodes in a specific Availability Zone. How do you diagnose and resolve this?

**Model Answer:**

The error is NFS-layer connectivity, not a Kubernetes scheduling problem, so the investigation starts at the network path between the specific AZ's nodes and the EFS mount target.

1. **Confirm AZ-specific mount target existence:** EFS requires a mount target in every AZ where nodes reside. Run `aws efs describe-mount-targets --file-system-id <id>` and verify the failing AZ has an active mount target with status `available`.
2. **Security group audit:** The node's security group must allow outbound TCP/UDP 2049 to the EFS mount target security group, and the mount target SG must allow inbound 2049 from the node SG. A recently tightened SG rule scoped to only some AZ subnets is a common culprit.
3. **VPC route table / subnet association:** Confirm the subnets in the failing AZ have correct route table associations; if the EFS mount target IP is in a different subnet than expected, asymmetric routing can cause silent drops.
4. **EFS CSI driver node DaemonSet logs:** `kubectl logs -n kube-system -l app=efs-csi-node` on nodes in the bad AZ will show the exact `mount.nfs` command attempted and DNS resolution of the EFS DNS name — verify it resolves to the correct AZ-local IP (EFS uses AZ-local DNS names like `<az>.fs-xxx.efs.<region>.amazonaws.com`).
5. **DNS resolution path:** If using the EFS regional DNS endpoint instead of AZ-scoped DNS, all mount traffic routes to a single AZ's mount target, causing timeouts when that AZ's path is saturated or when Security Groups don't cover the resolved IP.
6. **Resolution:** Create the missing mount target or fix the SG rule; switch the EFS CSI StorageClass to use the AZ-scoped DNS endpoint (`fs-xxx.<az>.efs...`) to ensure locality, and validate by mounting from a debug pod on the previously failing node.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod identity credential scoping — ensuring that workloads receive the minimum necessary AWS permissions, that credentials cannot be exfiltrated across workload boundaries, and that the strategy scales across hundreds of services?

**Model Answer:**

- **Prefer EKS Pod Identity over IRSA for new workloads:** EKS Pod Identity (GA as of late 2023) binds IAM roles directly to a service account + namespace tuple via the EKS Pod Identity Agent DaemonSet, avoiding the OIDC provider trust-policy sprawl of IRSA and enabling role assumption without mounting a projected token volume that can be copied.
- **One IAM role per service, not per team:** Enforce through a Gatekeeper/Kyverno policy that every workload's ServiceAccount must have a Pod Identity association and that no ServiceAccount is shared across Deployment names; this keeps the blast radius of a credential exfiltration to a single microservice.
- **IAM permission boundaries:** Attach a Permission Boundary to every workload IAM role at creation time (automated via a Service Catalog or Terraform module) that hard-caps allowable services (e.g., `s3:*` only on specific bucket ARN patterns) so even if a role is misconfigured, the boundary prevents lateral movement.
- **Automated role vending:** Build a self-service IDP (Backstage or internal CLI) that generates an IAM role + Pod Identity association as a Terraform plan, reviews it via policy-as-code (IAM Access Analyzer), and applies on PR merge — teams never write raw IAM.
- **Detect over-permissioned roles:** Run AWS IAM Access Analyzer's unused access findings on a schedule and pipe alerts to the owning team's Slack channel; gate new deployments via a webhook that checks whether the associated role has findings older than 30 days.
- **Credential exfiltration hardening:** Set `httpPutResponseHopLimit=1` on all node launch templates (IMDSv2), enforce `automountServiceAccountToken: false` on pods that don't need the API server, and use Cilium L7 policy to block outbound calls to `169.254.170.23` (EKS Pod Identity endpoint) from namespaces that have no Pod Identity association defined.

---

### Q: Behavioral — Your organization's platform team is asked to build a self-service EKS onboarding experience for 80 development teams, reducing the time from "team requests a namespace" to "team is deploying workloads" from two weeks to under one hour. How do you approach this?

**Model Answer:**

I'd frame this as a product problem, not an infrastructure problem — the two-week lead time is almost always process and manual approval latency, not compute provisioning time.

**Discovery first:** I'd map every step in the current two-week process and label each as: automated, manual-but-automatable, or manual-requiring-human-judgment. Typically 80% of steps fall into the first two categories.

**Namespace-as-a-unit abstraction:** Define a "team namespace bundle" as a versioned Terraform/Helm configuration that provisions: namespace, ResourceQuota, LimitRange, default-deny NetworkPolicy, RBAC RoleBindings (tied to an IdP group), Pod Identity associations, and a GitOps repository bootstrap (FluxCD or ArgoCD ApplicationSet). A single `terraform apply` triggered by the onboarding request creates this in under five minutes.

**Self-service portal with guardrails:** Integrate with Backstage or an internal service catalog where teams fill a form (team name, cost center, expected workload class, quota tier). The form validates inputs against policy (e.g., quota tier must match capacity plan approval), then triggers a GitOps PR that, on merge, applies the namespace bundle. This keeps a human approval in the loop for quota tier selection but removes all execution latency.

**Automated validation gate:** After provisioning, a canary Job deploys into the new namespace and asserts networking, IAM, and image pull work correctly before the team is notified — this catches misconfiguration before the team wastes time debugging.

**Feedback loop:** I'd instrument time-to-first-deployment as a platform SLO and review it monthly, iterating on


---

## 🗓️ Added 2026-12-11 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-11 07:27 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes DNS scalability and CoreDNS reliability at scale — ensuring resolution latency stays low, ndots misconfiguration is prevented, and CoreDNS does not become a single point of failure?

**Model Answer:**

- **CoreDNS horizontal scaling**: Deploy CoreDNS with an HPA or Cluster Proportional Autoscaler (CPA) tied to node/pod count; target 2+ replicas spread across AZs via `topologySpreadConstraints`.
- **NodeLocal DNSCache**: Deploy the NodeLocal DNSCache DaemonSet so kubelet-local DNS queries are answered from a per-node cache, eliminating cross-node CoreDNS traffic for most lookups and dramatically cutting p99 latency.
- **ndots hygiene**: Enforce `dnsConfig.options: [{name: ndots, value: "2"}]` via a MutatingAdmissionWebhook for most workloads; the default `ndots: 5` causes up to 10 redundant search-path queries per external resolution.
- **Custom CoreDNS Corefile tuning**: Enable `autopath` with `@kubernetes` for in-cluster workloads, add `cache 30`, and use `forward . 8.8.8.8` with `prefer_udp` for external queries; pin CoreDNS resources with Guaranteed QoS.
- **PodDisruptionBudget**: Set `minAvailable: 1` (or `maxUnavailable: 1` for larger fleets) so node drains never eliminate all CoreDNS pods simultaneously.
- **Observability**: Expose CoreDNS Prometheus metrics (`errors`, `request_duration_seconds`, `cache_hits_total`) to Grafana; alert on error rate >1% or p99 latency >200 ms.
- **Admission enforcement**: OPA/Kyverno policy rejects pods that override `dnsPolicy: None` without an explicit approved annotation, preventing accidental DNS blackholes.

---

### Q: A production EKS cluster's pods are intermittently receiving `context deadline exceeded` errors when calling other in-cluster services, but HTTP success rates and pod CPU/memory appear normal. How do you systematically diagnose and resolve this?

**Model Answer:**

The symptom pattern — healthy resources but deadline errors — points to network-layer or DNS issues rather than application saturation.

1. **Isolate the layer**: Confirm whether the deadline is at DNS resolution (check CoreDNS error metrics and `ndots` search expansion latency) or TCP/HTTP (use `kubectl exec` with `curl -v --max-time` to separate name resolution time from connection time).
2. **Check conntrack table saturation**: On VPC CNI nodes, `conntrack -S` or CloudWatch `conntrack_allowance_exceeded` metric reveals whether the node's connection-tracking table is full — a common silent killer under high fan-out traffic.
3. **Inspect kube-proxy / iptables rules**: Large numbers of Services cause iptables rule-chain traversal to become O(n); verify by counting rules (`iptables-save | wc -l`) and consider migrating kube-proxy to IPVS mode or switching to Cilium's eBPF-native service routing.
4. **Review NLB/ALB idle timeout vs. client timeout**: If traffic transits a load balancer, mismatched idle timeouts cause mid-flight connections to be silently reset.
5. **Check ENI-level throttling**: VPC CNI relies on EC2 `AssignPrivateIpAddresses` API; API throttling delays pod-to-pod connectivity during scale events.
6. **NodeLocal DNSCache health**: If deployed, verify the `link-local` IP (`169.254.20.10`) is reachable from every node; a crashed DaemonSet pod on a node silently causes all DNS on that node to time out.
7. **Resolution**: Apply fixes in order — upgrade conntrack limits via node user-data (`nf_conntrack_max`), migrate to IPVS, enable NodeLocal DNSCache, and enforce low `ndots`.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-cluster GitOps delivery — ensuring application teams can promote changes across clusters safely, with drift detection, rollback capability, and auditability?

**Model Answer:**

- **Repository structure**: Use a "app-of-apps" or Helm umbrella pattern in a mono-repo per environment tier (dev → staging → prod), with cluster-specific overlays in Kustomize; each EKS cluster has a dedicated GitOps agent (Flux or Argo CD Application) scoped to its overlay path.
- **Progressive promotion**: Automate promotion via CI pipeline gates — after a Flux/Argo CD sync is `Healthy` in staging and integration tests pass, a PR is auto-opened against the prod overlay; a human approval (or policy bot) merges it, triggering the next sync.
- **Drift detection**: Both Argo CD (`OutOfSync` status) and Flux (`drift detection` reconciler) continuously compare live cluster state to Git; Prometheus alerts on `argocd_app_info{sync_status="OutOfSync"}` for >5 minutes; remediation policy is `SelfHeal=true` for infra, manual for stateful workloads.
- **Rollback capability**: Because desired state is Git history, rollback is a `git revert` or branch fast-backward; for instant rollback, Argo CD `app rollback` command targets a previous sync revision without touching Git, then a reconciliation PR follows.
- **Secret management**: Sealed Secrets or External Secrets Operator (ESO) keeps plaintext out of Git; ESO pulls from AWS Secrets Manager at sync time, ensuring secrets are versioned in Secrets Manager, not in Git.
- **Auditability**: Git commit history + Argo CD/Flux sync event logs (shipped to CloudWatch) provide a full audit trail of who changed what and when, satisfying SOC 2 / ISO 27001 change-management controls.
- **Multi-cluster Argo CD topology**: Run Argo CD in a dedicated "hub" management cluster with spoke kubeconfig Secrets for each workload EKS cluster; this avoids installing Argo CD in every cluster while maintaining blast-radius isolation.

---

### Q: Behavioral — Your organization's platform team is asked to design an SLA for the shared EKS platform itself (not individual workloads), and present it to executive stakeholders. How do you approach defining, measuring, and communicating platform SLIs, SLOs, and error budgets?

**Model Answer:**

**Situation framing**: Executives want confidence the platform is reliable; engineering teams need actionable targets. The challenge is that "EKS platform" is a composite of control plane, data plane, networking, and add-ons.

**Defining SLIs**: I identify what matters to workload owners, not infrastructure engineers:
- *Scheduling availability*: % of pod scheduling requests that succeed within 60 seconds (measured via `kube_pod_status_scheduled` latency histogram).
- *API server availability*: % of non-5xx responses to in-cluster clients (from kube-apiserver request metrics).
- *Node readiness ratio*: % of time the fleet has ≥95% nodes in `Ready` state.
- *Add-on health*: CoreDNS, VPC CNI, and cluster autoscaler availability as composite metric.

**Setting SLOs**: I anchor on business risk — a 99.9% monthly SLO for scheduling availability equates to ~43 minutes of budget; 99.5% for lower-priority clusters. I deliberately exclude AWS control-plane SLA gaps (EKS is 99.95% per AWS SLA) and document shared responsibility boundaries explicitly.

**Error budgets**: Each SLO generates a monthly error budget tracked in a Grafana dashboard; when >50% is consumed, a "budget burn alert" fires and the team shifts from feature work to reliability work — this is socialized with engineering leadership as the policy.

**Executive communication**: I present a one-page "Platform Reliability Report" monthly: SLO attainment, error budget remaining, top reliability investments, and upcoming risks. I avoid raw metric dumps and instead translate to business impact (e.g., "our 2-minute scheduling tail latency would have delayed 12 deployments last month").

**Behavioral outcome**: This approach converted platform reliability from


---

## 🗓️ Added 2026-12-12 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-12 07:23 -->

### Q: A production EKS cluster's pods are suddenly failing to pull images from Amazon ECR with `ImagePullBackOff`, but ECR repository policies and IAM permissions appear unchanged. How do you systematically diagnose and resolve this?

**Key diagnostic steps and resolution approach:**

- **Check node IAM role vs. IRSA:** Confirm whether pods rely on node instance profile or IRSA-attached service accounts for ECR auth; a recent node replacement with a misconfigured launch template can silently drop ECR permissions from the instance profile.
- **ECR token expiration:** `docker-credential-ecr-login` tokens expire every 12 hours; if `kubelet` or the credential helper on the node is stale (e.g., after a long node uptime with cached credentials), re-authentication fails — force a node recycle or verify `ecr-credential-provider` is configured in the kubelet credential provider chain (EKS 1.27+).
- **VPC endpoint availability:** If the cluster uses private networking, verify the `com.amazonaws.<region>.ecr.api` and `com.amazonaws.<region>.ecr.dkr` VPC interface endpoints are healthy and their security groups allow HTTPS from node subnets; a failed endpoint causes silent pull failures with no obvious IAM error.
- **Cross-account / cross-region pulls:** If the image URI points to a different account or region, verify the ECR resource policy explicitly allows the pulling account's root or node role, since cross-account pulls require both IAM identity policy and ECR repository policy grants.
- **DNS resolution for ECR:** Run `nslookup <account>.dkr.ecr.<region>.amazonaws.com` from a pod or node debug container; a CoreDNS or Route 53 resolver issue can manifest identically to an auth failure.
- **Mitigation:** Deploy an image caching layer (e.g., `Spegel` or a pull-through cache ECR repository) so transient ECR auth failures don't cascade to `ImagePullBackOff` across the fleet.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node-level security hardening at scale — ensuring CIS-compliant OS configuration, runtime threat detection, and minimal attack surface without impeding developer velocity?

**Strategy pillars:**

- **EKS-optimized AMI + Bottlerocket:** Default to Bottlerocket OS for new node groups; it ships with an immutable root filesystem, SELinux enforcing mode, and dm-verity, satisfying the majority of CIS Level 1 node controls out of the box with zero operator configuration.
- **Custom AMI pipeline for AL2/AL2023:** Where Bottlerocket isn't viable, build golden AMIs via EC2 Image Builder with CIS Benchmark hardening scripts, automated CIS-CAT Pro scans as a pipeline gate, and SSM Agent pre-installed; tag AMI metadata with benchmark version and scan date for auditability.
- **Karpenter `NodeClass` + `NodePool` as the enforcement layer:** Encode approved AMI families, `amiSelectorTerms` pinning to validated AMI IDs or tags, and required taints/labels directly in `EC2NodeClass`; any node not matching these specs is never provisioned, making the node pool itself the policy boundary.
- **Runtime threat detection:** Deploy Falco as a DaemonSet with eBPF driver (preferred over kernel module on modern kernels) scoped to syscall rules tuned for your workloads; route alerts to EventBridge → Security Hub for SOC triage, and define automated containment responses (node cordon + pod eviction) via Lambda for critical rule hits.
- **IMDSv2 enforcement:** Set `HttpTokens: required` and `HttpPutResponseHopLimit: 1` on all launch templates to prevent container workloads from reaching the instance metadata endpoint, closing a common lateral movement path; enforce via SCP on the AWS Organization level as a backstop.
- **Developer velocity guardrails:** Provide a self-service "node debug mode" namespace where specific workloads can run on tainted debug nodes with slightly relaxed profiles, so security hardening doesn't block legitimate troubleshooting while keeping production nodes locked down.
- **Drift detection:** Run `kube-bench` as a periodic CronJob DaemonSet and ship results to S3/Athena; alert on any node falling below the benchmark threshold between AMI refreshes.

---

### Q: Behavioral — Your organization's platform team is asked to design a multi-region EKS active-active architecture for a tier-1 service. The application team expects zero RPO and sub-60-second RTO. How do you approach the conversation and the design?

**How to frame and structure the response:**

- **Challenge the requirements first:** Begin by facilitating a requirements workshop to distinguish between *zero RPO* (no data loss, implying synchronous multi-region replication) and *sub-60s RTO* (fast failover, which is achievable with active-active routing); clarify that true zero RPO at the data layer across geographically distant regions imposes write latency penalties that the application team must explicitly accept.
- **Control plane per region, shared GitOps source of truth:** Deploy independent EKS clusters per region (never federate control planes); use a single Flux/ArgoCD source (multi-region Git repo mirroring) so application manifests are identical, eliminating configuration drift as a failure mode.
- **Data layer options and trade-offs:** Present Aurora Global Database (sub-1s replication lag, ~1s RPO in practice) for RDBMS, DynamoDB Global Tables (last-writer-wins, true active-active) for key-value, and Kafka MirrorMaker 2 / Amazon MSK replication for streaming; make the application team own the conflict-resolution model.
- **Traffic routing:** Use Route 53 latency-based or health-check–weighted routing with low TTLs (≤30s) in front of regional ALBs/NLBs; configure health checks against a synthetic canary endpoint in each cluster so failover triggers within seconds of a regional cluster becoming unhealthy.
- **Stateless pod design as a prerequisite:** Require all pods to externalize session state (ElastiCache Global Datastore) and be fully disposable; enforce this via admission policy that rejects `emptyDir`-backed session storage in production namespaces.
- **RTO validation:** Run quarterly chaos experiments (terminate entire regional cluster, block AZ, inject latency) using AWS Fault Injection Simulator and measure actual RTO against the SLA; document results as evidence for the SLA contract.
- **Honest expectation-setting:** Communicate that "zero RPO" is a design target, not a guarantee — commit to a measured RPO of <5 seconds for the data tier and document it as the contractual SLA, with zero RPO as the aspirational goal pending synchronous replication trade-off acceptance.

---

### Q: A production EKS cluster's Cluster Autoscaler is consistently failing to scale down underutilized nodes even though pods have been evicted and nodes appear empty. How do you diagnose and fix this?

**Systematic diagnosis:**

- **Check CA scale-down eligibility logs:** `kubectl logs -n kube-system deployment/cluster-autoscaler | grep "scale_down"` — CA emits per-node reasons for blocking scale-down; common culprits include `system-cluster-critical` or `system-node-critical` priority class pods (e.g., `kube-proxy`, CNI pods) that CA considers non-evictable, or pods with local storage (`emptyDir` with `medium: Memory`) which CA treats as unsafe to evict by default.
- **PodDisruptionBudget blocks:** A PDB with `minAvailable: 1` on a single-replica DaemonSet-like workload can make a node appear occupied to CA even when the workload is otherwise idle; audit PDBs across namespaces against actual pod counts.
- **Node annotations:** Check for `cluster-autoscaler.kubernetes.io/scale-down-disabled: "true"` annotation on nodes — sometimes applied manually or by scripts and forgotten; remove if unintentional.
- **`--skip-nodes-with-local-storage` flag:** If CA is deployed with `--skip-nodes-with-local-storage=true` (the default), any pod using `emptyDir` blocks scale-down of its node; audit whether workloads using `emptyDir` for scratch space can be migrated to ephemeral volumes or the flag tuned.
- **`--


---

## 🗓️ Added 2026-12-13 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-13 05:49 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes API priority and fairness (APF) — ensuring critical control-plane operations are never starved by noisy tenants at scale?

**Key points an interviewer wants to hear:**

- **Understand the problem:** Without APF tuning, a single runaway controller, mass rollout, or `kubectl` flood can exhaust the kube-apiserver's in-flight request budget, causing cascading 429s that starve critical system operations (node heartbeats, scheduler, etc.).
- **Audit current flow schemas:** Use `kubectl get flowschemas` and `kubectl get prioritylevelconfigurations` to understand how requests are bucketed. EKS ships with AWS-managed defaults; map which tenant workloads fall into `global-default` vs. more privileged levels.
- **Create tenant-scoped FlowSchemas:** Define `FlowSchema` resources that match requests by `userAgent`, `serviceAccount`, or `namespace` and assign them to purpose-built `PriorityLevelConfiguration` objects with appropriate `nominalConcurrencyShares` and queue depth, keeping platform-critical identities (node agents, Karpenter, cluster-autoscaler) in a protected level.
- **Set conservative limits for noisy sources:** Assign CI pipeline service accounts, mass-reconcile controllers, and batch job operators to a low-share `PriorityLevelConfiguration` with `LimitedPriority` and small queue counts so they shed load before system components feel pressure.
- **Observe via metrics:** Expose `apiserver_flowcontrol_*` metrics through CloudWatch Container Insights or Prometheus; alert on `request_wait_duration_seconds` and `rejected_requests_total` broken down by `flowSchema` and `priorityLevel`.
- **Enforce via admission and GitOps:** Use OPA/Gatekeeper or Kyverno to prevent teams from creating `FlowSchema` or `PriorityLevelConfiguration` resources outside the platform namespace, and manage all APF configuration through GitOps so changes are reviewed and auditable.
- **Test under load:** Run chaos/load tests (e.g., `kubectl-load`) targeting a staging cluster to validate that critical workloads remain unaffected while noisy tenants receive 429s gracefully and retry with exponential back-off.

---

### Q: A production EKS cluster's pods are stuck in `Terminating` state indefinitely after a node is drained — finalizers are present, but the controllers responsible for them appear healthy. How do you diagnose and resolve this?

**Key diagnosis steps:**

1. **Identify the blocking finalizers:** `kubectl get pod <name> -o jsonpath='{.metadata.finalizers}'` — common culprits are `foregroundDeletion`, service-mesh sidecar finalizers, or custom operator finalizers.
2. **Check controller logs:** If a custom controller owns the finalizer, inspect its logs for reconciliation errors — it may be failing silently (rate-limited, panicking, or unable to reach a dependency like a database or external API).
3. **Verify the controller's RBAC and IRSA:** A controller unable to PATCH the pod to remove its finalizer due to an expired IRSA token or missing RBAC permission will stall indefinitely without obvious errors.
4. **Look for a deletion timestamp loop:** Confirm `metadata.deletionTimestamp` is set. If the owning controller has itself been deleted or is not watching the right namespace, it will never fire the finalizer cleanup path.
5. **Service mesh angle:** Istio's `istio-proxy` sidecar can delay termination if it shuts down before the application container finishes; check `preStop` hooks and `EXIT_ON_ZERO_ACTIVE_CONNECTIONS` settings.
6. **Resolution:** Fix the root cause (controller bug, IRSA refresh, RBAC grant). As a last resort for non-critical pods, manually remove the finalizer with `kubectl patch pod <name> -p '{"metadata":{"finalizers":[]}}' --type=merge` — but document this as a workaround, not a fix.
7. **Prevention:** Enforce controller readiness probes, set a `terminationGracePeriodSeconds` appropriate to workload SLA, and add an alerting rule on pods with `deletionTimestamp` older than 10 minutes.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes custom resource definition (CRD) lifecycle safety — ensuring CRD upgrades, schema changes, and removals never break running operators or dependent workloads at scale?

**Key points an interviewer wants to hear:**

- **Version multi-tenancy in CRDs:** Always define at least two served versions (`v1alpha1` → `v1`) with a `conversion webhook` backed by a stable deployment, so operators pinned to older versions continue to work during the transition period.
- **Structural schema enforcement:** Require `spec.validation.openAPIV3Schema` on all CRDs via a Kyverno/Gatekeeper policy; this catches breaking field removals at admission time and enables server-side apply conflict detection.
- **CRD upgrade pipeline:** Treat CRD manifests as versioned artifacts in GitOps. Gate CRD schema changes behind a PR review that includes a compatibility matrix, and run `crd-diff` tooling (e.g., `kube-openapi` diff or `kubeconform`) in CI to flag breaking changes.
- **Storage version migration:** When promoting a new storage version, run the `StorageVersionMigrator` or a custom migration Job before marking the old version as not-stored, preventing stale objects that cannot be decoded after the old schema is removed.
- **Operator coordination:** Require operators to declare their minimum CRD version in their Helm chart `values.yaml`; a platform admission webhook rejects operator installs that require a CRD version not yet served by the cluster.
- **Removal policy:** Enforce a deprecation window (e.g., two cluster upgrade cycles) before removing a served version. Announce via a platform changelog and use `kubectl.kubernetes.io/last-applied-configuration` audits to verify no active objects use the deprecated version.
- **Multi-cluster rollout:** Promote CRD changes through dev → staging → production clusters via GitOps promotion gates, using health checks that confirm all existing CRs are successfully converted before proceeding.

---

### Q: Behavioral — Your organization's security team issues an emergency mandate requiring all EKS workloads to enforce mutual TLS (mTLS) between services within 30 days, but most development teams have no service-mesh experience and you have 40 microservices across three clusters. How do you lead this initiative?

**Key points an interviewer wants to hear:**

- **Start with an inventory and risk triage:** Within the first 48 hours, catalog all 40 services by sensitivity (data classification, internet-facing vs. internal), traffic patterns, and existing TLS posture. This lets you sequence rollout by risk and complexity rather than alphabetically.
- **Choose and standardize the mechanism centrally:** Decide on a single approach (e.g., Istio with `PeerAuthentication` in `PERMISSIVE` mode moving to `STRICT`, or AWS App Mesh with mTLS via ACM Private CA) rather than letting teams pick their own — standardization is what makes the 30-day window achievable.
- **Platform team owns the mesh layer:** Frame it to dev teams as infrastructure they consume, not something they implement. The platform team installs the service mesh via GitOps, injects sidecars via namespace labels, and issues certificates — teams do not write TLS code.
- **Phased rollout with observability gates:** Week 1–2: `PERMISSIVE` mode everywhere with mesh telemetry showing plaintext vs. mTLS traffic ratios per service. Week 3–4: flip services to `STRICT` namespace-by-namespace once their metrics confirm all inbound traffic is already mTLS. This avoids a big-bang cutover.
- **Automate compliance verification:** Write a Kyverno or OPA policy that checks for a compliant `PeerAuthentication` object in every namespace, and surface a compliance dashboard to the security team so they have live visibility rather than point-in-time attestations.
- **Manage exceptions formally:** Establish a waiver process for services with legitimate blockers (legacy protocols, vendor constraints) with a named owner and hard expiry date, preventing the exception list from becoming permanent.
- **Communicate and support:** Run office hours, provide a migration runbook, and assign a


---

## 🗓️ Added 2026-12-14 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-14 05:26 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes vertical scaling — ensuring VPA recommendations are acted on safely without causing cascading restarts or over-provisioning in production?

**Model Answer:**

- **VPA in Recommendation-only mode first:** Deploy VPA with `updateMode: "Off"` initially to harvest `LowerBound`, `Target`, and `UpperBound` recommendations without triggering pod evictions, feeding data into your rightsizing pipeline or Grafana dashboards.
- **Staged update modes:** Graduate to `updateMode: "Initial"` for stateless workloads (applies on pod creation only, no live evictions) before considering `"Auto"` for non-critical workloads, keeping `"Auto"` away from StatefulSets and latency-sensitive services entirely.
- **HPA + VPA coexistence guard:** Never let VPA control CPU on the same resource dimension as HPA — configure VPA to manage only memory, or use custom/external metrics for HPA, to prevent the two controllers fighting each other and causing thrash.
- **PodDisruptionBudgets as a safety net:** Ensure every production Deployment has a PDB so VPA-driven evictions cannot take down more replicas than tolerable; VPA respects PDBs during `"Auto"` mode evictions.
- **Admission webhook ordering:** VPA's mutating webhook must run before other mutating webhooks that set resource limits; validate webhook ordering in your MutatingWebhookConfiguration chain after every add-on upgrade.
- **Cap recommendations with `resourcePolicy`:** Set `minAllowed` and `maxAllowed` per container in the VPA spec to prevent wild outlier recommendations (e.g., a memory spike during a load test inflating the recommendation permanently).
- **Golden signal alerting on VPA churn:** Alert on abnormally high pod restart rates correlated with VPA activity using CloudWatch Container Insights or Prometheus; auto-pause VPA `"Auto"` mode if restart rate exceeds threshold.
- **Multi-day history window:** Ensure the VPA Recommender's `--history-length` covers at least 7–14 days to smooth weekend/weekday traffic patterns; back this with Metrics Server retention or Prometheus long-term storage (Thanos/Cortex).

---

### Q: A production EKS cluster's pods are intermittently crashing with `OOMKilled` even though memory limits appear generous — profiling shows the application memory is well within limits. What is your systematic diagnosis approach?

**Model Answer:**

The first distinction to make is between cgroup memory limit OOM kills and kernel-level OOM kills — check `kubectl describe pod` exit code (`137`) and `dmesg`/node journal (`oom_reaper`) to confirm it is a cgroup-enforced kill, not a node-level memory pressure event.

**Likely culprits and checks:**
- **JVM/runtime off-heap memory:** JVM processes (and Go, .NET, Rust runtimes) allocate memory outside the heap — thread stacks, metaspace, direct buffers, JNI, and mapped files all count against the cgroup limit but are invisible to heap profilers. Confirm with `cat /sys/fs/cgroup/memory/memory.usage_in_bytes` from inside the container.
- **Shared memory and tmpfs:** `/dev/shm` is backed by memory; large shared memory allocations (e.g., PyTorch multiprocessing) or oversized `emptyDir` with `medium: Memory` count toward the container's memory limit.
- **Page cache eviction timing:** The kernel may not evict page cache quickly enough under sudden allocation bursts; `memory.stat` within the cgroup will show `cache` values — high cache can mask true headroom.
- **Multi-container pods:** Confirm whether the OOMKilled container is the app or a sidecar (e.g., Envoy proxy, Fluent Bit) — sidecars share the pod's cgroup hierarchy but have their own limits; a sidecar OOM kills only that container but can cause the app to restart if `restartPolicy` cascades.
- **Limit vs. request skew with memory overcommit:** If limits are set but requests are very low, the node scheduler may place too many pods on one node — use `kubectl top nodes` and `kubectl describe node` to check `Allocatable` vs. actual consumption.
- **Resolution path:** Increase limits incrementally with VPA recommendations, instrument JVM with `-XX:MaxRAMPercentage`, set explicit metaspace caps, and add `memory.usage_in_bytes` as a CloudWatch custom metric via the Container Insights daemonset for proactive alerting before the kill.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes RBAC hygiene at scale — ensuring least-privilege access is maintained as teams and service accounts proliferate across namespaces?

**Model Answer:**

- **RBAC-as-code with GitOps:** Manage all `Role`, `ClusterRole`, `RoleBinding`, and `ClusterRoleBinding` objects through Git (Flux/ArgoCD); no human applies RBAC changes directly to the cluster, and PR reviews serve as the access-control gate.
- **Namespace-scoped roles over cluster-scoped by default:** Teams should receive `Role` + `RoleBinding` scoped to their namespace; `ClusterRole` grants require an explicit, documented exception reviewed by the platform team — enforced via OPA/Gatekeeper policy denying unapproved `ClusterRoleBinding` subjects.
- **Service account proliferation control:** Each workload gets its own dedicated `ServiceAccount`; the default service account has `automountServiceAccountToken: false` enforced cluster-wide via admission policy, preventing accidental token exposure.
- **Regular access reviews with `kubectl-who-can` / `rbac-tool`:** Run scheduled CI jobs using `kubectl-who-can` or `rakkess` to enumerate effective permissions per namespace; diff output against an approved baseline and alert on drift.
- **Prohibit wildcard verbs and resources:** Gatekeeper policy rejects any `Role` or `ClusterRole` containing `verbs: ["*"]` or `resources: ["*"]` without a platform-team override annotation — catches overly broad grants at admission time.
- **Audit log–driven anomaly detection:** Stream control plane audit logs to CloudWatch/SIEM; alert on `ClusterRoleBinding` creation events, privilege escalation verbs (`escalate`, `bind`, `impersonate`), and access to `secrets` resources outside expected service accounts.
- **IRSA as the identity primitive for AWS access:** Keep AWS IAM permissions out of RBAC entirely — use IRSA so Kubernetes RBAC and AWS IAM policies are audited independently, with IRSA trust policies scoped to specific namespace + service account pairs.
- **Periodic automated cleanup:** Use a CI job to detect `RoleBindings` referencing deleted subjects (users/groups/service accounts that no longer exist) and open auto-PRs to remove them, preventing ghost permissions from accumulating.

---

### Q: Behavioral — Your organization's EKS platform team is asked to establish a formal capacity planning process for a fleet of 12 shared EKS clusters serving 200 microservices. How do you approach it?

**Model Answer:**

I start by separating capacity planning into two concerns: **node-level compute capacity** and **Kubernetes control plane scaling limits** (API server request rate, etcd size, object count), since both can become bottlenecks independently.

**For compute capacity:**
- Pull 90-day CPU and memory utilization trends per namespace from CloudWatch Container Insights or Prometheus/Thanos, broken down by p50/p95/p99 to avoid being misled by spike-driven averages.
- Establish a per-cluster "headroom target" — typically 20–30% free allocatable capacity at all times — and alert when rolling 7-day utilization trends project a breach within 30 days.
- Work with product teams to gather quarterly roadmap signals (new services, traffic growth estimates, batch job expansion) and translate these into node group sizing changes or Karpenter NodePool adjustments, committed as Terraform changes in a planning sprint.

**For control plane limits:**
- Track API request rate (from audit logs), etcd DB size (via CloudWatch EKS control plane metrics), and object counts (`kubectl get --all-namespaces` row counts for Pods, ConfigMaps, Secrets, CRDs) monthly; EKS managed control plane scales transparently but has


---

## 🗓️ Added 2026-12-15 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-15 11:49 -->

### Q: A production EKS cluster's AWS Load Balancer Controller is successfully provisioning Network Load Balancers, but target pods are intermittently receiving traffic even when they are not yet ready — health checks are passing prematurely. How do you systematically diagnose and resolve this?

**Key diagnostic steps and resolution:**

- **Readiness probe misconfiguration**: Verify that all pods behind the NLB-backed Service have correctly tuned `readinessProbe` settings (initial delay, period, failure threshold). The NLB health check and the pod readiness gate must both succeed before traffic is sent.
- **targetGroupBinding and readiness gates**: When using the AWS Load Balancer Controller, enable `pod readiness gates` (`elbv2.k8s.aws/pod-readiness-gate-inject: enabled` on the namespace). This injects a `PodReadinessGate` condition that blocks the pod from receiving NLB traffic until the target group registration health check passes — without it, kube-proxy begins routing immediately after the pod becomes Ready at the Kubernetes layer, before NLB registers the target.
- **NLB health check timing gap**: NLB performs its own TCP/HTTP health checks on a configurable interval (default 10 s, threshold 3). Until those pass, the target is "initial" state, but Kubernetes has already marked the endpoint active. Align the readiness gate so the pod isn't marked Ready until after NLB reports healthy.
- **`externalTrafficPolicy: Local` drain issues**: If set to `Local`, traffic only reaches nodes where a pod is running. During rolling deploys, the old pod may be terminating while the new pod hasn't passed NLB health checks — combine with `preStop` sleep and proper `terminationGracePeriodSeconds` to cover the gap.
- **Deregistration delay**: Set the NLB target group deregistration delay (annotation `service.beta.kubernetes.io/aws-load-balancer-target-group-attributes: deregistration_delay.timeout_seconds=30`) to ensure in-flight connections complete before a terminating pod is removed.
- **Resolution**: Enable pod readiness gates cluster-wide, align NLB health check intervals with application startup time, set an appropriate `preStop` hook, and validate with `kubectl get pods -o wide` checking `READINESS GATES` column during rolling updates.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node affinity, taints, and tolerations at scale — ensuring teams don't accidentally schedule latency-sensitive workloads on batch nodes and batch workloads don't consume reserved capacity?

**Strategy:**

- **Node group taxonomy via taints**: Define a standard taint taxonomy enforced at the Karpenter `NodeClass`/`NodePool` or managed node group level (e.g., `workload-class=batch:NoSchedule`, `workload-class=latency-sensitive:NoSchedule`, `workload-class=general:NoSchedule`). Nodes are always launched with the appropriate taint; workloads without the matching toleration cannot land there.
- **Toleration governance via OPA/Gatekeeper or Kyverno**: Enforce policies that restrict which teams/namespaces may declare specific tolerations. For example, only namespaces labeled `tier=batch` may add `workload-class=batch` tolerations. This prevents teams from casually tolerating reserved node pools.
- **Required node affinity via admission policy**: For latency-sensitive workloads, require a `requiredDuringSchedulingIgnoredDuringExecution` node affinity rule pointing to a node label (e.g., `workload-class=latency-sensitive`) — enforced via a mutating webhook that injects the affinity if the workload carries a team-defined annotation (`scheduling.platform/tier: latency-sensitive`).
- **Karpenter NodePool consolidation boundaries**: Use separate Karpenter `NodePool` resources with `taints` and `limits` (CPU/memory caps per pool) so batch pools cannot consume unbounded resources and latency-sensitive pools maintain a minimum floor via `disruption.consolidateAfter: Never` or appropriate budgets.
- **Cost accountability**: Tag node groups with `WorkloadClass` and use AWS Cost Explorer tag-based allocation so teams bear the cost of their reserved capacity tier.
- **GitOps catalog**: Publish a Helm library chart with pre-configured scheduling presets (`batch`, `latency-sensitive`, `general`). Teams select a preset; the chart renders correct tolerations, affinities, and `priorityClassName` — reducing misconfiguration surface area.

---

### Q: Behavioral — Your organization's EKS platform team has just experienced a significant security incident where a compromised pod exfiltrated AWS credentials by querying the EC2 instance metadata service (IMDSv1) on the node. How did you lead the remediation and what architectural changes did you make to prevent recurrence?

**Strong answer structure:**

- **Immediate containment**: Isolated the affected node group by cordoning and draining nodes, rotated the IAM instance profile credentials (by replacing the instance profile or cycling the node), and revoked any external resources the exfiltrated credentials may have touched.
- **Root cause**: IMDSv1 allows unauthenticated HTTP GET to `169.254.169.254` without a session token, and the pod had access because no network-level block existed and the node used IMDSv1.
- **IMDSv2 enforcement**: Updated all launch templates to set `HttpTokens: required` (IMDSv2-only) and `HttpPutResponseHopLimit: 1` — the hop limit of 1 prevents pods from reaching IMDS because the TTL is exhausted before the packet reaches the host network namespace from a pod network namespace.
- **IRSA migration**: Audited all workloads using node-level IAM roles for AWS API access and migrated them to IRSA (IAM Roles for Service Accounts), so each pod carries scoped, time-limited credentials rather than sharing the node role.
- **Network policy block**: Added a `NetworkPolicy` (or VPC security group rule) blocking egress from pods to `169.254.169.254/32` as a defense-in-depth layer, enforced via Kyverno policy requiring the block in all namespaces.
- **Detection going forward**: Enabled VPC Flow Logs filtered for traffic to `169.254.254.254`, created a CloudWatch alarm and GuardDuty finding rule (`UnauthorizedAccess:EC2/MetadataService`) to alert on future IMDS access attempts from unexpected sources.
- **Process change**: Added IMDSv2 enforcement and hop-limit validation to the platform's Terraform module for EKS node groups and made it a required control in the security review checklist for new clusters.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes disruption budgets (PodDisruptionBudgets) at scale — ensuring platform-driven voluntary disruptions like node upgrades and Karpenter consolidation never violate application availability contracts?

**Strategy:**

- **PDB as a first-class platform contract**: Require every Deployment/StatefulSet with more than one replica to declare a `PodDisruptionBudget` as a condition of namespace provisioning. Enforce this via a Kyverno `ClusterPolicy` that validates PDB existence at admission time (using a background scan for existing workloads and a validating webhook for new ones).
- **Minimum sensible defaults**: For teams that don't specify a PDB, inject a default via a mutating webhook: `maxUnavailable: 1` for Deployments and `minAvailable: 1` for StatefulSets. Teams may override with stricter policies; the platform prevents looser-than-default or missing PDBs.
- **Karpenter disruption budget alignment**: Configure Karpenter `NodePool` disruption budgets (`disruption.budgets`) in the NodePool spec to cap the number of nodes being consolidated simultaneously. This provides a cluster-level governor so a large consolidation wave doesn't trigger mass evictions that overwhelm application PDBs.
- **Rolling upgrade sequencing**: During cluster upgrades (managed node group rolling updates or Karpenter node replacement), use `kubectl drain --pod-eviction-timeout` with retry loops and monitor `kubectl get pdb -A` for `ALLOWED DISRUPTIONS: 0` signals. Automate this in the upgrade pipeline to pause drain if PDB budget is exhausted and retry after the application scales back up.
- **


---

## 🗓️ Added 2026-12-16 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-16 07:17 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod disruption and graceful shutdown guarantees — ensuring zero data loss during rolling deployments, node drains, and spot interruptions at scale?

**Model Answer:**

Graceful shutdown must be enforced at multiple layers simultaneously:

- **`terminationGracePeriodSeconds`** must be set generously enough to cover the longest in-flight request or transaction; pair this with a `preStop` hook (usually a short `sleep`) to absorb the race between the pod being removed from `Endpoints` and the load balancer propagating that removal.
- **`PodDisruptionBudgets`** must enforce a `minAvailable` or `maxUnavailable` that reflects actual availability requirements, and GitOps pipelines must validate PDB presence before workload promotion.
- For **Spot interruptions**, use the AWS Node Termination Handler (NTH) or Karpenter's native interruption handling to cordon and drain nodes within the 2-minute notice window; pair with Karpenter's `terminationGracePeriod` on `NodePool` to cap drain time.
- **`lifecycle.preStop`** combined with connection draining on the ALB/NLB (deregistration delay tuned to match the app's shutdown time) prevents in-flight requests from being dropped.
- Stateful workloads additionally require that application code explicitly flushes state (e.g., Kafka consumer `commitSync`, DB transaction rollback) inside the SIGTERM handler before the process exits.
- Enforce these requirements via OPA/Gatekeeper or Kyverno policies that reject Deployments missing a `preStop` hook or lacking a matching PDB.
- Chaos engineering (e.g., periodic forced node drains in staging with Chaos Mesh or AWS FIS) validates the full shutdown path regularly.

---

### Q: A production EKS cluster's pods are failing AWS API calls with `RequestExpired` errors, but system clocks on worker nodes appear synchronized — what is your structured diagnostic and remediation approach?

**Model Answer:**

`RequestExpired` from AWS APIs means the request timestamp is outside the ±5-minute skew window. Even if `timedatectl` shows NTP sync on the node, the issue may be elsewhere:

1. **Container-level clock skew**: The pod's clock derives from the node kernel; if the node was hibernated or live-migrated (rare in EC2 but can occur with certain AMIs), the system clock may have drifted between NTP sync cycles — check `chronyc tracking` or `ntpstat` on the node directly.
2. **IRSA token timestamp**: Verify whether the error originates from token expiry rather than clock skew — check `aws sts get-caller-identity` manually from inside the pod with the mounted token; a JWT decode of the projected token reveals `exp` and `iat`.
3. **STS regional endpoint**: If pods call the global STS endpoint (`sts.amazonaws.com`) across regions, latency can cause apparent skew — enforce regional STS endpoints via `AWS_STS_REGIONAL_ENDPOINTS=regional` environment variable.
4. **NTP source reachability**: EC2 instances should use the Amazon Time Sync Service (`169.254.169.123`); if a custom AMI or restrictive security group blocks UDP 123, chrony falls back to a stale source — verify with `chronyc sources`.
5. **Remediation**: Restart `chronyd`/`ntpd` on affected nodes, force an immediate sync (`chronyc makestep`), and add a node health check in Karpenter or a DaemonSet-based monitor that alerts when drift exceeds 30 seconds.
6. **Prevention**: Bake NTP validation into the node AMI bootstrap script and enforce the Amazon Time Sync Service in launch templates; add a CloudWatch alarm on EC2's `ClockErrorBound` metric where available.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes observability standards — ensuring every workload exposes structured metrics, traces, and logs in a consistent, actionable way across dozens of teams?

**Model Answer:**

Observability must be a platform contract, not a team convention:

- **Metrics**: Deploy the AWS Distro for OpenTelemetry (ADOT) Operator cluster-wide; require all workloads to expose a `/metrics` Prometheus endpoint on a known port, enforced via a Kyverno policy that rejects Deployments missing the `prometheus.io/scrape: "true"` annotation and the matching `containerPort`.
- **Traces**: Mandate OTLP trace export via a sidecar or in-process SDK to a central ADOT Collector DaemonSet that fans out to AWS X-Ray and/or a managed Jaeger backend; enforce trace context propagation (W3C TraceContext headers) through API gateway and service mesh policies.
- **Logs**: Require structured JSON logging to stdout/stderr (enforced by linting Dockerfiles and failing CI if the entrypoint writes unstructured text); a Fluent Bit DaemonSet ships logs to CloudWatch Logs with consistent field enrichment (cluster, namespace, pod, app version).
- **Golden signals dashboards**: Provide a Grafana dashboard template (Kubernetes ConfigMap) that every team inherits via GitOps; teams extend but cannot remove the standard panels covering error rate, latency p50/p99, saturation, and traffic.
- **SLO enforcement**: Use Pyrra or Sloth to generate Prometheus alerting rules from SLO definitions stored in Git; PR reviews gate SLO changes, ensuring teams cannot silently lower availability targets.
- **Cardinality governance**: Enforce label cardinality limits via ADOT Collector's `filter` processor; a weekly Athena query over CloudWatch Metrics Insights identifies namespaces exceeding cardinality budgets.
- **Maturity gate**: Include an observability checklist in the team onboarding pipeline — services that fail the checklist cannot be promoted to production namespaces.

---

### Q: Behavioral — Your organization's EKS platform team is blamed after a downstream application team deploys a misconfigured workload that exhausts cluster node capacity, causing cascading failures across unrelated tenants. How do you lead the response and prevent recurrence?

**Model Answer:**

**Immediate response**: Convene a blameless incident call; isolate the offending namespace by applying a `ResourceQuota` cap and `LimitRange` via kubectl immediately, then work with the application team to scale down or right-size their workload to restore capacity for affected tenants. Communicate a clear timeline to impacted teams throughout.

**Root cause**: The post-incident review should trace the failure to a gap in admission control — no ResourceQuota existed on the namespace, and there was no capacity reservation or fairness mechanism preventing one team from consuming the shared resource pool.

**Structural remediation**:
- **Mandatory ResourceQuota and LimitRange**: All new namespaces must be bootstrapped with both via the GitOps onboarding pipeline; Kyverno or Gatekeeper blocks namespace creation without them.
- **Namespace-scoped ResourceQuotas scoped to real baselines**: Quotas are derived from capacity planning data, not set arbitrarily large; teams must submit a formal resource request to increase quota (reviewed by the platform team).
- **Karpenter NodePool isolation**: High-risk or burst workloads are directed to a dedicated NodePool via `nodeClassRef` and taints, preventing blast radius from reaching general-purpose nodes.
- **Capacity alerting**: CloudWatch alarms on cluster-wide allocatable CPU/memory at 70% threshold trigger early platform team review before saturation.
- **Platform SLA clarification**: Publish a clear platform responsibility model — the platform team owns the control plane and admission guardrails, but application teams own their workload resource declarations; this organizational clarity prevents future blame misattribution.
- **Behavioral outcome**: The incident is documented as a shared learning; the application team is not blamed, but becomes a co-owner of the new quota review process, turning a failure into a governance improvement.


---

## 🗓️ Added 2026-12-16 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-16 22:30 -->

### Q: A production EKS cluster's pods are successfully scheduled and running, but intermittently losing connectivity to the Kubernetes API server mid-request — clients see `connection reset by peer` or `EOF` errors, and the control plane health endpoint returns healthy. How do you diagnose and resolve this?

**Model Answer:**

This pattern — healthy control plane but intermittent mid-connection drops — almost always points to the **NLB in front of the EKS API server**, the **kube-apiserver pod restarts**, or **kernel-level TCP connection tracking exhaustion** on worker nodes.

**Diagnosis steps:**

- Check CloudWatch Container Insights and EKS control plane logs (`kube-apiserver` audit logs) for `connection refused`, `context canceled`, or pod restart events on the managed control plane side.
- Inspect the EKS-managed NLB: NLBs with idle timeout mismatches will silently drop established TCP connections after 350 seconds; long-lived `kubectl exec`, `watch`, or webhook calls are most affected.
- On worker nodes, run `conntrack -S` and check `/proc/sys/net/netfilter/nf_conntrack_count` vs `nf_conntrack_max`. Conntrack table exhaustion causes the kernel to silently drop packets on existing connections.
- Review VPC Flow Logs for RST packets originating from the ENI attached to the NLB target, which would confirm NLB-side drops rather than application-side drops.

**Remediation:**

- For conntrack exhaustion: increase `nf_conntrack_max` via a DaemonSet-applied sysctl or use a custom AMI; also consider enabling `--disable-conntrack-invalid` on kube-proxy.
- For NLB idle timeout: configure long-lived clients (e.g., controllers, CI agents) to use keep-alives and reconnect logic; consider enabling `TCP keepalive` at the OS level (`net.ipv4.tcp_keepalive_time`).
- If kube-apiserver pods are restarting due to control plane scaling events, spread load with client-side retry/backoff and ensure in-cluster clients use leader election to avoid thundering-herd reconnects.
- Implement CloudWatch alarms on the `APIServer.RequestCount` and custom conntrack metrics via a Node Exporter DaemonSet so this is caught before it becomes an outage.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes init container and sidecar container lifecycle safety at scale — ensuring dependency ordering, resource accounting, and graceful shutdown are correct across hundreds of teams?

**Model Answer:**

Init containers and sidecars introduce subtle correctness and resource accounting bugs that surface under load or during upgrades, so the platform must enforce standards proactively.

**Dependency ordering and correctness:**
- Enforce via OPA/Gatekeeper or Kyverno policies that init containers for dependency checks (e.g., DB readiness, secret availability) use `waitForIt`-style probes rather than hard sleeps, and have explicit `failureThreshold` defined.
- For native sidecar containers (Kubernetes 1.29+ `restartPolicy: Always` on init containers), publish platform-wide guidance and migrate teams systematically, as native sidecars solve the Job completion deadlock problem where Istio/Envoy sidecars previously prevented Job pods from exiting.

**Resource accounting:**
- Educate teams that init container resources are **not** additive but are `max(initContainers, sum(containers))` for scheduling; a misconfigured heavy init container can cause unexpected `Pending` states even though running containers would fit.
- Admission webhooks should warn or block when init container resource requests exceed a threshold relative to main container requests without a documented justification annotation.

**Graceful shutdown and sidecar ordering:**
- The historical problem: sidecars (e.g., Envoy) terminate before the main container finishes, cutting off in-flight requests. Enforce `preStop` hooks with appropriate sleep durations on sidecar containers and validate these are present via policy.
- For service mesh sidecars specifically, configure `terminationDrainDuration` at the mesh level and ensure pods have `terminationGracePeriodSeconds` set higher than the drain window.

**Governance and visibility:**
- Include init container and sidecar resource usage in cost attribution dashboards (Kubecost or OpenCost), since init container CPU bursts show up in node utilization but not in per-workload metrics without custom instrumentation.
- Provide a curated sidecar catalog (log shippers, secret injectors, proxies) with pre-validated lifecycle configurations that teams consume rather than build themselves.

---

### Q: Behavioral — Your organization's EKS platform team has just completed a major Kubernetes version upgrade across a 40-cluster fleet, and three days later a critical internal service team reports a 15% latency regression they attribute to the upgrade. How do you handle this?

**Model Answer:**

**Immediate response:**
- Acknowledge the report quickly and assign a named incident owner from the platform team; avoid being defensive — the team's experience is real even if root cause is unclear.
- Ask the service team to share latency percentile data (p50/p99/p999), time of regression onset, and whether it correlates precisely with the upgrade window or appeared gradually — this immediately narrows the hypothesis space.

**Technical investigation:**
- Compare Kubernetes changelogs between versions for anything affecting the data plane: CNI behavior changes, kube-proxy iptables/IPVS mode changes, default resource limit changes, or scheduler scoring algorithm updates that could shift pod placement.
- Check if the regression correlates with pod rescheduling onto different node types (Karpenter provisioner changes during upgrade), new node AMIs with different kernel TCP stack settings, or CoreDNS version bumps that changed caching behavior.
- Review VPC CNI and kube-proxy changelogs separately — EKS add-on upgrades often accompany cluster upgrades and are a common overlooked cause.

**Accountability and communication:**
- If the platform team's upgrade caused the regression (e.g., a default flag change), own it fully, provide a rollback or mitigation path, and offer engineering support to the affected team.
- If root cause is ambiguous or multi-causal, establish a joint war room with the service team rather than trading tickets — shared investigation builds trust and usually resolves faster.

**Prevention:**
- Formalize a post-upgrade canary period (72 hours minimum) with explicit SLO monitoring for affected services, and require service teams to sign off on a lightweight "latency baseline" before the upgrade window closes.
- Document the regression and its resolution in the platform's upgrade runbook as a known risk pattern for future major version upgrades.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes webhook (MutatingWebhookConfiguration and ValidatingWebhookConfiguration) operational safety — ensuring webhooks don't become a single point of failure for the entire cluster?

**Model Answer:**

Webhooks are one of the highest-risk cluster-wide failure modes: a misconfigured or unavailable webhook with `failurePolicy: Fail` can prevent **all** pod scheduling across the cluster, including platform-critical components.

**Failure policy governance:**
- Enforce via a meta-admission policy (a lightweight always-on validating webhook or OPA policy on webhook object creation itself) that blocks any webhook registration with `failurePolicy: Fail` unless the webhook's `namespaceSelector` explicitly excludes `kube-system` and the platform's own tooling namespaces.
- Require all tenant-registered webhooks to use `failurePolicy: Ignore` by default, with `Fail` allowed only after a formal review and risk sign-off.

**Availability and performance:**
- Require webhook backends to run with a minimum of 2 replicas, PodAntiAffinity across zones, and a `PodDisruptionBudget` of `minAvailable: 1`.
- Set `timeoutSeconds` conservatively (3-5 seconds maximum) on all webhooks; the default of 10 seconds means a slow webhook can delay pod admission queue-wide.
- Webhooks must be deployed on nodes with a taint/toleration that makes them immune to workload-driven eviction (e.g., platform node group with high priority class).

**Scoping and blast radius:**
- Enforce narrow `objectSelector` and `namespaceSelector` on every webhook — a webhook intended for one team's namespace must not match cluster-wide resources.
- Regularly audit `kubectl get


---

## 🗓️ Added 2026-12-17 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-17 19:30 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes resource quota and LimitRange policies at scale — ensuring teams cannot starve shared infrastructure while still allowing burst capacity?

**Key points an interviewer wants to hear:**

- **Namespace-scoped ResourceQuota** objects cap aggregate CPU, memory, object counts (Pods, Services, PVCs, Secrets) per team namespace; quotas are provisioned by the platform team as part of tenant onboarding and stored in Git, applied via GitOps.
- **LimitRange** objects set default requests/limits and min/max bounds per container so that teams that omit resource fields still land within safe defaults; this closes the "no-request = best-effort → OOM" gap.
- **Tiered quota profiles** (small / medium / large tenant) reduce per-team negotiation overhead while still allowing a formal quota-increase request process backed by capacity data.
- Use **Karpenter NodePool `limits`** to cap total vCPU/memory the provisioner can allocate per pool, preventing a single team from accidentally triggering unbounded scale-out.
- Monitor quota utilization with **`kube-state-metrics` → Prometheus** (`kube_resourcequota_used / kube_resourcequota_hard`); alert when utilization exceeds 80% so teams can request increases before hitting walls.
- For burst scenarios, consider **`ResourceQuota` with `scopeSelector: priorityClass=burst`** to allow temporary over-quota for time-boxed jobs without raising the baseline limit.
- Enforce via **MutatingWebhook** that rejects namespace creation without an associated ResourceQuota and LimitRange, making policy a hard onboarding gate rather than a soft recommendation.

---

### Q: A production EKS cluster's AWS Load Balancer Controller suddenly stops reconciling Ingress objects — existing ALBs continue to serve traffic, but new Ingresses remain in a pending state with no ALB provisioned. How do you diagnose and resolve this?

**Diagnosis steps:**

1. **Controller pod health** — `kubectl logs -n kube-system deployment/aws-load-balancer-controller`; look for `leader election lost`, webhook errors, or AWS API throttling (`RequestLimitExceeded`).
2. **IRSA permissions** — verify the controller's service account still has the correct IAM role annotation and that the role's policy includes all required `elasticloadbalancing:*`, `ec2:Describe*`, and `wafv2:*` actions; role detachment after a Terraform run is a common cause.
3. **Webhook availability** — the controller registers a `ValidatingWebhookConfiguration`; if the controller pod is unhealthy, the webhook call times out and Ingress admission is blocked. Check `kubectl get validatingwebhookconfigurations` and ensure `failurePolicy` is not `Fail` while the controller is down.
4. **Resource version conflicts** — high churn on Ingress objects can exhaust the controller's work queue; look for repeated `conflict` errors indicating another controller (e.g., legacy in-tree ingress) is also reconciling.
5. **Subnet tags** — confirm subnets still carry `kubernetes.io/role/elb=1`; tag removal (e.g., after a VPC module upgrade) prevents ALB subnet discovery silently.

**Resolution:**
- Restore IRSA role binding or IAM policy if stripped; restart the controller deployment.
- If webhook is blocking, temporarily patch `failurePolicy: Ignore` to unblock admission, then fix the controller.
- Pin the controller to a dedicated node group with `priorityClassName: system-cluster-critical` to prevent eviction under pressure.
- Add CloudWatch alarms on `elasticloadbalancing` API error rates and controller-pod restarts to catch recurrence early.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes graceful node shutdown and instance interruption handling — ensuring pods on spot or on-demand nodes drain safely before the underlying EC2 instance terminates?

**Key points an interviewer wants to hear:**

- **Karpenter's native interruption handling** (via SQS + EventBridge) reacts to EC2 Spot interruption notices, instance rebalance recommendations, and scheduled maintenance events; it cordons and drains the node up to 2 minutes before termination, which should be the first-line mechanism for Karpenter-managed clusters.
- For **Cluster Autoscaler** or self-managed node groups, deploy **AWS Node Termination Handler (NTH)** in Queue Processor mode; it subscribes to the same EventBridge → SQS pipeline and issues `kubectl drain` before the instance is reclaimed.
- Configure **`terminationGracePeriodSeconds`** on pods to match actual shutdown time (pre-stop hooks + in-flight request draining); default 30 s is frequently too short for stateful or long-connection workloads.
- Use **`preStop` lifecycle hooks** (e.g., `sleep 5`) to introduce a delay between SIGTERM and process exit, giving kube-proxy and Envoy time to remove the pod from endpoint slices before connections are dropped.
- Set `podDisruptionBudgets` on all critical workloads so drain operations respect minimum availability during node termination events.
- For batch/ML jobs, annotate pods with **`karpenter.sh/do-not-disrupt: "true"`** (or NTH's equivalent annotation) to prevent drain for the duration of a critical computation window; pair with Spot diversification across instance families and AZs to reduce interruption probability.
- Validate the full chain in **staging** using EC2's `terminate-instances` and Spot interruption simulation (`aws ec2 send-spot-instance-interruptions`) to confirm drain completes within the 2-minute window.

---

### Q: Behavioral — Your EKS platform team delivers infrastructure reliably, but application teams consistently complain that the platform is a "black box" — they can't understand why their pods are pending, why costs are high, or why deployments fail. How do you close this transparency gap?

**Key points an interviewer wants to hear:**

- **Self-service observability portal** — expose a curated Grafana dashboard per namespace showing pod status, HPA/VPA recommendations, quota utilization, and recent events; teams get signal without needing cluster access.
- **Structured admission rejection messages** — rewrite OPA/Kyverno `deny` messages to include the exact policy violated, the offending field value, and a documentation link, so teams understand why a deployment was rejected rather than seeing a generic webhook error.
- **Cost transparency** — integrate Kubecost (or OpenCost) with namespace-level chargeback reports delivered weekly to team leads; teams that can see their spend are far more receptive to rightsizing conversations.
- **Pending pod explainer** — build or adopt a tool (e.g., `kubectl-node-debug`, custom controller) that annotates Pending pods with a human-readable reason (insufficient CPU, no matching node, quota exceeded) surfaced in the team's deployment pipeline or Slack.
- **Platform changelog and SLO dashboard** — publish a public (internal) status page showing control-plane API latency, admission webhook p99 latency, and cluster autoscaler lag; teams stop blaming the platform for self-inflicted issues when they can see platform health in real time.
- **Office hours and runbook co-authorship** — hold bi-weekly sessions where application teams bring real incidents; collaboratively document root causes in a shared runbook, shifting the relationship from adversarial to collaborative.
- Measure success with a quarterly **developer experience survey** tracking "time to understand why my deployment failed" as a concrete metric tied to platform team OKRs.


---

## 🗓️ Added 2026-12-18 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-18 19:28 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes NetworkPolicy at scale — ensuring teams can self-service network segmentation without creating cluster-wide security gaps?

**Model Answer:**

- **CNI selection is foundational**: EKS's default VPC CNI doesn't enforce NetworkPolicy natively; deploy a policy enforcement layer like Cilium, Calico, or enable VPC CNI's built-in Network Policy Controller (GA since EKS 1.25). Choose based on scale, eBPF needs, and AWS support posture.
- **Default-deny baseline via admission control**: Use an OPA/Gatekeeper or Kyverno policy to require every new namespace to have a default-deny-all ingress and egress NetworkPolicy before any other workload policy is accepted. This prevents open namespaces from becoming lateral movement paths.
- **GitOps-managed policy library**: Publish a curated library of reusable NetworkPolicy fragments (e.g., "allow ingress from ALB", "allow egress to RDS subnet CIDR", "allow cross-namespace from monitoring") that teams compose and reference via Kustomize overlays or Helm values, reducing hand-rolled policy errors.
- **Policy validation in CI**: Integrate `netpol` linting tools (e.g., `network-policy-api` conformance tests, Cilium's `cilium policy validate`) into the application team's pipeline so invalid or overly permissive rules are caught before merge.
- **Observability and drift detection**: Enable Cilium Hubble or Calico flow logs shipped to CloudWatch/S3; alert on flows that are explicitly dropped (misconfiguration signal) and flows that succeed but match no explicit allow rule (gap signal). Use this data to tighten policies over time.
- **Namespace-scoped RBAC for policy objects**: Grant application teams `create/update/delete` on `NetworkPolicy` only within their own namespace; cluster-wide policies (CiliumClusterwideNetworkPolicy or Calico GlobalNetworkPolicy) are platform-team–only, applied via GitOps.
- **Audit quarterly**: Automated tooling (e.g., a CronJob running `kubectl get networkpolicy -A` diffed against GitOps state) catches drift and orphaned policies from deleted workloads.

---

### Q: A production EKS cluster's pods are intermittently failing with `dial tcp: i/o timeout` when connecting to an RDS instance in the same VPC — but only pods on specific nodes and only during peak traffic. How do you diagnose and resolve this?

**Model Answer:**

The node-scoped and traffic-correlated pattern immediately points to a network-layer resource exhaustion problem rather than a DNS or IAM issue. Diagnostic and resolution steps:

1. **Check conntrack table saturation**: On the affected nodes, run `conntrack -C` or inspect `/proc/sys/net/netfilter/nf_conntrack_count` vs `nf_conntrack_max`. VPC CNI's iptables-based NAT path fills the conntrack table under high connection rates; a full table silently drops new connections.
2. **Check Security Group rule limits**: Each ENI has a maximum of 60 inbound + 60 outbound SG rules (by default). Under VPC CNI prefix delegation or many pods per node, verify the node's ENI SG isn't at rule capacity.
3. **Inspect kube-proxy or iptables rule scaling**: Large numbers of Services/Endpoints can cause iptables traversal latency. Check kube-proxy metrics (`sync_proxy_rules_duration_seconds`) and consider migrating to IPVS mode or Cilium eBPF dataplane for high-connection workloads.
4. **Verify RDS Security Group inbound limits**: RDS SGs accumulate pod CIDR ranges or node SG references; ensure the RDS SG isn't at the 1000-inbound-rule limit and that VPC CNI's Security Groups for Pods feature is used to give pods a stable SG rather than relying on node CIDR ranges.
5. **Check TCP TIME_WAIT and ephemeral port exhaustion**: High-throughput short-lived connections to RDS exhaust the ephemeral port range (`/proc/sys/net/ipv4/ip_local_port_range`). Tune via node-level sysctl (using a privileged DaemonSet or Bottlerocket settings) and enforce connection pooling (e.g., RDS Proxy) at the application layer.
6. **Resolution**: Deploy RDS Proxy to multiplex connections, enable Security Groups for Pods to give workloads dedicated SGs, increase `nf_conntrack_max` via node user-data, and migrate high-throughput nodes to Cilium eBPF to bypass conntrack entirely for in-cluster paths.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes secret hygiene — ensuring sensitive values never land in etcd unencrypted, are rotated automatically, and are auditable across 40+ clusters?

**Model Answer:**

- **Encryption at rest as a baseline**: Enable EKS envelope encryption for Kubernetes Secrets using an AWS KMS CMK. This is a one-time cluster flag but must be validated for all 40 clusters via a Config Rule or custom Terraform check in the platform pipeline.
- **Eliminate native Secrets for sensitive data**: Mandate through Kyverno/Gatekeeper admission policies that workloads must not mount Kubernetes Secrets containing values matching sensitive patterns (AWS keys, database URIs). Instead, require the use of ASCP (AWS Secrets Manager CSI Driver) or External Secrets Operator (ESO) to sync from AWS Secrets Manager or Parameter Store.
- **ESO as the standard interface**: Deploy ESO centrally as a managed add-on. Teams declare `ExternalSecret` CRDs referencing their Secrets Manager paths; ESO syncs and auto-refreshes on a configurable interval (e.g., 1h). Secret rotation in Secrets Manager is automatically picked up without pod restarts (with `refreshInterval` and `secretStoreRef` properly configured).
- **IRSA-scoped access**: Each team's ESO `ClusterSecretStore` or namespace-scoped `SecretStore` uses a dedicated IAM role (via IRSA) with least-privilege `secretsmanager:GetSecretValue` permission scoped to their secret ARN prefix. Cross-namespace access is explicitly blocked.
- **Admission control to prevent raw secrets**: Kyverno `ClusterPolicy` blocks creation of `Secret` objects with `data` values that are not empty or placeholder — effectively preventing teams from bypassing ESO and writing sensitive data directly into etcd.
- **Auditability**: CloudTrail logs all `GetSecretValue` calls (who, when, which secret). Kubernetes audit logs capture all `get/list` on Secret objects. Ship both to a centralized SIEM; alert on direct Secret reads outside of ESO service accounts.
- **Rotation testing in CI**: Include a rotation smoke test in the platform test suite — trigger a Secrets Manager rotation for a test secret and verify ESO propagates the new value within the `refreshInterval` SLA.

---

### Q: Behavioral — Your EKS platform team has built a robust, secure shared cluster platform, but a VP is now asking why the organization shouldn't just use a fully managed service like AWS App Runner or Fargate-only ECS instead of maintaining Kubernetes. How do you respond?

**Model Answer:**

This is a classic "right tool for the right job" conversation that requires acknowledging legitimate trade-offs rather than defending Kubernetes religiously:

- **Acknowledge the valid concern**: EKS has real operational overhead — control plane upgrades, add-on management, networking complexity, and the need for a skilled platform team. For simple stateless web services with predictable traffic, App Runner or ECS Fargate can deliver faster time-to-value with less toil.
- **Identify where EKS creates irreplaceable leverage**: Our workloads include stateful services, complex multi-container sidecar patterns, custom scheduling requirements (GPU, bare-metal), fine-grained RBAC multi-tenancy across 50 teams, and GitOps-driven delivery pipelines — capabilities that ECS and App Runner don't support at the same depth or flexibility.
- **Quantify the platform team's value**: The shared EKS platform amortizes infrastructure costs across 50 teams. Each team doesn't need their own infra engineers. The platform team handles security hardening, compliance, and upgrades centrally — the alternative is


---

## 🗓️ Added 2026-12-19 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-19 19:00 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes HorizontalPodAutoscaler (HPA) reliability at scale — ensuring autoscaling is accurate, responsive, and doesn't cause cascading failures across a multi-tenant fleet?

**Key points an interviewer wants to hear:**

- **Metrics foundation first:** HPA accuracy depends entirely on metrics availability. Deploy the Kubernetes Metrics Server for CPU/memory HPA, and KEDA or Prometheus Adapter for custom/external metrics (SQS queue depth, request latency, etc.). Treat the metrics pipeline as a critical platform dependency with its own availability SLO.
- **Scaling behavior tuning:** Default HPA scale-down aggressiveness causes thrashing. Set `behavior.scaleDown.stabilizationWindowSeconds` (e.g., 300s) and limit scale-down step size. Configure `scaleUp` with appropriate burst limits so sudden traffic spikes scale fast without over-provisioning permanently.
- **Prevent resource-limit conflicts:** HPA is ineffective when pods hit CPU throttling before HPA reacts. Enforce a platform policy (via OPA/Kyverno) that all HPA-managed Deployments set CPU `requests` without CPU `limits` (or generous limits), and pair with VPA in recommendation-only mode to keep requests accurate.
- **Multi-tenant fairness:** In shared clusters, unbounded HPA scale-up by one tenant can exhaust node capacity and starve others. Use `ResourceQuota` with `max replicas` constraints enforced via admission webhooks, and ensure Karpenter/Cluster Autoscaler node provisioning can keep pace with legitimate scale events.
- **PodDisruptionBudget pairing:** Every HPA-managed workload must have a matching PDB to prevent scale-down from violating availability guarantees during simultaneous Kubernetes-driven evictions.
- **Observability and alerting:** Alert on HPA `unable to compute replica count` conditions (metrics unavailable), `DesiredReplicas` hitting `maxReplicas` for extended periods (capacity ceiling reached), and `currentReplicas` oscillating rapidly (thrashing). Surface these in a platform-level HPA health dashboard.
- **GitOps enforcement:** Manage HPA objects via GitOps; block manual `kubectl patch` overwrites of `minReplicas`/`maxReplicas` in production namespaces using admission policy, preventing ad-hoc drift during incidents.

---

### Q: A production EKS cluster's pods are intermittently failing with `x509: certificate signed by unknown authority` errors when calling an internal service, but TLS certificates appear valid when inspected manually — how do you systematically diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **Distinguish client vs. server trust:** The error means the *calling* pod doesn't trust the CA that signed the *server's* certificate — not that the cert itself is invalid. Confirm by running `openssl s_client -connect <service>:<port>` from inside the failing pod to see the full certificate chain presented.
- **Custom CA injection gap:** The most common EKS root cause is an internal CA (private PKI, service mesh CA, or corporate root) not being injected into pod trust stores. Check whether the custom CA bundle is mounted into the pod's container filesystem (`/etc/ssl/certs`) or injected via a ConfigMap/Secret. Compare the CA bundle inside the failing pod against the CA that signed the server cert.
- **Intermittency indicates certificate rotation race:** If errors are intermittent, a CA or leaf cert rotation may have completed on the server side but the client pod's mounted CA bundle (from a projected Secret) hasn't refreshed. Verify Secret rotation propagation delay; pods do not automatically restart when mounted Secrets update — consider using cert-manager's `csi-driver` or Reloader to handle propagation.
- **Service mesh mTLS misconfiguration:** In Istio/Linkerd environments, `x509` errors often indicate a mTLS policy mismatch — one side is in PERMISSIVE mode and the other is enforcing strict mTLS with its own CA. Check `PeerAuthentication` and `DestinationRule` resources.
- **Node-level vs. pod-level trust stores:** Some SDKs (Java, Go, Node.js) use the OS trust store; others use a bundled store. Confirm which trust store the application runtime uses, and ensure the custom CA is injected into the correct location for that runtime.
- **Resolution:** Automate CA bundle injection via a MutatingWebhookConfiguration or a cert-manager `ClusterIssuer` CA trust bundle synced with the `trust-manager` operator. Establish a certificate rotation runbook that includes rolling pod restarts or CSI-based dynamic secret mounting to eliminate propagation gaps.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes StatefulSet operational safety at scale — ensuring storage, identity, and upgrade operations don't cause data loss or prolonged unavailability across a multi-tenant fleet?

**Key points an interviewer wants to hear:**

- **Admission guardrails at onboarding:** Enforce via OPA/Kyverno that all StatefulSets declare `podManagementPolicy`, `updateStrategy` (prefer `RollingUpdate` with `partition` for canary-style upgrades), explicit `volumeClaimTemplates` storage classes, and a matching PDB. Reject StatefulSets without these fields to prevent unsafe defaults.
- **Persistent volume protection:** Enable `StorageClass` `reclaimPolicy: Retain` for stateful workloads in production namespaces. Use a platform policy to block `Delete` reclaim policies on PVCs attached to StatefulSets. Implement automated EBS snapshot schedules via AWS Data Lifecycle Manager, tagged to the StatefulSet namespace and name.
- **Staged upgrade strategy:** Use `updateStrategy.rollingUpdate.partition` to implement canary upgrades — update one pod at a time, validate application-level quorum health (e.g., Kafka ISR, etcd cluster health) before decrementing the partition. Provide teams with a standard upgrade runbook and automate partition management via a platform operator.
- **Node drain safety:** StatefulSet pods have sticky PVC bindings; draining a node with a StatefulSet pod causes the replacement pod to be unschedulable until the node fully terminates and EBS volume detaches. Configure pod `terminationGracePeriodSeconds` appropriately and use `kubectl drain --timeout` with monitoring. Karpenter's graceful node termination window must exceed the StatefulSet pod's shutdown time.
- **Headless service and DNS stability:** StatefulSet pod identity (DNS: `<pod>.<headless-svc>.<ns>.svc.cluster.local`) breaks if the headless Service is deleted or renamed. Enforce immutability on headless Service names via admission policy and monitor for DNS resolution failures correlated to StatefulSet pod restarts.
- **Multi-tenant isolation:** Isolate StatefulSet workloads to dedicated node groups with taints/tolerations to prevent noisy-neighbor I/O saturation. Use `StorageClass` with `volumeBindingMode: WaitForFirstConsumer` to ensure PVCs are provisioned in the same AZ as the scheduled pod, eliminating cross-AZ EBS attachment failures.
- **Observability:** Alert on StatefulSet pods stuck in `Pending` (PVC binding failure), `CrashLoopBackOff` after rolling updates, and PVC storage utilization approaching capacity — all leading indicators of imminent data-loss risk.

---

### Q: Behavioral — Your EKS platform team has built a sophisticated internal developer platform on top of EKS, but adoption has stalled because developers say it's harder to use than their previous VM-based workflow — how do you turn this around?

**Key points an interviewer wants to hear:**

- **Start with structured discovery, not assumptions:** I'd run a brief but systematic developer experience audit — a mix of surveys (quantify friction points), shadowing sessions (watch developers try to deploy their first app end-to-end), and reviewing support tickets. This surfaces the specific pain points (is it local development, CI integration, secrets management, debugging, or something else?) rather than guessing.
- **Identify the "first mile" problem:** The highest-impact friction is almost always the first deployment experience. I'd map the full journey from "I have a Docker image" to "my service is running and observable in production," then ruthlessly eliminate every manual step. If that journey takes more than 30 minutes unassisted, the platform will lose.
- **Build paved paths


---

## 🗓️ Added 2026-12-20 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-20 19:01 -->

### Q: A production EKS cluster running Karpenter suddenly begins provisioning exclusively `x86_64` nodes even though many pods have `kubernetes.io/arch: arm64` node selectors — how do you systematically diagnose and resolve this?

**Key diagnostic steps:**

- **Check Karpenter NodePool/EC2NodeClass configuration** — verify `amiFamily`, `instanceCategory`, and `instanceArchitecture` requirements still include `arm64`; a recent drift in Terraform or GitOps config may have constrained the pool to `x86_64` only.
- **Inspect Karpenter controller logs** (`kubectl logs -n karpenter deploy/karpenter`) for scheduling decisions; Karpenter logs the exact reason a node shape was chosen, including which requirements were intersected.
- **Validate AMI availability** — confirm Graviton-compatible EKS-optimized AMIs exist for the target Kubernetes version in your region; AWS occasionally has regional capacity delays for new AMIs.
- **Check EC2 capacity availability** — Karpenter falls back to available instance types when Spot or On-Demand capacity is exhausted; use `karpenter.sh/capacity-type` and `karpenter.k8s.aws/instance-generation` requirements to narrow the investigation.
- **Review NodePool `weight` and multiple NodePool interactions** — if a secondary NodePool covering only `x86_64` has higher weight or fewer constraints, Karpenter may be selecting it preferentially.
- **Immediate mitigation**: add a temporary `karpenter.k8s.aws/instance-architecture: arm64` requirement to the NodePool or annotate pending pods with a `nodeSelector` to force re-evaluation; long-term, enforce NodePool-as-code with CI validation and OPA policies that gate changes removing `arm64` support.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes job and batch workload reliability — ensuring Jobs, CronJobs, and long-running batch pipelines complete successfully without orphaning resources or overwhelming the cluster?

**Core design pillars:**

- **Job hygiene policies via admission webhooks** — enforce `backoffLimit`, `activeDeadlineSeconds`, and `ttlSecondsAfterFinished` on all Job objects; without TTL, completed Job pods accumulate and exhaust etcd storage and API server list performance over months.
- **CronJob concurrency and history controls** — mandate `concurrencyPolicy: Forbid` or `Replace` for idempotency-sensitive jobs; enforce `successfulJobsHistoryLimit` and `failedJobsHistoryLimit` ≤ 3 via policy to bound object count.
- **Priority classes and namespace resource quotas for batch** — assign batch workloads a lower `PriorityClass` than latency-sensitive services; use `ResourceQuota` with `count/jobs.batch` to prevent runaway CronJob fan-out during catch-up storms after cluster downtime.
- **Karpenter or Cluster Autoscaler batch node pools** — dedicate a separate NodePool/node group with high-memory or GPU instances, `NoSchedule` taints, and tolerations only batch Jobs carry; prevents batch from crowding service pods during scale-out.
- **Spot interruption handling for batch** — use `karpenter.sh/do-not-disrupt: "true"` annotation on Job pods during critical phases, combined with checkpointing logic in the application; Karpenter respects this annotation and avoids voluntary disruption.
- **Observability** — emit `kube_job_failed`, `kube_cronjob_next_schedule_deviation`, and custom batch SLO metrics to Prometheus; alert on jobs exceeding `activeDeadlineSeconds` by 20% as an early warning before complete failure.
- **GitOps-managed cleanup** — run a periodic Argo Workflow or Lambda-based job reaper that deletes orphaned Jobs older than a threshold, enforced via IRSA-scoped permissions.

---

### Q: Behavioral — Your organization's EKS platform team has just open-sourced an internal Kubernetes operator that became unexpectedly popular, attracting external contributors and production users outside your company. How do you manage the resulting operational, security, and strategic tensions?

**What interviewers want to hear:**

- **Acknowledge the dual mandate**: you now have an internal customer (your org) and an external community; decisions that optimize purely for internal velocity (breaking API changes, closed roadmaps) will alienate contributors and damage trust.
- **Establish a governance model immediately**: create a CODEOWNERS file, a lightweight RFC process for breaking changes, and a public roadmap; without structure, external PRs stall and contributors churn, which is worse than never open-sourcing.
- **Security posture hardens**: external users mean CVEs in your operator become public incidents; institute a responsible disclosure policy, enable Dependabot/Renovate for all dependencies, sign releases with cosign, and publish SBOMs — this protects both communities.
- **Versioning discipline becomes non-negotiable**: adopt semantic versioning with a documented deprecation policy; internal teams often tolerate "just upgrade to main" culture, but external production users cannot.
- **Align with leadership on investment**: open-source success requires sustained engineering time for reviews, docs, and community management; frame it to leadership as a talent-acquisition and ecosystem-influence investment, not a distraction — but get explicit headcount commitment.
- **Separate internal fork risk**: if the community roadmap diverges from internal needs, resist the temptation to maintain a private fork; instead, contribute internal features upstream with feature flags, keeping one codebase and preventing the maintenance debt of two.
- **Reflect on what you'd do differently**: I would have established the governance scaffold before open-sourcing rather than retrofitting it under pressure — a lesson I'd apply to any future contribution.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes service account token hygiene — ensuring short-lived, audience-scoped IRSA tokens are used correctly and legacy long-lived tokens are eliminated across a large multi-team cluster fleet?

**Core design pillars:**

- **Disable automounting of legacy tokens cluster-wide** — set `automountServiceAccountToken: false` as the default in a MutatingWebhookConfiguration that patches all new Pods; override explicitly only for workloads that have a justified need and have been reviewed.
- **Enforce IRSA adoption via OPA/Gatekeeper** — write a ConstraintTemplate that rejects Pods making AWS API calls (detected via `AWS_ROLE_ARN` env var convention) without a corresponding IRSA annotation on their ServiceAccount; this prevents teams from accidentally embedding static IAM credentials instead.
- **Audit existing token usage** — use `kubectl get secrets -A | grep kubernetes.io/service-account-token` combined with control-plane audit logs filtering on `serviceaccounts/token` API calls to identify which workloads still consume long-lived tokens; prioritize by call frequency.
- **Kubernetes 1.24+ bound service account tokens** — EKS 1.24+ no longer auto-creates long-lived Secret-based tokens; validate your fleet is on 1.24+ and that any remaining `type: kubernetes.io/service-account-token` secrets were manually created and have an owner accountable for migrating them.
- **Token audience and expiry scoping** — for non-IRSA in-cluster consumers (e.g., operators calling the Kubernetes API), use the `TokenRequest` API with explicit `audiences` and `expirationSeconds` ≤ 3600; mount via a projected volume rather than a static secret.
- **Rotation and revocation visibility** — instrument Prometheus to alert when any Pod mounts a Secret of type `kubernetes.io/service-account-token` created more than 90 days ago; integrate with your secrets management platform to enforce a rotation SLO.
- **Federated identity for cross-cluster scenarios** — for GitOps agents or multi-cluster operators that need to authenticate to multiple EKS clusters, use EKS Pod Identity (the newer IRSA successor) with cluster-scoped trust policies rather than sharing a single OIDC-bound role across clusters.


---

## 🗓️ Added 2026-12-21 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-21 22:22 -->

### Q: A production EKS cluster's pods are intermittently failing with `connection refused` on port 443 when calling the Kubernetes API server from within the cluster, but `kubectl` from your bastion works fine. How do you diagnose and resolve this?

**Key points an interviewer wants to hear:**

- **Distinguish the two paths:** `kubectl` from a bastion hits the public or private API endpoint via the EKS-managed ENI; in-cluster pods hit the `kubernetes` ClusterIP service (default `10.96.0.1:443`), which kube-proxy translates to the same ENI IP — these are distinct network paths that can fail independently.
- **Check kube-proxy health first:** `kubectl get pods -n kube-system -l k8s-app=kube-proxy` and inspect logs. If kube-proxy is crash-looping or its iptables/ipvs rules are stale, in-cluster API calls fail while bastion access remains unaffected.
- **Inspect the `kubernetes` service and endpoints:** `kubectl get endpoints kubernetes` must list a valid IP. If it's blank or stale (can happen after a control plane ENI rotation), kube-proxy has nothing to forward to — delete and let the API server re-create it.
- **Review VPC routing for the control plane ENI:** The cluster's private API endpoint ENI lives in AWS-managed subnets. Verify the worker node's subnet route table can reach those ENIs and that security groups on both the node and the control plane ENI allow egress/ingress on 443.
- **Check for iptables corruption or CNI interference:** Aggressive CNI plugins (e.g., Calico in certain modes) can interfere with kube-proxy's iptables rules. Run `iptables -t nat -L KUBE-SERVICES | grep kubernetes` on a node to verify the DNAT rule is present and correct.
- **Correlate with node or CNI upgrades:** A CNI version bump or node AMI rollout that resets iptables without restarting kube-proxy is a frequent root cause. Rolling-restart kube-proxy DaemonSet after any such change.
- **Resolution path:** Patch kube-proxy to a compatible version, restore missing iptables rules or restart the DaemonSet, verify endpoints, and add a synthetic in-cluster canary test (a CronJob that curls `https://kubernetes.default.svc`) to detect regressions proactively.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod security standards (PSS) at scale — ensuring privileged escalation is prevented, host-namespace sharing is controlled, and teams cannot silently bypass policies?

**Key points an interviewer wants to hear:**

- **Adopt PSS via namespace labels as the baseline:** Use the built-in `pod-security.kubernetes.io/enforce`, `/warn`, and `/audit` labels per namespace. Start clusters at `baseline` enforce + `restricted` warn/audit to surface gaps without breaking workloads, then graduate namespaces to `restricted` as teams remediate.
- **Enforce with Kyverno or OPA/Gatekeeper for custom rules:** PSS covers broad categories but cannot express fine-grained policies (e.g., "only specific privileged namespaces may use `hostNetwork`"). Layer a policy engine for context-aware rules, with separate `ClusterPolicy` objects per concern so violations are individually auditable.
- **Prevent silent bypass via admission webhook failure policy:** Set webhook `failurePolicy: Fail` in production so that if the policy engine is unavailable, no workload is admitted. Run the webhook with HA (3+ replicas, PodDisruptionBudget) and a dedicated node group with taints to prevent noisy-neighbor eviction.
- **Scan existing workloads continuously:** Use `kube-bench`, `Trivy operator`, or `Polaris` as in-cluster controllers that emit policy violation events and Prometheus metrics, catching drift on already-admitted workloads and CronJob-created pods that bypass webhook-time enforcement.
- **Gate at the pipeline level:** Integrate `kyverno cli` or `conftest` in CI so workload manifests are policy-checked before merge, shifting enforcement left and reducing webhook load.
- **Namespace bootstrapping automation:** When a new namespace is provisioned via GitOps, automatically apply the correct PSS labels and policy exceptions (e.g., approved `privileged` namespaces for monitoring agents) through a Namespace controller or Terraform module, preventing misconfigured namespaces from reaching production.
- **Exception management:** Provide a formal, audited exception process — a `PolicyException` CRD (Kyverno 1.9+) with an expiry annotation and owner label — so teams can get time-bounded exemptions that are tracked in Git and reviewed quarterly.

---

### Q: Behavioral — Your EKS platform team has just been asked to absorb a legacy workload that "cannot be containerized" by its owners, yet leadership expects it to live alongside EKS workloads in the same operational model. How do you handle this?

**Key points an interviewer wants to hear:**

- **Clarify "cannot be containerized":** In practice this usually means one of: requires a specific kernel module, needs persistent GUI, holds a commercial license tied to a MAC address, or is a Windows service. Each has a different resolution path, so I'd spend time with the workload owners documenting the actual constraints rather than accepting the framing at face value.
- **Explore bridging options before full rejection:** AWS offers EKS hybrid nodes (GA 2024) for on-prem bare metal, Windows node groups for Windows workloads, and EKS Anywhere for air-gapped environments. Many "cannot containerize" cases are solvable within the EKS ecosystem with the right node configuration.
- **Propose a sidecar or ambassador pattern:** If the workload can run on EC2 but needs to communicate with EKS services, deploy it on a managed EC2 instance registered in the same VPC, expose it via an internal NLB or VPC Lattice service, and treat it as an external service from the EKS perspective — giving it operational parity (tagging, monitoring, alerting) without forcing containerization.
- **Define clear operational boundaries:** I'd document what "same operational model" actually means for this workload — which parts of the EKS platform (observability, secrets management, service mesh mTLS) can extend to EC2 via agents, and which cannot. This prevents scope creep and sets realistic expectations with leadership.
- **Avoid creating a hidden exception that grows:** If we absorb one legacy workload informally, it sets a precedent. I'd formalize a "platform extension" tier with explicit criteria, a support model, and a sunset clause requiring re-evaluation every 12 months.
- **Communicate trade-offs transparently:** Present leadership with a clear comparison — cost, operational overhead, and risk — of containerizing vs. the bridging approach vs. leaving the workload outside the platform entirely. The decision belongs to leadership, but they need accurate data to make it.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node and pod-level cost attribution — ensuring per-team, per-environment, and per-workload cloud spend is accurately measured, allocated, and acted upon?

**Key points an interviewer wants to hear:**

- **Label everything consistently from the start:** Define a mandatory label taxonomy (`team`, `env`, `app`, `cost-center`) enforced at admission time by a Kyverno/OPA policy. Labels on pods flow into Kubecost's or OpenCost's allocation model; missing labels result in unallocated spend that is useless for chargebacks.
- **Deploy OpenCost or Kubecost as the allocation engine:** These tools model CPU, memory, GPU, network, and persistent volume costs per workload using the same AWS pricing APIs as your bill, then expose per-namespace/label aggregations. Integrate with AWS Cost and Usage Report (CUR) for accurate instance pricing including Spot, Savings Plans, and EDP discounts.
- **Correlate Karpenter node pools with teams:** Create separate Karpenter `NodePool` objects per team or environment with distinct EC2 tags (`kubernetes.io/created-for/pvc/namespace` etc.) so AWS Cost Explorer and CUR can slice node costs before Kubecost's in-cluster allocation, providing a cross-validation point.
- **Attribute shared platform costs explicitly:** Control-plane costs, monitoring stack, ingress controllers, and CoreDNS are shared. Define a policy for how


---

## 🗓️ Added 2026-12-22 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-22 20:40 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes egress traffic control — ensuring pods cannot exfiltrate data or reach unintended external endpoints at scale?

**Model Answer:**

A layered egress control strategy combines multiple enforcement points:

- **NetworkPolicy (baseline):** Default-deny all egress at the namespace level via a Cilium or Calico CNI that supports FQDN-based egress policies, allowing only explicitly whitelisted CIDRs and DNS names per workload.
- **AWS-native controls:** Route all pod egress through a NAT Gateway or, preferably, an AWS Network Firewall in a centralized inspection VPC. Use VPC route tables to funnel egress subnets through the firewall, where Suricata-compatible domain and IP rules enforce approved destinations.
- **DNS-layer enforcement:** Deploy a filtering DNS resolver (e.g., Route 53 Resolver DNS Firewall) that blocks resolution of non-approved domains before a TCP connection is even attempted, providing a lightweight first line of defense.
- **Service-level controls:** For workloads that must call AWS APIs, use VPC Interface Endpoints and SCPs/resource-based policies that restrict access to only the account's own resources, preventing cross-account exfiltration via AWS APIs.
- **Observability:** Enable VPC Flow Logs with Athena or Security Lake queries to detect anomalous egress patterns; feed into GuardDuty for automated threat detection.
- **Policy-as-code:** Encode approved egress rules in Helm values or CRD manifests managed via GitOps; OPA/Gatekeeper admission webhooks reject NetworkPolicy objects that would open egress broader than the namespace's allowed CIDR list.
- **Trade-off awareness:** FQDN-based policies require DNS interception and add latency; AWS Network Firewall adds cost (~$0.065/GB inspected); balance inspection depth against throughput requirements.

---

### Q: A production EKS cluster's pods are intermittently failing with `no route to host` errors when calling AWS service endpoints, but AWS API calls from EC2 instances in the same VPC succeed. How do you systematically diagnose and resolve this?

**Model Answer:**

The asymmetry between pod and EC2 behavior immediately points to a Kubernetes or CNI-layer networking issue rather than a VPC routing problem. Systematic diagnosis:

1. **Confirm the scope:** Determine if the failure is specific to certain nodes, namespaces, or IP families (IPv4/IPv6). `no route to host` (ICMP unreachable or TCP RST) differs from `i/o timeout` — it implies the packet is reaching *something* that actively rejects it.
2. **Check Security Groups for Pods (SGP):** If pods use SGP, verify the pod's assigned security group allows egress to the target endpoint (VPC Interface Endpoint or public IP). SGP rules are independent of the node's security group, which is why EC2 succeeds but pods don't.
3. **VPC Interface Endpoint policies:** If the target is a VPC endpoint (e.g., `com.amazonaws.us-east-1.s3`), check the endpoint's resource-based policy — it may allow the node's IAM role but not the pod's IRSA role if the policy uses `aws:PrincipalArn` conditions.
4. **CNI secondary IP exhaustion:** On VPC CNI, if the node's ENI pool is exhausted, new pods get assigned IPs that don't yet have the correct route table entries propagated. Check `kubectl describe node` for `vpc.amazonaws.com/pod-eni` capacity and `aws-node` DaemonSet logs.
5. **Kubernetes Network Policy conflicts:** A deny-all egress NetworkPolicy with a missing CIDR exception for the endpoint IP can produce `no route to host` via Calico/Cilium drop rules.
6. **Resolution:** Correct the SGP egress rule, update the VPC endpoint policy to include the pod's IRSA principal, or patch the NetworkPolicy CIDR allowlist. After fix, verify with `kubectl exec` + `curl -v` from the affected pod and confirm VPC Flow Logs show ACCEPT for the pod's ENI.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster upgrade safety — ensuring zero-downtime upgrades across a fleet of clusters with heterogeneous workloads?

**Model Answer:**

Cluster upgrades are the highest-risk routine operation on EKS; a fleet-wide strategy requires multiple safety layers:

- **Version skew policy:** Enforce a maximum one-minor-version lag between control plane and data plane via policy (OPA or internal tooling). Track upgrade readiness in a CMDB or Backstage plugin per cluster.
- **Pre-upgrade validation pipeline:** Before any upgrade, run automated checks: deprecated API scan (`pluto`, `kubent`), PodDisruptionBudget coverage audit, Webhook compatibility check (ensure admission webhooks support the new API server version), and add-on compatibility matrix (AWS CNI, CoreDNS, kube-proxy, Karpenter compatible versions).
- **Phased rollout:** Upgrade control plane first (EKS manages this with ~5-minute API server unavailability). Then upgrade node groups in waves — start with non-production, then canary production nodes (5% of capacity), monitor for 24–48 hours, then proceed.
- **Managed node group rolling update:** Use `aws eks update-nodegroup-version` with `--update-config maxUnavailable=1` and ensure PDBs are honored. For Karpenter-managed nodes, cordon/drain old nodes via `kubectl annotate node ... karpenter.sh/do-not-disrupt=true` during sensitive periods.
- **Rollback strategy:** EKS control plane downgrades are not supported; rollback mitigation is blue/green cluster swap — maintain a parallel cluster at the old version, shift traffic via weighted DNS or ALB listener rules, and decommission after validation.
- **Add-on sequencing:** Upgrade AWS-managed add-ons *after* control plane upgrade but *before* workload node rotation to avoid CNI/kube-proxy version skew that can cause pod connectivity issues.
- **Behavioral guardrail:** Require a Change Advisory Board (CAB) approval gate with a 72-hour bake period for each cluster tier before fleet-wide rollout automation proceeds.

---

### Q: Behavioral — Your EKS platform team is delivering a fully managed internal Kubernetes platform, but you discover that three senior engineers are spending 80% of their time on reactive toil — manually resolving node issues, certificate rotations, and stuck pods — leaving no capacity for strategic improvements. How do you address this?

**Model Answer:**

This is a classic toil-vs.-engineering investment problem that, left unaddressed, leads to burnout and platform stagnation. My approach:

- **Quantify and categorize the toil first:** Have the team log every reactive task for two weeks with estimated time and root cause. This creates an objective inventory (e.g., "node NotReady: 8 hours/week, root cause: NTP drift + stale AMIs") that justifies engineering investment to leadership.
- **Automate the highest-frequency items immediately:** Node NotReady recovery → automate with AWS Systems Manager Automation runbooks or a custom operator that cordon/drains/replaces unhealthy nodes. Certificate rotation → enable EKS managed certificate rotation and automate cert-manager renewal alerts. Stuck pods/finalizers → build a lightweight controller that detects pods stuck in Terminating >10 minutes and pages + auto-remediates with audit logging.
- **Establish a toil budget:** Formally cap reactive toil at 30% of team capacity (SRE model). Any toil exceeding the cap becomes a P1 engineering project with dedicated sprint allocation — not an ongoing manual burden.
- **Invest in self-service and runbooks:** Many reactive requests come from application teams. Build self-service tooling (e.g., a Slack bot or internal portal) for common operations and publish runbooks so L1 support or the application team resolves issues without escalating to platform engineers.
- **Instrument for prevention:** Add proactive monitoring (node age, certificate expiry, PodDisruptionBudget violations, quota headroom) with alerting that fires *before* incidents occur, shifting the team from reactive firefighting to proactive remediation.
- **Communicate the trade-off to leadership:** Present data showing that eliminating X hours of toil per week yields Y sprints


---

## 🗓️ Added 2026-12-23 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-23 20:27 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-cluster service discovery and traffic routing — ensuring services can reliably call each other across cluster boundaries without hardcoding endpoints?

**Key points an interviewer wants to hear:**

- **Federated service discovery options:** AWS Cloud Map with ExternalDNS syncing Kubernetes Service/Ingress records provides a managed, cross-cluster DNS layer; alternatively, a service mesh control plane (Istio with Admiralty, or Linkerd multicluster) federates service endpoints across clusters via gateway mirrors.
- **EKS-native approach:** Use AWS VPC Lattice (now GA) to register EKS Services as Lattice targets; pods in any cluster or VPC in the same account/org can reach them via stable DNS names (`<service>.<namespace>.svc.lattice.aws`) without VPC peering complexity.
- **Traffic routing tiers:** Distinguish intra-region (VPC peering + Lattice or mesh) from cross-region (Global Accelerator or Route 53 latency/failover records backed by ALBs per cluster).
- **GitOps enforcement:** ServiceExport/ServiceImport CRDs (KEP-1645 / `mcs-api`) combined with a multi-cluster controller (Submariner, Liqo) provide a Kubernetes-native abstraction; policy-as-code gates which namespaces may export services.
- **Observability:** Instrument inter-cluster calls with distributed tracing (X-Ray or Jaeger) and emit per-route latency/error metrics; alert on cross-cluster error-rate SLOs independently from intra-cluster ones.
- **Failure isolation:** Implement client-side timeouts, retries with jitter, and circuit breakers (Envoy via mesh or resilience4j in-app) so a degraded remote cluster causes graceful fallback, not cascading failure.
- **Security:** Cross-cluster mTLS (SPIFFE/SPIRE issuing SVID certs scoped to workload identity) ensures service-to-service calls are authenticated even when traversing VPC boundaries.

---

### Q: A production EKS cluster's pods are intermittently failing with `etcdserver: request timed out` errors surfacing through the Kubernetes API server — how do you systematically diagnose and remediate this?

**Systematic diagnosis:**

1. **Control plane metrics (CloudWatch Container Insights / EKS control plane logs):** Check `etcd_server_proposals_failed_total`, `etcd_disk_wal_fsync_duration_seconds`, and `etcd_network_peer_round_trip_time_seconds` — elevated fsync latency (>10 ms p99) or peer RTT spikes pinpoint I/O or network issues on etcd hosts.
2. **API server audit logs:** Correlate timeout timestamps with specific verbs/resources; heavy `LIST` operations (e.g., a misconfigured controller doing un-paginated full resource lists) can saturate etcd read bandwidth and trigger timeouts for unrelated callers.
3. **API Priority and Fairness (APF):** Inspect `flowcontrol.apiserver.k8s.io` FlowSchema/PriorityLevelConfiguration objects; a single high-volume client exhausting a priority level starves other callers — `apiserver_flowcontrol_rejected_requests_total` confirms this.
4. **Compaction and defragmentation lag:** EKS manages etcd, but object count bloat (CRD instances, events, leaked secrets) increases compaction time — check object counts via `kubectl get --all-namespaces` aggregations and prune stale resources.

**Remediation:**

- Throttle or fix misbehaving controllers (add `--watch-cache`, paginate LISTs, set `resourceVersion` to avoid full re-lists).
- Create targeted APF FlowSchemas to isolate noisy clients into their own priority level with appropriate concurrency shares.
- For object bloat: enforce object count quotas per namespace, enable `--event-ttl` pruning, and clean up orphaned CRD instances via ownerReference audits.
- Engage AWS Support to review etcd host I/O metrics if fsync latency is confirmed elevated — this may require a control plane migration to healthier underlying infrastructure.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster-wide cost optimization through Spot and mixed instance-type node pools — ensuring reliability guarantees are met while maximizing cost savings?

**Key points an interviewer wants to hear:**

- **Karpenter NodePool/NodeClass design:** Define multiple NodePools differentiated by workload class (stateless/stateful/batch); stateless pools specify `capacityType: [spot, on-demand]` with a broad `instanceCategory` list (m, c, r families, multiple generations) so Karpenter has maximum Spot diversification to minimize interruption risk.
- **Interruption handling:** Enable Karpenter's native Spot interruption handling (watches EC2 Spot interruption notices via EventBridge/SQS) to cordon and drain nodes 2 minutes before reclaim; pair with PodDisruptionBudgets and `minReadySeconds` on Deployments to ensure zero-downtime drains.
- **Workload placement contracts:** Stateful workloads (databases, Kafka consumers with local state) and singleton operators pin to on-demand via `karpenter.sh/capacity-type: on-demand` node selectors; batch/ML training jobs tolerate Spot with checkpoint-restart logic.
- **Bin-packing vs. availability trade-off:** Set `consolidationPolicy: WhenUnderutilized` with a `consolidateAfter` delay tuned per environment (aggressive in dev, conservative in prod) to reclaim idle capacity without churning production pods.
- **Cost attribution feedback loop:** Tag NodePools with cost-center labels; feed Kubecost or AWS Cost and Usage Report + container cost allocation into a weekly FinOps review so teams see Spot savings and adjust their PDB/topology-spread configs accordingly.
- **Savings Plans layering:** Reserve a baseline of on-demand capacity with Compute Savings Plans covering the minimum steady-state fleet; Spot covers burst — this hybrid typically achieves 50–70% compute cost reduction while keeping p99 availability SLOs.
- **Guardrails:** OPA/Kyverno policies reject NodePool definitions that set `capacityType: spot` for namespaces flagged as `criticality: high` without a corresponding on-demand fallback pool, preventing accidental Spot-only critical workload placement.

---

### Q: Behavioral — Your EKS platform team has successfully built and operated a shared multi-tenant cluster platform, and leadership now asks you to present a 12-month roadmap. How do you structure the roadmap and prioritize competing investments?

**Key points an interviewer wants to hear:**

- **Start with signal, not assumptions:** Before writing a single roadmap item, aggregate data from three sources — platform SLO/error-budget reports (what is breaking?), tenant satisfaction surveys (what is painful?), and security/compliance gap assessments (what is risky?). The roadmap defends itself with evidence.
- **Four investment buckets:** Frame work in four categories — *Reliability* (reduce toil, improve SLOs), *Security & Compliance* (close audit gaps, zero-trust progression), *Developer Experience* (self-service, faster onboarding), and *Cost Efficiency* (rightsizing, Spot adoption). Leadership can then make explicit trade-off decisions rather than leaving them implicit in a flat priority list.
- **Now / Next / Later horizon:** Quarters 1–2 address high-severity reliability and security debt (non-negotiable, risk-driven). Quarters 3–4 deliver the highest-ROI developer experience investments (adoption-driving). Year 2 seeds strategic bets (multi-cluster federation, platform API abstraction layer).
- **Dependency and risk mapping:** Call out items blocked by external teams (networking, security, finance approvals) explicitly; show contingency paths so leadership understands schedule risks before they materialize.
- **Measurable outcomes, not outputs:** Each roadmap item pairs with a success metric — not "implement VPA" but "reduce OOMKill incidents by 60% and CPU over-provisioning by 30% by Q3." This makes quarterly reviews honest.
- **Socialization loop:** Share the draft with tenant team leads and the security team before presenting to leadership; incorporating their feedback publicly demonstrates platform-team-as-


---

## 🗓️ Added 2026-12-24 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-24 20:28 -->

### Q: A production EKS cluster's pods are intermittently failing with `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` errors or receiving expired credentials from IRSA, even though the IAM role trust policy and service account annotations appear correct. How do you systematically diagnose and resolve this?

**Key diagnostic steps and resolution:**

- **Verify IRSA chain end-to-end:** Confirm the pod's service account has the correct `eks.amazonaws.com/role-arn` annotation, the IRSA webhook (`pod-identity-webhook`) is running and healthy, and the pod spec contains the injected `AWS_WEB_IDENTITY_TOKEN_FILE` and `AWS_ROLE_ARN` env vars — if these are absent, the webhook is not mutating the pod (check webhook `failurePolicy` and namespace selector).
- **Token projection health:** Check that the projected `ServiceAccountToken` volume is mounted and that the token file is non-empty; expiry issues surface when the kubelet token rotation loop is behind — verify kubelet logs and that the node's clock is in sync (NTP/chrony).
- **OIDC provider trust:** Confirm the cluster's OIDC issuer URL in the IAM role trust policy exactly matches `aws eks describe-cluster --query "cluster.identity.oidc.issuer"` — a trailing slash mismatch or a stale OIDC provider thumbprint causes `InvalidIdentityToken` failures that manifest as credential errors.
- **Pod Identity Agent alternative:** If using EKS Pod Identity (the newer IRSA replacement), verify the `eks-pod-identity-agent` DaemonSet pods are running on every node and that the `EKS_POD_IDENTITY_AGENT_ENDPOINT` env var is injected correctly; agent crashes produce exactly these symptoms.
- **SDK retry/clock skew:** `RequestExpired` during STS `AssumeRoleWithWebIdentity` can appear as credential fetch failures — confirm node NTP synchronization and that the AWS SDK's retry budget isn't exhausted by upstream throttling (`sts:AssumeRoleWithWebIdentity` has per-role rate limits).
- **Resolution pattern:** Rotate the service account token manually (`kubectl create token`), re-roll the deployment, and add alerting on `aws_sdk_go_requests_total{error="InvalidIdentityToken"}` or equivalent in your observability stack.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes control plane API audit log–based threat detection at scale — ensuring security events are actionable without overwhelming teams with noise?

**Architecture and enforcement strategy:**

- **Enable and ship audit logs centrally:** Enable EKS control plane audit logging to CloudWatch Logs and stream to a SIEM (e.g., OpenSearch, Splunk, Datadog) or Amazon Security Lake via Firehose; set log retention based on compliance requirements (typically 90–365 days).
- **Define a threat signal taxonomy:** Distinguish high-fidelity signals (exec into pods, `secrets` GET by unexpected principals, RBAC escalation, anonymous auth attempts, wildcard `*` verb usage) from low-fidelity noise (routine controller reconciliation loops) — build separate detection rules for each tier.
- **Suppress controller noise at ingest:** Pre-filter audit events by `userAgent` (drop `kube-controller-manager`, `kube-scheduler`, known operators) and `verb=watch` list events before they reach alerting pipelines; this reduces volume by 80–95% while preserving forensic completeness in cold storage.
- **Automated detection rules:** Implement CloudWatch Metric Filters or SIEM rules for: `exec/attach` on privileged namespaces, `serviceaccounts/token` create by non-system users, any request by `system:anonymous`, and `clusterrolebindings` mutations outside GitOps pipelines.
- **Correlate with Falco/GuardDuty:** Pair control plane audit signals with EKS runtime threat detection (GuardDuty EKS Protection or Falco) to correlate API-plane events with node-level syscall anomalies — a `kubectl exec` followed by a reverse shell syscall is a confirmed incident, not a hypothesis.
- **Operationalize with runbooks:** Every alert maps to a runbook stored in the platform wiki; on-call SLAs distinguish P1 (live credential exfiltration) from P3 (unusual but non-malicious API pattern) to prevent alert fatigue from killing the program.

---

### Q: Behavioral — Your EKS platform team has just completed migrating 60 teams onto a new shared cluster architecture, but three months later a post-incident review reveals that two major outages were caused by noisy-neighbor resource exhaustion originating from a single tenant. How do you lead the retrospective and prevent recurrence?

**Strong response framework:**

- **Lead a blameless retrospective:** Focus the review on systemic gaps rather than the offending team — the question is why the platform allowed unbounded resource consumption, not who caused it; this preserves psychological safety and honest root-cause analysis.
- **Identify the control gaps:** Likely findings include: missing or unenforced `ResourceQuota`/`LimitRange` on the offending namespace, no namespace-level burst throttling, shared node pools without tenant isolation, and insufficient platform-level dashboards to detect runaway consumption before impact.
- **Define tiered remediation:** Immediate — apply enforced quotas and priority classes to all tenant namespaces retroactively; short-term — implement Karpenter node pool isolation for Tier-1 tenants; long-term — build a self-service quota request workflow with approval gates so quota increases require explicit review.
- **Instrumentation as a forcing function:** Add per-namespace resource saturation alerts (CPU/memory request ratio > 85% of quota) and expose a tenant-facing dashboard so teams self-police before they hit limits; visibility changes behavior.
- **Communicate changes transparently:** Send a platform bulletin to all 60 teams explaining the new controls, the rationale, and the migration path — teams that feel blindsided by quota enforcement become adversaries; teams that understand the why become collaborators.
- **Measure success:** Track time-to-detect noisy-neighbor incidents and cross-tenant impact events as platform KPIs in subsequent quarters; present trend data to leadership to demonstrate the retrospective produced durable improvement.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes admission control policy-as-code at scale — ensuring policy coverage is comprehensive, testable, and doesn't become a delivery bottleneck?

**Architecture and enforcement strategy:**

- **Policy engine selection:** Deploy either Kyverno or OPA/Gatekeeper as the admission webhook layer; prefer Kyverno for Kubernetes-native teams (policies are CRDs with familiar syntax) and Gatekeeper/Rego for organizations with existing OPA investment — either must run in HA (3+ replicas) with `failurePolicy: Fail` only on namespaces that have passed policy bootstrapping.
- **Policy-as-code in GitOps:** Store all policies in a central Git repository managed by the platform team; use ArgoCD or Flux to synchronize policy CRDs to all clusters — policy changes go through PR review, automated testing, and staged rollout (audit → warn → enforce) before reaching production.
- **Graduated enforcement modes:** Use `audit`/`warn` modes for new policies during a 2-week observation period, generate reports on violations, work with tenant teams to remediate, then flip to `enforce` — this eliminates surprise breakage and builds trust with application teams.
- **Automated policy testing:** Use `kyverno test` or `conftest` in CI pipelines to unit-test policies against known-good and known-bad manifest fixtures; prevent policy regressions from reaching clusters the same way application teams prevent code regressions.
- **Policy coverage taxonomy:** Organize policies into mandatory-security (PSS enforcement, no `hostPID`, required IRSA labels), recommended-reliability (resource requests/limits, PDB presence, liveness probe), and advisory-cost (image tag pinning, oversized request detection) tiers with different enforcement levels per tier.
- **Avoid bottleneck:** Empower application teams to run a local policy validation step in their own CI (`kyverno apply` against their manifests) so they discover violations before opening PRs — the platform team reviews policy changes, not individual workload exceptions, keeping the team from becoming a gate.


---

## 🗓️ Added 2026-12-25 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-25 20:24 -->

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod topology spread constraints at scale — ensuring high availability across zones without over-provisioning?

**Model Answer:**

Topology spread constraints (`topologySpreadConstraints`) are the primary mechanism for distributing pods across failure domains, but at scale they interact subtly with the scheduler, autoscaler, and node provisioner in ways that require deliberate design:

- **Default enforcement via admission webhooks or Kyverno/OPA:** Inject `topologySpreadConstraints` as a mutating default for all Deployments and StatefulSets that don't already declare them, targeting `topology.kubernetes.io/zone` with `maxSkew: 1` and `whenUnsatisfiable: ScheduleAnyway` as a safe baseline; escalate to `DoNotSchedule` only for HA-critical tiers.
- **Karpenter integration:** Karpenter respects topology spread constraints natively — ensure `NodePools` cover all three (or N) AZs with equivalent instance family availability; mismatched capacity in a zone causes the scheduler to relax `DoNotSchedule` constraints silently, so monitor `pod_scheduling_duration_seconds` and unschedulable events.
- **Avoid over-provisioning traps:** A `maxSkew: 1` with `DoNotSchedule` and 3 AZs forces replica counts to be multiples of 3 or causes pending pods — document this in platform guidance and use `minReplicas` policy in admission to enforce even distribution.
- **Multi-dimension spreading:** For large services, combine zone spread with node spread (`kubernetes.io/hostname`) to protect against single noisy-neighbor nodes; use `matchLabelKeys: [pod-template-hash]` (GA in 1.29) to scope spreading to the current rollout only, preventing cross-revision skew.
- **Observability:** Export `kube_pod_info` with zone labels via kube-state-metrics; build a Grafana dashboard showing pod-per-zone distribution per Deployment so teams can self-diagnose imbalance after node failures or rollouts.
- **Rebalancing:** Kubernetes does not rebalance after a zone recovers — implement a periodic `Descheduler` job with the `RemovePodsViolatingTopologySpreadConstraint` strategy to restore balance after node churn without disrupting PDBs.

---

### Q: A production EKS cluster's pods are intermittently failing with `transport: Error while dialing: dial tcp <node-IP>:10250: connect: connection refused` errors appearing in control-plane logs and causing readiness probe failures — how do you systematically diagnose and resolve this?

**Model Answer:**

Port 10250 is the kubelet API port; connection refusals from the control plane indicate the kubelet process is unreachable or crashing on specific nodes:

1. **Isolate affected nodes:** Correlate the failing node IPs with `kubectl get nodes` status — nodes where kubelet is crashing may show `NotReady` transiently or cycle between `Ready` and `NotReady`; check `kubectl describe node <node>` for `KubeletNotReady` conditions and event timestamps.
2. **Kubelet process health:** SSH or use SSM Session Manager to the node; run `systemctl status kubelet` and `journalctl -u kubelet -n 200 --no-pager` — common causes include kubelet OOM-killed by the OS (check `dmesg | grep -i oom`), certificate rotation failures (look for `x509` or `certificate has expired` in kubelet logs), or cgroup driver mismatch after an AMI update.
3. **Security group audit:** Verify the node security group allows inbound TCP 10250 from the EKS control plane security group — this is a managed rule but can be accidentally removed; check `aws ec2 describe-security-groups` for the node SG's inbound rules.
4. **Kubelet certificate rotation:** EKS rotates kubelet server certificates automatically, but if the node has been running longer than the certificate validity period with a network partition, rotation may have failed; check `/var/lib/kubelet/pki/` for certificate expiry with `openssl x509 -in kubelet-server-current.pem -noout -dates`.
5. **Resource exhaustion:** A node under extreme CPU or memory pressure may have the kubelet itself evicted or throttled — check `node_cpu_utilization` and `node_memory_utilization` in CloudWatch Container Insights around the incident window; tune kubelet `--kube-reserved` and `--system-reserved` to protect the kubelet process from workload pressure.
6. **Remediation:** For crashing kubelets, cordon and drain the node, terminate it to allow ASG/Karpenter to replace it, and open a post-mortem on root cause; add a CloudWatch alarm on `node_status_condition{condition="Ready",status="false"}` to detect this class of failure proactively.

---

### Q: How do you design an EKS strategy for managing and enforcing workload-level Kubernetes image supply-chain security — ensuring all container images are signed, scanned, and from approved registries?

**Model Answer:**

Image supply-chain security spans build-time, registry, and runtime enforcement and must be automated to be effective at scale:

- **Registry allowlisting via admission control:** Use Kyverno `ClusterPolicy` or OPA Gatekeeper constraints to reject any Pod whose `image` field does not match approved registry prefixes (e.g., `<account>.dkr.ecr.<region>.amazonaws.com/`); this prevents teams from accidentally pulling public images in production.
- **Image signing with Sigstore/Cosign:** Integrate `cosign sign` into CI pipelines (GitHub Actions, CodePipeline) using AWS KMS-backed keys — the signature is stored as an OCI artifact in the same ECR repository; enforce signature verification at admission using the Kyverno `verifyImages` rule, which calls Cosign's verification logic with the KMS public key reference.
- **ECR image scanning:** Enable ECR Enhanced Scanning (powered by Inspector v2) on all repositories — it provides continuous CVE scanning including OS and language package dependencies; configure EventBridge rules to route `FINDING_SEVERITY_CRITICAL` events to SNS/PagerDuty and optionally to a Lambda that patches a Kubernetes annotation or fires a Kyverno background scan to identify running containers with the affected digest.
- **Digest pinning policy:** Enforce image digest (SHA256) references rather than mutable tags via a Kyverno mutating policy that rewrites `image: myapp:latest` to its current digest at admission time — this guarantees immutability and makes the running image auditable.
- **SBOM generation and storage:** Generate SBOMs (Syft, AWS Inspector SBOM export) for every image at build time and attach them as OCI attestations to the ECR image; store SBOMs in S3 for compliance audit trails and license scanning.
- **Runtime enforcement:** Deploy Falco with ECR-aware rules to detect if a running container's image digest differs from what was admitted (e.g., after a socket-level image swap attempt); alert and optionally auto-kill the offending pod.
- **Developer experience:** Provide a "golden base image" catalog in an internal ECR namespace with pre-scanned, pre-signed images, reducing friction for teams to comply while keeping the platform secure by default.

---

### Q: Behavioral — Your organization adopts EKS at scale and the security team demands that every workload use IAM Roles for Service Accounts (IRSA), but six months later an audit reveals that dozens of pods are still using node IAM role credentials — how do you identify, remediate, and prevent this going forward?

**Model Answer:**

This is a governance gap that requires detective, corrective, and preventive layers working together:

- **Detection first:** I'd use a combination of CloudTrail and AWS Config to find the gap — CloudTrail events where `userIdentity.type == "AssumedRole"` and the assumed role ARN matches a node instance profile (not a pod-specific IRSA role) reveal pods using node credentials; additionally, deploy a `kube-state-metrics`-based check or a Falco rule that alerts when a pod makes an IMDS call to `169.254.169.254` without a projected service account token being mounted.
- **Cluster-side detection:** Query all running pods for those missing a projected token volume (`kubectl get pods -A
