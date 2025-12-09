---
title: "Blog 2"
date: 2025-09-08T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---


# Using K8sGPT and Amazon Bedrock to Simplify Kubernetes Cluster Maintenance

**By Angela Wang, Alex Jones, Haofei Feng, and Eva Li**  
**10 JULY 2025**

As Kubernetes clusters grow in complexity, effective management becomes increasingly challenging. Troubleshooting in modern Kubernetes environments requires deep expertise in networking, storage, security, and the CNCF ecosystem. With Kubernetes running mission-critical workloads, fast and accurate incident response is essential to maintain system reliability and business continuity.

Integrating generative AI tools such as K8sGPT and Amazon Bedrock can transform how Kubernetes operations and maintenance are handled. These tools go beyond simple debugging by providing enterprise-grade operational intelligence, enabling continuous monitoring, early detection, and proactive remediation before issues impact production systems.

---

## Solution Overview

K8sGPT operates in two modes:

- **K8sGPT CLI**: on-demand analysis on a local machine  
- **K8sGPT Operator**: continuous monitoring inside the cluster  

Both modes can invoke **Amazon Bedrock** to provide analysis and recommendations.

---

## Installing K8sGPT CLI

Add Amazon Bedrock as the backend:

```bash
k8sgpt auth add --backend amazonbedrock --model anthropic.claude-3-5-sonnet-20240620-v1 --providerRegion <region-name>
k8sgpt auth default -p amazonbedrock
````

Connect to EKS:

```bash
aws eks update-kubeconfig --region <region-name> --name my-cluster
```

Scan the cluster:

```bash
k8sgpt analyze --explain --backend amazonbedrock
```

---

## Installing the K8sGPT Operator

### Create an EKS cluster

```bash
cat >cluster-config.yaml <<EOF
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: eks
  region: us-west-2
  version: "1.32"
EOF

eksctl create cluster -f cluster-config.yaml
```

---

### Create IAM permissions for Bedrock

```bash
cat >k8sgpt-bedrock-permission.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": "arn:aws:bedrock:us-west-2::foundation-model/anthropic.claude-3-5-sonnet-20240620-v1:0"
    }
  ]
}
EOF
```

---

## Installing Prometheus

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update 
helm install prometheus prometheus-community/kube-prometheus-stack \
  -n k8sgpt-operator-system --create-namespace
```

---

## Installing the K8sGPT Operator using Helm

```bash
helm upgrade --install release k8sgpt/k8sgpt-operator \
  -n k8sgpt-operator-system \
  --set serviceMonitor.enabled=true \
  --set grafanaDashboard.enabled=true
```

---

## Scanning the Cluster with Amazon Bedrock

```bash
cat > k8sgpt-bedrock.yaml<<EOF
apiVersion: core.k8sgpt.ai/v1alpha1
kind: K8sGPT
metadata:
  name: bedrock
  namespace: k8sgpt-operator-system
spec:
  ai:
    enabled: true
    model: anthropic.claude-3-5-sonnet-20240620-v1:0
    region: us-west-2
    backend: amazonbedrock
    language: english
EOF

kubectl apply -f k8sgpt-bedrock.yaml
```

---

## Monitoring with Grafana

```bash
kubectl port-forward service/prometheus-grafana \
  -n k8sgpt-operator-system 3000:80
```

Login:

```
admin-user: admin
admin-password: prom-operator
```

---

## Creating a Custom Analyzer

```go
package analyzer

func (a *Handler) Run(...) {
    // Custom logic
}
```

Configuration:

```yaml
apiVersion: core.k8sgpt.ai/v1alpha1
kind: K8sGPT
spec:
  customAnalyzers:
    - name: diskuse
      connection:
        url: diskuse-analyzer
        port: 8085
```

---

## Cleanup

```bash
eksctl delete cluster -f cluster-config.yaml
```

Manually delete IAM roles and CloudWatch logs.

---

## Conclusion

Combining **K8sGPT + Amazon Bedrock** enables automated cluster scanning, intelligent diagnostics, and actionable recommendations, reducing operational overhead and improving Kubernetes system reliability.

---

## Authors

* Angela Wang – Technical Account Manager (Australia)
* Haofei Feng – Senior Cloud Architect (AWS)
* Eva Li – Technical Account Manager (AWS)
* Alex Jones – Principal Engineer (AWS)

## Original link
- https://aws.amazon.com/vi/blogs/machine-learning/use-k8sgpt-and-amazon-bedrock-for-simplified-kubernetes-cluster-maintenance/#

