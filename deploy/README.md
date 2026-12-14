# Single-VM Deployment

Run the baseline API, Redis, Prometheus and Grafana on one Ubuntu VM.
For the content-aware release, follow the [serving guide](../docs/serving.md).

For provider selection, pricing, asset upload, and SSH tunnel commands, see
[`CLOUD_VM_GUIDE.md`](CLOUD_VM_GUIDE.md). The recommended first target is an x86 AWS
Lightsail Linux instance because the repository depends on PyTorch and FAISS.

## Prerequisites

- Ubuntu 22.04+ VM with at least 4 GB RAM and a security group/firewall allowing TCP 8000.
- The repository checkout plus the local `data/`, `models/`, and `artifacts/` directories.
- No cloud credentials are stored in this repository.

## Bootstrap

```bash
cd /path/to/推荐系统
chmod +x deploy/bootstrap.sh
./deploy/bootstrap.sh
```

The script installs Docker Engine and the Compose plugin when absent, then builds and
starts API, Redis, Prometheus, and Grafana. It prints local health URLs after startup.

## Verify and stop

```bash
./scripts/docker_smoke.sh
docker compose ps
docker compose down
```

Endpoints are `/health`, `/recommend/<user_id>`, `/events`, and `/metrics?format=prometheus`.
Prometheus is on port 9090 and Grafana is on port 3000. Put an authenticated reverse
proxy in front of these ports before exposing them to the public internet.

## Scaling

Use `scripts/benchmark_scaling.py` to compare worker counts and catalog sizes.
