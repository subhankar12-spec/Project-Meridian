# Meridian — Single-Service End-to-End Implementation

> One practical, intentionally small implementation path. Every code/configuration block is included here; copy it into the labelled file in a working directory. This is a learning guide, not evidence that the snippets have been deployed or tested in your AWS account.

## 1. Scope

Build one stateless HTTP service through: **Python API → tests → Docker → Kind/Kubernetes → Argo CD → GitHub Actions → optional ECR/EKS → Git-based rollback.**

Start locally. The optional AWS path assumes an existing non-production EKS cluster; it does not create one. We deliberately exclude Control Tower, multi-account governance, payments isolation, multi-Region EKS, Aurora/MSK/Redis, service mesh and regional DR from this first slice.

## 2. Prerequisites and layout

Install Git, Python 3.12+, Docker with Compose, kubectl and Kind. AWS CLI v2 is needed only for ECR.

~~~bash
git --version
python --version
docker version
docker compose version
kubectl version --client
kind version
mkdir meridian-catalog && cd meridian-catalog
git init
~~~

Create:

~~~text
app/__init__.py
app/main.py
tests/test_main.py
k8s/namespace.yaml
k8s/deployment.yaml
k8s/service.yaml
argocd/application.yaml
.github/workflows/ci-deploy.yml
Dockerfile
.dockerignore
compose.yaml
requirements.txt
requirements-dev.txt
~~~

## 3. Application and tests

**File: app/__init__.py**

~~~python
# Intentionally empty.
~~~

**File: app/main.py**

~~~python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="Meridian Catalog", version="1.0.0")

class Item(BaseModel):
    id: int
    name: str

ITEMS = [
    Item(id=1, name="Meridian Notebook"),
    Item(id=2, name="Meridian Pen"),
]

@app.get("/health")
def health():
    return {"status": "ok"}

@app.get("/items", response_model=list[Item])
def list_items():
    return ITEMS
~~~

This is stateless intentionally: the first goal is to prove the delivery chain, not add database and migration complexity.

**File: requirements.txt**

~~~text
fastapi==0.115.12
uvicorn[standard]==0.34.2
~~~

**File: requirements-dev.txt**

~~~text
-r requirements.txt
pytest==8.3.5
httpx==0.28.1
~~~

**File: tests/test_main.py**

~~~python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}

def test_items():
    response = client.get("/items")
    assert response.status_code == 200
    assert len(response.json()) == 2
    assert response.json()[0]["name"] == "Meridian Notebook"
~~~

Run locally:

~~~bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements-dev.txt
pytest -q
uvicorn app.main:app --host 127.0.0.1 --port 8000
~~~

PowerShell activation: .venv\Scripts\Activate.ps1. In another terminal:

~~~bash
curl http://localhost:8000/health
curl http://localhost:8000/items
~~~

Expected health response: {"status":"ok"}. Stop Uvicorn with Ctrl+C.

## 4. Docker

**File: Dockerfile**

~~~dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
RUN groupadd --system --gid 10001 app \
    && useradd --system --uid 10001 --gid app --create-home app
COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt
COPY app ./app
USER 10001:10001
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
~~~

**File: .dockerignore**

~~~text
.git
.github
.venv
__pycache__
.pytest_cache
*.pyc
tests
~~~

Build and verify:

~~~bash
docker build -t meridian-catalog:local .
docker run --rm -d --name meridian-catalog -p 8000:8000 meridian-catalog:local
curl http://localhost:8000/health
docker inspect --format '{{.Config.User}}' meridian-catalog
docker logs meridian-catalog
docker stop meridian-catalog
~~~

Expected: health returns ok and the runtime user is 10001:10001.

**File: compose.yaml** (optional)

~~~yaml
services:
  catalog:
    build: .
    image: meridian-catalog:local
    ports: ["8000:8000"]
    read_only: true
    tmpfs: ["/tmp"]
    security_opt: ["no-new-privileges:true"]
    cap_drop: ["ALL"]
    restart: unless-stopped
~~~

Run docker compose up --build -d, test the health endpoint, then docker compose down.

## 5. Kind and Kubernetes

~~~bash
kind create cluster --name meridian-lab
kubectl cluster-info --context kind-meridian-lab
docker build -t meridian-catalog:local .
kind load docker-image meridian-catalog:local --name meridian-lab
~~~

**File: k8s/namespace.yaml**

~~~yaml
apiVersion: v1
kind: Namespace
metadata:
  name: meridian
~~~

**File: k8s/deployment.yaml**

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalog
  namespace: meridian
spec:
  replicas: 1
  selector:
    matchLabels:
      app: catalog
  template:
    metadata:
      labels:
        app: catalog
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: catalog
          image: meridian-catalog:local
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8000
          readinessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 256Mi
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir:
            sizeLimit: 32Mi
~~~

**File: k8s/service.yaml**

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: catalog
  namespace: meridian
spec:
  type: ClusterIP
  selector:
    app: catalog
  ports:
    - name: http
      port: 80
      targetPort: http
~~~

Deploy and test:

~~~bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl -n meridian rollout status deployment/catalog
kubectl -n meridian get pods,svc
kubectl -n meridian port-forward service/catalog 8080:80
~~~

In another terminal: curl http://localhost:8080/health and curl http://localhost:8080/items. Expected: one Ready pod. If ImagePullBackOff occurs, check the image was loaded into this Kind cluster and the Deployment image name matches.

## 6. Argo CD

Install Argo CD in the local cluster:

~~~bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deployment/argocd-server --timeout=180s
~~~

**File: argocd/application.yaml** — replace OWNER and REPOSITORY; the repository must contain the k8s directory at its root.

~~~yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: meridian-catalog
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/OWNER/REPOSITORY.git
    targetRevision: main
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: meridian
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
~~~

For private repositories, configure a read-only repo credential in Argo CD; never commit credentials.

~~~bash
kubectl apply -f argocd/application.yaml
kubectl -n argocd get applications
kubectl -n argocd port-forward service/argocd-server 8081:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
~~~

Open https://localhost:8081 and change the initial admin password. This is a lab UI; do not expose it publicly. Once Argo CD owns the k8s directory, make deployment changes in Git, not with ongoing kubectl apply commands.

## 7. Optional AWS: ECR and GitHub OIDC

Skip this section until the local path works. It assumes one existing non-production EKS cluster; EKS, NAT gateways and load balancers can create ongoing charges.

Set values:

~~~bash
export AWS_REGION=ap-south-1
export AWS_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export ECR_REPOSITORY=meridian-catalog
~~~

Create an immutable ECR repository:

~~~bash
aws ecr create-repository \
  --repository-name "$ECR_REPOSITORY" \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true \
  --encryption-configuration encryptionType=AES256 \
  --region "$AWS_REGION"
~~~

If it already exists, inspect it rather than creating it again.

An IAM OIDC provider for token.actions.githubusercontent.com must exist with audience sts.amazonaws.com. Check using aws iam list-open-id-connect-providers. Create it only if absent, following current AWS documentation; do not copy a stale thumbprint.

**File: github-oidc-trust.json** — replace AWS_ACCOUNT_ID, OWNER and REPOSITORY. Only main can assume this role.

~~~json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::AWS_ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:OWNER/REPOSITORY:ref:refs/heads/main"
      }
    }
  }]
}
~~~

**File: ecr-push-policy.json** — replace AWS_REGION and AWS_ACCOUNT_ID. ECR auth token requires Resource "*"; push permissions are scoped to one repository.

~~~json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ecr:GetAuthorizationToken"],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:CompleteLayerUpload",
        "ecr:InitiateLayerUpload",
        "ecr:PutImage",
        "ecr:UploadLayerPart",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer"
      ],
      "Resource": "arn:aws:ecr:AWS_REGION:AWS_ACCOUNT_ID:repository/meridian-catalog"
    }
  ]
}
~~~

Create role and policy:

~~~bash
aws iam create-role \
  --role-name GitHubActionsMeridianCatalog \
  --assume-role-policy-document file://github-oidc-trust.json
aws iam put-role-policy \
  --role-name GitHubActionsMeridianCatalog \
  --policy-name PushMeridianCatalogToECR \
  --policy-document file://ecr-push-policy.json
aws iam get-role --role-name GitHubActionsMeridianCatalog --query 'Role.Arn' --output text
~~~

In GitHub Settings → Secrets and variables → Actions → Variables, create AWS_REGION, AWS_ROLE_ARN (the role ARN) and ECR_REPOSITORY (meridian-catalog). Do not create AWS access keys.

### 7.1 GitHub Actions workflow

**File: .github/workflows/ci-deploy.yml** — replace ACCOUNT_ID. Pull requests run tests; pushes to main test, build, push a unique immutable commit/run tag, resolve its digest, update the manifest and commit it. Argo CD observes the Git change.

~~~yaml
name: Meridian Catalog CI and Delivery
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements-dev.txt
      - run: pytest -q

  build-and-promote:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: write
      id-token: write
    env:
      AWS_REGION: ${{ vars.AWS_REGION }}
      AWS_ROLE_ARN: ${{ vars.AWS_ROLE_ARN }}
      ECR_REPOSITORY: ${{ vars.ECR_REPOSITORY }}
      AWS_ACCOUNT_ID: "ACCOUNT_ID"
    steps:
      - uses: actions/checkout@v4
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ env.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}
      - uses: aws-actions/amazon-ecr-login@v2
        id: login-ecr
      - name: Build, push and resolve digest
        id: build
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}-${{ github.run_attempt }}
        run: |
          IMAGE="$REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG"
          docker build --pull -t "$IMAGE" .
          docker push "$IMAGE"
          DIGEST="$(aws ecr describe-images \
            --repository-name "$ECR_REPOSITORY" \
            --image-ids imageTag="$IMAGE_TAG" \
            --query 'imageDetails[0].imageDigest' \
            --output text)"
          echo "image=$REGISTRY/$ECR_REPOSITORY@$DIGEST" >> "$GITHUB_OUTPUT"
      - name: Update GitOps digest
        env:
          IMAGE: ${{ steps.build.outputs.image }}
        run: |
          sed -i "s|^[[:space:]]*image:.*$|          image: $IMAGE|" k8s/deployment.yaml
          grep -q "$IMAGE" k8s/deployment.yaml
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add k8s/deployment.yaml
          git commit -m "chore(gitops): promote catalog"
          git push
~~~

The trust policy must match the exact GitHub owner/repository/branch. The IAM role must have only the ECR permissions shown. GitHub branch protection must allow the intended bot update. Version tags above keep the lab readable; pin third-party Actions to reviewed full commit SHAs before production.

This same-repository bot-push model is a lab simplification. Production should use a protected GitOps pull request and approval.

### 7.2 Use an existing EKS cluster

The cluster must be reachable and able to pull from ECR. Its node IAM role needs ECR pull access. For cross-account ECR, configure the repository policy.

~~~bash
aws eks update-kubeconfig --region "$AWS_REGION" --name YOUR_NONPROD_CLUSTER
kubectl get nodes
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/service.yaml
kubectl -n meridian get deployment,pods,service
kubectl -n meridian rollout status deployment/catalog
~~~

Argo CD owns the Deployment. Do not manually change its image in the cluster. Do not expose the Kubernetes API or Argo CD UI publicly for convenience.

## 8. Prove rollback

Make a harmless response change, run tests, commit and push to main. Confirm the workflow updates the manifest to a new digest and Argo CD reconciles it.

~~~bash
kubectl -n meridian get deployment catalog -o jsonpath='{.spec.template.spec.containers[0].image}'
kubectl -n meridian port-forward service/catalog 8080:80
curl http://localhost:8080/health
~~~

Rollback by reverting the Git commit:

~~~bash
git log --oneline -5
git revert COMMIT_SHA
git push
~~~

Argo CD returns the cluster to the previous desired digest. Verify the image and health endpoint again. Git history is the audit trail; kubectl rollout undo is not the normal GitOps rollback mechanism.

## 9. Troubleshooting

| Symptom | First checks |
|---|---|
| Tests fail | Activate venv, reinstall requirements-dev.txt, run pytest -q |
| Docker build fails | Dockerfile, requirements, Docker daemon |
| Container exits | docker logs meridian-catalog |
| ImagePullBackOff in Kind | Correct Kind cluster and image name |
| CrashLoopBackOff | kubectl -n meridian logs deployment/catalog; describe pod |
| Probe fails | /health, port 8000, named container port |
| Argo CD OutOfSync | Repository URL, revision, path and credentials |
| OIDC AccessDenied | Exact sub claim, audience, role ARN and policy |
| ECR push denied | Repository, Region, account ID and ECR permissions |
| EKS image pull denied | Node IAM role, Region and repository policy |

~~~bash
kubectl -n meridian get all
kubectl -n meridian describe deployment catalog
kubectl -n meridian logs deployment/catalog
kubectl -n argocd get applications
kubectl -n argocd logs deployment/argocd-application-controller
aws sts get-caller-identity
~~~

## 10. Cleanup

~~~bash
kind delete cluster --name meridian-lab
docker compose down
docker image rm meridian-catalog:local
~~~

Only if this lab created the ECR repository and it is no longer needed:

~~~bash
aws ecr delete-repository --repository-name "$ECR_REPOSITORY" --force --region "$AWS_REGION"
~~~

If the IAM role was created only for this lab, disable the workflow and then delete its inline policy and role. Do not delete a shared OIDC provider. This guide does not delete EKS clusters, NAT gateways, load balancers or databases; inspect only resources you created and understand.

## 11. Definition of done

- [ ] API starts locally and tests pass.
- [ ] Docker image builds and runs as UID 10001.
- [ ] Kind runs one Ready pod with probes and resource limits.
- [ ] Argo CD reports Synced and Healthy.
- [ ] Git changes desired state and Argo CD reconciles it.
- [ ] Optional AWS workflow uses OIDC, not long-lived AWS keys.
- [ ] Optional ECR deployment uses an immutable digest.
- [ ] Reverting the Git commit restores the prior digest.
- [ ] Lab resources are cleaned up and no unintended charges remain.

**This proves:** one service can be built, tested, containerised, deployed, reconciled and rolled back.

**This does not prove:** production readiness, multi-account governance, payments isolation, production EKS sizing, Aurora resilience, PCI compliance, multi-Region DR, production SLOs or the PDF's scale/RTO/RPO targets.

## 12. Before production reuse

1. Pin every GitHub Action to a reviewed full commit SHA.
2. Replace bot-push GitOps with a protected pull request and approval.
3. Add dependency, source, container and IaC scanning.
4. Generate and retain an SBOM; sign images and verify attestations at admission.
5. Use dedicated workload identity and least-privilege Kubernetes RBAC.
6. Add NetworkPolicies, Pod Security admission, quotas and resource policies.
7. Add structured logs, metrics, traces, dashboards and actionable alerts.
8. Add graceful shutdown and tested capacity limits.
9. Add database ownership, compatible migrations, backup and restore tests when persistence is introduced.
10. Validate rollback, incident ownership, cost and security controls in non-production before production approval.

## 13. References

- Meridian Phases 4, 7, 8, 9, 10, 11 and 15.
- Docker multi-stage builds: https://docs.docker.com/build/building/multi-stage/
- Kubernetes Deployments: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- Kind: https://kind.sigs.k8s.io/
- Argo CD: https://argo-cd.readthedocs.io/en/stable/getting_started/
- GitHub Actions OIDC for AWS: https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
- Amazon ECR: https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html
- Amazon EKS: https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html

Re-check tool versions and vendor documentation at implementation time. This document does not claim that commands have been executed in the reader's environment.
