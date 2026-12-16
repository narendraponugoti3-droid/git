# Helm in Kubernetes – Complete Explanation with Practical Examples
   - Think of Helm as a package manager for Kubernetes
   - Helm installs and manages applications in Kubernetes.
  -  Instead of manually creating multiple Kubernetes YAML files (Deployment, Service, ConfigMap, etc.), 
         Helm packages them together and allows you to install, configure, upgrade and roll back applications easily.
   <img width="1056" height="670" alt="image" src="https://github.com/user-attachments/assets/f1f17ce4-8952-4d27-8efd-99738ed48af9" />
Imagine you want to deploy an Nginx application in Kubernetes.

Without Helm, you might create:
1. deployment.yaml
2. service.yaml
3. configmap.yaml
4. ingress.yaml
You then apply each YAML file using kubectl.

With Helm, these files are packaged into one reusable Helm Chart.


###  Helm Chart
A Helm Chart is a package containing everything required to deploy an application into Kubernetes.

``` yaml 
nginx-chart/
│
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
```
Think of a Helm Chart as an application installation package.
2. values.yaml
This contains the default configuration of your application.
``` yaml
replicaCount: 1

image:
  repository: nginx
  tag: latest

service:
  type: ClusterIP
  port: 80
```
You can override these default values without modifying the original chart.

3. Templates
Templates are Kubernetes YAML files containing dynamic values.
Example: templates/deployment.yaml

``` yaml
spec:
  replicas: {{ .Values.replicaCount }}
```
4. Repository
A repository stores and distributes Helm Charts.
Think of it as an application store.

For example, Artifact Hub is a website where you can discover Helm Charts from different publishers.

Bitnami is one chart publisher.
You add its repository:
$helm repo add bitnami https://charts.bitnami.com/bitnami
Search for Nginx:
$helm search repo nginx

### 5. Release
A Release is an installed instance of a Helm Chart inside your Kubernetes cluster.
= $helm install my-nginx bitnami/nginx
my-nginx	Release name, 
bitnami/nginx	Chart name

- You can install the same chart multiple times with different release names:
      helm install nginx-dev bitnami/nginx
      helm install nginx-test bitnami/nginx
      helm install nginx-prod bitnami/nginx

6. Revision
Every time you upgrade a release, Helm creates a new revision.
If something goes wrong, you can roll back to an earlier revision.
- $helm rollback my-nginx 2
This restores the release to revision 2.



What happens internally?
1. Helm downloads the Nginx chart.
2. Helm reads its default values.yaml.
3. Helm processes the templates.
4. Helm generates Kubernetes YAML manifests.
5. Helm submits those manifests to the Kubernetes API.
6. Kubernetes creates the required resources, including Pods and Services.
