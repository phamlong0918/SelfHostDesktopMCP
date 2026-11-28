# Repository instructions

## Purpose and scope
Maintain an independent self-hosted remote MCP gateway and device agent, retaining the upstream MIT license. No third-party per-call service quota. Do not promise unlimited AI usage or zero network costs.

## Workflow
- Read this file and docs/SELF_HOST_ROADMAP.md and docs/SELF_HOST_ARCHITECTURE.md before changes.
- Prefer GitHub MCP for source reads, commits, reviews and pull requests. Use Remote Desktop Commander only when an actual host operation cannot be done through an appropriate dedicated tool. Batch host operations, avoid repeated reads/polling, and report usage where known.
- Keep upstream compatibility; use small reviewable branches and tests. Do not deploy, expose a public endpoint, enroll production devices or alter firewall rules as part of a source-only task.
- Use mock backends and disposable development devices first. Never use real trading credentials or production data in tests.
- Never put hostnames, IPs, tokens, certificates/private keys, database contents, account identifiers or private network topology in this public fork. Configuration and secrets belong outside Git.
- Preserve LICENSE and upstream attribution. Pin dependencies and review lockfile changes; do not install unreviewed packages at runtime.
- Treat shell access as arbitrary code execution. Command filters are not a sandbox. Do not claim production safety without independent OS isolation and tested controls.
- Never allow remote tools to modify their own agent security policy, secrets, or service privileges. Explicit target device IDs and fail-closed authorization are target requirements.
- Record what was tested, what was not tested and deployment blockers in every change report.
