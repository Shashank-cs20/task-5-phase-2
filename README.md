1. Promote staging → prod

 verify staging is healthy before promoting
kubectl get pods -n staging
curl -s https://staging.placemux.com/health
curl -s https://staging.placemux.com/jobs/search?q=engineer | jq .total

 get current image
IMAGE=$(kubectl get deployment my-app -n staging \
  -o jsonpath='{.spec.template.spec.containers[0].image}')
echo "Promoting: $IMAGE"

apply to prod
kubectl create namespace production --dry-run=client -o yaml | kubectl apply -f -

kubectl set image deployment/my-app my-app=$IMAGE -n production
kubectl rollout status deployment/my-app -n production

curl -s https://prod.placemux.com/health
curl -s https://prod.placemux.com/version

2. Prod manifests
# k8s/production/app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: my-app
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: my-app
      containers:
        - name: my-app
          image: yourusername/my-app:latest
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: app-secrets
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
          resources:
            requests:
              cpu: "200m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "512Mi"
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: my-app

kubectl apply -f k8s/production/
kubectl get all -n production

3. Prod ingress + TLS
 k8s/production/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  namespace: production
  annotations:
    cert-manager.io/cluster-issuer:                letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect:      "true"
    nginx.ingress.kubernetes.io/limit-rps:         "200"
    nginx.ingress.kubernetes.io/limit-connections: "100"
spec:
  tls:
    - hosts:
        - prod.placemux.com
      secretName: my-app-tls
  rules:
    - host: prod.placemux.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app
                port:
                  number: 80
kubectl apply -f k8s/production/ingress.yaml
kubectl get certificate -n production -w
curl -I https://prod.placemux.com/health

4. Promote search index
 infra/environments/prod/main.tf
module "search" {
  source         = "../../modules/search"
  app_name       = "placemux"
  environment    = "prod"
  instance_type  = "t3.medium.search"
  instance_count = 2
  volume_size    = 50
  app_role_arn   = var.app_role_arn
}

terraform apply -var-file="terraform.tfvars"

kubectl create secret generic app-secrets \
  --from-literal=SEARCH_ENDPOINT=<prod-endpoint> \
  --from-literal=DB_PASSWORD=<value> \
  --from-literal=API_KEY=<value> \
  -n production

kubectl apply -f k8s/reindex-job.yaml -n production
kubectl logs -f job/reindex-jobs -n production

5. Observability
 k8s/production/monitors.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  namespace: production
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
---
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: my-app-alerts
  namespace: production
spec:
  groups:
    - name: marketplace
      rules:
        - alert: HighErrorRate
          expr: rate(http_requests_total{status=~"5..",namespace="production"}[5m]) > 0.001
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "Prod error rate too high"
        - alert: HighLatency
          expr: histogram_quantile(0.95, rate(http_duration_seconds_bucket{namespace="production"}[5m])) > 0.2
          for: 2m
          labels:
            severity: warning
          annotations:
            summary: "Prod p95 latency above 200ms"
        - alert: SearchDown
          expr: up{job="opensearch",namespace="production"} == 0
          for: 1m
          labels:
            severity: critical
          annotations:
            summary: "Search cluster unreachable"

kubectl apply -f k8s/production/monitors.yaml

Expected output:
pods        Running ×3 → scales under load
health      200 OK
TLS         valid cert
search      total > 0 after reindex
publish     job appears in search instantly
rollback    503 → 200 in ~45s
alerts      firing in Grafana on simulated failure

<img width="1536" height="1024" alt="ss2501" src="https://github.com/user-attachments/assets/6a326945-33a2-4fcb-99a3-d3b99b1832e4" />
