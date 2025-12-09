---
title: "Blog 2"
date: 2025-09-08T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---


# Sử dụng K8sGPT và Amazon Bedrock để đơn giản hóa việc bảo trì cụm Kubernetes

**Bởi Angela Wang, Alex Jones, Haofei Feng và Eva Li**  
**10 THÁNG 7 2025**

Khi các cụm Kubernetes ngày càng phức tạp, việc quản lý hiệu quả trở nên khó khăn hơn. Việc khắc phục sự cố trong môi trường Kubernetes hiện đại đòi hỏi kiến thức chuyên sâu về mạng, lưu trữ, bảo mật và hệ sinh thái CNCF. Với việc Kubernetes vận hành các workload quan trọng, khả năng xử lý sự cố nhanh chóng trở nên thiết yếu để duy trì tính liên tục của hệ thống.

Việc tích hợp các công cụ AI tạo sinh như K8sGPT và Amazon Bedrock có thể thay đổi cách vận hành và bảo trì Kubernetes. Các công cụ này không chỉ đơn thuần hỗ trợ debug mà còn cung cấp trí tuệ vận hành cấp doanh nghiệp, cho phép giám sát liên tục, phát hiện sớm và xử lý sự cố trước khi chúng ảnh hưởng đến hệ thống.

---

## Tổng quan giải pháp

K8sGPT hoạt động ở hai chế độ:

- **K8sGPT CLI**: phân tích theo yêu cầu trên máy cục bộ  
- **K8sGPT Operator**: giám sát liên tục bên trong cluster  

Cả hai chế độ đều có thể gọi **Amazon Bedrock** để cung cấp phân tích và khuyến nghị.

---

## Cài đặt K8sGPT CLI

Thêm Amazon Bedrock làm backend:

```bash
k8sgpt auth add --backend amazonbedrock --model anthropic.claude-3-5-sonnet-20240620-v1 --providerRegion <region-name>
k8sgpt auth default -p amazonbedrock
````

Kết nối EKS:

```bash
aws eks update-kubeconfig --region <region-name> --name my-cluster
```

Quét cluster:

```bash
k8sgpt analyze --explain --backend amazonbedrock
```

---

## Cài đặt K8sGPT Operator

### Tạo cụm EKS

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

### Tạo quyền IAM cho Bedrock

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

## Cài đặt Prometheus

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update 
helm install prometheus prometheus-community/kube-prometheus-stack \
  -n k8sgpt-operator-system --create-namespace
```

---

## Cài đặt K8sGPT Operator bằng Helm

```bash
helm upgrade --install release k8sgpt/k8sgpt-operator \
  -n k8sgpt-operator-system \
  --set serviceMonitor.enabled=true \
  --set grafanaDashboard.enabled=true
```

---

## Quét cluster bằng Amazon Bedrock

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

## Theo dõi bằng Grafana

```bash
kubectl port-forward service/prometheus-grafana \
  -n k8sgpt-operator-system 3000:80
```

Đăng nhập:

```
admin-user: admin
admin-password: prom-operator
```

---

## Tạo Custom Analyzer

```go
package analyzer

func (a *Handler) Run(...) {
    // Custom logic
}
```

Cấu hình:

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

## Dọn dẹp tài nguyên

```bash
eksctl delete cluster -f cluster-config.yaml
```

Xóa IAM role và log CloudWatch thủ công.

---

## Kết luận

Việc kết hợp **K8sGPT + Amazon Bedrock** giúp tự động hóa việc quét cluster, chẩn đoán sự cố và đưa ra khuyến nghị, giảm tải vận hành và nâng cao hiệu suất hệ thống Kubernetes.

---

## Tác giả

* Angela Wang – Technical Account Manager (Australia)
* Haofei Feng – Senior Cloud Architect (AWS)
* Eva Li – Technical Account Manager (AWS)
* Alex Jones – Principal Engineer (AWS)


## Original link
- https://aws.amazon.com/vi/blogs/machine-learning/use-k8sgpt-and-amazon-bedrock-for-simplified-kubernetes-cluster-maintenance/#
