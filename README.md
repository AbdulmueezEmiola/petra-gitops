# petra-gitops

The GitOps manifests for [PETRA](https://github.com/AbdulmueezEmiola/PETRA), synced
into a local `kind` cluster by Argo CD.

**This repo is a deploy target, not a place to edit by hand.** `k8s/` starts as a
copy of PETRA's `deploy/k8s/` (manifests + the agent's Helm chart). From here on,
CI (Azure Pipelines, in the app repo) is what commits to it — mainly bumping image
tags after a build — which is the actual change Argo CD reacts to. For the
Dockerfiles, the full design rationale, and how to bring the cluster up from
scratch, see `deploy/k8s/README.md` and `deploy/argocd/` in the app repo.

Real secrets are never committed here, same convention as the app repo: only
`k8s/10-secrets.yaml.example` is tracked; the real `k8s/10-secrets.yaml` is
gitignored and applied by hand.
