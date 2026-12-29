# Threat model

What could go wrong, what stops it, and what is still left.

| Asset | Threat | Control in this repo | What is still left |
|---|---|---|---|
| Credentials | A password or key is committed and copied | gitleaks before each commit and on the whole history in CI. CI logs in to AWS with OIDC, so no AWS key is stored in GitHub | gitleaks finds known patterns. A leaked secret still has to be revoked |
| Python libraries and image | A dependency has a known hole | Exact versions, Trivy on libraries and on the image, Dependabot, SBOM | Holes with no fix are accepted. New ones are seen only at the next run |
| App code | Command injection through `/ping` | The input must be a valid IP address, the command runs without a shell, Semgrep blocks `shell=True` | Static rules miss some logic flaws. ZAP only checks `/health` |
| The pipeline | A third party action is hijacked and steals data | Actions pinned to a commit SHA, tool downloads checked by fingerprint, read only token, checkout does not keep the token | A pinned version can already be bad. Semgrep and Checkov are pinned by version only |
| Terraform state | The state file is read, changed or lost | Private S3 bucket, public access blocked, TLS only, encrypted, versioned, locked during changes | Anyone with admin rights in the account can read it |
| AWS pipeline role | A stolen or misused job gets wide access to AWS | Trust limited to the main branch of this repository, rights limited to pushing to one ECR repository, immutable tags | Bad code that reaches main could still push a new image |
| Other pods in the cluster | A taken over pod moves to the app | Default deny on incoming traffic, one narrow allow rule, no service account token in the app pod | Outgoing traffic is open. The allow label depends on RBAC to be safe |
| The node | A taken over container escapes or takes over the host | Pod Security `restricted`, no root, no capabilities, read only filesystem, seccomp, resource limits | A flaw in the kernel or container runtime is not covered |
