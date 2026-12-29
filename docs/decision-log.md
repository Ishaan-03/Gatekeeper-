# Decision log

## 1. Skip the check that asks for a customer managed KMS key
* **Decision:** the state bucket uses AES256 encryption, and check `CKV_AWS_145` is skipped with the reason written in the code.
* **Alternative:** create our own KMS key.
* **Why:** data is still encrypted at rest, and this is a single user lab.
* **Cost:** no key policy of our own and no separate way to shut off access by disabling the key.

## 2. Allow `ecr:GetAuthorizationToken` on `*`
* **Decision:** this one action uses `*`. All push actions name one repository.
* **Alternative:** name the repository here too.
* **Why:** AWS does not support a resource for this action, so naming one would break the login.
* **Cost:** the role can request a registry login token. What it can do with the token is still limited by the other statement.

## 3. GitHub Actions instead of Jenkins
* **Decision:** build the pipeline in GitHub Actions and write the Jenkins version for comparison.
* **Alternative:** run a Jenkins server.
* **Why:** the code is already on GitHub, results are public, and there is no server to patch.
* **Cost:** the workflow is tied to GitHub, and Jenkins is only written, not practised.

## 4. kind instead of EKS
* **Decision:** run Kubernetes locally with kind.
* **Alternative:** a managed EKS cluster.
* **Why:** EKS bills every hour, even when idle. Pod Security and network policies can be shown locally.
* **Cost:** no IAM roles for service accounts and no real cloud networking. I know the idea but have not built it.

## 5. Block only High and Critical findings that have a fix
* **Decision:** Trivy runs with `--ignore-unfixed` at High and Critical.
* **Alternative:** block on every finding.
* **Why:** a finding with no fix would block every change, and people would soon switch the check off.
* **Cost:** known holes with no fix are shipped. They need watching.
