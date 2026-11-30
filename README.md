# phoenix-gitops

Desired state of phoenix-cloud, read by Argo CD (read-only deploy key). Design: Phoenix Aegis
`docs/architecture/2026-11-30-gitops-argocd-image-supply-chain-design.md`.

Rules:
- Every image is referenced by digest (`registry/repo@sha256:…`) from the cluster registry only.
- Every commit on `main` is GPG-signed by the owner key `A899EA694B7689F37D9FA1AEC1AD0CC80E827472`; Argo CD refuses any other.
- No secret, ever (Vault + VSO in the cluster); no database migration (separate approved plan).
- `releases/<app>.json`: published versions (digest, date, source commit, scan counts, SBOM hash, signature). The 10 most recent + production are kept.
- `security/exceptions.json`: scan exceptions by exact id, per app, with an expiry date and a reason.
- Sync is MANUAL; rollback = revert the commit, then sync.
