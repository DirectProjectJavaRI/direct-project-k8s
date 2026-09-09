# Direct Project K8s — Kubernetes deployment

Manifests to stand up the DirectProject Java Reference Implementation in  Kubernetes cluster, 
using the public images published at
<https://hub.docker.com/orgs/directproject>.

Everything installs into the **`direct-project`** namespace.

## Overview

This repository is a starting point for deploying the Direct Java Reference Implementation on Kubernetes.  The yaml manifest files
are authored for a generic deployment that should work on almost any Kubernetes platform (with a few caveat).  This deployment
is not intended to be a production deployment configuration, but instead be a jumping off point for a robust Direct 
Project implementation.

## What's here

This repository contains the following manifest files for the following Kubernetes resource and Direct Project micro-services.


| File | Component | Notes |
|------|-----------|-------|
| `00-namespace.yaml`         | namespace `direct-project` | |
| `01-rabbitmq.yaml`          | RabbitMQ 3.13 broker | not a DirectProject image; required by the Spring Cloud Stream services. User `direct`/`direct`. Mnesia data on a 2Gi PVC (`rabbitmq-data`, `standard` StorageClass) so durable queues/messages survive restarts. |
| `10-config-service.yaml`    | Configuration service | embedded H2 on a 1Gi PVC (`config-service-data`), `/actuator/health` probes, HTTP 8080 |
| `11-config-ui.yaml`         | Configuration UI | HTTP 8080, login `admin`/`direct` |
| `20-dns-sboot.yaml`         | DNS server | DNS on 53 TCP+UDP, HTTP 8080 |
| `30-direct-james-server.yaml` | James mail server | SMTP 587→1587, IMAP 1143, POP3 1110, webadmin/HTTP 8084; embedded Derby store on a 2Gi PVC (`direct-james-server-data`) |
| `40-direct-smtp-mq-gateway.yaml` | SMTP→MQ gateway | non-web; SMTP 25→1025 |
| `50-direct-msg-monitor.yaml` | Message monitor | H2 file DB on a 1Gi PVC (`direct-msg-monitor-data`); `/actuator/health` probes, HTTP 8080 |
| `60-direct-sta-sboot.yaml`  | Security & Trust Agent (core) | `/actuator/health` probes, HTTP 8080 |
| `70-xd.yaml`                | XD*/XDR SOAP endpoint | HTTP 8080, context path `/xd` (no manifest in the source repo — added here) |
| `80-bootstrap-domain.yaml`  | one-shot `Job` | seeds one Direct domain into config-service (the STA won't start with zero domains) |

Each service manifest bundles its own `Secret` (`<service>-config`), a `Deployment`,
and a `ClusterIP` `Service`.  For production deployments, it is recommended that you use an appropriate methodology
for deploying/applying secrets to your cluster.



## Deploy

Run the following `kubectl` command to deploy the Reference Implementation to your cluster.

```sh
kubectl apply -f .
```

You can check the progress of the install by runing the following `kubectl` commands.

```sh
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

- **Persistence.** Every stateful component keeps its data on a `ReadWriteOnce`
  `PersistentVolumeClaim` (all on the `standard` StorageClass). Each of those
  Deployments uses `strategy: Recreate`, because an embedded H2/Derby database
  holds an exclusive file lock and an RWO volume attaches to one pod at a time —
  the old pod must stop before the new one starts.

  | PVC | Size | Backs |
  |-----|------|-------|
  | `rabbitmq-data`            | 2Gi | RabbitMQ Mnesia dir — durable queues + persistent messages |
  | `config-service-data`      | 1Gi | config-service H2 DB — domains, trust anchors, certs, settings |
  | `direct-msg-monitor-data`  | 1Gi | msg-monitor H2 DB — transaction / aggregation / duplicate store |
  | `direct-james-server-data` | 2Gi | James embedded Derby — users, mailboxes, message blobs |

  RabbitMQ additionally pins `RABBITMQ_NODENAME=rabbit@localhost` so its Erlang
  node name stays stable across restarts (a plain Deployment gives each pod a new
  hostname, which would orphan the Mnesia data). The msg-monitor stock image runs
  with an in-memory H2 database; here `spring.datasource.url` is overridden to a
  file database on the PVC.

  Not persisted (recreated or rebuilt on each start, or simply no local state):
  James's `conf/` and `properties/` dirs, James's `lucene/` search index, and
  config-ui / dns-sboot / direct-smtp-mq-gateway / xd / direct-sta-sboot.

- **StorageClass — adjust per platform.** The PVCs specify
  `storageClassName: standard`, which is the default on Docker Desktop / kind /
  minikube. On a managed platform, change `storageClassName` on all four PVCs (or
  remove the field to use the cluster's own default StorageClass, if it has one):

  | Platform | StorageClass to use | Notes |
  |----------|--------------------|-------|
  | Docker Desktop / kind / minikube | `standard` (also `hostpath` / `local-path`) | node-local, as shipped |
  | **AKS** (Azure) | `managed-csi` or `managed-csi-premium` | Azure Disk CSI is preinstalled; `managed-csi` is the default |
  | **GKE** (Google) | `standard-rwo` or `premium-rwo` | PD CSI is preinstalled; `standard-rwo` is the default on current GKE |
  | **EKS** (AWS) | `gp3` (or `gp2`) | needs setup — see below |

  On **EKS** the Amazon EBS CSI driver is **not installed by default**, and recent
  EKS clusters also ship with **no default StorageClass**, so these
  `PersistentVolumeClaim`s stay `Pending` until you (1) install the
  `aws-ebs-csi-driver` EKS add-on and attach an IAM role to it, and (2) create a
  `gp3` StorageClass (optionally marked the cluster default). Install instructions:
  <https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html>. Also note that
  an EBS volume lives in a single Availability Zone: with a node group spanning
  multiple AZs a pod can land in an AZ where its volume does not exist. Keeping
  `volumeBindingMode: WaitForFirstConsumer` on the StorageClass (the default for
  the AWS `gp3`/`gp2` classes) avoids this by not provisioning the volume until the
  pod is scheduled.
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

  