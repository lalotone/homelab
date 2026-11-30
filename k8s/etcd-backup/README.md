# etcd backups

Every night at 03:00 (Madrid time) a CronJob on **endurance-1** takes a snapshot of the cluster's etcd (on
k8s-master, `https://192.168.1.18:2379`), checks it, and saves it as `/var/backups/etcd/etcd-YYYYMMDD-HHMMSS.db` on
endurance-1's disk. Snapshots older than 14 days are deleted. Argo CD's `etcd-backup` app deploys it.

Keeping the copy on another machine means it survives k8s-master's disk dying, which is the case it's for.

## Setup (once, by hand)

etcd only accepts clients with a certificate signed by its own CA, and those files exist only on k8s-master. Copy
kubeadm's health-check client certificate into a Secret. **On k8s-master:**

```bash
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf -n etcd-backup create secret generic etcd-backup-client \
  --from-file=ca.crt=/etc/kubernetes/pki/etcd/ca.crt \
  --from-file=tls.crt=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --from-file=tls.key=/etc/kubernetes/pki/etcd/healthcheck-client.key
```

The Secret is not in Git. The namespace carries `Prune=false,Delete=false`, so Argo CD never deletes it.

Test it without waiting for the night:

```bash
kubectl -n etcd-backup create job --from=cronjob/etcd-backup etcd-backup-manual
kubectl -n etcd-backup logs job/etcd-backup-manual -c verify    # hash, revision, keys, size
kubectl -n etcd-backup logs job/etcd-backup-manual -c store     # file name and folder listing
kubectl -n etcd-backup delete job etcd-backup-manual
```

## Things to know

- **The snapshots are as sensitive as the cluster itself.** They hold every Secret (Telegram bot token, Pi-hole
  password, ...) in plain form. The folder is `700` and the files `600`, root only. Don't copy them anywhere public.
- **The client key gives full access to etcd** (kubeadm runs etcd without user-level permissions), so the Secret is
  as powerful as a cluster admin. Only this namespace has it.
- **Certificates expire after a year.** kubeadm renews them with `kubeadm certs renew` or on `kubeadm upgrade`; after
  that, re-create the Secret with the command above (delete it first). An expired certificate makes the `snapshot`
  step fail with a TLS error.
- **etcd image version** follows the cluster's (`registry.k8s.io/etcd:3.6.6-0`). After a Kubernetes upgrade that
  changes it, update `cronjob.yaml`.
- **If endurance-1 is off at 03:00,** that night's backup is skipped (the CronJob doesn't catch up runs older than
  its deadline).

## Restoring (disaster only)

On k8s-master, with the kube-apiserver and etcd static pods stopped (move their manifests out of
`/etc/kubernetes/manifests`), copy a snapshot over and restore it into a fresh data folder:

```bash
sudo etcdutl snapshot restore etcd-YYYYMMDD-HHMMSS.db --data-dir /var/lib/etcd-restored
# point the etcd manifest's hostPath for /var/lib/etcd at /var/lib/etcd-restored, then move the manifests back
```

This rolls the whole cluster back to the snapshot's moment. Anything created after it is gone.
