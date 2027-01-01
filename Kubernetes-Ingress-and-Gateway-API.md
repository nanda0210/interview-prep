# Kubernetes Ingress & Gateway API

A reference for external traffic routing in Kubernetes — what Ingress does, why
Gateway API replaced it, and where an API Gateway fits.

**Contents**

- [The three layers at a glance](#the-three-layers-at-a-glance)
- [Part 1 — Ingress](#part-1--ingress)
  - [What it is](#what-it-is)
  - [Why use it](#why-use-it)
  - [The Ingress Controller](#the-ingress-controller)
  - [Ingress vs Service](#ingress-vs-service)
  - [Path-based routing](#path-based-routing)
  - [Host-based routing](#host-based-routing)
  - [TLS termination](#tls-termination)
  - [pathType](#pathtype)
  - [Architecture](#architecture)
  - [Troubleshooting](#troubleshooting)
- [Part 2 — Gateway API](#part-2--gateway-api)
- [Part 3 — API Gateway](#part-3--api-gateway)
- [Choosing between them](#choosing-between-them)
- [Quick answers](#quick-answers)

---

## The three layers at a glance

| | Ingress | Gateway API | API Gateway |
|---|---|---|---|
| **Scope** | One cluster, single namespace | One cluster, multiple namespaces | Multiple clusters, external backends |
| **Type** | Kubernetes API object | Kubernetes API objects | Product, usually outside the cluster |
| **Routing** | Host and path | `HTTPRoute`, `TCPRoute`, `GRPCRoute` | Routes and APIs with versioning, transforms, policies |
| **Implementations** | NGINX, Traefik, HAProxy | Istio, NGINX, Contour | Kong, Apigee, AWS API Gateway, Traefik Hub |
| **Extensibility** | Annotations | Typed resources | Full policy engine |

They compose rather than compete: an API Gateway at the edge, Gateway API
inside the cluster.

---

# Part 1 — Ingress

## What it is

A Kubernetes API object that manages **external HTTP/HTTPS traffic** entering
the cluster and routes it to Services.

- Provides a **single entry point** for multiple applications
- Supports **host-based** and **path-based** routing
- Operates at layer 7, primarily HTTP/HTTPS

```
Internet → Ingress (HTTP/HTTPS) → Service A (/app1) → Pods
                                → Service B (/app2) → Pods
```

## Why use it

Without Ingress, every Service you expose needs its own public IP or cloud
LoadBalancer. That is expensive, hard to manage, and doesn't scale.

| Without Ingress | With Ingress |
|---|---|
| A separate public IP / LoadBalancer per service | One entry point for all services |
| Difficult to manage | Routing rules in one place |
| Not scalable | Scalable and clean |

The cost argument is the one to lead with: cloud load balancers are billed per
hour, per rule, and per GB. Ingress collapses many into one.

## The Ingress Controller

An Ingress object on its own does **nothing**. It is a set of rules; the
controller is the component that reads them and acts.

- Watches Ingress resources and implements their rules
- Configures a reverse proxy to route traffic to the correct Services

Common controllers: **NGINX**, **Traefik**, **HAProxy**, and cloud-specific
ones such as the AWS Load Balancer Controller.

```
Ingress (rules) → Ingress Controller (implements them)
                        ↓
                 Services → Pods
```

> A cluster with no Ingress Controller installed will accept your Ingress YAML
> without complaint and route nothing. This is the single most common reason a
> "correct" Ingress does not work.

## Ingress vs Service

| Service | Ingress |
|---|---|
| Stable network access to Pods | HTTP/HTTPS routing |
| Connects clients to Pods | Routes requests to Services |
| ClusterIP, NodePort, LoadBalancer | Host-based and path-based rules |
| Supports TCP/UDP | Primarily HTTP/HTTPS |
| Usually internal | Usually external |

**Ingress does not replace a Service.** They work in sequence:

```
Internet → Ingress → Service → Pods
```

Ingress handles external routing *to* Services; Services route *to* Pods.

## Path-based routing

Routes to different Services based on URL path.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-ingress
spec:
  rules:
    - http:
        paths:
          - path: /app1
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
          - path: /app2
            pathType: Prefix
            backend:
              service:
                name: backend
                port:
                  number: 80
```

## Host-based routing

Routes on hostname — for multiple applications on different domains.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-ingress
spec:
  rules:
    - host: app1.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
    - host: app2.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: backend
                port:
                  number: 80
```

## TLS termination

Ingress can terminate HTTPS using a TLS Secret that holds the certificate and
private key.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-ingress
spec:
  tls:
    - hosts:
        - example.com
      secretName: example-tls
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
```

Create the Secret:

```bash
kubectl create secret tls example-tls --cert=tls.crt --key=tls.key
```

The Secret must live in the **same namespace** as the Ingress.

## pathType

Defines how a path is matched against the incoming request.

| pathType | Meaning |
|---|---|
| `Prefix` | Matches the path prefix. Most commonly used. |
| `Exact` | Matches the exact path only. |
| `ImplementationSpecific` | Behaviour depends on the controller. |

```yaml
path: /api
pathType: Prefix     # matches /api and /api/users
```

`pathType` is **required** in `networking.k8s.io/v1`. Omitting it is a common
leftover habit from the old `extensions/v1beta1` API.

## Architecture

```
Client (HTTP/HTTPS)
      ↓
   Internet
      ↓
Ingress Controller   (Load Balancer / NodePort)
      ↓
   Ingress           (routing rules)
      ↓
  Services
      ↓
    Pods
```

## Troubleshooting

Work outside-in.

```bash
# 1. The Ingress resource
kubectl get ingress
kubectl describe ingress <name>

# 2. The Ingress Controller
kubectl get pods -n <ingress-namespace>
kubectl logs <controller-pod>

# 3. Services and Endpoints
kubectl get svc
kubectl get endpoints          # empty = selector/label mismatch

# 4. Rules — host, path, annotations
# 5. DNS and TLS certificates
# 6. Application logs
```

**Common causes**

| Symptom | Likely cause |
|---|---|
| Nothing routes at all | Ingress Controller not running |
| 404 from the proxy | Incorrect host or path |
| 502 / 503 | Service not reachable, or wrong service name/port |
| Connection times out | DNS not pointing at the Ingress IP |
| Certificate warnings | TLS secret missing, wrong namespace, or wrong host |
| Works internally, not externally | Firewall or security group blocking traffic |

> Step 3 catches the most common failure: Ingress and Service both look
> perfect, but `kubectl get endpoints` is empty because the Service selector
> matches no Pod labels. Always check endpoints before suspecting the Ingress.

---

# Part 2 — Gateway API

Gateway API is the successor to Ingress, built to fix two structural problems.

**Problem 1: annotations.** Anything beyond host/path rules — timeouts,
rewrites, header matching, traffic splitting — has to be expressed as
controller-specific annotations. They are untyped, unvalidated, and not
portable between controllers.

**Problem 2: scope.** An Ingress is namespace-scoped, but ingress
infrastructure is usually shared. Multiple teams end up editing one object.

Gateway API splits the single overloaded object into **role-oriented
resources**:

| Resource | Owned by | Responsibility |
|---|---|---|
| `GatewayClass` | Infrastructure provider | What kind of gateway exists |
| `Gateway` | Cluster operator | Listeners, ports, TLS |
| `HTTPRoute` / `TCPRoute` / `GRPCRoute` | Application developer | Routing rules |

That separation is the point. A platform team owns the `Gateway`; application
teams attach routes **from their own namespaces** without touching shared
configuration.

```
Client → External Load Balancer
       → Gateway (GatewayClass: Istio / NGINX / Contour)
       → Routes (HTTPRoute, TCPRoute, GRPCRoute)
       → Services → Pods        [namespaces: team-a, team-b, team-c]
```

It is also typed: traffic splitting, header matching, and gRPC routing are
first-class fields rather than annotation strings.

---

# Part 3 — API Gateway

A different category — a product at the edge, not a Kubernetes object. It owns
cross-cutting concerns that neither Ingress nor Gateway API addresses:

- Authentication and authorization
- Rate limiting and quotas
- Caching
- WAF
- Analytics
- Request/response transformation
- API versioning

It can route to multiple clusters *and* to things that are not clusters at all.

```
Client → Load Balancer or CDN
       → API Gateway (Kong, Apigee, AWS API Gateway, Traefik Hub)
       → Routes / APIs (versioning, transforms, policies)
       → Backends: multiple clusters, microservices, legacy systems,
                   serverless functions, third-party APIs
```

---

## Choosing between them

| Situation | Use |
|---|---|
| Single cluster, one team, simple host/path rules | **Ingress** |
| Multiple teams or namespaces sharing ingress infrastructure | **Gateway API** |
| Traffic splitting, header matching, gRPC routing | **Gateway API** |
| Auth, rate limiting, quotas, API versioning | **API Gateway** |
| Backends beyond Kubernetes | **API Gateway** |

---

## Quick answers

**What is Ingress?**
A Kubernetes object that routes external HTTP/HTTPS traffic to Services using
host and path rules, giving many applications one entry point instead of one
load balancer each.

**Does Ingress replace a Service?**
No. Ingress routes external traffic to Services; Services route to Pods.

**What are Ingress's limitations?**
It is namespace-scoped and overloads annotations for anything beyond host/path
rules, which makes configuration controller-specific and unportable. Gateway
API replaces it with typed, role-separated resources so platform and
application teams own different objects.

**Does Gateway API replace an API Gateway?**
No. Gateway API is in-cluster traffic routing. An API Gateway is an edge
product handling policy, authentication, and routing across systems.

**My Ingress isn't working — what do you check?**
Outside-in: is the controller running, do the host and path match, does
`kubectl get endpoints` return Pods, is DNS pointing at the Ingress IP, is the
TLS secret present in the right namespace. Empty endpoints is the most common
cause and points at a Service selector mismatch, not the Ingress.


---

## 🗓️ Added 2026-10-16 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-16 18:37 -->

### Q: What is the difference between a Kubernetes Ingress resource and the Gateway API, and when would you choose one over the other?

Ingress is the original Kubernetes HTTP(S) routing abstraction, backed by a controller (e.g., NGINX, Traefik) and a single `Ingress` resource kind. It handles basic host/path-based routing but relies heavily on vendor-specific annotations for advanced features like header manipulation, traffic splitting, or timeouts. The Gateway API is a newer, standardized set of CRDs (`GatewayClass`, `Gateway`, `HTTPRoute`, `TCPRoute`, etc.) designed with role separation, extensibility, and richer semantics built in. Choose Ingress for simple, stable workloads where the team is already familiar with it and advanced routing is not needed. Choose Gateway API when you need multi-tenancy (infrastructure vs. application team role split), protocol diversity (TCP, gRPC, TLS passthrough), or portable advanced traffic management without annotation lock-in.

---

### Q: Explain the role-oriented model of the Gateway API and how it improves multi-team operations.

The Gateway API defines three distinct personas: **infrastructure provider** (manages `GatewayClass`), **cluster operator** (manages `Gateway`), and **application developer** (manages `HTTPRoute`/`GRPCRoute`). This separation means a platform team can provision and own the load-balancer lifecycle while application teams attach routes to a shared Gateway without touching its configuration, enforced through Kubernetes RBAC. `ReferenceGrant` further controls cross-namespace route-to-backend references, preventing unauthorized traffic targeting. In contrast, Ingress conflates all concerns into one resource, making least-privilege delegation difficult. This model scales well in large organizations where security boundaries between infra and dev teams are mandatory.

---

### Q: A production Ingress is returning 502 errors intermittently for one service but not others. Walk me through your troubleshooting process.

**Start at the data plane:**
1. Check Ingress controller pod logs (`kubectl logs`) for upstream connect errors or timeout messages to isolate whether the controller can reach the backend.
2. Verify the `Service` selector matches running pod labels and that `Endpoints` (or `EndpointSlices`) are populated (`kubectl get endpoints <svc>`).
3. Confirm backend pods are healthy — check readiness probes, pod events, and recent restarts.

**Check configuration:**
4. Inspect the Ingress resource for correct `serviceName`/`servicePort` and any annotation overrides (e.g., custom timeouts, proxy buffer sizes).
5. Review whether the controller's generated upstream config (e.g., NGINX `nginx.conf` via `kubectl exec`) actually reflects the current state.

**Network layer:**
6. Test direct connectivity from the controller pod to the service ClusterIP and to a pod IP to rule out CNI or NetworkPolicy issues.
7. Look at HPA or pod disruption — if the target pods are being replaced rapidly, short endpoint propagation delays can cause transient 502s; consider tuning `minReadySeconds` or `preStop` lifecycle hooks.

---

### Q: How does TLS termination work with Kubernetes Ingress, and what are the security considerations you must address?

TLS termination at the Ingress controller means the controller decrypts HTTPS traffic and forwards plain HTTP (or re-encrypted HTTPS) to backend pods. You reference a Kubernetes `Secret` of type `kubernetes.io/tls` in the Ingress `tls` block; the controller mounts the cert/key and presents it to clients. **Security considerations:**
- **Secret access control:** The controller's service account must read `Secret` resources; scope this with RBAC to specific namespaces to limit blast radius.
- **Certificate rotation:** Use cert-manager with an `Issuer`/`ClusterIssuer` to automate renewal and trigger controller reloads without downtime.
- **Re-encryption vs. passthrough:** For compliance workloads (PCI, HIPAA), plain-text backend traffic may be unacceptable; use TLS passthrough (via SNI) or re-encrypt to the pod and validate backend certificates.
- **Cipher suites & TLS version:** Enforce TLS 1.2+ and strong cipher suites via controller-specific annotations or a global ConfigMap; avoid defaults that may still allow weak ciphers.
- **Secret sprawl:** Avoid storing wildcard certs in multiple namespaces; use a single source of truth and sync with tools like External Secrets Operator.


---

## 🗓️ Added 2026-10-17 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-17 17:45 -->

### Q: How does the Gateway API's role-oriented model (GatewayClass, Gateway, HTTPRoute) improve multi-tenant cluster management compared to the flat Ingress model?

The Gateway API separates concerns across three distinct personas: infrastructure providers manage **GatewayClass**, cluster operators manage **Gateway**, and application developers manage **HTTPRoute** (or other route types). This role separation means namespace-scoped teams can own their routing rules without requiring cluster-admin privileges, which is impossible with Ingress where a single resource conflates infrastructure and application concerns. Cross-namespace route attachment, controlled via `allowedRoutes` and `ReferenceGrant`, gives operators fine-grained control over which namespaces can bind to a shared Gateway. In practice this eliminates the dangerous anti-pattern of granting developers broad RBAC on Ingress resources just so they can manage their own paths.

---

### Q: Describe a production incident where Ingress annotations diverged between two controllers (e.g., nginx and Traefik) running in the same cluster. How would you prevent and detect this?

Annotation-based configuration is controller-specific and silently ignored by any controller that doesn't recognise it, so running two controllers means a single Ingress object may be interpreted differently or partially, leading to split-brain routing. Prevention starts with enforcing `ingressClassName` on every resource and using admission webhooks or OPA/Kyverno policies that reject Ingress objects lacking it or using unknown classes. Detection relies on controller-emitted events and status sub-resources — scrape `kubectl get ingress -o jsonpath='{.status}'` in CI or alert on Ingress objects whose `loadBalancer.ingress` field is empty for more than N minutes. The long-term fix is migrating to Gateway API, where the typed spec (not free-form annotations) is validated by the API server itself.

---

### Q: What strategies would you use to achieve canary or traffic-weighted routing with Kubernetes Ingress, and what are the limitations of each approach?

Most nginx-based Ingress controllers support canary via annotations (`nginx.ingress.kubernetes.io/canary-weight`), but this is controller-specific, not portable, and limited to simple percentage splits without header/cookie matching in some versions. Service Mesh integration (Istio `VirtualService`) overlaid on top of Ingress gives richer traffic shaping but adds operational complexity and a second control plane. The Gateway API's **HTTPRoute** `backendRefs` with `weight` fields provides a portable, spec-level canary primitive that works across conformant implementations without annotations. The key limitation of weight-based approaches is that weights apply at the request level, not session level, so sticky sessions require additional affinity configuration to avoid users bouncing between versions mid-session.

---

### Q: A team reports intermittent 502 errors during rolling deployments behind an Ingress. Walk through your systematic diagnosis and the architectural changes that would prevent it.

502s during rollouts typically indicate the Ingress controller is forwarding traffic to pods that have already received `SIGTERM` but whose endpoints haven't been pruned from `kube-proxy`/iptables yet — a race between the endpoint reconciliation loop and pod shutdown. Diagnosis steps: correlate 502 timestamps with deployment events (`kubectl rollout history`), inspect controller access logs for upstream connection errors, and check endpoint churn with `kubectl get endpoints -w`. The fix involves two coordinated changes: add a `preStop` lifecycle hook with a short sleep (e.g., 5s) so the pod stays routable until endpoint removal propagates, and configure `minReadySeconds` plus a `readinessProbe` to ensure new pods are serving before old ones are terminated. At the controller level, enabling `keepalive` upstream connections and setting `proxy_next_upstream` correctly prevents a single failed upstream from surfacing as a user-visible 502.


---

## 🗓️ Added 2026-10-18 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-18 17:48 -->

### Q: How would you implement cross-namespace routing with the Gateway API, and what security controls prevent abuse?

The Gateway API introduces **ReferenceGrant** as the explicit mechanism allowing a resource in one namespace to reference a resource in another. Without a ReferenceGrant in the target namespace, cross-namespace references are silently rejected, making isolation the secure default. In practice, a platform team owns the Gateway in an `infra` namespace, and application teams create HTTPRoutes in their own namespaces that attach to it via `parentRefs`; the platform team grants attachment only to approved namespaces via ReferenceGrant. This contrasts sharply with Ingress, where cross-namespace backend references were either unsupported or controlled only by ad-hoc annotations. Key security controls to highlight:
- **ReferenceGrant** scoping: grants are namespace-scoped and can be limited to specific resource kinds and names.
- **Gateway `allowedRoutes`** field restricts which namespaces/labels can attach routes, giving a second layer of defense.
- RBAC still applies independently; a team can't create a ReferenceGrant they don't have write access to.
- Auditing ReferenceGrants and Gateway `allowedRoutes` policies should be part of your compliance runbook.

---

### Q: Walk me through how you would debug a situation where an HTTPRoute is accepted by the controller but traffic is still returning 404.

The Gateway API surfaces condition types on the route's `status` field—start with `kubectl get httproute <name> -o yaml` and inspect `.status.parents[].conditions`. A route can be `Accepted: True` (the controller parsed it) yet `ResolvedRefs: False` (a backend Service or port doesn't exist), which produces 404s. Common root causes include:
- **Service name or port mismatch** – the HTTPRoute references a port number that differs from what the Service exposes.
- **Missing ReferenceGrant** – backend is in another namespace and the grant was not created.
- **Hostname mismatch** – the Gateway listener's `hostname` glob doesn't cover the HTTPRoute's declared hostname.
- **Weight summing to zero** – a misconfigured traffic split where all backends have weight 0.
After fixing references, confirm the controller has re-reconciled by checking the condition's `observedGeneration` matches the route's `generation`. Correlate with controller logs and, if using a mesh integration, with sidecar proxy config dumps (e.g., `istioctl proxy-config routes`).

---

### Q: What are the trade-offs between handling SSL passthrough at the Ingress/Gateway layer versus terminating TLS inside the application pod?

**SSL passthrough** forwards encrypted traffic directly to the pod; the Ingress/Gateway operates at L4 and cannot inspect HTTP headers, apply routing rules based on paths, or reuse certificates centrally. It is appropriate when the application requires mutual TLS end-to-end (e.g., database clients that validate server identity) or when regulatory requirements prohibit decryption at the edge. **TLS termination at the gateway** enables L7 features—path-based routing, header manipulation, rate limiting, WAF integration—and centralizes certificate lifecycle management (e.g., cert-manager issuing Let's Encrypt certs). The trade-offs:
- Passthrough loses observability; you can't log HTTP request details at the proxy layer.
- Gateway termination introduces a trust boundary: traffic inside the cluster is plaintext unless you add a service mesh for mTLS.
- Certificate rotation is simpler at the gateway; per-pod termination requires distributing and rotating secrets to every workload.
- Performance: termination at the gateway offloads crypto from application CPUs but concentrates load on the proxy fleet.
In most multi-tenant SaaS platforms, gateway termination plus in-cluster mTLS via a service mesh is the preferred balance.

---

### Q: How do you approach rate limiting and request authentication at the Ingress/Gateway layer, and what changes when you move from Ingress annotations to the Gateway API's extensibility model?

With NGINX Ingress, rate limiting is implemented via controller-specific annotations (`nginx.ingress.kubernetes.io/limit-rps`), which are opaque strings with no schema validation and vary across controller versions. Authentication (JWT, OAuth2) similarly relies on annotations or auxiliary sidecar patterns. The Gateway API addresses this through **policy attachment** using vendor extension resources such as `RateLimitPolicy` or `AuthPolicy` CRDs that attach to a Gateway or HTTPRoute via `targetRef`. Key improvements:
- **Portability boundary is explicit**: core Gateway API spec is portable; policies are implementation-specific but follow a common attachment pattern documented in GEP-713.
- **Hierarchical precedence**: a Gateway-level policy sets defaults/overrides; an HTTPRoute-level policy can narrow but not exceed Gateway limits, enforcing tenant guardrails.
- **Status feedback**: policy resources surface their own conditions, so you can tell whether a policy was accepted, conflicted, or overridden.
- **Validation**: because policies are typed CRDs, schema validation happens at admission time rather than at runtime annotation parsing.
Operationally, migration means replacing annotation-based configs with new CRD manifests and updating CI validation pipelines to lint against the new schemas—plan for parallel environments during the cutover.


---

## 🗓️ Added 2026-10-19 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-19 20:21 -->

### Q: How would you debug a situation where an HTTPRoute is correctly configured but traffic is not reaching the backend pods?

**Model Answer:**
Start by verifying the full resource chain: confirm the GatewayClass is accepted by the controller, the Gateway has a `Ready` condition, and the HTTPRoute's `parentRef` matches the correct Gateway name and namespace. Check HTTPRoute status conditions—controllers surface `ResolvedRefs` and `Accepted` conditions that indicate misconfigured backend references or namespace permission issues. Validate that a ReferenceGrant exists if the HTTPRoute and Service are in different namespaces, as missing grants silently block traffic. Inspect the data-plane proxy logs (e.g., Envoy access logs in Istio or Contour) to see whether requests arrive at the proxy but fail upstream, pointing to a pod-readiness or port mismatch. Use `kubectl port-forward` directly to the backend Service and pods to isolate whether the issue is in the gateway layer or the application itself. Finally, verify NetworkPolicies are not blocking traffic from the gateway's pod CIDR to the backend pods, a frequently overlooked cause.

---

### Q: What are the performance and operational trade-offs of running a single shared Ingress controller versus one controller per namespace or team?

**Model Answer:**
A single shared controller minimizes resource overhead and simplifies certificate management and observability, but creates a "noisy neighbor" problem—one team's heavy traffic or misconfigured annotation can degrade routing for all. It also concentrates blast radius: a controller crash or bad config reload affects the entire cluster. Per-team controllers (using `IngressClass` or separate GatewayClasses) provide fault isolation, independent upgrade cadences, and cleaner RBAC boundaries, at the cost of multiplied resource consumption and more complex certificate/DNS management. The Gateway API's role model is specifically designed to ease this trade-off: platform teams own GatewayClass and Gateway objects, while application teams manage their own HTTPRoutes without needing cluster-wide privileges. In practice, a middle ground—one controller per environment tier (e.g., public-internet vs. internal)—often balances isolation with operational simplicity. Capacity planning must account for connection table size and TLS handshake overhead when consolidating many domains onto one controller.

---

### Q: How do you handle certificate lifecycle management for Ingress or Gateway resources at scale, and what can go wrong?

**Model Answer:**
cert-manager is the de-facto standard: it watches Ingress `tls` blocks or `Certificate` CRDs and automates ACME (Let's Encrypt) or internal CA issuance and renewal. For Gateway API, cert-manager's `Gateway` support allows attaching certificates directly to `Gateway` listeners via `certificateRefs`, decoupling cert provisioning from HTTPRoute authors. Common failure modes include: ACME HTTP-01 challenge failures when the Ingress controller rewrites paths before the solver pod can respond; rate-limit exhaustion on Let's Encrypt's 50-certs-per-domain-per-week limit during mass rollouts; and certificate Secret propagation lag causing brief TLS errors after renewal. At scale, wildcard certificates with DNS-01 challenges reduce the number of certificates needed but require DNS provider credentials with broad write access, a security concern that should be scoped tightly via IAM. Monitoring certificate expiry with Prometheus metrics from cert-manager and alerting at 30 and 7 days before expiry is essential. Store Secrets in an external vault (e.g., HashiCorp Vault, AWS Secrets Manager) and sync with the External Secrets Operator to avoid storing sensitive key material solely in etcd.

---

### Q: Walk me through how you would migrate a production workload from Ingress resources to the Gateway API with zero downtime.

**Model Answer:**
Begin with an inventory of all Ingress objects, their annotations, and controller-specific behavior—many annotations have no direct Gateway API equivalent and require translation to policy attachments or vendor CRDs. Run the Gateway API controller in parallel alongside the existing Ingress controller; both can coexist because they watch different resource kinds. Create equivalent GatewayClass, Gateway, and HTTPRoute resources in a staging environment and validate functional parity, paying special attention to rewrite rules, header manipulation, and auth integrations. For cutover, use weighted DNS or an upstream load balancer to shift a small percentage of traffic (e.g., 5%) to the new Gateway endpoint, monitor error rates and latency, then gradually increase. Keep the old Ingress resources live until the new path is fully validated—do not delete them prematurely. Implement automated rollback by scripting DNS weight reversion if error-rate thresholds are breached. Document annotation-to-policy mapping for your team because institutional knowledge of Ingress annotations is often undocumented and critical for post-migration support.


---

## 🗓️ Added 2026-10-20 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-20 18:54 -->

### Q: How would you design a blue/green deployment strategy using Gateway API HTTPRoute traffic splitting, and what rollback mechanism would you implement?

Blue/green with Gateway API uses `HTTPRoute` `backendRefs` weights—initially 100% to the blue `Service`, then shifting weight to green incrementally or atomically. Unlike canary, blue/green typically cuts over fully at once, so you'd set green's weight to 100 and blue's to 0 in a single `kubectl apply`, which is atomic from the API server's perspective. Rollback is equally fast: revert the weight fields or apply the previous `HTTPRoute` manifest from version control. Key considerations:

- **Readiness gates**: Ensure green pods pass readiness probes before shifting weight; combine with a pre-flight smoke test against a header-matched shadow route.
- **Session affinity**: Stateful sessions mid-flight may break on cutover; use cookie-based affinity or drain blue gracefully with a 0-weight (not deletion) so existing connections complete.
- **GitOps integration**: Store `HTTPRoute` manifests in Git; a failed deployment triggers a PR revert or ArgoCD sync to the last known-good revision.
- **Observability gate**: Wire a Prometheus/Datadog query into your CD pipeline—if error rate on green exceeds threshold within N minutes, the pipeline auto-reverts the weight, keeping MTTR low.

---

### Q: Explain how GatewayClass infrastructure parameters work, and how you would use them to enforce organizational standards across multiple Gateway instances.

`GatewayClass` accepts a `parametersRef` field pointing to a provider-specific custom resource (e.g., `GatewayClassConfig` for Envoy Gateway or `AWSGatewayClassConfig` for ACK). This lets platform teams encode defaults—load balancer tier, logging level, connection limits, or VPC/subnet placement—in a single object that every `Gateway` referencing that class inherits. To enforce organizational standards:

- Define separate `GatewayClasses` per tier (e.g., `internal`, `external-public`, `partner-dmz`), each pointing to a parameters object with pre-approved settings.
- Use RBAC to restrict who can create or modify `GatewayClass` resources to the platform team; application teams only select the appropriate class name.
- Validate compliance with an OPA/Gatekeeper or Kyverno policy that rejects `Gateway` resources referencing unapproved class names or attempting to override restricted fields.
- Apply mutating webhooks to stamp organizational labels and ownership annotations onto every `Gateway` at admission time, enabling cost attribution and audit.
- Periodically reconcile parameters objects through GitOps; drift triggers alerts rather than silent overrides.

---

### Q: What happens to in-flight requests during an Ingress controller rolling update, and how do you minimize request loss?

During a rolling update the old controller pod begins terminating while the new one starts. The gap creates two risk windows: (1) the terminating pod stops accepting new connections before draining existing ones, and (2) `kube-proxy`/iptables rules may still route traffic to a terminating pod. Mitigation strategies:

- **`preStop` hook + sleep**: Add a `preStop` hook that sleeps 5–15 s before the process begins its shutdown sequence, giving `kube-proxy` time to remove the endpoint from the service.
- **`terminationGracePeriodSeconds`**: Set this high enough to outlast the longest expected request (e.g., long-poll or file upload); the controller's own drain timeout should be slightly shorter.
- **PodDisruptionBudget**: Set `minAvailable` to at least 1 so the rollout never takes all replicas down simultaneously.
- **`maxUnavailable: 0`** in the Deployment ensures a new pod is healthy before an old one is terminated, keeping capacity constant.
- **Connection draining at the LB layer**: Cloud load balancers (AWS NLB/ALB, GCP LB) support connection draining; configure deregistration delay to overlap with the `preStop` sleep.
- After the rollout, validate with metrics: watch for 502/504 spikes and `upstream_response_time` anomalies in the controller's access logs.

---

### Q: How would you implement and test a WAF policy at the Gateway layer, and what are the operational pitfalls of doing so?

A WAF at the Gateway layer is typically implemented via an extension point: an `ExtensionRef` in an `HTTPRoute` filter (Gateway API) or a custom annotation/sidecar (Ingress). Providers like Envoy Gateway support `SecurityPolicy` CRDs that attach OWASP Core Rule Set (CRS) logic; others delegate to an external WAF (AWS WAF, Cloudflare, ModSecurity sidecar).

**Implementation steps:**
1. Deploy the WAF as a `SecurityPolicy` (or equivalent) referencing the `Gateway` or specific `HTTPRoute`.
2. Start in **detection mode**: log rule matches without blocking, then analyze false-positive rate against real traffic for at least one traffic cycle.
3. Promote to **prevention mode** rule-by-rule, not wholesale, to limit blast radius.
4. Write integration tests (OWASP ZAP, Nikto, or custom scripts) in your CI pipeline that assert known attack payloads (SQLi, XSS, path traversal) are blocked and return 403.

**Operational pitfalls:**
- **False positives on legitimate traffic** (e.g., JSON bodies triggering SQL injection rules); require a tuning process and a rule-exclusion workflow.
- **Latency overhead**: Regex-heavy rule evaluation adds CPU and latency; benchmark at production request rates before enabling.
- **Rule-set drift**: CRS updates can introduce new false positives; treat CRS version bumps as deployable changes with a validation gate.
- **Bypass via chunked encoding or HTTP/2 normalization quirks**: Verify the WAF engine normalizes requests before inspection.


---

## 🗓️ Added 2026-10-21 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-21 19:07 -->

### Q: How would you configure and operationalize header-based routing with Gateway API HTTPRoute, and what pitfalls should you watch for in production?

Header-based routing is expressed in HTTPRoute via `matches[].headers` fields, supporting exact, prefix, and regex match types. A common pattern is routing canary traffic by injecting an `X-Canary: true` header at the client or via a middleware, then matching that header to a separate backend. **Key pitfalls:**

- **Regex support is controller-dependent** — the Gateway API spec marks regex as an optional feature (`RegularExpression` conformance level), so verify your implementation actually supports it before relying on it.
- **Header order and case sensitivity** — HTTP/2 lowercases headers, but HTTP/1.1 does not; ensure your match values are lowercase and that the upstream service doesn't strip or rename headers.
- **Security exposure** — if external clients can spoof the routing header, they can target internal or canary backends directly; always strip untrusted header values at the Gateway before re-evaluating them, or use signed tokens instead.
- **Observability gap** — header matches are invisible in standard access logs; instrument your controller's metrics or add a response header echoing the matched route for traceability.
- Test routing logic with synthetic traffic using tools like `curl -H` in staging, and use `httproute` status conditions (`ResolvedRefs`, `Accepted`) to confirm the controller has reconciled the intended configuration.

---

### Q: What is GatewayClass and how does its lifecycle affect cluster-wide routing availability?

`GatewayClass` is a cluster-scoped resource that names and configures an Ingress/Gateway controller implementation, analogous to `StorageClass` for volumes. Each `Gateway` references exactly one `GatewayClass`; if the class is deleted or its controller is uninstalled, all `Gateway` objects referencing it will lose reconciliation and existing data-plane configuration may become stale or entirely removed, depending on the implementation. **Operational implications:**

- **Controller uninstall order matters** — always drain and migrate `Gateway`/`HTTPRoute` resources before removing a `GatewayClass` to avoid traffic blackholes.
- **`controllerName` field is immutable** — changing the backing controller requires creating a new `GatewayClass` and migrating resources, not editing the existing one.
- **Status propagation** — the `Accepted` condition on `GatewayClass` tells you whether the responsible controller is running; use this in readiness checks and alerting.
- **Multi-implementation clusters** — you can run multiple `GatewayClass` objects side-by-side (e.g., internal Envoy Gateway and external NGINX), but teams must coordinate naming conventions to prevent accidental cross-attachment.

Always treat `GatewayClass` as an infrastructure-level resource managed by platform engineers, with RBAC restricting who can create or modify it.

---

### Q: How would you handle a scenario where Ingress or HTTPRoute changes are deployed continuously by CI/CD and cause transient 502 errors in production?

Transient 502s during rapid route updates typically stem from the controller's reconciliation loop applying partial state — e.g., updating the upstream list before the route rule is consistent — or from backend pods not yet being ready when the route is activated. **Mitigation strategy:**

- **Synchronize route rollout with deployment readiness** — use `kubectl rollout status` or wait on `Deployment` readiness gates before applying new `HTTPRoute` manifests in the pipeline.
- **Use `ReferenceGrant` and service pre-creation** — ensure the target `Service` and its `Endpoints` exist and are healthy before the route references them; an HTTPRoute pointing at a service with zero ready endpoints will 502 immediately.
- **Progressive apply with health checks** — apply route changes in stages (e.g., shift 10% weight first, validate error rate, then shift 100%) rather than atomic cutover.
- **Controller reconciliation batching** — some controllers (e.g., Envoy-based) batch xDS updates; understand your controller's push interval and tune it to reduce partial-state windows.
- **Canary the route change itself** — treat the `HTTPRoute` manifest as an artifact with a version, deploy a shadow copy alongside the existing one, and use weight-based splitting to validate before full promotion.

Instrument your CI/CD pipeline with a post-deploy smoke test that asserts HTTP 200 on critical paths within a configurable timeout before marking a deployment successful.

---

### Q: A team reports that their Ingress resource works correctly in one namespace but identical configuration fails silently in another. Walk me through your diagnostic approach.

"Silent failure" in a second namespace usually means the Ingress is accepted by the API server but ignored or misconfigured at the controller level. **Diagnostic steps:**

1. **Check Ingress status** — `kubectl get ingress -n <ns> -o yaml`; a missing or empty `status.loadBalancer.ingress` field indicates the controller has not reconciled the resource, often due to a missing or mismatched `ingressClassName`.
2. **Verify IngressClass and controller scope** — confirm the `IngressClass` referenced exists cluster-wide, and check whether the controller is configured with `--watch-namespace` or `--ingress-class` flags that exclude the failing namespace.
3. **Inspect controller logs** — filter for the failing namespace and Ingress name; common messages include "ignoring ingress without class annotation," namespace access errors, or RBAC denial.
4. **RBAC audit** — the controller's `ServiceAccount` must have `get/list/watch` on `Ingress` and `Secret` resources in every namespace it serves; a missing `RoleBinding` in the new namespace silently blocks reconciliation.
5. **Secret and TLS availability** — if TLS is configured, confirm the referenced `Secret` exists in the same namespace as the Ingress; controllers do not cross namespaces for secrets unless explicitly allowed.
6. **Annotation parity** — diff annotations between working and failing namespaces; some controllers require namespace-level annotations or `ConfigMap` entries to enable features like auth or rewrites.
7. **NetworkPolicy** — confirm no `NetworkPolicy` in the new namespace blocks traffic from the Ingress controller's pod namespace to the backend pods.

Resolve by correcting the `ingressClassName`, adding required RBAC, and ensuring all referenced secrets are present, then verify with an end-to-end `curl` through the Ingress hostname.


---

## 🗓️ Added 2026-10-22 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-22 19:03 -->

### Q: How would you design an observability stack specifically for Ingress/Gateway-layer traffic, and what signals matter most?

**Answer:**
- **Golden signals to capture at the gateway**: request rate, error rate (4xx vs 5xx split), latency percentiles (p50/p95/p99), and active connection count. Distinguish upstream errors (backend) from gateway errors (routing, TLS, auth).
- **Access logs**: emit structured JSON logs with fields like `route`, `backend`, `status`, `latency_ms`, `upstream_pod`, and `tls_version` so logs are queryable and correlatable with traces.
- **Metrics**: most controllers expose Prometheus metrics natively (e.g., `nginx_ingress_controller_requests_total`, Envoy's `cluster.upstream_rq_*`). Create per-route/per-backend dashboards so you can isolate which HTTPRoute or Ingress rule is degraded.
- **Distributed tracing**: propagate `traceparent`/`x-request-id` headers at the gateway layer and sample traces into a backend (Jaeger, Tempo). This links a gateway 502 to a specific backend span.
- **Alerting thresholds**: alert on error-rate spikes above baseline *per route*, not only globally—a noisy tenant must not hide a critical service degrading.
- **Pitfall**: many teams only monitor the controller pod's health, missing per-upstream latency degradation that only appears in backend-level metrics.

---

### Q: How do you manage conflicting Ingress or HTTPRoute rules when multiple teams deploy resources targeting the same hostname or path, and how does the Gateway API handle conflict resolution?

**Answer:**
The Gateway API defines a deterministic **conflict resolution** model: if two HTTPRoutes match the same hostname and path with equal specificity, the older resource wins (by `creationTimestamp`); ties are broken lexicographically by namespace/name. Nginx Ingress and similar controllers have historically merged rules silently or applied last-write-wins, which is unpredictable at scale.

Key practices:
- **Use ReferenceGrants and namespace isolation** so routes from different teams attach only to Gateways they are permitted to use, reducing the blast radius of conflicts.
- **Specificity rules**: more specific path matches (`/api/v2/orders` beats `/api`) and more specific header matches take precedence; understanding this prevents unexpected routing.
- **Admission webhooks / policy controllers** (e.g., OPA Gatekeeper) can enforce hostname uniqueness at admission time rather than discovering conflicts at runtime.
- **Status conditions** on HTTPRoute (`ResolvedRefs`, `Accepted`) will reflect conflict or rejection—monitoring these conditions via alerts or a controller-runtime reconciler is essential for fast detection.
- **Behavioral pitfall**: a conflicting Ingress rule being silently dropped means traffic silently 404s; teams rarely check controller logs for "skipped" annotations.

---

### Q: What are the architectural implications of using an external load balancer (e.g., AWS NLB/ALB) in front of an in-cluster Ingress controller versus relying solely on the cloud provider's Ingress controller (e.g., AWS Load Balancer Controller)?

**Answer:**
**In-cluster controller behind a cloud LB (NLB → nginx/Envoy):**
- Full control over routing logic, middleware (auth, rate-limiting, header manipulation), and upgrade cadence.
- NLB operates at L4, so TLS termination and HTTP routing happen inside the cluster—giving you richer, controller-native features.
- Additional network hop increases latency slightly; the in-cluster controller becomes a potential bottleneck and must be scaled horizontally.
- Easier portability—the same controller config works on any cloud or on-prem.

**Cloud-native controller (ALB Ingress / AWS LBC):**
- TLS termination and routing offloaded to a managed service—reduces operational burden and leverages AWS WAF, ACM, and Shield natively.
- ALB is provisioned *per Ingress* by default, which causes cost explosion and IP exhaustion in multi-service clusters without IngressGroup annotations to merge rules.
- Feature set is gated by what AWS exposes via annotations; advanced routing (e.g., gRPC, traffic mirroring) may be unavailable or require workarounds.
- Tighter AWS lock-in; migrating to another cloud or on-prem requires rewriting Ingress annotations entirely.

**Decision criteria**: choose cloud-native when managed TLS, WAF integration, and reduced ops overhead outweigh portability and advanced feature needs; choose in-cluster when you need fine-grained control, multi-cloud portability, or features the cloud LB doesn't support.

---

### Q: Walk me through how you would safely migrate a production workload from Kubernetes Ingress to Gateway API HTTPRoute with zero downtime.

**Answer:**
1. **Audit existing Ingress**: export all rules, annotations, and TLS secrets; map each annotation to its Gateway API equivalent (e.g., `nginx.ingress.kubernetes.io/rewrite-target` → HTTPRoute `URLRewrite` filter). Identify any annotations with no direct equivalent—these need custom policies or `ExtensionRef`.
2. **Deploy a parallel Gateway**: install the Gateway API CRDs and configure a new `Gateway` resource (potentially using the same controller if it supports both APIs, e.g., ingress-nginx ≥ 1.9 or Cilium). Point it to a *separate* cloud LB or a second listener so it handles no live traffic yet.
3. **Create HTTPRoutes mirroring Ingress rules**: configure identical hostnames and paths on the new HTTPRoutes. Use traffic mirroring (`RequestMirror` filter) from the old Ingress to shadow-copy requests to the new backend—validate behavior without affecting production responses.
4. **Shift traffic incrementally**: update DNS (weighted routing, or TTL-lowered A records) to send a small percentage of traffic to the new Gateway LB. Monitor error rate, latency, and backend logs in parallel.
5. **Validate and cut over**: once metrics match, shift 100% of DNS traffic to the new Gateway. Keep the old Ingress resource live (but receiving no traffic) for a rollback window—revert DNS if issues arise within the rollback period.
6. **Cleanup**: delete old Ingress resources and decommission the old controller or listener. Remove deprecated annotation-based logic and document the new HTTPRoute-based configuration in your GitOps repo.
7. **Pitfalls**: session-affinity annotations, custom error pages, and CORS headers are common gaps; test these explicitly during the shadow phase.


---

## 🗓️ Added 2026-10-23 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-23 18:53 -->

### Q: How do you configure and enforce HTTPS redirection and HSTS at the Ingress/Gateway layer, and what subtle failure modes exist?

**Model Answer:**

For Ingress, HTTPS redirection is typically handled via controller-specific annotations (e.g., `nginx.ingress.kubernetes.io/ssl-redirect: "true"`), while HSTS is set through the `nginx.ingress.kubernetes.io/configuration-snippet` or global ConfigMap values. With Gateway API, you model this explicitly: a `Gateway` listener on port 80 uses an `HTTPRoute` with a `RequestRedirect` filter (scheme: https, statusCode: 301), and the HSTS response header is injected via a `ResponseHeaderModifier` filter on the HTTPS `HTTPRoute`.

**Key failure modes to call out:**
- **Redirect loops** when the backend itself also redirects to HTTPS and the controller doesn't strip the `X-Forwarded-Proto` header correctly.
- **HSTS lock-in** — setting `includeSubDomains` or `preload` incorrectly can make an entire domain inaccessible if the certificate lapses; never set preload without full domain readiness.
- **Mixed-content** issues when internal services are referenced by HTTP URLs even though the edge is HTTPS.
- **Annotation drift** between environments (staging allows HTTP, production doesn't) causing CI pipelines to pass but production to behave differently.
- With Gateway API, the redirect and the TLS listener must be on separate `Gateway` listeners; a common mistake is attaching the redirect `HTTPRoute` to the HTTPS listener, making it unreachable over HTTP.

HSTS `max-age` should start small (e.g., 300s) in staging and be promoted to 31536000 only after full validation.

---

### Q: How does the Gateway API's `ReferenceGrant` resource work, and what attack surface does it close compared to classic Ingress?

**Model Answer:**

`ReferenceGrant` is a namespace-scoped resource in the target namespace that explicitly permits a resource in another namespace (e.g., an `HTTPRoute` in namespace `team-a`) to reference something it owns (e.g., a `Service` or `Secret` in namespace `platform`). Without a matching `ReferenceGrant`, the controller must reject the cross-namespace reference, treating it as if the target doesn't exist.

**Security improvement over classic Ingress:**
- Classic Ingress has no native cross-namespace reference control; a misconfigured or malicious `Ingress` in one namespace can potentially route to a `Service` in another namespace if the controller doesn't enforce namespace isolation (most don't by default).
- `ReferenceGrant` shifts trust: the *owner* of the target resource explicitly consents to being referenced, following a capability/grant model rather than relying purely on RBAC on the `Ingress` object itself.
- It enables least-privilege: a platform team exposes a shared TLS `Secret` to specific tenant namespaces without mounting it or copying it everywhere.

**Operational considerations:**
- Forgetting to create `ReferenceGrant` is a common cause of `HTTPRoute` showing `ResolvedRefs: False` with a `RefNotPermitted` condition — always check route status conditions first when debugging.
- `ReferenceGrant` itself should be managed by the platform/ops team via GitOps, not by tenants, to preserve its security value.
- Deleting a `ReferenceGrant` is a breaking change; gate it behind a review process.

---

### Q: How would you design a multi-region active-active architecture where Kubernetes Gateway API resources are synchronized across clusters, and what consistency problems arise?

**Model Answer:**

A typical approach layers three concerns: **DNS-level routing** (e.g., latency-based or geolocation routing via Route 53 / Azure Traffic Manager pointing to per-region `Gateway` external IPs), **config synchronization** (GitOps tooling like Flux or Argo CD deploying identical `GatewayClass`, `Gateway`, and `HTTPRoute` manifests to each region), and **data-plane isolation** (each region's controller is independent; there is no shared control plane).

**Consistency problems to address:**
- **Config skew**: If a cluster is temporarily unreachable during a GitOps sync, one region may run a stale `HTTPRoute` version. Solve with health-gating: don't promote DNS weight to a cluster until its route reconciliation is confirmed via status conditions.
- **Secret/certificate sync**: TLS secrets must be replicated across regions (e.g., using External Secrets Operator with a global secrets backend or cert-manager with a shared CA). A certificate expiring in one region but not another causes partial outages that are hard to detect without per-region synthetic monitoring.
- **`ReferenceGrant` and policy objects** must also be synced; it's easy to sync `HTTPRoute` but forget `ReferencePolicy` or `BackendTLSPolicy`, breaking routes silently in one region.
- **Canary/traffic-split state**: If a weighted `HTTPRoute` is mid-rollout in one region and the sync wave hasn't reached another, users get inconsistent behavior depending on which region serves them. Use feature flags or synchronize rollout promotion across regions before updating weights.
- Prefer immutable, version-tagged manifests over mutable `latest`-style references, and always validate `HTTPRoute` status conditions post-sync before shifting DNS weight.

---

### Q: A security audit flags that your Ingress controller pods are running with cluster-admin privileges. How do you remediate this, and what is the minimum permission set the controller actually needs?

**Model Answer:**

This is a real and common finding, particularly with older Helm chart defaults. The remediation involves replacing the `ClusterRoleBinding` to `cluster-admin` with a purpose-built `ClusterRole` granting only what the controller's reconciliation loop actually requires.

**Minimum RBAC surface for a typical Ingress controller (e.g., ingress-nginx):**
- `get/list/watch` on `Ingress`, `IngressClass`, `Services`, `Endpoints`/`EndpointSlices`, `Secrets` (scoped to namespaces it manages), `ConfigMaps` (for leader election).
- `update/patch` on `Ingress` status subresource (to write the assigned IP/hostname back).
- `create/get/update` on `ConfigMaps` and `Leases` in the controller's own namespace (leader election).
- **No** `cluster-admin`, no `pods/exec`, no `secrets` cluster-wide.

**For Gateway API controllers**, additionally: `get/list/watch/patch` on `GatewayClass`, `Gateway`, `HTTPRoute`, `ReferenceGrant`, and their `status` subresources.

**Remediation steps:**
1. Audit current permissions with `kubectl auth can-i --list --as=system:serviceaccount:<ns>:<sa>`.
2. Apply a least-privilege `ClusterRole`; use the upstream chart's dedicated RBAC templates rather than rolling your own.
3. Restrict `Secrets` access to specific namespaces using `Role`/`RoleBinding` instead of cluster-wide, if the controller supports namespace-scoped secret watching.
4. Enable `ValidatingAdmissionWebhook` for the controller so misconfigured resources are rejected before reaching the controller loop, reducing the blast radius if the controller SA is compromised.
5. Run `kube-score` or OPA/Gatekeeper policies to prevent future privilege escalation via chart upgrades reverting to `cluster-admin`.


---

## 🗓️ Added 2026-10-24 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-24 17:50 -->

### Q: How do you implement gRPC routing with the Gateway API, and what makes it different from standard HTTP routing?

The Gateway API introduced a dedicated `GRPCRoute` resource (v1alpha2/v1) that understands gRPC framing natively, whereas classic Ingress had no gRPC concept and required controller-specific annotations plus manual TLS+HTTP/2 configuration. A `GRPCRoute` matches on `service` and `method` fields (the gRPC path components) rather than URL path prefixes, making routing intentions explicit and less error-prone. Key differences to articulate:

- **Protocol**: gRPC runs exclusively over HTTP/2; the Gateway and backend `Service` must both advertise `appProtocol: kubernetes.io/h2c` (cleartext) or use TLS with ALPN `h2`.
- **Matching semantics**: `GRPCRoute` supports `Exact` and `RegularExpression` matches on service/method pairs; a misconfigured `HTTPRoute` targeting a gRPC backend will silently fail because HTTP/1.1 proxying breaks the framing.
- **Timeouts**: gRPC uses long-lived streaming RPCs; set `timeouts.request` high enough (or per-route) to avoid premature connection termination.
- **Health checks**: Backends should expose the gRPC Health Checking Protocol; configure the Gateway's backend health check accordingly, not an HTTP `/healthz` path.

Operationally, validate with `grpcurl` and capture traces that show `content-type: application/grpc` headers propagating end-to-end. If you see `HTTP 426 Upgrade Required`, the proxy is downgrading to HTTP/1.1.

---

### Q: What is the role of `parentReference` in Gateway API resources, and how do you use it to scope an HTTPRoute to a specific listener or port?

Every `HTTPRoute`, `GRPCRoute`, or `TLSRoute` attaches to a `Gateway` via the `spec.parentRefs` field, which replaces the implicit hostname-matching used by classic Ingress. You can target a specific `Gateway` by name/namespace, and further narrow to a single listener by setting `sectionName` (matching the listener's `name` field) and/or `port`. This is critical in multi-listener Gateways—e.g., one listener on 443 for external traffic and one on 8443 for internal—so routes don't accidentally attach to the wrong listener. An interviewer wants to hear:

- Without `sectionName`, the route attaches to **all listeners on that Gateway** that match the hostname, which can expose internal routes externally.
- The Gateway controller reflects attachment status in `route.status.parents[].conditions`; check `Accepted` and `ResolvedRefs` conditions to debug attachment failures.
- `parentRefs` supports cross-namespace attachment *only* when the Gateway's listener carries an `allowedRoutes.namespaces` policy permitting the route's namespace—this is the first line of multi-tenant isolation.
- Combining `sectionName` with `ReferenceGrant` gives fine-grained, auditable control over which teams can attach routes to which listeners.

---

### Q: How do you handle WebSocket or long-lived HTTP connections through a Kubernetes Ingress or Gateway, and what configuration mistakes cause connection drops?

WebSockets and SSE (Server-Sent Events) upgrade a standard HTTP connection to a persistent, bidirectional stream, so several default controller behaviors break them:

- **Proxy read/send timeouts**: Most controllers default to 60 s; long-lived connections will be killed. Set `proxy-read-timeout` / `proxy-send-timeout` (nginx) or equivalent annotations to match your application's heartbeat interval, or use `0` for no timeout paired with application-level keepalives.
- **HTTP/1.1 requirement**: WebSocket upgrades (`Upgrade: websocket`) require HTTP/1.1 between the proxy and backend; if the backend is incorrectly configured for HTTP/2 only, the upgrade handshake fails with a `400`.
- **Load balancer idle timeout**: The AWS NLB/ALB or GCP LB sitting in front has its own idle timeout (default 60 s on ALB). Set it to match or exceed your application timeout, or implement application-level ping frames to keep the connection alive.
- **Gateway API**: Use `HTTPRoute` with `timeouts.backendRequest` set appropriately; some implementations also require `connection: Upgrade` and `upgrade` headers to be forwarded explicitly in `RequestHeaderModifier` filters.
- **Session affinity**: WebSocket state is connection-local; if the proxy load-balances mid-stream (after a pod restart), the client must reconnect. Use `sessionAffinity: ClientIP` on the Service or cookie-based affinity at the Ingress layer.

Test by inspecting `101 Switching Protocols` in traces and monitoring WebSocket frame-level metrics if your controller exposes them.

---

### Q: A new engineering team wants to expose a service through your shared cluster Gateway but their HTTPRoute is stuck in "Not Accepted" status. Walk me through your diagnostic process.

This is a common operational scenario that tests systematic troubleshooting. The diagnostic sequence:

1. **Inspect route status**: `kubectl get httproute <name> -n <ns> -o yaml` → examine `status.parents[].conditions`. The `Accepted` condition reason (e.g., `NoMatchingParent`, `NotAllowedByListeners`, `HostnameConflict`) pinpoints the category of failure.
2. **Check parentRef accuracy**: Verify `parentRefs[].name`, `namespace`, and `sectionName` exactly match the target Gateway's metadata and listener name—typos are common.
3. **Verify allowedRoutes policy**: Inspect the Gateway's listener `allowedRoutes.namespaces`; if set to `Same` or a label selector, the team's namespace must satisfy it. Coordinate with the platform team to add a `ReferenceGrant` or update the selector.
4. **Hostname conflicts**: If another HTTPRoute already claims the same hostname+path with equal or higher specificity, the new route may be rejected. Check `HostnameConflict` or `RouteConflict` reason and resolve by adjusting path specificity.
5. **Backend reference resolution**: Even if the route is accepted, `ResolvedRefs` can be `False` if the backend `Service` doesn't exist, is in a different namespace without a `ReferenceGrant`, or the port name/number doesn't match. Fix the service reference or add the grant.
6. **Controller logs**: Tail the Gateway controller pods (`kubectl logs -n <gateway-ns> <controller-pod>`) for reconciliation errors that don't surface in status fields.
7. **GatewayClass provisioner readiness**: If the `GatewayClass` itself has `Accepted: False`, no routes under it will work—escalate to cluster admins.

Document findings and feed them into runbooks; "Not Accepted" with a clear reason field is one of the Gateway API's biggest UX improvements over opaque Ingress annotation failures.


---

## 🗓️ Added 2026-10-25 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-25 18:06 -->

### Q: How do you implement timeout and retry policies in Gateway API, and what are the risks of misconfiguring them?

**Model Answer:**

Gateway API exposes timeouts natively via the `HTTPRoute` spec (GA in v1.1) through `timeouts.request` and `timeouts.backendRequest` fields, where `backendRequest` applies per-attempt and must be ≤ `request`. Retry policies are implementation-specific today (e.g., via policy attachment CRDs like `BackendLBPolicy` or vendor annotations), though a standardised `RetryFilter` is progressing upstream.

Key risks and considerations:

- **Retry amplification:** Aggressive retry counts without exponential back-off can multiply load on an already-degraded backend by an order of magnitude; always pair retries with jitter and a circuit breaker.
- **Timeout ladder misconfiguration:** If `backendRequest` > `request`, the per-attempt timeout is never the binding constraint, making the field misleading and masking slow backends.
- **Idempotency assumptions:** Retrying `POST` or non-idempotent mutations can cause duplicate side effects; limit automatic retries to `GET`, `HEAD`, or explicitly idempotent operations.
- **Interaction with client-side timeouts:** If the upstream client (browser, mobile SDK) has a shorter timeout than the gateway, the gateway may succeed on retry but the client has already given up—consuming backend resources for no user benefit.
- **Validation gap:** Implementations vary in whether they reject invalid timeout combinations at admission time; add OPA/CEL validation policies to enforce your organisation's safe ranges.

---

### Q: A team reports that large file uploads through your Ingress intermittently fail with 413 or time out mid-stream. How do you systematically diagnose and resolve this?

**Model Answer:**

This is a layered problem touching proxy config, cloud LB limits, and OS socket buffers. Systematic approach:

1. **Confirm the 413 source** — check whether the response comes from the Ingress controller (e.g., nginx's `client_max_body_size` default of 1 MB) or the application itself; the `Server` response header and controller access logs disambiguate.
2. **Ingress controller config** — for nginx-ingress, set the `nginx.ingress.kubernetes.io/proxy-body-size` annotation to the required limit (or `"0"` for unlimited); for Gateway API use an implementation-specific `HTTPRouteFilter` or `PolicyAttachment`.
3. **Cloud LB layer** — ALBs have a fixed 60-second idle timeout; NLBs support up to 350 seconds. Uploads that stall mid-transfer due to client bandwidth will hit this; increase the LB idle timeout and propagate it to the controller's `proxy-read-timeout`.
4. **Proxy buffering** — nginx's `proxy_request_buffering` buffers the entire body before forwarding; disabling it (`proxy-request-buffering: "off"`) allows streaming but means the backend receives the connection immediately, increasing backend concurrency.
5. **Pod resource limits** — ensure controller pods have enough ephemeral storage and memory if buffering is enabled; OOMKills mid-transfer produce the same symptom as timeouts.
6. **End-to-end test** — use `curl --limit-rate` to simulate slow clients and reproduce the timeout, confirming the fix before production rollout.

---

### Q: How do you enforce consistent routing policy across dozens of HTTPRoutes without duplicating configuration in every resource?

**Model Answer:**

Gateway API addresses this through **policy attachment** — specifically the `PolicyAttachment` pattern where implementation-defined CRDs (e.g., `TimeoutPolicy`, `RetryPolicy`, `BackendTLSPolicy`) attach to a target resource and can target a `Gateway`, `HTTPRoute`, or `Service` in a hierarchy.

Key design points:

- **Hierarchical inheritance:** Policies attached to a `Gateway` act as defaults for all child `HTTPRoute`s; more-specific policies attached to the route or backend override them. This lets platform teams set cluster-wide baselines without touching tenant manifests.
- **`BackendTLSPolicy`** is a standard (graduated to GA in v1.3) example: attach once to a `Service` to enforce mTLS from the gateway to the backend, rather than annotating every route.
- **Kustomize / Helm abstractions:** For controllers that don't yet implement policy attachment, use a shared Helm library chart that renders common annotation sets; a mutation webhook can also inject standard annotations cluster-wide.
- **OPA/Gatekeeper constraints:** Enforce that every `HTTPRoute` in a production namespace must have a corresponding `TimeoutPolicy`; this prevents teams from accidentally relying on unlimited defaults.
- **Observability check:** After applying a hierarchical policy, verify effective configuration via the controller's `/config-dump` endpoint or status conditions — not just the CRD spec — because inheritance resolution is implementation-specific and bugs exist.

---

### Q: Walk me through a scenario where you must migrate production traffic from a classic Ingress controller to Gateway API with zero downtime. What is your sequencing?

**Model Answer:**

This is a cut-over migration requiring parallel infrastructure, traffic shifting, and careful rollback gates:

1. **Inventory and compatibility audit** — catalogue all Ingress resources, annotations used, and TLS secrets; map each annotation to its Gateway API equivalent (native field, `PolicyAttachment`, or vendor CRD). Flag any features with no equivalent as migration blockers.
2. **Deploy Gateway API CRDs and a new GatewayClass** — install the target controller (e.g., Envoy Gateway, Cilium) alongside the existing nginx-ingress; both controllers run in parallel without interfering if they watch different resource types.
3. **Mirror routes** — create equivalent `Gateway` + `HTTPRoute` resources for a non-critical service. Use DNS-based or weighted LB traffic splitting to send a small percentage of real traffic to the new gateway; validate via metrics and error rates.
4. **Parallel run for all services** — progressively author `HTTPRoute` equivalents for all ingresses, validated by integration tests in staging. Keep old `Ingress` resources live; only the DNS/LB weight decides which path traffic uses.
5. **Incremental DNS cut-over** — shift DNS weights (10 % → 50 % → 100 %) service-by-service with monitoring burn-in periods. For external-dns users, annotate the new `Gateway` to take over DNS records once at 100 %.
6. **Rollback gate** — keep old Ingress resources and controller deployed but weighted at 0 % for at least one full traffic cycle (e.g., 24 h including peak); this allows instant rollback by re-weighting without a redeploy.
7. **Cleanup** — delete old `Ingress` resources, drain the old controller deployment, and remove the old `IngressClass`; update CI/CD pipelines to target `HTTPRoute` going forward.


---

## 🗓️ Added 2026-10-26 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-26 20:18 -->

### Q: How do you implement request mirroring (traffic shadowing) with Gateway API, and what are the operational risks?

**Answer:**
HTTPRoute supports a `RequestMirror` filter that sends a copy of each inbound request to a secondary backend without affecting the primary response path. You configure it as a filter on a specific rule, specifying the mirror backend ref and an optional percentage (in v1.1+). Key use cases include dark-launching new service versions, load testing with real traffic, and validating backend behavior without user impact.

Operational risks to address:
- **Double load**: the mirror backend receives full request volume; size it accordingly or use percentage-based mirroring.
- **Side effects**: if the shadow backend mutates state (writes to a DB, sends emails), mirroring causes real-world consequences—shadow targets must be read-safe or use separate data stores.
- **Response discarding**: mirror responses are dropped, so errors on the shadow backend are invisible unless you instrument it independently with metrics/logs.
- **Latency coupling**: some implementations hold the upstream connection slightly longer while dispatching the mirror; benchmark the controller's behavior under high fan-out.
- Always validate in staging that the mirroring percentage knob is respected under high concurrency.

---

### Q: How do you integrate external DNS automation with Ingress or Gateway API resources, and what failure modes should you anticipate?

**Answer:**
ExternalDNS watches Ingress and (via a Gateway API provider) Gateway/HTTPRoute resources and reconciles DNS records in an external provider (Route 53, Cloud DNS, etc.) based on `spec.rules[].host` or `spec.addresses`. For Gateway API, ExternalDNS needs the controller's `status.addresses` to be populated before it can publish a record—so any delay in the Gateway controller setting status blocks DNS propagation.

Failure modes to anticipate:
- **Status never populated**: if the GatewayClass controller is unhealthy, the Gateway's `Ready` condition and address never appear, so ExternalDNS waits indefinitely; alert on Gateway status conditions.
- **Stale records on deletion**: if ExternalDNS crashes between a resource deletion and the DNS API call, orphaned records persist; use TTLs and reconcile-interval settings defensively.
- **Annotation conflicts**: multiple Ingress resources declaring the same hostname cause ExternalDNS to write and overwrite the record continuously—enforce hostname uniqueness through admission webhooks.
- **Provider throttling**: mass deployments can saturate DNS API rate limits; configure batch mode and exponential backoff.
- **Split-brain during migration**: running ExternalDNS against both old Ingress and new HTTPRoute simultaneously for the same hostname causes record flapping; phase the migration or use ownership annotations.

---

### Q: A Gateway controller is correctly installed, but newly created HTTPRoutes remain in an `Accepted: False` state with reason `NoMatchingParent`. How do you systematically diagnose and resolve this?

**Answer:**
`NoMatchingParent` means the HTTPRoute's `parentRef` does not resolve to an actual Gateway that the route is allowed to bind to. Diagnostic steps:

1. **Check `parentRef` fields**: verify `name`, `namespace`, `sectionName`, and `port` exactly match a `spec.listeners[]` entry on the target Gateway—`sectionName` must equal `listener.name`, not an arbitrary string.
2. **Inspect Gateway listener conditions**: `kubectl get gateway <name> -o yaml` and check `status.listeners[].conditions`; a listener in `Conflicted` or `Detached` state will reject all routes.
3. **Validate namespace isolation**: if the HTTPRoute is in a different namespace than the Gateway, confirm a `ReferenceGrant` exists in the Gateway's namespace allowing routes from the HTTPRoute's namespace, and that the Gateway listener's `allowedRoutes.namespaces` selector matches.
4. **Confirm GatewayClass controller is running**: if the GatewayClass has no active controller, Gateways are never reconciled and emit no `Programmed` condition, causing all route bindings to fail.
5. **Verify API version alignment**: mixing `gateway.networking.k8s.io/v1` resources with a controller that only watches `v1beta1` causes silent non-reconciliation.
6. After fixes, force a resync by annotating the route or restarting the controller; watch `status.parents[]` for an `Accepted: True` condition with the correct `controllerName`.

---

### Q: How do you approach capacity planning and autoscaling for an Ingress controller, and what metrics should drive scaling decisions?

**Answer:**
Ingress controllers are often treated as static infrastructure but are actually on the critical request path; under-provisioning causes cascading failures across all services. Approach:

**Horizontal scaling**: run the controller as a Deployment (not DaemonSet) when you want HPA-driven scaling. Drive HPA on **active connections**, **requests per second**, and **upstream response latency p99** rather than CPU alone, since many controllers are I/O-bound.

**Key metrics to monitor**:
- `nginx_ingress_controller_requests` / Envoy `downstream_rq_total`—throughput baseline.
- `nginx_ingress_controller_response_duration_seconds` p95/p99—latency signal for scaling before errors appear.
- `nginx_ingress_controller_ssl_expire_time_seconds`—not a scaling metric but critical for capacity of TLS handshake threads.
- Active upstream connections vs. worker process limits—NGINX `worker_connections` sets a hard ceiling; hitting it causes 502s without CPU saturation.
- Configuration reload latency and frequency—frequent reloads in NGINX block new connections briefly; high reload rates indicate a need for a controller that supports hot reconfiguration (e.g., Envoy-based).

**Vertical limits**: increase `worker_processes` and `worker_connections` in NGINX config or Envoy's concurrency before adding replicas, since coordination overhead grows with pod count.

**Load testing**: use tools like `k6` or `wrk2` against a staging cluster sized identically to production; establish breaking points for connections, SSL handshake rate, and TLS session cache saturation before setting HPA thresholds.


---

## 🗓️ Added 2026-10-27 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-27 19:49 -->

### Q: How do you implement IP-based allowlisting and denylisting at the Ingress/Gateway layer, and what are the limitations of relying on source IP for access control in Kubernetes?

**Model Answer:**

For classic Ingress (nginx), allowlisting is typically done via the `nginx.ingress.kubernetes.io/whitelist-source-range` annotation; for Gateway API, it depends on controller support—some expose `HTTPRoute` filters or vendor-specific policy attachments (e.g., Envoy's `AuthorizationPolicy` or custom `ExtensionRef` filters). Key limitations include:

- **Source IP accuracy**: Behind a cloud load balancer, the source IP seen by the controller is the LB's IP unless `externalTrafficPolicy: Local` is set on the Service, or `proxy-protocol` is enabled end-to-end.
- **PROXY Protocol / XFF header**: Trusting `X-Forwarded-For` is insecure unless you strip and re-set it at a controlled ingress point; attackers can spoof it.
- **CGNAT and shared egress**: Corporate users may share a single egress IP, so allowlisting an IP grants access to an entire office—allowlisting is coarse-grained.
- **Dynamic IP churn**: Cloud NAT gateways rotate IPs, making static lists operationally expensive.
- Prefer layering IP controls with stronger authentication (mTLS, OIDC) rather than treating IP allowlisting as a sole security boundary.

---

### Q: A canary HTTPRoute is receiving 100% of traffic instead of the intended 10%, even though weights are configured correctly. How do you diagnose and fix this?

**Model Answer:**

Start by verifying the actual resource state rather than the manifest:

1. **Check both BackendRef weights add up correctly** — a single BackendRef with no sibling automatically gets 100%; you need at least two BackendRefs with explicit weights (e.g., 90 + 10).
2. **Confirm the controller has reconciled the resource** — look at `HTTPRoute` status conditions; `ResolvedRefs: False` or a stale `ObservedGeneration` means the controller hasn't processed the latest spec.
3. **Inspect the controller's actual data-plane config** — for Envoy-based controllers, query `envoy-admin /config_dump` and verify the weighted cluster reflects 90/10; the bug may be a controller reconciliation issue, not a spec problem.
4. **Check for duplicate HTTPRoutes with overlapping rules** — a second HTTPRoute matching the same hostname/path with a single backend will shadow the weighted route; rule precedence (exact > prefix > regex, then creation timestamp) determines which wins.
5. **Validate Service endpoints** — if the canary Service has no ready endpoints, some controllers fall back to the only healthy backend, silently ignoring the weight.
6. Fix by ensuring both Services have healthy endpoints, resolving any conflicting routes, and confirming controller version supports weighted BackendRefs (it's a relatively recent GA feature in Gateway API v0.8+).

---

### Q: How do you expose TCP or UDP services through the Gateway API, and what are the current maturity and portability constraints you should communicate to stakeholders?

**Model Answer:**

Gateway API handles TCP and UDP via **`TCPRoute`** and **`UDPRoute`** resources, both of which are currently in the **Experimental** channel (as of Gateway API v1.1) — meaning they are not GA and APIs may change. Key points:

- A `Gateway` listener must be configured with `protocol: TCP` (or `UDP`) and a specific port; the `TCPRoute` then binds to that listener via `parentRef`.
- `TCPRoute` supports only backend routing (no header manipulation, no path matching) since TCP is stream-based — you route purely on the listener port.
- **Portability is low**: TCP/UDP route support is controller-specific; NGINX Ingress requires separate `--tcp-services-configmap` configuration entirely outside Gateway API, while Envoy Gateway and Cilium have better experimental support.
- **Security surface**: Exposing raw TCP ports bypasses all L7 WAF, authentication, and header-policy controls — communicate this trade-off explicitly.
- For stakeholders, recommend wrapping TCP services in gRPC or HTTP/2 where possible to regain L7 observability and policy; fall back to `TCPRoute` only for legacy protocols (databases, MQTT, etc.) and ensure those listeners are locked down at the `Gateway` level via `allowedRoutes` namespace selectors.

---

### Q: Describe how you would conduct a blameless post-mortem after an Ingress misconfiguration caused a 30-minute customer-facing outage, and what systemic changes would you propose to prevent recurrence?

**Model Answer:**

**Post-mortem structure:**
- Establish a precise timeline from monitoring data (ingress error-rate spike, alerts fired, first customer report, mitigation applied, full recovery) — avoid relying on memory.
- Identify the contributing factors without assigning blame: Was it a missing review gate? An annotation typo that validation didn't catch? A controller upgrade that changed default behavior silently?
- Invite the engineer who made the change — psychological safety is essential for accurate root-cause data.

**Systemic improvements typically surfaced:**
- **Admission validation**: Deploy `ingress-nginx`'s admission webhook or a policy engine (OPA/Kyverno) that rejects syntactically or semantically invalid Ingress/HTTPRoute resources before they reach the API server.
- **Progressive delivery of routing changes**: Treat Ingress/HTTPRoute changes with the same rigor as application deploys — gate on smoke tests, use canary weight shifts rather than hard cutovers.
- **Automated conformance testing**: Run Gateway API conformance tests in a staging environment against every controller upgrade PR.
- **Observability gaps**: If the issue wasn't caught by alerting for 10+ minutes, add SLO-aligned error-rate and latency alerts at the Ingress layer specifically, not just at the application layer.
- **Runbook update**: Document the specific misconfiguration pattern and its observable signature so on-call engineers can diagnose it in under 5 minutes next time.
- Publish the post-mortem within 5 business days and track action items in your issue tracker with owners and due dates.


---

## 🗓️ Added 2026-10-28 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-28 20:04 -->

### Q: How do you implement request/response header mutation at the Gateway API layer, and what are the scoping rules that determine where mutations are applied?

**Answer:**
Gateway API supports header mutation via `RequestHeaderModifier` and `ResponseHeaderModifier` filters, which can be placed at two scopes: the HTTPRoute rule level (applied to all traffic matching that rule) and the individual `backendRef` level (applied only when traffic is forwarded to that specific backend). Key points interviewers want to hear:

- **Add vs. Set vs. Remove**: `add` appends without overwriting, `set` overwrites, and `remove` strips the header entirely — conflating them causes subtle security or caching bugs.
- **Scoping precedence**: Backend-level filters are applied *after* route-level filters, so a backend filter can further refine what the route filter already set.
- **Security implications**: Stripping internal headers (e.g., `X-Internal-User-Id`) before responses leave the cluster prevents information leakage; this should be encoded in a shared policy (e.g., via a PolicyAttachment or common HTTPRoute library in CI/CD).
- **Portability caveat**: Not all conformant implementations support response header modification equally; validate against the controller's conformance report before relying on it in production.
- **Testing**: Use canary traffic with curl `-v` or an echo backend to verify the exact headers received by the backend and returned to the client before rolling out broadly.

---

### Q: What is the Gateway API `BackendTLSPolicy` resource, and how does it differ from TLS configuration on the Gateway listener itself?

**Answer:**
`BackendTLSPolicy` is a Gateway API resource (currently in experimental channel) that governs TLS encryption on the *egress* leg — from the proxy to the backend Service — as opposed to Gateway listener TLS, which governs the *ingress* leg from the client to the proxy. This distinction matters for end-to-end encryption in zero-trust environments:

- **Gateway listener TLS** terminates client-facing TLS; the backend connection is typically plain HTTP unless separately configured.
- **BackendTLSPolicy** attaches to a Service and instructs the data-plane to open a TLS connection to the pod, providing a CA bundle or a well-known system trust store for verification.
- **mTLS extension**: Some implementations extend this to mutual TLS toward backends, overlapping with service-mesh concerns — understand whether you're duplicating what a mesh already does.
- **Certificate rotation**: Backend certs must still be managed (e.g., via cert-manager's `Certificate` on the server side); `BackendTLSPolicy` only tells the proxy *how to trust* those certs, not how to provision them.
- **Operational risk**: Misconfiguring the CA bundle causes all traffic to the backend to fail with TLS handshake errors; staged rollout and readiness probe validation before cutover are essential.

---

### Q: How would you design an Ingress/Gateway layer that must satisfy PCI-DSS requirements, and what specific controls map to which components?

**Answer:**
PCI-DSS imposes controls on encryption, access restriction, audit logging, and vulnerability management. Mapping to the Gateway layer:

- **Requirement 4 (encryption in transit)**: Enforce TLS 1.2+ minimum on all Gateway listeners; disable weak cipher suites via controller-specific config or `TLSPolicy`; use `BackendTLSPolicy` for backend encryption where card data flows.
- **Requirement 1 (network segmentation)**: Use separate GatewayClasses and dedicated controller pods for cardholder data environment (CDE) traffic; apply `ReferenceGrant` strictly so only CDE namespaces can bind HTTPRoutes to the CDE Gateway.
- **Requirement 6 (WAF)**: Attach a WAF policy at the Gateway layer targeting CDE hostnames; maintain and test the ruleset, and alert on rule update failures.
- **Requirement 10 (audit logging)**: Enable structured access logs with all required fields (client IP, URI, status, TLS version, response size); ship to a tamper-evident SIEM; ensure log retention meets the 12-month requirement.
- **Requirement 2 (hardening)**: Remove default ingress-wide catch-all rules; scope controller RBAC minimally; run controllers with read-only root filesystem and non-root UID.
- **Scope minimization**: Route only the minimum paths through the CDE Gateway; non-CDE services should use a separate Gateway entirely, reducing audit scope.

---

### Q: A junior engineer accidentally deleted the `Gateway` resource in production, taking down all HTTPRoutes bound to it. Walk through how you recover quickly and how you prevent recurrence.

**Answer:**

**Immediate recovery:**
1. Reapply the `Gateway` manifest from Git (this is why GitOps source-of-truth is critical); the controller reconciles and re-provisions the load balancer or reconfigures the data plane within seconds to minutes depending on the provider.
2. If the external load balancer's IP/hostname changed on recreation, update DNS records immediately (or confirm external-dns automation handles it) and monitor TTL propagation.
3. Verify all HTTPRoutes return to `Accepted: True` and `ResolvedRefs: True` status before declaring recovery complete.
4. Check that TLS certificates are re-attached and valid; some controllers re-request certs from cert-manager on Gateway recreation.

**Prevention:**
- Enable Kubernetes RBAC to restrict `delete` on `gateways` resources to a break-glass role only; developers should have `get/list/watch` at most.
- Add a `kubectl` admission webhook or OPA/Kyverno policy that requires a specific annotation or two-person approval label before allowing `Gateway` deletion.
- Store all Gateway manifests in Git with branch protection; require PR review for changes.
- Consider Velero or etcd-level backup schedules so the manifest can be recovered even if Git history is somehow unavailable.
- Run chaos/game-day exercises in non-production to practice recovery and refine runbooks before an incident forces it.


---

## 🗓️ Added 2026-10-29 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-29 20:04 -->

### Q: How do you implement session affinity (sticky sessions) at the Ingress/Gateway layer, and what are the consistency guarantees and failure modes you must account for?

**Model Answer:**

Session affinity is typically implemented via cookie-based or IP-hash-based load balancing. In classic Ingress, it's controller-specific—nginx uses `nginx.ingress.kubernetes.io/affinity: cookie` with configurable cookie names and TTLs; Traefik has its own `sticky` annotation. Gateway API delegates this to implementation-specific `BackendLBPolicy` (a GEP in progress) or vendor extensions, so portability is limited today.

Key failure modes and trade-offs to articulate:

- **Pod restarts invalidate affinity**: when the target pod is replaced, the cookie still routes to the old upstream; backends must tolerate session loss or externalize session state (Redis, etc.).
- **Uneven load distribution**: IP-hash is broken by NAT/proxies; cookie-based is safer but requires clients to support cookies, ruling it out for machine-to-machine APIs.
- **Scale-out skew**: adding pods doesn't rebalance existing sticky sessions, causing hot spots until cookie TTLs expire.
- **Graceful termination gap**: during rolling updates, in-flight sticky sessions land on a terminating pod; mitigate with a pre-stop sleep and `minReadySeconds`.
- **Recommendation**: prefer stateless backends and externalize session state; use sticky sessions only as a last resort with a short TTL and clear runbook for pod disruption events.

---

### Q: Explain how the Gateway API's policy attachment model (`ExtensionRef` vs. `targetRef` policies) works, and what problems it solves compared to Ingress annotations.

**Model Answer:**

Gateway API defines a formal **policy attachment** pattern where standalone policy resources (e.g., `TimeoutPolicy`, `RetryPolicy`, `BackendTLSPolicy`) carry a `targetRef` field pointing to a Gateway, HTTPRoute, or Service. This separates *what* the routing does from *how* it behaves, letting platform teams apply policies independently of application teams. `ExtensionRef` inside an HTTPRoute filter, by contrast, is an inline reference to a controller-specific extension object used for per-rule mutations.

Key advantages over Ingress annotations:

- **RBAC-scoped governance**: a platform team can attach a `RateLimitPolicy` to a Gateway without granting app teams write access to that resource.
- **Reusability**: one policy object can target multiple routes, eliminating copy-paste annotation sprawl.
- **Conflict resolution hierarchy**: Gateway API specifies precedence rules—policies attached to a more specific resource (HTTPRoute) override those on a parent (Gateway), with status conditions reflecting which policy is active.
- **Portability caveat**: core policy types are still maturing; many controllers implement them as CRDs with `targetRef`, but field semantics vary, so always validate against the specific controller's conformance profile.
- **Observability**: policy objects surface status conditions, making it auditable whether a policy is accepted or overridden—impossible with opaque annotations.

---

### Q: A sudden spike in 502 errors is reported, and your Ingress controller logs show upstream connection refused errors. Walk through your systematic diagnosis and remediation steps.

**Model Answer:**

**Immediate triage (first 5 minutes):**
1. Confirm scope—which services/backends are affected via `kubectl get endpoints <svc>` to check if endpoint slices are populated.
2. Check pod readiness: `kubectl get pods -l <selector>` and `kubectl describe pod` for failed readiness probes, OOM kills, or CrashLoopBackOff.
3. Verify the Service `targetPort` matches the container port declared in the pod spec—a mismatch after a recent deploy is a common cause.

**Ingress/controller-layer checks:**
- Inspect controller access logs for the upstream IP and port being refused; correlate with actual pod IPs in the endpoint slice.
- Check if `externalTrafficPolicy: Local` is set on a NodePort/LoadBalancer Service—traffic hitting nodes without a local pod endpoint returns connection refused.
- Review recent `ConfigMap` or annotation changes that may have altered upstream keepalive or health-check settings.

**Deeper investigation:**
- Run `kubectl exec` into the Ingress controller pod and `curl` the backend directly to isolate network policy or CNI issues.
- Check NetworkPolicy resources: a recently applied policy may be blocking ingress-controller-to-pod traffic on the backend port.
- Examine HPA events—if the backend scaled to zero or pods are pending due to resource pressure, endpoints temporarily go empty.

**Remediation pattern:** restore endpoint availability first (scale up, fix probe), then investigate root cause. Post-incident, add synthetic health checks on critical paths and alert on `kube_endpoint_address_available == 0` to catch empty endpoint slices proactively.

---

### Q: How do you implement and manage Ingress or Gateway resources using GitOps, and what specific challenges arise that don't exist with other Kubernetes resource types?

**Model Answer:**

Ingress and Gateway resources integrate naturally into GitOps workflows (Flux, ArgoCD), but several challenges are unique to this layer:

**Certificate and Secret drift**: TLS secrets referenced by Ingress or Gateway are often written by cert-manager or external-secrets-operator at runtime, not stored in Git. The GitOps reconciler must be configured to ignore these fields (ArgoCD `ignoreDifferences`, Flux `spec.ignore`) or the controller will delete live secrets on each sync.

**Status field conflicts**: Controllers write heavily to `.status` on Gateway, HTTPRoute, and GatewayClass. Without proper server-side apply field ownership or ignore rules, reconcilers can enter a fight loop with the controller over status fields.

**Ordering dependencies**: A Gateway must exist and be `Accepted` before HTTPRoutes that reference it become functional. GitOps wave/sync ordering (ArgoCD sync waves, Flux `dependsOn`) must encode this dependency or routes land in `Accepted: False` until the next reconcile cycle.

**Multi-team ownership**: In a GitOps monorepo, different teams own different HTTPRoute files targeting the same Gateway. Merge conflicts and accidental overwrites are common; use directory-per-team structures with CODEOWNERS and OPA/Kyverno policies to prevent cross-team route collisions at admission time rather than post-merge.

**Drift from controller-specific CRDs**: Vendor CRDs (e.g., nginx `IngressClass` parameters, Istio `Gateway`) may be updated by Helm releases independently of the GitOps repo, creating schema drift. Pin CRD versions in Helm charts and validate manifests in CI with `kubeconform` against the specific CRD version deployed in each environment.


---

## 🗓️ Added 2026-10-30 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-30 19:51 -->

### Q: How do you implement mutual TLS (mTLS) between the Gateway and upstream backend services, and how does this differ from mTLS at the listener level?

**Model Answer:**

mTLS at the **listener level** (south-north) authenticates external clients connecting to the Gateway, configured via `Gateway.spec.listeners[].tls.mode: Mutual` with a `certificateRefs` pointing to a CA bundle. mTLS between the **Gateway and backends** (east-west) is configured through `BackendTLSPolicy` (GA in Gateway API v1.3) where you specify `clientCertificateRefs` so the data-plane presents a certificate to the upstream. Key distinctions:

- **Listener mTLS** terminates at the Gateway edge; the backend sees plain HTTP or re-encrypted traffic depending on policy.
- **Backend mTLS** requires the backend to present a trusted server certificate *and* the proxy to present a client certificate; both chains must be independently managed.
- Certificate rotation for backend mTLS is operationally harder because both the Gateway's client cert and every backend's server cert must be renewed in coordination—cert-manager with short-lived certificates and automatic reloads is strongly recommended.
- Not all controllers fully implement `clientCertificateRefs` yet; verify conformance test results for your chosen implementation before committing to this pattern.
- Service mesh sidecars (Istio, Linkerd) are an alternative: they handle backend mTLS transparently without Gateway API involvement, but introduce dual-layer TLS complexity if the Gateway also terminates TLS.

---

### Q: Explain how Gateway API conformance profiles work, and how would you use conformance test results when selecting or upgrading a Gateway controller?

**Model Answer:**

The Gateway API project ships a **conformance test suite** that controllers run against and report results as a structured `ConformanceReport` YAML. Results are organized into **profiles** (e.g., `HTTP`, `TLS`, `Mesh`) and **support levels** (`Core`, `Extended`, `Implementation-specific`), so a controller may fully pass `Core` HTTP routing but only partially pass `Extended` features like `URLRewrite` or `BackendTLSPolicy`.

When selecting a controller:
- Download the published `ConformanceReport` for the candidate controller version and diff it against the Gateway API features your application teams actually use—block on any failed `Core` or required `Extended` tests.
- Pay attention to the **Gateway API version** the report targets; a controller certified against v1.0 may not cover v1.2 additions like `BackendLBPolicy`.

When upgrading:
- Re-run conformance tests in a staging cluster *before* upgrading production; a minor controller version bump can regress previously passing `Extended` tests.
- Treat conformance regressions as a blocking signal equivalent to a failed integration test.
- Pin the `gatewayClassName` per environment so a controller upgrade in staging doesn't silently affect production `GatewayClass` consumers.

---

### Q: A production HTTPRoute suddenly starts returning 502s for one specific path prefix. Other paths on the same Gateway are healthy. Walk through your systematic debugging approach.

**Model Answer:**

**Scope isolation first:** Confirm only that path prefix is affected using `curl -v` with explicit `Host` headers and checking controller access logs filtered by path—rules out a Gateway-wide issue.

**Check HTTPRoute status:** `kubectl get httproute <name> -o yaml`—inspect `status.parents[].conditions`; a `ResolvedRefs: False` condition points to a broken `backendRef` (wrong service name, port, or namespace without a `ReferenceGrant`).

**Inspect the backend Service and Endpoints:** `kubectl get endpoints <service>`—zero endpoints means no ready pods match the selector, causing 502 at the proxy. Cross-check pod readiness probes.

**Controller-specific config dump:** Most controllers expose a debug endpoint (e.g., NGINX's `/nginx_status`, Envoy's `/config_dump` via admin port)—verify the generated upstream cluster for that path actually points to correct socket addresses.

**Recent change correlation:** `kubectl rollout history` on the Deployment, `git log` on the GitOps repo, and controller audit events (`kubectl get events -n ingress-system`)—a recently merged HTTPRoute with an overlapping path match of higher specificity may have shadowed the broken route entirely.

**Network policy audit:** Confirm no `NetworkPolicy` was recently added that blocks the controller's pod CIDR from reaching backend pods on the target port.

**Escalation path if still unresolved:** Enable controller debug logging, capture a packet trace (`tcpdump` on the backend pod's eth0), and open an issue with the conformance report reference if behavior deviates from spec.

---

### Q: How do you model and enforce service-level routing quotas and fair-use policies for multiple tenant teams sharing a single Gateway, and what are the limitations of in-cluster solutions?

**Model Answer:**

**Policy attachment approach:** Use `HTTPRoute` filters (`RequestHeaderModifier`, `ExtensionRef`) combined with controller-specific `RateLimitPolicy` or `BackendTrafficPolicy` resources attached at the **Route or namespace scope** to assign per-tenant rate limits. Gateway API's `PolicyAttachment` pattern allows platform teams to define limits that tenant HTTPRoutes inherit without being able to override them (when using `inheritedPolicies`).

**Key design decisions:**
- Attach coarse quotas at the **Gateway or namespace level** via cluster-scoped policies; let tenants define finer-grained limits within their own HTTPRoutes.
- Use a **shared rate-limit service** (e.g., Envoy's `ratelimit` sidecar backed by Redis) rather than per-instance counters—per-replica counters allow quota bypass at scale.
- Enforce `ResourceQuota` on the number of HTTPRoute objects per namespace to prevent route-table exhaustion.
- Require tenant HTTPRoutes to carry a specific label validated by an admission webhook; reject unlabeled routes so policy lookup never has an unmatched tenant.

**Limitations of in-cluster solutions:**
- Redis-backed rate limiting introduces a **single point of failure**; a Redis outage typically defaults to *allow-all*, not *deny*, unless `failOpen: false` is configured.
- Cross-region or multi-cluster traffic cannot be accurately counted by a single in-cluster rate-limit store without a globally replicated backend (e.g., Redis Cluster with geo-replication), which adds significant operational overhead.
- Controller support for `ExtensionRef` rate-limit policies is **non-portable**—migrating controllers means rewriting all quota policies.


---

## 🗓️ Added 2026-10-31 (auto-generated · 4 new Q&A)

<!-- agent:2026-10-31 19:05 -->

### Q: How do you use `ExtensionRef` and policy attachment in Gateway API to integrate custom vendor-specific features without forking core resources?

**Key points an interviewer wants to hear:**

- Gateway API provides two official extension points: `extensionRef` filters within `HTTPRoute` rules (for per-request custom filters), and the **Policy Attachment** pattern via `targetRef` on standalone policy objects (e.g., `BackendLBPolicy`, `HealthCheckPolicy`, or vendor CRDs).
- `extensionRef` lets an HTTPRoute delegate a filter step to a custom CRD handled by a controller-specific webhook or filter chain, keeping the core route resource standards-compliant while enabling capabilities like custom auth or transformation.
- Policy attachment decouples concern ownership: platform teams ship a `RateLimitPolicy` CRD targeting a Gateway, while app teams own HTTPRoutes — no annotation sprawl, no resource forking.
- Policies can be **direct** (explicit `targetRef` on a specific resource) or **inherited** (applied to a Gateway and cascading to child routes); controllers must document which model they implement, and conflicts must be resolved via a defined precedence order.
- A key operational risk is that `extensionRef` resources are controller-specific; a route referencing a missing or mis-spelled CRD will fail admission or leave the route in a degraded state, so you must validate this in CI with dry-run or conformance tooling.
- When evaluating a controller upgrade, audit whether existing extension CRD schemas remain backward-compatible — Gateway API core is versioned, but vendor extensions are not governed by the same conformance guarantee.

---

### Q: What is `HTTPRoute` URL rewriting and path redirection, how do they differ, and what bugs most commonly appear in production?

**Key points an interviewer wants to hear:**

- **Redirection** (`RequestRedirect` filter) returns a 3xx to the client with a new URL; the client makes a second request. **Rewriting** (`URLRewrite` filter) mutates the upstream request path/host transparently — the client never sees it. Conflating them causes incorrect client caching and broken bookmarks.
- Both support `ReplacePrefixMatch` and `ReplaceFullPath`; `ReplacePrefixMatch` only works when the associated `path` match is `PathPrefix` — pairing it with `Exact` is a spec violation that controllers handle inconsistently, often silently passing through the original path.
- Common production bug: stripping a prefix (`/api` → `/`) without accounting for the trailing slash — backends receive `//resource` or an empty path, causing 404s that are hard to trace because the ingress access log shows the rewritten path.
- Host rewriting that changes the `Host` header can break TLS SNI if the upstream performs virtual hosting, and may invalidate backend-presented certificates if `BackendTLSPolicy` hostname validation is in use.
- Always emit the rewritten path in access logs and correlate with backend access logs during rollout; a mismatch between observed and expected paths is the fastest debugging signal.
- Test redirects with `curl -v --max-redirs 0` to inspect the raw 3xx location header before clients follow it.

---

### Q: How does Kubernetes Ingress or Gateway API interact with `NetworkPolicy`, and what gap exists between L7 routing and L3/L4 network segmentation?

**Key points an interviewer wants to hear:**

- Ingress/Gateway API operates at L7 and controls *how* traffic is routed after it arrives at the cluster; `NetworkPolicy` operates at L3/L4 and controls *which pods can communicate at the IP/port level*. They are complementary, not substitutes.
- A common misconfiguration: teams lock down pod-to-pod traffic with `NetworkPolicy` but forget to allow ingress from the Ingress controller pod CIDR (or namespace label), causing L7 routes to pass but connections to time out at L4, producing misleading 502/504 errors at the gateway.
- The Ingress controller itself needs an explicit `NetworkPolicy` egress rule to reach backend `Service` endpoints; if the controller runs in its own namespace, a `namespaceSelector` is required on the backend `NetworkPolicy` ingress rule.
- **The critical gap:** Gateway API can enforce that only tenant A's HTTPRoute reaches service A, but without `NetworkPolicy`, tenant A's pods can still directly call tenant B's pods inside the cluster. True multi-tenant isolation requires both layers.
- Emerging solutions like FQDN-aware `NetworkPolicy` (Cilium `CiliumNetworkPolicy`) or `AdminNetworkPolicy` (Gateway-adjacent KEP) start closing this gap, but are not yet universally available.
- For audits, document this gap explicitly: L7 policy is enforced at the gateway perimeter; east-west lateral movement requires separate `NetworkPolicy` or a service mesh enforcement layer.

---

### Q: A junior engineer asks why their HTTPRoute works in the `default` namespace but immediately stops routing traffic when they move it to a new namespace. Walk through every reason this can happen and how you diagnose each.

**Key points an interviewer wants to hear:**

- **`ReferenceGrant` missing:** The Gateway's namespace and the new HTTPRoute's namespace differ; without a `ReferenceGrant` in the Gateway namespace allowing routes from the new namespace, the route is rejected. Check `kubectl get referencegrant -n <gateway-ns>` and the HTTPRoute's `status.parents[].conditions` for `ResolvedRefs: False`.
- **`Gateway.spec.listeners[].allowedRoutes.namespaces` not updated:** The listener may be restricted to `Same` namespace or an explicit namespace selector that excludes the new namespace. Inspect the Gateway spec and update `allowedRoutes.namespaces.from: Selector` with an appropriate label.
- **`parentRef` pointing to wrong namespace:** The HTTPRoute's `parentRef` must include `namespace: <gateway-ns>` when the Gateway is in a different namespace; omitting it defaults to the HTTPRoute's own namespace and the reference silently fails to bind.
- **Service backend in different namespace unreachable:** Even if routing is accepted, the backend `Service` referenced in `backendRefs` must either be in the same namespace as the HTTPRoute or covered by another `ReferenceGrant`. Check `ResolvedRefs` conditions on the route.
- **RBAC for the controller:** Some controllers use service-account-based watches scoped to specific namespaces; if the new namespace is not in the controller's watch list (Helm `--set controller.watchNamespaces`), the route is never reconciled.
- **Diagnosis order:** `kubectl get httproute -n <new-ns> -o yaml` → `.status.parents[].conditions`; then `kubectl describe gateway`; then controller logs filtered by the new namespace. Resolving conditions bottom-up (ReferenceGrant → allowedRoutes → backendRefs) is the fastest path to the root cause.


---

## 🗓️ Added 2026-11-01 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-01 19:22 -->

### Q: How does the Gateway API handle backend traffic distribution across endpoints when a Service has multiple pods, and how do you achieve per-request load balancing rather than per-connection?

**Model Answer:**
By default, most Gateway implementations forward traffic to a Kubernetes Service, which then relies on kube-proxy (iptables/IPVS) for endpoint selection—this results in per-connection load balancing, not per-request, because a single upstream connection can be reused for many requests. To achieve per-request load balancing, the Gateway controller must bypass the ClusterIP VIP and resolve individual pod endpoints directly (endpoint slicing), establishing its own upstream connection pool per pod. NGINX-based controllers support this via `upstream` directives; Envoy-based controllers (e.g., Contour, Istio) handle it natively through EDS (Endpoint Discovery Service). The `BackendLBPolicy` resource (experimental in Gateway API v1.1) formalizes load-balancing algorithm selection—round-robin, least-request, consistent hashing—per backend. Consistent hashing is particularly relevant for caches or session-sensitive backends; you configure a hash key on a request header or cookie. The key interview point is that using a ClusterIP Service hides individual pod health from the gateway, so unhealthy pod traffic is not removed until kube-proxy updates iptables—direct endpoint mode allows faster failure detection via active health checks defined in `BackendLBPolicy`.

---

### Q: Explain how `GRPCRoute` differs from using an `HTTPRoute` with `grpc` protocol hints, and what conformance guarantees exist today for gRPC-specific matching fields.

**Model Answer:**
`GRPCRoute` is a first-class Gateway API resource (graduated to GA in v1.1) purpose-built for gRPC, supporting matching on gRPC service name and method name as distinct fields, rather than mapping them to HTTP path prefixes as `HTTPRoute` does (e.g., `/package.Service/Method`). Using `HTTPRoute` for gRPC works at the wire level because gRPC is HTTP/2, but you lose semantic clarity, cannot match on service and method independently, and headers like `content-type: application/grpc` must be added manually. `GRPCRoute` also models gRPC-specific headers natively and integrates cleanly with observability tooling that understands the gRPC framing. Conformance: the Core conformance profile for `GRPCRoute` requires unary RPC routing; streaming RPC routing falls under Extended conformance, meaning not all controllers guarantee it. When selecting a controller for gRPC workloads, you should run the official conformance suite filtered to `GRPCRoute` and verify streaming support explicitly. A common production pitfall is neglecting to enforce HTTP/2 on both the listener and the backend connection, causing h2c vs. TLS mismatch that manifests as `PROTOCOL_ERROR` or silent downgrade to HTTP/1.1 which breaks all gRPC calls.

---

### Q: A new GatewayClass is deployed by the platform team, but application teams report their HTTPRoutes are being silently ignored by the new controller while the old one still handles traffic. How do you diagnose and resolve this?

**Model Answer:**
Start by inspecting the `status.conditions` on each HTTPRoute—look for `Accepted: False` or a missing `ResolvedRefs` condition that identifies which `parentReference` (Gateway) accepted or rejected the route. Next, confirm that each HTTPRoute's `parentReference.gatewayClassName` (via the referenced Gateway) matches the new GatewayClass name; a common mistake is routes still pointing to a Gateway object fronted by the old GatewayClass. Check the new Gateway's `status.listeners[].attachedRoutes` count—if it's zero, the controller is not reconciling any routes. Examine controller logs for reconciliation errors, particularly around RBAC (the controller's ServiceAccount may lack permission to read HTTPRoute resources in application namespaces). Verify `ReferenceGrant` resources exist if routes are cross-namespace. Confirm the new GatewayClass's `spec.parametersRef` is correctly pointing to a valid controller-specific config object; an invalid ref causes the GatewayClass to stay in `InvalidParameters` status, halting all downstream reconciliation. Resolution typically requires coordinating the Gateway object migration (update `parentReference` in each HTTPRoute) and ensuring the old controller is not also claiming the same hostnames, which would cause silent conflicts.

---

### Q: What are the operational implications of Gateway API's "infrastructure vs. application" ownership boundary, and how have you seen this boundary cause friction in real organizations?

**Model Answer:**
Gateway API explicitly separates concerns: cluster operators own `GatewayClass` and `Gateway` resources (infrastructure tier), while application developers own `HTTPRoute`, `GRPCRoute`, etc. (application tier). This mirrors real organizational boundaries between platform/SRE teams and product teams, which is a deliberate design goal. In practice, friction arises when application teams need capabilities that require Gateway-level changes—for example, adding a new listener port, adjusting listener TLS settings, or enabling a protocol not yet on the Gateway—but the platform team has a slower change-management cycle. Another common friction point is that Gateway resource limits (e.g., max hostname attachment, allowed namespaces via `allowedRoutes`) are set by the platform team, and application teams hit undocumented ceilings without clear error messages. Behavioral answer: in one scenario the platform team enforced a `allowedRoutes.namespaces.from: Selector` policy that excluded newly created tenant namespaces matching a new label scheme; HTTPRoutes in those namespaces were silently unattached for days. Resolution involved a documented intake process and automated validation (OPA/Kyverno policies that reject HTTPRoutes whose parent Gateway does not allow their namespace). The lesson is that the ownership boundary requires explicit communication contracts, not just Kubernetes RBAC, and that admission webhooks enforcing conformance at deploy time prevent silent failures in production.


---

## 🗓️ Added 2026-11-02 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-02 23:00 -->

### Q: How do you implement request authentication and authorization using Gateway API's policy attachment model, and what are the trade-offs between doing this at the gateway versus delegating to sidecars?

**Model Answer:**

Gateway API itself has no built-in authn/authz primitives, so authentication is typically implemented via vendor-specific policy resources (e.g., Istio's `RequestAuthentication` + `AuthorizationPolicy`, Envoy Gateway's `SecurityPolicy`, or NGINX's custom CRDs) attached to a Gateway or HTTPRoute using the policy attachment pattern. Attaching at the Gateway level enforces a uniform policy for all routes but reduces per-team flexibility; attaching at the HTTPRoute level gives teams autonomy at the cost of policy sprawl and audit complexity.

Compared to sidecar-based enforcement (e.g., Envoy sidecar in a service mesh), gateway-layer auth offloads JWT validation and token inspection before traffic even enters the cluster network, reducing backend load and providing a single enforcement choke point—but it requires the gateway to hold or reach the JWKS endpoint, and a misconfigured policy can silently pass or drop all traffic.

Key trade-offs to articulate:
- **Single point of control vs. defense in depth**: gateway-only auth means a misconfigured route bypass reaches backends unprotected; layered (gateway + sidecar) is more secure but harder to debug.
- **Latency**: external auth calls (e.g., OPA, OAuth2 Proxy via `ExtensionRef`) add a synchronous hop; cache TTLs must be tuned.
- **Observability gap**: rejected requests may never appear in backend logs; ensure gateway access logs capture auth failure reasons.
- **Portability**: policy resources are almost always controller-specific; migrating controllers means rewriting auth config.

---

### Q: What is the `Infrastructure` API layer being developed as part of Gateway API's roadmap, and how does it relate to today's GatewayClass and provisioner model?

**Model Answer:**

The Gateway API roadmap includes an "Infrastructure" layer (sometimes discussed under GAMMA and GEP-1651 style proposals) that aims to let platform engineers declaratively describe *how* a Gateway is provisioned—compute resources, cloud load balancer parameters, node placement—rather than encoding that in GatewayClass parameters via opaque `ParametersRef` objects pointing to controller-specific CRDs. Today, GatewayClass points to a `parametersRef` (e.g., an `AWSGatewayClassConfig`) that is fully vendor-defined with no schema portability; the Infrastructure layer would standardize common knobs (replica count, resource requests, topology hints) inside the API itself.

From an interview perspective, the key points are:
- **Current gap**: GatewayClass parameters are opaque blobs; there is no portable way to say "provision this Gateway with 3 replicas behind an internal NLB" without knowing the exact controller CRD schema.
- **Implication for platform teams**: today you must maintain controller-specific parameter manifests per environment; the Infrastructure layer would let you write that once portably.
- **GAMMA initiative**: extends Gateway API to cover service-mesh (east-west) traffic, meaning `HTTPRoute` can attach to a `Service` as a `parentRef` directly, blurring the distinction between ingress and mesh routing.
- Knowing this roadmap signals to interviewers that you track upstream evolution and can anticipate API migration costs before they become emergencies.

---

### Q: A sudden spike of 502 errors appears on a specific HTTPRoute immediately after a backend Deployment rollout. How do you diagnose and fix the issue, and what preventive measures would you put in place?

**Model Answer:**

**Immediate diagnosis steps:**
1. Check gateway access logs for upstream connection errors (connection refused vs. upstream reset mid-request) to distinguish "pod not ready" from "pod crashing after accepting connection."
2. Inspect the rollout: if `maxUnavailable > 0` or `readinessProbe` is misconfigured/absent, the Endpoints slice can contain IPs of pods that are not yet serving traffic.
3. Verify `EndpointSlice` churn with `kubectl get endpointslices -w`—rapid add/remove cycles indicate the readiness probe is flapping.
4. Check if the gateway's endpoint watch is lagging: some controllers cache endpoint state and may send traffic to deleted pod IPs for seconds after pod termination.

**Root causes and fixes:**
- Missing or too-lenient readiness probe → tighten `initialDelaySeconds` and `failureThreshold`.
- No `preStop` hook with a sleep → pod stops accepting connections before kube-proxy/gateway removes it from rotation; add `preStop: exec: command: ["sleep","5"]`.
- `terminationGracePeriodSeconds` shorter than the gateway's connection drain timeout → increase it or configure the controller's drain window.

**Preventive measures:**
- Enforce readiness probes via OPA/Kyverno admission policy.
- Use PodDisruptionBudgets to cap simultaneous unavailability.
- Enable progressive delivery (Argo Rollouts + HTTPRoute weight shifting) so 502s surface at low blast radius before full cutover.
- Alert on 5xx rate per HTTPRoute backend during deployment windows, not just globally.

---

### Q: How do you think about and implement observability specifically for cross-namespace Gateway API routing, and what unique blind spots appear that don't exist with single-namespace Ingress setups?

**Model Answer:**

In cross-namespace Gateway API routing, a single request traverses resources owned by different teams: a Gateway in `infra-system`, an HTTPRoute in `team-a`, and a backend Service in `team-a-backend`. This ownership fragmentation creates several observability blind spots:

**Unique blind spots:**
- **Policy attribution**: a request rejected by a `SecurityPolicy` attached to the Gateway is logged at the gateway level with no namespace context visible to the application team—they see 403s with no clue why.
- **Span ownership**: distributed traces may show the gateway span under a service name that no application team recognizes, breaking alert routing in tools like Jaeger or Tempo.
- **Metric label cardinality**: gateway-emitted metrics (e.g., `request_total`) must include both the Gateway namespace and the HTTPRoute namespace as labels; without both, you can't distinguish which team's route is causing elevated error rates.
- **ReferenceGrant blindness**: if a `ReferenceGrant` is deleted, traffic breaks silently from the application team's perspective; there's no event or metric emitted by default.

**Implementation recommendations:**
- Configure the gateway to emit access logs that include the matched HTTPRoute name *and* namespace, not just the upstream cluster name.
- Use OpenTelemetry with baggage propagation so traces carry HTTPRoute metadata end-to-end.
- Create per-HTTPRoute-namespace Prometheus recording rules aggregating gateway metrics filtered by route labels, then expose them to each team's Grafana namespace via `GrafanaDashboard` CRs.
- Set up a `ReferenceGrant` existence alert (e.g., watch for HTTPRoutes in `Accepted: False` with `RefNotPermitted` reason) as a platform-level SLO signal visible to both platform and application teams.


---

## 🗓️ Added 2026-11-03 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-03 20:47 -->

### Q: How do you implement connection draining and graceful shutdown for an Ingress controller during node maintenance or pod eviction, and what parameters control the behavior?

**Model Answer:**

Connection draining ensures in-flight requests complete before the controller pod is terminated. The key mechanisms are:

- **`terminationGracePeriodSeconds`** on the controller Pod must be set longer than the longest expected request; the default 30 s is frequently too short for streaming or long-poll endpoints.
- **`preStop` hook**: inject a `sleep` or call the controller's drain endpoint (e.g., NGINX's `/quit`) to delay `SIGTERM` until the load balancer finishes de-registering the pod from upstream health checks (cloud LB propagation lag is typically 5–30 s).
- **NGINX-specific**: `worker_shutdown_timeout` governs how long workers wait for connections to close; set it to match `terminationGracePeriodSeconds` minus hook sleep.
- **Cloud LB deregistration delay**: on AWS, set the target-group deregistration delay annotation (`alb.ingress.kubernetes.io/deregistration-delay`) to match your preStop sleep.
- **Gateway API controllers** expose the same OS-level signals; some (Envoy-based) support a `--drain-time-s` flag for graceful listener drain.
- Validate with chaos engineering: use `kubectl drain` during load tests and measure the 5xx spike; tune until it reaches zero.

The most common mistake is setting `terminationGracePeriodSeconds` without accounting for cloud-side health-check propagation, leaving a window where the pod is gone but traffic still arrives.

---

### Q: What is the difference between `Exact`, `PathPrefix`, and `RegularExpression` path match types in HTTPRoute, and how does the precedence algorithm work when multiple rules could match?

**Model Answer:**

Gateway API defines three path match types:
- **`Exact`**: the request path must equal the specified string byte-for-byte.
- **`PathPrefix`**: the request path must start with the prefix; a trailing `/` is implied if the prefix itself is a directory segment.
- **`RegularExpression`**: matches via RE2 syntax; support is implementation-specific (marked Extended in conformance profiles).

**Precedence** follows the spec's deterministic rule set (applied in order):
1. Longer (more specific) matches win.
2. `Exact` beats `PathPrefix` of the same length.
3. Among equal-length prefixes, `Exact` > `PathPrefix` > `RegularExpression`.
4. Within the same HTTPRoute, rules are evaluated in declaration order as a tiebreaker.

**Common production bugs:**
- A short `PathPrefix: /api` unintentionally swallows `/api-v2` traffic because the team assumed word-boundary semantics.
- Mixing regex and prefix rules across two HTTPRoutes pointing to the same Gateway listener—spec says the more specific rule wins, but some implementations apply first-match, causing inconsistency.
- Forgetting that path matching is case-sensitive by default, breaking clients that uppercase paths.

Always validate effective rule precedence with `kubectl get httproute -o yaml` and test with `curl` before promoting to production.

---

### Q: How would you debug and resolve a situation where cert-manager fails to provision a TLS certificate for a Gateway listener, and the listener remains in a degraded state?

**Model Answer:**

The integration between cert-manager and Gateway API uses the **`gateway.cert-manager.io/v1beta1`** experimental support (or the stable `v1` annotation path), which translates `tls.certificateRefs` into cert-manager `Certificate` objects. Debug steps:

1. **Check listener status**: `kubectl get gateway <name> -o jsonpath='{.status.listeners}'` — look for `ResolvedRefs: False` with a reason like `InvalidCertificateRef`.
2. **Inspect cert-manager Certificate/CertificateRequest objects**: `kubectl get certificate,certificaterequest -n <ns>` and describe failed ones for ACME challenge errors.
3. **ACME HTTP-01 challenges**: the solver creates a temporary Ingress/HTTPRoute pointing `/.well-known/acme-challenge/`; verify no existing HTTPRoute or NetworkPolicy blocks external traffic to that path.
4. **DNS-01**: confirm the solver has credentials and the DNS TTL has propagated; use `kubectl logs -n cert-manager deploy/cert-manager` for ACME API responses.
5. **Secret namespace mismatch**: the Gateway listener references a Secret; cert-manager must write it to the same namespace as the Gateway, which may differ from the cert-manager namespace — confirm with `certificateRef.namespace`.
6. **ReferenceGrant**: if cert-manager writes the Secret to a different namespace, a `ReferenceGrant` must exist allowing the Gateway to reference it.
7. Once resolved, force a re-trigger: `kubectl delete certificaterequest <name>` to let cert-manager retry.

Preventive measure: use `kubectl cert-manager status certificate <name>` (cert-manager kubectl plugin) in CI to gate deployments on certificate readiness.

---

### Q: A platform team wants to allow application teams to customize timeout and retry settings per route without giving them write access to the shared Gateway resource. How do you design the policy delegation model using Gateway API?

**Model Answer:**

This is exactly the use case Gateway API's **policy attachment** model and role hierarchy address:

- **Platform team owns**: `GatewayClass` and `Gateway` — sets global defaults (e.g., overall connection timeouts, TLS config). These are cluster- or namespace-scoped resources requiring elevated RBAC.
- **Application team owns**: `HTTPRoute` in their namespace — they attach route-level policies without touching the Gateway.
- **`BackendLBPolicy` / `BackendTLSPolicy`** (targeting Services) and **implementation-specific policies** (e.g., NGINX's `ClientSettingsPolicy`, Envoy Gateway's `BackendTrafficPolicy`) allow per-route timeout and retry configuration attached by the application team.
- **Hierarchy and merging**: route-level policy overrides Gateway-level defaults for matched traffic. Conflicts are resolved by specificity (most-attached-to-most-specific resource wins); the spec calls this *Hierarchical Policy Inheritance*.
- **Guard rails**: platform team can enforce maximum values using an admission webhook or OPA/Kyverno policy (e.g., deny `HTTPRoute` or policy objects where `retries > 5` or `timeout > 60s`) before they reach the controller.
- **RBAC design**: grant application teams `create/update/delete` on `HTTPRoute` and implementation policy CRDs scoped to their namespace only; they never need `patch` on `Gateway`.

The key communication artifact is a documented "policy menu" listing which policy CRDs are available, their schema, and the platform-enforced ceilings — otherwise teams will resort to undocumented annotations, defeating the model.


---

## 🗓️ Added 2026-11-04 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-04 21:03 -->

### Q: How do you implement request size limiting and body buffering policies at the Gateway/Ingress layer, and how do these settings interact with backend application behavior?

**Model Answer:**

Request size limiting is typically configured via controller-specific annotations (e.g., `nginx.ingress.kubernetes.io/proxy-body-size`) in classic Ingress, or through vendor-specific policy attachments in Gateway API. Key considerations:

- **Buffering vs. streaming**: Most controllers buffer request bodies in memory or on disk before forwarding; disabling buffering reduces latency for large uploads but increases backend pressure and can expose backends to slow-loris attacks.
- **Interaction with backends**: If the gateway enforces a 10 MB limit but the application also validates size, the gateway rejection (413) is preferable because it spares the backend CPU; mismatches cause confusing double-validation errors.
- **Chunked encoding**: Some clients send chunked transfer-encoding, making content-length unavailable at the gateway; controllers handle this differently—some buffer the full body before proxying, others stream, which can bypass size checks.
- **Operational risk**: Increasing limits during an incident without understanding backend capacity can cause OOM kills in backend pods; always pair size limit changes with backend memory/resource audits.
- **Gateway API gap**: As of v1.2, there is no standard `HTTPRoute` field for body size limits; teams must use `ExtensionRef` or sidecar-level policies, making portability a concern.

---

### Q: What is the difference between Gateway API's `Merge` and `Replace` semantics for header modification, and how do conflicts between multiple filters in a single HTTPRoute get resolved?

**Model Answer:**

In Gateway API's `HTTPRoute`, header modification filters support two operations: `Set` (replace the header value if it exists, add if absent) and `Add` (append a value, allowing multi-value headers). There is no explicit "merge" keyword; the distinction is in which operation you use:

- **`Set`** semantics replace any existing header with that name—useful for overriding upstream-set values like `X-Forwarded-For` normalization.
- **`Add`** semantics append, which can create duplicate headers—correct for `Set-Cookie` but dangerous for singleton headers like `Authorization`.
- **Conflict resolution within a single rule**: The spec states filters are applied in declaration order; if two `RequestHeaderModifier` filters both `Set` the same header, the last one wins, though this behavior is implementation-defined and not guaranteed across controllers—test explicitly.
- **Conflict between rule-level and backend-level filters**: Backend-level filters (attached to a `backendRef`) are applied after rule-level filters; this layering allows per-backend header injection without overwriting shared rule-level headers.
- **Common production bug**: Using `Add` for `Content-Type` causes multiple values, which breaks strict parsers on backends; always audit filter operations during HTTPRoute reviews.

---

### Q: How do you safely test and validate Ingress or HTTPRoute changes in production without impacting live users, and what tooling supports this?

**Model Answer:**

The goal is shift-left validation combined with low-blast-radius production verification:

- **Dry-run and admission webhooks**: Many controllers (e.g., NGINX Ingress, Contour) ship validating admission webhooks that reject syntactically invalid resources at apply time; always enable these and include webhook reachability in CI.
- **Gateway API conformance tests**: Run the upstream conformance suite in a staging cluster that mirrors production's GatewayClass and controller version; gate promotions on conformance pass rate.
- **Shadow/mirror routing**: Use `HTTPRoute` request mirroring to send a copy of live traffic to a new backend version; validate logs and error rates without affecting the primary response path.
- **Progressive header-based routing**: Route a small cohort (e.g., internal users identified by a header) to the new HTTPRoute configuration; use feature flags or cookie injection at the edge to control cohort membership.
- **Automated diff and lint**: Tools like `kube-score`, `conftest` with OPA policies, and controller-specific CLI validators (e.g., `ingress-nginx` `--dry-run` mode) catch annotation typos and schema violations before merge.
- **Rollback readiness**: Ensure GitOps pipelines can revert an HTTPRoute within one pipeline cycle; test rollback paths in staging by deliberately introducing a bad route and measuring recovery time.

---

### Q: A platform engineer tells you that Gateway API resources in your cluster are "partially implemented"—some features work and others silently do nothing. How do you systematically diagnose which features are supported, and how do you communicate this to application teams?

**Model Answer:**

Silent partial implementation is one of Gateway API's most operationally dangerous failure modes because traffic continues flowing but policy is unenforced:

- **Check conformance profile**: Retrieve the `GatewayClass` status conditions and any conformance annotations the controller exposes; controllers that have passed conformance testing publish a `SupportedFeatures` list in their docs mapped to the Gateway API feature sets (Core, Extended, Implementation-specific).
- **Inspect `RouteConditions`**: The `HTTPRoute` status `.parents[].conditions` should include `ResolvedRefs` and `Accepted`; some controllers also emit `PartiallyInvalid` with a reason explaining which filter or field was ignored—this is your first diagnostic signal.
- **Test against the conformance matrix**: Run the upstream Gateway API conformance test suite with the specific profile (e.g., `HTTPRoute`, `TLSRoute`) and collect the `report.yaml`; unimplemented features will show as `SKIPPED` or `FAILED`.
- **Controller-specific telemetry**: Check controller logs for lines like "unsupported filter type, skipping" or "field X not implemented"; many controllers emit warnings at INFO level that are easy to miss without log aggregation.
- **Communication strategy**: Publish a supported-features matrix in your internal developer portal, keyed to the controller version; use admission webhooks or OPA policies to reject HTTPRoutes that use unsupported fields with a clear error message rather than silently ignoring them—this converts invisible failures into visible ones.
- **Upgrade path**: Pin controller versions in your platform GitOps repo and diff the supported-features matrix on every upgrade PR, flagging newly supported or removed features for application team review.


---

## 🗓️ Added 2026-11-05 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-05 21:20 -->

### Q: How do you implement and test IPv6 and dual-stack support at the Ingress/Gateway layer, and what failure modes are specific to that configuration?

**Model Answer:**

Kubernetes dual-stack requires both the cluster CNI and the Ingress/Gateway controller to support IPv6. At the Gateway layer, you must ensure the `Gateway` listener binds to `::` (or a specific IPv6 address) and that the underlying cloud load balancer is provisioned with a dual-stack frontend IP. Key steps:

- Verify the GatewayClass implementation explicitly advertises IPv6/dual-stack support in its conformance profile; many controllers silently fall back to IPv4-only.
- Confirm the `Service` backing the controller is `ipFamilyPolicy: RequireDualStack` or `PreferDualStack`, otherwise the controller only gets an IPv4 cluster IP and cannot proxy IPv6 connections end-to-end.
- Test with `curl -6` and `curl -4` from outside the cluster to both the ingress VIP and directly to backend pods to isolate whether the failure is at the LB, the controller, or the pod network.

**Common failure modes:** DNS returning only A records (not AAAA) because external-dns wasn't configured for IPv6; `kube-proxy` IPVS mode mishandling IPv6 source IPs; and TLS SNI validation failing when the client presents an IPv6 literal address instead of a hostname in the SNI field.

---

### Q: What is the purpose of the `Infrastructure` field in a `Gateway` spec, and how would you use it to standardize load-balancer provisioning across teams?

**Model Answer:**

The `infrastructure` field (promoted in Gateway API v1.1) allows you to annotate the underlying infrastructure object—typically a cloud load balancer—directly from the `Gateway` spec without relying on vendor-specific annotations on the `Gateway` resource itself. It supports `annotations` and `labels` sub-fields that the controller propagates to the provisioned LB service or cloud resource.

**Practical use:**

- A platform team defines a `GatewayClass` with a `ParametersRef` pointing to a cluster-scoped config object that sets baseline tags (cost center, environment), then allows application teams to add only approved annotations via the `infrastructure` field—enforced by an OPA/Kyverno policy that allowlists permitted keys.
- This separates *what infrastructure to provision* (the GatewayClass) from *how to tag/configure it* (per-Gateway infrastructure field), enabling consistent FinOps tagging and security group assignment without granting teams direct access to the underlying `Service` object the controller creates.

**Gotcha:** Not all controllers implement propagation of this field yet; always check the conformance report. Silently ignored annotations cause billing or network-policy drift that is hard to detect until an audit.

---

### Q: A multi-tenant cluster has HTTPRoutes from different teams occasionally "stealing" hostnames already claimed by another team's route. How does Gateway API's hostname binding model prevent this, and what gaps remain?

**Model Answer:**

Gateway API provides two layers of hostname protection:

1. **Listener hostname filtering:** A `Gateway` listener can specify a `hostname` (e.g., `*.team-a.example.com`). Only HTTPRoutes whose `hostnames` are a subset of that pattern will be accepted; routes claiming `team-b.example.com` are rejected with `Accepted: False / NoMatchingListenerHostname`.
2. **ReferenceGrant + namespace isolation:** By placing each team's Gateway in its own namespace and requiring `ReferenceGrant` for cross-namespace backend references, you prevent one team from routing to another team's services even if they forge a matching hostname.

**Remaining gaps:**

- Wildcard listeners are coarse; `*.example.com` still permits any subdomain, so a rogue team could claim `internal.example.com` if they can create HTTPRoutes in an allowed namespace.
- There is currently no first-class "hostname reservation" or "claim" CRD in core Gateway API; teams must layer OPA/Kyverno admission policies that maintain a registry of owned hostnames and reject duplicates at admission time.
- Conflict resolution when two accepted HTTPRoutes share the same hostname/path is implementation-defined (usually "oldest wins"), so without admission control you can get silent traffic theft during a rollout.

---

### Q: Describe how you would design a Gateway API–based ingress architecture to support hundreds of microservices while keeping control-plane load, API server watch pressure, and reconciliation latency manageable.

**Model Answer:**

At scale, the naive approach of one HTTPRoute per microservice with a single shared Gateway creates watch storms and slow reconciliation. Key design principles:

- **Shard Gateways by domain or team boundary** rather than one monolithic Gateway. Each shard reduces the number of HTTPRoutes a single controller instance must reconcile, and failures are blast-radius–limited.
- **Aggregate routes where possible:** Use path-prefix rules within a single HTTPRoute to cover multiple services owned by one team, reducing total object count. HTTPRoute allows multiple `rules` entries, so one object can route `/api/users` → user-svc and `/api/orders` → order-svc.
- **Use `labelSelector`-based controller sharding** (supported by NGINX Gateway Fabric, Envoy Gateway, and others) so each controller replica only watches a subset of GatewayClasses or namespaces, distributing API server list/watch load.
- **Cache and rate-limit reconciliation loops:** Tune the controller's resync period and work-queue rate limiters; aggressive re-queuing on transient errors (e.g., cloud API throttling) can amplify API server load. Set appropriate `--resync-period` and configure exponential backoff.
- **Monitor `gateway_reconcile_duration_seconds` and API server `watch_cache_capacity_overflow` metrics** to detect saturation before it causes latency spikes.
- **GitOps discipline:** Use server-side apply and strategic merge to avoid unnecessary resource updates (annotation churn from CI/CD is a common hidden source of reconcile churn at scale).


---

## 🗓️ Added 2026-11-06 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-06 20:42 -->

### Q: How does Gateway API's `BackendLBPolicy` (or equivalent load-balancing extension) differ from Service-level `kube-proxy` load balancing, and when does each layer apply?

`kube-proxy` (or eBPF equivalents like Cilium) performs L4 connection-level load balancing at the kernel level after traffic leaves the Gateway pod, distributing new TCP connections across endpoints via IPVS or iptables rules. The Gateway controller, by contrast, can perform L7 request-level load balancing—spreading individual HTTP requests across endpoints within a single persistent connection—which is critical for HTTP/2 and gRPC where connection multiplexing means kube-proxy sees only one connection per client. Some Gateway API implementations expose `BackendLBPolicy` or vendor annotations to configure algorithms like least-connections, random, or ring-hash at the proxy level, bypassing kube-proxy entirely by using direct endpoint slices. The practical implication is that for HTTP/2-heavy workloads, kube-proxy-only balancing often causes severe hot-spotting on a single backend pod, and you must ensure the ingress controller is configured to balance at the request level. When diagnosing uneven load distribution, always check whether the controller is set to use `EndpointSlice` directly or is routing through the ClusterIP (which hands off to kube-proxy). The choice of algorithm (round-robin vs. least-request) should be driven by backend latency variance: least-request reduces tail latency for heterogeneous workloads.

---

### Q: A GatewayClass has `controllerName` set correctly, but after a controller upgrade the existing Gateways start oscillating between `Accepted: True` and `Accepted: False` every few seconds. What are the likely causes and how do you stabilize the cluster?

Oscillation typically indicates a reconcile loop conflict—two controller replicas disagree on desired state, or a finalizer is being repeatedly added and removed. First, check controller pod logs for concurrent leader-election races; if the upgrade changed the leader-election lock name or namespace, two leaders may be active simultaneously. Second, inspect whether the new controller version changed the status condition schema: an older Gateway object with stale status fields can trigger continuous patch conflicts visible as 409 errors in the API server audit log. Third, look for a webhook (validating or mutating) that the new version introduced—if the webhook's TLS certificate is not yet ready, admission failures cause the controller to retry reconciliation in a tight loop. Stabilization steps: ensure only one controller replica holds the leader lock (reduce to one replica temporarily), confirm webhook certificates are valid, and patch the Gateway objects to remove stale status conditions if the new version's schema is incompatible. After stabilizing, re-enable HA replicas with the correct leader-election configuration, and add a readiness probe that verifies the controller has successfully acquired the lock before it begins serving reconcile requests.

---

### Q: How do you implement and enforce rate limiting at the Gateway layer in a multi-tenant environment, and how do you prevent one tenant's rate-limit configuration from interfering with another's?

Rate limiting at the Gateway layer is implemented either through vendor-specific policy attachments (e.g., Envoy's `RateLimitPolicy`, NGINX `limit_req` annotations, or Kong's `RateLimitingPlugin`) or via integration with an external rate-limit service like Envoy's global rate-limit sidecar backed by Redis. In a multi-tenant setup the key design decisions are isolation of rate-limit counters and scope of policy attachment. Each tenant's HTTPRoute or namespace should have its own counter key space—typically namespaced by a combination of `namespace + route name + descriptor`—so one tenant exhausting their quota does not affect another's. With Gateway API policy attachment, attach `RateLimitPolicy` to the HTTPRoute rather than the Gateway itself to ensure tenant-scoped enforcement; policies attached at the Gateway level apply globally and can inadvertently cap all tenants under a shared ceiling. For the backing store (Redis), use separate logical databases or key prefixes per tenant, and set memory limits with eviction policies so a misconfigured tenant cannot exhaust Redis memory and degrade rate limiting globally. Operationally, expose per-tenant rate-limit metrics (accepted, limited, errors) via the controller's Prometheus endpoint and alert when a tenant consistently approaches their ceiling, enabling proactive quota conversations rather than reactive outages.

---

### Q: Describe the trust model and security boundary implications of allowing application teams to create their own `Gateway` resources versus restricting them to only creating `HTTPRoute` resources that attach to platform-managed Gateways.

When application teams can create `Gateway` resources they implicitly control infrastructure provisioning—triggering cloud load-balancer creation, consuming IP addresses, and configuring TLS termination—which introduces cost, security, and compliance risks outside platform oversight. The Gateway API was explicitly designed with a layered ownership model: cluster operators own `GatewayClass` and `Gateway`; application teams own `HTTPRoute` and related route resources. Restricting teams to `HTTPRoute` only means the platform team controls the attack surface at the TLS and load-balancer level (cipher suites, certificate authorities, public IP exposure), while teams retain autonomy over path routing, header matching, and traffic weights. The `ReferenceGrant` and `allowedRoutes` fields on the `Gateway` listener enforce this boundary in-band: a listener can restrict which namespaces' routes it accepts, so a misconfigured or malicious HTTPRoute in another namespace simply fails to attach rather than hijacking traffic. Use RBAC to deny `create`/`update` on `gateways.gateway.networking.k8s.io` for application-team service accounts, and use `ValidatingAdmissionPolicy` (CEL) or OPA/Gatekeeper to enforce that any `Gateway` created outside the platform namespace is rejected. Audit `Gateway` creation events via audit logs and alert on unexpected provisioning, since a rogue Gateway could expose internal services to the internet without going through the standard security review process.


---

## 🗓️ Added 2026-11-07 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-07 19:16 -->

### Q: How does Gateway API's `ParentReference` `sectionName` field enable fine-grained listener binding, and what misconfiguration patterns cause routes to silently attach to the wrong listener?

**Model Answer:**

`sectionName` in a `parentReference` lets an HTTPRoute (or other route type) bind to a **specific named listener** on a Gateway rather than all listeners on that Gateway. This is critical when a single Gateway exposes both port 80 and port 443, or HTTP and gRPC listeners, and you want a route to attach only to one. Common misconfiguration patterns include:

- **Omitting `sectionName`**: the route attaches to every listener that accepts its hostname, which can inadvertently expose a route over HTTP when it was intended only for HTTPS.
- **Listener name typo**: the route's `sectionName` doesn't match any listener name, so the route is never admitted—`RouteConditionAccepted` is `False` with reason `NoMatchingParent`, which teams often miss without alerting on route conditions.
- **Multiple listeners with overlapping hostnames**: omitting `sectionName` causes both listeners to claim the route, producing unexpected TLS behavior.
- **Namespace mismatch**: even with the correct `sectionName`, if the Gateway's listener `allowedRoutes.namespaces` doesn't include the route's namespace, attachment silently fails.

Mitigation: always name listeners explicitly, enforce `sectionName` in OPA/Kyverno policies, and alert on any HTTPRoute with `Accepted: False`.

---

### Q: What is the difference between Ingress `pathType: ImplementationSpecific` and the defined path types, and what security risks does using it introduce?

**Model Answer:**

`Exact` and `Prefix` path types have RFC-specified semantics that every conformant controller must implement identically. `ImplementationSpecific` delegates matching behavior entirely to the controller's IngressClass, meaning the same manifest can behave differently across NGINX, Traefik, or ALB controllers. Security risks include:

- **Regex injection**: many controllers interpret `ImplementationSpecific` paths as regular expressions. An attacker with write access to Ingress resources (or a misconfigured CI pipeline) could craft a broad regex that captures paths intended for another service.
- **Hostname bypass**: some controllers allow partial hostname wildcards only under `ImplementationSpecific`, creating unintended catch-all rules.
- **Portability trap**: manifests tested on one controller silently misbehave when clusters are migrated or the IngressClass changes.
- **Audit difficulty**: security reviewers cannot reason about effective routing without knowing the exact controller version and its regex dialect.

Best practice: ban `ImplementationSpecific` via admission policy, migrate to Gateway API `RegularExpression` match type (explicitly gated behind a support flag per controller), and document which controllers in your fleet support it.

---

### Q: A team wants to serve multiple TLS-terminated hostnames from a single Gateway listener using wildcard certificates. Walk through the correct configuration and the edge cases where it breaks.

**Model Answer:**

Configure the Gateway listener with `hostname: "*.example.com"`, `protocol: HTTPS`, and a `certificateRefs` pointing to a Secret holding a wildcard certificate (e.g., `*.example.com`). HTTPRoutes from application teams then specify their concrete hostnames (`api.example.com`, `app.example.com`); the listener admits them because the wildcard matches. Edge cases where this breaks:

- **Second-level wildcard**: TLS wildcard certs cover only one label (`*.example.com` does not cover `a.b.example.com`). Routes for deeper subdomains will produce TLS name mismatch errors.
- **SAN mismatch**: if the certificate's SAN list doesn't include the wildcard (some older CAs issued CN-only wildcards), modern TLS stacks reject it.
- **Multiple wildcard listeners**: if a Gateway has both `*.example.com` and `*.internal.example.com` listeners, Gateway API listener precedence rules apply and the more-specific listener wins, but controller implementations vary—test explicitly.
- **HTTPRoute hostname narrowing**: an HTTPRoute must specify a hostname that is equal to or more specific than the listener hostname; a route with `hostname: "*.example.com"` on a listener that also uses that wildcard is allowed, but a route with a hostname *outside* the wildcard is rejected with `ListenerHostnameConflict`.
- **Certificate rotation**: wildcard certs are high-blast-radius targets; automate rotation with cert-manager and ensure the controller watches Secret updates and hot-reloads without dropping connections.

---

### Q: Describe a production incident where an Ingress controller's default `proxy-body-size` or buffer settings caused cascading failures, how you diagnosed it, and what permanent controls you put in place.

**Model Answer (behavioral + technical):**

*Situation*: After a routine NGINX Ingress controller upgrade, a payment service started returning 413 errors for checkout requests exceeding 1 MB—previously working because the old default was unlimited.

*Diagnosis steps*:
1. Correlated spike in 413s in Datadog with the controller rollout timestamp.
2. Checked controller pod logs: `client intended to send too large body`.
3. Inspected the Ingress resource—no explicit `nginx.ingress.kubernetes.io/proxy-body-size` annotation, so the new controller default (`1m`) applied.
4. Confirmed with `kubectl describe ingress` that no size annotation was present and diff'd the controller's ConfigMap against the previous version.

*Remediation*: added `proxy-body-size: "10m"` annotation to affected Ingress resources within 15 minutes; revert was not needed.

*Permanent controls*:
- Codified required annotations in a Kyverno `ClusterPolicy` that warns (then blocks) Ingress resources targeting the payment namespace without explicit body-size settings.
- Added a controller upgrade checklist item to diff the new controller's default ConfigMap values against the current cluster ConfigMap and review changelogs for default changes.
- Wrote a synthetic canary test that sends a 5 MB POST through the Ingress in CI/CD, failing the pipeline if a non-200 response is returned.
- Migrated the service to HTTPRoute + `BackendRequestPolicy` (where supported) to make body limits explicit and version-controlled rather than annotation-driven.


---

## 🗓️ Added 2026-11-08 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-08 19:20 -->

### Q: How does the Gateway API `PolicyStatus` and policy ancestry model work, and how do you debug a policy that is attached but not taking effect?

**Key points an interviewer wants to hear:**

- Gateway API policies (e.g., `BackendTLSPolicy`, vendor extension policies) report their status via a `PolicyStatus` structure that includes `ancestors`—each ancestor being the target resource the policy is bound to, the controller that processed it, and a set of conditions (`Accepted`, `Conflicted`, etc.).
- A policy silently not taking effect is almost always visible in `PolicyStatus.ancestors[*].conditions`: look for `Accepted: False` or `Conflicted: True` with a descriptive reason (e.g., `TargetNotFound`, `InvalidTargetReference`, `NotAllowed`).
- Common root causes: the policy targets a resource in a different namespace without a `ReferenceGrant`; the target resource doesn't exist yet (ordering problem in GitOps); the controller doesn't implement that policy type at all (check `SupportedFeatures` in `GatewayClass` status); or two policies target the same resource and the controller's merge/conflict semantics reject one.
- Debugging workflow: `kubectl get <policytype> -o yaml` → inspect `.status.ancestors`; cross-reference controller logs filtered by the policy name; verify the target's own status for related condition messages; check whether the controller exposes a `PolicyBinding` or similar custom event.
- Behavioral/design angle: when designing multi-team policy hierarchies, prefer a single owner per policy type per target resource to avoid conflict conditions that are often silently swallowed by controllers that implement "first-write-wins."

---

### Q: What is the difference between Gateway API's `Shared` and `Exclusive` listener hostname semantics, and when would you choose one over the other?

**Key points an interviewer wants to hear:**

- A Gateway listener's `hostname` field acts as a filter: only HTTPRoutes whose `hostnames` are equal to or a subdomain of the listener's hostname are allowed to bind. If a listener omits `hostname` (wildcard), it accepts any hostname an HTTPRoute declares, which is the "shared" pattern.
- **Exclusive pattern**: each listener owns a single precise hostname (e.g., `api.example.com`). Provides strong isolation—only HTTPRoutes claiming exactly that hostname can bind. Preferred in high-security or multi-tenant environments where you don't want one team's wildcard route inadvertently matching another's hostname.
- **Shared/wildcard pattern**: a single listener with `hostname: "*.example.com"` accepts all subdomain HTTPRoutes. Reduces listener proliferation and cloud LB cost (fewer certificates, fewer ports), but requires you to rely on `ReferenceGrant` and namespace selectors for tenant isolation rather than listener-level filtering.
- TLS interactions: exclusive listeners can use a per-hostname certificate directly in `tls.certificateRefs`; shared wildcard listeners typically require a wildcard certificate or SAN cert, and cert-manager's `Certificate` resource must cover the wildcard.
- Operational trade-off: exclusive listeners scale poorly (one listener per domain), but they produce cleaner `RouteBindingSucceeded` conditions per tenant. Shared listeners are operationally simpler but put more trust in RBAC and `ReferenceGrant` to prevent hostname squatting.

---

### Q: A platform team is rolling out Gateway API, but the networking team insists on keeping existing NGINX Ingress for 18 months. How do you operate both controllers in parallel safely?

**Key points an interviewer wants to hear:**

- **Class isolation first**: every Ingress resource must have `ingressClassName` set, and every Gateway resource must reference a specific `GatewayClass`. Never leave `ingressClassName` unset—the classic NGINX default "watches all unclassed Ingresses" behavior will cause the controller to pick up resources it shouldn't.
- **Namespace or label partitioning**: agree on a convention (e.g., namespaces prefixed `gw-` use Gateway API; others use Ingress) and enforce it with admission webhooks or OPA/Kyverno policies that reject cross-class resources.
- **DNS and LB coexistence**: both controllers will provision separate cloud load balancers (or NodePorts). Use weighted DNS (Route 53 weighted records, Traffic Manager policies) to gradually shift traffic from the Ingress LB to the Gateway LB per hostname, enabling measurable canary migration without changing application code.
- **Shared certificate store**: if both controllers consume the same `Secret` for TLS, ensure cert-manager `Certificate` resources issue to the correct namespace and that `ReferenceGrant` allows Gateway to reference Ingress-namespace secrets if needed.
- **Observability parity**: maintain equivalent dashboards (request rate, error rate, latency) for both controllers so you can compare behavior during the cutover window and detect regressions before full migration.
- **Deprecation gate**: set a hard sunset date for each Ingress resource and track it in a migration backlog; use Kyverno `ClusterPolicy` with `audit` mode to warn on new Ingress creation after the cutover freeze date.

---

### Q: How does Gateway API's `GRPCRoute` differ from using an `HTTPRoute` with gRPC-specific header matches, and what are the conformance implications for controllers that don't yet support `GRPCRoute`?

**Key points an interviewer wants to hear:**

- `GRPCRoute` is a first-class Gateway API resource (graduated to beta in v1.1) that natively expresses gRPC service and method matching via `rules[*].matches[*].method` (with `type: Exact` or `RegularExpression`), abstracting away the underlying HTTP/2 framing details like the `:path` pseudo-header format `/<package>.<Service>/<Method>`.
- Using `HTTPRoute` for gRPC works but requires manually matching `headers: [{name: "content-type", value: "application/grpc"}]` and path-matching the method URI—this is fragile, non-portable, and not understood semantically by controllers that could optimize gRPC-specific behavior (e.g., trailer-based error codes, flow control).
- **Conformance**: `GRPCRoute` support is part of the `GRPCRouteListeners` conformance profile. A controller that doesn't support it will leave the `GRPCRoute` with `Accepted: False / UnsupportedFeature`. You must check `GatewayClass` status `supportedFeatures` before deploying `GRPCRoute` to avoid silent drops.
- **Behavioral differences**: a `GRPCRoute`-aware controller can correctly handle gRPC-Web transcoding, enforce gRPC-specific timeouts (deadline propagation), and emit gRPC-native metrics (status codes 0–16) rather than mapping everything to HTTP 200 with a trailer status.
- **Migration path**: if your controller doesn't yet support `GRPCRoute`, use `HTTPRoute` with the content-type header match as a stopgap, document the limitation, and plan a migration once the controller ships conformance; avoid mixing both for the same service to prevent duplicate route conflicts.


---

## 🗓️ Added 2026-11-09 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-09 23:42 -->

### Q: How does Gateway API's `HTTPRoute` handle precedence when multiple rules within the same resource could match a single request, and what are the common ordering bugs teams introduce?

**Model Answer:**

Within a single `HTTPRoute`, rules are evaluated **in the order they appear in the `spec.rules` list**—the first matching rule wins. The Gateway API specification mandates this ordered evaluation, unlike some Ingress implementations that apply longest-prefix or most-specific-match semantics across rules.

Key precedence points and common bugs:
- **More specific rules must appear before less specific ones.** A catch-all `PathPrefix: /` placed before a `PathPrefix: /api` will swallow all `/api` traffic.
- **Within a single rule**, multiple matches are OR'd—a request matching any one match block satisfies that rule.
- **Across HTTPRoutes** (not within one), the spec defines a specificity ordering: longer/more-precise hostname > more-specific path type > longer path > more header matches. This cross-resource precedence is where teams are most surprised, because it is implementation-defined for ties.
- A common bug is adding a new `Exact` path match at the bottom of a rules list after a `PathPrefix` that already captures it; the exact rule is never reached.
- Another bug: relying on alphabetical resource name as a tiebreaker (some controllers do this, others don't), making behavior non-portable.

**Mitigation:** Lint HTTPRoute rule ordering in CI using tools like `kube-linter` or custom OPA policies; write integration tests with known request samples to assert which backend receives each.

---

### Q: What is the difference between `Gateway` listener `AllowedRoutes` with `namespaces.from: Selector` versus `Same` versus `All`, and how do you use this to implement a secure multi-tenant routing model?

**Model Answer:**

`AllowedRoutes.namespaces.from` controls which namespaces can attach `HTTPRoute` (or other Route) resources to a listener:
- **`Same`** – only Routes in the same namespace as the Gateway can attach. Appropriate for single-team Gateways.
- **`All`** – any namespace can attach. Useful in development clusters but dangerous in multi-tenant production because a rogue tenant can hijack hostnames.
- **`Selector`** – only namespaces matching a `LabelSelector` can attach. This is the right model for multi-tenancy: label tenant namespaces (e.g., `gateway-access: allowed`) and reference that label in the listener.

**Secure multi-tenant model:**
1. Platform team owns the `Gateway` in an `infra` namespace, with `Selector`-based `AllowedRoutes` referencing a label applied only to vetted tenant namespaces.
2. Tenants create `HTTPRoute` resources in their own namespaces; `ReferenceGrant` is not needed here (it's for cross-namespace backend references, not route attachment).
3. Hostname uniqueness is enforced by the controller's conflict detection—first accepted Route wins the hostname and others get `Conflicted: True` status.
4. Remove the label from a namespace to immediately revoke its ability to attach new routes without touching tenant resources.

**Common mistake:** Using `All` for convenience during migration and forgetting to restrict it, leaving production Gateways permanently open.

---

### Q: How do you implement progressive delivery (blue/green and canary) using Gateway API weighted routing combined with an external release controller like Argo Rollouts or Flagger, and where do the integration points break down?

**Model Answer:**

Gateway API's `HTTPRoute` `backendRefs` support integer `weight` fields, making it a natural target for progressive delivery controllers:

**Integration model:**
- **Argo Rollouts** uses a Gateway API plugin that mutates `HTTPRoute` weights via the Kubernetes API as part of each rollout step. The `Rollout` resource references both a stable and canary `Service`; the plugin shifts weight incrementally.
- **Flagger** similarly manages two Services and patches `HTTPRoute` weights, optionally using metrics (Prometheus, Datadog) as automated gates before promoting.

**Where breakdowns occur:**
1. **Weight normalization:** Gateway API requires weights to be non-negative integers (not percentages). If the controller sets `weight: 10` and `weight: 90`, some implementations normalize to actual ratios only when both are non-zero—setting canary weight to `0` may not mean zero traffic on all controllers.
2. **Status feedback loop:** Flagger/Argo rely on watching `HTTPRoute` status to confirm the controller accepted the weight change. If the controller is slow to update status or sets a generic `Accepted` without reflecting actual applied weights, the feedback loop is broken.
3. **Multiple listener attachment:** If the HTTPRoute is attached to multiple listeners (HTTP + HTTPS), weight changes must propagate to all; some controllers apply them independently and can desync.
4. **Header-based canary vs. weight-based:** Mixing header-match rules with weight splits in the same HTTPRoute requires careful rule ordering (header rules first) or the weight split absorbs traffic before the header rule can fire.

**Mitigation:** Use controller-specific conformance tests for traffic splitting; monitor actual backend request rates (not just weight config) during rollouts.

---

### Q: A platform team wants to use Gateway API to terminate TLS at the Gateway but then re-encrypt traffic to backends using `BackendTLSPolicy`. Walk me through the full certificate trust chain, what can go wrong at each hop, and how you would validate end-to-end TLS health in production.

**Model Answer:**

**Full trust chain:**

```
Client → [TLS terminated at Gateway using listener cert] → Gateway → [mTLS/TLS to backend using BackendTLSPolicy] → Pod
```

1. **Gateway listener TLS:** Cert stored in a `Secret` in the Gateway's namespace (or referenced via `certificateRefs`). `cert-manager` typically provisions it. Issues: expired cert, wrong SANs, `Secret` not in the allowed namespace.
2. **BackendTLSPolicy:** Attached to a `Service`, specifies the CA bundle (via `ConfigMap` reference) the Gateway uses to validate the backend's certificate, and optionally the expected hostname (`hostname` field for SNI). The backend pods must present a cert signed by that CA.
3. **Backend cert issuance:** Usually via `cert-manager` with a `Certificate` resource mounting into the pod, or a service mesh sidecar. The cert's SAN must match the `hostname` in `BackendTLSPolicy`.

**What can go wrong at each hop:**
- **Listener:** `Secret` missing or in wrong namespace → Gateway reports `ResolvedRefs: False`. Certificate SAN mismatch → client TLS error.
- **BackendTLSPolicy:** `ConfigMap` with CA bundle not found or in wrong namespace → policy unaccepted. CA bundle doesn't include intermediate certs → handshake failure that only appears at runtime.
- **Backend pod:** Cert rotation lag causes a window where the new cert isn't yet trusted by the Gateway's cached CA bundle. Some controllers cache CA bundles and require a restart or re-reconcile.
- **SNI mismatch:** `BackendTLSPolicy` hostname must match what the backend cert presents; using the `Service` DNS name vs. the pod hostname causes subtle failures.

**Validation approach:**
- Check `BackendTLSPolicy` status conditions (`Accepted`, `ResolvedRefs`) via `kubectl get backendtlspolicy -o yaml`.
- Use `kubectl exec` with `openssl s_client -connect <podIP>:443 -CAfile <bundle>` from a sidecar or ephemeral debug container to test the backend TLS handshake directly.
- Instrument Gateway with access logs showing TLS handshake errors and upstream connection errors separately.
- Set up synthetic probes (e.g., Blackbox Exporter) hitting the full path, alerting on TLS certificate expiry at both hops independently.


---

## 🗓️ Added 2026-11-10 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-10 21:12 -->

### Q: How does Gateway API handle TLS passthrough for non-HTTP protocols, and what are the architectural trade-offs compared to TLS termination at the Gateway?

**Model Answer:**

TLS passthrough is configured by setting a Gateway listener's `protocol` to `TLS` and `tls.mode` to `Passthrough`. In this mode, the Gateway forwards raw TLS streams to the backend without decrypting them, and routing decisions are made using the SNI hostname from the ClientHello. A `TLSRoute` (not `HTTPRoute`) is used to match SNI values to backends.

Key trade-offs:

- **Passthrough pros:** End-to-end encryption with no key material at the Gateway, mandatory for protocols like MySQL or custom mTLS where the app owns the cert.
- **Passthrough cons:** No L7 visibility—header manipulation, WAF inspection, JWT validation, and traffic splitting on HTTP semantics are impossible; the Gateway is essentially an L4 router.
- **Termination pros:** Full L7 policy enforcement, centralized certificate management (cert-manager), richer routing rules.
- **Portability:** `TLSRoute` is a GA resource but fewer controllers implement it compared to `HTTPRoute`; always check conformance profiles.
- A common mistake is using `protocol: HTTPS` with `tls.mode: Passthrough`—this is invalid; `HTTPS` implies termination. Mismatched settings typically surface as `Accepted: False` or silent passthrough failures.

---

### Q: What is the difference between a Gateway API `HTTPRoute` `backendRef` targeting a `Service` versus a custom `BackendObjectReference` targeting a non-Service resource, and what must an implementation support?

**Model Answer:**

By default, `backendRef` targets a Kubernetes `Service` (group `""`, kind `Service`), which is the only backend type implementations are required to support for core conformance. The API allows arbitrary `group` and `kind` values to target custom backend types—for example, a `ServiceImport` from the Multicluster Services API for cross-cluster backends, or a vendor-specific `CloudBackend` CRD.

Key points an interviewer wants to hear:

- **ReferenceGrant is still required** for cross-namespace custom backends, just as with Services.
- Implementations that do not support a given backend kind must set the `ResolvedRefs` condition to `False` with reason `InvalidKind`; routes with unsupported backends should not silently drop traffic.
- `ServiceImport` as a backend enables locality-aware multi-cluster routing without a service mesh—the implementation resolves it to endpoints across clusters.
- Testing portability risk: custom backend types tie you to a specific controller, so abstract them behind a conformance-tested wrapper or document the dependency explicitly in your platform contract.
- A common production bug is referencing `ServiceImport` without enabling the GAMMA or Multicluster feature gate, leaving the route perpetually `Unresolved`.

---

### Q: Explain the GAMMA initiative within Gateway API. How does it change the model for service-to-service (east-west) traffic compared to the traditional north-south Gateway model?

**Model Answer:**

GAMMA (Gateway API for Mesh Management and Administration) extends Gateway API semantics to cover in-cluster, service-mesh-style east-west traffic. The key architectural shift is that an `HTTPRoute` can attach directly to a `Service` as its `parentRef` (using the Service's group/kind) rather than to a `Gateway`, making the Service itself the logical "attachment point" for mesh routing policy.

Important distinctions:

- **North-south:** A `Gateway` owns a listener on an external IP/port; `HTTPRoute` → `Gateway` → backend.
- **East-west (GAMMA):** No external Gateway resource; `HTTPRoute` attaches to a Service and governs how other services inside the mesh reach that Service. The mesh data plane (e.g., Istio, Linkerd, Cilium) enforces the policy on the client-side proxy or eBPF layer.
- This enables traffic splitting, header mutation, and retries for internal service calls using the same API objects developers use for ingress, reducing cognitive overhead.
- **Status quo:** GAMMA is experimental/alpha; not all mesh implementations support it uniformly, so check conformance before relying on it in production.
- A behavioral difference to call out: ReferenceGrant semantics may differ for mesh attachments, and the `sectionName` on a Service parentRef typically refers to a named port rather than a listener.

---

### Q: A platform team wants to serve thousands of unique hostnames through a single Gateway. What are the scalability limits and design patterns you would apply?

**Model Answer:**

A single Gateway listener with a wildcard hostname (e.g., `*.example.com`) combined with many `HTTPRoute` resources each claiming specific hostnames is the standard pattern—it avoids provisioning a new load balancer per hostname. However, several scalability pressure points emerge at scale:

- **Control-plane reconciliation cost:** Each HTTPRoute triggers a reconcile loop; with thousands of routes the controller's informer cache and diff computation can become a bottleneck. Measure reconcile latency and queue depth in controller metrics (`controller_runtime_reconcile_time_seconds`).
- **Data-plane config size:** Implementations that push full routing tables to each proxy (e.g., Envoy xDS) can hit per-connection config size limits or cause high CPU on config reload. Evaluate whether the implementation uses incremental xDS (Delta xDS) to mitigate this.
- **Listener wildcard vs. explicit:** Wildcard listeners are more scalable (one listener, many routes) but lose the ability to enforce per-hostname TLS certificates at the listener level—use `BackendTLSPolicy` or per-route cert references instead.
- **Namespace sharding:** Split HTTPRoutes across namespaces by team or domain tier so a single noisy namespace doesn't block reconciliation for others; use `AllowedRoutes` namespace selectors to maintain security boundaries.
- **Hostname collision monitoring:** At scale, accidental hostname conflicts surface more frequently; implement an admission webhook or policy (e.g., Kyverno) that rejects an HTTPRoute whose hostname is already claimed in a `Accepted: True` route in another namespace.
- Benchmark your chosen controller at 2–3× projected scale before go-live; published conformance tests do not cover performance characteristics.


---

## 🗓️ Added 2026-11-11 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-11 21:44 -->

### Q: How does Gateway API's `HTTPRoute` `timeouts` field interact with backend-level `BackendLBPolicy` or infrastructure timeouts, and what happens when multiple timeout boundaries conflict?

**Model Answer:**

`HTTPRoute` `timeouts` (request and backendRequest) are enforced at the data-plane proxy level and control how long the proxy waits for a complete request and a backend response respectively. These are independent of OS-level TCP keepalive or infrastructure LB idle timeouts (e.g., AWS NLB default 350 s, GCP LB 600 s). Conflicts produce the **minimum effective timeout** because whichever boundary fires first wins—a common trap is setting `backendRequest: 30s` in HTTPRoute while the upstream infra LB has a 20 s idle timeout, so users see unexpected 504s that look like backend failures but are actually infra cuts. When `BackendLBPolicy` or vendor extensions add their own connection-pool or read timeouts, the effective timeout for a request is `min(httpRoute.timeouts.backendRequest, backendLBPolicy.connectionTimeout, infraLBIdleTimeout)`. Debugging steps: compare the precise failure timestamp against each timeout value, check for `504` vs `499` (client abort) status codes, and use access logs with upstream response time fields. Best practice is to document and align all three layers—HTTPRoute, vendor policy, and cloud LB—in a runbook, enforcing them via policy hierarchy so application teams cannot accidentally set values exceeding the infra ceiling.

---

### Q: What is `ReferenceGrant` in Gateway API, why was it introduced, and what security model does it enforce?

**Model Answer:**

`ReferenceGrant` is a Gateway API resource that explicitly permits cross-namespace references—for example, an `HTTPRoute` in namespace `team-a` referencing a `Service` or `Secret` in namespace `platform`. Before it existed, any route could reference resources in any namespace if the RBAC on the route object itself allowed it, creating a confused-deputy risk. The model works by requiring the **owner of the target namespace** to create a `ReferenceGrant` that names the allowed source kind, source namespace, and target resource kind (and optionally name). Without a matching `ReferenceGrant`, the controller must set the route condition to `ResolvedRefs: False` with reason `RefNotPermitted` and treat the backend as unavailable. This enforces a **bilateral consent** model: the route author and the target namespace owner both must agree. Operationally, a common failure is a platform team rotating a TLS `Secret` into a new namespace without updating `ReferenceGrant`, silently breaking certificate resolution. Audit `ReferenceGrant` objects as part of your security review; they are namespace-scoped and should follow least-privilege—grant by specific resource name rather than wildcard where possible.

---

### Q: How do you design a Gateway API architecture for a cluster shared by hundreds of teams where each team needs isolated ingress, independent upgrade cadence, and cost attribution per team?

**Model Answer:**

- **GatewayClass-per-tier:** Define distinct GatewayClasses (e.g., `standard`, `premium`, `internal`) owned by the platform team; teams select the class appropriate for their SLA, enabling independent controller versions per class.
- **Dedicated Gateway-per-team vs. shared Gateway:** For strict isolation and cost attribution, provision a `Gateway` per team (or per business unit) in a platform-managed namespace; the cloud LB resource created maps 1:1 to a billable object you can tag with team metadata via the `Infrastructure` field.
- **Namespace-scoped HTTPRoutes with AllowedRoutes:** Configure each `Gateway` listener with `namespaces.from: Selector` using a label matching the owning team's namespaces, preventing other teams from attaching routes.
- **Cost attribution:** Use `Infrastructure.labels/annotations` on the `Gateway` to propagate cloud provider tags (AWS cost allocation tags, GCP labels) so finance dashboards can aggregate by team.
- **Self-service with guardrails:** Expose Gateway provisioning via an internal platform API or a Helm chart that stamps `ReferenceGrant`, `Gateway`, and baseline `HTTPRoute` templates; keep raw `GatewayClass` creation restricted to platform RBAC.
- **Upgrade cadence:** Each `GatewayClass` controller can be upgraded independently via separate Deployments; teams opt into a new class when ready, allowing a controlled migration path without forcing simultaneous upgrades.
- **Pitfall:** Hundreds of Gateways means hundreds of cloud LBs—cost can spiral; evaluate whether a shared Gateway with strong `AllowedRoutes` namespace isolation meets the security requirement before defaulting to dedicated LBs.

---

### Q: A security audit flags that your Ingress controller is exposing internal Kubernetes API server metadata through response headers (e.g., `Server: nginx/1.x`, `X-Powered-By`). How do you systematically identify and suppress information-disclosure headers at the Gateway layer, and how do you prevent regression?

**Model Answer:**

First, enumerate all headers returned by the data plane using `curl -I` and a tool like `nuclei` or `nikto` against representative routes; catalogue both upstream-injected headers (from app backends) and proxy-injected headers (from the controller itself). For **controller-injected headers** (e.g., `Server`, `X-Powered-By`), suppress them at the controller configuration level—NGINX Ingress uses `server-tokens: "false"` and `hide-headers` in the ConfigMap; Envoy-based controllers use `suppress_envoy_headers` or a Lua/WASM filter. For **backend-injected headers**, use `HTTPRoute` response header modifiers (`ResponseHeaderModifier` filter with `remove`) to strip them before they reach the client. Apply this as a **platform-level policy** using a `Gateway`-scoped filter or a shared `HTTPRoute` parent so individual teams cannot accidentally re-expose them. To prevent regression: add a step in your CI pipeline (or a dedicated conformance test suite) that sends a request through a staging Gateway and asserts the absence of flagged headers using `pytest`/`k6`/`chainsaw`; fail the pipeline if any flagged header is present. Also configure OPA/Kyverno policies to reject `HTTPRoute` resources that explicitly add headers on the blocklist. Document the approved header policy in your platform runbook and review it during quarterly security audits.


---

## 🗓️ Added 2026-11-12 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-12 21:43 -->

### Q: How do you implement cross-cluster or multi-cluster traffic routing with Gateway API, and what are the current standardization gaps?

**Model Answer:**

Gateway API itself is single-cluster scoped—a `Gateway` and its `HTTPRoute` resources live in one cluster and reference backends via `Service` objects in that same cluster. Multi-cluster routing today is achieved through several patterns:

- **External DNS + multiple Gateways**: each cluster exposes its own Gateway; a global load balancer (e.g., AWS Global Accelerator, GCP GCLB) distributes across cluster IPs, with external-dns syncing hostnames.
- **`ServiceImport` / MCS API**: the [Kubernetes Multi-Cluster Services API](https://github.com/kubernetes-sigs/mcs-api) introduces `ServiceImport` as a backend target; some Gateway API implementations (e.g., GKE Gateway) allow `backendRef` to point at a `ServiceImport`, enabling cross-cluster weighted routing natively.
- **Service mesh federation**: GAMMA-aware meshes (Istio, Linkerd) can federate services and then expose them through a Gateway in a hub cluster.

**Current standardization gaps**: `ServiceImport` integration is not in the core Gateway API spec and varies by implementation. There is no standard resource for expressing cluster-level health, failover policies, or geo-affinity. When evaluating implementations, check whether multi-cluster `backendRef` support is conformance-tested or vendor-specific, and design failure modes (split-brain, stale `ServiceImport`) explicitly into your runbooks.

---

### Q: What is the purpose of the `Gateway` `infrastructure.parametersRef` field (or `GatewayClass` `parametersRef`), and how do the two differ in scope and use?

**Model Answer:**

- **`GatewayClass.spec.parametersRef`** points to a cluster-scoped (or namespaced) configuration object—often a vendor CRD—that sets *class-wide* defaults for every `Gateway` instantiated from that class (e.g., default CPU limits for the data plane, logging configuration, cloud load-balancer tier).
- **`Gateway.spec.infrastructure.parametersRef`** (introduced in Gateway API v1.1 as part of the Infrastructure API) overrides or supplements those defaults for a *specific* `Gateway` instance, allowing per-Gateway customization (e.g., a larger instance size for a high-traffic gateway) without creating a whole new `GatewayClass`.

The layering is intentional: platform teams set safe, secure defaults at the `GatewayClass` level and may choose to allow or disallow per-`Gateway` overrides via RBAC on the referenced parameter resource. A common pitfall is granting application teams write access to the parameter CRD, which can bypass cost controls or security baselines—always use admission webhooks or policy engines (OPA/Kyverno) to validate parameter values regardless of which level they are set.

---

### Q: Describe a production incident where an Ingress or Gateway controller upgrade caused a routing regression, and walk through how you would detect, mitigate, and prevent it.

**Model Answer (behavioral + technical):**

**Detection**: Routing regressions after controller upgrades typically surface as elevated 404/502 rates on specific paths, changed header behavior, or broken regex matches. A good detection posture includes:
- Synthetic monitors (e.g., Blackbox Exporter probes) covering critical routes, running continuously.
- Pre/post upgrade comparison of controller logs and status conditions on `HTTPRoute`/`Ingress` objects.
- Alerting on `RouteAccepted` and `ResolvedRefs` condition flips.

**Mitigation**: Roll back the controller Deployment to the previous image (`kubectl rollout undo`); because `HTTPRoute`/`Ingress` resources are declarative, traffic typically recovers as soon as the old controller pod reconciles. If rollback is not possible, patch the affected route to use a known-good configuration or failover to a secondary controller.

**Prevention**:
- Run the controller upgrade in a staging cluster with production-representative routes and execute the Gateway API conformance test suite before promoting.
- Use a canary deployment strategy for the controller itself: deploy the new version as a second Deployment watching a separate `GatewayClass`, migrate one non-critical `Gateway` to it, validate, then shift remaining gateways.
- Pin controller versions in GitOps manifests and require a PR + CI gate that runs conformance tests before merging version bumps.
- Review the controller's changelog for any breaking changes to `ImplementationSpecific` behaviors or deprecated annotations.

---

### Q: How does Gateway API's `HTTPRoute` `filters` field differ between `rule`-level filters and `backendRef`-level filters, and what mistakes do engineers commonly make when combining them?

**Model Answer:**

Gateway API allows filters at two scopes within an `HTTPRoute` rule:

- **Rule-level filters** (`spec.rules[].filters`) apply to *all* requests that match the rule, regardless of which backend they are forwarded to. Typical use cases: request header modification, URL rewriting, redirects, and request mirroring.
- **BackendRef-level filters** (`spec.rules[].backendRefs[].filters`) apply only to traffic destined for that *specific backend*, after the rule matches and backend selection occurs. Useful for backend-specific header injection (e.g., adding a `X-Backend-Version` header only when routing to the canary).

**Common mistakes**:
1. **Applying a `URLRewrite` at the rule level and also at the backendRef level**: the spec does not define a clear merge order for conflicting rewrites, and many implementations simply reject this or apply only one—behavior is implementation-defined.
2. **Placing a `RequestRedirect` filter at the rule level alongside a `backendRef`**: a redirect terminates forwarding, so the backend is never reached. Some engineers add both expecting a conditional redirect, which is not how the model works.
3. **Assuming backendRef filters are supported by all implementations**: backendRef-scoped filters are a relatively new addition and conformance support varies; always check the implementation's conformance report before relying on them in production.
4. **Ordering assumptions**: rule-level filters are applied before backendRef filters, but engineers sometimes write header mutation at both levels and are surprised by duplicate or overwritten header values.


---

## 🗓️ Added 2026-11-13 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-13 21:11 -->

### Q: How does Gateway API's `HTTPRoute` `parentRef` hostname binding interact with wildcard listener hostnames on a Gateway, and what are the precedence and security implications?

A Gateway listener may specify a wildcard hostname (e.g., `*.example.com`), and an HTTPRoute's `parentRef` may further restrict binding to a specific hostname. The effective hostname set is the **intersection** of listener and route hostnames; a route claiming `api.example.com` under a `*.example.com` listener is valid, but a route claiming `other.io` is rejected. More-specific hostnames take precedence over wildcards during request matching, so `api.example.com` wins over `*.example.com` for exact matches. Security-wise, this means a tenant can only "narrow" the hostname space the listener exposes—they cannot expand beyond what the Gateway owner granted. A misconfiguration risk arises when a listener has an empty hostname (matches all), inadvertently permitting any HTTPRoute in an allowed namespace to claim arbitrary hostnames; platform teams should always set explicit hostnames on listeners in multi-tenant clusters. Conformance requires controllers to surface `Accepted: False / HostnameConflict` when intersection is empty, so checking route status is the first debug step.

---

### Q: What is `HTTPRoute` backend weight normalization, and what happens when all backend weights are set to zero?

Weights in an HTTPRoute `backendRef` are relative, not percentage-based; the controller normalizes them by summing all weights in a rule and distributing traffic proportionally. For example, weights of 1 and 3 yield a 25%/75% split regardless of their absolute values. When **all** backends in a rule have `weight: 0`, the specified behavior in the Gateway API spec is to return a `500` to the client (effectively dropping all traffic for that rule), because there is no valid destination. This is a common foot-gun during canary cleanup when engineers zero-out the old backend but forget to remove it. Best practice is to remove zero-weight backendRefs entirely rather than leaving them in place, and to validate route configs in CI using `kubectl apply --dry-run=server` or policy tooling like OPA/Kyverno. Controllers must reflect this via a degraded or warning condition on the route status.

---

### Q: How do you handle Ingress or HTTPRoute changes that must be coordinated with DNS TTL expiration to avoid user-facing downtime during a hostname migration?

Hostname migrations require treating DNS TTL as a hard constraint on the switchover timeline. The recommended sequence is: (1) lower the DNS TTL (e.g., to 60 s) well before the migration window; (2) stand up the new Ingress/HTTPRoute and backend in parallel, verify health; (3) update the DNS record to point to the new address and wait at least one full old-TTL period before tearing down the original path; (4) restore DNS TTL afterward. In Gateway API terms, if the hostname moves between Gateway classes or controllers, two separate Gateways with two separate IPs must coexist during the TTL drain window, since a single HTTPRoute cannot simultaneously bind to two Gateways with different addresses. Additional risks include TLS certificate provisioning lag (cert-manager must issue before DNS flips) and external-dns reconcile delay if automation manages the record. A behavioral test using `curl --resolve` against both old and new endpoints lets you validate the new path without touching DNS. Post-migration, monitor 4xx/5xx rates and DNS query logs for the old address to confirm client cutover is complete.

---

### Q: Describe a situation where you would choose to keep multiple Ingress controllers running in the same cluster rather than consolidating to one, and what operational guardrails are necessary.

Multiple controllers are justified when different traffic classes have genuinely incompatible requirements—for example, an NGINX controller optimized for HTTP/1.1 workloads alongside a Envoy-based controller for gRPC and HTTP/2, or a PCI-scoped controller running in a hardened namespace with strict audit logging separate from general-purpose traffic. Another driver is organizational: different business units may have SLA or change-management policies that make a shared controller a governance problem. Operationally, the critical guardrail is **IngressClass isolation**—each controller must watch only its own `IngressClassName` (or `GatewayClass`), and a default class must be explicitly designated or left unset to prevent wild-card adoption of unclassified resources. Network policies and RBAC should restrict each controller's service account to the namespaces it owns. Cost and complexity grow with each additional controller (separate node pools, IP allocations, certificate stores, upgrade schedules), so the decision should be revisited annually. In Gateway API the model is cleaner because GatewayClass is first-class, but you still need to audit that no two controllers share a `controllerName` string, which causes split-brain reconciliation.


---

## 🗓️ Added 2026-11-14 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-14 19:42 -->

### Q: How does Gateway API's `HTTPRoute` interact with the `Accepted` and `ResolvedRefs` condition types, and what does each tell you during troubleshooting?

`Accepted` indicates whether the Gateway controller has accepted the HTTPRoute and bound it to a listener—it fails when hostname conflicts, `AllowedRoutes` restrictions, or `parentRef` mismatches occur. `ResolvedRefs` indicates whether all referenced backends, filters, and extension resources (Services, BackendTLSPolicies, ExtensionRefs) could be resolved and are reachable. These are distinct conditions: a route can be `Accepted: True` but `ResolvedRefs: False` if a backend Service doesn't exist, meaning traffic is accepted at the listener but will 503 at the backend. During troubleshooting, always inspect both conditions and their `reason` fields (e.g., `BackendNotFound`, `RefNotPermitted`, `HostnameConflict`) for precise root-cause information. `kubectl get httproute -o yaml` and controller logs should be checked together since the status is written by the controller, which may lag behind spec changes. A common trap is assuming a route is fully functional because `Accepted` is true—`ResolvedRefs` must also be `True` with reason `ResolvedRefs` for end-to-end traffic to flow.

---

### Q: What is the difference between deploying an Ingress controller as a `DaemonSet` versus a `Deployment`, and what Gateway API or traffic-routing behaviors change as a result?

A `DaemonSet` runs one controller pod per node, providing predictable per-node capacity and direct traffic ingestion without inter-node hops when `hostPort` or `hostNetwork` is used—beneficial for latency-sensitive or high-throughput workloads. A `Deployment` with an HPA is more flexible for scaling independently of node count but typically sits behind a cloud LoadBalancer Service, adding a hop. For Gateway API, the `Gateway` object's `addresses` and the provisioned LoadBalancer IP don't change based on this choice, but health check behavior and connection draining differ: DaemonSet rolling updates drain one node at a time, while Deployment rollouts use pod-level `terminationGracePeriodSeconds`. In a DaemonSet topology, `externalTrafficPolicy: Local` on the LoadBalancer Service preserves client IPs and avoids SNAT but requires the LB to distribute only to nodes running the controller pod. Failure modes differ too—a DaemonSet bug causes simultaneous degradation across all nodes, whereas a Deployment rolling update can be paused. The choice should be driven by traffic patterns, IP-preservation requirements, and operational blast-radius tolerance.

---

### Q: A team has an HTTPRoute that worked correctly with one Gateway API implementation but fails silently after migrating to a different controller. How do you systematically diagnose and resolve implementation portability issues?

Start by comparing the `SupportedFeatures` list in the new GatewayClass's conformance documentation or status against the features used in the HTTPRoute—extensions like `URLRewrite`, `RegularExpression` path matches, and `ExtensionRef` filters are Extended or Implementation-Specific and not universally supported. Inspect the HTTPRoute's status conditions for `Accepted: False` or `ResolvedRefs: False` with reason fields; controllers often surface unsupported features as `UnsupportedValue` or `InvalidRouteKind`. Check controller logs for feature-gating messages, as some implementations silently drop unsupported filter types rather than rejecting the route. Cross-reference the official Gateway API conformance test results for both implementations to identify specific feature gaps. Mitigation options include replacing unsupported filters with equivalent annotations or CRDs provided by the new implementation, or refactoring routes to use only Core-conformance features. Document the portability gap as a risk if the team relies on Extended features and ensure CI runs conformance tests against the new controller before promoting to production.

---

### Q: How do you manage and rotate TLS certificates for Gateway listeners at scale across hundreds of Gateways or namespaces, and what failure modes must you plan for?

At scale, use cert-manager with `Certificate` resources or a Vault PKI secrets engine integrated via the cert-manager Vault issuer, with `Gateway` or `Listener` annotations/`SecretObjectReference` pointing to auto-renewed Secrets. cert-manager's `gateway` experimental integration can watch `Gateway` TLS configuration and automatically create `Certificate` objects, reducing manual toil. Critical failure modes include: certificate renewal racing with Secret propagation (the controller may serve the old cert briefly during rotation, so ensure `renewBefore` gives adequate lead time), Secret deletion while a Gateway listener still references it (causing TLS handshake failures with no visible 5xx in access logs—only in TLS error counters), and cross-namespace Secret references requiring `ReferenceGrant` objects that must themselves be lifecycle-managed. Use `kubectl get certificaterequests` and cert-manager's `ReadyToExpire` metric to build alerting well before expiry. For hundreds of namespaces, enforce a policy via OPA/Kyverno that every Gateway TLS listener must reference a cert-manager-managed Secret, preventing manually managed certificates that expire without warning. Test rotation in staging by artificially shortening `duration` and observing zero-downtime renewal end-to-end.


---

## 🗓️ Added 2026-11-15 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-15 20:08 -->

### Q: How does Gateway API's `HTTPRoute` handle header-based and query-parameter-based routing, and what precedence rules apply when both are present in the same rule alongside path matches?

**Model Answer:**

`HTTPRoute` rules support three match types within a single `matches` entry: `path`, `headers`, and `queryParams`. All specified match criteria within one `matches` object are **AND-ed** together — a request must satisfy every condition to match that rule. Multiple `matches` entries within the same rule are **OR-ed**.

**Precedence when multiple rules could match:**
- Gateway API specifies that the most specific match wins, evaluated in this order: path match type/length first (Exact > longest PathPrefix > RegularExpression), then header match count, then query parameter match count.
- If two rules are equally specific, the one appearing **earlier** in the `rules` list takes priority (implementation MUST respect this order per the spec).

**Common production pitfalls:**
- Teams assume query-param matches add specificity over a sibling rule with no query-param match, but a longer path prefix in the sibling will still win.
- Header matches on `Host` are redundant with the route's `hostnames` field and can produce unexpected behavior with some implementations.
- `RegularExpression` path matches are intentionally ranked lowest among path match types to encourage explicit routing.

**Debugging tip:** Use the `RouteParentStatus` conditions and implementation-specific logs to confirm which rule is actually selected; Gateway API does not surface "rule selected" in a standard status field.

---

### Q: What are the differences between Gateway API's `TCPRoute`, `TLSRoute`, and `UDPRoute` resources, and when would you choose each over an `HTTPRoute` with TLS termination?

**Model Answer:**

| Resource | Layer | TLS handling | Typical use case |
|---|---|---|---|
| `TCPRoute` | L4 | None (raw TCP) | Databases, LDAP, proprietary protocols |
| `TLSRoute` | L4 | Passthrough (SNI-based) | mTLS end-to-end, opaque TLS streams |
| `UDPRoute` | L4 | None | DNS, QUIC (before HTTP/3 abstraction), game servers |
| `HTTPRoute` + termination | L7 | Terminated at Gateway | Web traffic needing header inspection or rewriting |

**Key design trade-offs:**
- `TLSRoute` lets the Gateway use SNI to route without decrypting, preserving end-to-end encryption but losing the ability to inspect or modify HTTP headers.
- `TCPRoute` is purely connection-based; the Gateway can't distinguish between tenants sharing the same port unless each gets a dedicated listener port.
- `UDPRoute` support is the least mature across implementations and often requires explicit experimental feature gates.
- Choose `HTTPRoute` with TLS termination whenever you need WAF, header routing, or observability at the HTTP level; choose `TLSRoute` when regulatory or security requirements prohibit termination at the edge.

**Operational note:** Mixing `TCPRoute`/`TLSRoute` with `HTTPRoute` on the same Gateway requires separate listeners with distinct `protocol` values (`TCP`, `TLS`, `HTTPS`) — a common misconfiguration is reusing the same port with different protocol values, which the controller will reject via listener conflict conditions.

---

### Q: A team reports that an `HTTPRoute` with a `RequestMirror` filter is causing unexpected load on a shadow backend in production. How does request mirroring work in Gateway API, and what operational guardrails should you put in place?

**Model Answer:**

`RequestMirror` is a Gateway API filter that sends a **copy** of each matched request to a secondary backend while still returning the response from the **primary** backend to the client. The mirror is fire-and-forget: the primary response is never delayed waiting for the mirror backend, and mirror responses are silently discarded.

**Why unexpected load occurs:**
- Mirroring is a 1:1 copy by default — 100% of matching traffic hits the shadow backend at full request rate.
- If the `HTTPRoute` rule has no path or header match constraints, every request to that hostname is mirrored.
- Some implementations buffer the full request body before mirroring, which amplifies memory pressure under large payloads.

**Operational guardrails:**
1. **Scope the mirror rule tightly** — use header or path matches to limit mirroring to a subset of traffic (e.g., a sampled `X-Mirror: true` header added upstream).
2. **Right-size the shadow backend** — it must handle the same RPS as production for the matched scope; use HPA with a conservative buffer.
3. **Monitor shadow backend independently** — set up separate dashboards/alerts so shadow saturation doesn't get conflated with production incidents.
4. **Set resource quotas** on the shadow namespace to prevent runaway cost.
5. **Time-box mirror configurations** — treat `RequestMirror` filters as temporary (use GitOps TTL annotations or automated PR expiry).

**Interviewer signal:** Candidates should recognize that `RequestMirror` percentage-based sampling (a proposed extension in some implementations) is not in the core spec and requires vendor-specific annotation or `ExtensionRef`.

---

### Q: How would you approach migrating a large fleet of Kubernetes `Ingress` resources to Gateway API `HTTPRoute` resources incrementally, and what rollback strategy would you implement?

**Model Answer:**

**Migration strategy — phased approach:**

1. **Inventory and classify** — Script a scan of all `Ingress` resources to categorize by: annotations used (rewrite, auth, rate-limit), TLS config, path types, and namespace ownership. Annotations are the primary risk surface since they have no direct Gateway API equivalent and require policy attachment objects.

2. **Deploy Gateway API CRDs and a compatible controller** in parallel with the existing Ingress controller (many controllers support both simultaneously, e.g., Envoy Gateway, Istio).

3. **Translate in shadow mode** — Use tooling like `ingress2gateway` (sig-network project) to generate draft `Gateway` + `HTTPRoute` YAML. Review each output for annotation-to-policy mapping gaps.

4. **Canary per-namespace** — Stand up a new `Gateway` with a test hostname (e.g., `team-a-gw.internal`), migrate one team's routes, validate with synthetic traffic, then cut DNS over with a low TTL.

5. **Parallel-run with traffic splitting** — Where supported, use weighted DNS (Route53/Cloud DNS) to send a percentage of real traffic to the new Gateway while keeping the Ingress controller live.

6. **Decommission** — Once all namespaces are migrated and stable for a soak period, remove old `Ingress` objects and eventually the Ingress controller.

**Rollback strategy:**
- Keep original `Ingress` objects in Git (don't delete until full cutover confirmation).
- Maintain the Ingress controller running throughout migration; rollback = revert DNS record, zero-downtime because old controller never stopped serving.
- Use feature flags in the GitOps pipeline to toggle between Ingress and HTTPRoute manifests per namespace.

**Key risk:** Custom annotations that map to `ExtensionRef` or vendor `Policy` objects have no guaranteed equivalent — these require manual re-implementation and are the most common blockers in real migrations.


---

## 🗓️ Added 2026-11-16 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-16 23:39 -->

### Q: How does Gateway API's `HTTPRoute` `URLRewrite` filter interact with `PathPrefix` matches, and what subtle rewriting bugs arise when strip-prefix logic is applied to nested paths?

When a `URLRewrite` filter uses `replacePrefixMatch`, the controller strips the matched prefix and substitutes the configured replacement, so a request to `/api/v1/users` with a match prefix `/api/v1` and replacement `/` becomes `/users`. The most common bug is a double-slash: if the replacement ends with `/` and the remaining path starts with `/`, many implementations produce `//users`, which backends may reject or misroute. A second pitfall is that `replacePrefixMatch` is only valid when the rule's path match type is `PathPrefix`; pairing it with `Exact` or `RegularExpression` is a spec violation that some controllers silently ignore and others reject entirely. Ordering matters too: if multiple rules share overlapping prefixes, the most-specific match wins, but after rewriting, the backend receives a path that may no longer be meaningful without careful coordination. Always validate rewritten paths end-to-end with synthetic traffic, check for double-slash normalization in your controller's release notes, and add integration tests that assert the exact `X-Forwarded-Prefix` or similar header the backend receives.

---

### Q: What is the difference between `GatewayClass` status conditions `Accepted` and `SupportedVersion`, and how do you operationally monitor GatewayClass health in a production cluster?

`Accepted` indicates the controller has claimed the `GatewayClass` and considers its configuration valid; it becomes `False` if the `controllerName` doesn't match any running controller or if `parametersRef` points to an invalid or inaccessible object. `SupportedVersion` (added in Gateway API v1.1) signals whether the installed CRD bundle version is compatible with the controller's supported API version range, allowing controllers to flag version skew before it causes silent misbehavior. Operationally, you should alert on `Accepted=False` and `SupportedVersion=False` using a Prometheus rule against the `gatewayapi_gatewayclass_status` metric exposed by most controllers, or via a `kubectl` watch in your CI pipeline. During upgrades, check `SupportedVersion` before and after bumping CRDs to catch cases where the controller binary lags behind the installed CRD schema. Document a runbook that maps each condition combination to a remediation path, since a `GatewayClass` that is `Accepted=True` but `SupportedVersion=False` may appear healthy while silently ignoring new fields.

---

### Q: A platform team needs to expose WebSocket and long-lived HTTP/2 streaming APIs through the same Gateway listener as standard REST APIs. What Gateway API or Ingress configuration concerns apply, and what failure modes are unique to persistent connections?

WebSocket and HTTP/2 server-push or streaming connections are persistent, so the Gateway or Ingress controller must not close idle connections before the application timeout; configure `proxy_read_timeout` (NGINX) or the equivalent backend protocol timeout to exceed the application's longest expected stream lifetime. For WebSocket, the upgrade handshake (`Connection: Upgrade`, `Upgrade: websocket`) must be preserved; many controllers handle this automatically for HTTP/1.1 but require explicit annotation or policy in Gateway API (e.g., `BackendProtocol` hints). HTTP/2 streaming through a Gateway that terminates TLS and re-originates HTTP/1.1 to the backend silently degrades streaming to half-duplex; ensure the Gateway supports h2 or gRPC backend protocols if full-duplex is required. Load balancing is a concern: a least-connections or IP-hash strategy is preferable over round-robin for long-lived connections to avoid backend imbalance as new short-lived requests continuously route to a single pod. Pod disruptions during rolling deployments must drain persistent connections gracefully using `preStop` hooks and `terminationGracePeriodSeconds` tuned to your longest expected stream duration; Ingress-level connection draining alone is insufficient because the controller may drain its side while the backend pod disappears mid-stream.

---

### Q: How do you evaluate and choose between multiple actively maintained Gateway API implementations (e.g., Envoy Gateway, Istio, Cilium, Contour) for a new cluster, and what technical criteria are most decisive?

Start with **conformance coverage**: run the official Gateway API conformance test suite against each candidate and compare which profiles (`HTTPRoute`, `TLSRoute`, `GRPCRoute`, extended features) each passes; a controller that fails core conformance tests will cause subtle production bugs as you use more API surface. Evaluate **data-plane architecture**—sidecar-less (Cilium eBPF, Envoy Gateway standalone) versus service-mesh-integrated (Istio)—against your latency budget, because a full sidecar mesh adds per-hop overhead that matters for high-throughput services. Check **policy extension model**: does the implementation use `ExtensionRef` filters, proprietary CRDs, or proper `PolicyAttachment`? Proprietary extensions create lock-in that negates the portability benefit of Gateway API. Assess **operational maturity**: multi-tenancy support (RBAC on `Gateway` objects), observability out of the box (Prometheus metrics, tracing integration), and upgrade safety (CRD migration tooling). Consider **organizational fit**: if your platform team already operates Istio for mTLS mesh policies, adding a second data plane (e.g., Envoy Gateway) doubles operational complexity without clear benefit. Finally, run a **load test** against your P99 latency and connections-per-second targets because data-plane performance varies significantly between eBPF-native and userspace proxy approaches at high concurrency.


---

## 🗓️ Added 2026-11-17 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-17 22:47 -->

### Q: How does Gateway API's `HTTPRoute` `ResponseHeaderModifier` filter differ from `RequestHeaderModifier`, and what security or correctness pitfalls arise when using both on the same route?

`RequestHeaderModifier` mutates headers on the upstream request (Gateway → backend), while `ResponseHeaderModifier` mutates headers on the downstream response (backend → client). Both support `add`, `set`, and `remove` operations, but they operate at different points in the proxying pipeline and have distinct security implications. A common pitfall is accidentally exposing internal headers (e.g., `X-Internal-User-Id` set by the backend) downstream, or stripping security headers like `Strict-Transport-Security` added by the backend before they reach the client. When both filters exist on the same rule, the implementation applies them independently—there is no merging or conflict resolution between request-side and response-side mutations, but confusion arises when developers use `RequestHeaderModifier` expecting it to affect what the client sees. Response header modification cannot be done at the `backendRef` level in the current spec (only at rule level), so a route serving multiple backends cannot add per-backend response headers without splitting into separate rules. Always audit `ResponseHeaderModifier` usage in security reviews to ensure CORS, CSP, and cache-control headers are not being unintentionally removed or overwritten by route-level filters.

---

### Q: What happens to in-flight requests when an `HTTPRoute` rule is updated or deleted, and how do Gateway API implementations typically handle this at the data-plane level?

The Gateway API spec does not mandate any specific in-flight request protection during rule updates; behavior is entirely implementation-defined. Most mature implementations (Envoy-based, NGINX-based) perform atomic config reloads or use xDS incremental updates so that existing connections are drained on the old configuration while new connections use the updated routing rules. The key risk is a brief window during reload where a request arrives after the old rule is removed but before the new one is active—implementations using full reload (e.g., NGINX without `lua-resty` dynamic reconfiguration) are more vulnerable to this than xDS-based systems. For `HTTPRoute` deletions, the Gateway controller should update status and stop forwarding, but active TCP connections held by HTTP/2 or WebSocket clients may persist until the connection is closed by either side. To minimize exposure, prefer implementations with hot-reload or dynamic reconfiguration capabilities, use readiness probes on backends to drain gracefully, and sequence route deletions after traffic has shifted away using weighted backend updates. Monitoring 5xx spikes in the seconds following any `HTTPRoute` apply is the primary observability signal for catching reload-related drops.

---

### Q: A team has configured an `HTTPRoute` with both a `RequestMirror` and a `URLRewrite` filter on the same rule. Describe the order of filter execution and what the mirrored request looks like.

The Gateway API specification defines a deterministic filter execution order within a rule: `RequestRedirect` or `URLRewrite` runs before `RequestMirror`, meaning the mirror receives the *already-rewritten* request, not the original one. This is frequently surprising to teams who expect the shadow backend to see the unmodified upstream request for debugging or analytics purposes. If the `URLRewrite` changes the path from `/v1/orders` to `/orders`, the mirrored copy sent to the shadow service will also carry `/orders`. Header modifiers applied before the mirror filter similarly affect the mirrored copy. If you need the mirror to receive the original request for traffic capture or diff testing, the `URLRewrite` must be moved to a separate `backendRef`-level filter (where supported) or the route must be split into two rules with distinct matches. Always verify this behavior against your specific implementation's documentation, as some controllers deviate from the spec ordering. Document filter ordering explicitly in your platform runbooks to avoid silent analytics corruption.

---

### Q: How do you handle the scenario where a Gateway listener is configured for HTTP (port 80) and you want to enforce an HTTP→HTTPS redirect for all routes without requiring each application team to configure it themselves?

The correct platform-level approach is to configure a dedicated HTTP listener on port 80 with an `HTTPRoute` owned by the platform team that uses a `RequestRedirect` filter with `statusCode: 301` and `scheme: https`, matching all paths (`/`) with a `PathPrefix` match. Because this route is owned by the platform namespace and attached to the shared Gateway, application teams do not need to manage it. The `AllowedRoutes` on the HTTP listener should be restricted to the platform namespace only (`namespaces.from: Same` or a labeled selector), preventing application teams from accidentally attaching HTTP routes that bypass the redirect. A common mistake is attaching application `HTTPRoutes` directly to the HTTP listener instead of only the HTTPS listener, which silently serves unencrypted traffic. On the HTTPS listener, `AllowedRoutes` can be opened to tenant namespaces with appropriate `ReferenceGrant` controls. This pattern centralizes the redirect policy, satisfies security audits without per-team compliance burden, and is compatible with HSTS headers added at the HTTPS listener level via a `ResponseHeaderModifier` on a catch-all platform route.


---

## 🗓️ Added 2026-11-18 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-18 22:29 -->

### Q: How do you implement sticky sessions (session affinity) at the Gateway/Ingress layer, and what are the trade-offs between cookie-based and IP-hash approaches in a Kubernetes context?

**Model Answer:**

Sticky sessions can be implemented at two layers: the kube-proxy Service level (only supports `ClientIP` affinity, which breaks behind NAT/proxies) or at the Ingress/Gateway controller level where more sophisticated strategies are available.

- **Cookie-based affinity** (e.g., NGINX `nginx.ingress.kubernetes.io/affinity: cookie`) inserts a cookie encoding the upstream pod; it survives load balancer IP changes, works through NAT, and is the preferred approach for HTTP workloads.
- **IP-hash** is unreliable in Kubernetes because clients share egress IPs through corporate proxies or cloud NATs, leading to severe hot spots; avoid it for public-facing traffic.
- **Gateway API** does not natively specify session affinity in core `HTTPRoute`; implementations expose it via vendor `Policy` CRDs or `BackendLBPolicy` extensions — meaning portability is currently limited.
- **Trade-offs:** Sticky sessions undermine Kubernetes' horizontal scaling benefits, complicate rolling deployments (old pods must drain stickied sessions), and can mask stateful design problems; prefer externalized session stores (Redis, Memcached) over gateway-level stickiness wherever possible.
- **Operational concern:** Always set a `maxAge` or `maxUnavailable` drain window so that pod termination doesn't hard-cut active sessions; pair with `preStop` hooks and `terminationGracePeriodSeconds` tuned to your session lifetime.

---

### Q: What is the difference between an Ingress `defaultBackend` and an `HTTPRoute` rule with no match conditions, and what are the security implications of each?

**Model Answer:**

An Ingress `defaultBackend` is a cluster-level (or Ingress-resource-level) catch-all: any request that matches no other Ingress rule is forwarded to this backend, regardless of the hostname or path. An `HTTPRoute` rule with no match conditions (empty `matches` list) catches all requests within the scope of that route's `parentRef` listeners, but its reach is bounded by Gateway `AllowedRoutes` namespace policy and hostname binding.

- **Scope difference:** `defaultBackend` is global to the Ingress class; an empty-match `HTTPRoute` only applies to the specific Gateway listener(s) it attaches to, making it inherently scoped and safer in multi-tenant clusters.
- **Precedence:** In `HTTPRoute`, a rule with no matches has the lowest precedence; more-specific rules in the same or higher-priority routes win. Ingress `defaultBackend` similarly loses to any matching rule but has no defined tie-breaking when multiple Ingresses omit a path match.
- **Security risk:** A misconfigured `defaultBackend` can inadvertently expose internal services to all unrouted traffic including host-header attacks. With `HTTPRoute`, an empty-match rule in a team-owned namespace cannot attract traffic from other namespaces unless the Gateway explicitly permits it via `AllowedRoutes`.
- **Best practice:** Explicitly configure a 404-returning default backend rather than routing catch-all traffic to a real service; in Gateway API, deploy a dedicated `HTTPRoute` pointing to a minimal "default-404" backend and document it as a platform-owned route.

---

### Q: A cluster operator notices that HTTPRoute status shows `Accepted: True` but end-users are receiving 503 errors for all routes on a specific Gateway. Walk through your systematic debugging process.

**Model Answer:**

`Accepted: True` on an `HTTPRoute` means the control plane accepted the configuration, but it says nothing about data-plane health — the two planes can diverge. My debugging process:

1. **Check `ResolvedRefs` condition** on the HTTPRoute: a `False` status here indicates the backend Service or Secret referenced doesn't exist or is in a namespace not covered by a `ReferenceGrant` — the route is accepted but unresolvable.
2. **Inspect Gateway conditions:** Verify `Programmed: True` on the Gateway itself; `Programmed: False` means the data-plane (Envoy, NGINX, etc.) failed to apply configuration, often due to invalid TLS certs or listener conflicts.
3. **Check backend pod readiness:** 503s commonly come from Services with zero ready endpoints. Run `kubectl get endpoints <service>` and verify pods pass readiness probes — a misconfigured readiness probe after a rollout is a frequent culprit.
4. **Examine controller logs:** The Gateway controller (e.g., `envoy-gateway-controller`) logs translation errors that don't always surface in CRD status; look for xDS snapshot errors or rejected Envoy configs.
5. **Validate data-plane config directly:** For Envoy-based implementations, `kubectl exec` into the proxy and use `curl localhost:19000/config_dump` or `envoy admin` to inspect cluster membership and health check results.
6. **Network policy and DNS:** Confirm the Gateway pod can reach backend pods on the correct port — a `NetworkPolicy` blocking ingress from the gateway namespace is a common silent failure.
7. **Probe the Gateway pod directly:** Bypass DNS and cloud load balancer by port-forwarding to the Gateway pod and issuing a test request with the correct `Host` header; this isolates whether the issue is in the cloud LB, DNS, or the proxy itself.

---

### Q: How do you handle the operational complexity of managing HTTPRoute precedence and conflict resolution when hundreds of teams deploy routes to a shared Gateway, and what governance mechanisms prevent route conflicts at scale?

**Model Answer:**

At scale, route conflicts manifest as one team's HTTPRoute silently shadowing another's because of overlapping hostname+path combinations; Gateway API's conflict model defines a winner (oldest resource by creation timestamp for equal-specificity matches) but does not prevent the conflict from occurring.

- **Admission webhooks:** Deploy a validating webhook that checks incoming HTTPRoute hostnames and path prefixes against an in-cluster registry (or by listing existing routes) and rejects submissions that would create conflicts; this shifts conflict detection left to deploy time.
- **Hostname ownership model:** Assign hostnames to teams via a `HostnameClaim` CRD or annotation convention, enforced by the webhook; no team can claim a hostname already registered to another team — mirrors the `ReferenceGrant` philosophy of explicit cross-namespace trust.
- **Namespace-per-team with Gateway `AllowedRoutes` selectors:** Restrict each Gateway listener to routes from namespaces with a specific label (e.g., `team: payments`); this prevents teams from accidentally or maliciously routing traffic outside their domain.
- **Policy as code / GitOps review:** Require HTTPRoute changes to pass through a GitOps pipeline with an OPA/Kyverno policy gate that runs conflict-detection logic as a CI step before merge; treat route configuration as infrastructure code subject to code review.
- **Observability signals:** Instrument the Gateway controller to emit a metric or alert when it sets a `Conflicted: True` condition on any listener or route; proactively page the platform team rather than waiting for user reports.
- **Route status monitoring:** Build a periodic reconciliation job that scans all HTTPRoute statuses for non-`Accepted` or non-`ResolvedRefs` conditions and pages owning teams automatically, closing the feedback loop without manual audit.


---

## 🗓️ Added 2026-11-19 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-19 22:34 -->

### Q: How does Gateway API's `HTTPRoute` interact with Kubernetes `NetworkPolicy`, and what traffic flow assumptions can break when you introduce a Gateway controller into the data path?

**Key points an interviewer wants to hear:**

- `NetworkPolicy` operates at L3/L4 (pod IP/port), while `HTTPRoute` operates at L7; they are complementary but independently enforced by different components.
- When a Gateway controller proxies traffic, the source IP seen by backend pods is **the Gateway pod's IP**, not the original client IP. `NetworkPolicy` selectors based on `podSelector` or `namespaceSelector` must therefore allow ingress **from the Gateway controller pods**, not from arbitrary clients.
- Teams often break `NetworkPolicy` after introducing a Gateway by forgetting to add an egress rule from the Gateway pod namespace to backend pod namespaces, or by relying on a `namespaceSelector` that no longer matches.
- `ReferenceGrant` controls the Gateway API permission model across namespaces, but it does not replace `NetworkPolicy`—both must be explicitly configured for defense-in-depth.
- Transparent client IP preservation (via PROXY protocol or `externalTrafficPolicy: Local`) changes the source IP reaching backends, which can re-break `NetworkPolicy` rules and requires re-validation after any infrastructure change.
- Best practice: document and test `NetworkPolicy` rules alongside `HTTPRoute` and `ReferenceGrant` changes in the same PR/change set, and use network-policy–aware linting (e.g., `netpol-analyzer`) in CI.

---

### Q: What is the difference between a `Gateway`'s `externalTrafficPolicy: Local` and `Cluster` setting on its backing `Service`, and how does this choice affect source IP preservation, load distribution, and health check behavior?

**Key points an interviewer wants to hear:**

- `externalTrafficPolicy: Cluster` (default) SNATs traffic to a node IP before forwarding to a pod, ensuring even distribution across all nodes but losing the original client IP. `Local` skips SNAT, preserving client IP, but only forwards to pods **on the same node** as the receiving node, causing uneven distribution if Gateway pods are not uniformly spread.
- With `Local`, nodes without a Gateway pod will fail external health checks from the cloud load balancer, effectively removing them from rotation—this is desired behavior but requires understanding.
- Uneven pod distribution (e.g., during a rollout or if a node is tainted) under `Local` can cause hotspots or traffic drops if the last Gateway pod on a node is evicted.
- For accurate access logging, WAF rules, and rate limiting by real IP, `Local` (or PROXY protocol) is usually mandatory; `Cluster` makes those features unreliable.
- `PodAntiAffinity` or `topologySpreadConstraints` on the Gateway Deployment/DaemonSet should be tuned to match the chosen policy—spreading pods evenly across nodes is critical under `Local`.
- Some Gateway API implementations expose this as a first-class setting via `GatewayClass` `parametersRef`; always verify the default and codify it in your platform baseline.

---

### Q: A team reports intermittent 503 errors on routes behind a Gateway that only appear under high concurrency. Profiling shows the Gateway data plane is healthy. How do you systematically diagnose and resolve this?

**A structured diagnostic approach:**

1. **Check backend readiness vs. actual capacity**: 503s often mean the Gateway has exhausted its connection pool to backends. Inspect the Gateway's upstream connection limits (e.g., Envoy's `max_connections`, `max_pending_requests` circuit-breaker settings) against observed concurrency.
2. **Correlate with endpoint churn**: If backends are being added/removed (e.g., HPA scaling), the Gateway may briefly route to endpoints that are not yet ready or just terminated. Verify `readinessProbe` configuration and `terminationGracePeriodSeconds`.
3. **Inspect `BackendTLSPolicy` / `BackendLBPolicy` circuit-breaker thresholds**: Some Gateway API implementations apply aggressive outlier detection that ejects healthy pods under transient errors, reducing effective pool size and amplifying 503 rate.
4. **Examine retry budget interaction**: If the HTTPRoute or an attached policy enables retries, high concurrency causes retry amplification (retry storms), exhausting the connection pool faster.
5. **Check Gateway data-plane worker/thread saturation**: Even if the pod is "healthy," a single Gateway pod with insufficient CPU or worker threads can queue requests and time them out upstream.
6. **Mitigation options**: Tune circuit-breaker thresholds, increase Gateway replica count, add `podDisruptionBudget` for backend pods, implement load-shedding policies, and use `HTTPRoute` `timeouts` to fail fast rather than queue.

---

### Q: How do you reason about and enforce the boundary between "infrastructure-owned" Gateway resources and "application-owned" HTTPRoute resources using RBAC, and what gaps exist in the current Gateway API security model that you should compensate for?

**Key points an interviewer wants to hear:**

- Gateway API's ownership model maps naturally to Kubernetes RBAC: cluster-admins or a platform team own `GatewayClass` and `Gateway`; application teams own `HTTPRoute`, `GRPCRoute`, etc. in their own namespaces. Create separate `ClusterRole`/`Role` bindings that grant only namespace-scoped route resource verbs to app teams.
- `ReferenceGrant` is namespace-scoped and must be managed by the **target** namespace owner, preventing app teams from silently accessing Services in other namespaces—but platform teams must audit `ReferenceGrant` creation carefully.
- **Current gap 1**: There is no native field-level admission on HTTPRoute to prevent app teams from setting policy-conflicting fields (e.g., arbitrary header names). Compensate with `ValidatingAdmissionWebhook` or OPA/Kyverno policies that enforce organizational standards.
- **Current gap 2**: Gateway API does not natively prevent an app team from claiming a hostname already reserved for another team (hostname squatting). The controller resolves conflicts via precedence rules (oldest resource wins), but there is no proactive reservation mechanism—compensate with a webhook that checks hostname uniqueness across the cluster at admission time.
- **Current gap 3**: Policy attachment (e.g., `AuthorizationPolicy`, `RateLimitPolicy`) from platform teams can be silently overridden or rendered ineffective if app teams attach conflicting same-level policies. Use `PolicyStatus` conditions and alerting to detect unresolved policy conflicts quickly.
- Document the ownership contract in your platform developer portal and enforce it through CI linting of manifests before they reach the cluster.


---

## 🗓️ Added 2026-11-20 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-20 22:07 -->

### Q: How does Gateway API's `HTTPRoute` `ExtensionRef` filter type work, and what risks does it introduce in a multi-tenant cluster?

`ExtensionRef` allows an `HTTPRoute` rule to reference a custom, implementation-specific filter resource (e.g., a WAF policy, a custom auth object, or a transformation plugin) that extends beyond the portable core filters. The referenced object can live in the same namespace as the route, so the blast radius is naturally scoped—but it still creates a tight coupling between application-team routes and infrastructure-specific CRDs, breaking portability across Gateway implementations. In a multi-tenant cluster, the main risks are: (1) tenants can reference extension resources they don't own if RBAC on the custom resource is too permissive; (2) an invalid or missing `ExtensionRef` causes the entire rule (or the whole route, depending on the implementation) to be rejected, creating silent availability loss; (3) behavior is entirely implementation-defined, so there is no portable spec to audit. Mitigations include tightly scoped RBAC on the custom resource kinds permitted as extension targets, admission webhooks that validate references before they are persisted, and documenting clearly which extensions are "platform-approved" so tenants don't invent their own. When auditing, always check the `HTTPRoute` `ResolvedRefs` condition—implementations should surface an `InvalidFilter` reason when an `ExtensionRef` cannot be resolved.

---

### Q: What is the difference between a Gateway listener's `protocol: HTTPS` and `protocol: TLS`, and when would you use each?

`HTTPS` means the listener terminates TLS and then forwards the decrypted payload as HTTP/1.1 or HTTP/2 to backends; it enables the full suite of HTTP-layer routing (headers, paths, query params). `TLS` means the listener terminates TLS but forwards an opaque TCP byte stream, not parsed HTTP—routing is limited to SNI hostname matching and the backend receives raw TCP. Use `HTTPS` for virtually all HTTP-based workloads because it unlocks `HTTPRoute` semantics. Use `TLS` (paired with `TLSRoute`) for non-HTTP protocols that happen to be wrapped in TLS—e.g., databases, custom binary protocols, or gRPC-with-TLS where you want TCP-level routing before the application layer. A common mistake is configuring `protocol: TLS` and expecting `HTTPRoute` to attach; implementations must reject that combination because there is no HTTP parsing. Also note that `protocol: TLS` with `mode: Passthrough` does *not* terminate TLS at all—the SNI is inspected but the encrypted stream is forwarded intact, which is a third distinct mode and requires `TLSRoute` with `passthrough` semantics.

---

### Q: A team's HTTPRoute suddenly stops routing traffic after a cluster upgrade, but `kubectl get httproute` shows `Accepted: True` and `ResolvedRefs: True`. How do you systematically debug this?

`Accepted` and `ResolvedRefs` being true means the control plane accepted the config and resolved all references, but it says nothing about whether the data-plane programming succeeded. Start by checking for a `Programmed` or `Ready` condition on the `HTTPRoute` and on the parent `Gateway`—some implementations surface data-plane sync errors there. Next, inspect the Gateway controller logs for reconciliation errors that might not surface as conditions. Verify the data-plane proxy pods themselves are healthy and running the expected configuration version (e.g., `kubectl exec` into an Envoy sidecar and query `GET /config_dump`). Check whether the upgrade changed the `GatewayClass` `controllerName` or bumped the CRD version in a way that invalidated existing resources. Confirm that the `HTTPRoute`'s `parentRef` still matches a `Gateway` listener—upgrades sometimes change listener names or port numbers. Finally, generate synthetic traffic with `curl -v` targeting the Gateway IP with explicit `Host` headers to isolate whether the issue is DNS, TLS, or routing logic. The pattern to remember: control-plane "accepted" ≠ data-plane "programmed"—always trace both planes independently.

---

### Q: How do you implement and reason about request authentication (JWT validation, mTLS) at the Gateway layer versus pushing it to the application or a sidecar mesh, and what are the trade-offs?

Doing authentication at the Gateway means every request is validated before it hits any backend, which reduces attack surface, centralizes policy, and offloads crypto overhead from application pods. Gateway-level JWT validation (via an extension policy like `HTTPRoute` `ExtensionRef` or an `AuthorizationPolicy` in a mesh-aware gateway) can short-circuit unauthenticated traffic at the edge with minimal latency impact. The trade-offs are: (1) the Gateway becomes a critical policy enforcement point—misconfiguration allows all traffic through or blocks all traffic; (2) claims from a validated JWT must be forwarded as trusted headers to backends, which requires trust between the Gateway and backends (easily broken if backends are exposed through other paths); (3) for internal east-west traffic, a service mesh (GAMMA model) with per-workload mTLS is more appropriate because a north-south Gateway never sees that traffic. mTLS at the Gateway is well-suited for external clients that need mutual authentication, but it conflicts with TLS termination if backends expect plain TCP—so architecture must decide between terminate-and-re-originate (re-encrypt) versus passthrough. The recommended pattern for most platforms: JWT at the Gateway for external AuthN, mTLS at the mesh layer for internal AuthN, and an explicit policy that internal services reject requests lacking the mesh-issued certificate even if they somehow bypassed the Gateway.


---

## 🗓️ Added 2026-11-21 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-21 20:46 -->

### Q: How does Gateway API's `HTTPRoute` `parentRef` `port` field affect listener selection, and what happens when it is omitted versus explicitly specified?

**Model Answer:**

When `port` is specified in a `parentRef`, the HTTPRoute binds **only** to the Gateway listener on that exact port; if no listener matches both the port and protocol/hostname constraints, the route's `Accepted` condition is set to `False` with reason `NoMatchingParent`. When `port` is omitted, the route is eligible to attach to **any** listener on the referenced Gateway whose hostname and protocol are compatible, which can cause unintended multi-listener attachment in Gateways with both port 80 and 443 listeners. A common bug is omitting `port` and discovering the route attaches to the HTTP listener when the intent was HTTPS-only, silently serving unencrypted traffic. Best practice in multi-listener Gateways is to always specify both `sectionName` and `port` together—`sectionName` alone is sufficient but `port` adds a redundant safety check that catches listener renaming. When debugging, inspect `httproute.status.parents` to see exactly which parent references were resolved and which were rejected, and cross-reference with the Gateway's `status.listeners[*].attachedRoutes` count.

---

### Q: What is the operational impact of Gateway API's `SupportedFeatures` and conformance profiles, and how do you use them to audit what your implementation actually supports before writing routes?

**Model Answer:**

Gateway API defines a conformance test suite with named **feature gates** (e.g., `HTTPRouteQueryParamMatching`, `HTTPRouteResponseHeaderModification`, `ReferenceGrant`) grouped into profiles (`Core`, `Extended`, `ImplementationSpecific`). Each implementation publishes a conformance report (a structured YAML) that lists which features passed; you should retrieve this report for your controller version and cross-reference it before writing routes that rely on Extended features. Operationally, if you deploy an `HTTPRoute` using a feature the implementation doesn't support, behavior is undefined—the controller may silently ignore the field, apply it incorrectly, or set an obscure status condition. To audit: check the controller's GitHub releases for a `conformance-report.yaml`, or run the upstream conformance suite (`go test ./conformance/...`) against your cluster in a staging environment. When onboarding a new implementation, treat the conformance report as a contract and encode unsupported features as platform guardrails (e.g., OPA/Kyverno policies that reject HTTPRoutes using fields not in the report). Re-run conformance after every controller upgrade because feature support can regress.

---

### Q: A platform team wants to implement custom error responses (e.g., branded 503 pages) at the Gateway layer for backend failures. How do you approach this with Gateway API, and where does the standard currently fall short?

**Model Answer:**

Gateway API's core specification does **not** yet include a standard `ErrorPage` or `CustomResponse` policy type; this is implementation-specific territory. The common approaches are:

- **`ExtensionRef` filter pointing to a controller-specific CRD** (e.g., Envoy Gateway's `HTTPRouteFilter` or Istio's `EnvoyFilter`) that injects a local reply action when the upstream returns 5xx.
- **Mirror + synthetic backend**: mirror traffic to an error-classification sidecar, though this doesn't intercept the response path.
- **Implementation-native policy attachment**: Envoy Gateway supports `BackendTrafficPolicy` with `faultInjection` and custom response bodies; Istio uses `EnvoyFilter` with `LOCAL_REPLY` config.

The shortfall is portability—any solution today is implementation-specific and will break on controller migration. The upstream GAMMA/Gateway API working group is tracking a `ResponseOverride` or `CustomErrorResponse` policy (see open GEP), but it is not yet graduated. Operationally, document which error-page mechanism you use as a platform extension, pin the controller version in GitOps, and add conformance tests that assert the branded error page is served when backends return 503. Avoid baking this logic into application pods when the Gateway can intercept it more reliably at scale.

---

### Q: Describe a scenario where Gateway API's status conditions give a false positive (route appears `Accepted` and `ResolvedRefs: True`) yet traffic still fails. How do you systematically diagnose it?

**Model Answer:**

A route can be fully accepted and have all references resolved yet still drop traffic because status conditions only validate **control-plane reconciliation**, not **data-plane programming**. Common false-positive scenarios include:

- **Envoy/data-plane sync lag**: the xDS snapshot hasn't propagated; `Accepted` is set when the controller writes config, not when Envoy confirms it. Check `envoy_cluster_manager_warming_clusters` or equivalent data-plane metrics.
- **TLS certificate loaded but expired or mismatched CN**: `ResolvedRefs` only verifies the Secret exists and has the right type, not that the cert is valid for the hostname.
- **Backend pod not ready but Service resolves**: `ResolvedRefs` checks the Service object, not endpoint readiness; if all pods are unready, traffic 503s even though the route is "healthy."
- **Network policy blocking Gateway-to-pod traffic**: control plane is unaware; routes look fine, pods receive no connections.
- **Weight-zero backends silently dropping traffic** (all weights sum to non-zero but one backend has zero weight and is the only healthy one after the others crash).

Diagnosis checklist: (1) inspect data-plane logs/metrics directly (Envoy admin `/clusters`, NGINX error log); (2) run `curl` from inside the cluster to bypass DNS/external LB; (3) check endpoint slices for backend pods; (4) verify certificate expiry with `openssl s_client`; (5) look at controller's internal reconcile metrics for xDS send errors. Treat status conditions as a necessary but not sufficient signal.


---

## 🗓️ Added 2026-11-22 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-22 20:56 -->

### Q: How does Gateway API's `HTTPRoute` `backendRef` weight-based routing interact with health checking, and what happens to traffic distribution when one backend becomes unhealthy?

Weight-based routing in `HTTPRoute` distributes traffic proportionally across backends based on their configured weights, but the Gateway API spec does not define health checking behavior—it is entirely implementation-specific. When a backend pod or endpoint becomes unhealthy, the data plane (e.g., Envoy) typically removes it from its endpoint set, but the weight ratios are **recalculated only over the remaining healthy endpoints**, not redistributed according to original weights. This means a 50/50 split between two backends where one loses all pods effectively sends 100% of traffic to the remaining backend—which may or may not be the intended failover behavior. Some implementations respect `BackendLBPolicy` or vendor-specific `HealthCheck` policies to control outlier detection thresholds. A subtle failure mode is **partial endpoint loss**: if backend A has 10 pods and backend B has 2 pods, losing 9 of backend A's pods can skew traffic far beyond the intended weight ratio at the per-request level. To reason about this correctly, always pair weight-based routing with explicit health check policies, circuit breaker annotations, and load testing that simulates partial backend failure.

---

### Q: What is the difference between `Ingress` `rules[].host` wildcard matching and `HTTPRoute` `hostnames` wildcard matching, and where do they diverge in behavior?

Kubernetes `Ingress` `rules[].host` supports only a single leading wildcard (`*.example.com`) and the semantics are `ImplementationSpecific`—different controllers handle subdomain depth differently, and some reject wildcards entirely. `HTTPRoute` `hostnames` follows RFC 6265-style matching where `*.example.com` matches exactly one DNS label deep (i.e., `foo.example.com` matches but `a.b.example.com` does not), and this is **normatively specified** in the Gateway API spec, giving consistent behavior across conformant implementations. A key divergence: `Ingress` does not support mixing wildcard and explicit hosts in route-level precedence rules, while `HTTPRoute` has defined precedence—more specific (longer) hostnames win over wildcards when multiple routes could match. Another behavioral gap is that `Ingress` wildcard host matching is often not honored for TLS SNI routing, whereas `HTTPRoute` on a wildcard `Gateway` listener correctly propagates SNI-based selection to the data plane. When migrating, audit each wildcard `Ingress` rule against the single-label constraint to avoid silently dropping traffic for deeply nested subdomains.

---

### Q: A platform team wants to implement request hedging (sending duplicate requests to multiple backends and returning the fastest response) at the Gateway layer. How would you approach this, and what are the trade-offs?

Request hedging is **not part of the core Gateway API spec** as of v1.x; it requires either a vendor extension via `ExtensionRef` filters or a service mesh sidecar that supports it (e.g., Envoy's hedging policy). The first step is evaluating whether your Gateway implementation exposes a hedging policy—Envoy-based implementations can configure `envoy.filters.http.hedge` via `EnvoyPatchPolicy` or similar escape hatches. Trade-offs to surface in an interview: hedging increases backend load proportionally (at minimum 2× at the tail), which can amplify problems during degraded states rather than mitigating them; it also requires idempotent backends since the same logical request hits multiple upstreams. For non-idempotent endpoints (POST, PATCH), hedging is dangerous without request deduplication at the backend layer. Observability is critical—you must track hedge ratio and ensure your backend SLOs account for the artificial traffic increase. A safer alternative for most teams is **retry with tight deadlines** (via `HTTPRoute` `timeouts` and `BackendLBPolicy` retry policy) rather than true hedging. Document the implementation as a non-portable `ExtensionRef` and gate it behind conformance checks so it doesn't silently break on controller upgrades.

---

### Q: Describe how you would design observability (metrics, traces, logs) for Gateway API traffic in a production cluster, covering what the Gateway layer should emit versus what application teams own.

The Gateway layer should emit **per-route, per-backend metrics** at minimum: request rate, error rate (4xx/5xx split), latency percentiles (p50/p95/p99), and active connection counts, all labeled with `httproute`, `namespace`, `backend_service`, and `gateway` dimensions. Most implementations expose these via Prometheus endpoints; ensure `ServiceMonitor` or `PodMonitor` resources are created by the platform team so application teams don't need infrastructure access. For distributed tracing, the Gateway should **initiate or propagate trace context** (W3C TraceContext or B3) on every request, injecting `traceparent` headers so application services can join the same trace without generating their own root spans. Access logs should be structured (JSON) and include `x-request-id`, route match details, upstream cluster, and TLS metadata—these are platform-owned and should be shipped to a central log aggregator, not left to application teams. The boundary: the Gateway owns ingress-edge telemetry; application teams own service-internal spans and business-logic logs. A common gap is **missing correlation between Gateway access logs and application traces**—enforce a consistent `x-request-id` or `traceparent` header policy at the Gateway and document it as a contract with application teams. Alert on `ResolvedRefs: False` and `Programmed: False` status conditions via a Kubernetes controller that exports them as Prometheus gauges to catch control-plane failures that don't appear in data-plane metrics.


---

## 🗓️ Added 2026-11-24 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-24 02:00 -->

### Q: How does Gateway API's `HTTPRoute` `timeouts` field behave differently from Ingress controller timeout annotations, and what are the operationally dangerous edge cases?

**Model Answer:**

Ingress controllers implement timeouts via implementation-specific annotations (e.g., `nginx.ingress.kubernetes.io/proxy-read-timeout`), making them non-portable and undiscoverable without controller docs. Gateway API's `HTTPRoute` `timeouts` field (GA in v1.1) exposes `request` and `backendRequest` as first-class typed fields with Go duration syntax, enforced portably across conformant implementations.

Key behavioral distinctions and dangerous edge cases:

- **`request` vs `backendRequest`:** `request` measures total time from when the gateway receives the request; `backendRequest` measures only backend response time. If `backendRequest > request`, the `request` deadline fires first—implementations are expected to surface this but many silently ignore the longer value, causing confusing timeouts.
- **Streaming and WebSocket:** A finite `request` timeout will terminate long-lived connections (SSE, WebSocket, gRPC streaming) mid-stream. Teams migrating from annotations often forget that annotation-based "0 = infinite" semantics don't apply; omitting the field entirely is required for no timeout.
- **Partial conformance:** `timeouts` is a core extended feature; controllers that don't support it must set `UnsupportedValue` conditions, but some set `Accepted: True` anyway and silently ignore the values—zero enforcement, full operator false confidence.
- **Interaction with retry budgets:** If an `HTTPRoute` also configures retries (via extension), each retry attempt starts a new `backendRequest` timer but all retries share the parent `request` deadline; misconfigured retry counts × backend latency can exhaust the request timeout with no observable partial error.

Operationally, always verify timeout semantics in the GatewayClass conformance report, test with deliberately slow backends, and document that `timeouts` omission (not zero) means unbounded.

---

### Q: What is the purpose of Gateway API's `infrastructure` field on a `Gateway` resource, and how do you use it to manage cloud provider load balancer properties without resorting to implementation-specific annotations?

**Model Answer:**

The `Gateway.spec.infrastructure` field (introduced in v1.1) provides a standardized mechanism to influence how the underlying infrastructure (typically a cloud load balancer or proxy deployment) is provisioned, through two sub-fields: `labels` and `annotations` that are propagated to generated infrastructure objects, and `parametersRef` for controller-specific structured config.

- **`labels`/`annotations` propagation:** Labels and annotations placed here are copied onto the generated `Service`, cloud load balancer, or other infra objects. This replaces ad-hoc annotation dumping on the `Gateway` metadata itself, keeping intent explicit and avoiding accidental consumption by unrelated controllers.
- **`parametersRef`:** Points to a controller-specific CRD (e.g., an `AWSGatewayConfig` or `GCPLBPolicy`) that expresses cloud-specific properties (internal vs external LB, subnet selection, SSL policies) in a typed, validatable schema rather than opaque string annotations.
- **Trade-off:** `infrastructure` standardizes the attachment point but not the payload—each implementation still defines its own parameter schema. Portability is improved at the structural level (you know *where* to look) but not at the semantic level (the values remain implementation-specific).
- **Operational practice:** Define a `GatewayClass` per environment tier (prod-external, prod-internal) with `parametersRef` pointing to pre-approved configs; application teams select a class rather than specifying infra details themselves, enforcing least privilege and preventing cost surprises from misconfigured LB tiers.

---

### Q: A team reports that path-based routing between two HTTPRoutes attached to the same Gateway listener is non-deterministic—sometimes `/api/v1` hits the wrong backend. Walk through your diagnosis and how you would resolve it.

**Model Answer:**

Non-deterministic routing between HTTPRoutes almost always points to a **conflict** arising from Gateway API's route precedence and merging rules.

**Diagnosis steps:**

1. **Check for overlapping matches:** `kubectl get httproutes -A -o yaml` and compare `spec.rules[].matches` across both routes. If both have a `PathPrefix: /api` match (one expecting `/api/v1` specificity), the tie-breaking rules matter.
2. **Apply Gateway API precedence rules:** Within an implementation, more-specific matches win (Exact > PathPrefix > RegularExpression; longer prefix > shorter prefix). *Across* HTTPRoutes, the conflict resolution is: oldest creation timestamp wins, then alphabetical namespace/name. Confirm whether both routes' paths are genuinely identical or one is legitimately less specific.
3. **Check status conditions on both routes:** Look for `RouteConflicted` or `PartiallyInvalid` conditions (spec'd since v1.0); some implementations set these when routes overlap. Absence of these conditions with a buggy implementation is itself a signal.
4. **Verify sectionName binding:** Confirm both routes target the same listener via `parentRef.sectionName`; if one omits it and there are multiple listeners, it may attach to an unexpected listener.
5. **Controller-specific merging:** Some implementations merge all attached HTTPRoute rules into a single virtual host config and re-sort; bugs in that merging (especially with identical prefix length) can cause load-balanced selection across conflicting rules rather than deterministic precedence.

**Resolution:** Restructure routes so matches are unambiguous (use Exact for versioned paths, or consolidate conflicting rules into a single HTTPRoute owned by one team). Add conformance tests to CI using the official Gateway API conformance suite to catch regressions.

---

### Q: How does Gateway API's `HTTPRoute` `RequestRedirect` filter differ from `URLRewrite`, and what are the common misconfiguration patterns that result in redirect loops or broken client behavior?

**Model Answer:**

- **`RequestRedirect`** causes the gateway to respond directly to the client with a 3xx status code (default 302, configurable to 301/307/308), instructing it to re-request a different URL. No backend is contacted for the matched rule.
- **`URLRewrite`** modifies the request URL *in flight* before forwarding to the backend; the client sees no redirect and is unaware the URL changed. Both share the same sub-fields (`hostname`, `path`, `scheme`) but the semantics and failure modes differ sharply.

**Common misconfiguration patterns:**

- **Redirect loop via scheme redirect:** Configuring `RequestRedirect` with `scheme: https` on an HTTPS listener (port 443) means the gateway redirects HTTPS→HTTPS with the same host, creating an infinite loop. The correct pattern is to put the redirect rule only on the HTTP (port 80) listener.
- **301 caching:** Using `statusCode: 301` for a temporary redirect during a migration; clients and CDNs cache 301s indefinitely. The redirect can't be undone for affected clients without cache-busting. Use 302 or 307 during migrations.
- **Path rewrite double-slash:** `URLRewrite` with `path.replacePrefixMatch` and a backend that also normalizes paths can produce double slashes (`//api/resource`) if the replacement value already includes a leading slash identical to the stripped prefix remainder.
- **`RequestRedirect` with a `backendRef`:** The spec forbids combining `RequestRedirect` and `backendRef` in the same rule; some implementations silently drop the redirect and proxy anyway, others reject the route. This ambiguity should be caught by validation webhooks but isn't always.
- **Host rewrite missing port:** When redirecting to a non-standard port, omitting the port in the `hostname` field causes clients to connect to the default port for the scheme, silently routing to the wrong service.


---

## 🗓️ Added 2026-11-24 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-24 23:45 -->

### Q: How does Gateway API's `BackendTLSPolicy` work, and when should you use it instead of relying on the Gateway to terminate TLS?

**Answer:**
`BackendTLSPolicy` is a Gateway API standard policy (in the `gateway.networking.k8s.io` group) that configures the data-plane connection between the Gateway proxy and an upstream backend Service — specifically enabling TLS origination (re-encryption) toward the backend. Without it, most implementations send cleartext HTTP to pods after Gateway termination. Key points:

- **Attachment model:** The policy targets a `Service` object via `targetRef`, and optionally scopes to specific ports; it references a `ConfigMap` containing the backend's CA certificate for server validation.
- **Use cases:** Backends that require mutual TLS internally, compliance mandates for encryption-in-transit everywhere (zero-trust), or pods that run their own TLS termination (e.g., service meshes, databases with TLS enforced).
- **Gateway termination vs. re-encryption:** Gateway termination (edge TLS only) is simpler and sufficient for many workloads, but introduces cleartext within the cluster network. `BackendTLSPolicy` closes this gap without pushing TLS management into every application pod.
- **Debugging pitfall:** If the CA cert in the `ConfigMap` doesn't match the backend's serving cert, the proxy will reject the upstream connection and return 502/503 with no clear error visible to the client; check implementation-specific logs and `PolicyStatus` conditions on the resource.
- **Conformance note:** Support is marked "extended" in Gateway API conformance, so verify your implementation supports it before designing around it.

---

### Q: A team deploys an `HTTPRoute` with a `RequestMirror` filter pointing to a backend in a different namespace. Traffic mirroring silently stops working after a routine change. How do you diagnose and fix this?

**Answer:**
Cross-namespace `backendRef` references in `RequestMirror` (and all Gateway API backend references) require a `ReferenceGrant` in the *target* namespace explicitly permitting the route's namespace to reference that Service. The silent failure pattern typically follows one of these causes:

1. **Missing or deleted `ReferenceGrant`:** The `HTTPRoute` will show `ResolvedRefs: False` with reason `RefNotPermitted` in its status — check `kubectl get httproute <name> -o yaml` and inspect `.status.parents[].conditions`.
2. **`ReferenceGrant` scope mismatch:** The grant specifies `from.namespace` or `to.name` that no longer matches after a rename or namespace change introduced during the "routine change."
3. **Implementation doesn't propagate mirror failures:** Many implementations treat mirror errors as non-fatal (by design, to avoid impacting primary traffic), so the primary route stays `Accepted` even when the mirror target is unreachable — primary traffic health is a misleading signal here.
4. **Fix:** Recreate or correct the `ReferenceGrant` in the mirror target's namespace; scope it tightly (`to.name` to the specific Service, `from.namespace` to the route's namespace). Add monitoring on mirror backend error rates separately from primary backend metrics so silent mirror failures surface.

---

### Q: What are the trade-offs between using Gateway API's `HTTPRoute` path matching with `Exact`, `PathPrefix`, and `RegularExpression` types, and what conformance and portability concerns apply?

**Answer:**
- **`Exact`:** Matches the full path string with no normalization ambiguity; universally supported (Core conformance). Use for well-known fixed endpoints like `/healthz` or `/metrics`.
- **`PathPrefix`:** Matches the prefix with element boundary awareness (e.g., `/api` does not match `/api2`); Core conformance. The most portable and commonly used type. Watch for interactions with `URLRewrite` path rewriting — stripping the matched prefix is a common follow-on requirement.
- **`RegularExpression`:** Extended conformance — **not guaranteed across implementations**. The regex dialect (RE2 vs PCRE vs ECMA) varies by data plane; a route that works on Envoy Gateway (RE2) may silently mismatch or error on an NGINX-based implementation. Avoid regex matches if portability across implementations is a goal.
- **Precedence within a route:** More specific types win — `Exact` beats `PathPrefix` beats `RegularExpression` for the same path. Longer prefixes beat shorter ones for `PathPrefix`. Ties within the same specificity level fall back to the order of rules within the `HTTPRoute`.
- **Security implication:** `RegularExpression` matches can introduce ReDoS risk if patterns are user-supplied or insufficiently reviewed; treat them as infrastructure-code requiring the same scrutiny as any regex handling untrusted input.
- **Operational advice:** Prefer `Exact` and `PathPrefix` for all production routes; isolate `RegularExpression` usage to implementation-specific extensions with documented conformance levels and test coverage per implementation.

---

### Q: How do you design observability (metrics, traces, logs) for a Gateway API-based ingress tier, and what are the gaps compared to what a traditional Ingress controller provides out of the box?

**Answer:**
Traditional Ingress controllers (NGINX, Traefik) ship opinionated access logs and basic Prometheus metrics (request count, latency histograms, upstream status codes) with minimal configuration. Gateway API implementations vary significantly:

- **Metrics:** Most mature implementations (Envoy Gateway, Istio, Contour) expose Prometheus metrics per listener and per backend, but the label cardinality (by `HTTPRoute`, `namespace`, `hostname`) differs. Standardize on labeling conventions early so dashboards remain portable.
- **Distributed tracing:** Trace context propagation (W3C Trace Context, B3) is implementation-specific. Envoy-based implementations support it natively via configuration; others may require a sidecar or rely on the application. Gateway API has no standard `TracingPolicy` yet — this is a gap.
- **Access logs:** No standard Gateway API resource controls log format; configure via `GatewayClass` parametersRef or implementation-specific CRDs. This breaks the "infrastructure as code" portability promise for log pipelines.
- **Policy observability:** Attach `BackendTLSPolicy`, `BackendLBPolicy`, and custom policies may silently have no effect without checking `PolicyStatus` conditions. Build alerting on `PolicyStatus.Ancestors[].conditions` to catch unattached or errored policies.
- **Golden signals approach:** Instrument at the Gateway layer (request rate, error rate, latency by route) AND at the backend Service level; discrepancies between the two reveal Gateway-layer issues (retries, timeouts, mirroring overhead) that surface only in the delta.
- **Operational gap vs. Ingress:** Because HTTPRoute objects are owned by application teams, observability must federate across namespaces — build centralized dashboards keyed on `parentRef` Gateway identity, not just namespace, to give the platform team end-to-end visibility.


---

## 🗓️ Added 2026-11-25 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-25 23:28 -->

### Q: How does Gateway API's `PolicyAttachment` model work, and what are the pitfalls of policy inheritance and merging across a Gateway, HTTPRoute, and Service hierarchy?

**Answer:**
`PolicyAttachment` is a meta-pattern where implementation-defined policy resources (e.g., `BackendLBPolicy`, `BackendTLSPolicy`, vendor-specific rate-limit policies) attach to Gateway API objects via `targetRef`. The spec defines two attachment points: **direct attachment** (policy applies only to the named resource) and **inherited attachment** (policy propagates down to child resources). Key pitfalls include:

- **Merge ambiguity:** When both a Gateway-level and an HTTPRoute-level policy conflict on the same field, implementations define merge semantics differently—the spec does not mandate a canonical winner, so portability suffers.
- **Silent no-ops:** A policy targeting a resource in another namespace without an appropriate `ReferenceGrant` may be silently ignored rather than rejected; teams must inspect policy status conditions explicitly.
- **Status sprawl:** Policy conditions (`Accepted`, `Conflicted`) live on the policy object itself, not the target, so debugging requires correlating multiple resources.
- **Override vs. default semantics:** The spec distinguishes "default" (child can override) from "override" (parent wins) policies; implementations that don't surface this clearly lead to unexpected behavior in multi-tenant clusters.
- Best practice: treat all policies as an explicit contract, audit status conditions in CI, and document which tier (infra vs. app) owns each policy type.

---

### Q: A platform team discovers that Gateway API `HTTPRoute` traffic is bypassing their service mesh sidecar proxies for some routes but not others. How do you diagnose and fix this?

**Answer:**
This typically occurs when the Gateway's data plane communicates with backend pods directly (via pod IP from `EndpointSlices`) rather than through the cluster IP, bypassing `iptables` rules that redirect traffic into the sidecar. Diagnosis steps:

1. **Verify traffic path:** Check whether the Gateway implementation resolves backends to pod IPs (Envoy, for example, often does) versus kube-proxy virtual IPs; direct pod addressing skips sidecar iptables interception.
2. **Inspect sidecar injection:** Confirm the backend pods actually have sidecars (`kubectl get pod -o jsonpath='{.spec.containers[*].name}'`); a missed namespace label or annotation opt-out breaks injection.
3. **Check GAMMA mesh route:** If using GAMMA (`HTTPRoute` with a `Service` as `parentRef`), ensure the mesh's control plane is processing it and that iptables rules intercept inbound traffic on the correct port.
4. **Port alignment:** A mismatch between the `BackendRef` port and the container port can cause the sidecar to pass traffic through without inspection (some meshes skip unknown ports).
5. **Fix options:** Use the mesh's gateway integration mode (e.g., Istio's `MESH` mode), configure the Gateway to route via ClusterIP, or annotate pods to ensure sidecar interception covers the correct ports.

---

### Q: What is the difference between `Ingress` path type `ImplementationSpecific` and Gateway API's `HTTPRoute` match type handling, and what migration risk does this create?

**Answer:**
`Ingress` supports three `pathType` values: `Exact`, `Prefix`, and `ImplementationSpecific`. `ImplementationSpecific` delegates matching semantics entirely to the controller—NGINX may treat it as a regex prefix, Traefik as a plain prefix, GCE as an exact prefix, etc. `HTTPRoute` eliminates this ambiguity by defining `Exact`, `PathPrefix`, and `RegularExpression` with conformance-tested semantics. Migration risk:

- **Behavioral drift:** Routes that relied on `ImplementationSpecific` regex or custom priority rules may silently change behavior when expressed as `PathPrefix` or `RegularExpression` in a different implementation.
- **Regex portability:** `RegularExpression` in `HTTPRoute` is implementation-defined in syntax (POSIX vs. RE2 vs. PCRE), so a regex that worked in one controller may fail or match differently in another.
- **Priority reordering:** `Ingress` path priority is implementation-defined; `HTTPRoute` has a spec-defined precedence order (longer matches win, Exact > PathPrefix > RegularExpression), which can reorder previously stable routing tables.
- **Mitigation:** Audit all `ImplementationSpecific` paths before migration, write integration tests that assert specific match outcomes, and use conformance test suites to validate the target implementation's behavior against your regex patterns.

---

### Q: Describe how you would implement and operationalize rate limiting at the Gateway layer for a multi-tenant cluster, covering both architecture choices and Day 2 concerns.

**Answer:**
Rate limiting at the Gateway layer requires choosing between **local (per-instance) limiting** and **global (distributed) limiting**, each with different operational profiles:

- **Local rate limiting** (e.g., Envoy's local rate limit filter) is low-latency and requires no external dependency but is inaccurate under horizontal scaling—each Gateway replica enforces its own bucket, so actual throughput is `limit × replica_count`.
- **Global rate limiting** uses an external service (e.g., Envoy's `ratelimit` gRPC service backed by Redis); it is accurate but adds a synchronous network hop per request and a Redis dependency that becomes a blast-radius component.
- **Policy expression:** With Gateway API, rate limit configuration is vendor-specific today (no standard resource exists yet); you'll use `ExtensionRef` filters or vendor CRDs (e.g., Istio's `EnvoyFilter`, Cilium's `CiliumNetworkPolicy`), coupling you to the implementation.
- **Multi-tenancy isolation:** Apply limits per-tenant using request attributes (host, header, JWT claim) rather than per-IP; ensure tenant A's burst cannot exhaust counters shared with tenant B by using per-key namespacing in Redis.
- **Day 2 concerns:** Monitor rate limit hit rates as a signal distinct from errors; alert on Redis latency spikes that degrade the ratelimit service; plan for graceful degradation (fail open vs. fail closed) when the ratelimit backend is unavailable; and version rate limit configs through GitOps with change review, since a misconfigured limit can silently throttle production traffic.


---

## 🗓️ Added 2026-11-26 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-26 23:29 -->

### Q: How do you use Gateway API's `HTTPRoute` to implement rate limiting, and what are the architectural options when the implementation doesn't natively support it?

**Model Answer:**

Gateway API itself has no first-class rate-limiting field in v1; rate limiting is currently expressed through implementation-specific mechanisms. The main architectural options are:

- **ExtensionRef filters** – some implementations (Envoy Gateway, Istio) expose rate-limiting via custom `ExtensionRef` filter resources (e.g., `RateLimitFilter` CRDs), keeping the config close to the route but tying you to a specific implementation.
- **Policy attachment** – implementations like Envoy Gateway define a `BackendTrafficPolicy` or similar that attaches to a Gateway or HTTPRoute and carries rate-limit rules; this follows the attachment model but requires the implementation to reconcile the policy.
- **External filter / WASM plugin** – for controllers that support Envoy's external processing or WASM filters, you can offload rate-limit decisions to an external service (e.g., Envoy's `ratelimit` gRPC service), which is implementation-agnostic but adds an additional dependency and latency hop.
- **Service mesh sidecar** – push rate limiting into the mesh layer (Istio `EnvoyFilter` or Cilium), decoupling it from the Gateway entirely but losing a single control point.

Key trade-offs: `ExtensionRef` approaches are expressive but break portability; policy-attachment approaches align with the Gateway API philosophy but conformance is voluntary. Always test whether the implementation reports policy status conditions so you know the policy is actually applied and not silently ignored.

---

### Q: A `Gateway` object has been provisioned and its status shows `Programmed: True`, but end-user HTTPS traffic is still failing with TLS handshake errors. Walk through your systematic debugging approach.

**Model Answer:**

1. **Verify certificate binding** – check that the listener's `tls.certificateRefs` points to a `Secret` in the correct namespace with correct name and type `kubernetes.io/tls`. Confirm the Secret exists and contains non-expired, PEM-valid `tls.crt` / `tls.key` matching the listener hostname.
2. **Check ReferenceGrant** – if the Secret lives in a different namespace than the Gateway, a `ReferenceGrant` must allow it; absence causes the controller to silently ignore the ref and may fall back to a self-signed cert without surfacing a clear error.
3. **Inspect listener-level status conditions** – `Programmed: True` on the Gateway is aggregate; individual listener conditions (`ResolvedRefs`, `Accepted`) may show `False` or `Unknown` with a reason like `InvalidCertificateRef`.
4. **Test TLS negotiation directly** – `openssl s_client -connect <IP>:443 -servername <host>` reveals what certificate is actually being served; a self-signed cert confirms the controller fell back due to a bad ref.
5. **SNI mismatch** – confirm the listener `hostname` matches the CN/SAN in the certificate and the client's SNI; mismatches cause handshake failures even when everything else is correct.
6. **Controller logs** – check the Gateway controller's logs for certificate-loading errors that may not surface in status conditions.
7. **Infrastructure layer** – verify the underlying `Service` or cloud load balancer listener is configured for TLS (not TCP passthrough) if the implementation offloads TLS to infrastructure.

---

### Q: What is the difference between Gateway API's `ParentReference` `sectionName` and `port` fields, and when does omitting one cause unexpected behavior?

**Model Answer:**

- **`sectionName`** targets a specific named listener on the Gateway by its `name` field; it is the preferred mechanism when a Gateway has multiple listeners because it is unambiguous regardless of port overlap.
- **`port`** targets any listener(s) on the Gateway matching that port number; if multiple listeners share the same port (e.g., an HTTP listener and an HTTPS listener both on port 443 using different SNI), omitting `sectionName` and relying only on `port` can attach the route to both listeners, potentially exposing it over HTTP when only HTTPS was intended.
- **Omitting both** causes the route to attempt attachment to all compatible listeners, which is often unintentional for multi-listener Gateways and can produce `Accepted: True` on listeners the team never intended.
- **Omitting `port` but specifying `sectionName`** is the safest and most readable pattern; the spec recommends it.
- A common bug: a team adds a second listener for HTTP→HTTPS redirect on port 80 to an existing Gateway, and existing HTTPRoutes with no `sectionName` suddenly bind to it, creating routing conflicts or unintended HTTP exposure. Always audit `parentRef` specificity when adding listeners to a shared Gateway.

---

### Q: Describe the operational and security implications of running multiple `GatewayClass` implementations simultaneously in the same cluster.

**Model Answer:**

**Operational implications:**
- Each `GatewayClass` runs its own controller (separate Deployment, RBAC, CRDs or webhook versions), increasing the operational surface: separate upgrade cycles, separate bug trackers, and separate conformance levels.
- Status conditions and supported feature sets differ per implementation; platform teams must document which class supports what (e.g., one may support `HTTPRoute` timeouts, another may not), or routes relying on unsupported features will silently behave incorrectly.
- Gateway-to-implementation affinity must be enforced: a `Gateway` referencing the wrong `controllerName` will never be programmed, often manifesting as a permanently `Pending` or `Unknown` status with no obvious error.

**Security implications:**
- RBAC over `GatewayClass` creation should be tightly controlled; a misconfigured class pointing to a privileged controller (e.g., one with cluster-wide `Secret` read access) could be exploited to expose internal traffic.
- Policy attachment semantics may differ across implementations, meaning a `SecurityPolicy` valid for one class is ignored by another; this creates a risk of believing a security control is enforced when it is not.
- Admission webhooks from multiple controllers can conflict or overlap, potentially allowing a resource to pass one controller's validation while failing another's at runtime.

**Best practice:** standardize on one `GatewayClass` per trust boundary (e.g., internal vs. external), document conformance gaps, and use OPA/Kyverno policies to prevent teams from referencing unsanctioned classes.


---

## 🗓️ Added 2026-11-27 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-27 23:12 -->

### Q: How does Gateway API's `HTTPRoute` conflict resolution work when two routes match the same hostname and path with equal specificity, and what operational problems does this create?

**Answer:**

When two `HTTPRoute` resources match with equal specificity (same hostname, same path type/value, same header matches), Gateway API implementations resolve the conflict using **creation timestamp** (older route wins) and then **namespace/name lexicographic ordering** as a tiebreaker. The losing route's rules receive a `Conflicted: True` status condition, though the winning route shows no indication of the conflict from its own status alone.

Key operational problems:
- **Silent failure for teams:** A new route deploy appears `Accepted` from the creator's perspective but routes nothing because an older conflicting route already owns that match.
- **Status asymmetry:** You must inspect the *losing* route to discover the conflict; the winning route's status gives no warning, making fleet-wide conflict detection hard.
- **Timestamp manipulation risk:** Teams may delete and recreate routes to "win" conflicts, creating operational anti-patterns.
- **Mitigation strategies:** Implement admission webhooks that reject routes conflicting with existing ones; use `HTTPRoute` naming conventions and RBAC to enforce hostname ownership; run periodic reconciliation jobs that surface `Conflicted` conditions via alerting.

---

### Q: What are the trade-offs between terminating TLS at the Gateway versus terminating it at the application Pod (via sidecar or in-process), and how does Gateway API's design accommodate both models?

**Answer:**

**Gateway TLS termination** centralizes certificate management, offloads crypto from application pods, and simplifies east-west traffic (which may be plain HTTP internally). The downside is that traffic between the Gateway and backend pods is unencrypted unless you add `BackendTLSPolicy` or a service mesh. **Application/sidecar termination** provides end-to-end encryption and mutual authentication but pushes certificate lifecycle complexity into every workload and complicates load balancer health checking.

Gateway API accommodates both:
- `Gateway` listener `protocol: HTTPS` with `tls.mode: Terminate` handles the centralized model.
- `protocol: TLS` with `tls.mode: Passthrough` combined with `TLSRoute` allows encrypted traffic to reach pods intact, enabling in-pod or sidecar termination.
- `BackendTLSPolicy` re-encrypts traffic from Gateway to backend after termination, enabling end-to-end TLS while keeping certificate management centralized.

**Key trade-off:** Passthrough removes the Gateway's ability to inspect or modify HTTP headers, precluding header-based routing, authentication filters, and observability at the HTTP layer. Choose based on compliance requirements (e.g., PCI-DSS mandating encryption in transit) versus operational simplicity.

---

### Q: A team migrates from NGINX Ingress to Envoy Gateway and notices that their `CustomAnnotations` for upstream keepalive and connection pool tuning no longer work. How do you approach solving this systematically?

**Answer:**

This is an expected consequence of the annotation model being implementation-specific. The systematic approach:

1. **Audit the annotations:** Catalog every NGINX-specific annotation in use and classify each as: (a) now a first-class Gateway API field (e.g., timeouts via `HTTPRoute.timeouts`), (b) coverable via an Envoy Gateway `EnvoyProxy` or `BackendTrafficPolicy` CRD, or (c) with no equivalent.

2. **Map to Gateway API extension resources:** Envoy Gateway exposes `BackendTrafficPolicy` for connection pool sizing, circuit breaking, and keepalive settings attached to `Service` or `HTTPRoute` targets. Apply these as replacements for NGINX `upstream-keepalive-*` annotations.

3. **Identify gaps requiring workarounds:** Features with no policy equivalent may require an `EnvoyPatchPolicy` (Envoy Gateway's escape hatch for raw xDS patches), which is powerful but tightly coupled to implementation internals and fragile across upgrades.

4. **Establish a testing matrix:** Run traffic comparisons (shadow mirroring or load tests) to validate that connection behavior matches pre-migration baselines, since keepalive tuning directly affects latency and connection churn under load.

5. **Document and enforce going forward:** Publish the canonical policy CRDs teams should use and block legacy-annotation patterns via policy linting in CI—preventing annotation creep from re-emerging on the new implementation.

---

### Q: How do you reason about and test the behavior of Gateway API implementations during control plane unavailability (e.g., the Gateway controller pod crashes), and what guarantees does the data plane typically provide?

**Answer:**

Gateway API separates the **control plane** (controller reconciling resources into data-plane config) from the **data plane** (proxy actually routing traffic). Most implementations based on Envoy, NGINX, or similar proxies load configuration into the data plane and then operate independently—meaning a controller crash does **not** interrupt in-flight or new connections as long as the proxy pods remain running. This is sometimes called "decoupled persistence."

**What is lost during controller unavailability:**
- New `HTTPRoute` or `Gateway` resources are not reconciled—no new routes become active.
- Certificate renewals (e.g., cert-manager pushing new secrets) may not propagate to the proxy if the controller is the bridge.
- Scaling events that require new proxy pods to receive full config may leave those pods in a degraded state.

**Testing approach:**
- **Chaos testing:** Kill controller pods with `kubectl delete pod` or use a chaos framework; validate existing traffic continues via synthetic monitoring.
- **Config staleness tests:** Create a new `HTTPRoute` during controller downtime; verify it is *not* served, then resumes after controller restarts.
- **Certificate expiry simulation:** Use a short-lived test certificate and kill the controller before renewal; measure when the proxy starts serving the expired cert.
- **Operational implication:** Run controllers with PodDisruptionBudgets, leader-election-based HA, and liveness/readiness probes. Treat controller HA as a tier-1 reliability requirement separate from data-plane scaling.


---

## 🗓️ Added 2026-11-28 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-28 22:01 -->

### Q: How does Gateway API's `GatewayClass` controller field affect multi-implementation deployments, and what happens when two controllers both claim the same `GatewayClass`?

The `GatewayClass.spec.controllerName` field is a domain-prefixed string that tells the cluster which controller implementation is responsible for reconciling that class. When two controllers (e.g., two independently deployed Envoy Gateway instances) match the same `controllerName` value, both will attempt to reconcile every `Gateway` referencing that class, leading to race conditions, duplicate cloud load balancers, and conflicting status writes. The recommended mitigation is to use distinct `controllerName` values per installation (e.g., `gateway.envoyproxy.io/prod` vs `gateway.envoyproxy.io/staging`) and enforce uniqueness via admission webhooks or OPA policies. In a multi-tenant platform, it is also worth locking `GatewayClass` creation to cluster-admin RBAC so application teams cannot introduce rogue classes. Operationally, monitor `GatewayClass` status conditions (`Accepted: True/False`) and alert when a class is accepted by more than one controller, which surfacing through conflicting `status.controllerName` or duplicate `Gateway` provisioning events in cloud provider logs.

---

### Q: What is the difference between Gateway API `HTTPRoute` `hostname` binding and SNI-based routing on a `TLSRoute`, and when does using the wrong route type cause silent misrouting?

`HTTPRoute` performs hostname matching at the HTTP layer by inspecting the `Host` request header after TLS termination at the Gateway listener; this only works when `protocol: HTTPS` (or `HTTP`) is configured and the Gateway decrypts traffic. `TLSRoute` operates at the TLS layer *before* decryption, routing purely on the SNI value in the TLS ClientHello; it requires `protocol: TLS` with `mode: Passthrough` and delivers encrypted bytes directly to the backend. The silent misrouting scenario occurs when an operator configures `protocol: TLS` with `mode: Passthrough` but creates `HTTPRoute` resources expecting header-based matching—the implementation either ignores the HTTPRoutes entirely or routes all SNI-matched traffic to the wrong backend without emitting an error, because `HTTPRoute` attachment to a passthrough listener is typically rejected or no-op'd depending on the implementation. To avoid this, verify listener protocol/mode against route type compatibility in your CI pipeline using conformance tests and check `HTTPRoute` status for `NotAllowedByListeners` conditions.

---

### Q: A team migrates from a path-based `Ingress` with rewrite annotations to `HTTPRoute` with `URLRewrite` and reports that some downstream clients begin receiving 404s only on requests with encoded characters (e.g., `%2F`) in the path. How do you diagnose and fix this?

The root cause is almost always percent-encoding normalization: most Ingress controller rewrite annotations operate on the *decoded* path, while `HTTPRoute` path matching and `URLRewrite` operate on the raw, encoded URI as received by the proxy. If `%2F` (encoded slash) is passed through, it may match a `PathPrefix` rule at the Ingress layer after decoding but fail `HTTPRoute` `PathPrefix` matching because `%2F` ≠ `/` in raw comparison. First, capture the actual bytes hitting the Gateway using access logs with raw URI logging enabled—compare `x-forwarded-uri` or equivalent against the route's match expression. Second, check whether your Gateway API implementation normalizes paths before matching (Envoy does by default; `merge_slashes` and `path_normalization` options exist in Envoy Gateway's `EnvoyProxy` CRD). Third, if clients legitimately send `%2F` as data (not path separator), you must either configure the implementation to skip normalization for those routes or move the disambiguation logic into the backend. Document the normalization behavior in your migration runbook, as it differs between NGINX (which typically normalizes) and Envoy-based implementations.

---

### Q: How do you implement and test a blue/green deployment cutover at the Gateway layer using `HTTPRoute` weight-based routing without causing downtime or split-brain for stateful sessions?

The standard approach is to start with weights `blue: 100, green: 0`, then incrementally shift (e.g., 90/10, 50/50, 0/100) by patching the `HTTPRoute` `backendRef` weights, allowing one reconcile cycle between steps. For stateful sessions the key risk is mid-session requests switching backends: mitigate by either draining sessions (keeping blue at weight > 0 until session TTL expires) or using sticky-session `BackendLBPolicy`/cookie affinity so existing sessions stay pinned. Testing the cutover safely requires: (1) synthetic canary traffic with distinct tracing headers sent at each weight step to validate green error rates before proceeding; (2) comparison of p99 latency between backends using per-backendRef metrics if the implementation exposes them; (3) a rollback script that sets `green: 0` atomically via a single `kubectl patch`. Automated progressive delivery tools (Argo Rollouts, Flagger) integrate natively with Gateway API via the `HTTPRoutePatch` or weight-manipulation interfaces and add automatic rollback on SLO breach, which is preferable to manual weight management for production deployments.


---

## 🗓️ Added 2026-11-29 (auto-generated · 4 new Q&A)

<!-- agent:2026-11-29 22:01 -->

### Q: How does Gateway API's `ReferenceGrant` resource work, and what are the security implications of misconfiguring it in a multi-tenant cluster?

`ReferenceGrant` allows resources in one namespace (e.g., an `HTTPRoute` in `team-a`) to reference resources in another namespace (e.g., a `Service` in `team-b`) by explicitly granting cross-namespace trust. Without a matching `ReferenceGrant`, Gateway API implementations must reject the cross-namespace reference and mark the route's `ResolvedRefs` condition as `False` with reason `RefNotPermitted`. Key security implications:

- **Over-permissive grants**: A `ReferenceGrant` with a wildcard `from` namespace or no `to.name` restriction allows any route in the cluster to target that backend, breaking namespace isolation.
- **Ownership confusion**: In practice, the grant must be created by the *target* namespace owner, not the route author — teams sometimes create grants in the wrong namespace, which silently does nothing.
- **Audit surface**: Since grants are namespace-scoped, RBAC on `ReferenceGrant` creation should be restricted to namespace admins or a platform team; otherwise a tenant can self-authorize cross-namespace access.
- **Gateway-level grants**: The same mechanism governs `Gateway` listeners referencing `Secret` resources for TLS in another namespace — a misconfigured or missing grant causes certificate loading failures that surface as listener `ResolvedRefs: False`.

Always enforce a policy (OPA/Kyverno) that requires `ReferenceGrant` creation to be reviewed and that grants name specific resources rather than using broad wildcard selectors.

---

### Q: A team configures an `HTTPRoute` with both a `RequestRedirect` to HTTPS and a path-prefix rewrite, but clients report redirect loops. How do you systematically diagnose this?

Redirect loops occur when the redirect target matches the same route rule that issued the redirect, causing infinite cycling. Systematic diagnosis:

1. **Verify listener binding**: Confirm the `HTTPRoute` `parentRef` targets only the HTTP (port 80) listener; if it also binds to the HTTPS (port 443) listener, the redirect rule fires again on the secure connection.
2. **Check filter order and combination**: `RequestRedirect` and `URLRewrite` are mutually exclusive on the same rule — using both is invalid per the spec; some implementations silently apply one and ignore the other, leading to unexpected behavior.
3. **Inspect the redirect scheme/host**: If `scheme: https` is set but `hostname` is omitted, the implementation uses the original `Host` header. If that hostname resolves back to the same HTTP listener (e.g., via split-horizon DNS), the loop closes.
4. **Test with curl -L -v**: Follow redirects verbosely to see the exact Location header chain and identify where the loop closes.
5. **Separate rules onto separate routes**: Put the HTTP→HTTPS redirect on a dedicated `HTTPRoute` bound only to the port-80 listener, and application rules on a separate `HTTPRoute` bound only to port 443. This eliminates accidental cross-listener rule firing.

---

### Q: What is the difference between Gateway API's `Shared` and `Exclusive` gateway listener attachment models, and how does listener isolation affect multi-tenant security?

In Gateway API, a `Gateway` can expose multiple listeners, and an `HTTPRoute` selects which listeners to attach to via `parentRef.sectionName`. The attachment model has two conceptual modes:

- **Shared listeners**: Multiple `HTTPRoute` resources from different namespaces all attach to the same listener (e.g., `listener: https-443`). The Gateway merges hostname/path rules from all routes; isolation is enforced only by hostname uniqueness — a misconfigured or conflicting route from one tenant can affect another tenant's traffic via conflict resolution rules.
- **Exclusive listeners**: A listener is dedicated to a single namespace or team, often enforced via `allowedRoutes.namespaces.from: Same` or a label selector. Routes from other namespaces are rejected, providing hard isolation at the control plane level.

Security implications: shared listeners require that tenants cannot claim hostnames owned by others — platform teams should enforce `HTTPRoute` hostname uniqueness via admission webhooks or policy engines. Exclusive listeners are safer for regulated workloads but increase Gateway resource sprawl. The `allowedRoutes` field on each listener is the primary enforcement point; the default (`from: Same`) is the most restrictive and should be explicitly relaxed only with justification. Audit `Gateway` resources regularly to ensure `allowedRoutes` has not been broadened to `from: All` without review.

---

### Q: How do you reason about and mitigate the "thundering herd" problem when a Gateway restarts or reloads configuration after a large-scale HTTPRoute update?

When a Gateway data-plane process restarts or reloads (e.g., after a certificate rotation, software upgrade, or bulk `HTTPRoute` change), all existing connections are dropped simultaneously, and backends may receive a surge of reconnection attempts:

- **Connection draining**: Confirm the implementation supports graceful shutdown with a configurable drain timeout (Envoy's `drain_time_s`, NGINX's `worker_shutdown_timeout`). During drain, existing connections finish while new connections go to the new worker, avoiding hard cutoffs.
- **Rolling restart strategy**: Deploy the Gateway as a `Deployment` with `maxUnavailable: 0` and `maxSurge: 1` so new pods come up and pass readiness checks before old pods are terminated; this avoids a full connection reset.
- **Rate-limit reconnects at the client**: For services with many persistent connections (WebSocket, gRPC streaming), implement exponential backoff with jitter in clients to spread reconnection load.
- **Incremental config propagation**: Some implementations (Envoy xDS) support incremental updates without full reload; prefer implementations that support hot restarts or delta xDS to avoid process-level restarts for route changes.
- **Stagger bulk updates**: When migrating hundreds of `HTTPRoute` resources, apply changes in batches with a reconciliation pause between batches rather than applying all at once, reducing the chance of a large config diff triggering a disruptive reload.
- **Monitor**: Track `upstream_cx_connect_fail` (Envoy) or equivalent metrics during deployments and set alerts on connection error rate spikes to catch thundering-herd events before they cause sustained outages.


---

## 🗓️ Added 2026-12-01 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-01 05:30 -->

### Q: How do you design and enforce multi-tenancy isolation on a shared Gateway, and what are the failure modes when isolation breaks down?

**Model Answer:**

Multi-tenancy on a shared `Gateway` relies on several layered controls:

- **Listener-level hostname restriction**: Each listener specifies `hostname` patterns; `HTTPRoute` resources can only bind to listeners whose hostname the route's `hostnames` field satisfies, preventing cross-tenant hostname squatting.
- **`ReferenceGrant` for cross-namespace backend access**: Without an explicit grant, a route cannot reference services in other namespaces, limiting blast radius.
- **`allowedRoutes` on the listener**: The `namespaces` selector (e.g., `selector` with label constraints) restricts which namespaces can attach routes to a given listener, enforced by the controller—not just RBAC.
- **RBAC on Gateway vs. HTTPRoute**: Platform teams own `Gateway` and `GatewayClass`; application teams own `HTTPRoute`. Kubernetes RBAC enforces this split, but it must be audited regularly.

**Failure modes to watch for:**
- A misconfigured `namespaces: {from: All}` on a listener silently allows any tenant to attach routes, potentially hijacking traffic via higher-priority match rules.
- Wildcard hostname listeners allow any `HTTPRoute` with a matching or more-specific hostname to bind, so tenants can intercept traffic intended for other teams if hostname ownership isn't validated externally (e.g., via admission webhooks).
- `PolicyAttachment` resources (e.g., auth policies) scoped to a Gateway may not automatically apply to all routes if the implementation's inheritance model is opt-in, leaving some tenant routes unprotected.
- Regularly audit `kubectl get httproutes -A` and cross-check `parentRef` bindings against expected listener ownership.

---

### Q: A downstream client reports that large file uploads (multipart, >100 MB) through an HTTPRoute intermittently fail with 413 or time out. How do you diagnose and resolve this?

**Model Answer:**

This is a classic body-size and timeout interaction problem at the proxy layer:

1. **Identify where the 413 originates**: Check whether it comes from the Gateway proxy (e.g., NGINX's `client_max_body_size`, Envoy's `max_request_bytes`) or from the application. Gateway-generated 413s appear in access logs with upstream connect time near zero.
2. **Check implementation-specific size limits**: Many Gateway API implementations do not expose a standard field for request body limits; they require vendor annotations or `ExtensionRef` policies (e.g., Envoy Gateway's `ClientTrafficPolicy` with `http.requestHeadersWithUnderscores` or body limit fields). Identify the correct extension for your implementation.
3. **Timeout chain**: Large uploads consume time against multiple independent timeouts—client idle timeout, backend request timeout (`HTTPRoute` `timeouts.request`), and any upstream connect timeout. Set `timeouts.request` to a value that accommodates the expected upload duration, and ensure backend readiness probes don't interfere.
4. **Buffering behavior**: Some implementations buffer the entire request body before forwarding (adds memory pressure and latency); others stream. For large uploads, prefer streaming mode if configurable, to avoid OOM on the proxy pod.
5. **Verify with controlled tests**: Use `curl --limit-rate` to simulate slow uploads and confirm which timeout fires first; use `ab` or `hey` with large payloads to confirm size-limit behavior.
6. **Document the gap**: This is an area where `HTTPRoute` has no standard field—you must accept implementation lock-in for body-size configuration or abstract it behind a `PolicyAttachment` CRD.

---

### Q: How does Gateway API's `HTTPRoute` interact with gRPC traffic, and what is the relationship between `HTTPRoute` and the newer `GRPCRoute` resource?

**Model Answer:**

- **gRPC over `HTTPRoute`**: gRPC uses HTTP/2 as its transport, so early Gateway API deployments routed gRPC by matching on the `:path` header (which encodes the service and method as `/package.Service/Method`) using `PathPrefix` or `Exact` matches on an `HTTPRoute` attached to an `HTTP` or `HTTPS` listener. This works but is semantically awkward and misses gRPC-specific concerns.
- **`GRPCRoute` (GA in v1.1)**: Introduced as a first-class resource that understands gRPC semantics. It allows matching on `service` and `method` fields directly, which is cleaner and enables implementations to apply gRPC-aware features (e.g., trailer-based status codes, gRPC health protocol integration, grpc-web transcoding).
- **Listener protocol**: `GRPCRoute` attaches to listeners with `protocol: HTTP` or `protocol: HTTPS` (not a new protocol type); the distinction is in how the proxy handles HTTP/2 framing and trailers.
- **Trade-off**: `GRPCRoute` requires implementation support (check `SupportedFeatures` in `GatewayClass` status). If your implementation supports it, prefer `GRPCRoute` for gRPC services because conflict resolution, precedence, and status conditions are defined in terms of gRPC-native match fields. Mixing `HTTPRoute` and `GRPCRoute` on the same listener is allowed; implementations must handle precedence between them.
- **Migration path**: Teams currently using `HTTPRoute` for gRPC should plan migration to `GRPCRoute` as implementations mature, since `HTTPRoute` path-based gRPC routing lacks observability hooks (e.g., per-method metrics) that `GRPCRoute`-aware implementations can provide.

---

### Q: Describe how you would conduct a blameless post-mortem and implement follow-up controls after a Gateway misconfiguration caused a production outage affecting multiple tenants on a shared Gateway.

**Model Answer:**

**Post-mortem process:**
- **Timeline reconstruction**: Pull Gateway controller logs, audit logs (`kubectl` API server audit trail), and ingress access logs to establish exactly when the misconfiguration was applied, when traffic impact began, and when it was detected vs. resolved. Correlate with deployment pipeline events.
- **Five whys on detection gap**: If the misconfiguration propagated silently (e.g., `Accepted: True` but wrong routing behavior), investigate why synthetic monitoring or smoke tests didn't catch it before user impact—this is often the deeper failure.
- **Blast radius analysis**: Enumerate which `HTTPRoute` resources were affected by identifying all routes attached to the misconfigured listener or Gateway, and cross-reference with error rate spikes per service in your APM tool.

**Follow-up controls:**
- **Admission webhooks / policy-as-code**: Deploy OPA/Gatekeeper or Kyverno policies that validate `Gateway` and `HTTPRoute` changes against a defined schema (e.g., block `namespaces: {from: All}` on shared Gateways, require `hostnames` to be set on all routes).
- **Change management gate**: Require `Gateway`-level changes (listener modifications, `GatewayClass` updates) to go through a separate approval pipeline from `HTTPRoute` changes, since the former have cross-tenant impact.
- **Canary validation stage**: After applying a `Gateway` config change in staging, run a synthetic request suite against all known hostnames before promoting to production.
- **Status-condition alerting**: Alert not just on error rates but on `HTTPRoute` condition changes (`Accepted` flipping to `False`, `ResolvedRefs` degraded) so control-plane-level misconfigurations are caught within minutes.
- **Document and share**: Write the post-mortem with the contributing teams; share the admission policies as reusable artifacts so other platform teams benefit—this is the "blameless" part made concrete.


---

## 🗓️ Added 2026-12-02 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-02 12:52 -->

### Q: How does Gateway API's `HTTPRoute` `sessionPersistence` field (introduced in experimental channel) differ from implementation-specific sticky session annotations, and what are its limitations?

The `sessionPersistence` field in the experimental channel provides a spec-level, implementation-agnostic way to request cookie- or header-based session affinity, eliminating the need for annotations like `nginx.ingress.kubernetes.io/affinity`. Because it lives in the route spec, it can be validated by admission webhooks, versioned, and reasoned about across implementations that advertise support for the `SessionPersistence` extended feature. However, the field is still experimental, so not all implementations support it, and those that do may differ in cookie scoping, TTL enforcement, and failover behavior when the target backend Pod disappears. Unlike annotation-based stickiness, there is no standard status condition that tells you whether the implementation actually honored the field—you must consult conformance reports or implementation docs. For production use, always test session distribution empirically and pair the field with a `SupportedFeatures` check against the `GatewayClass` to avoid silent no-ops.

---

### Q: A security audit flags that an Ingress resource exposes a `/metrics` path to the public internet because the team added it to a catch-all rule. How would you redesign this in Gateway API to prevent such leakage, and what policy primitives help?

The root cause is that catch-all Ingress rules make it easy to accidentally expose internal paths. With Gateway API you redesign by splitting routes by sensitivity: an external-facing `Gateway` (with a public `LoadBalancer` Service) only references `HTTPRoutes` that explicitly enumerate allowed paths, while internal paths are served by a separate internal `Gateway` bound to a private load balancer or cluster-internal IP. `ReferenceGrant` controls cross-namespace backend references, and you can attach a `SecurityPolicy` (vendor extension) or an OPA/Kyverno admission policy that rejects any `HTTPRoute` whose path matches `/metrics`, `/healthz`, or other internal prefixes on the external `GatewayClass`. Additionally, `NetworkPolicy` should be used as a defense-in-depth layer to restrict which pods can reach the metrics endpoint, independent of ingress routing. Regular conformance-gap reviews and GitOps diff checks on route manifests help catch accidental additions before they reach production.

---

### Q: Explain how you would diagnose and resolve a situation where a Gateway's data plane is correctly forwarding traffic, but the `HTTPRoute` status shows `ResolvedRefs: False` with reason `BackendNotFound`.

`ResolvedRefs: False / BackendNotFound` means the control plane cannot resolve at least one `backendRef` in the route—most commonly because the `Service` does not exist, is in a different namespace without a `ReferenceGrant`, or the `port` name/number does not match. Start by checking the exact `message` field of the condition (`kubectl get httproute -o jsonpath='{.status.parents}'`) for the specific backend that failed. Verify the `Service` name, namespace, and port match exactly (names are case-sensitive and port must match either `name` or `number`). If the backend is cross-namespace, confirm a `ReferenceGrant` exists in the backend's namespace granting permission to the route's namespace. A common gotcha is that the data plane continues forwarding to a previously cached endpoint list even after the condition turns false—this is implementation-defined and can mask the problem in traffic tests. Fix the reference or create the missing `ReferenceGrant`, then confirm both conditions `Accepted: True` and `ResolvedRefs: True` before closing the incident.

---

### Q: A platform team wants to enforce a global request timeout policy across all HTTPRoutes in a cluster without requiring every application team to set timeouts individually. What are the architectural options in Gateway API, and what are the trade-offs of each?

**Option 1 – `HTTPRoute` timeouts field per route:** Application teams set `timeouts.request` and `timeouts.backendRequest` in each route. This is fully spec-compliant and portable but requires policy-as-code enforcement (Kyverno/OPA) to ensure teams don't omit or exceed a maximum value; it doesn't scale well across hundreds of teams. **Option 2 – Gateway-level or listener-level timeout defaults via `PolicyAttachment` (vendor extension):** Implementations like Envoy Gateway support a `ClientTrafficPolicy` or `BackendTrafficPolicy` attached to the `Gateway` or listener that sets default timeouts for all downstream routes. This centralizes control but is implementation-specific and breaks portability. **Option 3 – Admission webhook / policy controller:** A validating webhook rejects any `HTTPRoute` that omits a timeout or exceeds the platform maximum, with a mutating webhook optionally injecting a default. This is implementation-agnostic but adds operational overhead for the webhook itself. **Option 4 – Service mesh fallback:** Push timeout enforcement into the mesh layer (e.g., Istio `VirtualService` or Linkerd `ServiceProfile`), which applies regardless of Gateway behavior. The trade-off is added mesh dependency and potential confusion when both layers enforce timeouts with different values. The recommended approach for most platform teams is Option 2 (if the implementation supports it) combined with Option 3 as a guardrail, with explicit documentation of which fields are platform-managed versus application-managed.


---

## 🗓️ Added 2026-12-03 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-03 17:01 -->

### Q: How does Gateway API's `HTTPRoute` interact with `BackendLBPolicy` and what load-balancing algorithms are supported, and what should you do when your implementation doesn't support the policy?

**Model Answer:**

`BackendLBPolicy` is an experimental Gateway API resource that attaches to a `Service` (via `targetRef`) and expresses desired load-balancing behavior—algorithm (RoundRobin, LeastRequest, Random, ConsistentHash), session persistence, and health-check hints. When an `HTTPRoute` backend references that `Service`, the implementation is expected to honor the policy. Key points an interviewer wants to hear:

- **Attachment model:** `BackendLBPolicy` uses the standard policy attachment pattern; it targets a `Service` directly, not an `HTTPRoute`, so it applies to any route that sends traffic to that Service.
- **Conformance reality:** `BackendLBPolicy` is in the *experimental* channel with no mandatory conformance requirement. If the implementation ignores it, the policy's status conditions will show `Accepted: False` or `Unresolved`—use those conditions to detect silent no-ops.
- **ConsistentHash caveats:** Hash-based algorithms require selecting a key (header, cookie, source IP). Misconfiguring the key (e.g., hashing on a header stripped upstream) silently degrades to uneven distribution.
- **Fallback strategy:** When the implementation doesn't support `BackendLBPolicy`, configure the equivalent behavior through implementation-specific means (e.g., NGINX `upstream` directives, Envoy `ClusterLoadAssignment`) and document the gap in your conformance matrix so the team knows what is and isn't portable.

---

### Q: A team configures a `Gateway` with a listener on port 443 and `certificateRefs` pointing to a Secret in another namespace, but TLS termination silently falls back to plaintext. What is the most likely cause and how do you diagnose it?

**Model Answer:**

The most likely cause is a missing or misconfigured `ReferenceGrant` allowing the `Gateway` namespace to read the Secret from the foreign namespace. Without it, the controller cannot access the Secret and may silently continue without TLS rather than rejecting the `Gateway`. Diagnosis steps:

1. **Check Gateway status conditions** – look for `ResolvedRefs: False` with reason `InvalidCertificateRef` or `RefNotPermitted`; some implementations emit a warning instead of hard-failing.
2. **Verify ReferenceGrant** – confirm a `ReferenceGrant` exists in the *Secret's* namespace granting the `Gateway` namespace permission to reference `Secrets`.
3. **Controller logs** – search for the Secret name; controllers often log at `warn` or `error` level when certificate resolution fails.
4. **TLS handshake inspection** – `openssl s_client -connect <host>:443` will immediately reveal if no certificate is presented or a self-signed fallback is served.
5. **Remediation:** Create the correct `ReferenceGrant`, or co-locate the Secret with the `Gateway` namespace using a secret synchronization tool (e.g., `external-secrets`, `kubernetes-replicator`) to avoid cross-namespace references entirely.

---

### Q: What is the difference between `Ingress` `ingressClassName` and Gateway API's `GatewayClass`, and what operational problems arise when both mechanisms coexist in the same cluster?

**Model Answer:**

`ingressClassName` is a string field on an `Ingress` resource that references an `IngressClass` object, which maps to a controller via the `controller` annotation. `GatewayClass` is a first-class cluster-scoped resource with a `controllerName` field, richer status conditions, and parameter references via `parametersRef`. Key differences and coexistence problems:

- **Ownership model:** `IngressClass` has no concept of accepted/rejected status visible to users; `GatewayClass` exposes `Accepted` conditions so you know if the controller is running and owns the class.
- **Parameter extensibility:** `GatewayClass.spec.parametersRef` allows implementation-specific cluster-wide config (e.g., default timeouts, infra provider settings); `IngressClass` has an equivalent `parameters` field but it's less consistently used.
- **Coexistence conflicts:** Running the same underlying proxy (e.g., NGINX) as both an Ingress controller and a Gateway API implementation can lead to duplicate data-plane instances, port conflicts on node ports, and confusing metric cardinality. Teams sometimes unknowingly route traffic through the wrong proxy because both watch `Service` endpoints.
- **Migration discipline:** Establish a clear deprecation timeline, use different controller names for Ingress vs Gateway API implementations, and use admission webhooks to block new `Ingress` resources once migration is complete, forcing teams onto `HTTPRoute`.

---

### Q: Describe how you would design a Gateway API-based canary release system that supports both header-based override routing (for internal QA) and percentage-based traffic splitting (for gradual rollout), simultaneously on the same hostname.

**Model Answer:**

This requires composing two `HTTPRoute` rules on the same hostname with correct precedence. Gateway API evaluates more-specific matches first, so place the header-based rule above the weight-based rule:

```yaml
rules:
- matches:
  - headers:
    - name: X-Canary
      value: "true"
  backendRefs:
  - name: svc-canary
    weight: 1        # effectively 100% when this rule matches
- matches:
  - path:
      type: PathPrefix
      value: /
  backendRefs:
  - name: svc-stable
    weight: 90
  - name: svc-canary
    weight: 10
```

Key design considerations:

- **Precedence guarantee:** The header match rule is more specific and wins for internal QA requests carrying `X-Canary: true`; all others fall through to the weight split.
- **Atomic weight adjustment:** Incrementing canary weight (10→25→50→100) requires patching a single `HTTPRoute`; pair with a GitOps pipeline and progressive delivery controller (Flagger, Argo Rollouts) that updates weights based on error-rate signals from your observability stack.
- **State leakage prevention:** Ensure the `X-Canary` header is stripped by the Gateway before reaching backends (using `RequestHeaderModifier`) so internal routing signals don't leak to application logic or external clients.
- **Rollback:** Dropping canary weight to 0 and removing the backend ref is near-instant; test this rollback path in staging under load to validate the implementation's reload behavior and in-flight request draining.


---

## 🗓️ Added 2026-12-04 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-04 22:19 -->

### Q: How does Gateway API's `HTTPRoute` handle header-based routing, and what are the gotchas when routing on headers injected by a previous proxy or sidecar?

`HTTPRoute` supports `headers` match conditions with `Exact` and `RegularExpression` types (the latter is an extended feature, not guaranteed by all implementations). Header matches are ANDed together within a rule, and rules are evaluated in order of specificity per the Gateway API conflict resolution spec. The critical gotcha is that headers injected by an upstream proxy (e.g., `X-Forwarded-For`, `X-Envoy-Downstream-Service-Cluster`) may or may not be present depending on where the Gateway sits in the request path, making routing assumptions fragile. A second gotcha is that header names are case-insensitive per HTTP/2 spec but implementations may differ on normalization, so `X-Custom-Header` and `x-custom-header` should be treated as equivalent but test this explicitly. If a sidecar or previous hop strips or rewrites the header before it reaches the Gateway listener, the route silently falls through to a less-specific rule rather than returning an error, making misconfiguration hard to detect without traffic-level tracing. Always validate header routing rules with synthetic requests that replicate the exact header state at the Gateway ingress point, not at the client.

---

### Q: A production incident reveals that a Gateway's backing LoadBalancer Service IP changed after a cloud provider event, breaking all DNS. Walk through how you design to prevent and recover from this.

The root cause is that LoadBalancer Service IPs are ephemeral in many cloud providers unless explicitly reserved. Prevention involves reserving a static external IP and binding it to the Service via `spec.loadBalancerIP` or provider-specific annotations (e.g., `cloud.google.com/load-balancer-ip` on GKE, `service.beta.kubernetes.io/aws-load-balancer-eip-allocations` on EKS). Use an external DNS controller (ExternalDNS) that watches Service and/or Gateway status and automatically reconciles DNS records, with a low TTL during migrations and a higher TTL during steady state. For Gateway API, the `Gateway.status.addresses` field is the authoritative source of the assigned IP; pipe ExternalDNS to watch this field rather than the backing Service directly where the implementation supports it. Recovery SLO should account for DNS propagation time, so keep TTLs at 60–300 seconds for ingress records. As a belt-and-suspenders measure, maintain a monitoring alert on `Gateway.status.addresses` changes rather than only monitoring HTTP error rates, so you catch IP changes before clients do.

---

### Q: What is the purpose of the `parentRef.namespace` field on an `HTTPRoute`, and what are the security and operational implications of cross-namespace route-to-gateway attachment?

By default, an `HTTPRoute` attaches to a `Gateway` in the same namespace, but setting `parentRef.namespace` allows cross-namespace attachment, enabling application teams to attach their routes to a shared infrastructure-owned Gateway. The security implication is that without additional controls, any team with RBAC permission to create `HTTPRoute` in their namespace could attach to any Gateway, effectively claiming listener resources they shouldn't own. Gateway API mitigates this through the `allowedRoutes` field on the `Gateway` listener, which lets the Gateway owner restrict which namespaces (by label selector, `Same`, or `All`) can attach routes. If `allowedRoutes` is too broad (e.g., `All`) and `ReferenceGrant` is not required (it isn't for route-to-gateway attachment—only for backend references), a misconfigured or malicious team can attach routes to production Gateways. Operationally, cross-namespace attachment complicates ownership tracing: use `kubectl get httproute -A -o jsonpath` or tooling that surfaces `parentRef.namespace` to audit which routes are attached to which Gateways. The recommended platform pattern is to restrict `allowedRoutes.namespaces.from: Selector` with a specific label (e.g., `gateway.example.com/allowed: "true"`) and enforce that label via admission policy.

---

### Q: Describe how you would diagnose and resolve a situation where an HTTPRoute reports `ResolvedRefs: True` but a subset of backends receive zero traffic despite being healthy.

Start by checking the `backendRef` weights: a weight of `0` is valid syntax and explicitly means "send no traffic here," so verify no weight was accidentally set to zero during a canary rollout. Next, confirm that the backend `Service` port name and number in the `backendRef` exactly match the `Service.spec.ports` entry—some implementations silently drop a backend reference if there is a name/number mismatch even when `ResolvedRefs` is `True` (the condition reflects whether the reference resolved, not whether traffic is flowing). Check the implementation's data-plane health checks: if the backend pods fail health probes at the proxy level (not Kubernetes readiness), the implementation may exclude them from the load-balancing pool without surfacing this in Gateway API status. Inspect implementation-specific resources—Envoy clusters via `envoy-admin`, Istio's `DestinationRule` endpoints, or NGINX upstream blocks—to see the actual upstream pool. Also verify that `NetworkPolicy` is not blocking traffic from the Gateway's pod CIDR to the backend pods on the specific port, since `ResolvedRefs` has no visibility into network-layer reachability. Finally, correlate proxy access logs with backend access logs to determine whether requests are being sent but dropped, or never sent at all, which distinguishes a data-plane routing bug from a network policy or backend application issue.


---

## 🗓️ Added 2026-12-05 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-05 22:09 -->

### Q: How does Gateway API's `HTTPRoute` handle traffic splitting across backends in different namespaces, and what RBAC and `ReferenceGrant` configuration is required to make it work safely?

An `HTTPRoute`'s `backendRef` can reference a `Service` in a different namespace by setting the `namespace` field, but this cross-namespace reference is only honoured if a `ReferenceGrant` exists in the *target* namespace explicitly granting the source `HTTPRoute`'s namespace permission to reference that `Service`. Without the grant, conformant implementations must refuse the reference and surface a `RefNotPermitted` condition on the route. From an RBAC perspective, the application team that owns the `HTTPRoute` needs write access only in their own namespace; the platform team controls the `ReferenceGrant` in the backend's namespace, preserving namespace boundary ownership. A common operational pitfall is granting too broadly—using a wildcard `from` or `to`—which silently allows any route in the cluster to send traffic to sensitive backends. You should audit `ReferenceGrant` objects with the same rigour as `ClusterRoleBinding`s. Additionally, weight-based splitting across namespaces compounds debuggability: a single broken cross-namespace `backendRef` causes its weight to effectively drop to zero, shifting load to remaining backends in ways that are hard to detect without inspecting per-backendRef status conditions.

---

### Q: A team wants to implement canary deployments using `HTTPRoute` where only requests carrying a specific cookie value go to the canary backend. Walk through the exact resource configuration and explain the precedence rules that apply.

You model this with two `HTTPRoute` resources (or two rules within one) attached to the same `Gateway` listener. The canary rule uses a `headers` match of type `Exact` on the `Cookie` header (e.g., `canary=true`) with a `backendRef` pointing to the canary `Service`; the stable rule has no header match and routes to the stable `Service`. Gateway API's conflict resolution mandates that more-specific matches win: a rule with both a path match *and* a header match is more specific than a rule with only a path match, so the canary rule is evaluated first. If both rules are in separate `HTTPRoute` objects attached to the same `Gateway` and hostname, specificity still determines precedence, but ties are broken by the route with the oldest `creationTimestamp`, then by namespace/name lexicographic order—so you must ensure the canary route is genuinely more specific, not just older. A key gotcha is that cookie matching operates on the raw `Cookie` header string; if a client sends multiple `Cookie` headers or a combined header with many values, the match behaviour is implementation-defined for substring vs. exact token matching, so validate against your specific implementation. Finally, roll-back is as simple as deleting or disabling the canary `HTTPRoute`, with no impact on the stable route's configuration.

---

### Q: What is the purpose of Gateway API's `infrastructure.parametersRef` on a `GatewayClass`, and how does it differ from the `parametersRef` on a `Gateway` itself? What are the operational risks of each?

`GatewayClass.spec.parametersRef` lets the *controller author* attach a cluster-scoped (or namespace-scoped, depending on the resource kind) configuration object that sets implementation-wide defaults and constraints—things like default timeout values, TLS cipher suites, or cloud load-balancer SKU. It is typically managed by the platform/infrastructure team and is opaque to application teams. `Gateway.spec.infrastructure.parametersRef` (introduced to give per-Gateway infrastructure configuration) lets individual Gateway owners customise provisioned infrastructure—for example, selecting a specific cloud LB annotation profile—without touching the shared `GatewayClass`. The key distinction is **scope**: `GatewayClass` parameters apply to all Gateways of that class, while `Gateway` parameters apply only to that instance, allowing self-service customisation within guardrails set by the class. Operational risks differ: a bad `GatewayClass` parameter change can silently reconfigure *every* Gateway in the cluster simultaneously, making blast radius enormous and rollback complex; a bad `Gateway`-level parameter only affects one Gateway but can cause drift between Gateways of the same class that becomes hard to audit. Neither field has a built-in admission webhook in the core API, so you must layer OPA/Kyverno policies to validate the referenced parameter objects before changes propagate.

---

### Q: Describe how you would diagnose and resolve a situation where an `HTTPRoute` is `Accepted` by the Gateway but requests return HTTP 404 from the Gateway itself (not the backend), even though the backend Pods are healthy.

A 404 returned *by the Gateway* (not proxied from the backend) means the Gateway's data plane has no matching route for the request—the control plane accepted the resource but the data plane either didn't reconcile it yet or the match criteria don't align with the actual request. Start by inspecting `HTTPRoute` status conditions: `Accepted: True` only means the route is syntactically valid and attached to a parent; `ResolvedRefs: True` confirms backends resolved; neither guarantees the data plane is programmed. Check the Gateway controller's logs for reconciliation errors or rate limiting. Next, verify the request's `:authority` / `Host` header exactly matches one of the `HTTPRoute.spec.hostnames` values—wildcard rules require the hostname to cover the request host, and a mismatch causes a 404 silently. Confirm the `parentRef` on the `HTTPRoute` matches the correct `Gateway` name, namespace, `sectionName`, and port; a wrong `sectionName` causes the route to attach to no listener, yet some implementations still mark it `Accepted`. Check if a conflicting route with higher specificity or older timestamp is shadowing this route's rules using `kubectl get httproute -A` and sorting by creation time. Finally, use the Gateway's debug/admin endpoint (e.g., Envoy's `/config_dump`) to verify the virtual host and route entry are present in the data-plane config, which definitively distinguishes a control-plane-only acceptance from a full data-plane programming failure.


---

## 🗓️ Added 2026-12-06 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-06 22:15 -->

### Q: How does Gateway API handle cross-namespace policy attachment with `targetRef`, and what prevents a malicious tenant from attaching a policy to a resource they don't own?

`PolicyAttachment` resources (e.g., `BackendTLSPolicy`, vendor-specific rate-limit policies) use a `targetRef` field that points to the resource being configured. The spec requires that a policy **must be in the same namespace as its target** for namespace-scoped resources; cross-namespace targeting is explicitly disallowed for most policy types to prevent privilege escalation. For cluster-scoped resources like `GatewayClass`, only cluster-scoped policies can attach. RBAC is the primary enforcement mechanism: tenants should only have `create`/`update` rights on policy kinds within their own namespace, so they cannot write a policy targeting another namespace's `HTTPRoute` or `Service`. Implementations are expected to reflect a `TargetNotFound` or `Invalid` condition on the policy if the target doesn't exist or is out of scope, giving operators visibility. The remaining risk is that a tenant *can* attach a policy to a `Gateway` listener they legitimately use but don't own—platform teams should audit policy objects across namespaces and use OPA/Kyverno admission rules to restrict `targetRef.kind` to namespace-local resources or specific allowed kinds.

---

### Q: What is the purpose of `AllowedRoutes` on a Gateway listener, and how do you use it to implement a "namespace ownership" model where application teams cannot attach routes to infrastructure-owned listeners?

`AllowedRoutes` controls which namespaces and route kinds a listener will accept `parentRef` attachments from. It has a `namespaces.from` field with three modes: `Same` (only the Gateway's namespace), `All` (any namespace), and `Selector` (namespaces matching a label selector). By setting `from: Selector` with a label like `gateway.io/allowed-tenant: "true"`, platform teams can whitelist only pre-approved namespaces, preventing arbitrary teams from binding routes. The `kinds` sub-field further restricts which route types (e.g., only `HTTPRoute`, not `TCPRoute`) are accepted. When a route's `parentRef` points to a listener that rejects it, the route's `Accepted` condition is set to `false` with reason `NotAllowedByListeners`, making the rejection auditable. The recommended ownership model is: platform team owns `Gateway` and sets restrictive `AllowedRoutes`; application teams own `HTTPRoute` objects in their namespaces; namespace onboarding (adding the label) is a controlled, audited step performed by the platform team via GitOps.

---

### Q: A team reports that after adding a second `HTTPRoute` for the same hostname, some previously working routes from the first `HTTPRoute` silently stopped matching. Walk through the conflict resolution rules and how you would diagnose this.

Gateway API conflict resolution for `HTTPRoute` follows a **specificity-then-precedence** model: more specific matches (longer paths, more header matches) win regardless of which `HTTPRoute` they come from; ties are broken by the oldest `HTTPRoute` (by `creationTimestamp`), and within the same resource by rule order. The silent failure happens when the new route's rules are *more specific* and "shadow" the original rules—not a true conflict, but expected behavior that surprises teams. Diagnosis steps: (1) `kubectl get httproute -A -o yaml` and compare `status.parents[].conditions`—look for `PartiallyInvalid` or `RouteReasonAmbiguous` conditions; (2) use `kubectl describe httproute` to read implementation-specific messages; (3) reconstruct the merged match table mentally or with `gwctl`/`ingress2gateway` tooling; (4) send test requests with `curl -v` and check `x-envoy-upstream-service-time` or similar headers to identify which backend responded. The fix is usually to consolidate conflicting rules into a single `HTTPRoute` owned by one team, or to use `AllowedRoutes` + namespace separation so routes cannot interfere. Document the tie-breaking rule in your platform runbook because it is non-obvious and the behavior varies slightly across implementations.

---

### Q: How do you safely rotate TLS certificates referenced by a Gateway listener's `certificateRefs`, and what are the risks of naive Secret replacement?

A Gateway listener's `certificateRefs` points to a Kubernetes `Secret` of type `kubernetes.io/tls`. Naive in-place replacement (`kubectl create secret tls ... --dry-run=client -o yaml | kubectl apply -f -`) atomically updates the Secret, but the Gateway controller must detect the change and reload the certificate—most implementations watch Secrets via informers and trigger a reload within seconds, but there is a brief window where the old cert is still served. Risks include: (1) **reload race**—if the controller is slow, some replicas may serve the old cert transiently; (2) **broken chain**—if you update the cert but not the CA bundle simultaneously, intermediate validation fails; (3) **permission drift**—if `ReferenceGrant` was scoped to the old Secret name and you create a new Secret with a different name, the grant must be updated first or the listener drops to `ResolvedRefs: False`. Safe rotation procedure: use cert-manager with `Certificate` resources so rotation is automated and atomic; configure `renewBefore` to rotate well before expiry; verify the new cert is live with `openssl s_client` against each Gateway replica's pod IP directly (bypassing load balancer) before declaring success; use `kubectl get gateway -o jsonpath='{.status.conditions}'` to confirm the listener returns to `Ready` after the reload. For zero-downtime guarantees, some implementations support dual-cert (old + new) during the overlap window—check your implementation's documentation.


---

## 🗓️ Added 2026-12-08 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-08 03:59 -->

### Q: How does Gateway API's `HTTPRoute` interact with Kubernetes `EndpointSlices` versus `Endpoints`, and what are the operational implications when a cluster still uses the legacy `Endpoints` API?

Gateway API implementations (and many modern Ingress controllers) prefer `EndpointSlices` over `Endpoints` because slices scale better with large replica counts — a single `Endpoints` object can exceed etcd's 1.5 MB size limit, causing routing failures at high scale. When a controller falls back to `Endpoints`, it may miss pods in clusters using dual-stack addressing or topology-aware hints, since those features are slice-only. Operationally, verify your controller's `--enable-endpoint-slices` flag (or equivalent) and ensure the `EndpointSliceProxying` feature gate is enabled in kube-proxy. If your cluster still runs legacy `Endpoints`, watch for silent truncation of backends beyond ~1,000 endpoints; switch to slices before hitting that ceiling. During migration, controllers may briefly observe stale data if they switch data sources mid-watch, so coordinate controller upgrades with low-traffic windows. Status conditions on the `HTTPRoute` will not surface this truncation, making it a hidden failure mode.

---

### Q: What is the difference between Gateway API's `TCPRoute` and `TLSRoute`, and when would you choose one over the other for a non-HTTP workload?

`TCPRoute` performs raw TCP proxying: the Gateway forwards bytes without inspecting L4/L7 content, so the backend receives the unmodified TCP stream — TLS, if present, is passed through opaquely. `TLSRoute` requires the client to perform TLS and uses SNI (Server Name Indication) extracted from the `ClientHello` to route to the correct backend *without terminating the session*; the backend still holds the private key. Use `TLSRoute` when you need SNI-based fan-out to multiple services on the same port (e.g., multiple database clusters) while preserving end-to-end encryption. Use `TCPRoute` when the protocol has no SNI concept (raw MySQL, Redis, SMTP pre-STARTTLS) or when you need to multiplex purely by port. A critical trade-off: `TLSRoute` gives you routing granularity but requires all backends to present valid certs; `TCPRoute` gives you none and is essentially a port forwarder. Neither supports application-layer features like header manipulation or retries — for those you must terminate TLS at the Gateway and use `HTTPRoute` or `GRPCRoute`.

---

### Q: A platform team wants to migrate dozens of Ingress resources to HTTPRoute without causing downtime. What is your migration strategy, and what failure modes must you plan for?

The safest approach is a parallel-stack migration: deploy Gateway API alongside the existing Ingress controller, route a small percentage of hostnames to `HTTPRoute` first, and validate before cutting over the rest. Concretely: (1) confirm your Ingress controller supports both APIs simultaneously or deploy a second controller; (2) create `Gateway`/`GatewayClass` objects and validate their `Programmed` status before touching any traffic; (3) migrate hostnames one at a time using DNS-level canaries (weighted records or short TTLs) so rollback is a DNS change, not a code push. Key failure modes: annotation semantics often have no direct `HTTPRoute` equivalent (e.g., NGINX `proxy-body-size`, custom auth snippets) — catalogue these before starting and use `BackendTLSPolicy`/`ExtensionRef` as replacements where available. Wildcard hostname conflicts between old `Ingress` and new `HTTPRoute` can cause precedence races if both controllers watch the same hostname. Watch for `ReferenceGrant` omissions when backends live in different namespaces — routes will silently lose backends. Post-migration, use conformance tests (`gateway-api` test suite) to validate behavioral parity, and keep the old `Ingress` objects in place but with `ingressClassName` changed to a no-op class until confidence is established.

---

### Q: How do you reason about Gateway API resource ownership and GitOps workflows when infrastructure teams manage `Gateway` objects and application teams manage `HTTPRoute` objects in separate repositories?

The Gateway API's layered ownership model maps naturally to GitOps: cluster-ops owns `GatewayClass` and `Gateway` in an infra repo; each application team owns their `HTTPRoute` (and optionally `ReferenceGrant`) in their app repo. The key operational discipline is decoupling: `HTTPRoute` references a `Gateway` by name/namespace but the Gateway team never needs to merge app PRs. Use `AllowedRoutes` with `namespaceSelector` labels so the Gateway automatically accepts routes from approved namespaces; onboarding a new team is a label addition, not a Gateway change. Failure modes in GitOps: drift detection tools (Flux, Argo CD) may flag `HTTPRoute` status fields as out-of-sync if the tool doesn't understand that status is controller-written, not GitOps-managed — configure health checks to ignore `.status` subresources. Circular dependency risk: an `HTTPRoute` in repo A references a `Secret` via `ReferenceGrant` in repo B; if B deploys after A, routes will temporarily show `BackendNotFound`. Solve with deployment ordering (sync waves in Argo CD) or by making `ReferenceGrant` part of the infra repo. Audit trails are cleaner than with Ingress annotations because each team's blast radius is scoped to their own namespace and repo.


---

## 🗓️ Added 2026-12-09 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-09 01:09 -->

### Q: How does Gateway API's `HTTPRoute` `filters` field interact with backend `weight` during traffic splitting, and what happens to filter execution when a request is routed to a specific weighted backend?

Filters defined at the **route level** (under `spec.rules[].filters`) execute once before backend selection occurs, while filters defined at the **backend level** (under `spec.rules[].backendRefs[].filters`) execute only for the specific backend that wins the weighted selection. This distinction matters significantly for mutations: a route-level `RequestHeaderModifier` affects all backends uniformly, whereas a backend-level one lets you inject differentiated headers—useful for canary builds that need a `X-Canary: true` header. A common mistake is placing a `RequestRedirect` filter at the backend level; most implementations treat this as invalid because a redirect terminates routing before a backend is selected, and conformant implementations should reject or ignore it. During weighted splitting, the implementation performs a probabilistic selection across backend weights first, then executes that backend's filters; the two-stage model means order of operations in your YAML is not purely top-down. When debugging unexpected header values, always check whether a filter is route-scoped or backend-scoped—implementations vary on how they surface this in status conditions. The conformance tests cover route-level filters well but backend-level filter coverage is thinner, so test your specific implementation.

---

### Q: A team notices that their Gateway's backing LoadBalancer Service IP changes after a Terraform plan is applied, causing a brief DNS gap. How do you architect Gateway API resources to make external IP assignment stable and predictable?

The root cause is typically that the `Gateway` resource is being destroyed and recreated (rather than updated in place) because a field the controller considers immutable changed, forcing the cloud provider to provision a new load balancer. The first mitigation is to **decouple the LoadBalancer lifecycle from the Gateway spec**: use `infrastructure.parametersRef` or a provider-specific annotation to pin the load balancer to a pre-allocated static IP (e.g., `cloud.google.com/load-balancer-ip` on GKE, or an AWS EIP allocation). Second, treat the `Gateway` resource as long-lived infrastructure managed by a separate Terraform workspace or Helm release, and forbid in-place recreation via policy (OPA/Kyverno can block `DELETE` on `Gateway` resources outside a break-glass process). Third, use a low TTL on the DNS record pointing to the Gateway IP combined with a health check so that if an IP does change, propagation is fast. For multi-region setups, front the Gateways with a global anycast layer (AWS Global Accelerator, GCP Global LB) that absorbs regional IP churn. Finally, monitor the `Gateway` status `addresses` field in your alerting pipeline—a change in that field should trigger an immediate page, not just a log entry.

---

### Q: What is the purpose of Gateway API's `infrastructure.annotations` and `infrastructure.labels` fields on a `Gateway`, and what are the security risks of allowing tenants to set arbitrary values there?

`infrastructure.annotations` and `infrastructure.labels` on a `Gateway` are passed through by the controller to the underlying cloud or infrastructure resources it provisions—typically the backing `Service`, load balancer, or node port object. This allows platform teams to attach cloud-provider-specific behavior (e.g., AWS NLB scheme annotations, GCP backend service labels for billing attribution) without embedding cloud-specific logic into the `GatewayClass` parameters. The security risk is significant in multi-tenant contexts: if tenants can write arbitrary annotations, they can inject values like `service.beta.kubernetes.io/aws-load-balancer-internal: "false"` to force a public endpoint on a previously internal Gateway, or set labels that match a `NetworkPolicy` selector they should not control. Mitigation strategies include:
- **Admission webhooks** (Kyverno `validate` or OPA) that allowlist permissible annotation keys and reject unknown ones.
- Making `Gateway` resources platform-team-owned only; tenants interact solely with `HTTPRoute`.
- Using `GatewayClass` `parametersRef` to centralize cloud-specific configuration so tenants never need to touch `infrastructure.*` at all.
Audit any `RoleBinding` that grants `patch` or `update` on `Gateway` resources—this is effectively infrastructure-level access and should not be tenant-scoped.

---

### Q: Describe how you would diagnose and resolve a situation where an `HTTPRoute` is `Accepted` by the Gateway but specific path matches silently return 404 for only a subset of paths.

Start by isolating whether the 404 originates from the **Gateway/proxy layer** or from the **backend**: check response headers for a server signature (e.g., `server: envoy` versus your app framework) and look for `x-envoy-upstream-service-time` being absent, which indicates the proxy itself returned the 404. Next, `kubectl get httproute -o yaml` and inspect `status.parents[].conditions`—look for `PartiallyInvalid` or `ResolvedRefs: False` conditions that may only affect specific rules, not the whole route. Common root causes include:
- **Path match conflict**: a more-specific route in another namespace winning precedence and returning 404 from its backend.
- **Trailing-slash mismatch**: `PathPrefix: /api` matches `/api/foo` but not `/api` itself without a trailing slash on some implementations.
- **`URLRewrite` stripping the path prefix incorrectly**, causing the backend to receive `/` instead of `/v2/resource`.
- **Weight set to 0** on one `backendRef` while another has 100, causing all traffic to go to a single backend that doesn't serve those paths.
Use `kubectl exec` to send `curl` requests directly to the backend Pod bypassing the Gateway to confirm the backend serves the path, then use the implementation's debug API (e.g., Envoy's `/config_dump` endpoint or `envoy-gateway` control plane logs) to inspect the generated virtual host and route table. Resolve by correcting the conflicting route's specificity, fixing the rewrite filter, or adjusting weights—and add conformance integration tests that assert 200 on each path before promoting to production.


---

## 🗓️ Added 2026-12-10 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-10 05:28 -->

### Q: How does Gateway API's `HTTPRoute` behave when a backend `Service` is deleted and later recreated, and what are the operational risks during the window of unavailability?

When a referenced `Service` is deleted, a conformant implementation must stop forwarding traffic to it immediately; the `HTTPRoute` status will reflect a `ResolvedRefs` condition of `False` with reason `BackendNotFound`. Traffic routed to that backend returns 503 (or the implementation's configured error code) until the `Service` is recreated and the controller reconciles. Key operational risks include:

- **Split-weight amplification**: If the route splits traffic 50/50 and one backend disappears, some implementations redistribute weight to remaining backends while others continue sending 503s for the missing share—behavior varies by implementation, so you must validate it.
- **Status lag**: The `ResolvedRefs` condition may not update instantly; short-lived `Service` churn (e.g., during a Helm rollback) can cause a brief window where the controller hasn't reconciled and traffic still attempts to reach the missing endpoints.
- **Recreation race**: If the `Service` is recreated with a different `ClusterIP` (non-headless), implementations that cache the old IP may need a full reconcile cycle before traffic resumes.
- **Mitigation**: Use `PodDisruptionBudgets`, pre-create `Service` objects before `Deployment` teardown, and monitor `httproute` status conditions in CI/CD pipelines to gate deployments.

---

### Q: What is the difference between attaching a policy via `targetRef` to a `Gateway` versus to an `HTTPRoute`, and how do you reason about policy scope and precedence conflicts in a multi-tenant cluster?

Attaching a `Policy` (e.g., `BackendTLSPolicy`, vendor timeout policy) to a `Gateway` expresses intent that the policy applies to all traffic flowing through that gateway, acting as a cluster- or infrastructure-scoped default. Attaching to an `HTTPRoute` scopes the policy to routes owned by an application team, enabling per-route customization. The Gateway API specification defines a **hierarchy**: more-specific attachments (Route-level) should override less-specific ones (Gateway-level), but this is **implementation-defined**—not all controllers implement merging or override semantics consistently. Operational risks:

- **Silent wins**: An infrastructure team applies a 30 s timeout at the `Gateway`; a tenant applies 10 s at their `HTTPRoute`. If the implementation picks the Gateway policy, the tenant's tighter SLO is silently ignored with no status feedback.
- **Conflict detection**: Look for `PolicyAffected` or `Conflicted` conditions on the policy objects; not all implementations surface these.
- **Defense**: Document the precedence rules of your chosen implementation, enforce only one attachment point per policy type per route in OPA/Kyverno, and require platform team sign-off on Gateway-level policies.
- **Future standardization**: The `MergeType` and hierarchy semantics are actively evolving in the Gateway API spec; pin to a known-conformant implementation version and test on upgrade.

---

### Q: A team reports that canary traffic weights (e.g., 95/5 split between stable and canary backends) are not respected under low request volumes—the actual split is highly variable. What are the root causes and how do you address them?

Weight-based splitting in `HTTPRoute` is implemented per-connection or per-request depending on the proxy; for low-volume traffic (e.g., 20 req/min), statistical variance dominates regardless of algorithm. Specific root causes:

1. **Connection-level load balancing**: Some implementations balance per TCP connection (keepalive pooling), not per HTTP request. A single long-lived connection pinned to the canary backend skews the ratio.
2. **Small integer rounding**: Weights of 95/5 with small concurrency may round to 20/1 in bucket allocation, introducing drift.
3. **Health-check side effects**: Active health probes count as requests in some implementations, inflating the canary's apparent share.
4. **Mitigation strategies**:
   - Switch to implementations that support per-request (L7) balancing explicitly (e.g., Envoy-based, which uses a weighted round-robin per stream).
   - Increase synthetic load in staging to validate split accuracy at scale before production.
   - Use `RequestMirror` for 0-weight shadowing instead of live splitting when canary traffic is meant only for observability.
   - Instrument by emitting backend labels in access logs and computing rolling averages over ≥500 requests before concluding the split is broken.

---

### Q: How do you approach capacity planning and resource limits for the Gateway control plane (the controller/operator) and data plane (the proxy pods) separately, and what signals indicate each is saturating?

The **control plane** (the controller reconciling Gateway API objects) and **data plane** (the envoy/nginx/etc. pods forwarding traffic) have distinct saturation signals and scaling axes.

**Control plane saturation signals**:
- Increasing `controller_reconcile_duration_seconds` latency or queue depth in controller metrics.
- Rising time between an `HTTPRoute` creation and its `Accepted` condition becoming `True` (measure via status watch).
- OOMKilled controller pods when managing thousands of routes or large TLS secret sets.
- **Remediation**: Increase controller memory, shard by `GatewayClass` across multiple controller instances, or reduce reconcile frequency with rate limiting flags.

**Data plane saturation signals**:
- Proxy CPU throttling (CFS throttle ratio > 5%), indicating request processing is CPU-bound.
- `upstream_rq_pending_overflow` (Envoy) or equivalent—connection queue exhaustion causing 503s.
- P99 latency inflation without backend latency change (proxy queuing).
- **Remediation**: Horizontal scale via `HPA` on the Gateway proxy `Deployment`, tune worker thread counts, and right-size connection pool parameters.

**Key design principle**: Keep control plane and data plane resource quotas in separate `ResourceQuota`/`LimitRange` namespaces; a control plane OOM should never starve proxy pods of resources. Use VPA in recommendation mode on both independently, and load-test at 2× expected peak to establish the saturation knee before production launch.


---

## 🗓️ Added 2026-12-11 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-11 07:27 -->

### Q: How does Gateway API's `HTTPRoute` behave when multiple `parentRefs` point to listeners on the same `Gateway` but different ports, and what are the operational implications of attaching a single route to several listeners simultaneously?

A single `HTTPRoute` can reference multiple listeners via multiple `parentRefs` entries, each optionally specifying a `sectionName` or `port`. The implementation attaches the route independently to each listener, so traffic on port 80 and port 443 can both be served by the same route object. Status conditions are reported per `parentRef`, meaning a route can be `Accepted` on one listener and `NotAllowed` on another in the same status block. Operationally, this is powerful for HTTP→HTTPS redirect patterns (one route handles port 80 with a `RequestRedirect`, the same or a sibling route handles port 443), but it creates confusion when reviewers assume a single `Accepted` condition means all listeners are healthy. Teams should explicitly check `.status.parents` for every `parentRef` entry in CI or GitOps pipelines. A common pitfall is omitting `sectionName`, which causes the route to attach to all matching listeners, producing unexpected behavior when a new listener is added to the `Gateway` later.

---

### Q: What is the difference between Gateway API's "Standard" and "Experimental" release channels, and how should a platform team decide which channel to adopt for production workloads?

Gateway API resources and fields are graduated through two channels: **Standard** (stable, included in the main CRD bundle, subject to strict compatibility guarantees) and **Experimental** (additional CRDs and fields that may change or be removed before promotion). Features like `sessionPersistence`, `BackendLBPolicy`, and `HTTPRoute` timeout extensions have lived in Experimental before graduating. For production, teams should restrict themselves to Standard channel resources unless a specific Experimental feature is required, and in that case they should pin the CRD version and have a rollback plan. Implementing an Experimental field that is later renamed or removed can cause silent drops—implementations ignore unknown fields, so the feature simply stops working after a CRD upgrade without an error. A pragmatic approach is to track the Gateway API changelog's "graduation" section and treat Experimental fields as feature flags that need explicit re-evaluation on every Gateway API minor release. Teams should also validate that their chosen implementation supports the Experimental feature, since conformance tests for Experimental features are optional.

---

### Q: A team reports that an `HTTPRoute` correctly serves traffic, but after adding a `ResponseHeaderModifier` filter to inject a `Strict-Transport-Security` header, some clients still do not receive the header. How do you systematically diagnose this?

Start by confirming the filter is syntactically valid and the route status shows no `InvalidFilter` condition, since implementations that cannot process a filter may either drop it silently or reject the whole route depending on their conformance level. Use `curl -v` or a raw HTTP client directly against the Gateway's external IP (bypassing any CDN or intermediate proxy) to check whether the header appears at the wire level. If the header is absent at the Gateway but the route is `Accepted`, check whether the implementation applies `ResponseHeaderModifier` before or after any compression or response-streaming path, as some Envoy-based implementations flush headers before filter processing completes for streaming responses. If a CDN sits in front of the Gateway, it may strip or cache responses without the header. Also verify that the filter is on the correct route rule—`HTTPRoute` filters are per-rule, not per-route, so a route with multiple rules requires the filter on each relevant rule. Finally, check for conflicting `PolicyAttachment` resources (e.g., a `HTTPRouteFilter` or vendor extension) that may overwrite the header downstream.

---

### Q: How do you reason about and handle the "split-brain" condition in Gateway API where the Gateway controller and the data plane (e.g., Envoy) have diverged—the control plane reports a route as programmed, but the data plane still serves stale configuration?

This divergence typically surfaces as `Programmed: True` on the `Gateway` and `ResolvedRefs: True` on the `HTTPRoute`, yet live traffic behaves according to old config. First, check the data-plane's own admin/debug endpoint (e.g., Envoy's `/config_dump` or `/clusters`) to compare the actual upstream clusters and route table against what the control plane intends. Causes include: a stalled xDS push (control plane queued but never ACKed by Envoy due to a network partition or version mismatch), an Envoy instance that failed to restart after a config error and is running with a cached static config, or a rolling update where new Pods got the new config but old Pods still serve traffic. Mitigation strategies include setting aggressive xDS NACK timeouts and surfacing them as `GatewayCondition` failures, monitoring the `envoy_control_plane_connected_state` and `envoy_control_plane_pending_requests` metrics, and implementing a readiness probe on data-plane Pods that validates xDS sync state before accepting traffic. Operationally, treat status conditions as "last known good control-plane view" rather than a guarantee of data-plane state, and add synthetic end-to-end probes (e.g., Blackbox Exporter hitting a canary path) as the authoritative health signal.


---

## 🗓️ Added 2026-12-12 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-12 07:23 -->

### Q: How does Gateway API's `HTTPRoute` handle query parameter matching, and what are the limitations and pitfalls compared to header-based routing?

**Answer:**

Gateway API's `HTTPRoute` supports `queryParams` match fields with `Exact` and `RegularExpression` (experimental) types, allowing routing decisions based on URL query parameters. Key points an interviewer wants to hear:

- **Specification**: Each `queryParams` entry specifies a `name` and `value`; all entries in a match must be satisfied (AND semantics), and they are case-sensitive by default.
- **No wildcard or prefix match**: Unlike headers, there is no `PathPrefix`-style query param match; teams needing fuzzy matching must use `RegularExpression` type if the implementation supports the experimental channel.
- **Ordering and canonicalization risk**: Query parameter order in URLs is not guaranteed by HTTP specs; some implementations normalize before matching, others do not. Test implementation-specific behavior—a param appearing twice (e.g., `?a=1&a=2`) may match only the first or fail entirely.
- **Caching interference**: CDNs and reverse proxies between the client and Gateway may strip, reorder, or encode query parameters, making query-based routing unreliable for external traffic; header-based routing is generally more stable.
- **Security surface**: Routing on query parameters can expose the routing logic to manipulation by end users; header-based routing (with injected headers at the mesh or ingress level) is harder to spoof when properly secured.
- **Conflict resolution**: Two routes with identical hostname/path but different `queryParams` matches are not considered conflicting by the spec; both can coexist, and specificity rules do not explicitly rank query params—implementations may differ on precedence, so test thoroughly.

---

### Q: A team reports that an `HTTPRoute` attached to a `Gateway` works in staging but `502 Bad Gateway` errors appear in production for the same manifest. How do you systematically diagnose this?

**Answer:**

A `502` from the Gateway means the data plane reached the backend but received an invalid response or a connection error—the route itself is accepted. Systematic diagnosis:

1. **Check `HTTPRoute` and `Gateway` status conditions**: Confirm `ResolvedRefs` is `True` and all `backendRefs` resolve; a `502` with healthy status conditions points to data-plane connectivity, not config.
2. **Verify backend reachability from the Gateway pod**: `kubectl exec` into a Gateway pod and `curl` the backend `ClusterIP:port` directly—this isolates whether NetworkPolicy, pod readiness, or service misconfiguration is the issue.
3. **Compare environments**: Check if production backend `Service` port names, protocol annotations (`appProtocol`), or TLS settings differ from staging—a mismatch (e.g., backend expects HTTP/2 but Gateway sends HTTP/1.1) causes `502`.
4. **BackendTLSPolicy**: If production uses `BackendTLSPolicy` for mTLS to backends and the backend certificate has rotated or the CA bundle reference is stale, the TLS handshake fails with a `502`.
5. **Resource limits and timeouts**: Production backends under load may exceed Gateway-configured upstream timeouts; check `HTTPRoute` `timeouts.backendRequest` and Gateway access logs for upstream response time.
6. **NetworkPolicy and security groups**: Production often has stricter NetworkPolicy; verify ingress rules on backend pods allow traffic from the Gateway pod's namespace/IP range.
7. **Drain the signal from logs**: Enable Gateway access logs (implementation-specific) filtering on `502`s; the upstream error code field (e.g., `UC`, `UF` in Envoy) pinpoints connection reset vs. protocol error vs. timeout.

---

### Q: What is the purpose of `HTTPRoute` `parentRef.sectionName` versus attaching to the `Gateway` as a whole, and how does listener-level TLS mode interact with what an `HTTPRoute` can configure?

**Answer:**

`parentRef.sectionName` pins an `HTTPRoute` to a **specific named listener** on a `Gateway`, rather than matching any listener whose criteria the route satisfies. This matters because:

- **Precision and security**: Without `sectionName`, the route may bind to multiple listeners (e.g., both port 80 and port 443), potentially exposing HTTP where only HTTPS was intended. Explicit `sectionName` makes the binding deterministic.
- **Listener TLS mode constraints**: A listener with `tls.mode: Terminate` handles TLS itself and presents plain HTTP to `HTTPRoute` backends—`HTTPRoute` has no knowledge of the original TLS session. A listener with `tls.mode: Passthrough` **cannot** attach `HTTPRoute` at all; it requires `TLSRoute`. Attempting to attach an `HTTPRoute` to a `Passthrough` listener causes a `NotAllowed` status condition.
- **Multiple listeners, same port**: A `Gateway` can have multiple listeners on the same port differentiated by `hostname` and TLS cert. Using `sectionName` lets a route bind to exactly the right listener (e.g., `api.example.com` with its own cert) without ambiguity.
- **Status feedback**: When `sectionName` is specified, the `HTTPRoute` status `parents` array reports a condition per listener, making it easy to see which listener accepted or rejected the route and why.
- **Operational best practice**: Always specify `sectionName` in production to avoid unintended listener binding when `Gateway` listeners are added or changed over time.

---

### Q: How would you design Gateway API resources for a platform that needs to support both internal (VPC-only) and external (internet-facing) traffic for the same application, and what are the security controls you would enforce?

**Answer:**

The standard pattern is **two separate `Gateway` objects** provisioned by two separate `GatewayClass` implementations (or the same implementation with different `parametersRef` infrastructure configs):

- **External Gateway**: Backed by an internet-facing load balancer; listeners restricted to port 443 with valid public TLS certificates. `AllowedRoutes` scoped to a dedicated `external-routes` namespace label so only approved teams can attach routes.
- **Internal Gateway**: Backed by an internal/private load balancer (VPC-only); separate `GatewayClass` or `parametersRef` that sets the cloud LB scheme to `internal`. `AllowedRoutes` scoped to `internal-routes` namespace label.
- **HTTPRoute assignment**: Application teams create routes in their own namespaces with `parentRef` pointing to the appropriate `Gateway` and `sectionName`. `ReferenceGrant` is not needed if routes are in `AllowedRoutes`-matching namespaces.
- **Policy separation**: Attach a stricter `HTTPRoute`-level rate limiting and WAF policy (via implementation-specific `PolicyAttachment`) only to the external Gateway paths; internal paths can be more permissive.
- **NetworkPolicy enforcement**: Back internal Gateway pods with NetworkPolicy that denies traffic from outside the VPC CIDR, providing defense-in-depth even if a misconfigured route is accidentally attached to the wrong Gateway.
- **GitOps segregation**: Store external and internal `Gateway` manifests in separate repos or Kustomize overlays with different approver RBAC, so a PR to expose an internal service externally requires explicit review.
- **Audit and drift detection**: Use OPA/Gatekeeper or Kyverno policies to prevent `HTTPRoute` resources in non-approved namespaces from referencing the external `Gateway`, catching misconfiguration before it reaches production.


---

## 🗓️ Added 2026-12-13 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-13 05:49 -->

### Q: How does Gateway API's `HTTPRoute` handle the `ObservedGeneration` field on status conditions, and why is it critical for detecting stale or unreconciled configuration in GitOps pipelines?

**Key points an interviewer wants to hear:**

- Each condition in `HTTPRoute.status.parents[*].conditions` includes `observedGeneration`, which reflects the `metadata.generation` of the resource at the time the controller last reconciled it.
- If `observedGeneration` < `metadata.generation`, the controller has not yet processed the latest spec change—status conditions may describe an outdated configuration, not the current one.
- In GitOps pipelines (Argo CD, Flux), health checks that only look at `Ready: True` without validating `observedGeneration` will falsely report success immediately after a commit, before the controller has acted.
- Correct health assessment: compare `status.parents[*].conditions[*].observedGeneration == metadata.generation` AND the condition type `Accepted` and `ResolvedRefs` are both `True`.
- This is especially dangerous during canary rollouts: a weight change in an `HTTPRoute` may appear "healthy" in CI while the data plane still carries the old weights.
- Controllers that are crashlooping or overwhelmed will stall `observedGeneration`, making this field a reliable canary for controller health beyond just the route itself.
- Operational practice: add `observedGeneration` checks to admission webhooks or CD pipeline gates; alert when the gap persists beyond a threshold (e.g., 60 seconds).

---

### Q: What are the operational implications of `Gateway` listener `hostname` wildcards, and what conflicts arise when combining wildcard and exact hostname listeners on the same port?

**Key points an interviewer wants to hear:**

- A listener `hostname` of `*.example.com` matches any single-label subdomain; a bare `*` or omitted hostname matches all hostnames. These are not regex—they follow RFC 1123 wildcard rules.
- Conflict rule (per spec): a more specific hostname always wins. An `HTTPRoute` with `hostnames: ["api.example.com"]` will bind to an exact-match listener over a wildcard listener, even if both are on the same port.
- If two listeners have the same specificity (e.g., both are `*.example.com`) on the same port, the `Gateway` enters a `ListenerConflict` condition; implementations must mark one or both listeners as invalid.
- Routes binding to a wildcard listener inherit that listener's TLS certificate, which must be a wildcard cert or SANs must cover matched hostnames—mismatches cause `ResolvedRefs: False` with reason `InvalidCertificateRef`.
- A common pitfall: a platform team adds a new exact-hostname listener for `api.example.com` but forgets to move the `HTTPRoute`'s `parentRef.sectionName`—the route silently continues attaching to the wildcard listener, bypassing tighter policies on the exact listener.
- Operational practice: audit `status.listeners[*].attachedRoutes` counts after any listener change; unexpected drops indicate routes that stopped binding.

---

### Q: A team reports that an `HTTPRoute` match with `method: GET` works correctly, but after adding an identical rule for `method: POST` to the same path, POST requests return 404. How do you diagnose and resolve this?

**Key points an interviewer wants to hear:**

- Gateway API `HTTPRoute` rule evaluation is **ordered**: rules are evaluated top-to-bottom within a route, and the first matching rule wins. A `GET` rule placed before a more specific or equal `POST` rule will not shadow `POST` because method is an independent match axis—but rule order still matters if one rule omits the method match entirely.
- The most likely cause: an earlier rule matches the same path **without** a method constraint (catching all methods), so `POST` requests match that rule first and are forwarded to a backend that returns 404 or rejects the method.
- Diagnosis steps: inspect `HTTPRoute.spec.rules` order; check if any earlier rule has only a `path` match with no `method` field (which acts as a wildcard); use the implementation's access logs or Envoy's `x-envoy-upstream-service-time` to identify which rule is actually matching.
- Resolution: reorder rules so more-specific matches (method + path) appear before less-specific ones, or consolidate into a single rule with multiple `matches` entries if the backends are the same.
- A secondary cause: the implementation does not support method matching (it is in the "extended" conformance tier, not "core"). Verify conformance with the implementation's docs; some controllers silently ignore unsupported match fields.
- Validation: use `kubectl exec` with `curl -X POST` from within the cluster against the Gateway's internal address, bypassing any external firewall rules, to isolate the routing layer.

---

### Q: How do you design a Gateway API architecture for a SaaS platform where each customer tenant gets an isolated subdomain (`tenant-a.platform.io`) but shares a single `Gateway`, and how do you prevent cross-tenant traffic leakage or policy escape?

**Key points an interviewer wants to hear:**

- **Listener-per-tenant vs. shared wildcard listener**: a wildcard listener (`*.platform.io`) reduces listener count and simplifies cert management (wildcard cert), but all tenant `HTTPRoute`s share the same listener policy surface. Per-tenant listeners provide stricter policy isolation but scale poorly beyond ~100 tenants (many implementations have limits).
- **Namespace isolation**: place each tenant's `HTTPRoute` in a dedicated namespace; use `Gateway.spec.listeners[*].allowedRoutes.namespaces.from: Selector` with a label selector to restrict which namespaces can bind, preventing a rogue tenant from attaching to another tenant's listener section.
- **`ReferenceGrant` discipline**: never issue blanket cross-namespace `ReferenceGrant`s; each tenant's namespace should only grant access to their own backends. Audit grants with `kubectl get referencegrant -A`.
- **Policy isolation**: attach rate-limiting and auth policies at the `HTTPRoute` level per tenant rather than at the `Gateway` level, so a misconfigured tenant policy cannot affect others. Use `PolicyAttachment` targeting the route, not the gateway.
- **Hostname binding enforcement**: set `HTTPRoute.spec.hostnames` explicitly to the tenant's subdomain; the Gateway controller should reject routes that claim hostnames outside their `AllowedRoutes` scope—validate this with admission webhooks or OPA/Kyverno policies.
- **Traffic leakage testing**: in pre-production, verify that `curl -H "Host: tenant-b.platform.io"` from tenant-A's pod returns 404 or 403, not tenant-B's content; automate this as a cross-tenant boundary test in CI.
- **Audit surface**: regularly reconcile `status.listeners[*].attachedRoutes` counts and diff against expected tenant-route mappings; unexpected route attachments are an early signal of misconfiguration or attempted escape.


---

## 🗓️ Added 2026-12-14 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-14 05:27 -->

### Q: How does Gateway API's `HTTPRoute` handle the ordering and precedence of multiple match rules within a single route, and what bugs arise when developers assume top-down priority?

**Model Answer:**

Gateway API specifies a **deterministic precedence algorithm** for match selection—it does *not* simply use "first match wins" like NGINX location blocks. The specification mandates that more specific matches win, ranked in this order:
1. Longest **hostname** match
2. Longest **path** match (Exact > PathPrefix by length > RegularExpression)
3. **Method** match present vs. absent
4. Number of **header** matches (more headers = higher precedence)
5. Number of **query parameter** matches

A common bug: developers place a broad `PathPrefix: /api` rule above a specific `Exact: /api/health` rule, assuming order matters, but the implementation correctly routes `/api/health` to the more-specific match regardless of rule position. The danger is that behavior *looks* correct until a team switches implementations or upgrades, where a subtly different reading of the spec causes a regression. Teams should write conformance tests explicitly exercising match overlap, never rely on rule ordering for correctness, and treat match specificity as the only authoritative signal.

---

### Q: A team exposes a WebSocket service via an `HTTPRoute` and reports that connections drop every 60 seconds. What is your diagnostic and resolution approach?

**Model Answer:**

WebSocket connections are long-lived HTTP/1.1 upgrades; the 60-second drop is a classic **idle timeout** symptom at one of several layers:

- **Gateway/proxy timeout**: Most implementations default HTTP idle or read timeouts to 60 s. Check the `GatewayClass` parametersRef config or implementation-specific policy (e.g., Envoy Gateway's `ClientTrafficPolicy`, GKE's `BackendConfig`) for `idleTimeout` / `connectionIdleTimeout` settings.
- **Cloud LB timeout**: The backing cloud LoadBalancer Service may impose its own 60 s TCP idle timeout (AWS NLB default is 350 s, but ALB is 60 s). Annotate the Service or configure via `infrastructure.annotations` on the Gateway.
- **Upstream keepalive**: The backend Pod may close idle connections after 60 s.

Resolution path:
1. Increase the idle/read timeout in the implementation's policy resource to match expected session duration.
2. Configure the cloud LB timeout to exceed the application timeout.
3. Implement application-level WebSocket ping/pong heartbeats as a defense-in-depth measure.
4. Confirm with `tcpdump` or Envoy access logs whether the FIN originates from the proxy, the LB, or the backend.

Gateway API has no native `HTTPRoute`-level timeout field for WebSocket—you must use implementation-specific extension points, which is itself a portability trade-off to document.

---

### Q: What is the purpose of Gateway API's `HTTPRoute` `timeouts` field (introduced in Standard channel v1.0), and how do `request` and `backendRequest` timeouts interact during retries?

**Model Answer:**

The `timeouts` stanza on `HTTPRoute` provides **implementation-portable timeout control** without relying on annotations:

- **`timeouts.request`**: End-to-end timeout for the entire client request, measured from when the proxy receives the first byte to when the response is fully sent. If exceeded, the proxy returns 504.
- **`timeouts.backendRequest`**: Timeout for a *single* backend attempt—from the proxy opening a connection to the backend to receiving a complete response. Must be ≤ `request` timeout; implementations should reject or warn if violated.

**Interaction with retries**: If a `BackendLBPolicy` or implementation retry policy is configured, each retry attempt is bounded by `backendRequest`, but all attempts together must complete within `request`. For example, with `request: 10s`, `backendRequest: 3s`, and 3 retries, you have at most ~3 attempts of 3 s each but the total wall-clock cannot exceed 10 s. Setting `backendRequest` without `request` is valid but means a single slow backend can hold the connection indefinitely. A common misconfiguration is setting them equal, leaving zero budget for retries. Teams should explicitly model `request >= backendRequest × (1 + retryCount)` and document the math in their runbooks.

---

### Q: Describe a production incident where you would use `kubectl debug` or ephemeral containers to diagnose a Gateway API data-plane issue, and what would you look for?

**Behavioral / Troubleshooting Answer:**

**Scenario**: An `HTTPRoute` correctly resolves in control-plane status (all conditions `True`, `ResolvedRefs` happy) but a subset of requests return 503 intermittently with no backend errors in application logs.

**Diagnosis approach**:
1. **Ephemeral container on the proxy Pod**: `kubectl debug -it <envoy-pod> --image=nicolaka/netshoot --target=envoy` to run `curl` directly against the upstream cluster endpoint, bypassing xDS config questions—isolates whether the issue is routing config vs. network reachability.
2. **Inspect Envoy admin API**: Port-forward to `:9901`, hit `/clusters` to verify the upstream endpoints are `HEALTHY` and the EDS membership matches `EndpointSlices`. A common root cause is a `readinessProbe` flap marking pods unhealthy in Envoy's view before Kubernetes removes them from Endpoints.
3. **Access log sampling**: Enable Envoy's access log with `%RESPONSE_FLAGS%`—flag `UH` ("no healthy upstream") or `UO` ("upstream overflow/circuit breaker open") directly identifies the failure mode without needing a full trace.
4. **Control-plane sync lag**: Check the Gateway controller's reconcile queue depth and xDS push latency metrics; a slow controller may cause stale cluster membership during rolling deploys.

The key interviewer signal: distinguishing *control-plane correctness* (status conditions) from *data-plane reality* (xDS state, health checks) and having concrete tools to inspect each layer independently.


---

## 🗓️ Added 2026-12-15 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-15 11:50 -->

### Q: How does Gateway API's `HTTPRoute` handle the case where a backend `ServicePort` is changed (e.g., port 8080 renamed or renumbered to 9090), and what are the operational risks during the transition?

**Model Answer:**

When an `HTTPRoute` references a `backendRef` by port number, changing the `ServicePort` number on the backing `Service` creates an immediate mismatch — the route still points to the old port, the `Service` no longer exposes it, and the implementation marks the backend as invalid (typically surfacing `ResolvedRefs` condition `False` with reason `BackendNotFound`). Traffic to that backend drops to zero or returns 5xx depending on the implementation's failure mode. Key operational risks and mitigations:

- **Atomic rename strategy:** Add the new port to the `Service` spec _before_ updating the `HTTPRoute`, then remove the old port after confirming the route resolves correctly — avoiding any window of invalidity.
- **Named ports reduce blast radius:** Referencing `backendRef.port` by name (using `ServicePort.name`) means you only update the `Service` definition; the `HTTPRoute` remains unchanged. This is the preferred pattern for production.
- **Status polling:** Automate checks on `HTTPRoute.status.parents[].conditions` for `ResolvedRefs` before and after the change to catch resolution failures in CI/CD pipelines.
- **Dual-port overlap:** During migration, run both ports simultaneously on the `Service` so existing route references remain valid while you roll out the update.
- **Canary validation:** If using traffic splitting, verify each `backendRef` weight independently resolves before cutting over, since an invalid backend with non-zero weight silently drops its share of traffic in many implementations.

---

### Q: What is Gateway API's `BackendTLSPolicy`, how does it differ from terminating TLS at the Gateway listener, and what are the common misconfiguration pitfalls?

**Model Answer:**

`BackendTLSPolicy` (experimental channel) configures the Gateway data plane to re-encrypt traffic between itself and the backend `Service` — commonly called TLS origination or backend TLS. It is distinct from the Gateway listener's `certificateRefs`, which handle *client-to-gateway* TLS termination. With `BackendTLSPolicy` you specify a `targetRef` pointing to the backend `Service` and supply a `validation.caCertificateRefs` or `validation.wellKnownCACertificates` so the proxy can verify the backend's certificate. Common pitfalls:

- **Policy not reconciled:** Implementations that do not yet support `BackendTLSPolicy` silently ignore it, leaving traffic unencrypted; always check implementation conformance tables before relying on it.
- **Hostname mismatch:** The `validation.hostname` in the policy must match the SAN on the backend's certificate, not the Service DNS name, or TLS handshakes fail with certificate validation errors.
- **CACert in wrong namespace:** The `ReferenceGrant` must permit the Gateway namespace to read the ConfigMap or Secret containing the CA cert from the backend's namespace, or resolution fails.
- **Conflating mutual TLS:** `BackendTLSPolicy` handles server verification; client certificate presentation to the backend is a separate (often implementation-specific) concern not yet standardized in the API.
- **Health check protocol mismatch:** After enabling backend TLS, any implementation-level health check probes must also switch to TLS, or the data plane marks backends unhealthy despite them serving traffic correctly.

---

### Q: A team reports that an `HTTPRoute` is correctly routing traffic, but after a cluster upgrade the route silently starts sending all traffic to one backend instead of splitting it 80/20 as configured. How do you diagnose and resolve this?

**Model Answer:**

This symptom — weight-based splitting drifting to a single backend — commonly has these root causes post-upgrade:

1. **Implementation version regression:** The Gateway controller was upgraded alongside Kubernetes, introducing a bug in weight normalization. Check the controller's changelog and compare the version before and after the upgrade.
2. **EndpointSlice API version change:** Kubernetes upgrades sometimes change `EndpointSlice` API behavior or garbage-collect old slices; if one backend's slice becomes empty the implementation may fall back to the only valid backend rather than returning errors.
3. **CRD schema version drift:** Upgrading may install a newer CRD version that changes field semantics. Run `kubectl get httproute <name> -o yaml` and confirm `weight` fields are present and non-zero after the upgrade; some admission webhooks silently default omitted fields.
4. **Diagnosis steps:** Check `HTTPRoute.status.parents[].conditions` for `ResolvedRefs` on each backend; use implementation-specific metrics (e.g., Envoy's `upstream_cx_total` per cluster) to confirm traffic distribution; enable access log sampling and inspect `x-envoy-upstream-service-time` or equivalent header to identify which upstream is responding.
5. **Resolution:** Pin the Gateway controller to the previously working version, file a bug with a minimal reproduction, and add a synthetic traffic test (e.g., `hey` or `fortio`) to your post-upgrade validation suite that asserts split ratios within an acceptable tolerance before marking upgrades complete.

---

### Q: How do you think about observability instrumentation for Gateway API — what signals should you collect at the Gateway layer, and how do you correlate them with application-level traces?

**Model Answer:**

A production Gateway observability stack should collect signals across four dimensions:

- **Metrics:** Request rate, error rate (4xx/5xx), latency histograms (p50/p95/p99), and active connections — all labelled by `gateway`, `listener`, `httproute`, and `namespace`. Implementations exposing Prometheus metrics (Envoy Gateway, Istio, NGINX Gateway Fabric) label these per-route; use recording rules to aggregate per-tenant in multi-tenant setups.
- **Access logs:** Structured JSON logs including request method, URI, response code, upstream backend, latency, and — critically — the `x-request-id` or `traceparent` header so logs can be joined to distributed traces. Configure the implementation to propagate `traceparent` (W3C Trace Context) rather than relying on vendor-specific headers for portability.
- **Distributed tracing:** Configure the Gateway to initiate a trace span for each inbound request (Zipkin/OTLP) and inject `traceparent` before forwarding to the backend. Applications must propagate this header through their internal calls, enabling end-to-end latency attribution from Gateway to leaf service.
- **Gateway controller metrics:** Reconciliation latency, queue depth, and error counts from the controller are leading indicators of configuration propagation problems — a rising reconciliation error rate predicts imminent route misconfigurations before users are impacted.
- **Correlation strategy:** Use a consistent `x-request-id` enforced at the Gateway (generated if absent, passed through if present), index it in both access logs and your trace backend, and build a runbook that starts at a user-reported error timestamp, queries access logs for the request ID, then pivots to the trace for root-cause attribution across service boundaries.


---

## 🗓️ Added 2026-12-16 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-16 07:17 -->

### Q: How does Gateway API's `HTTPRoute` handle the `URLRewrite` filter's `hostname` field, and what are the interaction effects when combining hostname rewrite with backend `Service` hostname expectations (e.g., virtual hosting on the backend)?

**Model Answer:**

The `URLRewrite` filter's `hostname` field rewrites the HTTP `Host` header sent to the upstream backend, independent of the listener hostname used for client-facing routing. Key considerations:

- **Use case:** Backends that perform virtual hosting (e.g., a legacy app expecting `Host: api.internal`) need the header rewritten even if clients connect via `Host: api.example.com`.
- **Interaction with TLS backends:** If `BackendTLSPolicy` is configured, the rewritten hostname may also affect SNI during the upstream TLS handshake depending on implementation; always verify which field drives SNI.
- **Combining with `URLRewrite.path`:** Both path and hostname rewrites can coexist in a single filter, but only one `URLRewrite` filter is permitted per rule; attempting a second causes an `InvalidFilter` condition.
- **Weight-based splitting:** In a traffic-split rule with multiple backends and a `URLRewrite` filter, the rewrite applies to all backends equally — there is no per-backend hostname override at the `HTTPRoute` spec level (that requires implementation-specific policy).
- **Debugging:** Mismatches surface as `421 Misdirected Request` or `404` from backends that reject unexpected `Host` values; use `kubectl exec` with `curl -v --header "Host: ..."` against the pod directly to isolate whether the issue is upstream or in the rewrite.

---

### Q: A team reports that an `HTTPRoute` with a `RequestMirror` filter is causing unexpected load spikes on the mirror backend. How do you diagnose the scope of mirroring and what are the operational guardrails you would put in place?

**Model Answer:**

`RequestMirror` sends a copy of every matched request to the specified backend asynchronously, which can easily double traffic to an unready service. Diagnosis and guardrails:

- **Scope verification:** Confirm the mirror filter is applied at the correct rule level; a broad match (e.g., prefix `/`) mirrors all traffic, not just a sample. Gateway API (as of v1.0) has no native percentage-based mirroring — that is implementation-specific (e.g., Envoy's `RuntimeFractionalPercent`).
- **Identify implementation extensions:** Check if your implementation supports a fractional mirror via `extensionRef` or policy attachment; if not, narrow the `HTTPRoute` match to limit scope.
- **Mirror backend isolation:** The mirror backend should have its own `HorizontalPodAutoscaler` and resource limits sized for production-equivalent load, not staging capacity.
- **Errors are silently dropped:** By spec, mirror responses are ignored — backend 5xx errors won't affect clients but will generate log noise and may mask systemic backend failure. Configure alerting on the mirror backend independently.
- **Operational guardrail:** Apply a `BackendLBPolicy` or implementation-equivalent to cap connections to the mirror service, and use `Namespace`-scoped `ResourceQuota` to prevent runaway mirror load from starving the primary workload.

---

### Q: How do you reason about Gateway API's `GatewayClass` status `SupportedFeatures` field, and how should a platform team use it to gate which Gateway API capabilities are safe to offer to application teams?

**Model Answer:**

`GatewayClass.status.supportedFeatures` is a machine-readable list of `SupportedFeature` values (e.g., `HTTPRouteMethodMatching`, `HTTPRouteQueryParamMatching`, `SessionPersistence`) that the controller populates to declare which Extended and Experimental channel features are actually implemented:

- **Why it matters:** Gateway API separates spec from implementation; a feature may be in the Standard channel but not implemented by every controller. Application teams writing `HTTPRoute` manifests against an unimplemented feature get silently broken behavior or an `Unsupported` condition rather than a schema validation error.
- **Platform gating:** Treat `supportedFeatures` as the source of truth when writing internal platform documentation or admission webhooks. If `HTTPRouteSessionPersistence` is absent, block `sessionPersistence` fields in routes via OPA/Kyverno policy before teams discover the gap in production.
- **Upgrade awareness:** After upgrading the Gateway controller, diff the `supportedFeatures` list; new additions may require policy updates, and removals indicate potential breaking changes for existing routes.
- **Multi-implementation clusters:** In clusters running more than one `GatewayClass`, different `supportedFeatures` lists mean the same `HTTPRoute` manifest may behave differently depending on which class it targets — document this explicitly and enforce class selection via `parentRef` naming conventions.
- **Conformance tests:** Run the upstream Gateway API conformance test suite against each `GatewayClass` in CI to independently verify the declared features match actual behavior.

---

### Q: Describe the trade-offs between using a single large `Gateway` with many listeners versus many small single-purpose `Gateway` objects, and how does this choice affect blast radius, cost, and operational complexity?

**Model Answer:**

This is a fundamental platform architecture decision with significant operational consequences:

**Single large Gateway (consolidated):**
- Fewer cloud load balancer objects → lower cost (each `Gateway` typically provisions one LB IP/ALB).
- Configuration changes (e.g., adding a listener) risk triggering a full reload affecting all attached routes — higher blast radius during cert rotation or listener modification.
- RBAC boundary is coarser; a team with `Gateway` write access controls all tenants' listener configuration unless `ReferenceGrant` and namespace isolation are carefully enforced.
- Scaling the data plane means scaling for the aggregate peak across all tenants simultaneously.

**Many small Gateways (dedicated per team/service):**
- Blast radius is isolated — a misconfigured listener on one Gateway doesn't affect other teams.
- Each `Gateway` = one LB in most implementations, so costs scale linearly; at dozens of gateways this becomes significant.
- Independent scaling per gateway; a high-traffic tenant can scale its data plane without affecting others.
- Operational overhead multiplies: certificate management, observability dashboards, and upgrade rollouts must be applied to N gateways.

**Recommended middle ground:** Use one `Gateway` per tier (e.g., `external`, `internal`, `partner`) with `AllowedRoutes.namespaces` scoping routes per gateway, and delegate listener management to the platform team while allowing application teams only `HTTPRoute` write access. This balances cost, isolation, and operational surface area.


---

## 🗓️ Added 2026-12-16 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-16 22:30 -->

### Q: How does Gateway API's `HTTPRoute` handle the case where no rules match an incoming request, and how should platform teams configure and communicate this "default backend" behavior?

When no rule in an `HTTPRoute` matches, the behavior is implementation-defined: most implementations return a `404` or `502`, but this is **not mandated by the spec**. Gateway API deliberately omits a first-class `defaultBackend` field (unlike `Ingress`), so teams must be explicit. Key points:

- Add a catch-all rule at the **lowest priority** (last rule, path prefix `/`, no other matchers) pointing to a dedicated "404 handler" backend service.
- Distinguish between "no matching `HTTPRoute` for this listener" (returns implementation default, often `404`) and "matching route but no matching rule" (same, but under your control if you add a catch-all).
- Document per-implementation behavior clearly; NGINX-based implementations often return `404`, Envoy-based ones may return `502` depending on cluster health.
- In multi-tenant clusters, missing catch-all rules can accidentally expose implementation error pages with version fingerprints — a security concern worth flagging in audits.
- Test this boundary explicitly in CI by sending requests with non-matching paths and asserting the status code and response body.

---

### Q: A team reports that an `HTTPRoute` using `ExtensionRef` filters works in one cluster but silently does nothing in another running a different Gateway implementation. How do you diagnose and prevent this class of portability failure?

`ExtensionRef` filters are implementation-specific and have no cross-implementation portability guarantee. Diagnosis and prevention steps:

- **Check route status conditions**: a conformant implementation must set `ResolvedRefs` condition to `False` with reason `InvalidFilter` if an `ExtensionRef` is unsupported. If it silently ignores it, that is a bug in the implementation — file an issue.
- Confirm the target implementation actually registers the custom filter type by checking its CRD list or documentation; absence of the backing CRD often means the filter is quietly dropped.
- Use `kubectl get httproute <name> -o yaml` and inspect `.status.parents[].conditions` on both clusters — the status diff will usually reveal the problem.
- **Prevention**: document which filters are `core`, `extended`, or `implementation-specific` per the conformance tiers; block `ExtensionRef` usage in policy (OPA/Kyverno) unless the cluster is known to support it.
- For portability-critical routes, prefer `core` and `extended` filter types only and abstract implementation-specific behavior into separate `HTTPRoute` objects gated by cluster labels in your GitOps pipeline.

---

### Q: How do you reason about and configure Gateway API for a high-availability active-active multi-region setup, and what are the failure modes specific to Gateway resources during region failover?

Multi-region HA with Gateway API requires treating the data plane and control plane separately:

- **Data plane**: each region runs independent `Gateway` and `GatewayClass` resources; global load balancing (AWS Global Accelerator, GCP GCLB, Cloudflare) distributes traffic at the DNS/anycast layer — Gateway API has no native multi-region primitive.
- **Config parity**: `HTTPRoute`, `ReferenceGrant`, and policy resources must be kept in sync across regions, typically via a GitOps tool with per-cluster overlays; drift causes asymmetric routing behavior during failover.
- **Certificate management**: `certificateRefs` must point to Secrets that exist in every region; a common failure is cert-manager issuing certificates only in the primary region, causing TLS handshake failures on failover.
- **Failover failure modes**: if the `GatewayClass` controller is unavailable during failover (e.g., controller pod not scheduled), the existing data-plane config is usually preserved (implementations should be "fail-static"), but no new route changes will take effect — validate this behavior per implementation.
- **Health signaling**: Gateway status conditions (`Programmed`, `Ready`) reflect only local cluster state; use synthetic monitoring probes per region, not cross-region status polling.
- During a failover drill, test that wildcard listener hostnames and `ReferenceGrant` objects are present in the failover region before cutting traffic.

---

### Q: A security team requires that all HTTP (port 80) traffic be redirected to HTTPS (port 443) at the Gateway layer, with no application team able to override this. How do you implement and enforce this in Gateway API?

The canonical approach is to handle the redirect at the `Gateway`/infrastructure layer, not in individual `HTTPRoute` objects:

- Define a `Gateway` with **two listeners**: one on port 80 (`protocol: HTTP`) and one on port 443 (`protocol: HTTPS` with `certificateRefs`).
- Attach a **platform-owned `HTTPRoute`** to the port-80 listener with a catch-all path match and a `RequestRedirect` filter (`scheme: https`, `statusCode: 301`). Set `AllowedRoutes` on the port-80 listener to restrict it to a **specific namespace** (e.g., `gateway-system`) so application teams cannot attach their own routes there.
- Application team `HTTPRoute` objects target only the port-443 listener via `parentRef.sectionName`; the port-80 listener's `AllowedRoutes.namespaces.from: Same` or a labeled namespace selector prevents tenant routes from bypassing the redirect.
- Enforce with **Kyverno or OPA**: reject any `HTTPRoute` whose `parentRef` points to the port-80 listener section from non-platform namespaces.
- Validate in CI/CD pipelines that no `HTTPRoute` in tenant namespaces references the HTTP listener name.
- Audit periodically: `kubectl get httproutes -A -o json | jq` to find routes whose `parentRef.sectionName` matches the HTTP listener across all namespaces.


---

## 🗓️ Added 2026-12-17 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-17 19:31 -->

### Q: How does Gateway API's `HTTPRoute` interact with Kubernetes `NetworkPolicy`, and what are the common misconfigurations that cause traffic to be blocked at the pod level even when the Gateway route is correctly configured?

**Model Answer:**

`HTTPRoute` and `NetworkPolicy` operate at completely different layers — `HTTPRoute` is a Layer 7 routing construct handled by the Gateway data plane, while `NetworkPolicy` is enforced by the CNI plugin at the network (L3/L4) level. A common misconfiguration is correctly configuring the `HTTPRoute` but forgetting that `NetworkPolicy` must permit ingress traffic from the Gateway's data-plane pods (e.g., the Envoy or NGINX pods) to the backend application pods.

Key points:
- **Gateway pod identity:** You must allow traffic from the namespace and/or pod selector of the proxy pods (e.g., `app: envoy`) to backend pods on the correct port; using namespace-selector policies is cleaner when the Gateway lives in its own namespace.
- **Health-check traffic:** Readiness/liveness probes from the kubelet bypass `NetworkPolicy`, but the Gateway's active health checks do not — forgetting this causes backends to appear unhealthy.
- **DNS and control-plane traffic:** If your CNI enforces egress `NetworkPolicy`, the Gateway pods themselves need egress access to the Kubernetes API server for `EndpointSlice` watches.
- **Debugging approach:** Use `kubectl exec` into the Gateway proxy pod to `curl` the backend directly; if that succeeds but traffic from outside fails, the issue is upstream (listener/routing); if it fails, `NetworkPolicy` or service misconfiguration is likely.
- **Cilium/Calico audit:** Tools like `cilium monitor` or `calicoctl` can trace dropped packets with the specific policy rule responsible, which is far faster than bisecting YAML.

---

### Q: What is the purpose of Gateway API's `HTTPRoute` `hostnames` field, and what are the precise precedence rules when multiple HTTPRoutes claim overlapping or identical hostnames on the same listener?

**Model Answer:**

The `hostnames` field on `HTTPRoute` restricts which `Host` header values trigger that route; if omitted, the route matches all hostnames permitted by the parent listener. The Gateway controller validates that the claimed hostnames are a subset of the listener's `hostname` (wildcard expansion applies — a listener with `*.example.com` can be claimed by a route for `api.example.com`).

**Precedence rules when routes conflict:**
1. **More-specific hostname wins:** `api.example.com` takes precedence over `*.example.com` for a request to `api.example.com`.
2. **Tie-breaking within the same specificity:** The route with the more-specific `matches` rule wins (longer path prefix, exact vs. prefix, etc.).
3. **Creation timestamp as last resort:** If two routes are genuinely identical in specificity, the older route (by `creationTimestamp`) wins; the newer route's status will reflect a `RouteReasonHostnameConflict` or similar condition.
4. **Partial acceptance:** Implementations must accept the non-conflicting rules of a partially conflicting route and reject only the conflicting ones — they should not silently drop the entire `HTTPRoute`.

Operational implication: in a multi-tenant cluster, platform teams should monitor `HTTPRoute` status conditions for `Accepted: False` with conflict reasons, and use `AllowedRoutes` namespace restrictions to prevent tenants from claiming each other's hostnames.

---

### Q: A team has migrated from NGINX Ingress to a Gateway API implementation and reports that their `rewrite-target` annotation behavior no longer works. How do you diagnose this and what is the correct Gateway API equivalent?

**Model Answer:**

The NGINX Ingress `nginx.ingress.kubernetes.io/rewrite-target` annotation rewrites the matched path (or capture group) before forwarding to the backend. In Gateway API, this is replaced by the `URLRewrite` filter with either `path.type: ReplacePrefixMatch` or `path.type: ReplaceFullPath` on an `HTTPRoute` rule.

**Diagnosis steps:**
1. Check the `HTTPRoute` status conditions — if `URLRewrite` is not supported by the implementation, it will appear as `ResolvedRefs: False` or the filter will be ignored silently.
2. Confirm the implementation supports `URLRewrite` (it's Standard channel but not all implementations expose it identically).
3. Test with `curl -v` to inspect the `X-Forwarded-Uri` or equivalent header the backend receives to verify the rewrite is applied.

**Common migration pitfall — capture groups:** NGINX's `rewrite-target: /$1` with a regex capture group has no direct equivalent in core Gateway API. The standard `ReplacePrefixMatch` strips only the matched prefix; arbitrary regex rewriting requires an `ExtensionRef` filter specific to the implementation (e.g., Envoy's `RegexRewrite`). Teams that relied heavily on regex rewrites need to either refactor path structures or use implementation-specific extensions, which reintroduces portability concerns. Document these implementation-specific filters explicitly so the dependency is visible during future migrations.

---

### Q: How do you reason about and configure Gateway API for a zero-downtime rolling upgrade of the Gateway controller itself (not the application), and what are the failure modes to watch for?

**Model Answer:**

Upgrading a Gateway controller (e.g., from Envoy Gateway 1.0 to 1.1) is high-risk because the controller manages the data-plane lifecycle. The key principle is to decouple control-plane and data-plane upgrades where the implementation supports it.

**Strategy:**
- **Check CRD compatibility first:** Gateway API CRD versions must be compatible with the new controller version; upgrading CRDs before the controller (or vice versa) can cause the controller to reject existing resources. Follow the implementation's documented CRD upgrade order.
- **Use PodDisruptionBudgets on data-plane pods:** Even if the controller rolls, existing proxy pods should keep serving traffic. Confirm that the controller's upgrade does not force-replace data-plane pods.
- **Canary the controller itself:** If the implementation supports it, run the new controller version as a second deployment targeting a non-production `GatewayClass` first, validate behavior, then switch the production `GatewayClass` `controllerName`.
- **Watch for config reconciliation storms:** On controller restart, it re-syncs all `HTTPRoute` and `Gateway` objects; in clusters with hundreds of routes this can briefly spike API server load and cause proxy reloads.
- **Status field regression:** After upgrade, audit `HTTPRoute` and `Gateway` status conditions for any conditions that changed from `True` to `False` or new `Reason` values — these indicate behavioral changes the new version handles differently.
- **Rollback plan:** Because CRD upgrades are often not reversible, snapshot etcd or test in a staging cluster with production-representative route counts before upgrading production.


---

## 🗓️ Added 2026-12-18 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-18 19:29 -->

### Q: How does Gateway API's `ReferenceGrant` work, what are its exact scoping rules, and what happens when it is deleted while traffic is actively flowing?

`ReferenceGrant` is a namespaced resource that allows resources in one namespace to reference resources in another (e.g., an `HTTPRoute` in `team-a` referencing a `Service` in `team-b`, or a `Gateway` referencing a `Secret` in `certs`). The grant specifies `from` (the referencing resource's group, kind, and namespace) and `to` (the target resource's group and kind within the grant's own namespace). Key scoping rules:

- The `ReferenceGrant` must live in the **target** (referenced) namespace, not the source namespace.
- It grants access by kind and namespace, not by individual resource name — there is no per-object granularity in the core spec (some implementations add name-level filtering via extensions).
- If the grant is deleted, controllers must immediately re-evaluate all affected references and mark them `ResolvedRefs: False` with reason `RefNotPermitted`; data-plane behavior depends on the implementation but most will stop routing to the now-forbidden backend within one reconciliation cycle, causing connection failures.

Operationally, treat `ReferenceGrant` as part of the same GitOps pipeline as the routes that depend on it; deleting it out-of-band is equivalent to removing a backend `Service` and will cause live traffic drops.

---

### Q: A team reports that an `HTTPRoute` with path-prefix matching `/api` and another with exact matching `/api/v1/health` both attach to the same listener, and the health route never receives traffic. How do you diagnose and fix this?

Gateway API specifies a deterministic precedence for `HTTPRoute` match selection: **exact path > prefix path > regex path**, and within the same match type, **longer prefix wins**. However, precedence across *separate* `HTTPRoute` objects (not rules within one route) is implementation-defined when both routes match the same hostname and path space — the spec says the more specific match should win, but controllers are not all consistent. Diagnosis steps:

1. Check `HTTPRoute` status conditions on both routes; look for `PartitionConflict` or similar warnings emitted by the controller.
2. Confirm both routes share the same `parentRef` and listener `hostname` binding.
3. Test with `kubectl exec` + `curl` from inside the cluster to isolate whether the issue is at the data plane or DNS.
4. Review controller-specific documentation — NGINX Gateway Fabric and Envoy Gateway both implement cross-route precedence slightly differently.

The fix is usually to consolidate both rules into a **single `HTTPRoute`** in the correct order (exact rule first), which gives the spec's intra-route precedence guarantees: exact > prefix, and within prefix, longest wins. If multi-team ownership prevents consolidation, verify the controller's documented behavior for cross-route conflicts and use `parentRef.sectionName` to partition listeners if needed.

---

### Q: What is Gateway API's `BackendTrafficPolicy` (experimental), how does it differ from `BackendLBPolicy`, and what operational use cases does each address?

`BackendLBPolicy` (experimental) focuses specifically on **load-balancing algorithm selection** for a backend `Service` — round-robin, least-connections, consistent hash, etc. — and optionally session persistence parameters. `BackendTrafficPolicy` is a broader, emerging policy type (progressing through the experimental channel) that covers **connection-level traffic controls** such as connection pooling limits, circuit breaking thresholds, outlier detection, and retry budgets toward a backend.

Key differences:

| Concern | `BackendLBPolicy` | `BackendTrafficPolicy` |
|---|---|---|
| Algorithm selection | ✅ Core purpose | ❌ Not in scope |
| Circuit breaking | ❌ | ✅ |
| Connection pool limits | ❌ | ✅ |
| Session persistence | ✅ (overlap) | Implementation-dependent |

Operationally, use `BackendLBPolicy` when you need consistent-hash stickiness for cache-affinity workloads or want least-connections for long-lived connections (databases, streaming). Use `BackendTrafficPolicy` when you need to protect a backend from overload — set `maxPendingRequests` and `consecutiveErrors` thresholds to trigger the circuit breaker. Because both are experimental and `targetRef`-based, validate that your controller version supports them before relying on them in production; missing support causes silent no-ops, not errors.

---

### Q: Describe the behavioral and operational differences between Kubernetes `Ingress` and Gateway API `HTTPRoute` when handling TLS passthrough, and what are the limitations of each approach?

**Ingress** has no native TLS passthrough mode in the core spec; it is handled entirely via implementation-specific annotations (e.g., `nginx.ingress.kubernetes.io/ssl-passthrough: "true"`). This means the behavior is non-portable, invisible in the resource schema, and cannot be validated by admission webhooks that only understand core Ingress fields. The Ingress controller proxies raw TCP to the backend, so the backend must terminate TLS itself.

**Gateway API** handles TLS passthrough cleanly through a dedicated `TLSRoute` resource (or a `Gateway` listener with `tls.mode: Passthrough`). The listener does not hold `certificateRefs` in passthrough mode; SNI is used to route to the correct backend without decrypting the stream. This is first-class, schema-validated, and portable across conformant implementations.

Operational limitations:

- **Passthrough + header-based routing is impossible** — the Gateway cannot inspect HTTP headers since the payload is encrypted end-to-end.
- **`HTTPRoute` cannot attach to a `Passthrough` listener** — only `TLSRoute` is valid; attaching an `HTTPRoute` will result in a `NotAllowed` condition.
- **mTLS visibility is lost** at the Gateway layer; you cannot enforce client certificate policies without termination.
- For mutual-TLS scenarios requiring both passthrough and policy enforcement, the recommended pattern is **re-encryption** (terminate at the Gateway, re-encrypt to the backend) using `BackendTLSPolicy`, not passthrough.


---

## 🗓️ Added 2026-12-19 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-19 19:00 -->

### Q: How does Gateway API's `GatewayClass` controller reconciliation interact with the `Gateway` provisioning lifecycle, and what does it mean operationally when a `GatewayClass` enters a `condition.type: Accepted` = `False` state?

A `GatewayClass` with `Accepted: False` means no controller is actively managing it — commonly because the `controllerName` string doesn't match any running controller's identity, or the controller pod is down. Any `Gateway` referencing that class will also stall: it will never receive an IP/hostname and all attached `HTTPRoutes` will report `ResolvedRefs: False` with reason `InvalidGateway`. Operationally, the key signals to check are: (1) the controller's own pod logs for startup errors or CRD version mismatches, (2) whether the `controllerName` exactly matches (case-sensitive string comparison), and (3) whether the GatewayClass CRD version installed matches what the controller expects. Recovery requires fixing the root cause and triggering a controller restart; `Gateways` and routes are automatically reconciled once `Accepted` flips to `True`. Platform teams should alert on `GatewayClass` conditions in their monitoring and avoid manually editing status subresources, as controllers will overwrite them.

---

### Q: A team deploys an `HTTPRoute` with two `backendRefs` for traffic splitting (80/20), but all traffic goes to one backend. Walk through your complete diagnostic process.

Start by confirming the `HTTPRoute` status: `kubectl get httproute -o yaml` and check each `parentRef` condition — if `ResolvedRefs` is `False`, one backend may be unresolvable, causing the implementation to drop its weight or fall back to the healthy backend only. Next verify both `Services` exist in the correct namespace, have matching ports, and have at least one ready `EndpointSlice` entry. Check whether `ReferenceGrant` is required (cross-namespace backends) and present. Inspect the data-plane proxy config (e.g., `istioctl proxy-config cluster`, `kubectl exec` into the gateway pod) to confirm both upstream clusters are programmed with the correct weights. Some implementations silently normalize weights when one backend is `0` or missing — confirm total weights sum to something non-zero. Finally, check if a `BackendLBPolicy` or vendor-specific `DestinationRule` is overriding the weight. The fix is usually either restoring the missing backend, adding the `ReferenceGrant`, or correcting the weight values.

---

### Q: What are the design trade-offs of using Gateway API's `HTTPRoute` `parentRef.port` field, and when does omitting it cause ambiguous or unintended behavior?

`parentRef.port` pins an `HTTPRoute` to a specific listener on the `Gateway` identified by port number, complementing `sectionName` (which matches by listener name). Omitting both `sectionName` and `port` means the route attaches to *all* listeners whose `AllowedRoutes` criteria are satisfied — which can be intentional (same route served on 80 and 443) but dangerous if listeners have different security postures (e.g., an mTLS-required listener and an open listener). When two listeners share a port but differ by protocol or hostname, omitting `port` with only `sectionName` is safer and more explicit. The pitfall is that Gateway implementations vary in whether they treat `port`-only attachment as matching all listeners on that port or rejecting the route if multiple listeners share the port. Best practice: always specify `sectionName` derived from a stable listener name for production routes, and use `port` only as an additional constraint. Document listener naming conventions in your platform's runbook to prevent drift.

---

### Q: Describe how you would design and enforce a multi-tier Gateway API architecture where a "platform" team owns infrastructure Gateways and "product" teams own HTTPRoutes, including RBAC, policy guardrails, and audit mechanisms.

The core separation uses Kubernetes RBAC: platform team gets `create/update/delete` on `GatewayClass` and `Gateway` resources cluster-wide; product teams get `create/update/delete` on `HTTPRoute`, `GRPCRoute`, etc., scoped to their own namespaces only. `AllowedRoutes` on each `Gateway` listener is set to `namespaces: {from: Selector}` with a label selector (e.g., `team: product`) so only approved namespaces can attach — preventing unauthorized tenants from hijacking shared listeners. For policy enforcement, `HTTPRoute`-level policies (timeouts, retries) are owned by product teams; `Gateway`-level policies (global rate limits, mTLS, WAF) are owned by the platform team and cannot be overridden downward due to Gateway API's hierarchical policy merging rules (Gateway-level wins for conflicting fields). Audit mechanisms include: OPA/Gatekeeper or Kyverno admission policies that reject `HTTPRoute` resources targeting listeners outside the team's designated namespace selector, and Git history via GitOps (Flux/ArgoCD) with `Gateway` resources in a protected repo requiring platform-team PR approval. Regular reconciliation drift detection (e.g., comparing live cluster state to Git) catches out-of-band changes. Alert on any `HTTPRoute` whose `Accepted` condition is `False` with reason `NotAllowedByListeners` to surface misconfiguration quickly.


---

## 🗓️ Added 2026-12-20 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-20 19:02 -->

### Q: How does Gateway API's `HTTPRoute` handle the case where two routes have identical match criteria (same hostname, path, headers), and what are the tie-breaking rules an implementer must follow?

**Model Answer:**

The Gateway API specification defines a strict precedence order to resolve conflicts between equally specific matches:

1. **Hostname specificity** – exact hostnames beat wildcards (`foo.example.com` > `*.example.com` > no hostname).
2. **Path specificity** – within the same hostname, longer/more-specific paths win; exact matches beat prefix matches of equal length.
3. **Header and query-parameter match count** – more match conditions on a rule wins.
4. **Route creation timestamp** – if all of the above are equal, the older `HTTPRoute` (by `creationTimestamp`) wins; ties there break on namespace/name lexicographic order.

When two routes remain truly equal after all tiebreakers, implementations are allowed to pick either, but must reflect the conflict in the route's `status.conditions` with `Reason: RouteConflict`. Platform teams should treat any `RouteConflict` condition as a deployment gate in CI and use admission webhooks or policy tools (OPA/Kyverno) to prevent duplicate match criteria before they reach the cluster.

---

### Q: What is the purpose of Gateway API's `HTTPRoute` `grpcRoute`-style match semantics versus using raw `HTTPRoute` for gRPC, and what are the operational differences between `GRPCRoute` and an `HTTPRoute` targeting a gRPC backend?

**Model Answer:**

`GRPCRoute` (promoted to Standard in v1.1) is purpose-built for gRPC and understands the protocol natively:

- **Match semantics**: `GRPCRoute` matches on gRPC `Service` and `Method` names (which map to HTTP/2 path segments `/package.Service/Method`), making intent explicit. An `HTTPRoute` can achieve the same by matching the equivalent path string, but loses semantic clarity and tooling support.
- **Header handling**: `GRPCRoute` automatically understands gRPC metadata (sent as HTTP/2 headers), while `HTTPRoute` requires manually specifying header match rules.
- **Protocol negotiation**: `GRPCRoute` signals to the data plane that backends speak gRPC/HTTP2, ensuring the proxy uses `h2c` or TLS ALPN `h2` for backend connections. Using `HTTPRoute` without an equivalent backend protocol annotation risks the proxy downgrading to HTTP/1.1, breaking streaming RPCs.
- **Observability**: Implementations that support `GRPCRoute` can emit gRPC-specific metrics (status codes, method labels) rather than generic HTTP metrics.
- **Trade-off**: Not all Gateway implementations support `GRPCRoute` yet; teams on those implementations must fall back to `HTTPRoute` with careful path matching and backend protocol annotations, accepting reduced observability and increased misconfiguration risk.

---

### Q: A platform team discovers that after enabling `HTTPRoute` path rewrites via a `URLRewrite` filter, some backend services return absolute redirects (3xx) using their internal path, breaking the client experience. How do you diagnose and fix this?

**Model Answer:**

This is a classic "redirect loop / broken absolute redirect" problem caused by the backend being unaware of the rewritten path:

**Diagnosis steps:**
1. Capture a response with `curl -v` or a proxy trace to confirm the `Location` header contains the internal (pre-rewrite) path rather than the external path.
2. Check whether the backend application generates redirects from its own path context (e.g., a `/health` → `/health/` trailing-slash redirect from a framework).
3. Verify that the `URLRewrite` filter is applied to the request but not reflected back in any `X-Forwarded-*` or `X-Original-URL` headers the backend relies on.

**Root causes and fixes:**
- **Backend generates redirects from its own path**: Configure the backend application to trust and use `X-Forwarded-Prefix` or an equivalent header. Many frameworks (Spring, Django, Express) have a path-prefix configuration option for reverse-proxy deployments.
- **Missing `X-Forwarded-For`/`X-Forwarded-Host` headers**: Add a `RequestHeaderModifier` filter to inject `X-Forwarded-Host` and `X-Forwarded-Proto` so the backend can construct correct absolute URLs.
- **Double rewrite**: Ensure a `URLRewrite` filter isn't also being applied by an upstream policy (e.g., a `HTTPRoute`-level filter and a `Gateway`-level extension policy both rewriting the path).
- **Mitigation pattern**: When rewrites are unavoidable and the backend can't be changed, add a `ResponseHeaderModifier` filter to intercept and rewrite the `Location` header on 3xx responses — though this is fragile and should be a last resort. The long-term fix is always to make the backend proxy-aware.

---

### Q: How do you think about and implement rate limiting for traffic routed through Gateway API, and what are the trade-offs between doing it at the Gateway layer versus in a service mesh sidecar?

**Model Answer:**

Gateway API itself has no built-in rate-limiting resource in the Standard channel; rate limiting is implemented via implementation-specific extension mechanisms:

**At the Gateway layer (ingress rate limiting):**
- Configured via implementation-specific annotations, `ExtensionRef` filters on `HTTPRoute`, or vendor-specific policy CRDs (e.g., Envoy Gateway's `BackendTrafficPolicy`, Kong's `KongPlugin`, NGINX's `GlobalRateLimit`).
- **Pros**: Enforces limits at the perimeter before requests consume backend resources; single enforcement point; scales with the Gateway's existing infrastructure; no sidecar overhead.
- **Cons**: Coarse-grained — typically keyed on IP, header, or path rather than authenticated identity; shared state for distributed rate limiting requires an external store (Redis); implementation-specific, reducing portability.

**At the service mesh sidecar layer:**
- Each sidecar (Envoy, Linkerd proxy) enforces limits closer to the service, enabling per-service and per-identity (mTLS SPIFFE ID) policies.
- **Pros**: Fine-grained, identity-aware; works for east-west traffic too; portable across ingress implementations.
- **Cons**: Adds latency per hop; sidecar resource consumption multiplies with service count; requires a mesh control plane and distributed rate-limit backend.

**Design guidance:**
- Use Gateway-layer rate limiting for coarse protection against external abuse (DDoS, scraping) keyed on IP or API key header.
- Use mesh-layer rate limiting for internal service-to-service quota enforcement keyed on workload identity.
- Avoid duplicating the same limits at both layers — cascading limits create confusing 429 responses that are hard to attribute.
- Always externalise rate-limit counters to a low-latency shared store (Redis Cluster) when the Gateway runs as multiple replicas; in-memory counters give per-pod limits, not global limits, which is a common production misconfiguration.


---

## 🗓️ Added 2026-12-21 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-21 22:22 -->

### Q: How does Gateway API's `GRPCRoute` differ from using `HTTPRoute` with gRPC-specific configuration, and what are the operational trade-offs of each approach?

`GRPCRoute` (graduated to Standard in v1.1) is a first-class resource purpose-built for gRPC, with match fields like `service` and `method` that map directly to gRPC's `/<Service>/<Method>` path structure. Using `HTTPRoute` for gRPC is technically possible because gRPC runs over HTTP/2, but you must manually construct path matches (e.g., exact `/com.example.Greeter/SayHello`) and ensure `h2c` or TLS-based HTTP/2 is configured — there is no gRPC-aware validation. `GRPCRoute` gives implementations the semantic signal to enable gRPC-specific features: proper trailers handling, `grpc-status` code mapping in health checks, and accurate observability (e.g., per-method metrics). The trade-off is adoption: not all Gateway API implementations support `GRPCRoute` yet, so check `SupportedFeatures` on `GatewayClass` status before committing. For brownfield migrations, starting with `HTTPRoute` and later migrating to `GRPCRoute` is safer than the reverse. Operationally, `GRPCRoute` status conditions follow the same `Accepted`/`ResolvedRefs` pattern, so tooling is consistent.

---

### Q: A tenant's `HTTPRoute` suddenly starts returning 404 for all paths after a platform team updates the `Gateway` listener's `allowedRoutes` field. How do you diagnose and resolve this?

The most likely cause is that the updated `allowedRoutes` selector (namespace label selector or `Same`/`All` mode) no longer matches the tenant's namespace. Start by inspecting the `HTTPRoute`'s status conditions: a `NotAllowedByListeners` or `NoMatchingParent` reason on the `Accepted` condition confirms the route was detached. Next, verify the namespace labels with `kubectl get ns <tenant-ns> --show-labels` and compare them against the listener's `allowedRoutes.namespaces.selector`. A common mistake is tightening the selector (e.g., adding a new required label) without labeling existing tenant namespaces first. The fix is either to add the missing label to the namespace or to update `allowedRoutes` to re-include it, then confirm the route's `Accepted` condition flips back to `True`. As a preventive measure, enforce namespace labeling via an admission webhook or OPA/Kyverno policy so label drift cannot silently detach routes. Document `allowedRoutes` changes in a change-management process because they are a blast-radius concern affecting all tenants on that listener.

---

### Q: What is the purpose of Gateway API's `HTTPRoute` `SessionPersistence` policy (experimental), how does it work mechanically, and what are its limitations compared to annotation-based session affinity in classic Ingress?

`SessionPersistence` (attached via `BackendLBPolicy` targeting a `Service`) instructs the data plane to route repeated requests from the same client to the same backend pod, using either a cookie (for HTTP) or a header. The policy specifies `type: Cookie` with an `absoluteTimeout`, `idleTimeout`, and an optional cookie name; the Gateway implementation injects a `Set-Cookie` header on the first response and reads it on subsequent requests to pin the connection. Compared to Ingress annotations (`nginx.ingress.kubernetes.io/affinity: cookie`), `SessionPersistence` is implementation-agnostic and version-controlled as a Kubernetes object, enabling GitOps workflows and RBAC. Key limitations: it is still Experimental channel, so the API may change and not all implementations support it; it does not survive pod restarts (the pinned pod may disappear), so backends must still be designed for session loss; and it does not work transparently with traffic splitting — a 90/10 weight split may conflict with sticky routing. Always pair session persistence with graceful termination (`preStop` hooks, `terminationGracePeriodSeconds`) to minimize disruption when pinned pods are drained.

---

### Q: How would you explain and enforce the Gateway API role-based ownership model (infrastructure provider, cluster operator, application developer) in a real organization, and what breaks when these boundaries are violated?

Gateway API's role model assigns `GatewayClass` ownership to infrastructure providers (cloud/platform team), `Gateway` ownership to cluster operators, and `HTTPRoute`/policy ownership to application developers. In practice this maps to RBAC: the platform team has `create/update` on `GatewayClass` and `Gateway`; app teams have `create/update` on `HTTPRoute` within their namespaces but not on `Gateway`. Violations cause predictable failures: if developers can modify `Gateway` listeners they can redirect other tenants' traffic or expose unauthorized ports; if operators can modify `HTTPRoute` they may inadvertently override canary weights or header rules set by CI/CD pipelines. Enforce the model with `ClusterRole`/`RoleBinding` pairs scoped by namespace, and use `AllowedRoutes` on listeners to prevent cross-namespace attachment without explicit grants via `ReferenceGrant`. Add OPA/Kyverno policies to block `parentRef` pointing to `Gateway` resources in namespaces the team does not own. Audit violations with `kubectl auth can-i --list` reviews in security runbooks. The behavioral signal that a boundary is violated is often subtle — an `HTTPRoute` that is `Accepted` but routes to the wrong backend — so automated conformance tests and status-condition monitoring are essential guardrails.


---

## 🗓️ Added 2026-12-22 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-22 20:41 -->

### Q: How does Gateway API's `HTTPRoute` `backendRefs` weight field interact with endpoints that become unhealthy during a traffic split, and what are the operational risks?

When a backend in a weighted traffic split has all its endpoints fail health checks, most Gateway implementations redistribute that traffic to healthy backends — but the **redistribution behavior is implementation-defined**, not specified by the Gateway API spec. This creates several operational risks:

- **Silent weight distortion**: A 90/10 canary split may silently become 100/0 if the canary's pods crash, masking the failure and defeating the canary's purpose.
- **Cascading overload**: If the primary backend absorbs 100% of traffic it was sized for 90%, it may itself become unhealthy, creating a cascade.
- **No built-in circuit breaker**: Gateway API has no native circuit-breaker resource in the Standard channel; you must rely on `BackendTrafficPolicy` (experimental) or implementation-specific annotations.
- **Observability gap**: The route status does not reflect endpoint health; you must cross-reference `EndpointSlice` state and data-plane metrics to detect the condition.

Best practice: set explicit PodDisruptionBudgets, monitor per-backend error rates as a separate signal from weight, and use `BackendTrafficPolicy` outlier detection where available to fail-fast rather than silently redistribute.

---

### Q: A team reports that adding a second `Gateway` listener with TLS passthrough (`tls.mode: Passthrough`) on port 443 breaks existing TLS termination on the same port. What is happening and how do you fix it?

A `Gateway` listener is uniquely identified by its **protocol, port, and hostname**. Two listeners on port 443 — one `HTTPS` (terminate) and one `TLS` (Passthrough) — have **incompatible protocols for the same port**, which most implementations reject by marking the conflicting listener with an `Accepted: False` or `Conflicted: True` condition. The underlying reason is that TLS passthrough requires the data plane to route based on SNI before decryption, while TLS termination requires decryption first; a single port cannot do both simultaneously for overlapping hostnames. Resolution steps:

1. **Inspect listener status**: `kubectl get gateway <name> -o jsonpath='{.status.listeners}'` to identify which listener is marked conflicted.
2. **Separate by hostname**: If the hostnames are distinct and non-overlapping, some implementations allow both on port 443 — verify your implementation's support matrix.
3. **Separate by port**: Move the passthrough listener to a dedicated port (e.g., 8443) if hostname separation is not viable.
4. **Separate Gateways**: Use distinct `Gateway` objects so each gets its own load balancer IP and there is no port collision at all.

Always consult the `GatewayClass`'s `SupportedFeatures` and your implementation's docs before mixing protocol modes on a single port.

---

### Q: What are the mechanics and pitfalls of using `HTTPRoute` header-based matching for A/B testing, and how does it interact with caching layers in front of the Gateway?

Header-based routing (e.g., matching `X-Variant: B`) in `HTTPRoute` is deterministic and stateless at the Gateway layer — the Gateway evaluates headers on every request and forwards to the matching backend. Key pitfalls:

- **CDN/proxy cache keying**: If a CDN or reverse-proxy cache sits in front of the Gateway and does not include the routing header in its cache key, all users may receive whichever variant was first cached, regardless of their header. Fix by configuring `Vary: X-Variant` on responses and ensuring the CDN respects it.
- **Precedence with other matches**: An `HTTPRoute` rule with both a path match and a header match is more specific than a path-only rule, but within the same specificity tier the first rule in the list wins. Ordering mistakes cause the A/B header rule to never be reached.
- **Header injection by clients**: Unless the header is stripped and re-injected by a trusted component (e.g., a `RequestHeaderModifier` filter upstream), clients can self-select variants, undermining experiment integrity.
- **Missing header fallback**: Requests without the variant header fall through to the next matching rule; ensure the default backend rule exists and is ordered last.
- **Session consistency**: Header-based routing alone provides no session stickiness; combine with `SessionPersistence` or a cookie-injection filter to avoid users switching variants mid-session.

---

### Q: How would you debug and resolve a situation where a `Gateway` object is stuck in `Programmed: False` with reason `AddressNotAssigned` for an extended period after creation?

`AddressNotAssigned` means the data-plane infrastructure (typically a cloud load balancer) has not been provisioned or has not returned an IP/hostname yet. Debugging steps:

1. **Controller logs**: Check the Gateway controller (e.g., `kubectl logs -n <controller-ns> -l app=<controller>`) for cloud API errors — common causes are exhausted Elastic IP quota, missing IAM permissions, or subnet/annotation misconfiguration.
2. **Backing Service**: Most implementations create a `Service` of type `LoadBalancer` for the Gateway. Find it via `kubectl get svc -n <gateway-ns>` and inspect its `status.loadBalancer`; if it too shows no ingress, the cloud controller manager is the failing component.
3. **Events**: `kubectl describe gateway <name>` and `kubectl describe svc <backing-svc>` for cloud-controller events (quota errors, subnet errors, etc.).
4. **`infrastructure.annotations`**: Missing required annotations (e.g., `service.beta.kubernetes.io/aws-load-balancer-subnets`) cause provisioning to stall silently on some clouds.
5. **GatewayClass status**: Confirm the `GatewayClass` itself is `Accepted: True`; a misconfigured or uninstalled controller leaves all Gateways in this state.
6. **Quota and limits**: Check cloud-provider LB quotas; in large clusters, hitting the limit causes new Gateways to queue indefinitely.

Resolution depends on root cause: fix IAM/quota/annotation issues, then delete and recreate the backing Service if the controller does not self-heal, or force a reconcile by adding a no-op annotation to the Gateway object.


---

## 🗓️ Added 2026-12-23 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-23 20:27 -->

### Q: How does Gateway API's `HTTPRoute` handle cross-namespace backend references, and what are the exact steps required to make them work securely?

By default, an `HTTPRoute` can only reference `Services` in its own namespace. To reference a backend in a different namespace, two things must be true simultaneously: the `HTTPRoute`'s `backendRef` must specify the target `namespace`, **and** a `ReferenceGrant` must exist in the *target* namespace explicitly permitting that cross-namespace reference. The `ReferenceGrant` names both the source kind/namespace (e.g., `HTTPRoute` in `team-a`) and the target resource kind (e.g., `Service`). Without the `ReferenceGrant`, the implementation must behave as if the backend does not exist and set a `ResolvedRefs: False` condition on the route — it must never silently forward traffic nor expose an error that leaks the existence of the target service. Common operational pitfalls include: forgetting to scope `ReferenceGrant` to specific resource names (the `spec.to.name` field is optional but strongly recommended for least-privilege), deleting the grant while traffic is live (which immediately breaks routing), and confusing the namespace of the grant (it always lives in the *target* namespace, not the source). Platform teams should enforce `ReferenceGrant` lifecycle via GitOps and audit them periodically, since they are the primary cross-namespace trust boundary in Gateway API.

---

### Q: A cluster runs multiple Gateway API implementations (e.g., Istio and Envoy Gateway installed side by side). What problems arise, and how do you isolate them?

Each implementation watches its own `GatewayClass` (identified by `spec.controllerName`), so coexistence is architecturally supported — but several subtle problems emerge in practice. First, both controllers subscribe to the same CRDs; if either has a webhook or a defaulting mutation, they can race and overwrite each other's status fields or annotations on shared objects. Second, if a `Gateway` or `HTTPRoute` accidentally references a `GatewayClass` owned by the wrong controller, traffic silently goes to the unintended data plane, which is very hard to detect without checking `status.conditions`. Third, RBAC and admission webhooks installed by each implementation may conflict — for example, both registering a `ValidatingWebhookConfiguration` for `gateways.gateway.networking.k8s.io` with overlapping selectors. Mitigation strategies: use strict `namespaceSelector` on webhooks, label `GatewayClass` objects distinctly, monitor `status.controllerName` on accepted `Gateways`, and use separate namespaces for each implementation's control-plane workloads. Regularly audit which controller has set `Accepted: True` on each `GatewayClass` to detect ownership drift.

---

### Q: What is Gateway API's `InfrastructureParameters` (or `parametersRef`) on a `GatewayClass`, and what are the design trade-offs of using it versus implementation-specific annotations?

`GatewayClass.spec.parametersRef` allows an infrastructure provider to point to an arbitrary CRD (e.g., a provider-specific `GatewayConfig` object) that carries implementation-specific tuning — things like load-balancer tier, autoscaling settings, or network topology — without polluting the core `Gateway` or `HTTPRoute` resources with vendor annotations. The key trade-off is portability versus expressiveness: using `parametersRef` keeps the standard resources clean and signals clearly that the extra config is implementation-specific, whereas annotations on `Gateway` objects tend to sprawl, are harder to validate, and couple application teams to infrastructure details. Operationally, `parametersRef` objects can be namespace-scoped or cluster-scoped (the `namespace` field is optional), and the controller must report `ResolvedRefs: False` on the `GatewayClass` if the referenced object is missing or malformed — making misconfiguration visible. A common pitfall is that updating `parametersRef` does not automatically re-trigger reconciliation of existing `Gateway` objects in all implementations; teams should verify their controller's watch semantics. For GitOps workflows, the `parametersRef` target object should be managed in the same PR as `GatewayClass` to avoid a window where the class is accepted but its parameters are absent.

---

### Q: Describe how you would implement and validate mutual TLS (mTLS) between the Gateway and upstream backends using Gateway API, and what operational gaps exist today.

`BackendTLSPolicy` (GA in v1.3) is the standard mechanism: it attaches to a `Service` via `targetRef` and specifies a `tls.caCertificateRefs` pointing to a `ConfigMap` holding the CA that signed the backend's certificate, plus optionally a `tls.hostname` for SNI. When the Gateway data plane establishes a connection to the backend it will verify the backend's certificate against that CA — this is one-way TLS (Gateway→backend). True mTLS (backend also verifies the Gateway's client cert) requires the Gateway to present a client certificate, which is **not yet standardized** in the core API; implementations handle it through `parametersRef` or proprietary annotations, making it a current portability gap. To validate the policy is active, check `BackendTLSPolicy` status conditions (`Accepted`, `ResolvedRefs`) and use the data plane's access logs or a sidecar `tcpdump` to confirm TLS handshake completion. Common operational pitfalls: the `ConfigMap` must exist in the same namespace as the `Service` (not the `HTTPRoute`'s namespace), CA rotation requires updating the `ConfigMap` and confirming the controller reloads it without a Gateway restart, and wildcard SANs in backend certs may not be validated consistently across implementations. Teams should include a backend TLS handshake failure alert (distinct from HTTP 502 alerts) in their observability stack because mTLS failures surface identically to network-level connection refusals.


---

## 🗓️ Added 2026-12-24 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-24 20:28 -->

### Q: How does Gateway API's `HTTPRoute` handle TLS certificate rotation, and what are the operational risks and best practices for zero-downtime certificate updates on a `Gateway` listener?

**Model Answer:**

When a `Gateway` listener references a `Secret` via `certificateRefs`, the controller watches that Secret for changes and re-programs the data plane when it detects an update. The exact behavior depends on the implementation: some controllers (e.g., Envoy Gateway, Contour) perform a hot reload or atomic swap of the certificate without dropping existing connections, while others may briefly interrupt TLS handshakes during the transition.

Key operational risks and best practices:

- **Secret mutation vs. replacement**: Updating the Secret in-place (via `kubectl apply` or cert-manager renewal) is safer than deleting and recreating it, which can cause a gap where the listener has no valid certificate, resulting in immediate handshake failures.
- **Reconciliation lag**: There is always a window between Secret update and data-plane re-programming. Monitor `Gateway` status conditions (`ResolvedRefs: True`) and controller logs to confirm the new cert is loaded before the old one expires; leave a renewal buffer of at least 30 days.
- **cert-manager integration**: When using cert-manager, the `Certificate` resource targets a Secret that Gateway listeners reference. cert-manager renews before expiry and updates the Secret atomically. Ensure the cert-manager controller and Gateway controller are both healthy, since a backlog in either can cause a missed renewal.
- **Multi-listener fan-out**: If the same Secret is referenced by multiple listeners or Gateways, a single Secret update triggers reconciliation across all of them simultaneously, potentially causing a thundering-herd effect on the controller.
- **Validation**: After rotation, verify with `openssl s_client` or `curl -v` that the new certificate serial is served, and alert on certificate expiry as a secondary safety net independent of automation.

---

### Q: A platform team wants to use Gateway API's `HTTPRoute` to implement blue-green deployments with instant cutover (not weighted traffic splitting). How do you design and execute this safely?

**Model Answer:**

Blue-green cutover with Gateway API is achieved by **swapping `backendRefs`** in the `HTTPRoute` rather than using weights, since weights implement gradual splitting rather than instant cutover.

Design approach:

1. **Two Services, one route**: Maintain two Services — `app-blue` (live) and `app-green` (new version). The `HTTPRoute` initially points `backendRefs` exclusively at `app-blue` with `weight: 1`.
2. **Cutover**: Patch the `HTTPRoute` to point `backendRefs` at `app-green`. This is a single atomic API write; the controller re-programs the data plane in one reconciliation cycle, typically within seconds.
3. **Instant rollback**: To roll back, patch `backendRefs` back to `app-blue`. Because the blue deployment is still running and its Service still has endpoints, rollback is as fast as the forward cutover.
4. **Pre-warm green**: Before cutover, optionally send synthetic or shadow traffic to `app-green` using a `RequestMirror` filter on a low-traffic path to validate behavior without customer impact.
5. **Health gate**: Gate the cutover on green's readiness — confirm all Pods are `Ready` and Service endpoints are populated before patching the route. Automate this in CI/CD with a `kubectl rollout status` check.
6. **Session concerns**: Unlike weighted splitting, cutover does not gradually drain sessions. Use connection draining (`preStop` hooks, `terminationGracePeriodSeconds`) on blue Pods post-cutover to handle in-flight long-lived connections (WebSockets, SSE).
7. **Observability**: Instrument a brief monitoring window (5–15 minutes) post-cutover watching error rate, latency p99, and saturation before decommissioning blue.

---

### Q: What is the purpose of Gateway API's `ParentReference` `group` and `kind` fields, and what non-Gateway use cases do they enable?

**Model Answer:**

The `parentRef.group` and `parentRef.kind` fields make `HTTPRoute` (and other route types) attachment polymorphic — a route can attach to any resource type, not just `Gateway`. By default `group: gateway.networking.k8s.io` and `kind: Gateway` are implied, but implementations can support alternative parents.

Key use cases enabled by this extensibility:

- **Service mesh integration**: Implementations like Istio allow routes to attach to a `kind: Service` parent, enabling mesh-internal east-west routing rules (per-service traffic policies) using the same `HTTPRoute` primitives as north-south ingress. This unifies the API surface for both use cases.
- **Custom CRD parents**: A platform can define its own CRD (e.g., `AppGateway`) and register it as a valid parent, allowing tenants to attach routes to platform-specific abstractions while reusing standard route syntax.
- **Multi-mesh federation**: In multi-cluster or federated setups, a custom parent kind can represent a virtual cross-cluster endpoint, with the controller resolving attachment to the appropriate physical gateway in each cluster.
- **Validation implication**: If `group`/`kind` does not match any implementation-recognized parent type, the route's `Accepted` condition will be `False` with reason `InvalidParentReference`, which is a common misconfiguration when migrating from mesh to ingress configs or vice versa.
- **Operational discipline**: Platform teams should document and restrict which parent kinds are supported in their cluster via admission webhooks or OPA policies to prevent routes from attaching to unsupported parent types and silently doing nothing.

---

### Q: Describe how you would perform a live traffic audit to identify all `HTTPRoute` resources in a cluster that have no healthy endpoints behind any of their `backendRefs`, and what remediation steps you would take.

**Model Answer:**

This is a multi-layer investigation combining Kubernetes API queries with data-plane interrogation.

**Discovery steps:**

1. **List all HTTPRoutes and their backends**:
   ```bash
   kubectl get httproutes -A -o json | jq '.items[] | {ns: .metadata.namespace, name: .metadata.name, backends: [.spec.rules[].backendRefs[]? | {svc: .name, port: .port}]}'
   ```
2. **Check route status conditions**: Routes with `ResolvedRefs: False` (reason `BackendNotFound` or `ServiceImportNotFound`) already signal missing Services. Filter with:
   ```bash
   kubectl get httproutes -A -o json | jq '.items[] | select(.status.parents[].conditions[] | select(.type=="ResolvedRefs" and .status=="False"))'
   ```
3. **Check endpoint slices**: For routes with resolved Services, verify the EndpointSlice has at least one ready endpoint:
   ```bash
   kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<svc> -o json | jq '.items[].endpoints[] | select(.conditions.ready==true)'
   ```
4. **Correlate with data-plane**: Query the Gateway's admin API (e.g., Envoy's `/clusters` endpoint via `kubectl port-forward`) to confirm the upstream cluster shows `healthy: 0` hosts, which definitively confirms no traffic can succeed.

**Remediation steps:**

- **Missing Service**: Re-deploy the Service and confirm Pods match the selector.
- **Zero-ready endpoints**: Check Pod readiness probes, PodDisruptionBudgets, and resource pressure causing Pods to stay unready.
- **Cross-namespace backends with no `ReferenceGrant`**: The Service exists but `ResolvedRefs` is `False` due to missing grant — create the appropriate `ReferenceGrant`.
- **Automate ongoing alerting**: Create a Prometheus alert or a periodic CronJob that runs this audit and pages on routes with `ResolvedRefs: False` or routes whose upstream cluster healthy-host count drops to zero, preventing silent black-holing of traffic.


---

## 🗓️ Added 2026-12-25 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-25 20:24 -->

### Q: How does Gateway API's `HTTPRoute` interact with `MergedGateway` mode (as implemented by some controllers like Istio), and what consistency and isolation risks does this introduce?

**Model Answer:**

Some Gateway API implementations (notably Istio) support a "merged Gateway" mode where multiple `Gateway` objects sharing the same `gatewayClassName` and deployment selector are collapsed into a single data-plane proxy instance rather than provisioning separate infrastructure per `Gateway`. Key points an interviewer wants to hear:

- **Mechanism:** The controller watches all `Gateway` objects matching a label selector and merges their listeners into one Envoy/proxy config. This is an implementation-specific extension, not part of the Gateway API spec.
- **Isolation risk:** A misconfigured listener (e.g., duplicate port/hostname, invalid TLS cert) on *any* of the merged `Gateway` objects can destabilize all traffic through the shared proxy, violating the namespace isolation guarantee the multi-Gateway model is supposed to provide.
- **Configuration conflicts:** If two `Gateway` objects in different namespaces define listeners on the same port with overlapping hostnames, merge behavior is implementation-defined and may silently drop one listener—always check per-object `ListenerStatus`.
- **Operational trade-off:** Merged mode reduces infrastructure cost (fewer load balancers, pods) but couples the blast radius; non-merged mode gives stronger isolation at higher cost.
- **Mitigation:** Enforce `GatewayClass` per team/tier with separate controllers, use `Gateway` status `Conditions` and `ListenerStatus` to detect conflicts, and test listener changes in staging before propagating to shared infrastructure.

---

### Q: What is the purpose of Gateway API's `InfrastructureObjectReference` in `Gateway.spec.infrastructure`, and how does it differ from `GatewayClass.spec.parametersRef`?

**Model Answer:**

`Gateway.spec.infrastructure` (introduced in Gateway API v1.1 as a Standard field) allows per-`Gateway` infrastructure customization—such as specifying node selectors, annotations, or labels to be propagated to the provisioned load balancer or service—without requiring a separate `GatewayClass` per configuration variant.

- **`parametersRef` on `GatewayClass`** is cluster-scoped configuration set by the infrastructure provider for *all* `Gateway` objects of that class (e.g., default load balancer type, global annotations). It is typically locked down and not tenant-writable.
- **`Gateway.spec.infrastructure`** is per-`Gateway` and intended for cluster-operator-level customization (e.g., adding cloud provider annotations for internal vs. external LB, or specific resource labels for cost allocation).
- **Key difference:** `parametersRef` is a free-form reference to any object (ConfigMap, CRD), while `spec.infrastructure` is a first-class typed field with defined semantics (`labels`, `annotations`), making tooling and validation more reliable.
- **Trade-off:** Allowing per-`Gateway` infrastructure overrides increases flexibility but widens the attack surface—platform teams should use RBAC to prevent tenants from writing `Gateway.spec.infrastructure` fields that could cause privilege escalation (e.g., forcing internal LB annotations to bypass network controls).
- Always verify your implementation actually reconciles `spec.infrastructure`; support is not universal, and silently ignoring the field is a common source of "works in docs, not in cluster" bugs.

---

### Q: A team is migrating a large number of `Ingress` resources to Gateway API `HTTPRoute` objects. How would you design and execute this migration safely, and what are the most common failure modes?

**Model Answer:**

A safe `Ingress` → `HTTPRoute` migration should be incremental, verifiable, and reversible:

1. **Audit existing Ingress objects:** Catalog all annotations, as many (e.g., `nginx.ingress.kubernetes.io/rewrite-target`, `auth-url`, `proxy-body-size`) have no direct `HTTPRoute` equivalent and require implementation-specific `ExtensionRef` filters or policy attachments.
2. **Run both controllers in parallel:** Keep the Ingress controller running. Create equivalent `HTTPRoute` objects pointing to the same backends but attached to a *new* `Gateway`/listener. Validate behavior in shadow mode before cutting over DNS.
3. **Use `RequestMirror` filter for traffic shadowing:** Mirror a percentage of real traffic to the new Gateway path and compare responses, without user impact.
4. **DNS-based cutover:** Shift DNS weights gradually (weighted Route53/Cloud DNS records) rather than doing a hard switch, allowing rollback by re-weighting.
5. **Common failure modes:**
   - **Annotation parity gaps:** Features like custom auth, CORS, body-size limits require policy CRDs or `ExtensionRef`—silently ignored if not implemented.
   - **Path semantics difference:** NGINX Ingress uses regex paths by default; `HTTPRoute` requires explicit `RegularExpression` match type, which is experimental channel and may not be supported.
   - **TLS certificate references:** Ingress uses `spec.tls[].secretName` in the same namespace; `HTTPRoute` delegates TLS to the `Gateway` listener, so certs must be moved or `ReferenceGrant` configured.
   - **Priority/ordering:** Multiple `Ingress` objects with overlapping paths may have been resolved by controller-specific precedence rules that differ from Gateway API's well-defined specificity model.
6. **Rollback plan:** Keep original `Ingress` objects with `kubernetes.io/ingress.class` annotation changed to a non-existent class (disabling routing) so they can be instantly re-enabled.

---

### Q: How does Gateway API handle the concept of "default backend" (a catch-all when no route matches), and how does this compare to Kubernetes Ingress `defaultBackend`?

**Model Answer:**

Kubernetes `Ingress` has a first-class `spec.defaultBackend` field that the controller routes all unmatched requests to. Gateway API deliberately omits a `defaultBackend` concept at the `Gateway` level, and this has meaningful operational implications:

- **Gateway API's approach:** The closest equivalent is an `HTTPRoute` with a path match of `PathPrefix: /` (the least specific possible prefix), which by the specificity rules will match anything not claimed by a more specific route. This is intentional—it keeps routing logic in the `HTTPRoute` layer where RBAC can control it, rather than embedding it in the `Gateway`.
- **Behavioral difference:** In Ingress, the default backend is a property of the infrastructure; in Gateway API, it's a routing rule owned by a tenant namespace, meaning the platform team must explicitly create and secure it.
- **No-match behavior:** If no `HTTPRoute` claims a request to a listener, the Gateway API spec requires the implementation to return a `404` or `503` (implementation-defined); there is no automatic fallback.
- **Multi-tenant risk:** In a shared `Gateway`, if no catch-all `HTTPRoute` exists, unmatched paths return raw implementation error pages, potentially leaking implementation details. Platform teams should deploy a catch-all `HTTPRoute` in the `Gateway`'s namespace returning a custom 404 response using a `ResponseHeaderModifier` and a fixed-response filter (where supported).
- **Fixed response filters:** Some implementations (e.g., Envoy Gateway) support a `URLRewrite` or vendor `ExtensionRef` to return a static response body; this is not yet standard in the Gateway API spec, so portability varies.


---

## 🗓️ Added 2026-12-26 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-26 19:17 -->

### Q: How does Gateway API's `HTTPRoute` `filters` field interact with `backendRefs`-level filters versus route-level filters, and what are the precedence and ordering semantics a platform team must understand?

`HTTPRoute` supports filters at two scopes: **rule-level** (applied to all requests matching that rule, before backend selection) and **backendRef-level** (applied only to requests forwarded to that specific backend). Rule-level filters execute first, then backendRef-level filters are applied. This means a `RequestHeaderModifier` at the rule level sets headers for all backends in that rule, while a backendRef-level modifier can further augment or override for one specific backend — but the interaction is additive and order-sensitive, so conflicting header sets from both levels can produce surprising results. Only a subset of filter types are permitted at the backendRef level (e.g., `RequestHeaderModifier` and `ResponseHeaderModifier`); filters like `URLRewrite` and `RequestRedirect` are rule-level only, and placing them at the backendRef level is a conformance violation that well-behaved controllers must reject. When debugging unexpected headers or rewrites, always check both scopes — a common mistake is adding a `URLRewrite` at rule level expecting it to apply only to one backend, not realising it rewrites paths for all backends in that rule. Platform teams should document and lint against using both scopes simultaneously to avoid emergent complexity.

---

### Q: A cluster operator notices that `Gateway` objects are being provisioned with public IP addresses even for internal-only services. How would you architect a governance model to prevent this, and what Gateway API primitives support it?

The root cause is typically that `GatewayClass` selection is not restricted — tenants can reference any available `GatewayClass`, including ones that provision external load balancers. The primary enforcement mechanism is **RBAC on `GatewayClass`**: restrict `get`/`list` on specific `GatewayClass` objects to only the namespaces or service accounts that should use them, using `ClusterRole` bindings scoped by resource name. Complement this with an admission webhook or OPA/Kyverno policy that validates `Gateway.spec.gatewayClassName` against an allowlist per namespace. Some implementations support `GatewayClass` with `parametersRef` pointing to a controller-specific config that hardcodes internal annotations (e.g., `cloud.google.com/load-balancer-type: Internal`), so the class itself encodes the intent and operators cannot override it. Additionally, the **`Gateway.spec.infrastructure.annotations`** field (where supported) can be defaulted via a mutating webhook to inject internal-only annotations before the controller processes the object. Audit regularly with `kubectl get gateway -A` and alert on any `Gateway` whose status address resolves to a public IP range outside approved CIDRs.

---

### Q: What is the Gateway API `PolicyAttachment` pattern, how does it differ from annotations and from embedding policy fields directly in route objects, and what are its conformance guarantees?

`PolicyAttachment` is a convention (not a core API type) where implementation-specific CRDs (e.g., `RateLimitPolicy`, `TimeoutPolicy`) attach to Gateway API objects via a `targetRef` field pointing to a `Gateway`, `HTTPRoute`, or similar resource. Compared to **annotations**, policy CRDs are strongly typed, versionable, discoverable via `kubectl`, and can carry status conditions — annotations are stringly typed and invisible to controllers that don't know them. Compared to **embedding policy in routes**, `PolicyAttachment` separates concerns: a platform team can apply a `BackendTrafficPolicy` to an `HTTPRoute` without the route author needing to understand or modify the route. The conformance guarantee is intentionally weak: Gateway API specifies the *pattern* (targetRef structure, status reporting via `PolicyAncestorStatus`) but not the semantics of any specific policy, so portability across implementations is not guaranteed. Key pitfalls include **policy override vs. default** semantics — a policy attached to a `Gateway` is a default that a more-specific `HTTPRoute`-attached policy can override, but implementations vary; always check whether the controller supports hierarchical policy merging. The `PolicyConditionAccepted` status reason `TargetNotFound` is a critical signal when the targeted resource doesn't exist or the policy is in the wrong namespace.

---

### Q: Describe how you would perform a safe, observable migration of a production service from a Kubernetes `Ingress` resource to a Gateway API `HTTPRoute` with zero downtime, including rollback strategy.

**Pre-migration:** Confirm the Gateway API implementation is installed and a `Gateway` with the appropriate listener (hostname, TLS certificate) is `Programmed: True`. Document all Ingress annotations in use and map them to equivalent `HTTPRoute` filters or `PolicyAttachment` CRDs — anything unmapped needs an alternative or an accepted gap. **Parallel run phase:** Create the `HTTPRoute` pointing to the same backend `Service`, but attach it to a *separate* `Gateway` or listener that serves a canary hostname (e.g., `new.example.com`). Run synthetic and real-user traffic against the canary for at least one full traffic cycle, comparing latency, error rate, and header behaviour between old and new paths. **Cutover:** Use DNS weighted routing (e.g., Route 53 weighted records) to shift a small percentage of traffic — say 5% — to the new `Gateway` IP, monitor golden signals for 30 minutes, then increment. Keep the original `Ingress` active throughout; it will continue serving the remaining traffic and acts as the rollback target — rollback is simply shifting DNS weight back to 100% on the old record. **Post-cutover:** Once DNS TTLs have expired and old-path traffic is zero (verify via access logs, not just metrics), delete the `Ingress` and annotate the `HTTPRoute` with the migration date. Ensure the `ReferenceGrant` (if the `HTTPRoute` is in a tenant namespace and the `Gateway` is in an infra namespace) is in place before cutover, as its absence produces a silent 404.


---

## 🗓️ Added 2026-12-27 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-27 19:25 -->

### Q: How does Gateway API's `HTTPRoute` `timeouts.backendRequest` differ from infrastructure-level (e.g., load balancer) idle timeouts, and what happens when they are misaligned?

`timeouts.backendRequest` is an application-layer timeout set within the Gateway data plane, controlling how long the proxy waits for a single attempt to a backend before returning an error response. Infrastructure-level idle timeouts (e.g., a cloud load balancer's 60-second TCP idle timeout or a NAT gateway's connection tracking timeout) operate independently at a lower layer and are not visible to the Gateway controller.

**Misalignment risks:**
- If the LB idle timeout (e.g., 60 s) is shorter than `backendRequest` (e.g., 90 s), the LB silently closes the TCP connection while the proxy is still waiting, producing a `502` or `504` that is hard to attribute.
- If the LB idle timeout is longer but `backendRequest` is very short, the proxy times out and resets the connection, leaving the backend processing a request that the client will never receive — wasted compute and potential data corruption for non-idempotent operations.
- Keepalive settings on backend pods must also be longer than both; a pod-side keepalive shorter than the LB idle timeout causes mid-flight RSTs.

**Best practice:** Set the LB idle timeout > Gateway `backendRequest` timeout > backend keepalive timeout, creating a strict outer-to-inner ordering. Document all three values together in runbooks, since they span three different ownership boundaries (infrastructure provider, platform team, app team).

---

### Q: What is the Gateway API `SupportedFeatures` conformance model, how is it tested, and what should a platform team do when a required feature is listed as unsupported?

Gateway API defines a layered conformance model with **Core** (must implement), **Extended** (should implement, portable), and **Implementation-specific** features. Each `GatewayClass` controller publishes a `SupportedFeatures` list in its status (and in conformance reports) indicating which Extended features — such as `HTTPRouteMethodMatching`, `HTTPRouteQueryParamMatching`, or `HTTPRouteResponseHeaderModification` — it supports.

The official conformance test suite (`go test ./conformance/...`) exercises each feature category and produces a structured report. Implementations submit these reports to the upstream repository for publication.

**When a required feature is unsupported:**
- First verify by reading the implementation's published conformance report and the `GatewayClass` status, not just documentation.
- Assess whether the feature can be approximated via an `ExtensionRef` filter or implementation-specific annotation — but document that this breaks portability.
- If the feature is critical (e.g., `HTTPRouteRequestTimeout`), evaluate switching implementations or filing an upstream issue with a clear use-case.
- As a mitigation, enforce CI-time checks with `kubectl get gatewayclass -o jsonpath='{.status.supportedFeatures}'` and fail pipelines that attempt to use unsupported features, preventing silent no-ops in production.

---

### Q: A platform team wants to enforce mutual TLS (mTLS) between the Gateway and backend services. How would you configure this in Gateway API, and what are the trust chain and operational pitfalls?

**Mechanism:** Use `BackendTLSPolicy` (GA in v1.3) targeting the backend `Service`. Set `tls.validation.caCertificateRefs` to a `ConfigMap` containing the CA that signed backend certificates, and optionally set `tls.validation.hostname` to override SNI. The Gateway data plane then presents a client certificate (configured implementation-specifically, e.g., via `ParametersRef` on the `GatewayClass` or a mesh sidecar) during the upstream TLS handshake.

**Trust chain considerations:**
- The CA in `caCertificateRefs` must match the CA that issued backend pod certificates; if cert-manager is rotating these, ensure the `ConfigMap` is updated before old certificates expire.
- The Gateway's own client certificate must be trusted by backend pods — typically achieved via a service mesh PKI (Istio, SPIRE) or manually mounted secrets.
- SAN/hostname mismatch is the most common handshake failure; use `tls.validation.hostname` explicitly rather than relying on `ClusterIP` DNS names that may not be in the SANs.

**Operational pitfalls:**
- mTLS doubles the certificate rotation surface area; automate with cert-manager and set `renewBefore` conservatively.
- Health checks from cloud load balancers bypass the Gateway and hit backends directly — if backends enforce mTLS, health checks will fail without a separate plaintext or health-check-specific port.
- Tracing certificate expiry requires monitoring both Gateway-presented and backend-presented certs; `x509-certificate-exporter` or similar tooling should scrape both.

---

### Q: Describe how you would implement and test a safe, gradual traffic migration from an `Ingress`-based setup to Gateway API `HTTPRoute` with no downtime, including rollback capability.

**Migration strategy (parallel-stack approach):**

1. **Provision the new Gateway** alongside the existing Ingress controller; both receive traffic independently. Use a separate DNS name or weighted DNS record (e.g., Route 53 weighted routing) so you can shift traffic at the DNS layer without touching application code.
2. **Create shadow `HTTPRoute` resources** mirroring every `Ingress` rule. Use `RequestMirror` filters initially to send a copy of live traffic to the new stack without affecting responses, validating backend compatibility and observability.
3. **Shift traffic incrementally** — move 1 %, 5 %, 20 %, 50 %, 100 % — using DNS weights or by updating the `Ingress` resource's `nginx.ingress.kubernetes.io/canary-*` annotations to drain toward the Gateway. Monitor error rates, latency p99, and upstream timeout rates at each step with a bake period (minimum 30 minutes at each increment for stateful workloads).
4. **Rollback mechanism:** Keep the original `Ingress` resources intact (do not delete) and the old Ingress controller running until 100 % cutover is confirmed stable for ≥ 24 hours. Rolling back is a DNS weight change, achievable in under 60 seconds. Store `Ingress` manifests in Git with a clear deprecation label so they are not accidentally re-applied by CI.
5. **Validation gates:** Automated conformance checks confirm that every hostname and path combination returns the same HTTP status codes from both stacks. Use synthetic monitoring (Blackbox Exporter or external probes) to catch regressions before shifting the next traffic increment. Only delete `Ingress` resources and decommission the old controller after a full post-migration retrospective.


---

## 🗓️ Added 2026-12-29 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-29 00:04 -->

### Q: How does Gateway API's `HTTPRoute` `ResponseHeaderModifier` filter differ from `RequestHeaderModifier`, and what are the security and correctness pitfalls of using each?

**Model Answer:**

`RequestHeaderModifier` mutates headers on the request before it reaches the backend (add, set, or remove headers visible to the upstream service), while `ResponseHeaderModifier` mutates headers on the response before it reaches the client (useful for injecting or stripping CORS, cache-control, or security headers). Key pitfalls include:

- **Order of precedence with backend-set headers:** `ResponseHeaderModifier` at the route level runs after the backend responds, so it can *overwrite* headers the application intentionally sets—teams must decide whether `set` (overwrite) or `add` (append) is appropriate.
- **Sensitive header leakage:** Using `RequestHeaderModifier` to inject internal auth tokens or trace IDs is common, but if those same headers arrive from untrusted clients and are not explicitly *removed* first, the backend receives attacker-supplied values alongside the injected ones.
- **Multiple filters accumulating:** Route-level and backendRef-level filters both apply; if both specify a `ResponseHeaderModifier` for the same header, behavior is implementation-defined and may result in duplicate values.
- **CORS header conflicts:** Implementing CORS via `ResponseHeaderModifier` while the backend also sets `Access-Control-Allow-Origin` will produce duplicate headers, breaking browser enforcement.
- **Removal of hop-by-hop headers:** Some implementations silently ignore attempts to set or remove headers reserved by HTTP/1.1 (e.g., `Connection`, `Transfer-Encoding`); platforms should validate behavior with conformance tests rather than assuming portability.

---

### Q: A platform team wants to implement request body size limits and connection-level rate limits at the Gateway layer. What are the current Gateway API mechanisms for this, and how would you fill the gaps where the standard API is insufficient?

**Model Answer:**

The standard Gateway API (through v1.2) does **not** have first-class fields for request body size limits or connection-level rate limits; these are intentionally out of scope for the core API and must be addressed through extension points:

- **`BackendTrafficPolicy` / `HTTPRoutePolicy`:** Experimental policies in some implementations (e.g., Envoy Gateway's `ClientTrafficPolicy`) expose per-listener or per-route body size limits and connection concurrency caps, but these are vendor-specific CRDs, not portable standard resources.
- **`ExtensionRef` filters:** A route-level `ExtensionRef` pointing to an implementation-defined CRD (e.g., an Envoy `EnvoyPatchPolicy` or a Cilium `CiliumEnvoyConfig`) can inject `max_request_bytes` or token-bucket rate-limit configuration at the xDS level.
- **External rate-limit service:** Route filters can inject a `ratelimit` service call via an `ExtensionRef` backed by a sidecar or external service (e.g., Envoy's external rate-limit gRPC API); this is portable across Envoy-based implementations but requires operating the rate-limit service.
- **Gap management:** Document which limits are enforced by infrastructure (cloud load balancer) vs. the Gateway controller; set `Gateway` listener `allowedRoutes` to restrict blast radius; and use conformance-testing gates so that migrating to a different implementation doesn't silently lose limits.
- **Behavioral note:** Even when body limits are configured, implementations differ on whether they return `413` before or after buffering begins, affecting streaming workloads.

---

### Q: Explain the Gateway API `Accepted` versus `Programmed` condition distinction on a `Gateway` object. Why do both exist, and what real-world scenarios produce a state where `Accepted: True` but `Programmed: False`?

**Model Answer:**

- **`Accepted: True`** means the `Gateway` resource is syntactically valid, its `GatewayClass` exists, the controller has claimed it, and the spec is recognized as something the controller can attempt to fulfill.
- **`Programmed: True`** means the data-plane has been configured and the Gateway is actively serving traffic on at least the specified addresses and ports.
- The two-phase model exists because provisioning infrastructure is asynchronous and can fail independently of spec validity; separating them gives operators precise failure attribution.

**Scenarios producing `Accepted: True, Programmed: False`:**
- Cloud load balancer IP allocation is pending (quota exhausted, subnet full, IAM permission missing).
- TLS certificate referenced via `certificateRefs` exists but the controller cannot read it (missing `ReferenceGrant`, wrong namespace, or the secret lacks a valid cert/key pair).
- An underlying infrastructure resource (e.g., target group, forwarding rule) was deleted out-of-band and the controller is in a reconcile back-off.
- The requested port conflicts with a node firewall rule or reserved port on the nodes, so the controller accepted the spec but the port cannot be opened.
- Controller version skew after an upgrade where new listener modes are recognized as valid spec but the data-plane plugin does not yet support them.

**Operational response:** Inspect `Gateway.status.conditions[Programmed].message` and `status.listeners[*].conditions` for per-listener detail; check controller logs for the reconcile error; use `kubectl events --for gateway/<name>` to see infrastructure-level error messages surfaced as Events.

---

### Q: A team is using `HTTPRoute` with weighted `backendRefs` for a canary rollout and reports that traffic distribution is accurate at low RPS but becomes highly skewed at high RPS when connection pooling is enabled in the client. What is happening and how do you fix it?

**Model Answer:**

The root cause is **connection-level vs. request-level load balancing**. When clients (or intermediary proxies, service meshes, or gRPC stubs) reuse long-lived connections, the Gateway or the client dispatches many requests down a small number of already-established TCP/HTTP2 connections. Weights in `backendRefs` are applied per-request at the proxy layer, but if the client only opens a handful of connections, those connections are statically pinned to whichever backend the initial connection was established to, bypassing per-request weighting.

**Diagnosis steps:**
1. Measure per-connection vs. per-request distribution using access logs split by upstream address.
2. Check whether the data-plane uses per-connection or per-request load balancing for the protocol in use (HTTP/2 multiplexing is especially susceptible).
3. Confirm whether the client is a gRPC stub with a channel pool, an SDK with keep-alive, or an internal proxy.

**Fixes:**
- For HTTP/2 and gRPC, ensure the Gateway performs **request-level** (not connection-level) load balancing—most Envoy-based implementations do this by default on HTTP/2 upstreams when endpoints are configured correctly.
- Reduce client-side connection pool size or set aggressive `max_requests_per_connection` limits so connections cycle more frequently (via `BackendTrafficPolicy` or equivalent CRD).
- Use service-mesh-level (e.g., Istio `DestinationRule`) load balancing in front of the canary backends if the Gateway only does connection-level balancing for the protocol.
- Validate by injecting short-lived clients (e.g., per-request `curl` calls) to establish the true request-level baseline before concluding the Gateway weights are misconfigured.


---

## 🗓️ Added 2026-12-29 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-29 21:44 -->

### Q: How does Gateway API's `HTTPRoute` `URLRewrite` filter interact with `path.replacePrefixMatch` when the matched path contains regex-like characters or trailing slashes, and what are the common bugs this introduces?

**Key points an interviewer wants to hear:**

- `replacePrefixMatch` strips the matched prefix and substitutes the new prefix, but it operates on the **literal matched prefix string** — there is no regex engine involved, so characters like `.` or `*` in paths are treated literally, not as patterns.
- A common bug: matching `/api/v1` and rewriting to `/v1` works for `/api/v1/users`, but if the backend expects a trailing slash (e.g., `/v1/users` vs `/v1users`), the rewrite may concatenate incorrectly depending on the implementation — specifically when the matched path ends without a `/` and the remaining path begins without one.
- Implementations are required to follow the spec: the matched prefix is replaced exactly, so `/api/v1` → `/v1` on request path `/api/v1/users` yields `/v1/users`, but on `/api/v1` (exact) yields `/v1` with no trailing slash, which may 404 on some frameworks expecting `/v1/`.
- A subtle issue occurs when two listeners or rules partially share a prefix (`/api` and `/api/v1`): the more specific rule should win per precedence rules, but a rewrite on the less-specific rule can still fire if the more specific rule is missing, silently transforming paths the team doesn't expect.
- **Mitigation**: always test rewrite behavior with and without trailing slashes; use exact path matches where precision is required; add integration tests that assert the full forwarded path in backend logs, not just the HTTP response code.
- Operationally, enable access logs on the data-plane (e.g., Envoy's `%REQ(:PATH)%` and `%REQ(X-FORWARDED-PREFIX)%`) to verify what path the backend actually receives after rewriting.

---

### Q: What is the Gateway API `ListenerStatus.attachedRoutes` field, how is it computed, and what should a platform team monitor it for in production?

**Key points an interviewer wants to hear:**

- `ListenerStatus.attachedRoutes` is an integer on each listener in `Gateway.status.listeners[]` that reflects how many routes (of any kind — `HTTPRoute`, `TLSRoute`, `TCPRoute`, etc.) have **successfully attached** to that listener — i.e., they reference the listener via `parentRef`, pass validation, and are admitted by the Gateway controller.
- It is computed by the Gateway controller, not by route controllers; a route author sees attachment status in `HTTPRoute.status.parents[].conditions` (the `Accepted` condition), while the operator sees the aggregate count on the Gateway.
- **Why monitor it**: a sudden drop to 0 indicates all routes have detached — common causes are a listener hostname or port change that invalidates existing `parentRef` selectors, a `ReferenceGrant` deletion, or a controller bug after upgrade.
- An unexpected *increase* can signal a misconfigured or malicious tenant route attaching to a shared listener it shouldn't reach — important in multi-tenant clusters.
- Platform teams should alert on `attachedRoutes == 0` for any listener that is expected to serve traffic, and track the metric over time to catch gradual route leakage or orphan routes.
- Pairing this with the `gateway_api_gateway_routes_total` Prometheus metric (exposed by some implementations) gives a richer signal than polling the status field alone.

---

### Q: A team wants to progressively migrate traffic from an in-cluster legacy service to an external managed API (outside the cluster) using Gateway API. What are the exact mechanisms and limitations you would use?

**Key points an interviewer wants to hear:**

- Gateway API supports **`backendRefs` with weighted targets**, so you can split traffic between the in-cluster `Service` and an external endpoint — but the external target must be reachable. The standard mechanism is to create a Kubernetes `Service` of type `ExternalName` (or use a `ServiceEntry` in Istio meshes) pointing to the external hostname, then reference it as a `backendRef`.
- Alternatively, some implementations support `backendRefs` with a `group: gateway.networking.k8s.io` and `kind: Backend` (experimental) or vendor-specific `BackendReference` extensions that accept a URL directly — check conformance before relying on this.
- **Limitation**: `ExternalName` services do not support `targetPort` remapping and have known issues with TLS SNI (the SNI presented to the backend is the `ExternalName` CNAME, not the original hostname), which can break HTTPS backends; use `BackendTLSPolicy` to explicitly set the SNI if supported.
- For traffic shifting, start at 95/5 (legacy/external), validate error rates and latency in both directions, then step to 80/20, 50/50, 0/100 — use `HTTPRoute` weight changes (a single field edit) for each step, minimizing blast radius.
- **Observability gap**: external backends won't emit in-cluster metrics, so ensure the Gateway's access logs and upstream response time metrics are captured before cutting over, to establish a baseline.
- Once migration is complete, remove the legacy `backendRef` and the `ExternalName` service; leaving orphaned services with 0 weight still consume DNS resolution cycles on every request in some implementations.

---

### Q: How does the Gateway API conformance test suite work, what does it mean for a controller to claim "Extended" conformance, and how should a platform team validate conformance claims before adopting a new implementation?

**Key points an interviewer wants to hear:**

- The Gateway API project ships an **official conformance test suite** (`sigs.k8s.io/gateway-api/conformance`) that implementations run against a real cluster; tests are tagged with `SupportedFeatures` strings (e.g., `HTTPRouteQueryParamMatching`, `HTTPRouteResponseHeaderModification`) organized into **Core**, **Extended**, and **Implementation-specific** tiers.
- **Core** features must be supported to claim any conformance; **Extended** features are optional but standardized — an implementation claiming `Extended` for a specific feature must pass all tests tagged with that feature; **Implementation-specific** features are outside the spec and carry no portability guarantee.
- Implementations submit a conformance report (a YAML file) to the Gateway API repo; the project publishes these at `gateway-api.sigs.k8s.io/implementations` — platform teams should read the report for the **exact version** they intend to deploy, not a newer or older one.
- **Validation steps before adoption**: (1) run the conformance suite yourself against the target cluster version and implementation version — don't trust a stale report; (2) check which Extended features your platform actually needs (e.g., `HTTPRouteMethodMatching`, `HTTPRouteRequestMirror`) and verify they appear as passing; (3) review open GitHub issues tagged with the implementation name in the Gateway API repo for known failing tests.
- A common trap: an implementation may pass conformance for Gateway API v1.0 but not v1.1 — conformance reports are version-specific, so a cluster upgrade that bumps the CRD version can expose gaps.
- Behavioral: even a fully conformant implementation has latitude in *how* it provisions infrastructure (e.g., one LB per Gateway vs. shared), which affects cost and HA design — conformance tests do not cover infrastructure topology, only data-plane behavior.


---

## 🗓️ Added 2026-12-30 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-30 23:43 -->

### Q: How does Gateway API's `HTTPRoute` `RequestRedirect` filter differ from a `URLRewrite` filter, and when should a platform team choose one over the other?

**Answer:**
- **`RequestRedirect`** returns a 3xx HTTP response to the client, instructing the browser or caller to re-issue the request to a new URL; the redirect is client-visible and costs an extra round-trip.
- **`URLRewrite`** silently rewrites the request URL before forwarding it upstream; the client never sees the new path/hostname and there is no extra round-trip.
- Use `RequestRedirect` for permanent or temporary canonical URL changes (HTTP→HTTPS enforcement, `www` → apex domain, legacy path deprecation) where SEO, bookmarks, or caching semantics matter.
- Use `URLRewrite` when the backend expects a different path than what clients publish (e.g., strip a path prefix before hitting an internal API, or rewrite the `Host` header to match a backend's vhost config).
- A common pitfall: using `RequestRedirect` when both filter types are set on the same rule — the spec forbids combining them, and controllers should mark the route `Accepted: False` with reason `UnsupportedValue`.
- For HTTP→HTTPS redirection, `RequestRedirect` with `scheme: https` and `statusCode: 301` is the idiomatic Gateway API pattern; embedding it at the listener level (e.g., a port-80 `HTTPRoute` on a dedicated listener) keeps TLS concerns separated from application routes.

---

### Q: A team wants to serve traffic on a wildcard hostname (`*.example.com`) via `HTTPRoute` while also having a more specific route for `api.example.com`. Explain the exact hostname matching precedence rules and any caveats.

**Answer:**
- Gateway API specifies that **more specific hostnames always win**: an exact match (`api.example.com`) takes precedence over a wildcard (`*.example.com`) regardless of rule order or which `HTTPRoute` object was created first.
- Wildcard matching is **single-label only** — `*.example.com` matches `api.example.com` but not `v1.api.example.com`; a second wildcard level requires a separate `*.api.example.com` hostname.
- When an `HTTPRoute` declares both an exact and a wildcard hostname, the controller must evaluate each inbound hostname against all routes and pick the most specific match per request, not per route.
- If two routes have equal hostname specificity (e.g., both declare `*.example.com`), path and header match precision acts as the tiebreaker per the route rule ordering rules.
- A `Gateway` listener's `hostname` field acts as a **filter**: an `HTTPRoute` whose hostnames do not intersect with the listener hostname will not attach, and `ListenerStatus.attachedRoutes` will not include it.
- Operational caveat: wildcard TLS certificates must cover both the wildcard listener hostname and be present in the `Gateway`'s `certificateRefs`; forgetting to include the cert for the specific subdomain causes TLS handshake failures even if routing is correct.

---

### Q: Describe how you would implement and validate a path-based traffic split where 10% of requests to `/checkout` are routed to a new experimental service, ensuring the split is statistically meaningful in load tests.

**Answer:**
- Define an `HTTPRoute` with a single rule matching path prefix `/checkout` and two `backendRefs`: the stable service with `weight: 90` and the experimental service with `weight: 10`.
- Gateway API weights are **proportional, not percentage**: if only one backend is healthy, all traffic goes there regardless of weight, so health checks on both services must be validated first.
- Statistical validity requires sufficient request volume — with a 90/10 split, at least ~1,000 requests are needed to observe ~100 experimental hits and reduce sampling noise below 5%; factor this into load test duration and RPS.
- Use distinct metrics labels (e.g., Envoy `cluster_name` or Istio telemetry `destination_service`) to verify actual distribution, not just expected distribution — controllers implement weights at the endpoint selection level and rounding on small batches can skew short tests.
- Validate that the load test tool is **not** reusing a single long-lived connection per worker thread; HTTP/1.1 keep-alive concentrates all requests on one upstream connection, causing the split to appear 0/100 until a new connection is opened.
- For exact reproducibility, consider supplementing with header-based routing (`X-Experiment: true`) so QA can deterministically target the experimental backend without probabilistic interference.
- After validation, promote by adjusting weights incrementally (50/50 → 90/10 reversed → 0/100) rather than a single jump, and monitor error rate and p99 latency at each step.

---

### Q: A platform team is considering using Gateway API's experimental `Infrastructure` field on `GatewayClass` to provision cloud load balancers via a custom controller. What are the design responsibilities of such a controller, and what failure modes should be anticipated?

**Answer:**
- A custom `GatewayClass` controller must watch `Gateway` objects whose `spec.gatewayClassName` references its class, reconcile them against cloud provider APIs (e.g., AWS NLB, GCP HTTPS LB), and reflect status back via `Gateway.status.conditions` (`Accepted`, `Programmed`) and `status.addresses`.
- The controller must implement **idempotent reconciliation**: cloud API calls may fail transiently, so each reconcile loop should check existing infrastructure state before creating new resources to avoid duplicate load balancers.
- **Finalizer management** is critical: the controller should add a finalizer to `Gateway` objects on creation and remove it only after successfully deprovisioning the cloud resource; skipping this causes orphaned cloud load balancers on `kubectl delete gateway`.
- Cloud API rate limits (e.g., AWS EC2 describe-instance-status quotas) can throttle reconciliation under high `Gateway` churn; implement exponential back-off and use controller-runtime's `RateLimitingQueue`.
- Address propagation lag is a common failure mode: the cloud LB may take 2–5 minutes to become addressable, during which `Gateway.status.addresses` is empty and downstream `HTTPRoute` attachment appears pending — expose this via a `Programmed: False / Reason: AddressNotAssigned` condition with an informative message.
- Drift detection is often overlooked: an operator may manually delete the cloud LB via the console; the controller must detect this on reconcile (e.g., 404 from cloud API) and re-provision or surface an alert rather than silently serving stale status.
- Security consideration: the controller's service account needs cloud IAM permissions scoped to the minimum required (create/delete/describe LB, manage target groups); overly broad permissions violate least-privilege and are a common audit finding.


---

## 🗓️ Added 2026-12-31 (auto-generated · 4 new Q&A)

<!-- agent:2026-12-31 21:12 -->

### Q: How does Gateway API's `HTTPRoute` interact with Kubernetes `EndpointSlices` versus legacy `Endpoints` objects, and what operational problems can arise when a cluster or controller does not fully support `EndpointSlices`?

**Model Answer:**

Gateway API implementations (like Envoy Gateway, Istio, Contour) rely on the data plane to discover backend pod IPs. Modern controllers consume `EndpointSlices` exclusively because they scale better (each slice caps at 100 endpoints vs. one monolithic `Endpoints` object). Key operational points:

- **Controller requirement:** If a Gateway controller is built against the `EndpointSlices` API but `EndpointSliceProxying` is disabled or the `discovery.k8s.io/v1` API group is unavailable (old cluster), the controller may silently see zero endpoints and return 503s even though pods are healthy.
- **Split-brain risk:** Some controllers watch both; if they reconcile them independently and there is a replication lag between `Endpoints` and `EndpointSlices` (can happen during rapid pod churn), traffic may briefly route to stale IPs.
- **Topology-aware routing:** `EndpointSlice` hints (zone labels) are what controllers use for topology-aware load balancing. If hints are absent or the `service.kubernetes.io/topology-mode` annotation is not set, the controller falls back to random selection, which may violate latency SLOs.
- **Debug path:** Check `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` and confirm the controller's logs reference `EndpointSlice` events, not just `Endpoints`. Verify `Programmed` condition is `True` and backend health checks pass.

---

### Q: A multi-tenant cluster uses Gateway API with namespace-scoped `HTTPRoutes`. A tenant reports intermittent 502s that correlate with other tenants deploying new routes. What systemic causes would you investigate, and how would you isolate tenant blast radius?

**Model Answer:**

Intermittent 502s tied to other tenants' deployments point to **control-plane reconciliation contention** or **data-plane reload instability**:

- **Hot reload storms:** Every new `HTTPRoute` admission triggers a data-plane config regeneration. Some implementations (especially those wrapping Envoy xDS) serialize updates; under high churn, a reload that briefly drains in-flight connections causes 502s for all tenants sharing that `Gateway`.
- **xDS NACK propagation:** A malformed route from another tenant can cause Envoy to NACK an entire config snapshot, temporarily reverting to the previous config or dropping updates for all routes in that gateway.
- **Shared `Gateway` resource contention:** If all tenants attach to a single `Gateway`, the `attachedRoutes` count grows and the controller must recompute the full merged route table on every change. Investigate controller reconciliation queue depth and latency metrics.
- **Isolation remediation:** Use separate `Gateway` objects per tenant tier, enforced via `GatewayClass` parametersRef or namespace-level RBAC preventing cross-gateway attachment. Enable graceful reload / incremental xDS (delta xDS) in the implementation to reduce blast radius.
- **Observability signals:** Watch for spikes in controller reconcile duration, Envoy `update_rejected` stats, and 502 rate correlated with `HTTPRoute` creation events in audit logs.

---

### Q: What is the Gateway API `Infrastructure` label and annotation propagation feature on `Gateway`, and what are the security and operational risks of allowing tenants to influence infrastructure resource labels?

**Model Answer:**

`Gateway.spec.infrastructure.labels` and `Gateway.spec.infrastructure.annotations` (GA in v1.1) allow the `Gateway` author to propagate metadata onto the underlying infrastructure objects (cloud load balancers, `Services`, etc.) that the controller provisions. Key considerations:

- **Intended use cases:** Attaching cloud billing tags, internal cost-center labels, or annotations that trigger external controllers (e.g., `external-dns`, `cert-manager`, cloud IAM binders).
- **Security risk — label injection:** If tenants can write `Gateway` objects, they can inject arbitrary labels onto cloud resources. A malicious or misconfigured tenant could set labels that match selectors of unrelated infrastructure controllers, causing those controllers to adopt or modify shared resources (e.g., overwriting a shared load balancer's config).
- **Annotation escalation:** Annotations like `service.beta.kubernetes.io/aws-load-balancer-internal: "false"` can flip a private load balancer public. Implementations should maintain a blocklist or allowlist of propagatable annotation keys.
- **Mitigation:** Use `ValidatingAdmissionPolicy` (CEL) to restrict which label/annotation keys tenants may set on `Gateway.spec.infrastructure`. The cluster operator (not tenant) should own `GatewayClass` parametersRef defaults that cannot be overridden at the `Gateway` level.
- **Controller behavior variance:** Not all implementations support this field; check `SupportedFeatures` and validate that unapplied infrastructure metadata is surfaced as a condition rather than silently dropped.

---

### Q: How does Gateway API handle wildcard hostname matching across `Gateway` listeners and `HTTPRoute` hostnames, and what are the precise precedence and conflict rules when both a wildcard and an exact hostname could match the same request?

**Model Answer:**

Hostname matching in Gateway API follows a **most-specific-wins** rule applied at two levels:

1. **Listener-level (Gateway):** A `Gateway` listener's `hostname` field can be an exact name (`app.example.com`), a wildcard (`*.example.com`), or empty (matches all). An `HTTPRoute`'s `parentRef` binds to a listener only if the route's hostname is *more specific than or equal to* the listener's hostname — a route with `app.example.com` can attach to `*.example.com` but not vice versa.

2. **Route-level precedence:** When multiple `HTTPRoute` objects have hostnames that match the same incoming `Host` header, the implementation selects the **most specific** match: exact hostname beats single-level wildcard (`*.example.com`) beats broader wildcards. If two routes tie on hostname specificity, path and header match specificity determine priority (longer/more-specific path wins, then header match count).

3. **Conflict behavior:** Unlike some Ingress controllers that silently merge, Gateway API requires implementations to surface conflicts via `HTTPRoute` status conditions (`Accepted: False`, reason `HostnameConflict` or similar). Both routes may remain in place but only one will be programmed for the conflicting hostname.

4. **Empty hostname edge case:** An `HTTPRoute` with no `hostnames` field inherits all hostnames from its attached listener. If the listener also has no hostname restriction, the route matches all traffic on that listener — a common misconfiguration that inadvertently shadows more specific routes from other tenants.

5. **Operational check:** Always inspect `HTTPRoute.status.parents[].conditions` for `Accepted` and validate with `kubectl describe httproute` to confirm which hostnames were actually programmed by the controller.


---

## 🗓️ Added 2027-01-01 (auto-generated · 4 new Q&A)

<!-- agent:2027-01-01 21:35 -->

### Q: How does Gateway API's `HTTPRoute` `timeout` field interact with streaming responses (e.g., Server-Sent Events or chunked transfer encoding), and what are the pitfalls?

**Model Answer:**

Gateway API `HTTPRoute` timeouts (`timeouts.request` and `timeouts.backendRequest`) measure wall-clock time from request start to response completion. For streaming responses (SSE, chunked transfer, WebSocket-like long-polls), the connection is intentionally long-lived, so a finite `timeouts.request` will terminate healthy streams prematurely once the deadline is reached.

Key pitfalls and guidance:

- **`timeouts.request` vs `timeouts.backendRequest`:** `request` covers the full client→gateway→backend→client cycle; `backendRequest` covers only the gateway→backend leg. For streaming, both can cause premature termination.
- **Implementation behavior varies:** Some controllers (e.g., Envoy-based) reset the stream with a `408` or TCP RST; others silently close the connection. Clients see this as an unexpected EOF.
- **Workaround options:** Set `timeouts.request` to `0` (which many implementations interpret as "no timeout") for routes serving streaming endpoints, or split streaming paths into a dedicated `HTTPRoute` rule with no timeout, while keeping strict timeouts on non-streaming rules.
- **Infrastructure-level idle timeouts still apply:** Even with no `HTTPRoute` timeout, the cloud load balancer or proxy in front may impose its own idle timeout (e.g., AWS ALB default 60 s). This must be tuned independently.
- **Behavioral gap in spec:** The Gateway API spec does not define special streaming semantics; platform teams must document per-route timeout policy and test with actual streaming clients during conformance validation.

---

### Q: A platform team wants to use Gateway API to expose services over both HTTP/2 and HTTP/3 (QUIC). What are the current limitations, and how would you design for it?

**Model Answer:**

Gateway API currently has no first-class `protocol: HTTP3` or QUIC listener type in the stable API surface. HTTP/2 is generally handled transparently for TLS listeners (via ALPN negotiation), but HTTP/3 requires UDP/QUIC support that most implementations treat as implementation-specific configuration via `GatewayClass` `parametersRef` or vendor annotations.

Design approach and limitations:

- **HTTP/2:** Works automatically on `HTTPS` listeners when the backend supports h2; use `appProtocol: kubernetes.io/h2c` on the `Service` port to signal h2c (cleartext HTTP/2) to the gateway for backend connections.
- **HTTP/3 / QUIC:** Requires the implementation to open a UDP port alongside TCP 443. Currently expressed via implementation-specific `parametersRef` (e.g., Envoy Gateway's `EnvoyProxy` CRD). No portable Gateway API abstraction exists yet.
- **Alt-Svc header:** The implementation must inject `Alt-Svc: h3=":443"` response headers to advertise QUIC to browsers; this is not yet a standard Gateway API `ResponseHeaderModifier` pattern and must be confirmed per-implementation.
- **Firewall/infrastructure:** UDP 443 must be open through cloud security groups and load balancers—commonly overlooked when migrating from TCP-only configurations.
- **Fallback:** Design routes so HTTP/1.1 and HTTP/2 clients continue to work; QUIC should be additive, not a hard dependency.
- **Roadmap:** Track the Gateway API `BackendProtocol` and future `ListenerProtocol` extensions; avoid building deep implementation-specific logic that blocks a future portable upgrade path.

---

### Q: Explain how Gateway API's `HTTPRoute` precedence rules interact with a `Gateway` that merges routes from multiple namespaces. What failure modes arise, and how would you prevent them?

**Model Answer:**

When a `Gateway` allows routes from multiple namespaces (via `listeners[].allowedRoutes.namespaces.from: All` or `Selector`), routes from different namespaces can attach to the same listener. The Gateway API specification defines match precedence: more specific matches (longer path prefix, exact over prefix over regex, more header matches) win regardless of namespace. There is **no namespace-level priority knob** in the stable API.

Failure modes:

- **Silent shadowing:** A tenant's exact-match route `/api/v1/health` in namespace A supersedes another tenant's prefix-match `/api` in namespace B for that path—the namespace-B team sees unexpected 404s for that subpath with no obvious cause.
- **Hostname conflicts:** Two `HTTPRoute`s in different namespaces claim the same hostname and overlapping paths; behavior is implementation-defined when matches are truly equal (same specificity). The spec says implementations should return `409`-equivalent status on the route, but not all do.
- **Cross-tenant information leakage:** A misconfigured `HTTPRoute` in one tenant namespace can accidentally intercept traffic destined for another tenant if path specificity allows it.

Prevention strategies:

- Use **dedicated `Gateway` per tenant** or per team rather than shared multi-tenant listeners, accepting higher infrastructure cost for stronger isolation.
- Apply **OPA/Kyverno admission policies** to restrict which hostnames and path prefixes each namespace may claim, validated against a central registry.
- Monitor `RouteParentStatus` conditions (`ResolvedRefs`, `Accepted`) for each attached route and alert on `PartiallyInvalid` or conflicting status.
- Leverage `ReferenceGrant` and namespace selectors conservatively; prefer an allowlist of specific namespaces over `from: All`.

---

### Q: A security audit flags that your Kubernetes Ingress (NGINX) is exposing the `Server: nginx` and `X-Powered-By` response headers. How do you suppress these in Gateway API, and how does the approach differ from the Ingress annotation method?

**Model Answer:**

**Ingress (NGINX) approach:** Suppress headers via controller-specific annotations or ConfigMap keys—e.g., `nginx.ingress.kubernetes.io/configuration-snippet` with `more_clear_headers 'Server';` or the `hide-headers` ConfigMap option. This is non-portable and tightly coupled to the NGINX controller version.

**Gateway API approach:**

1. **`ResponseHeaderModifier` filter on `HTTPRoute`:** Add a `remove` entry for each header in the route's `filters` list. This is portable across any conformant implementation that supports `ResponseHeaderModifier` (a Core-conformance feature):
   ```yaml
   filters:
     - type: ResponseHeaderModifier
       responseHeaderModifier:
         remove:
           - Server
           - X-Powered-By
   ```
2. **Scope:** Apply at the route rule level (affects specific paths) or duplicate across all rules for blanket removal. There is no single "global default filter" on a `Gateway` object in the stable API—each `HTTPRoute` rule must declare its own filters.
3. **Implementation-level suppression:** Some controllers suppress `Server` at the proxy layer regardless (Envoy strips or replaces it by default). Confirm actual behavior with `curl -I` after deployment; don't assume filter application.
4. **`PolicyAttachment` extension:** Some implementations offer a vendor `SecurityPolicy` CRD (e.g., Envoy Gateway) attachable to a `Gateway` or `HTTPRoute` that strips headers globally—more ergonomic for platform-wide enforcement but not portable.
5. **Audit gap:** Unlike Ingress annotations that are visible on the `Ingress` object itself, Gateway API filters are embedded in `HTTPRoute` YAML; ensure your policy-as-code pipeline scans `HTTPRoute` resources and enforces mandatory `remove` entries via admission webhooks.
