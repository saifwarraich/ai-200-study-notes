# Deploy and monitor applications on Azure Kubernetes Service — all modules

Source: https://learn.microsoft.com/en-us/training/paths/deploy-monitor-apps-azure-kubernetes-service/
Board: https://miro.com/app/board/uXjVH4nuB_A=/ (row per module)
Skipped per rules: Exercise, Module assessment, Summary units.

## Module 1 — Deploy applications (row 1)

- Core objects: Pod (smallest unit) · Deployment (replicas, auto-restart, image/resources/env in template) · Service (stable endpoint via label selector) · kubectl.
- Manifest keys: `replicas` (2 dev / 3 prod), image `registry.azurecr.io/name:tag`, `containerPort`, resources `requests` (scheduling; too big → Pending) vs `limits` (mem over → OOMKill, CPU over → throttle), env `value` vs `secretKeyRef` (`kubectl create secret generic api-secrets --from-literal=…`).
- Services: ClusterIP (internal; DNS name.ns.svc.cluster.local) · NodePort (dev, nodeIP:3xxxx) · LoadBalancer (Azure LB public IP, prod) · ExternalName (DNS alias). `port` = client-facing, `targetPort` = container. Selector must equal pod labels or Service has no endpoints.
- Deploy: `kubectl apply -f deployment.yaml -f service.yaml`; verify `get pods/deployment/svc` (EXTERNAL-IP pending = LB provisioning); `logs [-l app=x] [--previous]`, `describe pod` (events).
- Troubleshoot: ImagePullBackOff → image path/tag, pushed?, pull creds. CrashLoopBackOff → logs --previous, env/secrets, run locally. Pending → Insufficient cpu/memory, `top nodes`, shrink requests or `az aks scale`. No endpoints → labels vs selector.

## Module 2 — Configure applications (row 2)

- ConfigMap: non-sensitive key-values (1 MiB limit). Inject: `valueFrom.configMapKeyRef` (one) · `envFrom.configMapRef` (all) · volume mount = files. Env vars need Pod restart; mounted files auto-update (not with subPath). `immutable: true` = safety + less API-server load. Azure App Configuration K8s Provider can generate ConfigMaps.
- Secrets: Opaque / dockerconfigjson / tls. `kubectl create secret generic … --from-literal=`; consume via `secretKeyRef` (in-memory env). describe secret masks values. Production: Key Vault + Secrets Store CSI driver (secrets stay in vault, mounted files, rotation + audit) or App Configuration + KV references (central mapping → native K8s Secrets). RBAC, no literals in git, rotate + rollout, etcd encryption.
- Storage: PV/PVC; access modes RWO (Azure Disk, single node) vs RWX (Azure Files). StorageClasses: managed-csi(-premium), azurefile-csi(-premium). Azure Container Storage = NVMe-oF container-native for IO-heavy stateful. PVC 10Gi → Bound → mounted at /app/data → survives restarts (verify: write file, delete pod, still there).

## Module 3 — Monitor and troubleshoot (row 3)

- Signals: latency/throughput, 5xx/timeouts, restarts + exit codes, CPU/mem vs requests/limits.
- Tools: Portal Monitoring tab + Container insights (trends, heat maps), Live Logs; `kubectl logs [-f] [-c container] -n ns`, `kubectl top nodes/pods`. Namespaces = env boundary; labels = selection.
- Pod troubleshooting: get pods → describe pod (events, probes, env/secrets, mounts) → Console tab / `kubectl exec -it … -- /bin/sh` (inspect env, curl localhost health) → fix manifests, never hand-edit containers. Portal "Diagnose and solve problems" = guided diagnostics.
- Service checks: describe service (selector, ports) + `kubectl get endpointslices -l kubernetes.io/service-name=…` — empty = label mismatch.
- Connectivity ladder: selector/endpoints → `kubectl port-forward service/x 8080:80` + curl localhost → EXTERNAL-IP / ingress Address → client curl. Failure spots: no external IP, wrong ingress backend/path, empty endpoints, port/targetPort/containerPort mismatch.
