# Incremental roadmap and release gates

## Phase 0 — baseline (this change)
- Document trust model, topology and repository rules.
- Add a local-only container scaffold; preserve upstream implementation and MIT license.
- Establish a development branch; do not expose or deploy it.

## Phase 1 — verification
- Run npm ci and npm test with the lockfile. Review dependency advisories, build the gateway image and run integration tests against mock devices.
- Inspect OAuth issuance, refresh and revoke behavior; verify token audience/scope and origin handling, client/device authorization and denial of unapproved pairing.
- Test two devices, duplicate connections, revoked/expired credentials, request size/concurrency limits and disconnect/timeout semantics.
- Verify reverse-proxy path allowlist, management isolation, TLS, WebSocket forwarding and OAuth compatibility.
- Check resource usage and actual host/proxy topology without modifying existing workloads.

## Phase 2 — security before public development pilot
- Add explicit per-client device/tool allowlists and deny-by-default enforcement, including tools/list, device_select and generic tool_call.
- Replace implicit runtime package downloads with pinned, locally reviewed backend installations; remote addition of backends disabled unless explicitly approved locally.
- Strengthen owner authentication and separate management access; protect pairing against guessing/reuse and require explicit approval.
- Add per-device mTLS with independent issuance/revocation and rotation; test stolen/revoked credentials.
- Document and test dedicated OS accounts and sandbox/network boundaries; keep agent policy and secrets inaccessible to backend execution.
- Public gateway only after review and passing negative security tests. Enroll a disposable development device first.

## Phase 3 — operational pilot
- Connect the custom MCP in ChatGPT, test reads/writes/builds within a dedicated development workspace, explicit device selection, reconnect and audit.
- Add aggregate tool-call counts, bounded queues, kill switch and reliable backups. No monthly service quota.
- Add Linux and Windows service lifecycle tests. Limit host calls; prefer GitHub tooling for repository work.

## Phase 4 — private network / production
- Confirm approved outbound route, account-owner authorization and separate credentials for each environment.
- Add independent approval for sensitive operations, locally immutable policy, minimal production tool surface and incident response drills. Do not enable general shell or root on production.
- Perform security review, isolation escape testing, revocation/rollback exercises and acceptance sign-off before production enrollment.

## Status
Phase 0 source changes only. No deployment, security audit or test execution is implied by this document. Upstream limitations remain until explicitly fixed and tested.
