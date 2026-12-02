# onu-monitor · Kubernetes PROD

Manifiestos para desplegar **ONU Monitor** (panel PHP de parámetros ópticos de la ONU ZTE F6640) en el clúster **k3s de PROD** (`HOME-Debian`, Debian 13 amd64).

- Imagen: [`icorujo/onu-monitor`](https://hub.docker.com/r/icorujo/onu-monitor) en Docker Hub (pública, `linux/amd64`).
- Namespace: `onu-monitor`.
- URL: `http://192.168.1.128/onu-monitor` (Traefik, LAN).

La imagen la construye y publica el repositorio de la aplicación al crear un tag `vX.Y.Z`. Este directorio solo la **despliega**.

---

## Estructura

```
onu-monitor/
├── namespace.yaml       # Namespace onu-monitor (env: production)
├── sealed-secret.yaml   # Credenciales cifradas → Secret onu-monitor-secret
├── pvc.yaml             # Volumen de 1Gi para el histórico (local-path)
├── service.yaml         # ClusterIP, puerto 8501 (nombre "web")
├── deployment.yaml      # 1 réplica, estrategia Recreate, probes y recursos
├── ingress.yaml         # Traefik, ruta /onu-monitor
└── README.md
```

## Recursos

| Recurso | Nombre | Notas |
|---------|--------|-------|
| Namespace | `onu-monitor` | Etiqueta `env: production` |
| SealedSecret → Secret | `onu-monitor-secret` | `PANEL_USER`, `PANEL_PASSWORD`, `API_KEY`. Se cargan como variables de entorno con `envFrom` |
| PersistentVolumeClaim | `onu-monitor-data` | 1Gi, `ReadWriteOnce`, `storageClassName: local-path`. Montado en `/var/www/html/data` |
| Service | `onu-monitor` | `ClusterIP`, `port: 8501` → `targetPort: 8501` |
| Deployment | `onu-monitor` | Contenedor `php-app`, 1 réplica, `Recreate`, `fsGroup: 33` (www-data) |
| Ingress | `onu-monitor-ingress` | `ingressClassName: traefik`, `path: /onu-monitor` (`Prefix`), prioridad 100 |

### Decisiones del Deployment

- **`strategy: Recreate`**: el histórico es un único JSON que se reescribe en cada lectura y el PVC es `ReadWriteOnce`. Nunca debe haber dos pods a la vez. Contrapartida: unos segundos de corte en cada despliegue.
- **Probes** contra `/onu-monitor/` (página de login, responde 200):
  - readiness: a los 5 s, cada 10 s.
  - liveness: a los 15 s, cada 30 s.
- **Recursos**: requests `50m` CPU / `64Mi`; límite `256Mi` de memoria.
- **`imagePullPolicy: IfNotPresent`** con tag de versión. No usar `latest`: el nodo no volvería a descargarla.

## Requisitos del clúster

Ya presentes en `HOME-Debian`:

- **Traefik** (`kube-system`), con LoadBalancer en `192.168.1.128:80/443`.
- **Sealed Secrets** (namespace `sealed-secrets`, controlador `sealed-secrets`).
- **local-path-provisioner** de k3s.

---

## Despliegue (GitHub Actions)

Workflow `Deploy PROD - onu-monitor`, lanzado a mano (`workflow_dispatch`) en el runner **self-hosted** del nodo.

1. Publica primero la imagen desde el repositorio de la aplicación: `git tag v1.0.3 && git push origin v1.0.3`.
2. En **Actions → Deploy PROD - onu-monitor → Run workflow**, indica la versión **sin `v`**, por ejemplo `1.0.3`.

Qué hace el workflow:

1. Comprueba que la versión tiene formato `X.Y.Z` y que `icorujo/onu-monitor:<versión>` existe en Docker Hub.
2. Sustituye la línea `image:` de `deployment.yaml` por la nueva versión y verifica que ha cambiado.
3. Aplica en este orden: `namespace` → `sealed-secret` → `pvc` → `service` → `deployment` → `ingress`.
4. Espera al rollout (180 s). Si falla, muestra pods, eventos y logs y hace `kubectl rollout undo`.
5. Si todo va bien, hace commit de `deployment.yaml` con la versión desplegada.

> La línea `image: icorujo/onu-monitor:X.Y.Z` de `deployment.yaml` la mantiene el workflow. No la cambies a mano ni modifiques su formato: el `sed` depende de ella.

### Despliegue manual (sin workflow)

```bash
cd ~/k8s-prod/onu-monitor
kubectl apply -f namespace.yaml
kubectl apply -f sealed-secret.yaml
kubectl apply -f pvc.yaml
kubectl apply -f service.yaml
kubectl apply -f deployment.yaml
kubectl apply -f ingress.yaml
kubectl rollout status deploy/onu-monitor -n onu-monitor --timeout=180s
```

---

## Primer despliegue: migrar el histórico

La imagen no lleva datos. Tras el primer despliegue, sube una sola vez el histórico de OVH al PVC:

```bash
POD=$(kubectl get pod -n onu-monitor -l app=onu-monitor -o jsonpath='{.items[0].metadata.name}')
kubectl cp ./data_hist_pon_ZTEVQKRMB512580.json onu-monitor/$POD:/var/www/html/data/
# kubectl cp deja los ficheros como root: devuélveselos a www-data o get_onu_data.php no podrá escribir
kubectl exec -n onu-monitor $POD -- chown www-data:www-data /var/www/html/data/data_hist_pon_ZTEVQKRMB512580.json
kubectl exec -n onu-monitor $POD -- ls -la /var/www/html/data
```

Después, apunta el **colector** a la nueva URL:

```
POST http://192.168.1.128/onu-monitor/get_onu_data.php
X-API-Key: <API_KEY>
```

---

## Credenciales (Sealed Secret)

`sealed-secret.yaml` está cifrado con la clave pública del controlador **de PROD**, así que se puede versionar. Un secreto sellado contra otro clúster (PRE) no se descifra aquí.

Para regenerarlo, por ejemplo al cambiar la contraseña o la API key:

```bash
kubectl create secret generic onu-monitor-secret -n onu-monitor \
  --from-literal=PANEL_USER='...' \
  --from-literal=PANEL_PASSWORD='...' \
  --from-literal=API_KEY='...' \
  --dry-run=client -o yaml \
| kubeseal --controller-name sealed-secrets --controller-namespace sealed-secrets --format yaml \
> sealed-secret.yaml

kubectl apply -f sealed-secret.yaml
kubectl rollout restart deploy/onu-monitor -n onu-monitor   # los pods no recargan el Secret solos
```

> Si cambias `API_KEY`, actualízala también en el colector.

---

## Verificación

```bash
kubectl get pods,svc,ingress,pvc -n onu-monitor
kubectl get secret onu-monitor-secret -n onu-monitor                  # debe existir
kubectl get pod -n onu-monitor -l app=onu-monitor \
  -o jsonpath='{.items[0].spec.containers[0].image}{"\n"}'           # versión desplegada
curl -s -o /dev/null -w '%{http_code}\n' http://192.168.1.128/onu-monitor/   # 200
```

## Rollback

El workflow lo hace solo si el rollout falla. A mano:

```bash
kubectl rollout history deploy/onu-monitor -n onu-monitor
kubectl rollout undo deploy/onu-monitor -n onu-monitor                 # versión anterior
# o relanza el workflow con la versión anterior (deja Git coherente con el clúster)
```

---

## Problemas frecuentes

| Síntoma | Causa | Solución |
|---------|-------|----------|
| Pod en `CreateContainerConfigError`, evento `secret "onu-monitor-secret" not found` | El SealedSecret no se aplicó o no se pudo descifrar (sellado contra otro clúster) | `kubectl get sealedsecret,secret -n onu-monitor`; revisar los logs del controlador en `sealed-secrets` y volver a sellar |
| `ImagePullBackOff` | La versión no existe en Docker Hub | Comprobar el tag; el workflow lo valida antes de aplicar |
| El pod sigue con la versión anterior | Se usó `latest`, o no cambió la línea `image:` | Usar siempre una versión `X.Y.Z` |
| PVC en `Pending` | Normal con `local-path` hasta que arranca el pod (`WaitForFirstConsumer`) | Esperar al pod; si sigue, `kubectl describe pvc -n onu-monitor onu-monitor-data` |
| La API responde 403 | `X-API-Key` distinta de `API_KEY` del Secret | Revisar el colector y el Secret |
| La API no guarda (sin 201) | El JSON del volumen no es de `www-data` | `chown www-data:www-data /var/www/html/data/*.json` dentro del pod |
| 404 en `/onu-monitor` | El Ingress no enruta | `kubectl describe ingress -n onu-monitor`; logs de Traefik en `kube-system` |

## Copias de seguridad

El histórico vive en el disco del nodo, en el volumen de `local-path`:

```bash
sudo ls /var/lib/rancher/k3s/storage/ | grep onu-monitor-data
```

Copia rápida desde el pod:

```bash
POD=$(kubectl get pod -n onu-monitor -l app=onu-monitor -o jsonpath='{.items[0].metadata.name}')
kubectl cp onu-monitor/$POD:/var/www/html/data ./backup-onu-monitor-$(date +%F)
```

> Borrar el PVC o el namespace **elimina el histórico**: `local-path` usa `reclaimPolicy: Delete`.

---

© 2026 icorujo
