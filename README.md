# GATEKEEPER

A delivery pipeline for a small Python API that refuses to ship unsafe code.
Six automatic checks must pass before a change can reach the main branch. Only the image that was scanned gets published to AWS, and no AWS key is stored in GitHub.

To test it, I put a command injection flaw back on purpose. The code scan failed and the merge button locked.

| Measured | Before | After |
|---|---|---|
| Image size | 1.11 GB | 125 MB (89% smaller) |
| High and Critical findings in the image | 344 (19 Critical) | 46 (0 Critical) |
| Checkov on the Kubernetes files | 85 passed, 5 failed | 88 passed, 0 failed, 2 skipped with a written reason |

![Pull request with a failed code scan and a locked merge button](docs/evidence/01-gate-blocked.png)

## How a change travels

```mermaid
flowchart LR
    PR[Pull request] --> S[secrets]
    PR --> A[sast]
    PR --> I[iac]
    PR --> C[sca]
    S --> B[build-scan]
    A --> B
    I --> B
    C --> B
    B --> D[dast]
    D -->|push to main only| P[publish]
    P -->|short-lived AWS login| E[(Amazon ECR)]
```

## What each check blocks

| Check | Tool | Question it answers | Stops the change when |
|---|---|---|---|
| secrets | gitleaks | Was a password or key ever committed? | any finding in the whole git history |
| sast | Semgrep | Is my own code written in a dangerous way? | any finding from the Python and Flask rules |
| iac | Checkov | Are Terraform, Dockerfile and workflow files safe? | a failed check with no written skip reason |
| sca | Trivy | Do the Python libraries have known holes? | High or Critical with a fix available |
| build-scan | Trivy | Does the built image have known holes? | High or Critical with a fix available |
| dast | OWASP ZAP | Does the running app respond safely? | any alert (one informational rule is ignored, with the reason in the workflow) |

`build-scan` also writes a list of everything inside the image (SBOM, CycloneDX format).

## How it was built

```mermaid
flowchart TB
    A[First: scan the app and shrink the image] --> B[Then: create the AWS parts with Terraform]
    B --> C[Then: join the checks into one pipeline and lock main]
    C --> D[Last: run the app on Kubernetes with tight limits]
```

## Protecting the pipeline itself

* GitHub Actions are pinned to a full commit SHA, so a moved tag cannot change what runs.
* gitleaks and Trivy downloads are checked against a SHA-256 fingerprint. Semgrep and Checkov are pinned by version.
* The ZAP image and the Python base image are pinned by digest.
* The workflow token is read only. Only the publish job can ask for an AWS login.
* AWS accepts that login only from the main branch of this repository, matched by its numeric IDs.
* The AWS role can push to one image repository and nothing else.
* Image tags in ECR cannot be overwritten.
* gitleaks also runs before every commit on my laptop.

## Evidence

**The main branch is protected.** A pull request is required, the six checks must pass, and nobody is on the bypass list.

![Active branch ruleset with an empty bypass list](docs/evidence/02-ruleset.png)

**A full run after merging.** The same image moves from build to publish.

![All pipeline jobs green on main](docs/evidence/03-pipeline-green.png)

**The image in AWS.** The tag is the commit SHA. The size shown is the compressed size.

![Image in Amazon ECR tagged with a commit SHA](docs/evidence/04-ecr-image.png)

## On Kubernetes

The app runs on a local [kind](https://kind.sigs.k8s.io/) cluster.

| File | What it does |
|---|---|
| `k8s/namespace.yaml` | Pod Security `restricted`: unsafe pods are refused |
| `k8s/deployment.yaml` | No root, read only filesystem, no Linux capabilities, no API token, CPU and memory limits, health probes |
| `k8s/service.yaml` | One stable address inside the cluster |
| `k8s/default-deny.yaml` | No incoming traffic by default |
| `k8s/allow-probe.yaml` | Lets in only pods labelled `access=true` from the `probe` namespace |

**Unsafe pods are refused.**

![Pod Security rejects two pods](docs/evidence/05-psa-rejects.png)

**Deny first.** The request works before the rule and times out after it.

![Request succeeds, then times out after default deny](docs/evidence/06-netpol-deny.png)

**Then allow one caller.** The pod without the label times out. The pod with the label gets an answer. Testing both shows the rule lets in the right caller and still blocks the rest.

![Unlabelled pod blocked, labelled pod allowed](docs/evidence/07-netpol-allow.png)

**Config scan before and after.**

![Checkov reports five failures](docs/evidence/08-checkov-before.png)
![Checkov reports no failures and two skips](docs/evidence/09-checkov-after.png)

## Run it

The app on its own:

```bash
docker build -t gatekeeper:good .
docker run --rm -p 8080:8080 gatekeeper:good
# in a second terminal
curl http://localhost:8080/health
```

On Kubernetes (needs `kind` and `kubectl`):

```bash
kind create cluster --name gatekeeper
kind load docker-image gatekeeper:good --name gatekeeper
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
kubectl create namespace probe
```

Test the network rules:

```bash
# blocked: times out
kubectl -n probe run p1 --rm -i --restart=Never --image=busybox:1.36 -- \
  wget -qO- -T 3 http://gatekeeper.gatekeeper.svc:8080/health

# allowed: {"status":"ok"}
kubectl -n probe run p2 --rm -i --restart=Never --labels=access=true --image=busybox:1.36 -- \
  wget -qO- -T 3 http://gatekeeper.gatekeeper.svc:8080/health
```

The AWS parts are in `infra/`. They are tied to my account, so change the bucket name, registry address and repository ID before using them. They also expect the GitHub OIDC provider to exist in the account already.

## Known gaps

* The pipeline does not scan `k8s/` yet. I run Checkov on it by hand.
* The cluster runs an image built on my laptop, not the one published to ECR.
* `/ping` calls the `ping` program, which the slim image does not include, so that route fails in the container.
* The ZAP scan is passive and starts at `/health` only.
* Dependabot watches actions and Python packages. It does not update the base image digest.
* Network rules limit incoming traffic only.
* Anyone who can create pods in `probe` can add the allowed label. Kubernetes permissions (RBAC) would have to control that.
* A pull request needs no second reviewer, because I am the only maintainer.
* Nothing rescans on a schedule. A new fix is noticed at the next pipeline run.

## More

* [Threat model](docs/threat-model.md)
* [Decision log](docs/decision-log.md)
* [The same pipeline for GitLab CI and Jenkins](docs/ports/) (written for comparison, never run)
* [Image measurements](docs/metrics.md)
* [Sample SBOM](docs/sbom.cdx.json), taken before pip was removed from the image. Each pipeline run produces a fresh one.
