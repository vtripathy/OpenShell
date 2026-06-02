---
authors:
  - "@rohancmr"
state: draft
links:
  - https://github.com/NVIDIA/OpenShell/issues/1678
  - https://github.com/NVIDIA/OpenShell/pull/1680
---

# RFC 0005 - Platform-Managed Kubernetes Sandboxes

## Summary

This RFC proposes a platform-managed Kubernetes sandbox provisioning model for
OpenShell. In this model, a Kubernetes platform owns tenant onboarding,
namespace creation, quotas, network policy, secret synchronization, policy
compilation and scheduling. OpenShell remains the sandbox execution plane: the
gateway receives a trusted sandbox request from the platform and provisions the
sandbox in the platform-selected namespace with the supplied policy, approved
Kubernetes Secret-backed credentials, placement metadata, and optional Agent
Sandbox allocation settings.

The proposal adds first-class support for:

- requesting a target Kubernetes namespace per sandbox;
- resolving provider credentials from approved Kubernetes Secrets;
- creating Agent Sandbox `SandboxClaim` resources when requested;
- selecting a `SandboxWarmPool` for low-latency or placement-controlled
  workloads;
- propagating tenant, owner, namespace, policy and placement metadata through
  OpenShell and Kubernetes resources; and
- emitting lifecycle events that platform schedulers and cleanup controllers can
  consume.

## Motivation

Kubernetes platforms that host multiple customers and workloads often need to
run AI-agent tool execution, generated code, MCP clients, model clients and
workflow-specific automation in secure, isolated sandbox environments. The
platform can own the enterprise control-plane responsibilities:

- tenant and project onboarding;
- namespace creation and lifecycle;
- namespace labels, quotas, `LimitRange` and `NetworkPolicy` objects;
- policy-pack selection and policy compilation;
- Vault/External Secrets Operator-backed Kubernetes Secret creation;
- scheduling, quota and audit; and
- cleanup of short-lived execution environments.

OpenShell is a good fit as the sandbox execution plane behind that platform.
The platform should decide tenant authorization, target namespace, final policy,
approved secrets and runtime placement profile. OpenShell should then provision
and operate the sandbox in the requested Kubernetes namespace with the supplied
final policy and approved Kubernetes Secret references.

Today, the required integration hooks are not all available:

- The Kubernetes driver is configured with one sandbox namespace and creates
  Agent Sandbox `Sandbox` resources in that configured namespace. A single
  sandbox namespace is not a sufficient multi-tenant boundary because all
  customer sandboxes share the same namespace-level quota, RBAC/service account
  surface, NetworkPolicy scope, image pull secret surface, labels, cleanup
  lifecycle and blast-radius domain. Platform-managed tenants need separate
  namespaces so each customer or workload class can have its own quota,
  default-deny policy, approved ingress/egress, service accounts, labels,
  audit metadata and cleanup lifecycle.
- The sandbox create path does not expose a trusted platform-selected target
  namespace.
- OpenShell provider credentials are stored in OpenShell provider records;
  provider/provider-v2 attachment does not accept Kubernetes `Secret`
  references as the credential source.
- The Kubernetes driver does not expose `SandboxClaim` and `SandboxWarmPool` as
  the platform allocation path for warm pools or template-backed placement.

Without these hooks, a Kubernetes platform would need workarounds such as one
OpenShell Gateway per tenant, storing customer credentials in OpenShell provider
records instead of Kubernetes Secrets, or using a shared sandbox namespace.
Those options are harder to operate and weaker as a multi-tenant isolation
model.

## Non-goals

- Making OpenShell the full multi-tenant Kubernetes platform. The platform owns
  tenant onboarding, namespace creation, quota, RBAC, NetworkPolicy, external
  secret synchronization, policy compilation, audit and cleanup.
- Letting untrusted callers choose arbitrary namespaces or Kubernetes Secrets.
  This RFC assumes a trusted platform control plane calls this API.
- Changing OpenShell policy semantics. The platform composes the final sandbox
  policy and passes it to OpenShell; policy compilation is outside this RFC.
- Requiring one OpenShell Gateway per tenant. Gateways may still be sharded by
  cluster, capacity, compliance domain or risk profile, but that should not be
  required solely to place sandboxes in different namespaces.

## Proposal

### Control-plane model

The Kubernetes platform performs onboarding and request validation before
calling OpenShell:

1. Create or reconcile the tenant namespace.
2. Apply namespace labels, `ResourceQuota`, `LimitRange`, RBAC, image pull
   secrets, runtime constraints and default-deny `NetworkPolicy`.
3. Compile the sandbox policy from platform base policy, tenant policy pack and
   approved endpoint policy.
4. Configure External Secrets Operator or an equivalent controller so Vault
   material syncs into approved Kubernetes Secrets in the OpenShell gateway
   namespace.
5. Select approved Secret references for the requested access profile.
6. Select runtime placement: `RuntimeClass`, node selector, tolerations,
   resource requests/limits, device profile and optional warm pool.
7. Call OpenShell Gateway with namespace, final policy, Secret refs, metadata
   and placement.

OpenShell Gateway then:

1. Resolves approved Kubernetes Secret references from the gateway namespace as
   a provider credential source.
2. Provisions the sandbox in the requested namespace.
3. Uses `SandboxClaim` when requested, optionally targeting a `SandboxWarmPool`.
4. Propagates tenant, project, owner, policy hash, namespace, profile and
   request metadata to OpenShell and Kubernetes resources.
5. Emits lifecycle events for scheduling, readiness, policy load, credential
   load, failure and cleanup.

```mermaid
flowchart TB
    Workload["Tenant app or workload request"] --> Platform["Kubernetes platform control plane"]

    subgraph PlatformOwned [Platform owned decisions and reconciliation]
        Platform --> Tenant["Resolve tenant, owner and project"]
        Tenant --> Namespace["Create or reconcile requested namespace<br/>labels, quota, RBAC, NetworkPolicy, image pull secrets"]
        Tenant --> Policy["Compile final sandbox policy<br/>base policy + tenant policy + approved endpoint policy"]
        Tenant --> SecretSync["Reconcile approved credentials<br/>Vault or external source to ESO to Kubernetes Secret"]
        Tenant --> Placement["Select runtime placement<br/>RuntimeClass, resources, node selector, tolerations, warm-pool profile"]
        Namespace --> Request["Build trusted sandbox request<br/>namespace + policy + Secret refs + placement + metadata"]
        Policy --> Request
        SecretSync --> Request
        Placement --> Request
    end

    Request --> Gateway["Private OpenShell Gateway<br/>called by platform controller"]

    subgraph OpenShellOwned [OpenShell owned sandbox execution]
        Gateway --> CredentialResolver["Resolve approved Secret refs<br/>as provider credential material"]
        Gateway --> PolicyLoad["Attach supplied sandbox policy"]
        Gateway --> Driver["Kubernetes compute driver"]
        CredentialResolver --> Driver
        PolicyLoad --> Driver
        Driver --> Allocation{"Allocation mode"}
        Allocation -->|Direct path| Sandbox["Create agents.x-k8s.io/Sandbox<br/>in requested namespace"]
        Allocation -->|Claim path| Claim["Create agents.x-k8s.io/SandboxClaim<br/>in requested namespace"]
        Claim --> WarmPool["Optional SandboxWarmPool<br/>and approved SandboxTemplate"]
    end

    Sandbox --> AgentController["Agent Sandbox controller"]
    Claim --> AgentController
    WarmPool --> AgentController
    AgentController --> Pod["Sandbox pod<br/>OpenShell supervisor"]
    Pod -->|Outbound supervisor connection| Gateway
    Gateway --> Events["Lifecycle status and events<br/>accepted, provisioning, ready, failed, deleted"]
    Events --> Platform
```

### Request shape

The exact API can be protobuf-native, driver-specific configuration, or a
combination of both. The important behavior is that the request carries a
trusted namespace, provider credential source references, allocation mode,
placement metadata and auditable ownership metadata.

Example shape:

```yaml
tenant: team-a
owner: service:agent-backend
namespace: openshell-rce-team-a-job-abc123
metadata:
  project: code-review
  request_id: req-abc123
  policy_hash: sha256:abc123
policy:
  compiledPolicyRef: platform-policy-team-a-git-read-sha256-abc123
credentialsFrom:
  - provider: git-readonly
    secretKeyRef:
      namespace: openshell-system
      name: team-a-runtime-credentials
      key: git_token
runtime:
  class: gvisor
  nodeSelector:
    platform.example.com/node-pool: secure-rce
  tolerations:
    - key: platform.example.com/secure-rce
      operator: Exists
resources:
  requests:
    cpu: "1"
    memory: 2Gi
  limits:
    cpu: "2"
    memory: 4Gi
agentSandbox:
  allocation: SandboxClaim
  template: python-rce-base
  warmPool: rce-python-base
ttlSeconds: 1800
```

### Target namespace

The Kubernetes driver should support a trusted request namespace in addition to
its configured default namespace. When the request namespace is omitted, the
driver keeps existing behavior and provisions into the configured namespace.

When the request namespace is present, the driver uses it as the namespace for
the Agent Sandbox resource it creates. OpenShell does not need to create the
namespace in this RFC; the platform is responsible for creating and reconciling
it before the sandbox request.

### Kubernetes Secret-backed provider credentials

OpenShell should allow provider credentials to be sourced from approved
Kubernetes Secret references in the gateway namespace.

This is not intended to pass raw secret values to the child process as plain
environment variables. The desired model is:

1. The platform creates or reconciles Kubernetes Secrets through ESO or another
   approved secret controller.
2. The platform passes approved Secret references to OpenShell.
3. The gateway resolves those references as provider credential material.
4. Existing OpenShell provider and supervisor credential handling injects or
   rewrites credentials at the controlled boundary.

Provider records remain useful for provider shape, endpoint metadata and policy
bundles. This RFC only changes where approved credential material can come from.

### Agent Sandbox allocation

OpenShell already integrates with the Kubernetes SIG Apps Agent Sandbox project.
The current Kubernetes driver creates the same project's `Sandbox` CRD directly.
`SandboxClaim` and `SandboxWarmPool` are part of that Agent Sandbox CRD family
and are useful when the platform wants allocation semantics rather than direct
pod-style creation.

`SandboxClaim` is useful because the platform request is an allocation request:

- select an approved `SandboxTemplate`;
- allocate an execution sandbox in the platform-selected namespace;
- attach metadata, TTL, runtime placement and policy hash;
- allow the Agent Sandbox controller to bind the claim to a matching sandbox.

`SandboxWarmPool` is useful because some profiles need lower start latency or
controlled placement:

- pre-warm images and base runtime for common profiles;
- keep capacity ready for interactive or high-throughput customers;
- scope warm capacity to a namespace, template, `RuntimeClass`, node selector
  and tolerations; and
- support tainted/secure nodes or device-capable nodes without creating one
  gateway per placement profile.

### Metadata and lifecycle events

OpenShell should preserve platform-provided metadata on OpenShell sandbox state
and Kubernetes resources. At minimum, the metadata should support:

- tenant or customer identifier;
- project or application identifier;
- owner identity;
- request id;
- namespace;
- policy hash;
- access profile;
- runtime profile; and
- TTL or cleanup deadline.

The gateway should also expose lifecycle events or status transitions that make
it possible for a platform scheduler and cleanup controller to understand:

- request accepted;
- allocation started;
- Kubernetes resource created;
- supervisor connected;
- policy loaded;
- credentials resolved;
- sandbox ready;
- sandbox failed; and
- sandbox deleted.

## Implementation plan

1. Add a Kubernetes Secret-backed credential source to the provider resolution
   path.
2. Extend the public sandbox request or driver configuration surface with:
   requested namespace, credential source references, Agent Sandbox allocation
   mode, optional warm-pool reference, runtime placement metadata and ownership
   metadata.
3. Update the Kubernetes driver to use the requested namespace when present and
   fall back to the configured namespace when absent.
4. Add a Kubernetes driver allocation mode that creates either a direct
   `Sandbox` or a `SandboxClaim`.
5. Add optional support for targeting a `SandboxWarmPool` through the Agent
   Sandbox request path.
6. Propagate metadata into OpenShell state and Kubernetes resource labels or
   annotations.
7. Add tests for backward-compatible default namespace behavior, requested
   namespace behavior, Secret-backed credential resolution, direct `Sandbox`
   creation and `SandboxClaim` creation.
8. Update documentation for platform-managed Kubernetes deployments.

Existing users that rely on a single configured namespace should not need to
change their configuration. The configured namespace remains the default when
the request does not include a target namespace.

## Risks

- The request surface becomes more complex. This can be mitigated by keeping
  platform-only fields explicit and documenting the trusted control-plane use
  case separately from normal developer CLI usage.
- Namespace selection creates a larger security boundary. This RFC assumes the
  caller is a trusted platform control plane and that platform namespaces are
  reconciled before OpenShell is called.
- Secret reference handling can accidentally expand credential access if it is
  too broad. Limit Secret references to approved namespaces and provider
  credential paths, and preserve the existing supervisor-controlled credential
  injection model.
- Supporting both direct `Sandbox` and `SandboxClaim` creation adds driver
  complexity. The default path should remain direct `Sandbox` creation unless
  allocation mode requests a claim.

## Alternatives

### Make OpenShell the full multi-tenant platform

Rejected for this use case. Kubernetes platforms already own tenant onboarding,
identity, quota, namespace creation, external secret synchronization, audit and
cleanup. OpenShell should provide the sandbox execution API that the platform
drives.

### Deploy one OpenShell Gateway per tenant

Rejected as the default model. It can work for capacity or compliance sharding,
but it is operationally heavy and makes gateway lifecycle management harder.
The preferred model is one private gateway per environment or cluster, with
optional risk/capacity shards.

### Use one shared sandbox namespace

Rejected for high-risk and multi-customer use. Namespace boundaries are
important for quotas, NetworkPolicies, cleanup, service accounts, labels and
blast-radius control.

### Store tenant credentials as OpenShell provider records

Rejected as the primary production model. Kubernetes platforms commonly use
Vault, External Secrets Operator and Kubernetes Secrets as the credential source
of truth. OpenShell provider profiles remain useful for endpoint and credential
shape metadata, but credential material should be able to come from approved
Kubernetes Secret references.

### Continue direct `Sandbox` creation only

Rejected for pooled and template-backed allocation. `SandboxClaim` and
`SandboxWarmPool` are a better fit when the platform wants warm capacity, node
placement and customer-approved runtime profiles.

## Prior art

- Kubernetes namespaces, `ResourceQuota`, `LimitRange`, RBAC and
  `NetworkPolicy` are the standard primitives for tenant and workload
  boundaries in Kubernetes platforms.
- External Secrets Operator is commonly used to sync Vault or external secret
  material into Kubernetes Secrets that workloads and controllers can consume.
- Kubernetes SIG Apps Agent Sandbox provides the `Sandbox`, `SandboxClaim` and
  `SandboxWarmPool` resource model used by the OpenShell Kubernetes driver.
- OpenShell provider v2 already separates provider profile metadata from
  provider attachment. This RFC extends credential sourcing so Kubernetes Secret
  references can back provider credentials in platform-managed deployments.

## Open questions

### Requested namespace and allocation API surface

Should the requested Kubernetes namespace and Agent Sandbox allocation settings
be portable `SandboxSpec` fields, Kubernetes driver-specific configuration, or
a split between the two?

This matters because tenant and owner metadata can apply across compute
drivers, while Kubernetes namespaces, `SandboxClaim` and `SandboxWarmPool` are
specific to the Kubernetes driver and the Agent Sandbox resource model.

### Kubernetes Secret reference attachment point

Where should Kubernetes Secret references be attached: provider records,
provider v2 attachments, sandbox requests, or a new credential-source
abstraction?

This matters because each attachment point has a different lifecycle. Provider
records are stable configuration, provider v2 attachments are provider/profile
bindings, sandbox requests are per-allocation inputs, and a separate
credential-source abstraction would make secret sourcing explicit.

### Gateway Secret namespace rules

What rules should the gateway enforce when resolving Kubernetes Secret
references for provider credentials?

This matters because the gateway needs a clear boundary for which Secret
namespaces, Secret names and keys can be read. The RFC needs to define whether
Secret references are limited to the gateway namespace, an allowlist of
namespaces, or another trust model.

### `SandboxClaim` default behavior

Should `SandboxClaim` become the default Kubernetes allocation path once
support exists, or should direct `Sandbox` creation remain the default with
`SandboxClaim` enabled only when requested?

This matters because direct `Sandbox` creation is the current Kubernetes driver
behavior. Changing the default allocation path could affect existing users,
while keeping it opt-in may require platform callers to choose the allocation
mode explicitly.

### Lifecycle event API boundary

Which lifecycle events should be part of the stable OpenShell API, and which
events should remain driver diagnostics?

This matters because platform schedulers, audit systems and cleanup controllers
need dependable lifecycle signals. At the same time, exposing too many
low-level driver events as public API can create compatibility commitments that
are hard to change later.

### Tenant and policy metadata representation

How should OpenShell represent policy hash, tenant, owner, namespace, request id
and runtime profile metadata across sandbox status, logs, audit records and
Kubernetes resources?

This matters because the platform needs to trace which tenant created a
sandbox, which policy was applied, which namespace was used and which request
created the workload. The RFC needs to decide which metadata belongs in
OpenShell state, Kubernetes labels, Kubernetes annotations, logs and audit
records.
