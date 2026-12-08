What is Argo CD?
Argo CD (Argo Continuous Delivery) is a GitOps-based Continuous Delivery tool used to deploy and manage applications in Kubernetes.

In simple terms:

Argo CD continuously monitors your Git repository and your Kubernetes cluster. When you update the Kubernetes configuration in Git, Argo CD detects the change and synchronises the Kubernetes cluster with the configuration stored in Git.

1. Why do we use Argo CD?

   The main benefit: You don't need to manually execute Kubernetes deployment commands every time you change your application configuration.

###  Argo CD architecture
<img width="573" height="347" alt="image" src="https://github.com/user-attachments/assets/0047ac99-a7c4-4a70-9528-1673fa429ae4" />

The architecture works like this:
```xml 
1. Developer pushes Kubernetes YAML files into Git.
2. Argo CD monitors the Git repository.
3. Argo CD compares Git configuration with the actual Kubernetes cluster.
4. If differences are detected, Argo CD identifies the application as OutOfSync.
5. Argo CD synchronises the cluster with Git.
6. Kubernetes runs the desired application configuration.
```

CD – Continuous Delivery
Argo CD
1. Updated Kubernetes YAML is committed to Git.
2. Argo CD detects the changes.
3. Argo CD synchronises Kubernetes.
4. New application version runs in Kubernetes.


Q: What is Set Deletion Finalizer in Argo CD?

Answer:

"Set Deletion Finalizer enables cascading deletion in Argo CD. When we delete an Argo CD Application, the finalizer ensures that the Kubernetes resources managed by that Application are also deleted. Without the finalizer, the Application can be deleted while its Kubernetes resources remain running."

Remember this simple concept:
- Finalizer enabled → Delete Application + Delete its managed resources.
- Finalizer disabled → Delete Application + Keep its managed resources.

Set Deletion Finalizer controls whether Kubernetes resources are also deleted when we delete an Argo CD Application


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

