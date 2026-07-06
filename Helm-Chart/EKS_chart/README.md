# EKS Model Service Helm Chart

This chart deploys a single containerized ML model service to Kubernetes, with defaults tuned for AWS EKS. It keeps the service generic: one model-serving Deployment, Service, optional Ingress, optional PVC, optional HPA, and optional Redis/Weaviate dependencies.

## What It Deploys

- A model-serving Deployment with secure pod defaults.
- A ClusterIP Service for in-cluster traffic.
- Optional Ingress, suitable for the AWS Load Balancer Controller.
- Optional PVC mounted at `/models`.
- Optional Redis and Weaviate subcharts for model-serving workloads that need cache/session state and vector search.

This chart intentionally does not deploy the Dify sample components such as frontend, api, worker, or plugin-daemon.

## Prerequisites

- AWS EKS cluster.
- Helm 3.x.
- `kubectl` configured for the target cluster.
- Optional: AWS Load Balancer Controller for ALB/NLB ingress.
- Optional: EBS CSI driver if you enable model PVCs backed by EBS.

## Quick Start

```bash
helm dependency build Helm-Chart/EKS_chart

helm upgrade --install model-service Helm-Chart/EKS_chart \
  --namespace ml-models \
  --create-namespace \
  --set image.repository=123456789012.dkr.ecr.us-east-1.amazonaws.com/model-server \
  --set image.tag=2026-07-06
```

Port-forward for a local smoke test:

```bash
kubectl --namespace ml-models port-forward svc/model-service-eks-model-service 8080:8080
curl http://127.0.0.1:8080/health
```

## EKS Examples

Enable IRSA by setting `awsEks.irsa.roleArn`; the chart adds the standard EKS service account annotation:

```yaml
awsEks:
  irsa:
    roleArn: arn:aws:iam::123456789012:role/model-server
```

Use ALB Ingress annotations when exposing the service through AWS Load Balancer Controller:

```yaml
ingress:
  enabled: true
  className: alb
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
  hosts:
    - host: model.example.com
      paths:
        - path: /
          pathType: Prefix
```

Enable Redis and Weaviate when the model service needs local dependencies in the cluster:

```yaml
redis:
  enabled: true

weaviate:
  enabled: true

env:
  - name: REDIS_URL
    value: redis://model-service-redis-master:6379/0
  - name: WEAVIATE_URL
    value: http://model-service-weaviate:8080
```

For production, prefer managed AWS services where operationally appropriate, such as Amazon ElastiCache for Redis, Amazon OpenSearch Serverless vector search, or a separately managed Weaviate cluster. In that case keep the subcharts disabled and inject connection settings through `env`, `envFrom`, or `secretEnv`.

## Values Files

- `values.yaml`: safe base defaults for a single model service.
- `values-staging.yaml`: staging resource sizing and dependency toggles.
- `values-production.yaml`: production replica count, autoscaling, and disruption budget.
- `values-production-canary.yaml`: conservative canary sizing.
- `values-model-example.yaml`: example overrides for a model-specific deployment.

## Verification

Run the render checks before committing chart changes:

```bash
Helm-Chart/EKS_chart/scripts/verify-render.sh
```

The script renders every environment values file with Redis and Weaviate disabled so it can run without downloading subcharts. Run `helm dependency build Helm-Chart/EKS_chart` before installing with either dependency enabled.
