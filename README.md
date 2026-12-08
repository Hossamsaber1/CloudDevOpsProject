# CloudDevOpsProject

**An end-to-end AWS delivery platform: Terraform builds the infrastructure, a Jenkins pipeline builds and pushes the container image and commits the new image tag, and ArgoCD deploys that commit to Amazon EKS.**

The point of the project is the whole path working, not each tool on its own: one commit goes from GitHub to a running pod behind an Application Load Balancer with no manual `kubectl apply` in the loop. Everything described below is in this repository, and the run was done end to end on a real AWS account - the screenshots further down are from it.

> **Nothing is deployed right now.** The environment was only kept up while the project was built and tested, because an EKS cluster, a NAT gateway and two worker nodes cost money to leave running. There is no live URL; the evidence is the screenshots from the run.

![Architecture](docs/architecture-diagram.png)

The diagram is generated from `docs/architecture.dot` (`dot -Tpng docs/architecture.dot -o docs/architecture-diagram.png`).

---

## What this proves

* **Infrastructure as code with real state handling** - four Terraform modules (`network`, `server`, `eks`, `ecr`), remote state in S3, DynamoDB state locking.
* **Servers configured by code, not by hand** - Ansible finds the Jenkins host through a dynamic AWS inventory filtered on `tag:Role=jenkins` and installs everything it needs.
* **A pipeline that does more than build** - build, scan, push to ECR, rewrite the image tag in the Kubernetes manifest, commit it back to the `dev` branch.
* **GitOps with self-healing** - ArgoCD watches `k8s/base` on `dev` and reconciles the cluster automatically (`prune` + `selfHeal`), so the cluster is never edited by hand.
* **A workload set up like a real one** - 2 replicas with required pod anti-affinity, readiness and liveness probes, resource requests and limits, a ClusterIP Service and an ALB Ingress.

## The path from commit to running pod

1. **Terraform** (`Terraform/`) creates the VPC with 2 public and 2 private subnets across 2 availability zones, internet and NAT gateways, route tables, NACLs and security groups; the Jenkins EC2 instance; the ECR repository; and the EKS cluster (Kubernetes 1.33) with one managed node group of two `t3.medium` nodes.
2. **Ansible** (`ansible/`) installs and starts Jenkins on that instance: Java 21, Docker, Jenkins, AWS CLI v2 and Trivy.
3. **The Jenkins pipeline** (`Jenkinsfile`) runs seven stages: *Prepare Environment* (assembles the ECR image URI from the build number), *Build Image* (`docker build ./app`), *Scan Image* (Trivy), *Push Image* (ECR login and push), *Delete Image Locally*, *Update Manifests* (rewrites the image tag in `k8s/base/deployment.yaml`), *Push Manifests* (commits and pushes to `dev`).
4. **ArgoCD** (`argocd/application.yaml`) tracks `k8s/base` on `dev` and syncs the namespace, Deployment, Service and Ingress into the cluster.
5. **The AWS Load Balancer Controller** turns the Ingress into an internet-facing ALB, and the ALB serves the application on port 80.

## Stack

| Layer | What is used |
| --- | --- |
| Cloud | AWS, `eu-north-1` |
| Infrastructure as code | Terraform (modules + S3 remote state + DynamoDB locking) |
| Server configuration | Ansible (dynamic `aws_ec2` inventory, roles: common, docker, jenkins, trivy) |
| CI | Jenkins (declarative pipeline, steps in `vars/*.groovy` as a shared library) |
| Registry | Amazon ECR, scan on push |
| Image scanning | Trivy |
| Orchestration | Amazon EKS 1.33, managed node group, 2 x `t3.medium` (AL2023) |
| GitOps | ArgoCD, automated sync with prune and selfHeal |
| Ingress | AWS Load Balancer Controller + Application Load Balancer |
| Application | Python 3.11, Flask + gunicorn, one page, port 5000 |

## Repository layout

```text
CloudDevOpsProject/
├── Terraform/                  # VPC, Jenkins EC2, ECR, EKS - four modules
│   ├── modules/{network,server,eks,ecr}/
│   ├── backend.tf              # S3 + DynamoDB remote state
│   ├── main.tf, variables.tf, outputs.tf, terraform.tfvars
├── ansible/                    # Jenkins host configuration
│   ├── inventories/aws_ec2.yml # dynamic inventory, tag:Role=jenkins
│   ├── playbooks/jenkins.yml
│   └── roles/{common,docker,jenkins,trivy}/
├── app/                        # Flask app + Dockerfile
├── k8s/base/                   # namespace, deployment, service, ingress
├── argocd/application.yaml     # ArgoCD Application -> k8s/base @ dev
├── vars/                       # Jenkins shared library steps
├── iam_policy.json             # IAM policy for the AWS Load Balancer Controller
├── docs/                       # architecture diagram + detailed documentation
├── screenshot/                 # screenshots from the actual run
└── Jenkinsfile
```

## Run it yourself

Prerequisites: an AWS account and credentials, Terraform, Ansible, `kubectl`, AWS CLI v2, an EC2 key pair, and an S3 bucket plus DynamoDB table for the state backend (the names are in `Terraform/backend.tf`; create them first, or comment the backend block out to keep state local).

**Cost warning:** an EKS cluster, a NAT gateway and two `t3.medium` nodes bill by the hour. Run `terraform destroy` when you are done.

1. **Infrastructure**

   ```bash
   cd Terraform
   # set allowed_ssh_cidr, allowed_web_cidr and key_name in terraform.tfvars
   terraform init
   terraform plan
   terraform apply
   ```

2. **Jenkins host**

   ```bash
   cd ansible
   ansible-galaxy collection install -r requirements.yml
   ansible-playbook -i inventories/aws_ec2.yml playbooks/jenkins.yml
   ```

   Details and troubleshooting for this step are in [`ansible/README.md`](ansible/README.md).

3. **Jenkins**

   Finish the setup wizard at `http://<jenkins_public_ip>:8080`, then add three credentials: `AWS_ACCOUNT_ID` (secret text), `AWS_CREDENTIALS` (username/password, the ECR push identity) and `GITHUB_CREDENTIALS` (username/password, a token allowed to push to this repo). The pipeline loads its steps with `@Library('cloud-devops-shared-lib')`, so create a global shared library with that name pointing at this repository (the `vars/` directory is the library). Then create a Pipeline job from `Jenkinsfile` and run it.

4. **Cluster access and ArgoCD**

   ```bash
   aws eks update-kubeconfig --name clouddevopsproject-eks --region eu-north-1

   kubectl create namespace argocd
   kubectl apply --server-side -n argocd \
     -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   kubectl apply -f argocd/application.yaml
   kubectl -n argocd port-forward svc/argocd-server 8080:443
   ```

   ArgoCD picks up `k8s/base` on `dev` and creates the `ivolve` namespace and the workload.

5. **Ingress**

   Install the AWS Load Balancer Controller in the cluster and attach the policy in [`iam_policy.json`](iam_policy.json) to its service account. The controller then provisions the ALB from `k8s/base/ingress.yaml`.

6. **Check it**

   ```bash
   kubectl get pods -n ivolve -o wide
   kubectl get ingress -n ivolve
   curl http://<alb_dns_name>/
   ```

## Evidence from the run

Terraform - plan, apply and outputs:

![Terraform plan](screenshot/terraform/terraform-plan.png)
![Terraform apply](screenshot/terraform/terraform-apply-01.png)
![Terraform apply, continued](screenshot/terraform/terraform-apply-02.png)

Remote state backend - S3 bucket and DynamoDB lock table:

![S3 backend](screenshot/aws/aws-s3-backend.png)
![DynamoDB state locking](screenshot/aws/aws-dynamodb-locks.png)

EKS cluster and node group:

![EKS cluster](screenshot/aws/aws-eks-cluster.png)
![EKS node group active](screenshot/aws/aws-eks-nodegroup-active.png)

Jenkins installed and configured by Ansible:

![Jenkins installation](screenshot/jenkins/jenkins-installation.png)
![Jenkins admin user](screenshot/jenkins/jenkins-admin-user.png)
![Jenkins URL configuration](screenshot/jenkins/jenkins-url-config.png)

Pipeline success and a failing run:

![Pipeline success](screenshot/jenkins/jenkins-pipeline-success.png)
![Pipeline failure](screenshot/jenkins/jenkins-pipeline-failed.png)

Cluster state after the sync:

![kubectl get nodes](screenshot/kubernetes/kubectl-get-nodes.png)
![kubectl get all](screenshot/kubernetes/kubectl-get-all.png)
![kubectl get pods](screenshot/kubernetes/kubectl-get-pods.png)
![kubectl get ingress](screenshot/kubernetes/kubectl-get-ingress.png)

ArgoCD, reached through `kubectl port-forward`, showing the application Healthy and Synced:

![ArgoCD login](screenshot/argocd/argocd-login.png)
![ArgoCD dashboard](screenshot/argocd/argocd-dashboard.png)

The application served through the ALB:

![Application homepage](screenshot/application/application-homepage.png)
![Application live](screenshot/application/application-live-01.png)
![Application live, second view](screenshot/application/application-live-02.png)
![Curl validation](screenshot/application/curl-validation.png)

## What this does not have

Listed plainly, because they are the gaps a reviewer would find anyway:

* **Trivy reports, it does not gate.** The scan stage runs with `--exit-code 0`, so HIGH and CRITICAL findings are printed but do not fail the build.
* **No HTTPS.** The Ingress serves HTTP only; there is no ACM certificate and no Route53 record.
* **One environment.** One namespace (`ivolve`), one branch (`dev`), no staging/production split.
* **The ALB controller is installed by hand.** Its IAM policy is in this repository, but the controller install is not managed by Terraform.
* **Terraform runs from a laptop.** There is no CI pipeline for infrastructure changes and no remote plan/apply.
* **Secrets live in Jenkins credentials.** No Vault, no Sealed Secrets, no external secrets operator.
* **No monitoring and no tests.** Prometheus, Grafana and centralized logging are not wired up, and the app has no test suite - it is a one-page demo workload, not a product.
* **One Jenkins node, no agent pool.** The controller also runs the jobs.

## Documentation

* [`docs/project-documentation.md`](docs/project-documentation.md) - the full build, step by step, with the screenshots inline
* [`docs/troubleshooting.md`](docs/troubleshooting.md) - the failures hit during the build and how each was fixed
* [`ansible/README.md`](ansible/README.md) - the Ansible part on its own
* [`app/README.md`](app/README.md) - the demo application

## Author

**Hossam Saber** - Cloud DevOps Engineer

[github.com/Hossamsaber1](https://github.com/Hossamsaber1)
