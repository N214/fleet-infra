# AGENT.md

This repo manages a single-node k3s cluster (`vm`, Oracle Cloud ARM64, Ubuntu) with **Flux GitOps**.

## How this repo works

- **GitOps sync:** Flux automatically deploys everything under `clusters/production/` from `main` with pruning enabled. Pushing to `main` deploys changes, and deleting a file deletes the resource in the cluster.
- **Change things in Git:** Don't rely on `kubectl edit` for cluster changes—Flux will overwrite them.
- **Host config:** Files under `hosts/vm/` are not applied by Flux; they have to be installed manually on the VM.
- **Legacy repo:** `~/Kube` (`N214/argo-cd`) is an old Argo CD repo. Nothing deploys from it.

## Cluster & traffic overview

- **Core stack:** Cilium handles networking and Gateway API (replacing kube-proxy), cert-manager manages wildcard TLS (`*.ntcloud.dev`) via Cloudflare DNS, Tailscale provides private access, and `victoria-metrics-k8s-stack` provides metrics, logs, and Grafana.
- **Adding a new app:** Create an `HTTPRoute` with a `*.ntcloud.dev` hostname pointing to `kube-system/gateway`. No Tailscale changes are needed.
- **Private access only:** `*.ntcloud.dev` points directly to the Tailscale gateway IP in Cloudflare (**keep it DNS-only**, not proxied). Only devices on the tailnet can reach cluster services.
- **Keep the Tailscale gateway intact:** Deleting the `kube-system/gateway-tailscale` Service (or its Tailscale Secret) recreates the Tailscale device with a new IP and breaks DNS.

## Secrets & host config

- **Secrets in Git (SOPS + age):** Cluster secrets are stored in `*.sops.yaml` files encrypted with SOPS and age (see `.sops.yaml`), and Flux decrypts them automatically. Never commit plaintext secrets or `*.agekey` files.
- **Managed outside Git:** The `flux-system/sops-age` decryption key, the Flux Git deploy key (`flux-system/flux-system`), and host setup (`k3s`, `tailscaled`, and the sysctl files mirrored in `hosts/vm/`).

## Things to watch out for

- **Restart Cilium after Gateway or Envoy edits:** Cilium doesn't automatically restart pods when its config changes, which can leave Envoy out of sync and break gateway traffic. After changing Gateway or Envoy settings, run:
  `kubectl -n kube-system rollout restart deployment/cilium-operator daemonset/cilium`
- **Keep the host sysctl fixes:** `hosts/vm/etc/sysctl.d/` has two required host workarounds—one stops Tailscale (`src_valid_mark`) from breaking Cilium's L7 gateway proxy, and the other fixes an Ubuntu 26.04 AppArmor bug that breaks container self-signals in k3s. Keep them installed (and reapply them if the host is rebuilt); each file explains why in its comments.
- **Don't expose the Gateway through NodePorts:** Cilium's kube-proxy replacement won't chain Services into NodePorts, so keep exposing it with the `ExternalName` Service.
- **Don't advertise pod or VCN routes to Tailscale:** The pod CIDR overlaps the node's VCN subnet (`10.0.0.0/24`). That works fine on a single node as long as those ranges aren't advertised into the tailnet.
- **Monitoring storage is ephemeral on purpose:** VictoriaMetrics, VictoriaLogs, and Grafana have no persistent volumes. Data and UI-edited Grafana dashboards reset on pod restart, so keep custom dashboards in Git.
- **Be careful with `flux-system/flux-instance.yaml`:** Flux manages itself here, so a bad sync change can stop it from pulling fixes (recover manually with `kubectl apply` if needed).

## Working guidelines

- Run `kubectl kustomize clusters/production` to validate manifests before pushing.
- Check things read-only first, and keep changes small and reversible.
- Stage files explicitly (`git add <path>`) instead of `git add -A`, and never commit plaintext secrets.
- **Record mistakes and fixes:** Whenever a command fails or you hit an error that you later fix, add a short note to this file explaining what failed and what worked so we don't repeat the same mistake.
- **Keep this file lean:** Write in plain language and avoid adding version numbers or details already obvious in the manifests.
