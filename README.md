# WordPress + MySQL

Chart de Helm para desplegar WordPress con MySQL en Kubernetes (minikube).

Incluye:
- MySQL como StatefulSet con almacenamiento dedicado (volumeClaimTemplates)
- WordPress como Deployment con HPA (autoescalado CPU 70%)
- Ingress NGINX para exposicion externa
- Probes de resiliencia (liveness, readiness, startup)
- Secret para credenciales (b64enc + `required`)
- Persistencia con PVC (MySQL 10Gi, WordPress 5Gi)

## Indice

- [Arquitectura](#arquitectura)
- [Requisitos (WSL)](#requisitos-wsl)
- [Quickstart](#quickstart)
- [Configuracion](#configuracion)
- [Uso](#uso)
- [Evidencia](#evidencia)
- [Troubleshooting](#troubleshooting)
- [Notas de seguridad](#notas-de-seguridad)
- [Estructura](#estructura)

## Arquitectura

```
┌─────────────────┐
│     Ingress     │  wordpress.local
│  (NGINX class)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐       ┌─────────────────┐
│   WordPress     │──────►│     MySQL       │
│  Deployment     │       │  StatefulSet    │
│  (HPA 2-6)      │       │  (1 replica)    │
└────────┬────────┘       └────────┬────────┘
         │                         │
         ▼                         ▼
   ┌───────────┐            ┌───────────┐
   │  PVC 5Gi  │            │  PVC 10Gi │
   │ /var/www  │            │ /var/lib  │
   └───────────┘            └───────────┘
```

Recursos Kubernetes:

| Componente | Recurso | Notas |
| --- | --- | --- |
| WordPress | Deployment | Stateless, escalable con HPA |
| MySQL | StatefulSet | Stateful, volumeClaimTemplates |
| Secret | Secret (Opaque) | Credenciales en base64 |
| Headless Svc MySQL | Service (clusterIP: None) | Requerido por StatefulSet |
| Service WordPress | Service (ClusterIP) | Trafico interno |
| Ingress | Ingress | Exposicion via NGINX |
| HPA | HorizontalPodAutoscaler | CPU 70%, 2-6 replicas |
| PVC WordPress | PersistentVolumeClaim | /var/www/html |

## Requisitos (WSL)

- Docker Engine (`docker.io`)
- kubectl
- minikube
- Helm 3
- git

Instalacion:

```bash
# Docker
sudo apt update && sudo apt install -y docker.io
sudo usermod -aG docker $USER  # requiere nueva sesion

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# git
sudo apt install -y git
```

Verificar:

```bash
docker --version
kubectl version --client
minikube version
helm version
git --version
```

Opcional: autocompletado de kubectl:

```bash
sudo apt install -y bash-completion
echo 'source <(kubectl completion bash)' >> ~/.bashrc
source ~/.bashrc
```

## Quickstart

1) Arrancar minikube y habilitar addons:

```bash
minikube start
minikube addons enable metrics-server
minikube addons enable ingress
```

Verificar que el ingress controller esta corriendo:

```bash
kubectl get pods -n ingress-nginx
```

Si el addon se queda bloqueado mas de 5 min, cancela con Ctrl+C y verifica manualmente. Si `ingress-nginx-controller` esta Running, funciona.

Alternativa (instalacion manual del ingress controller):

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.13.2/deploy/static/provider/cloud/deploy.yaml
```

2) Crear `my-values.yaml` con las credenciales (no se sube al repo):

```bash
cp my-values.yaml.example my-values.yaml
nano my-values.yaml
```

Ejemplo:

```yaml
credentials:
  mysqlRootPassword: "tu-password-root"
  mysqlPassword: "tu-password-wordpress"
```

3) Validar el chart sin instalar:

```bash
helm template --debug ./wordpress-k8s -f my-values.yaml
```

Comprobacion opcional (debe fallar sin credenciales):

```bash
helm template --debug ./wordpress-k8s
# Error: credentials.mysqlRootPassword es obligatorio
```

4) Instalar:

```bash
helm install mi-wordpress ./wordpress-k8s -f my-values.yaml
```

5) Verificar (esperar 2-3 min para descarga de imagenes):

```bash
kubectl get pods -w
kubectl get svc,ing,hpa,pvc
```

6) Configurar acceso:

```bash
echo "$(minikube ip) wordpress.local" | sudo tee -a /etc/hosts
```

En Windows, añadir la misma linea en `C:\Windows\System32\drivers\etc\hosts` (como administrador).

Si es necesario, abrir tunel en otra terminal:

```bash
minikube tunnel
```

7) Abrir en el navegador: `http://wordpress.local`

8) Ejecutar tests:

```bash
helm test mi-wordpress
```

## Configuracion

### values.yaml

Parametros principales:

| Seccion | Parametro | Default | Descripcion |
| --- | --- | --- | --- |
| `wordpress.image` | `repository` / `tag` | `wordpress` / `6.7-apache` | Imagen de WordPress |
| `wordpress` | `replicas` | `2` | Replicas (ignorado si HPA activo) |
| `wordpress.resources` | `requests.cpu` | `200m` | CPU request (necesario para HPA) |
| `wordpress.resources` | `requests.memory` | `256Mi` | Memoria request |
| `wordpress.resources` | `limits.cpu` / `limits.memory` | `500m` / `512Mi` | Limites |
| `wordpress.persistence` | `size` | `5Gi` | Tamaño PVC para /var/www/html |
| `wordpress.persistence` | `accessMode` | `ReadWriteOnce` | Modo de acceso (`ReadWriteMany` para multi-nodo) |
| `mysql.image` | `repository` / `tag` | `mysql` / `8.0` | Imagen de MySQL |
| `mysql.resources` | `requests.cpu` / `requests.memory` | `250m` / `512Mi` | Requests |
| `mysql.resources` | `limits.cpu` / `limits.memory` | `500m` / `1Gi` | Limites |
| `mysql.persistence` | `size` | `10Gi` | Tamaño PVC para /var/lib/mysql |
| `credentials` | `mysqlRootPassword` | `""` | **Obligatorio** al instalar |
| `credentials` | `mysqlPassword` | `""` | **Obligatorio** al instalar |
| `credentials` | `mysqlDatabase` | `wordpress` | Nombre de la BD |
| `credentials` | `mysqlUser` | `wordpress` | Usuario de la BD |
| `autoscaling` | `enabled` | `true` | Habilitar HPA |
| `autoscaling` | `minReplicas` / `maxReplicas` | `2` / `6` | Rango de replicas |
| `autoscaling` | `targetCPUUtilizationPercentage` | `70` | Umbral de CPU |
| `ingress` | `enabled` | `true` | Habilitar Ingress |
| `ingress` | `className` | `nginx` | IngressClass |
| `ingress` | `host` | `wordpress.local` | Hostname |

### Credenciales

Las contraseñas en `values.yaml` estan vacias a proposito. El template `secret.yaml` usa `required` de Helm para fallar si no se proporcionan. Pasar siempre con `-f my-values.yaml`:

```bash
helm install mi-wordpress ./wordpress-k8s -f my-values.yaml
```

No subas `my-values.yaml` al repo; `.gitignore` lo excluye.

### Probes

| Probe | Funcion | Configuracion |
| --- | --- | --- |
| startupProbe | Margen para arrancar | httpGet /wp-login.php, failureThreshold: 30, period: 5s (hasta 150s) |
| livenessProbe | Reinicia si no responde | httpGet /wp-login.php, initialDelay: 30s, period: 10s |
| readinessProbe | Retira trafico si no esta listo | httpGet /wp-login.php, initialDelay: 15s, period: 5s |

## Uso

### Actualizar el release

```bash
helm upgrade mi-wordpress ./wordpress-k8s -f my-values.yaml
```

### Escalar

Ajustar umbral HPA:

```bash
helm upgrade mi-wordpress ./wordpress-k8s -f my-values.yaml \
  --set autoscaling.targetCPUUtilizationPercentage=80
```

Escalado manual (sin HPA):

```bash
helm upgrade mi-wordpress ./wordpress-k8s -f my-values.yaml \
  --set autoscaling.enabled=false --set wordpress.replicas=5
```

### Verificar persistencia

1. Completa el asistente de WordPress, crea una entrada y sube un fichero a Media.
2. Reinicia los pods:

```bash
kubectl delete pod -l app.kubernetes.io/instance=mi-wordpress,app.kubernetes.io/component=wordpress
kubectl delete pod -l app.kubernetes.io/instance=mi-wordpress,app.kubernetes.io/component=mysql
```

3. Vuelve a entrar: la entrada y el fichero deben seguir ahi.

### Desinstalar

```bash
helm uninstall mi-wordpress
```

## Evidencia

Comandos para capturas:

```bash
helm status mi-wordpress
kubectl get pods,pvc,svc,ing,hpa -l app.kubernetes.io/instance=mi-wordpress
```

Evidencias incluidas:

- CLI: `media/evidencia_cli.png`
- WordPress en navegador: `media/evidencia_wordpress.webm`

![Comprobacion de Kubernetes en CLI](media/evidencia_cli.png)

Video de demo: [evidencia_wordpress.webm](media/evidencia_wordpress.webm)

## Troubleshooting

- Pods en Pending:
  - `kubectl describe pod <nombre>` → buscar en Events
  - Causas: recursos insuficientes o PVC no provisionado

- WordPress en CrashLoopBackOff:
  - `kubectl logs <pod-wordpress>`
  - Causa habitual: MySQL aun no listo. La startupProbe da 150s de margen

- HPA muestra `cpu: <unknown>`:
  - metrics-server tarda 2-3 min en recoger metricas
  - verificar: `kubectl get pods -n kube-system | grep metrics`

- No se puede acceder a `wordpress.local`:
  - verificar `/etc/hosts` y `C:\Windows\System32\drivers\etc\hosts`
  - verificar Ingress: `kubectl get ing` (debe tener ADDRESS)
  - probar `minikube tunnel`

- Error "credentials.mysqlRootPassword es obligatorio":
  - es intencionado; usar `-f my-values.yaml` al instalar

- `minikube addons enable ingress` se queda bloqueado:
  - si supera 5 min, cancelar con Ctrl+C
  - verificar manualmente: `kubectl get pods -n ingress-nginx`
  - si el controller esta Running, funciona
  - si el namespace queda en Terminating o hay errores de red interna, resetear el cluster:

```bash
minikube delete --all --purge
rm -rf ~/.minikube ~/.kube/cache ~/.kube/http-cache 2>/dev/null || true
minikube start --driver=docker
minikube addons enable ingress
```

## Notas de seguridad

- Las contraseñas van en `my-values.yaml`, nunca en el repo. `.gitignore` lo excluye.
- La codificacion base64 en Secrets NO es cifrado. Para produccion considerar Sealed Secrets o Vault.
- Si se commitean credenciales por error, purgar el historico de git y rotarlas.

## Estructura

```
wordpress-k8s/
├── Chart.yaml
├── values.yaml
├── my-values.yaml.example
└── templates/
    ├── _helpers.tpl
    ├── NOTES.txt
    ├── secret.yaml
    ├── mysql-headless-service.yaml
    ├── mysql-statefulset.yaml
    ├── wordpress-pvc.yaml
    ├── wordpress-deployment.yaml
    ├── wordpress-service.yaml
    ├── ingress.yaml
    ├── hpa.yaml
    └── tests/
        └── test-connection.yaml
```
