# Direct Project K8s — Kubernetes deployment

Manifests to stand up the DirectProject Java Reference Implementation in a local
(Docker Desktop) Kubernetes cluster, using the public images published at
<https://hub.docker.com/orgs/directproject> (tag `9.0.0`).

Everything installs into the **`direct-project`** namespace.

## What's here

| File | Component | Notes |
|------|-----------|-------|
| `00-namespace.yaml`         | namespace `direct-project` | |
| `01-rabbitmq.yaml`          | RabbitMQ 3.13 broker | not a DirectProject image; required by the Spring Cloud Stream services. User `direct`/`direct`. |
| `10-config-service.yaml`    | Configuration service | embedded H2, `/actuator/health` probes, HTTP 8080 |
| `11-config-ui.yaml`         | Configuration UI | HTTP 8080, login `admin`/`direct` |
| `20-dns-sboot.yaml`         | DNS server | DNS on 53 TCP+UDP, HTTP 8080 |
| `30-direct-james-server.yaml` | James mail server | SMTP 587→1587, IMAP 1143, POP3 1110, webadmin/HTTP 8084; embedded Derby |
| `40-direct-smtp-mq-gateway.yaml` | SMTP→MQ gateway | non-web; SMTP 25→1025 |
| `50-direct-msg-monitor.yaml` | Message monitor | `/actuator/health` probes, HTTP 8080 |
| `60-direct-sta-sboot.yaml`  | Security & Trust Agent (core) | `/actuator/health` probes, HTTP 8080 |
| `70-xd.yaml`                | XD*/XDR SOAP endpoint | HTTP 8080, context path `/xd` (no manifest in the source repo — added here) |
| `80-bootstrap-domain.yaml`  | one-shot `Job` | seeds one Direct domain into config-service (the STA won't start with zero domains) |

Each service manifest bundles its own `Secret` (`<service>-config`), a `Deployment`,
and a `ClusterIP` `Service`.

## Changes made vs. the `k8s/` manifests in each source repo

1. **Images** repointed from the private ECR repo to `directproject/<name>:9.0.0`.
2. **New Relic removed** (`config-service`, `direct-sta-sboot`, `dns-sboot`):
   dropped the `NEW_RELIC_*` env vars and the `-javaagent:.../newrelic-agent.jar`
   from `JAVA_TOOL_OPTIONS` (the published images don't ship the agent).
   `direct-sta-sboot` keeps `--enable-native-access=ALL-UNNAMED`.
3. **Secrets populated** with working default values (they are mounted at
   `/etc/secrets` and read through `SPRING_CONFIG_IMPORT=optional:configtree:/etc/secrets/`,
   so each key name is a Spring property). Previously the manifests referenced
   secrets that didn't exist.
   - `config-service`: the embedded H2 file DB is pointed at a writable `emptyDir`
     (`/data`) because `/workspace` (the buildpack app dir) is not writable by the
     non-root runtime user — the stock `./embedded-db` path throws
     `AccessDeniedException` on this image.
4. **Service wiring** added as env vars, since the app defaults point at `localhost`:
   - `DIRECT_CONFIG_SERVICE_URL=http://config-service:8080/`
   - `DIRECT_MSGMONITOR_SERVICE_URL=http://direct-msg-monitor:8080/` (STA)
   - `spring.rabbitmq.*` (host `rabbitmq`, user `direct`) via each Secret
5. **`SERVER_PORT`** pinned so every HTTP service listens on the port its Service
   and probes expect (`8080`, except James on `8084`). App defaults were assorted
   (8082 / 8081 / 8090 / …).
6. **`SPRING_CLOUD_CONFIG_ENABLED=false`** — there is no Spring Cloud Config server
   in this deployment; this silences the optional `configserver:` import.
7. **RabbitMQ** added (`01-rabbitmq.yaml`) — required infrastructure, no RI image.
8. `direct-smtp-mq-gateway` container/Service port corrected to the app's real SMTP
   listener (`1025`, exposed as `25`); it's a non-web app so HTTP probes were dropped.
9. **`80-bootstrap-domain.yaml`** added — a `Job` that PUTs one domain
   (`direct.example.com`) to config-service so `direct-sta-sboot` will start.

## Deploy

```sh
kubectl apply -f .
kubectl -n direct-project rollout status deployment --timeout=300s
kubectl get pods -n direct-project
```

Bring-up order matters loosely (RabbitMQ + config-service first); Kubernetes will
retry the others until their dependencies are ready.

## Access (port-forward)

```sh
kubectl -n direct-project port-forward svc/config-ui 8080:8080          # http://localhost:8080  (admin/direct)
kubectl -n direct-project port-forward svc/config-service 8082:8080     # http://localhost:8082/actuator/health
kubectl -n direct-project port-forward svc/rabbitmq 15672:15672         # http://localhost:15672  (direct/direct)
kubectl -n direct-project port-forward svc/xd 9080:8080                 # http://localhost:9080/xd
```

## Notes / caveats

- All persistence is **ephemeral** (`emptyDir` / embedded DBs). Pod restarts lose
  config, mailbox, and queue state. Add `PersistentVolumeClaim`s for anything you
  want to keep.
- Default credentials are the RI stock values (`admin`/`d1r3ct;` for service-to-service
  basic auth, `admin`/`direct` for the config UI). Change them in the per-service
  Secrets before exposing this anywhere.
- The STA expects trust anchors / domains / certificates to be configured in
  config-service before mail will actually flow — standing up the pods does not
  configure a working HISP. `80-bootstrap-domain.yaml` only creates the one domain
  record needed to get the STA to boot.
- `direct-james-server`'s webadmin (port 8084) binds to localhost inside the pod
  (RI default — the bundled `webadmin.properties` has no host setting), so the
  exposed Service port is only reachable via `kubectl exec`. SMTP/IMAP/POP3 bind
  `0.0.0.0` and are reachable normally.

## Verified

All 8 services + RabbitMQ roll out to `1/1` in the `direct-project` namespace.
`config-service`, `config-ui`, `direct-sta-sboot`, `direct-msg-monitor` report
`/actuator/health` = `UP`; `direct-james-server` logs "JAMES server started" and
all stream services connect to RabbitMQ.
