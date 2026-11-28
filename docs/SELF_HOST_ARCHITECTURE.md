# Self-host deployment architecture (proposed)

## Physical topology
One existing public cloud VM hosts the existing workloads and a separate Remote MCP gateway container. No additional VM is required. The gateway already integrates HTTP/MCP, WebSocket relay, OAuth, pairing, web administration and SQLite; keep that process together until evidence justifies splitting it.

```mermaid
flowchart LR
  C[ChatGPT] -->|HTTPS 443| P[Existing TLS reverse proxy]
  A[Development machine agent] <-->|Outbound WSS 443| P
  B[Private cloud VM agent] <-->|Outbound WSS 443 via approved egress| P
  subgraph H[Existing cloud VM]
    P -->|Existing routes unchanged| W[Existing applications]
    P -->|Dedicated hostname / loopback 8765| G[Remote MCP gateway container]
    G --> V[(Dedicated SQLite volume)]
  end
  A --> L[Local MCP backend under restricted OS user]
  B --> M[Local MCP backend under restricted OS user]
```

## Network and isolation
- Internet: TCP 443 only for new service; TCP 80 only if certificate issuance/redirect requires it. Existing SSH policy is unchanged.
- Container port 8765 is bound only to host loopback for a host-installed reverse proxy. If the actual proxy runs in a container, use a narrowly scoped dedicated Docker network instead; do not bind the gateway publicly. Verify proxy topology before deployment.
- No incoming ports on agents. A private VPC needs approved outbound TCP 443 and DNS. No VPC peering required. Existing NAT/egress may incur cost.
- Separate network and data volume from existing applications; no Docker socket, privileged mode, host networking, shared database credentials or host filesystem mounts.
- A shared physical host is a shared failure/trust domain. A gateway compromise can impact enrolled agents; do not enroll sensitive production systems before review.

## Trust and exposure
Current upstream features: per-device hashed bearer secret, OAuth with PKCE and refresh rotation, CLI pairing window, TOTP console, metadata audit, local policy guardrails. These are not mTLS, MFA or OS sandboxing. Gateway currently has broad relay authority.
Target: owner-only authentication, admin access restricted to a management channel, per-client device/tool authorization, locally approved enrollment and revocation, device identity with mTLS, explicit device selection, locally enforced isolation and opt-in privileged workflows. Device-level authorization must apply to discovery and generic tool routing as well as direct calls.

Keep the public proxy on an explicit route allowlist after checking actual OAuth consent and discovery paths. Never expose /api management routes. Restrict /admin and pairing paths to a separate management access policy; do not block OAuth or enrollment flows without testing. No public exposure until authentication and proxy tests pass.

## Persistence and operations
SQLite volume persists identity state and audit metadata. Restrict backup access, encrypt backups where supported, test restoration and secret rotation. Audit records must not store command content, output or credentials. Keep request limits and bounded concurrency; no monthly tool-call cap. Never automatically retry non-idempotent timed-out operations.

The Docker files in deploy/docker are local staging scaffolding, not an approved Internet deployment. Host/proxy configuration, account permissions and resources have not been verified.
