- HELM is package manager of your K8s 
- Helm Charts --> a package (templates+default values and metadata)
- Release 
- revision --> 1,2,3
- repository -->artifacthub 
- value.yaml --> default configuration of the chart 
- template --> {{.values.replicacount}}



step1: install K8S 
Step2: install HELM on ubuntue 
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh

$helm version 
$sudo apt install tree 

go to artifacthub 
Add repository
$helm repo add bitnami https://charts.bitnami.com/bitnami
$helm search repo nginx 
Install chart
$helm install my-nginx bitnami/nginx
$helm list 
$helm status nginx 

<img width="1363" height="208" alt="image" src="https://github.com/user-attachments/assets/5db30a96-9b9d-4df1-9221-3d4ee0f3e334" />

$kubectl port-forward --address 0.0.0.0 svc/my-nginx 8080:80
```yml
$mkdir nginx 
$cd nginx 
$vi custom-values.yml 
replicaCount: 2
service:
  type: NodePort
  ports:
    http: 80
  nodePorts:
    http: "30080"
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 250m
    memory: 256Mi
```	
	
- $helm upgrade my-nginx bitnami/nginx -f custom-values.yml

- $helm get values my-nginx

- $helm upgrade my-nginx bitnami/nginx -f custom-values.yml --set replicaCount=3
- $helm get values my-nginx
```xml
revision hisotry 
$helm hisotry my-nignx 
rollback 
$helm rollback my-nginx 2 
$helm history my-nginx
difference b/w previous version and current version 
$helm dif plugin 
$helm plugin install https://github.com/databus23/helm-diff --verify=false 
$helm history my-nginx 
$helm diff revision my-nginx 3 4 

pull 
$helm pull bitnami/nginx --untar 
$tree 

$helm upgrade web-nginx ./nginx -f nginx1/custom-values.yml  --set service.type=NodePort


Create custom helm chart 
$helm create mysql-chart 
$cd mysql-chart
$cd templates
$rm ingress.yml hpa.yaml service.yaml 
need to remove which is not required 

once create a our custom helm chart then validate the syntax 
$helm lint ./mysql-chart
$help template mydb ./mysql-chart/
$helm install mydd ./mysql-chart
$kubectl get pods 
connect to the pod 

$kubectl exec -it deploy/mydb-mysql -- mysql -u root -p 

Then push this to artifacthub
$helm package ./mysql-chart
$helm push mysql-chart-1.0.0.taz oci://growacr.azureecr.io/helm 
```
