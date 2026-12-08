Create a Kubernate CLuster 
``` table
To Install ArgoCD in K8S using the official stable manifest 
$kubectlc c namespace argocd
$kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
$kubectl get pods -n argocd
argocd-server Component main task : it is responsible for UI and API and CLI Access 
argocd-repo-server : it connect to 
argocd-application-controller : 

how to connect to argoCD UI 
$kubect get svc -n argocd 
```
<img width="872" height="142" alt="image" src="https://github.com/user-attachments/assets/4a6efd3b-8512-4edf-a0ac-8b7a6bc41190" />

argocd-server has a ClusterIP type , you need to convert into NodePort 

$kubectl patch svc argocd-server -n argocd  -p '{"spec": {"type": "NodePort"}}' service/argocd-server patched
<img width="872" height="167" alt="image" src="https://github.com/user-attachments/assets/a31b2782-5c11-44cf-a341-dfc3380df69e" />

Access the ArgoCD   publicIP:port 

To get the argocd password 
  - kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d



<img width="959" height="298" alt="image" src="https://github.com/user-attachments/assets/eb62b4fb-71bb-44d3-8178-0f769880d926" />


And I created the 2 Yml file and push it into github 

