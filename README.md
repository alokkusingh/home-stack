# Home Stack

Home Stack is a self-hosted collection of home, finance, and IoT services deployed to [Kubernetes with MicroK8s](https://microk8s.io/docs). This repository contains the Kubernetes manifests and operational commands; service-specific build and development instructions are in their respective repositories.

> **Documented cluster:** Two-node MicroK8s cluster on Raspberry Pi hardware with a quad-core ARM64 processor and 8 GB RAM, running Ubuntu 24.04.1 (`6.8.0-1015-raspi`, `aarch64`).
>
> **Before applying changes:** Confirm your current Kubernetes context and target namespace. Review manifests before applying them. ConfigMap and Secret backups may contain sensitive values; keep them private and out of version control.

## Prerequisites

- Set up the cluster by following [Kubernetes Setup on Raspberry Pi](https://github.com/alokkusingh/RaspberryPi-Kubernetes/blob/main/README.md).
- Clone this repository and run the commands below from its root directory.
- Make sure `kubectl` is configured for the cluster you intend to manage. For bootstrap steps that use `ssh` or `scp`, ensure `alok@jgte` is reachable or replace it with your host and username.

Check the active context and cluster nodes before making changes:

```shell
kubectl config current-context
kubectl get nodes
```

## Contents

- [Deploy the stack](#deploy-the-stack)
- [Ingress](#ingress)
- [Horizontal autoscaling](#horizontal-autoscaling)
- [Common Kubernetes commands](#common-kubernetes-commands)
- [Service mesh](#service-mesh---istio)
- [Backup and restore](#backup-and-restore)
- [Network monitoring](#network-monitoring)
- [Deployment architecture](#deployment-architecture)

## Deploy the stack

For a fresh cluster, work through the setup sections in order. Skip components that are already installed, and verify the active context before applying or deleting resources.

### Create Namespaces
```shell
ssh alok@jgte "mkdir yaml"
scp yaml/namespace.yaml alok@jgte:yaml/
ssh alok@jgte "kubectl apply -f yaml/namespace.yaml"
```

### Configure cluster-admin access for `alok`

This grants the remote user access to perform cluster operations with `kubectl`.

```shell
scp yaml/home-user-rback-cluster-admin-user.yaml alok@jgte:yaml/
ssh alok@jgte "kubectl apply -f yaml/home-user-rback-cluster-admin-user.yaml"
```

#### Setup remote user alok
[Please refer here](https://github.com/alokkusingh/RaspberryPi-Kubernetes/blob/main/README.md#create-remote-user---alok)

---
### Node Taint
#### Master Node
at the end - to remove
```shell
kubectl taint nodes jgte nodeType=master:NoSchedule-
```
#### Worker Node
at the end - to remove
```shell
kubectl taint nodes khbr nodeType=worker:NoSchedule-
```
### Kubernetes Dashboard
```shell
kubectl apply -f yaml/kubernetes-dashboard.yaml
```
The dashboard uses a `LoadBalancer` with a static host IP and is available at <https://jgte:8443/>.
```shell
kubectl delete -f yaml/kubernetes-dashboard.yaml
```
```shell
kubectl get all --namespace kubernetes-dashboard
```
```shell
kubectl get svc --namespace kubernetes-dashboard
```
```shell
kubectl apply -f yaml/kubernetes-dashboard-rback-dashboard-admin-user.yaml
```
```shell
kubectl create token k8s-dashboard-admin-user --duration=999999h -n kubernetes-dashboard
```
```shell
kubectl apply -f yaml/kubernetes-dashboard-rback-cluster-admin-user.yaml
```
```shell
kubectl create token k8s-dashboard-cluster-admin-user --duration=999999h -n kubernetes-dashboard
```
**Notes:** The cluster-admin token does not have the workloads `get` role. Use one of the generated tokens to sign in to the Kubernetes Dashboard.
---
### Kubernetes Metrics Server
```shell
kubectl apply -f yaml/metrix-server.yaml
```
```shell
kubectl delete -f yaml/metrix-server.yaml
```
```shell
kubectl get deployment metrics-server -n kube-system
```
```shell
kubectl top nodes
```
---
### Create ConfigMap
```shell
kubectl apply -f yaml/config-map.yaml
```
Restore the required values from the private backups in `~/k8s`:

- `home-api-cofig` (`home-stack`): `iot-secure-keystore-password`, `iot-secure-truststore-password`
- `home-auth-cofig` (`home-stack`): `application-security-jwt-secret`, `oauth-google-client-id`, `logging-level-com-alok`
- `home-etl-cofig` (`home-stack`): `git-bearer-token`

### Create Secrets
```shell
kubectl apply -f yaml/secrets.yaml
```
### Create Network policy
```shell
kubectl apply -f yaml/networkpolicy.yaml
```
---
### MySQL Service - Pod/Deployment/Service
```shell
ssh alok@jgte mkdir -p /home/alok/data/mysql
```
```shell
kubectl apply --validate=true --dry-run=client -f yaml/mysql-service.yaml 
```
```shell
kubectl apply -f yaml/mysql-service.yaml
```
```shell
kubectl delete -f yaml/mysql-service.yaml
```
```shell
kubectl exec -it pod/mysql-0 --namespace home-stack-db -- mysql -u root -p<<password>>
```
```sql
CREATE DATABASE `home-stack`;
```
```shell
kubectl exec -it pod/mysql-0 --namespace home-stack-db -- mysql -u root -p home-stack
```
```shell
kubectl logs pod/mysql-0 --namespace home-stack-db
```
```shell
mysql -u root -p home-stack --host 127.0.0.1 --port 32306
```
**Note:**
>Run liquibase to create batch tables and add application users and roles

>[Follow the link to configure sqldeveloper on Mac to connect to MySQL server remotely](https://cybercafe.dev/setup-mysql-and-sql-developer-on-macos/ "https://cybercafe.dev/setup-mysql-and-sql-developer-on-macos/")
---
### Home Network Troubleshoot - Pod/Statefulset/Service
```shell
kubectl apply --validate=true --dry-run=client -f yaml/home-nw-tshoot.yaml 
```
```shell
kubectl apply -f yaml/home-nw-tshoot.yaml  --namespace=home-stack
```
```shell
kubectl delete -f yaml/home-nw-tshoot.yaml  --namespace=home-stack
```
```shell
kubectl exec -it pod/home-nw-tshoot-deployment-0 --namespace home-stack -- zsh
```
---
### Home API Service - Pod/Deployment/Service
```shell
kubectl apply --validate=true --dry-run=client -f yaml/home-api-service.yaml 
```
```shell
kubectl apply -f yaml/home-api-service.yaml  --namespace=home-stack
```
```shell
kubectl delete -f yaml/home-api-service.yaml  --namespace=home-stack
```
```shell
kubectl exec -it pod/home-api-deployment-0 --namespace home-stack -- bash
```
```shell
kubectl exec -it pod/home-api-deployment-0 --namespace home-stack -- tail -f /opt/logs/application.log
```
```shell
kubectl logs pod/home-api-deployment-0 --namespace home-stack
```
```shell
kubectl rollout restart statefulset.apps/home-api-deployment -n home-stack
```
---
### Home Email Service - Pod/Deployment/Service
```shell
kubectl apply --validate=true --dry-run=client -f yaml/home-email-service.yaml 
```
```shell
kubectl apply -f yaml/home-email-service.yaml  --namespace=home-stack
```
```shell
kubectl delete -f yaml/home-email-service.yaml  --namespace=home-stack
```
---
### Home Docs Service - Pod/Deployment/Service
```shell
kubectl apply --validate=true --dry-run=client -f yaml/home-docs-service.yaml 
```
```shell
kubectl apply -f yaml/home-docs-service.yaml  --namespace=home-stack
```
```shell
kubectl delete -f yaml/home-docs-service.yaml  --namespace=home-stack
```
```shell
kubectl exec -it pod/home-docs-deployment-0 --namespace home-stack -- bash
```
```shell
kubectl exec -it pod/home-docs-deployment-0 --namespace home-stack -- tail -f /opt/logs/application.log
```
```shell
kubectl logs pod/home-docs-deployment-0 --namespace home-stack
```
```shell
kubectl rollout restart statefulset.apps/home-docs-deployment -n home-stack
```
### Home Auth Service - Pod/Deployment/Service
```shell
kubectl apply --validate=true --dry-run=client -f yaml/home-auth-service.yaml 
```
```shell
kubectl apply -f yaml/home-auth-service.yaml  --namespace=home-stack
```
```shell
kubectl delete -f yaml/home-auth-service.yaml  --namespace=home-stack
```
```shell
kubectl exec -it pod/home-auth-deployment-0 --namespace home-stack -- bash
```
```shell
read instance
```
```shell
kubectl exec -it pod/home-auth-deployment-$instance --namespace home-stack -- tail -f /opt/logs/application.log
```
```shell
kubectl logs pod/home-auth-deployment-$instance --namespace home-stack
```
```shell
kubectl rollout restart statefulset.apps/home-api-deployment -n home-stack
```
---
### Home Audit Service - Pod/Deployment/Service
Before deployment, publish the `home-audit-service` image, apply Liquibase MySQL changeset `8`, and create the `audit-secrets` Secret in namespace `home-stack` through the cluster's secret-management process. Its `api-key` must be shared with the event producers and must not be stored in this repository.
```shell
kubectl apply --validate=true --dry-run=client -f yaml/home-audit-service.yaml
```
```shell
kubectl apply -f yaml/home-audit-service.yaml --namespace=home-stack
```
```shell
kubectl apply -f yaml/dashboard-nginx-config-map.yaml
```
```shell
kubectl apply -f yaml/ingress.yaml
```
---
### Home Analytics Service - Pod/Deployment/Service
```shell
kubectl apply --validate=true --dry-run=client -f yaml/home-analytics-service.yaml 
```
```shell
kubectl apply -f yaml/home-analytics-service.yaml  --namespace=home-stack
```
```shell
kubectl delete -f yaml/home-analytics-service.yaml  --namespace=home-stack
```
```shell
read instance
```
```shell
kubectl logs pod/home-analytics-deployment-$instance --namespace home-stack
```
```shell
kubectl exec -it pod/home-analytics-deployment-$instance --namespace home-stack -- bash
```
---
### Home Search Service - Pod/Deployment/Service
```shell
kubectl apply --validate=true --dry-run=client -f yaml/home-search-service.yaml 
```
```shell
kubectl apply -f yaml/home-search-service.yaml  --namespace=home-stack
```
```shell
kubectl delete -f yaml/home-search-service.yaml  --namespace=home-stack
```
```shell
read instance
```
```shell
kubectl logs pod/home-search-deployment-$instance --namespace home-stack
```
```shell
kubectl exec -it pod/home-search-deployment-$instance --namespace home-stack -- bash
```
### Home Event Service - Pod/Deployment/Service
```shell
kubectl apply --validate=true --dry-run=client -f yaml/home-event-service.yaml 
```
```shell
kubectl apply -f yaml/home-event-service.yaml  --namespace=home-stack
```
```shell
kubectl delete -f yaml/home-event-service.yaml  --namespace=home-stack
```
```shell
read instance
```
```shell
kubectl logs pod/home-event-deployment-$instance --namespace home-stack
```
```shell
kubectl exec -it pod/home-event-deployment-$instance --namespace home-stack -- bash
```
---
### Home ETL Service - Pod/Statefulset/Service
```shell
kubectl apply --validate=true --dry-run=client -f yaml/home-etl-service.yaml 
```
```shell
kubectl apply -f yaml/home-etl-service.yaml  --namespace=home-stack
```
```shell
kubectl delete -f yaml/home-etl-service.yaml  --namespace=home-stack
```
```shell
kubectl exec -it pod/home-etl-deployment-0 --namespace home-stack -- bash
```
```shell
kubectl exec -it pod/home-etl-deployment-0 --namespace home-stack -- tail -f /opt/logs/application.log
```
```shell
kubectl logs pod/home-etl-deployment-0 --namespace home-stack
```
```shell
kubectl rollout restart statefulset.apps/home-api-deployment -n home-stack
```
---
### Home GIT Commit CronJob (retired)
```shell
kubectl apply --validate=true --dry-run=client -f yaml/git-commit-cronjob.yaml 
```
```shell
kubectl apply -f yaml/git-commit-cronjob.yaml  --namespace=home-stack
```
```shell
kubectl delete -f yaml/git-commit-cronjob.yaml  --namespace=home-stack
```
---
### Dashboard Service - Pod/Deployment/Service
```shell
kubectl apply -f yaml/dashboard-nginx-config-map.yaml
```
```shell
kubectl apply --validate=true --dry-run=client -f yaml/dashboard-service.yaml 
```
```shell
kubectl apply -f yaml/dashboard-service.yaml
```
```shell
kubectl delete -f yaml/dashboard-service.yaml
```
```shell
kubectl exec -it deployment.apps/dashboard-deployment --namespace home-stack-dmz -- /bin/sh
```
```shell
kubectl logs deployment.apps/dashboard-deployment --namespace home-stack-dmz
```
---
### Jaeger Service
```shell
kubectl apply --validate=true --dry-run=client -f yaml/jaeger-all-in-one-template.yml 
```
```shell
kubectl apply -f yaml/jaeger-all-in-one-template.yml  --namespace=home-stack
```
```shell
kubectl delete -f yaml/jaeger-all-in-one-template.yml  --namespace=home-stack
```
---
### Mosquitto MqTT Service
```shell
kubectl apply -f yaml/iot-config-map.yaml
```
```shell
kubectl apply --validate=true --dry-run=client -f yaml/mosquitto-service.yaml 
```
```shell
kubectl create secret tls mosquitto-secret --cert=../iot-home-stack/secret/server.crt --key=../iot-home-stack/secret/server.key --namespace=home-stack-iot
```
```shell
kubectl create secret generic mosquitto-ca-secret --from-file=../iot-home-stack/secret/mqtt-signer-ca.crt --namespace=home-stack-iot
```
```shell
kubectl delete secret mosquitto-acl-secret --namespace=home-stack-iot
```
```shell
kubectl create secret generic mosquitto-acl-secret --from-file=../iot-home-stack/secret/acl.conf --namespace=home-stack-iot
```
```shell
kubectl apply -f yaml/iot-mosquitto-service.yaml  --namespace=home-stack-iot
```
```shell
kubectl delete -f yaml/iot-mosquitto-service.yaml --namespace=home-stack-iot
```
### IoT Telemetry Service
```shell
kubectl apply -f yaml/iot-telemetry-config-map.yaml
```
```shell
kubectl create secret generic iot-telemetry-secret --from-file=keystore.jks=../iot-home-stack/secret/mqtt.client.home-telemetry-svc.jks --namespace=home-stack-iot
```
```shell
kubectl apply --validate=true --dry-run=client -f yaml/iot-telemetry-service.yaml 
```
```shell
kubectl apply -f yaml/iot-telemetry-service.yaml  --namespace=home-stack-iot
```
```shell
kubectl delete -f yaml/iot-telemetry-service.yaml --namespace=home-stack-iot
```
---
### Delete Stack
```
kubectl delete namespace home-stack-dmz
```
```
kubectl delete namespace home-stack 
```
```
kubectl delete namespace home-stack-db 
```
---

## Ingress
### Ingress Create
```shell
kubectl apply -f yaml/ingress.yaml
```
### Ingress Delete
```shell
kubectl delete -f yaml/ingress.yaml
```
### Ingress Describe
```shell
kubectl get ingress -n home-stack-dmz
```
```shell
kubectl describe ingress -n home-stack-dmz
```
```shell
kubectl describe ingress ingress-home-jgte --namespace home-stack-dmz
```
```shell
kubectl get all --namespace ingress
```
```shell
kubectl describe daemonset.apps/nginx-ingress-microk8s-controller --namespace ingress
```
```shell
kubectl describe pod/nginx-ingress-microk8s-controller-8wmwc --namespace ingress 
```
### Ingress Logs
```shell
kubectl get all --namespace ingress
```
```shell
kubectl logs nginx-ingress-microk8s-controller-8wmwc  --namespace ingress
```
---
## Horizontal Autoscaling
### Create Horizontal Pod Autoscaler
```shell
kubectl apply --validate=true --dry-run=client -f yaml/home-hpa.yaml
```
```shell
kubectl apply -f yaml/home-hpa.yaml  --namespace=home-stack
```
```shell
kubectl get hpa
```
```shell
kubectl describe hpa home-auth-hpa
```
```shell
kubectl describe hpa home-api-hpa
```
```shell
kubectl describe hpa home-analytics-hpa
```
### Manually Autoscale
```shell
kubectl autoscale deployment dashboard-deployment --min=2 --max=3 -n home-stack
```
```shell
kubectl get hpa --namespace home-stack
```

### Update Scale to 1
```shell
kubectl edit hpa dashboard-deployment --namespace home-stack
```
```shell
kubectl scale -n home-stack deployment dashboard-deployment --replicas=1
```
---
## Common Kubernetes commands
### Client and Server version
```shell
kubectl version --output=json
```
### API Resources
```shell
kubectl api-resources
```
```shell
kubectl api-resources --namespaced=true
```
```shell
kubectl api-resources --namespaced=false
```
```shell
kubectl api-versions
```
### Get Node Details
This gives details about nodes including images in local
```shell
kubectl get nodes -o yaml
```
```shell
kubectl describe nodes
```
```shell
kubectl get ResourceQuota
```
### Get Cluster Dump
This gives cluster dump including all pods log
```shell
kubectl cluster-info dump > ~/k8s/cluster-dump.log
```
### Get all from all namespaces
```shell
kubectl get all --all-namespaces
```
### Get all Services
```shell
kubectl get svc --all-namespaces 
```
### Describe a Service
```shell
kubectl describe svc dashboard-service --namespace home-stack-dmz
```
```shell
kubectl describe svc kubernetes-dashboard --namespace kubernetes-dashboard
```
### Get Pod Log
```shell
kubectl logs pod/dashboard-deployment-65cf5b8858-7x8z8 --namespace home-stack
```
### Describe a Pod
```shell
kubectl describe pod home-etl-deployment-0  --namespace=home-stack
```
### top a pod
```shell
kubectl top pods
```
```shell
kubectl top pod home-etl-deployment-0 --containers
```
### Get All Pods under All Namespaces
```shell
kubectl get po -A -o wide
```
### Describe a spec
```shell
kubectl api-resources 
```
```shell
kubectl explain --api-version="networking.k8s.io/v1" NetworkPolicy.spec
```
```shell
kubectl explain --api-version="networking.k8s.io/v1" NetworkPolicy.spec.ingress
```
```shell
kubectl explain --api-version="batch/v1beta1" cronjobs.spec
```
```shell
kubectl get crd 
```
```shell
kubectl explain --api-version="apiregistration.k8s.io/v1" APIService
```
```shell
kubectl explain --api-version="apiextensions.k8s.io/v1" CustomResourceDefinition
```
### Know if I can access a resource
```shell
kubectl auth can-i get pods --namespace home-stack
```
```shell
kubectl auth can-i get pods --as admin --namespace home-stack
```
```shell
kubectl auth can-i get pods --as alok --namespace home-stack
```shell
### List all Docker images in Microk8s cluster (within the cluster node)
```shell
sudo microk8s ctr images ls
```
### Prune Docker Images from Microk8s CLuster
#### Install crictl
```shell
VERSION="v1.26.0" # check latest version in /releases page
curl -L https://github.com/kubernetes-sigs/cri-tools/releases/download/$VERSION/crictl-${VERSION}-linux-arm64.tar.gz --output crictl-${VERSION}-linux-arm64.tar.gz
sudo tar zxvf crictl-$VERSION-linux-arm64.tar.gz -C /usr/local/bin
rm -f crictl-$VERSION-linux-arm64.tar.gz
```
#### Configure crictl for Microk8s
```shell
sudo vim /etc/crictl.yaml 
```
```shell
runtime-endpoint: unix:///var/snap/microk8s/common/run/containerd.sock
image-endpoint: unix:///var/snap/microk8s/common/run/containerd.sock
timeout: 10
debug: true
```
#### Prune Images
```shell
sudo crictl rmi --prune
```

kubectl cheat sheet - https://kubernetes.io/docs/reference/kubectl/cheatsheet/

---
## Service Mesh - Istio
### Install

---
>To be explored - seems microk8s isteo addon not supported for ARMx64 architecture. Where the same is supported for minikube.
---
## Backup and restore

Some configuration is changed directly in the Kubernetes Dashboard. Keep exported files in a private location: ConfigMaps and, especially, Secrets can contain sensitive values. Do not commit these backups.

### Back up ConfigMaps

```shell
mkdir -p ~/k8s
chmod 700 ~/k8s
umask 077
kubectl get configmap --namespace=home-stack stmt-parser-cofig -o yaml > ~/k8s/stmt-parser-cofig.yaml
kubectl get configmap --namespace=home-stack home-etl-cofig -o yaml > ~/k8s/home-etl-cofig.yaml
kubectl get configmap --namespace=home-stack home-api-cofig -o yaml > ~/k8s/home-api-cofig.yaml
kubectl get configmap --namespace=home-stack home-auth-cofig -o yaml > ~/k8s/home-auth-cofig.yaml
kubectl get configmap --namespace=home-stack dashboard-cofig -o yaml > ~/k8s/dashboard-cofig.yaml
kubectl get configmap --namespace=home-stack home-common-cofig -o yaml > ~/k8s/home-common-cofig.yaml
kubectl get configmap --namespace=home-stack-dmz nginx-conf -o yaml > ~/k8s/nginx-conf.yaml
kubectl get configmap --namespace=home-stack home-email-cofig  -o yaml > ~/k8s/home-email-cofig.yaml
```

### Back up Secrets

Secret YAML exports contain base64-encoded values, not encrypted backups. Protect these files like credentials.

```shell
mkdir -p ~/k8s
chmod 700 ~/k8s
umask 077
kubectl get secrets --namespace=home-stack mysql-secrets -o yaml > ~/k8s/mysql-secrets.yaml
kubectl get secrets --namespace=home-stack-db mysql-secrets -o yaml > ~/k8s/mysql-secrets-db.yaml
kubectl get secrets --namespace=home-stack audit-secrets -o yaml > ~/k8s/audit-secrets.yaml
kubectl get secrets --namespace=home-stack home-api-secrets -o yaml > ~/k8s/home-api-secrets.yaml
```

### Restore a Secret backup

This example restores the API Secret into the `home-stack` namespace. Confirm the target context and namespace before applying a backup.

```shell
kubectl apply -f ~/k8s/home-api-secrets.yaml --namespace=home-stack
```
---
## Network Monitoring
### Kubeshark
#### Start Monitoring Pods
```shell
kubeshark tap
```
Kubeshark dashboard is accessible using http://localhost:8899
#### Stop Monitoring Pods
```shell
kubeshark clean
```
---
## Deployment Architecture
![alt text](https://github.com/alokkusingh/home-stack/blob/main/draw-io/image/HomeStack.drawio.png)

### Services

| Application               | Description                                                | Service Type             | Deployment/StatefulSet/CronJob/DaemonSet | URL                                | Comments                                                                                                                                          |
|---------------------------|------------------------------------------------------------|--------------------------|------------------------------------------|------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Home ETL Service          | ETL for bank statement and other sources                   | ClusterIP (Headless)     | StatefulSet                              | /home/etl                          | NA                                                                                                                                                |
| Home Auth Service         | Home AuthN and AuthZ service                               | ClusterIP                | Deployment                               | /home/api                          | GraalVM based native Image                                                                                                                        |
| Home Audit Service        | Login, API, mail, and scheduled activity audit             | ClusterIP                | Deployment                               | /home/audit                        | Admin-only activity view; ingestion uses a Kubernetes Secret                                                                                       |
| Home API Service          | API for Bank/Expense/Tax/Investment/etc...                 | ClusterIP                | Deployment                               | /home/api                          | GraalVM based native Image                                                                                                                        |
| Home Analytics Service    | gRPC interface to categorize expense                       | ClusterIP                | Deployment                               | /home/api                          | GraalVM based native Image                                                                                                                        |
| Home Email Service        | IMAP to read bank transactions and SMTP to send mail       | ClusterIP                | Deployment                               | /home/api                          | GraalVM based native Image                                                                                                                        |
| Home Dashboard            | ReactJS App on Nginx                                       | NodePort                 | Deployment                               | http://jgte:30080  or https://jgte | - For multinode deployment Interface has to be changed to ClusterIP and put behind Ingress - externalTrafficPolicy: Local to disable SNATing      |
| Home GIT Cronjob          | Cronjob to update GIT with uploaded statement (not in use) | None                     | CronJob                                  | NA                                 | NA                                                                                                                                                |
| Database                  | MySQL                                                      | NodePort                 | StatefulSet                              | jdbc:mysql://mysql:3306/home-stack | - NodePort because I want to access SQL from outside of the cluster                                                                               |
| Kubernetes Dashboard      |                                                            | LoadBalancer (static IP) | Deployment                               | https://jgte:8443/                 |                                                                                                                                                   |
| Kubernetes Matrix         | Generating resource utilization matrix                     | ClusterIP                | Deployment                               | NA                                 |                                                                                                                                                   |
| Kubernetes Matrix Scraper | Matrix scrapper from pods                                  | ClusterIP                | Deployment                               | NA                                 |                                                                                                                                                   |
| Jaeger Dashboard          |                                                            | NodePort                 | Deployment                               | http://jgte:31686/                 |                                                                                                                                                   |
| Ingress Controller        | Nginx Ingress Controller                                   | NodePort                 | DaemonSet                                | Port: 443                          | API/ETL/Dashboard are behind Nginx but still we have Dashboard accessible directly (from mobile cant access host name - require local DNS server) |

---
```mermaid
graph LR
    A[Write Code] --> B{Does it work?}
    B -- Yes --> C[Great!]
    B -- No --> D[Google]
    D --> A
```