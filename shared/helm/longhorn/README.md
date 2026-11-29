# longhorn

Values for the pinned upstream `longhorn` chart. Before adopting an existing release,
compare these files with `helm get values --all <release> -n <namespace>`.
Do not change StatefulSet names, release names, storage classes, or PVC templates
without a backup and an explicit migration.

## StorageClasses

| Class | Replicas | Managed by | Purpose |
|---|---:|---|---|
| `longhorn` (default) | 3 | Longhorn Helm chart | Critical / single-copy data |
| `longhorn-1` | 1 | `<env>/manifests/storageclasses/` | Rebuildable / app-replicated data (Loki WAL, Redis) |
| `minio-local` | n/a (Local PV) | `<env>/manifests/storageclasses/` | MinIO dedicated SSD Local PVs |

Custom classes live in one file per environment:

- `staging/manifests/storageclasses/00-storageclasses.yaml`
- `production/manifests/storageclasses/00-storageclasses.yaml`

They are synced by the Longhorn Argo CD Applications. Sync Longhorn before MinIO and Loki.

## Control plane nodes

Longhorn is **worker-only**. `values-common.yaml` does **not** add control-plane/master
tolerations (`taintToleration: ""`), so managers, CSI plugins, and instance managers
will not schedule onto kubeadm-tainted control planes.

Disks are created only on nodes labeled `node.longhorn.io/create-default-disk=true`,
and only at `/data/longhorn`. Label **workers** that have a dedicated Longhorn disk.
Do **not** label control-plane nodes (protect etcd / API memory and disk).

```bash
kubectl label node <worker> node.longhorn.io/create-default-disk=true
# if a CP was labelled earlier:
kubectl label node <control-plane> node.longhorn.io/create-default-disk-
```

After changing an existing cluster that already ran Longhorn on CPs: disable scheduling
on those Longhorn nodes, evacuate replicas to workers, remove CP disks from the
`nodes.longhorn.io` CR, then sync this chart so the empty `taintToleration` applies.
