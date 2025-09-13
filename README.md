# Kubernates-Deploy-AWS
# 🚀 Deploy Docker Hub Images on AWS EKS

This guide shows how to deploy any **Docker Hub image** to an **Amazon EKS cluster** with a single set of commands.

---

## ✅ Prerequisites

Make sure you have these installed and configured before starting:

- **AWS CLI** → [Install](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)  
  ```sh
  aws configure


eksctl → Install

kubectl → Install

aws-iam-authenticator (if needed for your AWS CLI version)

Also:

IAM user/role with EKS, EC2, VPC, IAM, and ELB permissions.

Security groups must allow inbound port 80 (HTTP).

Docker image must be public on Docker Hub (or private with credentials).

⚡ One-Shot Deployment

Copy-paste the commands below, replacing values in < > with your own:

# 1. Create EKS Cluster
eksctl create cluster --name <cluster-name> \
  --version <k8s-version> \
  --region <aws-region> \
  --nodegroup-name <node-group-name> \
  --node-type <instance-type> \
  --nodes <number-of-nodes>

# Example:
# eksctl create cluster --name demo-cluster \
#   --version 1.32 \
#   --region us-east-1 \
#   --nodegroup-name demo-nodes \
#   --node-type t3.medium \
#   --nodes 2


# 2. Deploy Application (replace <docker-image> with your Docker Hub image)
kubectl create deployment <deployment-name> --image <docker-image>

# Example:
# kubectl create deployment demo-deployment --image=nginx


# 3. Expose Deployment via LoadBalancer
kubectl expose deployment <deployment-name> \
  --name=<service-name> \
  --type=LoadBalancer \
  --port=80 --target-port=80


# 4. (Optional) Annotate LoadBalancer for AWS settings
kubectl annotate service/<service-name> service.beta.kubernetes.io/aws-load-balancer-type="external" --overwrite
kubectl annotate service/<service-name> service.beta.kubernetes.io/aws-load-balancer-scheme="internet-facing" --overwrite
kubectl annotate service/<service-name> service.beta.kubernetes.io/aws-load-balancer-backend-protocol="http" --overwrite
kubectl annotate service/<service-name> service.beta.kubernetes.io/aws-load-balancer-connection-idle-timeout="60" --overwrite


# 5. Verify Deployment
kubectl get deployments
kubectl rollout restart deployment <deployment-name>
kubectl get svc <service-name>



🌐 Access the App

Run:
kubectl get svc <service-name>

Copy the EXTERNAL-IP / DNS field.

Open it in a browser:
http://<external-dns>


