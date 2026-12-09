### What is Trivy?
Trivy is an open-source security scanning tool used to identify vulnerabilities and security issues in applications, 
Docker images, Kubernetes configurations and other infrastructure files.
<img width="654" height="310" alt="image" src="https://github.com/user-attachments/assets/b427f24d-8807-4baf-9125-b35679ae09b9" />

Trivy checks whether your application or Docker image has known security problems before you deploy it into production.

For example, imagine you have developed a .NET application and created a Docker image.

That Docker image may contain:
- Outdated operating system packages.
- Vulnerable .NET libraries.
- Security weaknesses.
- Exposed secrets such as passwords or API keys.
- Misconfigured Docker or Kubernetes files.
Trivy scans these items and reports the security issues.

<img width="650" height="137" alt="image" src="https://github.com/user-attachments/assets/d3b6be22-96dc-4f6b-8de1-6d4ed48cc921" />

```xml
Step1: Create VM  then log in ssh devopsuser@ip-address
Step2: install docker and triny 
$curl -fsSL https://get.docker.com | sh
$docker pull nginx:latest
$docker pull mysql:8.0 
$dokcer pull python:3.11
$dokcer pull node:20 
$docker images

Step3: Install Trivy
sudo apt-get install wget gnupg
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install trivy

```
Step4: Scan the images using trivy 
$trivy image mysql:8.0
After Scan is completed , it generate the Reports 
<img width="692" height="132" alt="image" src="https://github.com/user-attachments/assets/f7f43146-ee22-4da3-a7b1-ce495754e604" />
```xml
Step4: Scan the images using trivy 
$trivy image mysql:8.0

$trivy image redis:latest 

$triny image ubuntue --severity HIGH, CRITICAL 
$triny image nginx:latest  -f json nginx-report.json 

$trivy repo github_url 
Scan file systems 
$triny fs . 


Step5: Install K8S 
$trivy k8s  --report summary 
$kubectl create namespace demo-pods 
$kubectl run nginx-pod  --image=nginx  -n demo-pods 

$kubectl run redis-pod  --image=redis  -n demo-pods 
$trivy k8s --report summary  --include-namespace demo-pods

i need to the trivy reports in html format 
$trivy image httpd 
trivy html report plugin 
wget https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/html.tpl

$trivy image httpd -f template --template "@html.tpl"  -o httpd-report.html 
```

<img width="484" height="282" alt="image" src="https://github.com/user-attachments/assets/d7113fff-8400-4900-a770-dc6536c90e64" />
