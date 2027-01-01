# Agent Changelog

Daily log of content appended by the interview-prep monitoring agent.

## Run · 2026-08-15 12:44:05

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (5353 chars)
- How do you design multi-tenant isolation in EKS when multiple teams or customers share the same cluster?
- Walk me through how you would troubleshoot intermittent pod-to-pod connectivity failures in a VPC CNI-based EKS cluster.
- Compare the trade-offs between using AWS Fargate for EKS versus managed EC2 node groups. When would you choose each?
- Describe your approach to GitOps-based continuous delivery on EKS. What tooling choices would you make and what failure modes do you guard against?

_Committed & pushed: no_

## Run · 2026-08-29 16:32:37

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (5729 chars)
- How do you design a cost-optimised EKS compute strategy using Spot Instances, and how do you handle interruptions gracefully?
- Walk me through how you secure the EKS API server and the data plane network, from IAM through to pod-level controls.
- How do you architect observability for a large EKS fleet — metrics, logs, and traces — without creating runaway cost or operational toil?
- Tell me about a time an EKS upgrade caused a production incident. What happened, what was your remediation, and what did you change permanently?

_Committed & pushed: yes_

## Run · 2026-08-30 18:24:18

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7257 chars)
- How do you design a secure, scalable EKS networking architecture — including CNI choice, network policies, and ingress — for a highly regulated environment?
- Walk me through how you would implement robust secrets management for workloads running in EKS, and what the failure modes of each approach are.
- Describe how you would architect EKS cluster autoscaling in 2024 — Cluster Autoscaler versus Karpenter — and when each is appropriate.
- A team reports that their pods are experiencing intermittent "OOMKilled" events, but the application developers insist memory usage looks fine in their profiling tools. How do you systematically diagnose and resolve this?

_Committed & pushed: yes_

## Run · 2026-08-31 20:38:51

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7067 chars)
- How do you design a highly available, cross-region EKS strategy for a workload that requires near-zero RTO and RPO?
- Walk me through how you would harden an EKS cluster to meet CIS Benchmark and SOC 2 requirements without crippling developer velocity.
- Explain how EKS Pod Identity (the newer mechanism) differs from IRSA, and when you would migrate to it.
- A critical microservice on EKS is experiencing high tail latency (p99) during peak load but p50 is fine. How do you systematically diagnose and resolve it?

_Committed & pushed: yes_

## Run · 2026-09-01 18:09:00

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (6696 chars)
- How do you approach EKS cluster autoscaling — and when would you choose Karpenter over Cluster Autoscaler?
- Walk me through how you would harden EKS workloads to meet CIS Kubernetes Benchmark and SOC 2 requirements without blocking developer velocity.
- A deployment rollout on EKS is causing cascading failures because the new pods pass readiness checks but start returning 5xx errors under real traffic seconds later. How do you diagnose and prevent this?
- How do you design an EKS IAM strategy using IRSA and EKS Pod Identity, and what are the security pitfalls to avoid?

_Committed & pushed: yes_

## Run · 2026-09-02 18:24:43

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (6349 chars)
- How do you design and manage EKS control-plane and data-plane upgrades at scale with minimal disruption?
- Walk me through how you would debug and resolve an EKS networking issue where pods on different nodes cannot communicate intermittently.
- How do you design an EKS secret management strategy that satisfies both security and developer-experience requirements?
- A cost audit reveals your EKS workloads are consuming 60% more compute than capacity planning predicted. How do you investigate and remediate over-provisioning?

_Committed & pushed: yes_

## Run · 2026-09-03 18:19:53

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (6783 chars)
- How do you design an EKS storage strategy for stateful workloads, and what are the trade-offs between the available volume options?
- Walk me through how you would design and enforce a supply-chain security posture for container images running on EKS.
- Your EKS cluster's API server starts returning 429/503 errors intermittently during business hours. How do you diagnose and resolve this?
- How do you design an EKS service mesh strategy, and when is a service mesh the wrong answer?

_Committed & pushed: yes_

## Run · 2026-09-04 18:03:58

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7931 chars)
- How do you design an EKS pod security strategy post-PodSecurityPolicy deprecation, and what controls do you layer together?
- Your EKS cluster nodes are joining but pods remain in "Pending" with no scheduler events. How do you systematically diagnose and resolve this?
- How do you design an EKS disaster recovery strategy that accounts for both the control plane and stateful workload data, and how do you validate it?
- A security audit finds that several EKS workloads are making unexpected AWS API calls outside their intended permissions. How do you investigate the blast radius and harden the environment going forward?

_Committed & pushed: yes_

## Run · 2026-09-05 17:07:37

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7360 chars)
- How do you design an EKS networking strategy for IPv6, and what are the operational trade-offs compared to IPv4?
- How do you design an EKS add-on and cluster configuration drift-prevention strategy at scale?
- A newly onboarded EKS cluster in a regulated industry fails a CIS Kubernetes Benchmark scan. How do you systematically remediate it without breaking running workloads?
- How do you design an EKS strategy for machine-learning inference workloads that require GPU nodes, and what are the key operational pitfalls?

_Committed & pushed: yes_

## Run · 2026-09-06 17:30:01

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (6605 chars)
- How do you design an EKS ingress strategy at scale, and what are the trade-offs between the AWS Load Balancer Controller, NGINX, and Gateway API?
- Your EKS cluster's DNS resolution is intermittently timing out under load. How do you systematically diagnose and resolve this?
- How do you design an EKS workload identity and supply-chain security strategy to meet SLSA Level 3 requirements?
- A large EKS cluster is experiencing node-level "NotReady" flapping on a subset of nodes every few hours, but the nodes recover without manual intervention. How do you diagnose the root cause?

_Committed & pushed: yes_

## Run · 2026-09-07 18:59:11

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7877 chars)
- How do you design an EKS cluster networking strategy to support PrivateLink-based communication between clusters and external AWS services, and what are the operational pitfalls?
- Your EKS pods intermittently lose connectivity to an RDS Aurora cluster for 30–60 seconds, then self-recover. How do you diagnose and eliminate the root cause?
- How do you design an EKS platform team operating model — including cluster fleet topology, self-service developer experience, and guardrails — for an organisation with 50+ engineering teams?
- Walk me through how you would implement and operationalise fine-grained network segmentation for EKS workloads using both Kubernetes NetworkPolicy and AWS-native controls, and explain where each layer is insufficient alone.

_Committed & pushed: yes_

## Run · 2026-09-08 18:17:30

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8045 chars)
- How do you design an EKS cluster bootstrap and node initialisation strategy to ensure nodes are security-hardened and configuration-compliant before they accept workloads?
- How do you design an EKS strategy for batch and queue-driven workloads — such as data-processing pipelines — and what are the trade-offs between Kubernetes Jobs, Kueue, and purpose-built AWS services like AWS Batch?
- A security team reports that a compromised pod in your EKS cluster has attempted a lateral movement attack by querying the EC2 Instance Metadata Service (IMDS) to harvest node IAM credentials. How do you contain the incident and harden the cluster long-term?
- How do you design an EKS platform for regulated financial services workloads that must comply with PCI-DSS and achieve sub-100 ms p99 latency SLAs simultaneously — and where do compliance and performance requirements conflict?

_Committed & pushed: yes_

## Run · 2026-09-09 18:17:56

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7081 chars)
- How do you design an EKS cluster observability strategy for cost attribution and chargeback across multiple teams sharing a cluster?
- A critical EKS workload shows correct pod logs but customers report partial request failures that never appear in application traces. How do you diagnose and resolve gaps in your distributed tracing pipeline?
- How do you design an EKS platform to support safe, progressive multi-cluster canary releases where traffic is shifted across clusters rather than within a single cluster?
- Describe a time you had to make a significant architectural decision on EKS under uncertainty, where the right answer wasn't clear. How did you frame the decision and what was the outcome?

_Committed & pushed: yes_

## Run · 2026-09-10 18:04:15

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7796 chars)
- How do you design an EKS strategy for Windows node workloads running alongside Linux nodes, and what are the key operational constraints?
- A team's EKS workload passes all load tests in staging but suffers from severe thundering-herd startup failures in production during a cold deployment. How do you diagnose and remediate this?
- How do you design an EKS cluster topology and scheduling strategy to support strict data-residency requirements where certain workloads must never leave a specific AWS Availability Zone?
- Describe how you would design an EKS-based platform to support secure, isolated development environments (per-developer or per-feature-branch) without runaway cost or cluster sprawl.

_Committed & pushed: yes_

## Run · 2026-09-11 18:09:47

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8228 chars)
- How do you design an EKS cluster strategy for extremely latency-sensitive workloads — such as high-frequency trading or real-time bidding — where microsecond-level jitter is unacceptable?
- A cluster operator reports that Karpenter is repeatedly launching and terminating nodes in a tight loop — "thrashing" — causing instability and elevated AWS costs. How do you diagnose and resolve this?
- How do you design an EKS platform to support safe, zero-downtime schema migrations for stateful services that use relational databases, where both old and new pod versions coexist during a rolling deployment?
- Describe how you would design an EKS platform governance model — including policy guardrails, admission controls, and audit mechanisms — for a large enterprise with hundreds of development teams operating under a hub-and-spoke cluster topology.

_Committed & pushed: yes_

## Run · 2026-09-12 17:41:03

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8182 chars)
- How do you design an EKS strategy for graceful pod disruption during node maintenance, and what are the common failure modes that cause SLA breaches?
- A multi-tenant EKS cluster starts hitting the 110-pod-per-node limit on several nodes, causing scheduling failures. How do you systematically address this without emergency cluster expansion?
- How do you design an EKS strategy for handling API deprecations across Kubernetes minor-version upgrades, and what governance mechanisms prevent deprecated APIs from blocking future upgrades?
- Describe how you would design an EKS-based platform to support a SaaS product where each customer requires a dedicated, isolated Kubernetes namespace with guaranteed resource quotas — and the customer count is expected to grow from 50 to 5,000 over 18 months.

_Committed & pushed: yes_

## Run · 2026-09-13 17:54:43

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (5994 chars)
- How do you design an EKS strategy for handling control-plane audit log volume at scale without incurring runaway CloudWatch costs?
- How do you design an EKS platform to enforce and validate resource quotas and admission policies as a hard multi-team governance boundary, and what breaks when you get it wrong?
- A blue/green cluster migration on EKS (moving workloads from an old cluster to a new one) is running weeks behind schedule and causing escalating risk. How do you diagnose the bottleneck and recover the programme?
- How do you design an EKS strategy for running and securing AI/LLM inference workloads that have large model artefacts, long startup times, and unpredictable per-request latency profiles?

_Committed & pushed: yes_

## Run · 2026-09-14 19:43:52

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7006 chars)
- How do you design an EKS strategy for handling IPv4 exhaustion in large VPCs, and what are the trade-offs between the available CIDR-extension approaches?
- A senior engineer proposes replacing all EKS managed node groups with fully self-managed node groups to gain more control. How do you evaluate and respond to this proposal?
- How do you design an EKS strategy for compliance-driven image scanning and runtime threat detection, and what are the gaps that each tool layer leaves?
- Describe how you would design the EKS cluster RBAC model for a platform team that must grant developers self-service access without allowing privilege escalation.

_Committed & pushed: yes_

## Run · 2026-09-15 18:42:28

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7473 chars)
- How do you design an EKS strategy for control-plane scalability when running thousands of Custom Resource Definitions and high-volume operators, and what are the failure modes to watch for?
- A team has enabled the EKS VPC CNI's network policy controller, but pods that should be isolated are still communicating freely. How do you systematically diagnose and fix this?
- How do you design an EKS platform to support tenant-level egress control — ensuring different teams' pods exit to the internet through different NAT Gateways or egress IPs — and what are the trade-offs?
- Describe how you would architect and operate an EKS cluster fleet upgrade program across 50+ clusters with varying team ownership, and what governance mechanisms prevent clusters from falling critically behind on Kubernetes versions.

_Committed & pushed: yes_

## Run · 2026-09-16 18:38:38

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7299 chars)
- How do you design an EKS strategy for handling cluster-level secrets rotation without causing application downtime, and what are the common failure modes?
- How do you design an EKS strategy for high-churn, short-lived job workloads — such as CI runners or ephemeral build environments — and what are the scaling and cost trade-offs?
- A multi-team EKS cluster is experiencing intermittent scheduling failures where pods sit in "Pending" despite nodes appearing to have sufficient CPU and memory. How do you systematically diagnose and resolve this?
- Describe a situation where you had to advocate against a business stakeholder's preferred EKS architectural decision. How did you handle the disagreement and what was the outcome?

_Committed & pushed: yes_

## Run · 2026-09-17 18:48:00

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7999 chars)
- How do you design an EKS strategy for handling node-level kernel and OS vulnerabilities on Bottlerocket and Amazon Linux 2023 managed nodes, and what are the operational trade-offs?
- A team reports that their EKS workload's HorizontalPodAutoscaler is not scaling despite CPU metrics being well above the target threshold. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for cost-optimised, resilient use of Spot Instances for production workloads, and what failure modes must you explicitly engineer against?
- Describe how you would lead a post-incident review after a major EKS outage, and what systemic changes you would drive to prevent recurrence. Walk through a realistic example.

_Committed & pushed: yes_

## Run · 2026-09-18 18:03:42

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8168 chars)
- How do you design an EKS strategy for etcd health and API server request throttling as the cluster scales to thousands of nodes and tens of thousands of objects?
- A team wants to use EKS Fargate exclusively for all workloads to eliminate node management overhead. What are the architectural constraints you would surface before approving this, and under what conditions would you push back?
- How do you design an EKS multi-cluster fleet management strategy, including config synchronisation, policy enforcement, and visibility, without creating an unmanageable operational burden?
- Describe how you would conduct and structure a blameless post-mortem after a customer-impacting EKS incident, and how you translate its findings into durable architectural improvements rather than one-off fixes.

_Committed & pushed: yes_

## Run · 2026-09-19 17:45:33

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7533 chars)
- How do you design an EKS strategy for cross-cluster service discovery and traffic routing without a full service mesh?
- A team wants to adopt GitOps with Flux or Argo CD on EKS, but the cluster manages sensitive production workloads. What security boundaries and operational safeguards do you enforce?
- How do you design an EKS strategy for handling long-running, stateful gRPC streaming connections through AWS Load Balancer infrastructure, and what failure modes must you plan for?
- Describe how you would lead a blameless post-mortem after a major EKS production incident, and what structural outputs you expect to drive lasting improvement.

_Committed & pushed: yes_

## Run · 2026-09-20 17:55:56

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7024 chars)
- How do you design an EKS strategy for managing cluster upgrades at scale across a large fleet with minimal blast radius and zero unplanned downtime?
- A pod in your EKS cluster is consuming unbounded memory and triggering OOMKill repeatedly, but the owning team insists their application is functioning correctly. How do you investigate and resolve this systematically?
- How do you design an EKS strategy for federated identity and cross-account workload access without distributing long-lived credentials?
- Describe how you would design an EKS platform to support developer self-service namespace provisioning while maintaining hard security and cost guardrails.

_Committed & pushed: yes_

## Run · 2026-09-21 19:51:58

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7771 chars)
- How do you design an EKS strategy for managing and securing the AWS VPC CNI plugin at scale, including custom networking, prefix delegation, and security group per pod?
- A production EKS deployment using Argo CD suddenly has hundreds of applications flipping to "OutOfSync" simultaneously with no recent git commits. How do you diagnose and resolve this?
- How do you design an EKS strategy for cluster autoscaling decisions when workloads have highly heterogeneous resource profiles — mixing CPU-heavy, memory-heavy, and GPU jobs on the same cluster?
- Describe a situation where an EKS platform you owned suffered an unexpected outage caused by a dependency you did not control. What happened, how did you respond, and what architectural changes did you make afterward?

_Committed & pushed: yes_

## Run · 2026-09-22 18:29:30

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (6938 chars)
- How do you design an EKS strategy for webhook-heavy clusters where validating and mutating admission webhooks become a reliability and latency bottleneck?
- A team migrates a stateful EKS workload from a single large StatefulSet to multiple smaller StatefulSets for operational flexibility, and immediately observes that persistent volume provisioning is intermittently failing with "volume node affinity conflict." How do you diagnose and resolve this?
- How do you design an EKS strategy for managing cluster-level network egress costs, particularly inter-AZ data transfer charges that are invisible until the AWS bill arrives?
- Describe how you would handle a situation where a platform team needs to deprecate and remove a widely used internal Kubernetes Custom Resource Definition (CRD) that dozens of tenant teams depend on.

_Committed & pushed: yes_

## Run · 2026-09-23 18:49:58

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7260 chars)
- How do you design an EKS strategy for handling service account token projection and audience validation to prevent cross-service token misuse?
- A Karpenter-provisioned node fails to join the EKS cluster within the registration timeout window, causing workload scheduling delays. How do you diagnose and remediate this systematically?
- How do you design an EKS strategy for zero-trust pod-to-pod communication within a cluster, and what are the practical limitations of each enforcement layer?
- Describe how you would design a disaster recovery (DR) strategy for an EKS-hosted platform with an RTO of 30 minutes and RPO of 5 minutes, and what are the hardest parts to achieve in practice?

_Committed & pushed: yes_

## Run · 2026-09-24 18:49:39

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7599 chars)
- How do you design an EKS strategy for managing and securing Helm releases at scale across a multi-team cluster fleet, and what governance controls prevent configuration drift?
- A node in your EKS cluster is marked "Ready" by the Kubernetes API but workloads on it are silently dropping requests. How do you systematically identify and remediate the root cause?
- How do you design an EKS strategy for managing cluster add-on lifecycle — such as CoreDNS, kube-proxy, and VPC CNI — to avoid version skew and reduce toil across a large cluster fleet?
- Describe a situation where you identified a systemic EKS reliability risk that was not on anyone's radar. How did you surface it, build alignment, and drive remediation?

_Committed & pushed: yes_

## Run · 2026-09-25 19:07:33

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8005 chars)
- How do you design an EKS strategy for managing and rotating mTLS certificates for service-to-service communication without a full service mesh, and what are the operational failure modes?
- A team running EKS reports that their pods are being evicted at a high rate during business hours despite nodes showing available memory in `kubectl describe node`. What is your diagnostic and remediation approach?
- How do you design an EKS strategy for multi-region active-active workloads where both regions must serve writes simultaneously, and what are the irreducible distributed-systems constraints you must communicate to stakeholders?
- Describe a situation where a cost optimisation initiative on EKS had unintended reliability consequences, and how you detected, resolved, and institutionalised learnings from it.

_Committed & pushed: yes_

## Run · 2026-09-26 18:17:29

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (6998 chars)
- How do you design an EKS strategy for managing and enforcing Pod Security Standards (PSS) across a multi-team cluster fleet, and what are the operational gaps left by the built-in admission controller?
- A team reports that their EKS service's P99 latency spikes sharply every 30 minutes like clockwork, even under constant load. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and surfacing Kubernetes events at scale for operational awareness without overwhelming your observability backend?
- Describe a situation where a platform decision you made early in an EKS architecture created significant operational debt later. What would you do differently, and how do you now guard against this class of mistake?

_Committed & pushed: yes_

## Run · 2026-09-27 18:53:25

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7230 chars)
- How do you design an EKS strategy for managing and enforcing fine-grained IAM permissions for workloads using IRSA at scale, and what failure modes should architects anticipate?
- A production EKS cluster's CoreDNS pods are healthy, but intermittent DNS resolution failures are causing cascading service timeouts. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for secure, auditable, and operationally safe `kubectl` access for engineers across multiple teams and clusters, without distributing long-lived kubeconfig credentials?
- Describe a situation where a seemingly routine EKS cluster upgrade caused a production incident that wasn't caught in staging. What systemic controls did you put in place afterward?

_Committed & pushed: yes_

## Run · 2026-09-28 21:03:52

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7172 chars)
- How do you design an EKS strategy for managing and enforcing network segmentation between tenants in a shared cluster using a combination of Kubernetes NetworkPolicy and AWS-native controls?
- A production EKS cluster's Cluster Autoscaler (or Karpenter) is consistently under-provisioning during sudden, sharp traffic spikes, causing 30–60 seconds of pod-pending time before new nodes are ready. How do you diagnose and architect a solution?
- Describe a situation where a change to an EKS cluster's IAM or RBAC configuration caused an unintended privilege escalation. How did you detect it, contain it, and what systemic changes did you make afterward?
- How do you design an EKS strategy for observability data cardinality explosions caused by high-label-count metrics from large-scale workloads, and what are the architectural trade-offs between Prometheus, AMP, and ADOT?

_Committed & pushed: yes_

## Run · 2026-09-29 19:46:58

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8113 chars)
- How do you design an EKS strategy for managing and enforcing resource-based network policies at the AWS level (security groups per pod) alongside Kubernetes-native network policies, and what are the operational pitfalls of running both simultaneously?
- A critical EKS workload is experiencing periodic "context deadline exceeded" errors on API server calls from within the cluster, but external kubectl commands succeed. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing multi-architecture (x86_64 and ARM64/Graviton) node pools within the same cluster, and what are the failure modes teams encounter when they first migrate workloads?
- Describe a situation where you had to re-architect EKS networking mid-flight because the initial design could not support the scale the platform reached. What were the signals, the constraints, and the migration path?

_Committed & pushed: yes_

## Run · 2026-09-30 19:48:27

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7890 chars)
- How do you design an EKS strategy for managing persistent volume lifecycle — including provisioning, resizing, snapshotting, and cross-AZ recovery — for stateful workloads at scale?
- A production EKS cluster running a service mesh (Istio or AWS App Mesh) is exhibiting a sudden increase in 503 errors between two services that were communicating correctly the day before. No application code was changed. Walk me through your investigation.
- How do you design an EKS strategy for managing and enforcing cost allocation and chargeback for shared multi-tenant clusters, and what are the gaps you cannot fully close?
- Describe a situation where you had to design or rescue an EKS cluster that was approaching or hitting Kubernetes API rate limits (client-side 429s), and how you systematically identified and remediated the top throttling sources.

_Committed & pushed: yes_

## Run · 2026-10-01 20:05:52

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7984 chars)
- How do you design an EKS strategy for managing and enforcing OPA/Gatekeeper or Kyverno policy-as-code at scale across a multi-team cluster fleet, and how do you handle policy drift and exemption management?
- A production EKS workload suddenly shows a large number of pods stuck in "Terminating" for hours. The owning team has already tried `kubectl delete pod --force`. Walk through your systematic diagnosis and resolution approach.
- How do you design an EKS strategy for managing cluster-level audit log ingestion, retention, and alerting without incurring runaway costs as cluster scale and API call volume grow?
- Describe a situation where you had to design or significantly evolve the EKS platform team's operating model — including on-call, SLO ownership, and the boundary between platform and application teams. What were the hardest organisational trade-offs?

_Committed & pushed: yes_

## Run · 2026-10-02 19:44:42

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (6752 chars)
- How do you design an EKS strategy for managing IPv4 address exhaustion in large-scale clusters, and what are the trade-offs between available mitigation approaches?
- A production EKS cluster's AWS Load Balancer Controller stops reconciling Ingress objects after a routine IAM policy update. Services are unreachable for newly deployed applications. How do you diagnose and recover?
- How do you design an EKS strategy for managing workload identity at the boundary between Kubernetes and on-premises systems that cannot use AWS IAM, and what are the security controls you apply?
- Describe a situation where you had to make a significant architectural trade-off between EKS operational simplicity and security posture under business time pressure. What did you decide, and what did you do to manage the residual risk?

_Committed & pushed: yes_

## Run · 2026-10-03 18:32:01

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7548 chars)
- How do you design an EKS strategy for managing and enforcing image supply-chain security — from build to runtime — across a multi-team cluster fleet?
- A production EKS cluster's VPC CNI (aws-node) DaemonSet is exhausting ENI and IP address capacity on nodes, causing new pods to remain in "ContainerCreating" indefinitely. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing cluster-level API server availability and request prioritisation when a runaway controller or batch job floods the API server with requests?
- Describe a situation where you had to design or justify a move from a shared multi-tenant EKS cluster to dedicated per-team clusters, or vice versa. What drove the decision and what did you learn?

_Committed & pushed: yes_

## Run · 2026-10-04 18:31:42

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8434 chars)
- How do you design an EKS strategy for managing and enforcing namespace-level resource quotas and LimitRanges across a large multi-team cluster without becoming a bottleneck to team velocity?
- A security audit finds that several EKS workloads are sharing a single IAM role via IRSA, granting them collectively more permissions than any individual workload needs. How do you remediate this at scale without causing service disruption?
- How do you design an EKS strategy for graceful node termination that ensures zero in-flight request loss during Spot reclamation, cluster autoscaler scale-in, or rolling node group upgrades?
- Describe a situation where you had to design or enforce a migration from kube-proxy iptables mode to a more scalable networking data plane (e.g., eBPF/Cilium) on a live EKS cluster. What were the risks, and how did you manage them?

_Committed & pushed: yes_

## Run · 2026-10-05 21:48:59

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8630 chars)
- How do you design an EKS strategy for managing workload disruption budgets (PodDisruptionBudgets) at scale to prevent cascading unavailability during cluster maintenance or node recycling events?
- A high-throughput EKS workload suddenly begins experiencing elevated TCP connection reset errors after AWS announced an underlying EC2 instance type retirement and nodes were automatically migrated. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing secrets rotation — including database credentials, API keys, and TLS certificates — with zero application downtime and full auditability?
- Describe a situation where you had to design a strategy to handle EKS control plane API server rate limiting (HTTP 429 / "client-side throttling" errors) caused by a proliferation of controllers and operators running in the cluster.

_Committed & pushed: yes_

## Run · 2026-10-06 19:58:27

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7187 chars)
- How do you design an EKS strategy for managing node-level kernel and OS-level tuning (sysctl, ulimits, hugepages) for performance-sensitive workloads without violating Pod Security Standards?
- A production EKS cluster's Horizontal Pod Autoscaler is oscillating — scaling up and immediately back down in rapid cycles — causing repeated pod churn and degraded service availability. How do you diagnose and resolve this?
- Describe a situation where you had to justify and implement an EKS control plane logging and observability strategy to satisfy a regulatory compliance requirement (e.g., PCI-DSS, SOC 2, or FedRAMP). What architectural decisions did you make and what were the hardest trade-offs?
- How do you design an EKS strategy for managing and enforcing topology-aware scheduling — including AZ spread, node affinity, and pod topology spread constraints — to maximise both availability and cost efficiency simultaneously?

_Committed & pushed: yes_

## Run · 2026-10-07 20:24:40

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8008 chars)
- How do you design an EKS strategy for managing etcd-backed Kubernetes object bloat — such as excessive ConfigMaps, Secrets, and Events — to prevent API server degradation at scale?
- A blue/green EKS cluster upgrade is underway and traffic has been shifted to the green cluster, but post-cutover you observe that the green cluster's Service accounts are not inheriting the correct IRSA annotations from the blue cluster. How do you diagnose and prevent this class of migration failure?
- How do you design an EKS strategy for managing and enforcing Kubernetes API deprecation across a large cluster fleet ahead of version upgrades, and how do you operationalize this at the platform team level?
- Describe a situation where you had to design or enforce a strategy for managing EKS node group AMI currency — balancing security patching cadence against stability — and what organizational friction you encountered.

_Committed & pushed: yes_

## Run · 2026-10-08 20:29:42

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8066 chars)
- How do you design an EKS strategy for managing and enforcing Pod disruption and termination safety for batch and ML training workloads that cannot tolerate mid-job node preemption?
- A production EKS cluster suddenly shows a sharp rise in `etcd request duration` and API server `watch` event latency. Control-plane metrics are healthy otherwise. How do you diagnose and remediate?
- How do you design an EKS strategy for managing and enforcing GPU resource allocation, isolation, and observability for multi-tenant ML workloads on the same cluster?
- Describe a situation where you had to design or enforce an EKS cluster fleet-wide incident response and forensics capability — including what data you preserved, how you contained blast radius, and what you changed architecturally afterwards.

_Committed & pushed: yes_

## Run · 2026-10-09 19:59:29

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7569 chars)
- How do you design an EKS strategy for managing and enforcing FinOps practices around Spot Instance usage at scale, including handling interruption-driven cost spikes and ensuring workload suitability gates?
- A production EKS cluster's Vertical Pod Autoscaler (VPA) is causing repeated pod evictions and OOMKills in a feedback loop. How do you diagnose and resolve this without disabling VPA entirely?
- How do you design an EKS strategy for managing and enforcing cluster-wide admission control rollout safely — ensuring new webhook policies don't cause unintended deployment failures across teams?
- Describe a situation where EKS cross-account or cross-cluster service mesh federation introduced unexpected latency or reliability problems, and how you resolved it.

_Committed & pushed: yes_

## Run · 2026-10-10 19:07:25

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (6785 chars)
- How do you design an EKS strategy for managing and enforcing cluster-wide egress traffic control to prevent data exfiltration while minimising operational friction for development teams?
- A production EKS cluster's pod startup latency has increased from under 5 seconds to over 90 seconds. Nodes are available and images are cached. Walk through your systematic diagnosis.
- How do you design an EKS strategy for managing and enforcing compliance with data residency and sovereignty requirements when workloads span multiple AWS regions?
- Describe a situation where you had to design or justify an EKS platform's approach to progressive delivery — including canary releases and feature flags — and what architectural trade-offs you encountered.

_Committed & pushed: yes_

## Run · 2026-10-11 19:19:53

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8410 chars)
- How do you design an EKS strategy for managing and enforcing Karpenter node provisioning constraints — including instance-type diversity, capacity reservations, and consolidation — without causing workload instability?
- A multi-team EKS cluster is exhibiting "noisy neighbor" CPU throttling — some teams' workloads are consistently throttled even though node CPU is not saturated. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing cross-cluster service discovery and traffic routing across multiple EKS clusters without relying on a service mesh?
- Describe a situation where you had to design or respond to an EKS control plane throttling incident caused by excessive Kubernetes API server calls from a controller or operator. What was the root cause and how did you resolve it systemically?

_Committed & pushed: yes_

## Run · 2026-10-12 22:23:21

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8254 chars)
- How do you design an EKS strategy for managing and enforcing workload rightsizing continuously — ensuring CPU and memory requests accurately reflect actual consumption without requiring manual intervention?
- A production EKS cluster's Service Account token projections are expiring mid-flight for long-running batch jobs, causing authentication failures against the Kubernetes API and AWS services. How do you diagnose and permanently resolve this?
- How do you design an EKS strategy for managing and enforcing safe, controlled rollout of custom controllers and operators — preventing a buggy operator from destabilising the cluster?
- Describe a situation where EKS node group scaling correctly added capacity, but newly provisioned nodes remained in a `NotReady` state for an extended period, preventing pods from scheduling. How did you diagnose and resolve it?

_Committed & pushed: yes_

## Run · 2026-10-13 20:30:22

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7398 chars)
- How do you design an EKS strategy for managing and enforcing network-level mutual TLS (mTLS) between services at scale, without pushing certificate management complexity onto individual application teams?
- A production EKS cluster is running Fargate profiles for certain workloads, but engineers report that Fargate pods are intermittently failing to start, citing "no nodes available" despite the profile matching correctly. Walk through your diagnosis and resolution approach.
- How do you design an EKS strategy for managing and enforcing cluster-level disaster recovery — including backup, restore, and RTO/RPO targets — for stateful workloads running on EKS?
- Describe a situation where EKS cluster networking performed correctly under normal load but exhibited cascading failures only during a large-scale deployment rollout. What caused it and how did you resolve it?

_Committed & pushed: yes_

## Run · 2026-10-14 19:10:14

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8098 chars)
- How do you design an EKS strategy for managing and enforcing zero-downtime certificate rotation for cluster-internal PKI — including the Kubernetes CA, etcd CA, and service-account signing keys?
- A production EKS cluster's AWS VPC CNI is configured in prefix delegation mode, but pods on certain nodes are intermittently failing to reach endpoints outside the node's subnet. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level chaos engineering — including controlled fault injection into networking, resource pressure, and dependency failures — without compromising cluster stability?
- Describe a situation where an EKS multi-cluster federation or fleet management approach you designed failed to meet operational expectations, and what you changed as a result.

_Committed & pushed: yes_

## Run · 2026-10-15 18:52:46

**1 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8143 chars)
- How do you design an EKS strategy for managing and enforcing workload-level eBPF-based observability — including network flow visibility, syscall tracing, and security event detection — without introducing prohibitive overhead or kernel compatibility risk?
- A production EKS cluster's pod-to-pod gRPC streaming calls are experiencing intermittent half-open connection hangs lasting several minutes, but TCP health checks to the same pods pass cleanly. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing safe, progressive rollout of cluster-wide infrastructure changes — such as CNI upgrades, CoreDNS version bumps, or kube-proxy updates — across a large fleet of clusters with minimal blast radius?
- Describe a situation where you had to diagnose and resolve an EKS cluster where pod scheduling latency increased dramatically after cluster growth, and the root cause was not resource exhaustion but a Kubernetes scheduler or filter plugin performance issue.

_Committed & pushed: yes_

## Run · 2026-10-16 18:37:09

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7709 chars)
- How do you design an EKS strategy for managing and enforcing IRSA (IAM Roles for Service Accounts) at scale across hundreds of microservices, including drift detection and least-privilege enforcement?
- A production EKS cluster's CoreDNS pods are healthy, but a subset of application pods are experiencing 5–30 second DNS resolution delays intermittently. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing secure, auditable, just-in-time (JIT) privileged access to cluster nodes and the Kubernetes API for operators, SREs, and incident responders?
- Describe a situation where EKS cluster upgrades caused unexpected application-level breakage that infrastructure tests did not catch, and how you evolved your upgrade validation strategy as a result.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (4538 chars)
- What is the difference between a Kubernetes Ingress resource and the Gateway API, and when would you choose one over the other?
- Explain the role-oriented model of the Gateway API and how it improves multi-team operations.
- A production Ingress is returning 502 errors intermittently for one service but not others. Walk me through your troubleshooting process.
- How does TLS termination work with Kubernetes Ingress, and what are the security considerations you must address?

_Committed & pushed: yes_

## Run · 2026-10-17 17:45:54

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8338 chars)
- How do you design an EKS strategy for managing and enforcing cluster-level Pod Security Standards (PSS) migration from PodSecurityPolicy (PSP) — including audit, enforcement sequencing, and rollback safety?
- A production EKS cluster's Karpenter NodePool is correctly provisioning nodes, but newly launched nodes are being immediately cordoned and drained by Karpenter within seconds before any pods schedule onto them. What is your diagnostic and remediation approach?
- How do you design an EKS strategy for managing and enforcing safe multi-cluster GitOps — including preventing config drift, managing fleet-wide rollout ordering, and handling partial sync failures across hundreds of clusters?
- Describe a situation where you had to diagnose and resolve an EKS upgrade failure mid-control-plane — where the API server version had been updated but managed node groups were left on the prior Kubernetes version, causing workload instability.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (4173 chars)
- How does the Gateway API's role-oriented model (GatewayClass, Gateway, HTTPRoute) improve multi-tenant cluster management compared to the flat Ingress model?
- Describe a production incident where Ingress annotations diverged between two controllers (e.g., nginx and Traefik) running in the same cluster. How would you prevent and detect this?
- What strategies would you use to achieve canary or traffic-weighted routing with Kubernetes Ingress, and what are the limitations of each approach?
- A team reports intermittent 502 errors during rolling deployments behind an Ingress. Walk through your systematic diagnosis and the architectural changes that would prevent it.

_Committed & pushed: yes_

## Run · 2026-10-18 17:48:35

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7911 chars)
- How do you design an EKS strategy for managing and enforcing safe, automated EKS version upgrades across a large fleet of clusters with minimal toil and blast radius?
- A production EKS cluster is running fine, but after enabling AWS VPC CNI network policy enforcement (via the `aws-network-policy-agent`), roughly 15% of pod-to-pod traffic is being silently dropped. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing stateful workload high availability — including databases, queues, and caches — running inside Kubernetes across multi-AZ topologies?
- Describe a situation where you had to design or respond to a cascading IAM permission failure that took down multiple EKS workloads simultaneously, and what architectural changes you made to prevent recurrence.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5532 chars)
- How would you implement cross-namespace routing with the Gateway API, and what security controls prevent abuse?
- Walk me through how you would debug a situation where an HTTPRoute is accepted by the controller but traffic is still returning 404.
- What are the trade-offs between handling SSL passthrough at the Ingress/Gateway layer versus terminating TLS inside the application pod?
- How do you approach rate limiting and request authentication at the Ingress/Gateway layer, and what changes when you move from Ingress annotations to the Gateway API's extensibility model?

_Committed & pushed: yes_

## Run · 2026-10-19 20:21:21

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7749 chars)
- How do you design an EKS strategy for managing and enforcing workload-level network egress observability and anomaly detection — including detecting unexpected external call patterns, DNS tunneling, and data exfiltration attempts at scale?
- A production EKS cluster's Cluster Autoscaler is consistently making suboptimal scale-down decisions, terminating nodes that still have pods that cannot be rescheduled, causing repeated CrashLoopBackOff and PVC reattachment failures. How do you diagnose and permanently resolve this?
- How do you design an EKS strategy for managing and enforcing multi-tenancy security isolation when multiple internal teams share a single cluster — covering network, RBAC, admission, and compute isolation without requiring per-team clusters?
- Describe a situation where a seemingly correct EKS Ingress configuration using the AWS Load Balancer Controller worked in staging but caused asymmetric routing and session affinity failures in production. How did you diagnose and fix it?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5165 chars)
- How would you debug a situation where an HTTPRoute is correctly configured but traffic is not reaching the backend pods?
- What are the performance and operational trade-offs of running a single shared Ingress controller versus one controller per namespace or team?
- How do you handle certificate lifecycle management for Ingress or Gateway resources at scale, and what can go wrong?
- Walk me through how you would migrate a production workload from Ingress resources to the Gateway API with zero downtime.

_Committed & pushed: yes_

## Run · 2026-10-20 18:54:44

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8140 chars)
- How do you design an EKS strategy for managing and enforcing fine-grained network segmentation between namespaces using a combination of Kubernetes NetworkPolicy and AWS-native controls, and what are the operational trade-offs at scale?
- A production EKS cluster's AWS ALB Ingress is intermittently returning 502 errors to clients during normal operating hours, but target group health checks are passing and pods appear healthy. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level cost attribution and chargeback across dozens of teams sharing a cluster, including compute, networking, and data transfer costs?
- Describe a situation where you had to diagnose and resolve an EKS cluster where Kubernetes Events were flooding the API server, causing control plane degradation across all tenants, and explain the architectural safeguards you put in place afterward.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5809 chars)
- How would you design a blue/green deployment strategy using Gateway API HTTPRoute traffic splitting, and what rollback mechanism would you implement?
- Explain how GatewayClass infrastructure parameters work, and how you would use them to enforce organizational standards across multiple Gateway instances.
- What happens to in-flight requests during an Ingress controller rolling update, and how do you minimize request loss?
- How would you implement and test a WAF policy at the Gateway layer, and what are the operational pitfalls of doing so?

_Committed & pushed: yes_

## Run · 2026-10-21 19:07:20

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8305 chars)
- How do you design an EKS strategy for managing and enforcing workload-level IPv6 migration — including dual-stack transition, service compatibility, and CNI configuration — across a large existing cluster fleet?
- A production EKS cluster's AWS Node Termination Handler (NTH) is correctly intercepting Spot interruption notices, but applications are still seeing dropped in-flight requests during Spot reclamation events. Walk through your systematic diagnosis and remediation approach.
- How do you design an EKS strategy for managing and enforcing multi-cluster fleet observability — including unified metrics, logs, distributed traces, and alerting — without creating centralised observability bottlenecks or unbounded cost?
- Describe a situation where a Kubernetes admission webhook deployed in an EKS cluster caused a cascading control plane availability incident, and explain how you diagnosed, mitigated, and prevented recurrence.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6709 chars)
- How would you configure and operationalize header-based routing with Gateway API HTTPRoute, and what pitfalls should you watch for in production?
- What is GatewayClass and how does its lifecycle affect cluster-wide routing availability?
- How would you handle a scenario where Ingress or HTTPRoute changes are deployed continuously by CI/CD and cause transient 502 errors in production?
- A team reports that their Ingress resource works correctly in one namespace but identical configuration fails silently in another. Walk me through your diagnostic approach.

_Committed & pushed: yes_

## Run · 2026-10-22 19:03:54

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7771 chars)
- How do you design an EKS strategy for managing and enforcing workload-level SBOM (Software Bill of Materials) generation, storage, and policy enforcement across a large cluster fleet?
- A production EKS cluster's aws-load-balancer-controller is healthy, but newly created Ingress objects are silently not receiving an ALB — no address is assigned and no error appears in the Ingress status. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing secure, scalable container image supply chain integrity — covering signing, verification, and provenance — across dozens of teams and hundreds of repositories?
- Describe a situation where a Karpenter-managed EKS cluster performed correctly at steady state but exhibited severe node churn during a rolling deployment, and explain how you diagnosed and resolved it.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6487 chars)
- How would you design an observability stack specifically for Ingress/Gateway-layer traffic, and what signals matter most?
- How do you manage conflicting Ingress or HTTPRoute rules when multiple teams deploy resources targeting the same hostname or path, and how does the Gateway API handle conflict resolution?
- What are the architectural implications of using an external load balancer (e.g., AWS NLB/ALB) in front of an in-cluster Ingress controller versus relying solely on the cloud provider's Ingress controller (e.g., AWS Load Balancer Controller)?
- Walk me through how you would safely migrate a production workload from Kubernetes Ingress to Gateway API HTTPRoute with zero downtime.

_Committed & pushed: yes_

## Run · 2026-10-23 18:53:58

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7694 chars)
- How do you design an EKS strategy for managing and enforcing workload-level graceful shutdown and SIGTERM handling to guarantee zero in-flight request loss during rolling deployments?
- A production EKS cluster's Karpenter-provisioned nodes are consistently failing to register with the API server within the 10-minute node registration timeout, causing repeated node churn. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level FIPS 140-2/3 compliance — including node OS, container runtime, SDK, and network transport layers?
- Describe a situation where EKS pod scheduling appeared correct — pods were `Running` and passing health checks — but end-to-end application latency was severely degraded due to a topology and data-locality mismatch. How did you identify and fix it?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7257 chars)
- How do you configure and enforce HTTPS redirection and HSTS at the Ingress/Gateway layer, and what subtle failure modes exist?
- How does the Gateway API's `ReferenceGrant` resource work, and what attack surface does it close compared to classic Ingress?
- How would you design a multi-region active-active architecture where Kubernetes Gateway API resources are synchronized across clusters, and what consistency problems arise?
- A security audit flags that your Ingress controller pods are running with cluster-admin privileges. How do you remediate this, and what is the minimum permission set the controller actually needs?

_Committed & pushed: yes_

## Run · 2026-10-24 17:50:09

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8222 chars)
- A production EKS cluster's Karpenter-managed nodes are running correctly, but you observe that spot interruption notices are not triggering graceful workload draining before node termination — pods are being killed abruptly. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level resource quota governance across dozens of teams and namespaces — including preventing quota exhaustion cascades, enforcing fair-share allocation, and automating quota lifecycle management?
- Describe a situation where EKS workloads were experiencing intermittent `OOMKilled` events despite pods reporting memory usage well below their configured limits in application metrics. How did you diagnose and resolve the discrepancy?
- How do you design an EKS strategy for managing and enforcing workload-level OpenTelemetry (OTel) instrumentation adoption across a large polyglot microservices fleet — including trace context propagation, collector topology, and preventing observability data loss under load?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6692 chars)
- How do you implement gRPC routing with the Gateway API, and what makes it different from standard HTTP routing?
- What is the role of `parentReference` in Gateway API resources, and how do you use it to scope an HTTPRoute to a specific listener or port?
- How do you handle WebSocket or long-lived HTTP connections through a Kubernetes Ingress or Gateway, and what configuration mistakes cause connection drops?
- A new engineering team wants to expose a service through your shared cluster Gateway but their HTTPRoute is stuck in "Not Accepted" status. Walk me through your diagnostic process.

_Committed & pushed: yes_

## Run · 2026-10-25 18:06:47

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7689 chars)
- How do you design an EKS strategy for managing and enforcing workload-level secrets management at scale — including dynamic secret injection, rotation, and audit — without storing secrets in etcd?
- A production EKS cluster's AWS VPC CNI is running in custom networking mode, but pods on newly launched nodes are failing to start with `NetworkPlugin cni failed to set up pod network: add cmd: failed to assign an IP address to container`. What is your systematic diagnosis and remediation approach?
- How do you design an EKS strategy for managing and enforcing cluster-wide PodDisruptionBudget (PDB) hygiene — ensuring PDBs are present, correctly sized, and never block cluster operations like node drain or upgrades?
- Describe a situation where EKS workloads migrated from self-managed node groups to Karpenter began experiencing unpredictable scheduling latency spikes — pods taking 3–8 minutes to become `Running` — that did not occur with the old node groups. How did you diagnose and resolve it?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6897 chars)
- How do you implement timeout and retry policies in Gateway API, and what are the risks of misconfiguring them?
- A team reports that large file uploads through your Ingress intermittently fail with 413 or time out mid-stream. How do you systematically diagnose and resolve this?
- How do you enforce consistent routing policy across dozens of HTTPRoutes without duplicating configuration in every resource?
- Walk me through a scenario where you must migrate production traffic from a classic Ingress controller to Gateway API with zero downtime. What is your sequencing?

_Committed & pushed: yes_

## Run · 2026-10-26 20:18:36

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8041 chars)
- A production EKS cluster's aws-node (VPC CNI) DaemonSet is healthy, but you are observing a gradual exhaustion of available secondary IP addresses on nodes despite pods not fully consuming the node's ENI capacity. How do you investigate and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level horizontal scaling safety — ensuring HPA and KEDA scalers do not cause thundering-herd restarts, cascade failures, or cost explosions during traffic spikes?
- Describe a situation where an EKS cluster's control plane appeared healthy but kubectl commands intermittently hung for 30–90 seconds before responding. Walk through your investigation and resolution.
- How do you design an EKS strategy for managing and enforcing workload-level init container and sidecar lifecycle safety — ensuring dependency ordering, crash loop prevention, and graceful coordinated shutdown?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6319 chars)
- How do you implement request mirroring (traffic shadowing) with Gateway API, and what are the operational risks?
- How do you integrate external DNS automation with Ingress or Gateway API resources, and what failure modes should you anticipate?
- A Gateway controller is correctly installed, but newly created HTTPRoutes remain in an `Accepted: False` state with reason `NoMatchingParent`. How do you systematically diagnose and resolve this?
- How do you approach capacity planning and autoscaling for an Ingress controller, and what metrics should drive scaling decisions?

_Committed & pushed: yes_

## Run · 2026-10-27 19:49:11

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7735 chars)
- How do you design an EKS strategy for managing and enforcing workload-level topology spread constraints to guarantee high availability across zones and nodes at scale?
- A production EKS cluster's Control Plane logs show a sudden flood of `certificatesigningrequests` from kubelets causing API server saturation. What is the likely root cause and how do you remediate it?
- How do you design an EKS strategy for managing and enforcing workload-level readiness and liveness probe standards to prevent cascading failures during deployments and traffic spikes?
- Describe a situation where an EKS cluster passed all automated compliance scans but was later found to have a significant security gap. What happened and what architectural changes did you make?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6214 chars)
- How do you implement IP-based allowlisting and denylisting at the Ingress/Gateway layer, and what are the limitations of relying on source IP for access control in Kubernetes?
- A canary HTTPRoute is receiving 100% of traffic instead of the intended 10%, even though weights are configured correctly. How do you diagnose and fix this?
- How do you expose TCP or UDP services through the Gateway API, and what are the current maturity and portability constraints you should communicate to stakeholders?
- Describe how you would conduct a blameless post-mortem after an Ingress misconfiguration caused a 30-minute customer-facing outage, and what systemic changes would you propose to prevent recurrence?

_Committed & pushed: yes_

## Run · 2026-10-28 20:04:47

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8015 chars)
- A production EKS cluster's etcd-backed API server is showing increasing p99 request latency (>2 seconds) during peak hours, yet node count and workload count have not significantly changed. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level GPU resource allocation, isolation, and observability at scale — including time-slicing, MIG partitioning, and cost attribution?
- Describe a situation where EKS workloads using AWS Secrets Manager via the Secrets Store CSI Driver began experiencing intermittent pod startup failures in production. How did you diagnose and resolve it?
- How do you design an EKS strategy for managing and enforcing cluster-wide API server admission webhook hygiene — ensuring webhooks do not become single points of failure or introduce latency regressions?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6106 chars)
- How do you implement request/response header mutation at the Gateway API layer, and what are the scoping rules that determine where mutations are applied?
- What is the Gateway API `BackendTLSPolicy` resource, and how does it differ from TLS configuration on the Gateway listener itself?
- How would you design an Ingress/Gateway layer that must satisfy PCI-DSS requirements, and what specific controls map to which components?
- A junior engineer accidentally deleted the `Gateway` resource in production, taking down all HTTPRoutes bound to it. Walk through how you recover quickly and how you prevent recurrence.

_Committed & pushed: yes_

## Run · 2026-10-29 20:04:21

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7885 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes event-driven autoscaling (KEDA) safely at scale — including scaler hygiene, scaling floor/ceiling governance, and preventing runaway scaling cascades?
- A production EKS cluster's Kubernetes API server audit logs show a sustained, high-volume stream of `PATCH` requests against `leases.coordination.k8s.io` from a single controller, causing API server request queue saturation. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level data-plane traffic observability using AWS VPC flow logs, combined with Kubernetes context enrichment, to enable per-workload network forensics?
- Describe a situation where an EKS cluster upgrade from a minor version (e.g., 1.28 → 1.29) caused a previously healthy admission webhook to begin silently rejecting legitimate workload mutations, resulting in deployment failures that bypassed standard rollout monitoring.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6901 chars)
- How do you implement session affinity (sticky sessions) at the Ingress/Gateway layer, and what are the consistency guarantees and failure modes you must account for?
- Explain how the Gateway API's policy attachment model (`ExtensionRef` vs. `targetRef` policies) works, and what problems it solves compared to Ingress annotations.
- A sudden spike in 502 errors is reported, and your Ingress controller logs show upstream connection refused errors. Walk through your systematic diagnosis and remediation steps.
- How do you implement and manage Ingress or Gateway resources using GitOps, and what specific challenges arise that don't exist with other Kubernetes resource types?

_Committed & pushed: yes_

## Run · 2026-10-30 19:51:23

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7785 chars)
- How do you design an EKS strategy for managing and enforcing workload-level pod security context hardening at scale — including `seccompProfile`, `capabilities`, `runAsNonRoot`, and `readOnlyRootFilesystem` — across hundreds of namespaces without breaking existing workloads?
- A production EKS cluster's cross-AZ pod-to-pod traffic costs are significantly higher than expected, despite Topology Aware Routing being enabled. Walk through how you diagnose and resolve this.
- Describe a situation where EKS workloads using IAM Roles for Service Accounts (IRSA) worked correctly in one AWS region but silently failed in a newly launched region, causing AWS SDK calls to return `AccessDenied` errors despite identical Terraform configurations.
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes API client rate-limit safety — preventing individual controllers, operators, or application pods from exhausting API server request quotas and causing cluster-wide control-plane degradation?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6739 chars)
- How do you implement mutual TLS (mTLS) between the Gateway and upstream backend services, and how does this differ from mTLS at the listener level?
- Explain how Gateway API conformance profiles work, and how would you use conformance test results when selecting or upgrading a Gateway controller?
- A production HTTPRoute suddenly starts returning 502s for one specific path prefix. Other paths on the same Gateway are healthy. Walk through your systematic debugging approach.
- How do you model and enforce service-level routing quotas and fair-use policies for multiple tenant teams sharing a single Gateway, and what are the limitations of in-cluster solutions?

_Committed & pushed: yes_

## Run · 2026-10-31 19:05:38

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8152 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes resource requests and limits auto-rightsizing — including VPA adoption, safety guardrails, and continuous feedback loops?
- A production EKS cluster's Service Account Token Volume Projection (OIDC-based IRSA) tokens are intermittently rejected by the AWS STS `AssumeRoleWithWebIdentity` call — pods are failing with `InvalidIdentityToken` errors despite correct IAM role trust policies. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes scheduler extender and custom scheduling logic — including bin-packing, workload-aware placement, and safe scheduler customization at scale?
- Describe a situation where EKS cluster upgrades were executed successfully at the control plane level but caused widespread workload disruption due to deprecated API version removals. How did you detect, remediate, and prevent recurrence?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6889 chars)
- How do you use `ExtensionRef` and policy attachment in Gateway API to integrate custom vendor-specific features without forking core resources?
- What is `HTTPRoute` URL rewriting and path redirection, how do they differ, and what bugs most commonly appear in production?
- How does Kubernetes Ingress or Gateway API interact with `NetworkPolicy`, and what gap exists between L7 routing and L3/L4 network segmentation?
- A junior engineer asks why their HTTPRoute works in the `default` namespace but immediately stops routing traffic when they move it to a new namespace. Walk through every reason this can happen and how you diagnose each.

_Committed & pushed: yes_

## Run · 2026-11-01 19:22:12

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8313 chars)
- A production EKS cluster's Karpenter-managed nodes are launching successfully, but you observe that a significant percentage of pods are landing on nodes that are immediately over-committed on memory within minutes of node registration. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes leader election safety — ensuring distributed controllers and operators do not experience split-brain or thundering-herd leader churn that causes production instability?
- Describe a situation where EKS workloads relying on AWS EFS (via the EFS CSI Driver) began experiencing severe I/O latency and mount failures intermittently. How did you diagnose it, and what architectural changes did you implement?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes finalizer hygiene — preventing stuck namespace deletions, orphaned cloud resources, and finalizer-related deadlocks in production?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6265 chars)
- How does the Gateway API handle backend traffic distribution across endpoints when a Service has multiple pods, and how do you achieve per-request load balancing rather than per-connection?
- Explain how `GRPCRoute` differs from using an `HTTPRoute` with `grpc` protocol hints, and what conformance guarantees exist today for gRPC-specific matching fields.
- A new GatewayClass is deployed by the platform team, but application teams report their HTTPRoutes are being silently ignored by the new controller while the old one still handles traffic. How do you diagnose and resolve this?
- What are the operational implications of Gateway API's "infrastructure vs. application" ownership boundary, and how have you seen this boundary cause friction in real organizations?

_Committed & pushed: yes_

## Run · 2026-11-02 23:00:12

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8332 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes NetworkPolicy-to-security-group (SGPP) migration — ensuring pods transition from namespace-level network controls to fine-grained Security Group per Pod (SGPP) isolation without traffic disruption?
- A production EKS cluster's Kubernetes Jobs and CronJobs are completing successfully per status, but downstream systems report missing or duplicated data artifacts — how do you systematically diagnose and remediate idempotency and exactly-once execution failures at the Job level?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes admission control layering — ensuring Validating and Mutating Webhooks from multiple controllers (Kyverno, OPA Gatekeeper, Istio, AWS ACK) compose safely without conflict, performance degradation, or silent policy gaps?
- Describe a situation where an EKS cluster's node group rolling update (AMI refresh) completed without errors, but a subset of workloads experienced elevated error rates for 10–20 minutes per node replacement cycle — how did you diagnose and permanently fix the disruption pattern?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7286 chars)
- How do you implement request authentication and authorization using Gateway API's policy attachment model, and what are the trade-offs between doing this at the gateway versus delegating to sidecars?
- What is the `Infrastructure` API layer being developed as part of Gateway API's roadmap, and how does it relate to today's GatewayClass and provisioner model?
- A sudden spike of 502 errors appears on a specific HTTPRoute immediately after a backend Deployment rollout. How do you diagnose and fix the issue, and what preventive measures would you put in place?
- How do you think about and implement observability specifically for cross-namespace Gateway API routing, and what unique blind spots appear that don't exist with single-namespace Ingress setups?

_Committed & pushed: yes_

## Run · 2026-11-03 20:47:18

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8538 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes ConfigMap and Secret hot-reload safety — ensuring applications consuming dynamic configuration do not enter split-brain or partial-reload states during updates?
- A production EKS cluster's Kubernetes API server begins returning `429 Too Many Requests` to all clients during a planned GitOps reconciliation wave. How do you diagnose root cause, remediate the immediate incident, and redesign to prevent recurrence?
- Describe a situation where EKS workloads using Amazon RDS via IAM database authentication (token-based) began experiencing intermittent authentication failures, even though the pods' IRSA roles had the correct `rds-db:connect` permission. How did you diagnose and resolve it?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node affinity and taint/toleration governance at scale — preventing scheduling misconfigurations that cause workloads to land on incorrect node classes, violate cost boundaries, or break compliance isolation?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6849 chars)
- How do you implement connection draining and graceful shutdown for an Ingress controller during node maintenance or pod eviction, and what parameters control the behavior?
- What is the difference between `Exact`, `PathPrefix`, and `RegularExpression` path match types in HTTPRoute, and how does the precedence algorithm work when multiple rules could match?
- How would you debug and resolve a situation where cert-manager fails to provision a TLS certificate for a Gateway listener, and the listener remains in a degraded state?
- A platform team wants to allow application teams to customize timeout and retry settings per route without giving them write access to the shared Gateway resource. How do you design the policy delegation model using Gateway API?

_Committed & pushed: yes_

## Run · 2026-11-04 21:03:45

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8019 chars)
- How do you design an EKS strategy for managing and enforcing workload-level cross-cluster service discovery and traffic routing — including failover between clusters in different AWS regions?
- A production EKS cluster's CoreDNS pods are healthy, but workloads are reporting intermittent DNS resolution failures and elevated NXDOMAIN rates. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes RBAC hygiene at scale — including detecting privilege escalation paths, automating role reviews, and preventing over-permissioned service accounts?
- Describe a situation where EKS workloads began experiencing sudden, partial network connectivity failures — some pods could reach external endpoints but others on the same node could not — and how you identified and resolved the root cause.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6776 chars)
- How do you implement request size limiting and body buffering policies at the Gateway/Ingress layer, and how do these settings interact with backend application behavior?
- What is the difference between Gateway API's `Merge` and `Replace` semantics for header modification, and how do conflicts between multiple filters in a single HTTPRoute get resolved?
- How do you safely test and validate Ingress or HTTPRoute changes in production without impacting live users, and what tooling supports this?
- A platform engineer tells you that Gateway API resources in your cluster are "partially implemented"—some features work and others silently do nothing. How do you systematically diagnose which features are supported, and how do you communicate this to application teams?

_Committed & pushed: yes_

## Run · 2026-11-05 21:20:47

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8241 chars)
- How do you design an EKS strategy for managing and enforcing workload-level mutual TLS (mTLS) at scale — including certificate lifecycle, identity bootstrapping, and observability across hundreds of services?
- A production EKS cluster's Persistent Volume Claims backed by AWS EBS (via the EBS CSI Driver) are becoming stuck in `Terminating` state for extended periods after pod deletion. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes API deprecation safety — ensuring that workloads and infrastructure-as-code are proactively validated against upcoming EKS version upgrades?
- Describe a situation where EKS workloads began experiencing sudden, unexplained latency spikes correlated with Kubernetes node scale-out events triggered by Cluster Autoscaler or Karpenter. How did you diagnose and resolve it?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6158 chars)
- How do you implement and test IPv6 and dual-stack support at the Ingress/Gateway layer, and what failure modes are specific to that configuration?
- What is the purpose of the `Infrastructure` field in a `Gateway` spec, and how would you use it to standardize load-balancer provisioning across teams?
- A multi-tenant cluster has HTTPRoutes from different teams occasionally "stealing" hostnames already claimed by another team's route. How does Gateway API's hostname binding model prevent this, and what gaps remain?
- Describe how you would design a Gateway API–based ingress architecture to support hundreds of microservices while keeping control-plane load, API server watch pressure, and reconciliation latency manageable.

_Committed & pushed: yes_

## Run · 2026-11-06 20:42:21

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8256 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod disruption and eviction safety during cluster-wide node recycling events — including Karpenter drift remediation, managed node group AMI refreshes, and voluntary evictions triggered by Cluster Autoscaler?
- A production EKS cluster's Kubernetes control plane metrics show a sustained rise in `apiserver_current_inflight_requests` for `WATCH` requests, eventually causing API server timeouts for controllers and operators. How do you diagnose and remediate this?
- Describe a situation where an EKS multi-tenant cluster's namespace-scoped teams began experiencing cross-namespace data access due to a misconfigured Kubernetes service account and IRSA binding. How did you detect it, contain it, and redesign the guardrails?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes ephemeral container and debug access policies — ensuring developers can perform live pod debugging without compromising runtime security posture or violating compliance requirements?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6487 chars)
- How does Gateway API's `BackendLBPolicy` (or equivalent load-balancing extension) differ from Service-level `kube-proxy` load balancing, and when does each layer apply?
- A GatewayClass has `controllerName` set correctly, but after a controller upgrade the existing Gateways start oscillating between `Accepted: True` and `Accepted: False` every few seconds. What are the likely causes and how do you stabilize the cluster?
- How do you implement and enforce rate limiting at the Gateway layer in a multi-tenant environment, and how do you prevent one tenant's rate-limit configuration from interfering with another's?
- Describe the trust model and security boundary implications of allowing application teams to create their own `Gateway` resources versus restricting them to only creating `HTTPRoute` resources that attach to platform-managed Gateways.

_Committed & pushed: yes_

## Run · 2026-11-07 19:16:08

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7977 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes VerticalPodAutoscaler (VPA) adoption at scale — including safe interaction with HPA, admission risk, and resource recommendation governance?
- A production EKS cluster's AWS Load Balancer Controller is correctly provisioning NLBs, but you observe that pod IP targets registered in target groups become stale during rapid Karpenter scale-in events, causing brief periods of connection errors to end users. How do you diagnose and permanently resolve this?
- Describe a situation where an EKS cluster's GitOps pipeline (Argo CD) was operating normally, but a subset of production workloads silently drifted from their desired state without Argo CD detecting or alerting on the drift. Walk through your investigation and the architectural changes you made.
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod scheduling latency SLOs — ensuring that pods consistently schedule within acceptable time bounds and that scheduling failures are detected, alerted on, and auto-remediated?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6492 chars)
- How does Gateway API's `ParentReference` `sectionName` field enable fine-grained listener binding, and what misconfiguration patterns cause routes to silently attach to the wrong listener?
- What is the difference between Ingress `pathType: ImplementationSpecific` and the defined path types, and what security risks does using it introduce?
- A team wants to serve multiple TLS-terminated hostnames from a single Gateway listener using wildcard certificates. Walk through the correct configuration and the edge cases where it breaks.
- Describe a production incident where an Ingress controller's default `proxy-body-size` or buffer settings caused cascading failures, how you diagnosed it, and what permanent controls you put in place.

_Committed & pushed: yes_

## Run · 2026-11-08 19:20:25

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8058 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod security admission (PSA) migration from PodSecurityPolicy (PSP) — ensuring zero-disruption cutover at scale across dozens of teams?
- A production EKS cluster's Cluster Autoscaler is consistently failing to scale down underutilized nodes even though pods have been evicted and nodes appear empty. How do you diagnose and resolve this?
- Describe a situation where an EKS cluster's cross-availability-zone traffic costs unexpectedly tripled after a platform team migrated from ClusterIP services to AWS Load Balancer Controller-managed internal NLBs with IP mode. How did you identify the cause and redesign the traffic path?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-cluster GitOps consistency — ensuring that configuration drift, out-of-band changes, and rollout sequencing are detected and remediated automatically across a fleet of clusters?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7078 chars)
- How does the Gateway API `PolicyStatus` and policy ancestry model work, and how do you debug a policy that is attached but not taking effect?
- What is the difference between Gateway API's `Shared` and `Exclusive` listener hostname semantics, and when would you choose one over the other?
- A platform team is rolling out Gateway API, but the networking team insists on keeping existing NGINX Ingress for 18 months. How do you operate both controllers in parallel safely?
- How does Gateway API's `GRPCRoute` differ from using an `HTTPRoute` with gRPC-specific header matches, and what are the conformance implications for controllers that don't yet support `GRPCRoute`?

_Committed & pushed: yes_

## Run · 2026-11-09 23:42:17

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8031 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes graceful shutdown and SIGTERM handling safety — ensuring zero dropped in-flight requests during rolling deploys and node replacements?
- A production EKS cluster's IAM Roles for Service Accounts (IRSA) is correctly configured, but specific pods intermittently receive `AccessDenied` from AWS APIs despite having the correct IAM policy attached. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes image supply chain security — including image signing, provenance verification, and runtime policy enforcement at scale?
- Describe a situation where an EKS cluster's Karpenter consolidation aggressively evicted pods during a business-critical batch processing window, causing job failures that weren't protected by PodDisruptionBudgets. How did you resolve it and prevent recurrence?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7861 chars)
- How does Gateway API's `HTTPRoute` handle precedence when multiple rules within the same resource could match a single request, and what are the common ordering bugs teams introduce?
- What is the difference between `Gateway` listener `AllowedRoutes` with `namespaces.from: Selector` versus `Same` versus `All`, and how do you use this to implement a secure multi-tenant routing model?
- How do you implement progressive delivery (blue/green and canary) using Gateway API weighted routing combined with an external release controller like Argo Rollouts or Flagger, and where do the integration points break down?
- A platform team wants to use Gateway API to terminate TLS at the Gateway but then re-encrypt traffic to backends using `BackendTLSPolicy`. Walk me through the full certificate trust chain, what can go wrong at each hop, and how you would validate end-to-end TLS health in production.

_Committed & pushed: yes_

## Run · 2026-11-10 21:12:15

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8205 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes network egress control — ensuring pods cannot exfiltrate data to unauthorized external endpoints while minimizing operational friction?
- A production EKS cluster's Kubernetes control plane upgrade to a new minor version is blocked because several ValidatingWebhookConfigurations have `failurePolicy: Fail` and their backends are unresponsive during the maintenance window. How do you diagnose and recover safely?
- Describe a situation where EKS workloads using Amazon SQS via IRSA began experiencing sustained message processing failures during an AWS regional brownout, and how you architected a resilient recovery strategy.
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes container resource `requests` to `limits` ratio policies — preventing both resource starvation and node-level CPU throttling at scale?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6450 chars)
- How does Gateway API handle TLS passthrough for non-HTTP protocols, and what are the architectural trade-offs compared to TLS termination at the Gateway?
- What is the difference between a Gateway API `HTTPRoute` `backendRef` targeting a `Service` versus a custom `BackendObjectReference` targeting a non-Service resource, and what must an implementation support?
- Explain the GAMMA initiative within Gateway API. How does it change the model for service-to-service (east-west) traffic compared to the traditional north-south Gateway model?
- A platform team wants to serve thousands of unique hostnames through a single Gateway. What are the scalability limits and design patterns you would apply?

_Committed & pushed: yes_

## Run · 2026-11-11 21:44:24

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8083 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes stateful workload (StatefulSet) upgrade safety — ensuring zero data loss and controlled rollouts for databases and quorum-based systems running on EKS?
- A production EKS cluster's Kubernetes control plane begins logging sustained `etcd cluster is unavailable` errors during a large-scale Secret and ConfigMap reconciliation storm triggered by an external secrets operator. How do you diagnose and resolve this?
- Describe a situation where an EKS cluster's AWS Load Balancer Controller–managed Application Load Balancers began accumulating stale target group registrations, causing intermittent 502 errors after frequent pod churn from Karpenter consolidation. How did you identify and resolve the systemic issue?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cost attribution and chargeback at scale — ensuring per-team, per-service AWS spend is accurately measured, reported, and enforced with guardrails across a large multi-tenant EKS cluster?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6496 chars)
- How does Gateway API's `HTTPRoute` `timeouts` field interact with backend-level `BackendLBPolicy` or infrastructure timeouts, and what happens when multiple timeout boundaries conflict?
- What is `ReferenceGrant` in Gateway API, why was it introduced, and what security model does it enforce?
- How do you design a Gateway API architecture for a cluster shared by hundreds of teams where each team needs isolated ingress, independent upgrade cadence, and cost attribution per team?
- A security audit flags that your Ingress controller is exposing internal Kubernetes API server metadata through response headers (e.g., `Server: nginx/1.x`, `X-Powered-By`). How do you systematically identify and suppress information-disclosure headers at the Gateway layer, and how do you prevent regression?

_Committed & pushed: yes_

## Run · 2026-11-12 21:43:50

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8063 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod preemption and priority class hygiene — ensuring critical workloads always get resources without enabling priority abuse across teams?
- A production EKS cluster's AWS VPC CNI (amazon-vpc-cni) is exhausting ENI and secondary IP capacity on nodes during a traffic surge, causing new pods to remain in `ContainerCreating` with "failed to assign an IP address" errors. How do you diagnose and remediate this in real time, and what architectural changes prevent recurrence?
- Describe a situation where an EKS cluster's Horizontal Pod Autoscaler was scaling correctly based on CPU metrics, but a downstream service experienced cascading failures during scale-out events. Walk through your investigation and the architectural safeguards you put in place.
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes Secret encryption at rest and in transit — ensuring Secrets are never stored unencrypted in etcd, never logged, and rotated safely without workload disruption?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6457 chars)
- How do you implement cross-cluster or multi-cluster traffic routing with Gateway API, and what are the current standardization gaps?
- What is the purpose of the `Gateway` `infrastructure.parametersRef` field (or `GatewayClass` `parametersRef`), and how do the two differ in scope and use?
- Describe a production incident where an Ingress or Gateway controller upgrade caused a routing regression, and walk through how you would detect, mitigate, and prevent it.
- How does Gateway API's `HTTPRoute` `filters` field differ between `rule`-level filters and `backendRef`-level filters, and what mistakes do engineers commonly make when combining them?

_Committed & pushed: yes_

## Run · 2026-11-13 21:11:11

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7585 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes HorizontalPodAutoscaler (HPA) safety — ensuring autoscaling decisions don't destabilize production services during rapid demand spikes or scale-down events?
- A production EKS cluster's AWS VPC CNI is reporting `ipamd` errors — specifically `InsufficientFreeAddressesInSubnet` — causing new pods to remain in `ContainerCreating` indefinitely. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes Service Account token security — including short-lived token rotation, least-privilege IRSA scoping, and preventing token misuse across namespaces?
- Describe a situation where an EKS cluster's Karpenter-managed nodes began launching in incorrect Availability Zones, causing StatefulSet pods to be unable to reattach their EBS-backed PersistentVolumes and remain in a `Pending` state.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5135 chars)
- How does Gateway API's `HTTPRoute` `parentRef` hostname binding interact with wildcard listener hostnames on a Gateway, and what are the precedence and security implications?
- What is `HTTPRoute` backend weight normalization, and what happens when all backend weights are set to zero?
- How do you handle Ingress or HTTPRoute changes that must be coordinated with DNS TTL expiration to avoid user-facing downtime during a hostname migration?
- Describe a situation where you would choose to keep multiple Ingress controllers running in the same cluster rather than consolidating to one, and what operational guardrails are necessary.

_Committed & pushed: yes_

## Run · 2026-11-14 19:42:09

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8022 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes topology spread constraints to achieve true multi-AZ resilience without sacrificing scheduling throughput?
- A production EKS cluster's AWS Node Termination Handler (NTH) is correctly deployed, but Spot Instance interruptions are still causing abrupt pod terminations without graceful drain. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes network policy at scale across hundreds of namespaces using a GitOps-driven, auditable approach?
- Describe a situation where EKS workloads began experiencing intermittent `context deadline exceeded` errors when calling AWS service APIs, but all AWS service health dashboards showed green. How did you identify and resolve the root cause?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5564 chars)
- How does Gateway API's `HTTPRoute` interact with the `Accepted` and `ResolvedRefs` condition types, and what does each tell you during troubleshooting?
- What is the difference between deploying an Ingress controller as a `DaemonSet` versus a `Deployment`, and what Gateway API or traffic-routing behaviors change as a result?
- A team has an HTTPRoute that worked correctly with one Gateway API implementation but fails silently after migrating to a different controller. How do you systematically diagnose and resolve implementation portability issues?
- How do you manage and rotate TLS certificates for Gateway listeners at scale across hundreds of Gateways or namespaces, and what failure modes must you plan for?

_Committed & pushed: yes_

## Run · 2026-11-15 20:08:42

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7844 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node-level kernel and OS parameter tuning (sysctl) safely across heterogeneous node groups?
- A production EKS cluster's AWS Application Load Balancer (ALB) suddenly starts returning `502 Bad Gateway` responses for a subset of paths during a high-traffic event. Pod health checks are passing. How do you systematically diagnose and resolve this?
- How do you design an EKS multi-account, multi-region disaster recovery (DR) strategy that meets an RTO of 15 minutes and RPO of 5 minutes for stateful Kubernetes workloads?
- Describe a situation where Karpenter-provisioned nodes using custom AMIs began failing to join the EKS cluster intermittently, with no errors visible in EC2 instance launch logs. How did you diagnose and resolve it?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7334 chars)
- How does Gateway API's `HTTPRoute` handle header-based and query-parameter-based routing, and what precedence rules apply when both are present in the same rule alongside path matches?
- What are the differences between Gateway API's `TCPRoute`, `TLSRoute`, and `UDPRoute` resources, and when would you choose each over an `HTTPRoute` with TLS termination?
- A team reports that an `HTTPRoute` with a `RequestMirror` filter is causing unexpected load on a shadow backend in production. How does request mirroring work in Gateway API, and what operational guardrails should you put in place?
- How would you approach migrating a large fleet of Kubernetes `Ingress` resources to Gateway API `HTTPRoute` resources incrementally, and what rollback strategy would you implement?

_Committed & pushed: yes_

## Run · 2026-11-16 23:39:27

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8064 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod identity migration from IRSA to EKS Pod Identity — covering rollout, compatibility, and security posture improvements?
- A production EKS cluster running Fargate workloads is experiencing unpredictable pod evictions under moderate load. Describe how you would diagnose and resolve this.
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes control plane audit log–driven threat detection — integrating with AWS security services at scale across hundreds of clusters?
- Describe a situation where an EKS cluster's AWS EBS CSI Driver–managed volumes began experiencing "volume attachment timeout" failures during rapid scale-out events, and how you resolved it.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5948 chars)
- How does Gateway API's `HTTPRoute` `URLRewrite` filter interact with `PathPrefix` matches, and what subtle rewriting bugs arise when strip-prefix logic is applied to nested paths?
- What is the difference between `GatewayClass` status conditions `Accepted` and `SupportedVersion`, and how do you operationally monitor GatewayClass health in a production cluster?
- A platform team needs to expose WebSocket and long-lived HTTP/2 streaming APIs through the same Gateway listener as standard REST APIs. What Gateway API or Ingress configuration concerns apply, and what failure modes are unique to persistent connections?
- How do you evaluate and choose between multiple actively maintained Gateway API implementations (e.g., Envoy Gateway, Istio, Cilium, Contour) for a new cluster, and what technical criteria are most decisive?

_Committed & pushed: yes_

## Run · 2026-11-17 22:47:13

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8098 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod networking performance — ensuring consistent, low-latency, high-throughput pod-to-pod communication at scale using AWS VPC CNI and related tooling?
- A production EKS cluster's AWS Secrets Manager and SSM Parameter Store integration via the Secrets Store CSI Driver is functioning correctly, but you observe that secret rotation events are not being reflected in running pods — secrets remain stale until pod restart. How do you diagnose and resolve this?
- Describe a situation where an EKS cluster's Kubernetes control plane began logging high rates of `watch chan buffer full` and `watch event chan is full` warnings, correlating with delayed reconciliation in controllers. Walk through your diagnosis and remediation.
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster upgrade safety — ensuring zero application downtime and zero SLO breaches across control plane and data plane upgrades for hundreds of services?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5693 chars)
- How does Gateway API's `HTTPRoute` `ResponseHeaderModifier` filter differ from `RequestHeaderModifier`, and what security or correctness pitfalls arise when using both on the same route?
- What happens to in-flight requests when an `HTTPRoute` rule is updated or deleted, and how do Gateway API implementations typically handle this at the data-plane level?
- A team has configured an `HTTPRoute` with both a `RequestMirror` and a `URLRewrite` filter on the same rule. Describe the order of filter execution and what the mirrored request looks like.
- How do you handle the scenario where a Gateway listener is configured for HTTP (port 80) and you want to enforce an HTTP→HTTPS redirect for all routes without requiring each application team to configure it themselves?

_Committed & pushed: yes_

## Run · 2026-11-18 22:29:12

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8586 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes custom resource definition (CRD) lifecycle safety — ensuring CRD schema evolution, version migration, and removal do not break running operators or dependent workloads at scale?
- A production EKS cluster's AWS Fargate-scheduled pods are intermittently failing to start with `Pending` status and the event message `no Fargate profile matched`, even though the pods appear to satisfy existing profile selectors. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes observability pipeline resilience — ensuring metrics, logs, and traces remain available during node failures, control plane disruptions, and high-cardinality load spikes without data loss or alert blindness?
- Describe a situation where an EKS cluster's AWS Load Balancer Controller–managed ALB began routing a disproportionate share of traffic to newly launched pods immediately after a deployment rollout, causing error spikes before those pods were fully warmed up. How did you diagnose and fix it?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7557 chars)
- How do you implement sticky sessions (session affinity) at the Gateway/Ingress layer, and what are the trade-offs between cookie-based and IP-hash approaches in a Kubernetes context?
- What is the difference between an Ingress `defaultBackend` and an `HTTPRoute` rule with no match conditions, and what are the security implications of each?
- A cluster operator notices that HTTPRoute status shows `Accepted: True` but end-users are receiving 503 errors for all routes on a specific Gateway. Walk through your systematic debugging process.
- How do you handle the operational complexity of managing HTTPRoute precedence and conflict resolution when hundreds of teams deploy routes to a shared Gateway, and what governance mechanisms prevent route conflicts at scale?

_Committed & pushed: yes_

## Run · 2026-11-19 22:34:36

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8095 chars)
- A production EKS cluster's AWS EFS-backed PersistentVolumes are experiencing severe I/O latency spikes — read/write operations that normally complete in <5 ms are now taking 2–10 seconds — but the EFS filesystem appears healthy in the console. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-tenancy isolation — ensuring strong boundaries between teams sharing a cluster without requiring separate clusters per tenant?
- Describe a situation where an EKS cluster's Karpenter-managed nodes began accumulating a large number of "Not Ready" nodes that were neither terminated nor replaced, causing scheduling failures for new pods. How did you diagnose and remediate?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes readiness and liveness probe correctness — ensuring probes are neither too aggressive (causing cascading restarts) nor too lenient (masking unhealthy pods)?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6834 chars)
- How does Gateway API's `HTTPRoute` interact with Kubernetes `NetworkPolicy`, and what traffic flow assumptions can break when you introduce a Gateway controller into the data path?
- What is the difference between a `Gateway`'s `externalTrafficPolicy: Local` and `Cluster` setting on its backing `Service`, and how does this choice affect source IP preservation, load distribution, and health check behavior?
- A team reports intermittent 503 errors on routes behind a Gateway that only appear under high concurrency. Profiling shows the Gateway data plane is healthy. How do you systematically diagnose and resolve this?
- How do you reason about and enforce the boundary between "infrastructure-owned" Gateway resources and "application-owned" HTTPRoute resources using RBAC, and what gaps exist in the current Gateway API security model that you should compensate for?

_Committed & pushed: yes_

## Run · 2026-11-20 22:07:20

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8390 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes admission control webhook (MutatingAdmissionWebhook / ValidatingAdmissionWebhook) reliability — ensuring webhooks never become a single point of failure for the control plane?
- A production EKS cluster's Kubernetes scheduler is reporting high `schedule_attempts_total{result="unschedulable"}` rates, yet `kubectl describe pod` shows only "0/N nodes are available" with no specific constraint details. Walk me through your full diagnosis and resolution process.
- Describe a situation where an EKS cluster's service mesh (AWS App Mesh or Istio on EKS) sidecar injection began causing widespread pod scheduling failures and OOMKilled events cluster-wide during a high-traffic event. How did you identify and resolve it?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes control plane API server endpoint access security — ensuring private endpoint configurations, `aws-auth` / access entry hygiene, and blast-radius containment are production-grade?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5835 chars)
- How does Gateway API's `HTTPRoute` `ExtensionRef` filter type work, and what risks does it introduce in a multi-tenant cluster?
- What is the difference between a Gateway listener's `protocol: HTTPS` and `protocol: TLS`, and when would you use each?
- A team's HTTPRoute suddenly stops routing traffic after a cluster upgrade, but `kubectl get httproute` shows `Accepted: True` and `ResolvedRefs: True`. How do you systematically debug this?
- How do you implement and reason about request authentication (JWT validation, mTLS) at the Gateway layer versus pushing it to the application or a sidecar mesh, and what are the trade-offs?

_Committed & pushed: yes_

## Run · 2026-11-21 20:46:57

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8277 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes control plane request throttling and API priority-and-fairness (APF) configuration at scale?
- A production EKS cluster's AWS VPC CNI is reporting intermittent `pod sandbox creation failed` errors specifically on nodes that were recently recycled by Karpenter. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes operator lifecycle — ensuring CRD-owning operators are upgraded safely without breaking existing custom resources?
- Describe a situation where an EKS cluster's Horizontal Pod Autoscaler began oscillating — rapidly scaling up and down repeatedly — causing instability for a latency-sensitive production service. How did you diagnose and stabilize it?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6129 chars)
- How does Gateway API's `HTTPRoute` `parentRef` `port` field affect listener selection, and what happens when it is omitted versus explicitly specified?
- What is the operational impact of Gateway API's `SupportedFeatures` and conformance profiles, and how do you use them to audit what your implementation actually supports before writing routes?
- A platform team wants to implement custom error responses (e.g., branded 503 pages) at the Gateway layer for backend failures. How do you approach this with Gateway API, and where does the standard currently fall short?
- Describe a scenario where Gateway API's status conditions give a false positive (route appears `Accepted` and `ResolvedRefs: True`) yet traffic still fails. How do you systematically diagnose it?

_Committed & pushed: yes_

## Run · 2026-11-22 20:56:14

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7913 chars)
- A production EKS cluster's CoreDNS pods are healthy, but workloads intermittently report DNS resolution failures under high request load. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes RBAC hygiene at scale — ensuring least-privilege, detecting privilege escalation, and automating remediation across hundreds of namespaces?
- Describe a situation where an EKS cluster's AWS EBS CSI Driver–managed volumes began hitting the per-node volume attachment limit during a scale-out event, causing pods to remain Pending. How did you diagnose and resolve it?
- Behavioral — You are asked to lead a migration of a large, monolithic EKS cluster shared by 20 teams into a fleet of smaller, team-owned EKS clusters. How do you approach the technical and organizational challenges?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6021 chars)
- How does Gateway API's `HTTPRoute` `backendRef` weight-based routing interact with health checking, and what happens to traffic distribution when one backend becomes unhealthy?
- What is the difference between `Ingress` `rules[].host` wildcard matching and `HTTPRoute` `hostnames` wildcard matching, and where do they diverge in behavior?
- A platform team wants to implement request hedging (sending duplicate requests to multiple backends and returning the fastest response) at the Gateway layer. How would you approach this, and what are the trade-offs?
- Describe how you would design observability (metrics, traces, logs) for Gateway API traffic in a production cluster, covering what the Gateway layer should emit versus what application teams own.

_Committed & pushed: yes_

## Run · 2026-11-24 02:00:39

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7600 chars)
- A production EKS cluster's AWS VPC CNI is configured with `ENABLE_PREFIX_DELEGATION=true`, but after a recent node fleet expansion you observe that new pods are stuck in `ContainerCreating` with the error `failed to allocate IPv4 address: no available addresses`. Describe how you systematically diagnose and resolve this.
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node affinity, taint, and toleration governance at scale — ensuring teams cannot accidentally or maliciously schedule sensitive or cost-optimized workloads onto wrong node classes?
- Describe a situation where an EKS cluster running Istio as a service mesh began exhibiting a cascade of `upstream connect error or disconnect/reset before headers — reset reason: connection failure` errors after a routine Istio control-plane upgrade, even though data-plane proxies appeared healthy.
- Behavioral — Your organization's security team mandates that all EKS workloads must pass a CIS Kubernetes Benchmark Level 2 audit within 90 days, but the platform team's capacity is limited and 15 development teams own their own namespaces. How do you structure and execute this program?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (8165 chars)
- How does Gateway API's `HTTPRoute` `timeouts` field behave differently from Ingress controller timeout annotations, and what are the operationally dangerous edge cases?
- What is the purpose of Gateway API's `infrastructure` field on a `Gateway` resource, and how do you use it to manage cloud provider load balancer properties without resorting to implementation-specific annotations?
- A team reports that path-based routing between two HTTPRoutes attached to the same Gateway listener is non-deterministic—sometimes `/api/v1` hits the wrong backend. Walk through your diagnosis and how you would resolve it.
- How does Gateway API's `HTTPRoute` `RequestRedirect` filter differ from `URLRewrite`, and what are the common misconfiguration patterns that result in redirect loops or broken client behavior?

_Committed & pushed: yes_

## Run · 2026-11-24 23:45:40

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8051 chars)
- A production EKS cluster's AWS CloudWatch Container Insights metrics show correct node-level CPU and memory, but workload-level (pod and container) metrics are completely missing. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes resource quota and LimitRange governance at scale — ensuring teams cannot starve shared infrastructure components, while preserving developer agility?
- Describe a situation where an EKS cluster's Karpenter-managed spot fleet began consistently choosing instance types that caused GPU workload pod scheduling failures despite correct node selectors. Walk through your diagnosis and resolution.
- Behavioral — Your organization's VP of Engineering asks you to reduce EKS infrastructure costs by 40% within one quarter without degrading availability SLOs. How do you approach this, and what trade-offs do you communicate upfront?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7155 chars)
- How does Gateway API's `BackendTLSPolicy` work, and when should you use it instead of relying on the Gateway to terminate TLS?
- A team deploys an `HTTPRoute` with a `RequestMirror` filter pointing to a backend in a different namespace. Traffic mirroring silently stops working after a routine change. How do you diagnose and fix this?
- What are the trade-offs between using Gateway API's `HTTPRoute` path matching with `Exact`, `PathPrefix`, and `RegularExpression` types, and what conformance and portability concerns apply?
- How do you design observability (metrics, traces, logs) for a Gateway API-based ingress tier, and what are the gaps compared to what a traditional Ingress controller provides out of the box?

_Committed & pushed: yes_

## Run · 2026-11-25 23:28:54

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7996 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes VerticalPodAutoscaler (VPA) adoption at scale — ensuring right-sizing without causing availability disruptions across hundreds of deployments?
- A production EKS cluster's AWS CloudWatch Container Insights is showing healthy node metrics, but Karpenter is not consolidating or terminating nodes it previously provisioned — nodes remain "Ready" and underutilized for hours. How do you diagnose and resolve this?
- Behavioral — Your team has just completed a major EKS platform upgrade and a business-critical service owned by another team is now experiencing elevated error rates. The other team's lead publicly blames the platform team. How do you handle it?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes external traffic ingress security — ensuring WAF integration, TLS termination policy, and ingress controller blast-radius containization across hundreds of services?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6466 chars)
- How does Gateway API's `PolicyAttachment` model work, and what are the pitfalls of policy inheritance and merging across a Gateway, HTTPRoute, and Service hierarchy?
- A platform team discovers that Gateway API `HTTPRoute` traffic is bypassing their service mesh sidecar proxies for some routes but not others. How do you diagnose and fix this?
- What is the difference between `Ingress` path type `ImplementationSpecific` and Gateway API's `HTTPRoute` match type handling, and what migration risk does this create?
- Describe how you would implement and operationalize rate limiting at the Gateway layer for a multi-tenant cluster, covering both architecture choices and Day 2 concerns.

_Committed & pushed: yes_

## Run · 2026-11-26 23:29:43

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8231 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes PodDisruptionBudget (PDB) correctness at scale — ensuring PDBs are neither too restrictive to block cluster operations nor too permissive to allow availability loss?
- A production EKS cluster's AWS Network Load Balancer (NLB) managed by the AWS Load Balancer Controller is intermittently dropping connections for a gRPC streaming service during Karpenter-triggered node replacements. How do you diagnose and resolve this?
- Behavioral — Your organization has decided to consolidate three independently managed EKS clusters (owned by three separate product teams) into a single shared platform cluster. Each team has different security requirements, release cadences, and SLAs. How do you lead this initiative?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes init container and sidecar container security — ensuring they do not introduce privilege escalation, secret leakage, or unexpected network paths?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6681 chars)
- How do you use Gateway API's `HTTPRoute` to implement rate limiting, and what are the architectural options when the implementation doesn't natively support it?
- A `Gateway` object has been provisioned and its status shows `Programmed: True`, but end-user HTTPS traffic is still failing with TLS handshake errors. Walk through your systematic debugging approach.
- What is the difference between Gateway API's `ParentReference` `sectionName` and `port` fields, and when does omitting one cause unexpected behavior?
- Describe the operational and security implications of running multiple `GatewayClass` implementations simultaneously in the same cluster.

_Committed & pushed: yes_

## Run · 2026-11-27 23:12:51

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7727 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes graceful shutdown and SIGTERM handling to ensure zero-downtime rolling deployments at scale?
- A production EKS cluster running Istio as a service mesh begins experiencing a sudden surge in `upstream connect error or disconnect/reset before headers` 503 responses between specific services, but pod health checks and node metrics appear normal. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes Jobs and CronJobs at scale — ensuring reliability, idempotency, resource governance, and preventing cluster destabilization from job storms?
- Behavioral — Your organization's platform team owns a shared EKS cluster used by 15 product teams. A major incident occurs because a single team's misconfigured CronJob consumed all available IP addresses in the VPC subnet, causing new pods across all teams to fail scheduling. How do you lead the post-incident response and design systemic safeguards to prevent recurrence?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6466 chars)
- How does Gateway API's `HTTPRoute` conflict resolution work when two routes match the same hostname and path with equal specificity, and what operational problems does this create?
- What are the trade-offs between terminating TLS at the Gateway versus terminating it at the application Pod (via sidecar or in-process), and how does Gateway API's design accommodate both models?
- A team migrates from NGINX Ingress to Envoy Gateway and notices that their `CustomAnnotations` for upstream keepalive and connection pool tuning no longer work. How do you approach solving this systematically?
- How do you reason about and test the behavior of Gateway API implementations during control plane unavailability (e.g., the Gateway controller pod crashes), and what guarantees does the data plane typically provide?

_Committed & pushed: yes_

## Run · 2026-11-28 22:01:39

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8258 chars)
- A production EKS cluster running Karpenter suddenly begins provisioning nodes that are significantly over-provisioned — single small pods are landing on large, expensive instance types — causing AWS costs to spike. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes image supply chain security — ensuring only trusted, scanned, and signed container images are admitted into production clusters at scale?
- Behavioral — You are a senior EKS architect at a company where three separate business units each insist on owning their own AWS accounts and EKS clusters, but the CISO has mandated centralized visibility into Kubernetes control plane audit logs, runtime security events, and network flows across all clusters. How do you satisfy both organizational autonomy and centralized security observability?
- A production EKS cluster's AWS VPC CNI is operating in prefix delegation mode, but pods on recently launched nodes intermittently fail with `failed to assign an IP address to container` errors within seconds of node join, before the node has accepted significant pod load. How do you diagnose and resolve this?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5435 chars)
- How does Gateway API's `GatewayClass` controller field affect multi-implementation deployments, and what happens when two controllers both claim the same `GatewayClass`?
- What is the difference between Gateway API `HTTPRoute` `hostname` binding and SNI-based routing on a `TLSRoute`, and when does using the wrong route type cause silent misrouting?
- A team migrates from a path-based `Ingress` with rewrite annotations to `HTTPRoute` with `URLRewrite` and reports that some downstream clients begin receiving 404s only on requests with encoded characters (e.g., `%2F`) in the path. How do you diagnose and fix this?
- How do you implement and test a blue/green deployment cutover at the Gateway layer using `HTTPRoute` weight-based routing without causing downtime or split-brain for stateful sessions?

_Committed & pushed: yes_

## Run · 2026-11-29 22:01:47

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8192 chars)
- A production EKS cluster's etcd is showing high latency alerts via the control plane metrics exposed through CloudWatch, and API server requests are beginning to queue — how do you diagnose and remediate this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes StatefulSet operational safety — ensuring storage continuity, ordered scaling, and zero data-loss upgrades at scale?
- Behavioral — Your organization is adopting EKS at scale and a VP asks you to establish an internal "EKS platform maturity model" that engineering teams can self-assess against and use as a roadmap. How do you approach designing and driving adoption of this model?
- A production EKS cluster running the AWS Load Balancer Controller suddenly shows that newly created Ingress resources are not provisioning ALBs — existing ALBs continue to function, but no new ones are created. How do you systematically diagnose and resolve this?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6605 chars)
- How does Gateway API's `ReferenceGrant` resource work, and what are the security implications of misconfiguring it in a multi-tenant cluster?
- A team configures an `HTTPRoute` with both a `RequestRedirect` to HTTPS and a path-prefix rewrite, but clients report redirect loops. How do you systematically diagnose this?
- What is the difference between Gateway API's `Shared` and `Exclusive` gateway listener attachment models, and how does listener isolation affect multi-tenant security?
- How do you reason about and mitigate the "thundering herd" problem when a Gateway restarts or reloads configuration after a large-scale HTTPRoute update?

_Committed & pushed: yes_

## Run · 2026-12-01 05:30:38

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8522 chars)
- A production EKS cluster's Kubernetes scheduler is leaving pods in `Pending` state for several minutes even though `kubectl get nodes` shows ample allocatable CPU and memory. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes NetworkPolicy at the egress layer — ensuring pods cannot exfiltrate data to unexpected external endpoints — while maintaining developer velocity?
- Behavioral — Your organization is running a large EKS fleet and a post-incident review reveals that three separate major outages in the past six months were all caused by misconfigured Kubernetes resource requests and limits. How do you lead the initiative to permanently eliminate this class of failure?
- How do you design an EKS strategy for managing and enforcing cluster-level and workload-level Kubernetes secret hygiene — ensuring Kubernetes Secrets are never stored in plaintext in etcd, never committed to Git, and are rotated automatically — across a fleet of clusters?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7731 chars)
- How do you design and enforce multi-tenancy isolation on a shared Gateway, and what are the failure modes when isolation breaks down?
- A downstream client reports that large file uploads (multipart, >100 MB) through an HTTPRoute intermittently fail with 413 or time out. How do you diagnose and resolve this?
- How does Gateway API's `HTTPRoute` interact with gRPC traffic, and what is the relationship between `HTTPRoute` and the newer `GRPCRoute` resource?
- Describe how you would conduct a blameless post-mortem and implement follow-up controls after a Gateway misconfiguration caused a production outage affecting multiple tenants on a shared Gateway.

_Committed & pushed: yes_

## Run · 2026-12-02 12:52:00

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8023 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes HorizontalPodAutoscaler (HPA) correctness at scale — ensuring scaling decisions are based on meaningful, application-aware metrics rather than raw CPU/memory alone?
- A production EKS cluster's IAM Roles for Service Accounts (IRSA) token mounts are suddenly causing pods to fail AWS API calls with `ExpiredTokenException` — the pods are long-running and the token TTL has elapsed. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes topology spread constraints — ensuring pods are distributed correctly across Availability Zones and nodes to meet both availability and cost objectives?
- Behavioral — Your organization's platform team is asked to onboard a new business-critical team onto a shared EKS cluster, but that team's security review mandates complete cryptographic isolation of their Kubernetes Secrets from all other tenants, including platform administrators. How do you approach this?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5686 chars)
- How does Gateway API's `HTTPRoute` `sessionPersistence` field (introduced in experimental channel) differ from implementation-specific sticky session annotations, and what are its limitations?
- A security audit flags that an Ingress resource exposes a `/metrics` path to the public internet because the team added it to a catch-all rule. How would you redesign this in Gateway API to prevent such leakage, and what policy primitives help?
- Explain how you would diagnose and resolve a situation where a Gateway's data plane is correctly forwarding traffic, but the `HTTPRoute` status shows `ResolvedRefs: False` with reason `BackendNotFound`.
- A platform team wants to enforce a global request timeout policy across all HTTPRoutes in a cluster without requiring every application team to set timeouts individually. What are the architectural options in Gateway API, and what are the trade-offs of each?

_Committed & pushed: yes_

## Run · 2026-12-03 17:01:22

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8193 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod security standards (PSS) at scale — ensuring all workloads meet required security profiles without breaking existing deployments during enforcement rollout?
- A production EKS cluster running Karpenter begins provisioning `m5.metal` bare-metal nodes for small batch workloads that only request 100m CPU and 128Mi memory — how do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes service account token hygiene — ensuring short-lived, audience-scoped IRSA tokens, preventing long-lived token secrets, and automating rotation and revocation at scale?
- Behavioral — Your team discovers that a critical EKS platform component (the VPC CNI) has a CVE rated 9.8 (Critical) with a known exploit in the wild. The fix requires a managed add-on upgrade that will trigger a rolling restart of all CNI pods across a 500-node production cluster used by 30 teams. Walk me through how you lead this response end-to-end.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6577 chars)
- How does Gateway API's `HTTPRoute` interact with `BackendLBPolicy` and what load-balancing algorithms are supported, and what should you do when your implementation doesn't support the policy?
- A team configures a `Gateway` with a listener on port 443 and `certificateRefs` pointing to a Secret in another namespace, but TLS termination silently falls back to plaintext. What is the most likely cause and how do you diagnose it?
- What is the difference between `Ingress` `ingressClassName` and Gateway API's `GatewayClass`, and what operational problems arise when both mechanisms coexist in the same cluster?
- Describe how you would design a Gateway API-based canary release system that supports both header-based override routing (for internal QA) and percentage-based traffic splitting (for gradual rollout), simultaneously on the same hostname.

_Committed & pushed: yes_

## Run · 2026-12-04 22:19:38

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8073 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster autoscaling coexistence — ensuring Karpenter and Cluster Autoscaler do not conflict when both are present during a migration period?
- A production EKS cluster's AWS VPC CNI is showing `ipamd` running out of available IP addresses on nodes even though the VPC CIDR has significant free space — pods remain `Pending`. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cost attribution and chargeback — ensuring per-team, per-environment, and per-workload cloud cost visibility at the namespace and pod level on shared clusters?
- Behavioral — You are a senior EKS architect and a critical production deployment fails during a planned maintenance window because a mutating admission webhook your team owns introduced an unexpected container environment variable that overrode an application secret, causing authentication failures at 2 AM. Walk me through how you handled it and what you changed structurally afterward.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5827 chars)
- How does Gateway API's `HTTPRoute` handle header-based routing, and what are the gotchas when routing on headers injected by a previous proxy or sidecar?
- A production incident reveals that a Gateway's backing LoadBalancer Service IP changed after a cloud provider event, breaking all DNS. Walk through how you design to prevent and recover from this.
- What is the purpose of the `parentRef.namespace` field on an `HTTPRoute`, and what are the security and operational implications of cross-namespace route-to-gateway attachment?
- Describe how you would diagnose and resolve a situation where an HTTPRoute reports `ResolvedRefs: True` but a subset of backends receive zero traffic despite being healthy.

_Committed & pushed: yes_

## Run · 2026-12-05 22:09:36

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (6991 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod topology and zone-aware routing — ensuring traffic stays within the same availability zone to reduce cross-AZ data transfer costs without sacrificing availability?
- A production EKS cluster's Karpenter node provisioner is successfully launching nodes, but new pods remain `ContainerCreating` for 3–5 minutes after the node reaches `Ready` state — how do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes control plane audit log–driven threat detection — ensuring API server audit events are operationalized for real-time security alerting at scale?
- Behavioral — Your organization's security and compliance team issues a mandate requiring that all EKS workloads achieve SOC 2 Type II and PCI-DSS compliance within six months. You are the lead EKS architect. Walk through how you structure and execute this program.

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6421 chars)
- How does Gateway API's `HTTPRoute` handle traffic splitting across backends in different namespaces, and what RBAC and `ReferenceGrant` configuration is required to make it work safely?
- A team wants to implement canary deployments using `HTTPRoute` where only requests carrying a specific cookie value go to the canary backend. Walk through the exact resource configuration and explain the precedence rules that apply.
- What is the purpose of Gateway API's `infrastructure.parametersRef` on a `GatewayClass`, and how does it differ from the `parametersRef` on a `Gateway` itself? What are the operational risks of each?
- Describe how you would diagnose and resolve a situation where an `HTTPRoute` is `Accepted` by the Gateway but requests return HTTP 404 from the Gateway itself (not the backend), even though the backend Pods are healthy.

_Committed & pushed: yes_

## Run · 2026-12-06 22:15:36

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8024 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster upgrade safety — ensuring zero-downtime control plane and data plane upgrades across a large multi-team fleet?
- A production EKS cluster's Karpenter-managed nodes are being terminated before pods complete long-running batch jobs — jobs are failing mid-execution even though `terminationGracePeriodSeconds` is set high. What is your diagnosis and remediation approach?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes egress traffic control to external AWS services — ensuring workloads access only authorized AWS APIs, reducing blast radius of compromised pods, and meeting compliance requirements?
- Behavioral — Your organization's platform team is under pressure to support 50 teams on EKS, but your current cluster onboarding process takes two weeks per team and is entirely manual. How do you redesign the process, and how do you get organizational buy-in?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5879 chars)
- How does Gateway API handle cross-namespace policy attachment with `targetRef`, and what prevents a malicious tenant from attaching a policy to a resource they don't own?
- What is the purpose of `AllowedRoutes` on a Gateway listener, and how do you use it to implement a "namespace ownership" model where application teams cannot attach routes to infrastructure-owned listeners?
- A team reports that after adding a second `HTTPRoute` for the same hostname, some previously working routes from the first `HTTPRoute` silently stopped matching. Walk through the conflict resolution rules and how you would diagnose this.
- How do you safely rotate TLS certificates referenced by a Gateway listener's `certificateRefs`, and what are the risks of naive Secret replacement?

_Committed & pushed: yes_

## Run · 2026-12-08 03:59:45

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8368 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes persistent volume lifecycle — ensuring storage provisioning, reclaim policies, and cross-AZ attachment behavior do not cause data loss or availability incidents at scale?
- A production EKS cluster's Kubernetes control plane suddenly begins returning `HTTP 429 Too Many Requests` errors to all kubeconfig-authenticated operators and CI/CD pipelines simultaneously, but workload pods appear healthy — how do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-cluster service discovery and traffic routing — ensuring applications can reliably reach services across cluster boundaries without hardcoding endpoints?
- Behavioral — Your organization's platform team is asked to evaluate whether to consolidate workloads from six small, underutilized EKS clusters (one per team) into two larger shared clusters — how do you lead that evaluation and what is your recommendation framework?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5488 chars)
- How does Gateway API's `HTTPRoute` interact with Kubernetes `EndpointSlices` versus `Endpoints`, and what are the operational implications when a cluster still uses the legacy `Endpoints` API?
- What is the difference between Gateway API's `TCPRoute` and `TLSRoute`, and when would you choose one over the other for a non-HTTP workload?
- A platform team wants to migrate dozens of Ingress resources to HTTPRoute without causing downtime. What is your migration strategy, and what failure modes must you plan for?
- How do you reason about Gateway API resource ownership and GitOps workflows when infrastructure teams manage `Gateway` objects and application teams manage `HTTPRoute` objects in separate repositories?

_Committed & pushed: yes_

## Run · 2026-12-09 01:09:40

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7870 chars)
- A production EKS cluster's nodes are cycling through `Ready` → `NotReady` → `Ready` repeatedly, but control plane metrics look healthy and no application alerts have fired yet. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes admission control at scale — ensuring every new webhook (ValidatingWebhookConfiguration / MutatingWebhookConfiguration) added by platform or product teams is itself safe, versioned, and cannot become a cluster availability single point of failure?
- Behavioral — Your organization runs a regulated EKS workload that must achieve a 4-hour RTO and 1-hour RPO for a full cluster loss in a single AWS region. The business asks you to design and validate this. Walk me through how you approached it.
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes container resource rightsizing at scale — ensuring teams don't chronically over-provision requests while also preventing under-provisioning that causes OOMKills and throttling?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6458 chars)
- How does Gateway API's `HTTPRoute` `filters` field interact with backend `weight` during traffic splitting, and what happens to filter execution when a request is routed to a specific weighted backend?
- A team notices that their Gateway's backing LoadBalancer Service IP changes after a Terraform plan is applied, causing a brief DNS gap. How do you architect Gateway API resources to make external IP assignment stable and predictable?
- What is the purpose of Gateway API's `infrastructure.annotations` and `infrastructure.labels` fields on a `Gateway`, and what are the security risks of allowing tenants to set arbitrary values there?
- Describe how you would diagnose and resolve a situation where an `HTTPRoute` is `Accepted` by the Gateway but specific path matches silently return 404 for only a subset of paths.

_Committed & pushed: yes_

## Run · 2026-12-10 05:28:42

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8136 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-tenancy network isolation — ensuring that tenant namespaces cannot reach each other's services, control plane components, or the node metadata endpoint?
- A production EKS cluster's pods using the AWS EFS CSI Driver are intermittently failing to mount volumes, with `mount.nfs: Connection timed out` errors appearing only on nodes in a specific Availability Zone. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod identity credential scoping — ensuring that workloads receive the minimum necessary AWS permissions, that credentials cannot be exfiltrated across workload boundaries, and that the strategy scales across hundreds of services?
- Behavioral — Your organization's platform team is asked to build a self-service EKS onboarding experience for 80 development teams, reducing the time from "team requests a namespace" to "team is deploying workloads" from two weeks to under one hour. How do you approach this?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6423 chars)
- How does Gateway API's `HTTPRoute` behave when a backend `Service` is deleted and later recreated, and what are the operational risks during the window of unavailability?
- What is the difference between attaching a policy via `targetRef` to a `Gateway` versus to an `HTTPRoute`, and how do you reason about policy scope and precedence conflicts in a multi-tenant cluster?
- A team reports that canary traffic weights (e.g., 95/5 split between stable and canary backends) are not respected under low request volumes—the actual split is highly variable. What are the root causes and how do you address them?
- How do you approach capacity planning and resource limits for the Gateway control plane (the controller/operator) and data plane (the proxy pods) separately, and what signals indicate each is saturating?

_Committed & pushed: yes_

## Run · 2026-12-11 07:27:50

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7764 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes DNS scalability and CoreDNS reliability at scale — ensuring resolution latency stays low, ndots misconfiguration is prevented, and CoreDNS does not become a single point of failure?
- A production EKS cluster's pods are intermittently receiving `context deadline exceeded` errors when calling other in-cluster services, but HTTP success rates and pod CPU/memory appear normal. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-cluster GitOps delivery — ensuring application teams can promote changes across clusters safely, with drift detection, rollback capability, and auditability?
- Behavioral — Your organization's platform team is asked to design an SLA for the shared EKS platform itself (not individual workloads), and present it to executive stakeholders. How do you approach defining, measuring, and communicating platform SLIs, SLOs, and error budgets?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5665 chars)
- How does Gateway API's `HTTPRoute` behave when multiple `parentRefs` point to listeners on the same `Gateway` but different ports, and what are the operational implications of attaching a single route to several listeners simultaneously?
- What is the difference between Gateway API's "Standard" and "Experimental" release channels, and how should a platform team decide which channel to adopt for production workloads?
- A team reports that an `HTTPRoute` correctly serves traffic, but after adding a `ResponseHeaderModifier` filter to inject a `Strict-Transport-Security` header, some clients still do not receive the header. How do you systematically diagnose this?
- How do you reason about and handle the "split-brain" condition in Gateway API where the Gateway controller and the data plane (e.g., Envoy) have diverged—the control plane reports a route as programmed, but the data plane still serves stale configuration?

_Committed & pushed: yes_

## Run · 2026-12-12 07:23:59

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8143 chars)
- A production EKS cluster's pods are suddenly failing to pull images from Amazon ECR with `ImagePullBackOff`, but ECR repository policies and IAM permissions appear unchanged. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node-level security hardening at scale — ensuring CIS-compliant OS configuration, runtime threat detection, and minimal attack surface without impeding developer velocity?
- Behavioral — Your organization's platform team is asked to design a multi-region EKS active-active architecture for a tier-1 service. The application team expects zero RPO and sub-60-second RTO. How do you approach the conversation and the design?
- A production EKS cluster's Cluster Autoscaler is consistently failing to scale down underutilized nodes even though pods have been evicted and nodes appear empty. How do you diagnose and fix this?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7572 chars)
- How does Gateway API's `HTTPRoute` handle query parameter matching, and what are the limitations and pitfalls compared to header-based routing?
- A team reports that an `HTTPRoute` attached to a `Gateway` works in staging but `502 Bad Gateway` errors appear in production for the same manifest. How do you systematically diagnose this?
- What is the purpose of `HTTPRoute` `parentRef.sectionName` versus attaching to the `Gateway` as a whole, and how does listener-level TLS mode interact with what an `HTTPRoute` can configure?
- How would you design Gateway API resources for a platform that needs to support both internal (VPC-only) and external (internet-facing) traffic for the same application, and what are the security controls you would enforce?

_Committed & pushed: yes_

## Run · 2026-12-13 05:49:57

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8337 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes API priority and fairness (APF) — ensuring critical control-plane operations are never starved by noisy tenants at scale?
- A production EKS cluster's pods are stuck in `Terminating` state indefinitely after a node is drained — finalizers are present, but the controllers responsible for them appear healthy. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes custom resource definition (CRD) lifecycle safety — ensuring CRD upgrades, schema changes, and removals never break running operators or dependent workloads at scale?
- Behavioral — Your organization's security team issues an emergency mandate requiring all EKS workloads to enforce mutual TLS (mTLS) between services within 30 days, but most development teams have no service-mesh experience and you have 40 microservices across three clusters. How do you lead this initiative?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7026 chars)
- How does Gateway API's `HTTPRoute` handle the `ObservedGeneration` field on status conditions, and why is it critical for detecting stale or unreconciled configuration in GitOps pipelines?
- What are the operational implications of `Gateway` listener `hostname` wildcards, and what conflicts arise when combining wildcard and exact hostname listeners on the same port?
- A team reports that an `HTTPRoute` match with `method: GET` works correctly, but after adding an identical rule for `method: POST` to the same path, POST requests return 404. How do you diagnose and resolve this?
- How do you design a Gateway API architecture for a SaaS platform where each customer tenant gets an isolated subdomain (`tenant-a.platform.io`) but shares a single `Gateway`, and how do you prevent cross-tenant traffic leakage or policy escape?

_Committed & pushed: yes_

## Run · 2026-12-14 05:27:15

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8171 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes vertical scaling — ensuring VPA recommendations are acted on safely without causing cascading restarts or over-provisioning in production?
- A production EKS cluster's pods are intermittently crashing with `OOMKilled` even though memory limits appear generous — profiling shows the application memory is well within limits. What is your systematic diagnosis approach?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes RBAC hygiene at scale — ensuring least-privilege access is maintained as teams and service accounts proliferate across namespaces?
- Behavioral — Your organization's EKS platform team is asked to establish a formal capacity planning process for a fleet of 12 shared EKS clusters serving 200 microservices. How do you approach it?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6030 chars)
- How does Gateway API's `HTTPRoute` handle the ordering and precedence of multiple match rules within a single route, and what bugs arise when developers assume top-down priority?
- A team exposes a WebSocket service via an `HTTPRoute` and reports that connections drop every 60 seconds. What is your diagnostic and resolution approach?
- What is the purpose of Gateway API's `HTTPRoute` `timeouts` field (introduced in Standard channel v1.0), and how do `request` and `backendRequest` timeouts interact during retries?
- Describe a production incident where you would use `kubectl debug` or ephemeral containers to diagnose a Gateway API data-plane issue, and what would you look for?

_Committed & pushed: yes_

## Run · 2026-12-15 11:50:28

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8268 chars)
- A production EKS cluster's AWS Load Balancer Controller is successfully provisioning Network Load Balancers, but target pods are intermittently receiving traffic even when they are not yet ready — health checks are passing prematurely. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node affinity, taints, and tolerations at scale — ensuring teams don't accidentally schedule latency-sensitive workloads on batch nodes and batch workloads don't consume reserved capacity?
- Behavioral — Your organization's EKS platform team has just experienced a significant security incident where a compromised pod exfiltrated AWS credentials by querying the EC2 instance metadata service (IMDSv1) on the node. How did you lead the remediation and what architectural changes did you make to prevent recurrence?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes disruption budgets (PodDisruptionBudgets) at scale — ensuring platform-driven voluntary disruptions like node upgrades and Karpenter consolidation never violate application availability contracts?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7416 chars)
- How does Gateway API's `HTTPRoute` handle the case where a backend `ServicePort` is changed (e.g., port 8080 renamed or renumbered to 9090), and what are the operational risks during the transition?
- What is Gateway API's `BackendTLSPolicy`, how does it differ from terminating TLS at the Gateway listener, and what are the common misconfiguration pitfalls?
- A team reports that an `HTTPRoute` is correctly routing traffic, but after a cluster upgrade the route silently starts sending all traffic to one backend instead of splitting it 80/20 as configured. How do you diagnose and resolve this?
- How do you think about observability instrumentation for Gateway API — what signals should you collect at the Gateway layer, and how do you correlate them with application-level traces?

_Committed & pushed: yes_

## Run · 2026-12-16 07:17:55

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7969 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod disruption and graceful shutdown guarantees — ensuring zero data loss during rolling deployments, node drains, and spot interruptions at scale?
- A production EKS cluster's pods are failing AWS API calls with `RequestExpired` errors, but system clocks on worker nodes appear synchronized — what is your structured diagnostic and remediation approach?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes observability standards — ensuring every workload exposes structured metrics, traces, and logs in a consistent, actionable way across dozens of teams?
- Behavioral — Your organization's EKS platform team is blamed after a downstream application team deploys a misconfigured workload that exhausts cluster node capacity, causing cascading failures across unrelated tenants. How do you lead the response and prevent recurrence?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6971 chars)
- How does Gateway API's `HTTPRoute` handle the `URLRewrite` filter's `hostname` field, and what are the interaction effects when combining hostname rewrite with backend `Service` hostname expectations (e.g., virtual hosting on the backend)?
- A team reports that an `HTTPRoute` with a `RequestMirror` filter is causing unexpected load spikes on the mirror backend. How do you diagnose the scope of mirroring and what are the operational guardrails you would put in place?
- How do you reason about Gateway API's `GatewayClass` status `SupportedFeatures` field, and how should a platform team use it to gate which Gateway API capabilities are safe to offer to application teams?
- Describe the trade-offs between using a single large `Gateway` with many listeners versus many small single-purpose `Gateway` objects, and how does this choice affect blast radius, cost, and operational complexity?

_Committed & pushed: yes_

## Run · 2026-12-16 22:30:36

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8610 chars)
- A production EKS cluster's pods are successfully scheduled and running, but intermittently losing connectivity to the Kubernetes API server mid-request — clients see `connection reset by peer` or `EOF` errors, and the control plane health endpoint returns healthy. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes init container and sidecar container lifecycle safety at scale — ensuring dependency ordering, resource accounting, and graceful shutdown are correct across hundreds of teams?
- Behavioral — Your organization's EKS platform team has just completed a major Kubernetes version upgrade across a 40-cluster fleet, and three days later a critical internal service team reports a 15% latency regression they attribute to the upgrade. How do you handle this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes webhook (MutatingWebhookConfiguration and ValidatingWebhookConfiguration) operational safety — ensuring webhooks don't become a single point of failure for the entire cluster?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5967 chars)
- How does Gateway API's `HTTPRoute` handle the case where no rules match an incoming request, and how should platform teams configure and communicate this "default backend" behavior?
- A team reports that an `HTTPRoute` using `ExtensionRef` filters works in one cluster but silently does nothing in another running a different Gateway implementation. How do you diagnose and prevent this class of portability failure?
- How do you reason about and configure Gateway API for a high-availability active-active multi-region setup, and what are the failure modes specific to Gateway resources during region failover?
- A security team requires that all HTTP (port 80) traffic be redirected to HTTPS (port 443) at the Gateway layer, with no application team able to override this. How do you implement and enforce this in Gateway API?

_Committed & pushed: yes_

## Run · 2026-12-17 19:31:35

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7653 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes resource quota and LimitRange policies at scale — ensuring teams cannot starve shared infrastructure while still allowing burst capacity?
- A production EKS cluster's AWS Load Balancer Controller suddenly stops reconciling Ingress objects — existing ALBs continue to serve traffic, but new Ingresses remain in a pending state with no ALB provisioned. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes graceful node shutdown and instance interruption handling — ensuring pods on spot or on-demand nodes drain safely before the underlying EC2 instance terminates?
- Behavioral — Your EKS platform team delivers infrastructure reliably, but application teams consistently complain that the platform is a "black box" — they can't understand why their pods are pending, why costs are high, or why deployments fail. How do you close this transparency gap?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7067 chars)
- How does Gateway API's `HTTPRoute` interact with Kubernetes `NetworkPolicy`, and what are the common misconfigurations that cause traffic to be blocked at the pod level even when the Gateway route is correctly configured?
- What is the purpose of Gateway API's `HTTPRoute` `hostnames` field, and what are the precise precedence rules when multiple HTTPRoutes claim overlapping or identical hostnames on the same listener?
- A team has migrated from NGINX Ingress to a Gateway API implementation and reports that their `rewrite-target` annotation behavior no longer works. How do you diagnose this and what is the correct Gateway API equivalent?
- How do you reason about and configure Gateway API for a zero-downtime rolling upgrade of the Gateway controller itself (not the application), and what are the failure modes to watch for?

_Committed & pushed: yes_

## Run · 2026-12-18 19:29:26

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8069 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes NetworkPolicy at scale — ensuring teams can self-service network segmentation without creating cluster-wide security gaps?
- A production EKS cluster's pods are intermittently failing with `dial tcp: i/o timeout` when connecting to an RDS instance in the same VPC — but only pods on specific nodes and only during peak traffic. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes secret hygiene — ensuring sensitive values never land in etcd unencrypted, are rotated automatically, and are auditable across 40+ clusters?
- Behavioral — Your EKS platform team has built a robust, secure shared cluster platform, but a VP is now asking why the organization shouldn't just use a fully managed service like AWS App Runner or Fargate-only ECS instead of maintaining Kubernetes. How do you respond?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6275 chars)
- How does Gateway API's `ReferenceGrant` work, what are its exact scoping rules, and what happens when it is deleted while traffic is actively flowing?
- A team reports that an `HTTPRoute` with path-prefix matching `/api` and another with exact matching `/api/v1/health` both attach to the same listener, and the health route never receives traffic. How do you diagnose and fix this?
- What is Gateway API's `BackendTrafficPolicy` (experimental), how does it differ from `BackendLBPolicy`, and what operational use cases does each address?
- Describe the behavioral and operational differences between Kubernetes `Ingress` and Gateway API `HTTPRoute` when handling TLS passthrough, and what are the limitations of each approach?

_Committed & pushed: yes_

## Run · 2026-12-19 19:00:41

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8486 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes HorizontalPodAutoscaler (HPA) reliability at scale — ensuring autoscaling is accurate, responsive, and doesn't cause cascading failures across a multi-tenant fleet?
- A production EKS cluster's pods are intermittently failing with `x509: certificate signed by unknown authority` errors when calling an internal service, but TLS certificates appear valid when inspected manually — how do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes StatefulSet operational safety at scale — ensuring storage, identity, and upgrade operations don't cause data loss or prolonged unavailability across a multi-tenant fleet?
- Behavioral — Your EKS platform team has built a sophisticated internal developer platform on top of EKS, but adoption has stalled because developers say it's harder to use than their previous VM-based workflow — how do you turn this around?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5354 chars)
- How does Gateway API's `GatewayClass` controller reconciliation interact with the `Gateway` provisioning lifecycle, and what does it mean operationally when a `GatewayClass` enters a `condition.type: Accepted` = `False` state?
- A team deploys an `HTTPRoute` with two `backendRefs` for traffic splitting (80/20), but all traffic goes to one backend. Walk through your complete diagnostic process.
- What are the design trade-offs of using Gateway API's `HTTPRoute` `parentRef.port` field, and when does omitting it cause ambiguous or unintended behavior?
- Describe how you would design and enforce a multi-tier Gateway API architecture where a "platform" team owns infrastructure Gateways and "product" teams own HTTPRoutes, including RBAC, policy guardrails, and audit mechanisms.

_Committed & pushed: yes_

## Run · 2026-12-20 19:02:00

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8145 chars)
- A production EKS cluster running Karpenter suddenly begins provisioning exclusively `x86_64` nodes even though many pods have `kubernetes.io/arch: arm64` node selectors — how do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes job and batch workload reliability — ensuring Jobs, CronJobs, and long-running batch pipelines complete successfully without orphaning resources or overwhelming the cluster?
- Behavioral — Your organization's EKS platform team has just open-sourced an internal Kubernetes operator that became unexpectedly popular, attracting external contributors and production users outside your company. How do you manage the resulting operational, security, and strategic tensions?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes service account token hygiene — ensuring short-lived, audience-scoped IRSA tokens are used correctly and legacy long-lived tokens are eliminated across a large multi-team cluster fleet?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6969 chars)
- How does Gateway API's `HTTPRoute` handle the case where two routes have identical match criteria (same hostname, path, headers), and what are the tie-breaking rules an implementer must follow?
- What is the purpose of Gateway API's `HTTPRoute` `grpcRoute`-style match semantics versus using raw `HTTPRoute` for gRPC, and what are the operational differences between `GRPCRoute` and an `HTTPRoute` targeting a gRPC backend?
- A platform team discovers that after enabling `HTTPRoute` path rewrites via a `URLRewrite` filter, some backend services return absolute redirects (3xx) using their internal path, breaking the client experience. How do you diagnose and fix this?
- How do you think about and implement rate limiting for traffic routed through Gateway API, and what are the trade-offs between doing it at the Gateway layer versus in a service mesh sidecar?

_Committed & pushed: yes_

## Run · 2026-12-21 22:22:55

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8358 chars)
- A production EKS cluster's pods are intermittently failing with `connection refused` on port 443 when calling the Kubernetes API server from within the cluster, but `kubectl` from your bastion works fine. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod security standards (PSS) at scale — ensuring privileged escalation is prevented, host-namespace sharing is controlled, and teams cannot silently bypass policies?
- Behavioral — Your EKS platform team has just been asked to absorb a legacy workload that "cannot be containerized" by its owners, yet leadership expects it to live alongside EKS workloads in the same operational model. How do you handle this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes node and pod-level cost attribution — ensuring per-team, per-environment, and per-workload cloud spend is accurately measured, allocated, and acted upon?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (5573 chars)
- How does Gateway API's `GRPCRoute` differ from using `HTTPRoute` with gRPC-specific configuration, and what are the operational trade-offs of each approach?
- A tenant's `HTTPRoute` suddenly starts returning 404 for all paths after a platform team updates the `Gateway` listener's `allowedRoutes` field. How do you diagnose and resolve this?
- What is the purpose of Gateway API's `HTTPRoute` `SessionPersistence` policy (experimental), how does it work mechanically, and what are its limitations compared to annotation-based session affinity in classic Ingress?
- How would you explain and enforce the Gateway API role-based ownership model (infrastructure provider, cluster operator, application developer) in a real organization, and what breaks when these boundaries are violated?

_Committed & pushed: yes_

## Run · 2026-12-22 20:41:34

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8249 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes egress traffic control — ensuring pods cannot exfiltrate data or reach unintended external endpoints at scale?
- A production EKS cluster's pods are intermittently failing with `no route to host` errors when calling AWS service endpoints, but AWS API calls from EC2 instances in the same VPC succeed. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster upgrade safety — ensuring zero-downtime upgrades across a fleet of clusters with heterogeneous workloads?
- Behavioral — Your EKS platform team is delivering a fully managed internal Kubernetes platform, but you discover that three senior engineers are spending 80% of their time on reactive toil — manually resolving node issues, certificate rotations, and stuck pods — leaving no capacity for strategic improvements. How do you address this?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6337 chars)
- How does Gateway API's `HTTPRoute` `backendRefs` weight field interact with endpoints that become unhealthy during a traffic split, and what are the operational risks?
- A team reports that adding a second `Gateway` listener with TLS passthrough (`tls.mode: Passthrough`) on port 443 breaks existing TLS termination on the same port. What is happening and how do you fix it?
- What are the mechanics and pitfalls of using `HTTPRoute` header-based matching for A/B testing, and how does it interact with caching layers in front of the Gateway?
- How would you debug and resolve a situation where a `Gateway` object is stuck in `Programmed: False` with reason `AddressNotAssigned` for an extended period after creation?

_Committed & pushed: yes_

## Run · 2026-12-23 20:27:55

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8153 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-cluster service discovery and traffic routing — ensuring services can reliably call each other across cluster boundaries without hardcoding endpoints?
- A production EKS cluster's pods are intermittently failing with `etcdserver: request timed out` errors surfacing through the Kubernetes API server — how do you systematically diagnose and remediate this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster-wide cost optimization through Spot and mixed instance-type node pools — ensuring reliability guarantees are met while maximizing cost savings?
- Behavioral — Your EKS platform team has successfully built and operated a shared multi-tenant cluster platform, and leadership now asks you to present a 12-month roadmap. How do you structure the roadmap and prioritize competing investments?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6046 chars)
- How does Gateway API's `HTTPRoute` handle cross-namespace backend references, and what are the exact steps required to make them work securely?
- A cluster runs multiple Gateway API implementations (e.g., Istio and Envoy Gateway installed side by side). What problems arise, and how do you isolate them?
- What is Gateway API's `InfrastructureParameters` (or `parametersRef`) on a `GatewayClass`, and what are the design trade-offs of using it versus implementation-specific annotations?
- Describe how you would implement and validate mutual TLS (mTLS) between the Gateway and upstream backends using Gateway API, and what operational gaps exist today.

_Committed & pushed: yes_

## Run · 2026-12-24 20:28:56

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8436 chars)
- A production EKS cluster's pods are intermittently failing with `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` errors or receiving expired credentials from IRSA, even though the IAM role trust policy and service account annotations appear correct. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes control plane API audit log–based threat detection at scale — ensuring security events are actionable without overwhelming teams with noise?
- Behavioral — Your EKS platform team has just completed migrating 60 teams onto a new shared cluster architecture, but three months later a post-incident review reveals that two major outages were caused by noisy-neighbor resource exhaustion originating from a single tenant. How do you lead the retrospective and prevent recurrence?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes admission control policy-as-code at scale — ensuring policy coverage is comprehensive, testable, and doesn't become a delivery bottleneck?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7949 chars)
- How does Gateway API's `HTTPRoute` handle TLS certificate rotation, and what are the operational risks and best practices for zero-downtime certificate updates on a `Gateway` listener?
- A platform team wants to use Gateway API's `HTTPRoute` to implement blue-green deployments with instant cutover (not weighted traffic splitting). How do you design and execute this safely?
- What is the purpose of Gateway API's `ParentReference` `group` and `kind` fields, and what non-Gateway use cases do they enable?
- Describe how you would perform a live traffic audit to identify all `HTTPRoute` resources in a cluster that have no healthy endpoints behind any of their `backendRefs`, and what remediation steps you would take.

_Committed & pushed: yes_

## Run · 2026-12-25 20:24:59

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8171 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod topology spread constraints at scale — ensuring high availability across zones without over-provisioning?
- A production EKS cluster's pods are intermittently failing with `transport: Error while dialing: dial tcp <node-IP>:10250: connect: connection refused` errors appearing in control-plane logs and causing readiness probe failures — how do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes image supply-chain security — ensuring all container images are signed, scanned, and from approved registries?
- Behavioral — Your organization adopts EKS at scale and the security team demands that every workload use IAM Roles for Service Accounts (IRSA), but six months later an audit reveals that dozens of pods are still using node IAM role credentials — how do you identify, remediate, and prevent this going forward?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7615 chars)
- How does Gateway API's `HTTPRoute` interact with `MergedGateway` mode (as implemented by some controllers like Istio), and what consistency and isolation risks does this introduce?
- What is the purpose of Gateway API's `InfrastructureObjectReference` in `Gateway.spec.infrastructure`, and how does it differ from `GatewayClass.spec.parametersRef`?
- A team is migrating a large number of `Ingress` resources to Gateway API `HTTPRoute` objects. How would you design and execute this migration safely, and what are the most common failure modes?
- How does Gateway API handle the concept of "default backend" (a catch-all when no route matches), and how does this compare to Kubernetes Ingress `defaultBackend`?

_Committed & pushed: yes_

## Run · 2026-12-26 19:17:06

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8402 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes pod-level network encryption using mutual TLS at scale — ensuring service mesh adoption, certificate lifecycle, and observability without introducing prohibitive latency or operational toil?
- A production EKS cluster's CoreDNS pods are healthy, but a subset of application pods intermittently receive `SERVFAIL` or empty responses when resolving internal Kubernetes service names — how do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-tenancy isolation — ensuring strong boundaries between teams sharing a cluster without compromising developer velocity or platform manageability?
- Behavioral — Your EKS platform team is mid-way through a large-scale migration from self-managed Kubernetes to EKS when a critical compliance audit reveals that the existing clusters have no envelope encryption for Kubernetes Secrets at rest — how did you handle the discovery, remediation, and process gap?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6310 chars)
- How does Gateway API's `HTTPRoute` `filters` field interact with `backendRefs`-level filters versus route-level filters, and what are the precedence and ordering semantics a platform team must understand?
- A cluster operator notices that `Gateway` objects are being provisioned with public IP addresses even for internal-only services. How would you architect a governance model to prevent this, and what Gateway API primitives support it?
- What is the Gateway API `PolicyAttachment` pattern, how does it differ from annotations and from embedding policy fields directly in route objects, and what are its conformance guarantees?
- Describe how you would perform a safe, observable migration of a production service from a Kubernetes `Ingress` resource to a Gateway API `HTTPRoute` with zero downtime, including rollback strategy.

_Committed & pushed: yes_

## Run · 2026-12-27 19:25:58

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8213 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes external secrets management at scale — ensuring sensitive configuration is sourced from AWS Secrets Manager or Parameter Store, rotated automatically, and auditable across hundreds of namespaces?
- A production EKS cluster's pods are intermittently failing with `context deadline exceeded` errors when calling other in-cluster services via Kubernetes Service DNS names, but direct pod-IP calls succeed consistently. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes multi-region active-active cluster federation — ensuring consistent policy, traffic failover, and data-plane continuity across AWS regions?
- Behavioral — Your EKS platform team has invested heavily in Karpenter for node autoscaling, but after six months in production, finance reports that EC2 costs have increased 35% compared to the previous Cluster Autoscaler setup, despite node utilization dashboards showing high efficiency. How do you investigate and resolve this?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6814 chars)
- How does Gateway API's `HTTPRoute` `timeouts.backendRequest` differ from infrastructure-level (e.g., load balancer) idle timeouts, and what happens when they are misaligned?
- What is the Gateway API `SupportedFeatures` conformance model, how is it tested, and what should a platform team do when a required feature is listed as unsupported?
- A platform team wants to enforce mutual TLS (mTLS) between the Gateway and backend services. How would you configure this in Gateway API, and what are the trust chain and operational pitfalls?
- Describe how you would implement and test a safe, gradual traffic migration from an `Ingress`-based setup to Gateway API `HTTPRoute` with no downtime, including rollback capability.

_Committed & pushed: yes_

## Run · 2026-12-29 00:04:48

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7922 chars)
- A production EKS cluster's Karpenter node provisioner is launching nodes correctly, but pods remain in `Pending` state for several minutes after the node joins the cluster. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes GPU and accelerated compute workloads at scale — ensuring efficient bin-packing, isolation, driver compatibility, and cost control across multiple teams?
- Behavioral — Your EKS platform team has just completed a major architectural shift to fully private EKS clusters (no public endpoint), and several application teams are now blocked because their existing CI/CD pipelines can no longer reach the Kubernetes API. How do you lead the resolution?
- A production EKS cluster's pods are intermittently failing with `i/o timeout` errors specifically when reaching AWS API endpoints (e.g., S3, STS, ECR) via VPC endpoints, but direct internet-routed calls from the same VPC succeed. How do you systematically diagnose and resolve this?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7625 chars)
- How does Gateway API's `HTTPRoute` `ResponseHeaderModifier` filter differ from `RequestHeaderModifier`, and what are the security and correctness pitfalls of using each?
- A platform team wants to implement request body size limits and connection-level rate limits at the Gateway layer. What are the current Gateway API mechanisms for this, and how would you fill the gaps where the standard API is insufficient?
- Explain the Gateway API `Accepted` versus `Programmed` condition distinction on a `Gateway` object. Why do both exist, and what real-world scenarios produce a state where `Accepted: True` but `Programmed: False`?
- A team is using `HTTPRoute` with weighted `backendRefs` for a canary rollout and reports that traffic distribution is accurate at low RPS but becomes highly skewed at high RPS when connection pooling is enabled in the client. What is happening and how do you fix it?

_Committed & pushed: yes_

## Run · 2026-12-29 21:44:24

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8264 chars)
- A production EKS cluster's pods are failing with `OOMKilled` events at an increasing rate after a recent cluster upgrade, even though application code and resource requests have not changed. How do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes RBAC hygiene at scale — ensuring least-privilege access, detecting privilege drift, and preventing ClusterRole escalation across hundreds of teams?
- Behavioral — Your EKS platform team is managing a fleet of 80+ clusters when a critical CVE is disclosed in the `containerd` runtime with an active exploit. Leadership expects full remediation within 48 hours. Walk me through how you lead the response.
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes readiness and liveness probe correctness — ensuring probes are present, tuned appropriately, and not causing cascading restarts or false-positive evictions in production?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7524 chars)
- How does Gateway API's `HTTPRoute` `URLRewrite` filter interact with `path.replacePrefixMatch` when the matched path contains regex-like characters or trailing slashes, and what are the common bugs this introduces?
- What is the Gateway API `ListenerStatus.attachedRoutes` field, how is it computed, and what should a platform team monitor it for in production?
- A team wants to progressively migrate traffic from an in-cluster legacy service to an external managed API (outside the cluster) using Gateway API. What are the exact mechanisms and limitations you would use?
- How does the Gateway API conformance test suite work, what does it mean for a controller to claim "Extended" conformance, and how should a platform team validate conformance claims before adopting a new implementation?

_Committed & pushed: yes_

## Run · 2026-12-30 23:43:38

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8171 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes VerticalPodAutoscaler (VPA) adoption at scale — ensuring right-sizing without destabilizing production workloads?
- A production EKS cluster's pods are intermittently failing with `kubectl exec` and `kubectl logs` returning `error executing command in container` or `Error from server: error dialing backend: dial tcp <node-IP>:10250` — how do you systematically diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes custom resource definition (CRD) lifecycle safety at scale — ensuring CRD upgrades, schema changes, and removals don't silently break platform stability?
- Behavioral — Your EKS platform team delivers a highly reliable shared cluster platform, but a post-incident review reveals that a single noisy-neighbor workload caused a cluster-wide DNS resolution degradation that lasted 47 minutes before detection. How do you lead the retrospective and redesign the platform's resilience posture?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (6913 chars)
- How does Gateway API's `HTTPRoute` `RequestRedirect` filter differ from a `URLRewrite` filter, and when should a platform team choose one over the other?
- A team wants to serve traffic on a wildcard hostname (`*.example.com`) via `HTTPRoute` while also having a more specific route for `api.example.com`. Explain the exact hostname matching precedence rules and any caveats.
- Describe how you would implement and validate a path-based traffic split where 10% of requests to `/checkout` are routed to a new experimental service, ensuring the split is statistically meaningful in load tests.
- A platform team is considering using Gateway API's experimental `Infrastructure` field on `GatewayClass` to provision cloud load balancers via a custom controller. What are the design responsibilities of such a controller, and what failure modes should be anticipated?

_Committed & pushed: yes_

## Run · 2026-12-31 21:12:47

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (7616 chars)
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes PodDisruptionBudget (PDB) correctness at scale — ensuring every stateful and critical workload is protected without blocking cluster operations like node drains or upgrades?
- A production EKS cluster's pods are intermittently failing with `too many open files` or `failed to create inotify instance: too many open files` errors, but node-level `ulimit` appears unchanged. How do you diagnose and resolve this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes Service mesh (Istio or AWS App Mesh) adoption — ensuring consistent mTLS, observability, and traffic policy without mandating migration timelines teams cannot meet?
- Behavioral — Your EKS platform team has implemented a rigorous change management process to protect cluster stability, but engineering leadership is now telling you that the process is slowing down critical security patches and your team is seen as a bottleneck. How do you handle this?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7257 chars)
- How does Gateway API's `HTTPRoute` interact with Kubernetes `EndpointSlices` versus legacy `Endpoints` objects, and what operational problems can arise when a cluster or controller does not fully support `EndpointSlices`?
- A multi-tenant cluster uses Gateway API with namespace-scoped `HTTPRoutes`. A tenant reports intermittent 502s that correlate with other tenants deploying new routes. What systemic causes would you investigate, and how would you isolate tenant blast radius?
- What is the Gateway API `Infrastructure` label and annotation propagation feature on `Gateway`, and what are the security and operational risks of allowing tenants to influence infrastructure resource labels?
- How does Gateway API handle wildcard hostname matching across `Gateway` listeners and `HTTPRoute` hostnames, and what are the precise precedence and conflict rules when both a wildcard and an exact hostname could match the same request?

_Committed & pushed: yes_

## Run · 2027-01-01 21:35:43

**2 file(s) updated** by sub-agents:

### 📄 AWS-EKS-Senior-Architect-v1.0.md  ·  +4 Q&A  (8109 chars)
- A production EKS cluster's pods are intermittently failing with `dial tcp: lookup <service>.<namespace>.svc.cluster.local: no such host` errors, but only for newly deployed services — existing services resolve fine. How do you diagnose and fix this?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster-wide observability maturity — ensuring every team's workloads produce consistent, actionable metrics, logs, and traces without mandating a single opinionated stack?
- Behavioral — Your EKS platform team has just been given a hard 90-day deadline to achieve SOC 2 Type II readiness across all production clusters. The scope is much larger than initially scoped and the team is already at capacity. How do you lead this effort?
- How do you design an EKS strategy for managing and enforcing workload-level Kubernetes cluster federation and control-plane-as-code — ensuring that dozens of EKS clusters across accounts and regions are provisioned, configured, and drifted-from-desired-state detected in a fully automated, auditable way?

### 📄 Kubernetes-Ingress-and-Gateway-API.md  ·  +4 Q&A  (7651 chars)
- How does Gateway API's `HTTPRoute` `timeout` field interact with streaming responses (e.g., Server-Sent Events or chunked transfer encoding), and what are the pitfalls?
- A platform team wants to use Gateway API to expose services over both HTTP/2 and HTTP/3 (QUIC). What are the current limitations, and how would you design for it?
- Explain how Gateway API's `HTTPRoute` precedence rules interact with a `Gateway` that merges routes from multiple namespaces. What failure modes arise, and how would you prevent them?
- A security audit flags that your Kubernetes Ingress (NGINX) is exposing the `Server: nginx` and `X-Powered-By` response headers. How do you suppress these in Gateway API, and how does the approach differ from the Ingress annotation method?

_Committed & pushed: yes_
