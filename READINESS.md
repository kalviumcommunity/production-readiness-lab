# Readiness Evidence Pack

Validation date: 2026-09-12
Current release: `90bf24bd690a465d15880fe34497ee9718c692d7` (`Prepare release: CI workflow and traffic generation script`)

## 1. Deployment Evidence

### CI and application checks

The repository contains a GitHub Actions workflow at `.github/workflows/ci.yml` that installs Node.js 20 dependencies, runs lint and tests, and builds the Docker image. A remote GitHub Actions run result was not available in this workspace, so this is not claimed as CI-green evidence.

The equivalent local application checks were run from `app/`:

```text
npm run lint
> production-readiness-lab-app@1.0.0 lint
> eslint .

npm test
✔ GET / returns service info
✔ GET /health returns healthy
✔ GET /metrics exposes prometheus metrics
ℹ tests 3
ℹ pass 3
ℹ fail 0
```

### Compose health

Required live command: `docker compose up -d`, followed by `docker compose ps`.

Observed blocker:

```text
Docker Compose version v5.1.3
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine;
check if the path is correct and if the daemon is running: open
//./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified.
```

Therefore, a clean `docker compose ps` showing healthy containers was not captured, and no screenshot is claimed.

### Configuration verification

The static configuration agrees as follows:

| Concern | App / image | Compose | Prometheus |
| --- | --- | --- | --- |
| Service name | Node process in `app/app.js` | service `app` | target `app:8080` |
| Port | `PORT`, default `8080`; Dockerfile exposes `8080` | `8080:8080`, `PORT=8080` | scrapes `app:8080` |
| Health | `GET /health` returns `status: healthy` | healthcheck calls `http://localhost:8080/health` | dashboard uses `up{job="app"}` |
| Metrics | `GET /metrics` | app is reachable on port 8080 | `metrics_path: /metrics` |
| Version | `APP_VERSION` is returned by `/` | `APP_VERSION=1.0.0` | not applicable |
| Supporting services | not applicable | `prometheus`, `grafana` | Prometheus job `app` and `prometheus` |

## 2. Monitoring Visibility

The repository has the intended monitoring wiring:

- Prometheus scrapes `app:8080/metrics` every 5 seconds.
- Grafana is provisioned with the Prometheus datasource and the `Service Overview` dashboard.
- The dashboard contains request rate, error rate, p95 latency, and app health panels.
- `scripts/generate-traffic.sh` generates successful requests and periodic 404s so the panels have useful data.

Live evidence was not captured because the Docker engine was unavailable. In particular, there is no honest claim here that the Prometheus target was UP or that Grafana displayed live data, and no screenshot is committed.

## 3. Recovery Readiness

The last known-good Compose release is commit `21fbd99413c12dc06bf6a1c1d56053199a566a2a` (`Optimize compose: app + Prometheus + Grafana with depends_on`). The current release is `90bf24b...`; the release boundary is therefore inspectable with Git:

```text
git log --oneline --decorate --all --graph -12
* 90bf24b Prepare release: CI workflow and traffic generation script
* 21fbd99 Optimize compose: app + Prometheus + Grafana with depends_on
* a2120d6 Add monitoring: Prometheus scrape config and Grafana dashboard
* 0e93384 Improve Docker image with healthcheck and layer caching
```

A rollback demonstration was not performed. The Docker engine failure prevented applying a bad release, rolling back to `21fbd99`, and showing the service return to healthy. This remains an unresolved readiness item, not a completed proof.

## 4. Engineering Decisions

- **Health endpoint and container healthcheck:** `/health` gives a simple readiness signal, and both the Dockerfile and Compose call it. This makes a failed app visible to container supervision and release validation.
- **Prometheus metrics middleware:** request count, duration, status, and error counters provide the measurements needed for rate, errors, and latency rather than relying on logs alone.
- **Explicit Compose wiring:** stable service names, ports, scrape paths, and `depends_on` make the local topology reproducible and make configuration drift easier to spot.
- **Provisioned Grafana dashboard:** the golden signals are defined as code and load automatically, reducing manual dashboard setup during a readiness review.
- **CI quality gate:** the workflow runs lint, tests, and a Docker build on Node.js 20. Local lint and tests passed; a remote green run and Docker build were not verified in this environment.
- **Traffic generator:** repeatable requests, including periodic 404s, make the error panel observable during a demo.

## Readiness Review

### Strengths

The application contract is covered by passing local lint and tests. Health and metrics endpoints are implemented, the Dockerfile and Compose healthchecks agree on port `8080`, and the Prometheus and Grafana configuration statically agree on the `app:8080/metrics` target and the four golden-signal panels.

### Unresolved risks

The monitored Compose run was not executed because Docker Desktop's Linux engine was unavailable. As a result, container health, Prometheus target UP, Grafana live data, the Docker image build, and rollback recovery are unproven. The impact is material: a configuration or image failure could still prevent deployment or observability even though the unit-level checks pass. Dependency installation also reported two moderate audit vulnerabilities that have not been assessed or remediated.

### Verdict

**Not ready for sign-off.** The code-level and static configuration evidence is promising, but the required live monitoring and rollback evidence is missing; those checks must pass before calling this release ready.

## Cloud Mapping Note

The local flow maps to the cloud release as follows:

| Local proof step | Cloud analogue |
| --- | --- |
| Docker image built by CI | Push the tagged image to Artifact Registry |
| `docker compose up` starts the app | Deploy the image to Cloud Run with the same port and environment contract |
| Prometheus scrape and Grafana dashboard | Observe request rate, errors, latency, and health with Cloud Monitoring |
| Local bad-release rollback to the last good commit | Roll back Cloud Run traffic or revision to the last known-good revision |

This mapping is documentation only. No cloud deployment or billing activity was performed.

## Repeatable Demo Commands

Run these after starting Docker Desktop's Linux engine:

```bash
docker compose up -d
docker compose ps
./scripts/generate-traffic.sh 500
curl -s http://localhost:9090/api/v1/targets
# Open http://localhost:3000 and inspect Service Overview.
# Apply a deliberately bad release, verify failure, restore commit 21fbd99, and rerun docker compose up -d.
docker compose ps
curl -s http://localhost:8080/health
```
