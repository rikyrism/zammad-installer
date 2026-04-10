# Zammad Installation & Troubleshooting Guide

## 1. Installation

### Add Helm Repository
```bash
helm repo add zammad https://zammad.github.io/zammad-helm
helm repo update
```

### Deploy Zammad
```bash
helm install zammad zammad/zammad \
  --namespace zammad \
  --create-namespace \
  --values values.yaml \
  --values values.helm.yaml
```

---

## 2. Troubleshooting: FQDN Misconfiguration

If logs show: `ActionCable is configured to accept requests from ..., https://https://domain.com`

### Fix via Rails Runner
```bash
kubectl exec -n zammad <railsserver-pod-name> -- bundle exec rails r "Setting.set('fqdn', 'zammad.staging.doitpay.dev')"
```

### Restart Deployments
```bash
kubectl rollout restart deployment zammad-railsserver zammad-websocket -n zammad
```

---

## 3. Envoy Proxy Configuration

### Required Settings for WebSocket and Long Polling
```yaml
                    - name: zammad_service
                      domains: ["zammad.staging.doitpay.dev"]
                      routes:
                        - match:
                            prefix: "/"
                          route:
                            cluster: zammad_cluster
                            upgrade_configs:
                              - upgrade_type: "websocket"
                            timeout: 300s
```

---

## 4. Verification

### Check WebSocket Logs
```bash
kubectl logs -f -l app.kubernetes.io/component=zammad-websocket -n zammad
```
