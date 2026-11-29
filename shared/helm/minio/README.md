# minio

Distributed MinIO for a **4 nodes × 1 dedicated SSD** topology:
**1 labelled control-plane + 3 workers**.

## Topology

| Setting | Value |
|---|---|
| Mode | `distributed` |
| Replicas / nodes | 4 (1 CP + 3 workers) |
| Drives per node | 1 |
| StorageClass | `minio-local` (static Local PVs, not Longhorn) |
| Erasure coding | `EC:2` (tolerates 2 node/disk losses) |
| Chart | `pgsty/silo` `helm/silo` `7.0.5` (`RELEASE.2026-11-12T00-00-00Z`) |
| Image | `docker.io/pgsty/silo:RELEASE.2026-11-12T00-00-00Z` (server and `mc` jobs) |
| Credentials secret | `minio-auth` (`rootUser`, `rootPassword`) |

MinIO erasure coding protects object data. Do **not** place these PVCs on Longhorn.

Shrinking an existing 6-node MinIO pool to 4 is **not** an in-place safe resize.
Back up buckets, bring up the new 4-node topology (or restore into it), then
re-point Loki. Do not sync a replica-count change onto a live 6-node pool without
a migration plan.

## Node preparation

On each of the four MinIO nodes (one control plane + three workers):

1. Label the node so MinIO can select it:
   `kubectl label node <node> workload.cic.io/minio=true`
2. Attach a dedicated SSD (not the OS/etcd disk on the control plane).
3. Format it (XFS preferred) and mount it at `/data/minio`.
4. Persist the mount in `/etc/fstab`.
5. Ensure the path is empty before the first MinIO sync.
6. Set ownership for UID/GID `1000` to match the chart security context.
7. Confirm `kubectl get nodes -o wide` hostnames match the Local PV `nodeAffinity` values in:
   - `staging/manifests/minio-local-storage/01-persistent-volumes.yaml`
   - `production/manifests/minio-local-storage/01-persistent-volumes.yaml`

Default placeholder hostnames:

| Env | Nodes |
|---|---|
| Staging | `api-manager-master-01`, `api-manager-worker-01` … `worker-03` |
| Production | `api-managerprd-master-01`, `api-managerprd-worker-01` … `worker-03` |

Unlabel control planes that should **not** run MinIO:

```bash
kubectl label node <other-cp> workload.cic.io/minio-
```

Helm values use:

- `nodeSelector: workload.cic.io/minio=true` so only labelled nodes are eligible
- control-plane / master `tolerations` so the one labelled CP can receive a pod
- hard pod anti-affinity so one MinIO pod runs per host

PVC `persistence.size` and each Local PV `capacity.storage` must not exceed the usable filesystem size (staging `100Gi`, production `200Gi`).

## GitOps layout

- Shared Helm values: `shared/helm/minio/values-common.yaml`
- Environment overlays: `staging/helm/minio/values.yaml` and `production/helm/minio/values.yaml`
- StorageClass `minio-local`: `staging/manifests/storageclasses/00-storageclasses.yaml` and `production/manifests/storageclasses/00-storageclasses.yaml` (synced with Longhorn)
- Local PVs: `staging/manifests/minio-local-storage/` and `production/manifests/minio-local-storage/`
- Argo CD MinIO Applications sync Local PVs + the upstream Helm chart

## Sync notes

Before adopting or migrating an existing MinIO release:

1. Back up buckets.
2. Compare live values with `helm get values --all minio -n minio`.
3. Do not change StatefulSet names, release names, storage classes, or PVC templates without an explicit migration plan.
4. Changing from Longhorn-backed PVCs to Local PVs is a data migration, not an in-place StorageClass edit.
5. Removing old Local PVs (`*-05`, `*-06`) after a 6→4 shrink must wait until those PVCs/pods are gone.


## Loki buckets

The chart creates:

- `loki-chunks`
- `loki-ruler`
- `loki-admin`

Point Loki at `minio.minio.svc.cluster.local:9000` and store Loki credentials in
`loki-minio-credentials` outside Git.
