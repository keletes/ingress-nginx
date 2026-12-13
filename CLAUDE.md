# ingress-nginx (keletes fork)

Pinned fork of `forkline/ingress-nginx` (default branch `keletes`, base tag 2026.12.9, nginx 1.31.11). Forkline's code is not ours: do not edit it beyond the CI and docs notes below. No auto-sync, no renovate, no inherited workflows.

## Images

`.github/workflows/build-images.yml` (the only workflow; secret `DIGITALOCEAN_ACCESS_TOKEN`) builds linux/amd64 on a `build-*` tag push or `workflow_dispatch` and pushes to `registry.digitalocean.com/keletes/ingress-nginx/{nginx,controller,kube-webhook-certgen}:<tag>`. Order: nginx base (`images/nginx/rootfs`), then the controller (`rootfs`, `BASE_IMAGE` = our nginx by digest, Go binaries from `build/build.sh` into `rootfs/bin/amd64`), then certgen (`images/kube-webhook-certgen/rootfs`). Each image's digest is in the job summary: deploy by digest. Third-party actions are pinned by commit SHA; keep it so.

## Bumping to a newer Forkline commit

Never merge blindly. First review the diff of `images/nginx/rootfs/build.sh` (it downloads and compiles third-party sources; its checksum verification is disabled upstream-style), `internal/nginx/*`, `charts/ingress-nginx` and `.github/workflows`. Re-delete any workflow the merge brings back. Then tag `build-<version>`.

## Git

Never push to a branch whose PR is already merged: check `gh pr list --head <branch> --state all` first and branch again from `keletes`.

## Alerts

`.github/dependabot.yml` (actions and Dockerfile bases) and `.github/workflows/version-watch.yml` (weekly: nginx, ModSecurity, CRS, LuaJIT and Forkline releases against `build.sh`/`TAG`, one `version-watch` issue per newer version) only alert. We never auto-merge; the bump policy above still applies to every update.

## Chart

`.github/workflows/publish-chart.yml` pushes `charts/ingress-nginx` (version from `Chart.yaml`) to `oci://registry.digitalocean.com/keletes/ingress-nginx/charts` on `build-*` tags or manual dispatch with a `ref`; the chart's image defaults stay upstream's, consumers override them.
