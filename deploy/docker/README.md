# Local Docker staging (not approved for Internet exposure)

From repository root, run on an isolated development host:
```sh
docker compose -f deploy/docker/compose.yaml config
docker compose -f deploy/docker/compose.yaml build
docker compose -f deploy/docker/compose.yaml up -d
curl --fail http://127.0.0.1:8765/health
docker compose -f deploy/docker/compose.yaml logs gateway
docker compose -f deploy/docker/compose.yaml down
```

The port is bound to loopback only. This is a separate SQLite volume; down does not delete data. Do not run against the existing production stack or use production credentials. Check that no earlier Docker version/network configuration exposes loopback mappings externally. The image runs unprivileged with a read-only root filesystem. A public reverse proxy is intentionally not configured. Follow the roadmap before configuring external TLS or enrolling real devices.

This scaffold has not yet been built or exercised; confirm gateway startup, required assets, volume permissions, health endpoint and clean shutdown on a test host.
