WebLogic Server deployment on a Kubernetes cluster using WKO involves the following tasks:

1. Download, Install and Configure WebLogic Kubernetes Operator


kubectl get ns

kubectl get serviceaccounts -A

kubectl create namespace sample-weblogic-operator-ns

kubectl create serviceaccount -n sample-weblogic-operator-ns sample-weblogic-operator-sa

kubectl get ns

kubectl get serviceaccounts -A

helm install sample-weblogic-operator kubernetes/charts/weblogic-operator --set image=ghcr.io/thelearnloop/exploringkubernetes/weblogic-kubernetes-operator:4.1.6 --namespace sample-weblogic-operator-ns --set serviceAccount=sample-weblogic-operator-sa  --wait

kubectl get pods -n sample-weblogic-operator-ns

kubectl logs -n sample-weblogic-operator-ns -c weblogic-operator deployments/weblogic-operator

helm repo list

helm search repo weblogic-operator/weblogic-operator --versions

helm show values weblogic-operator/weblogic-operator

kubectl get crd 

kubectl explain domain.spec

kubectl explain domains.weblogic.oracle

// You may have to manually install CRD while using OpenShift 



2. Download, Install and Configure Traefik

kubectl create namespace traefik

helm repo add traefik https://helm.traefik.io/traefik --force-update

helm install traefik-operator traefik/traefik --namespace traefik --set "ports.web.nodePort=30305" --set "ports.websecure.nodePort=30443" --set "kubernetes.namespaces={traefik}" --set image.registry=ghcr.io --set image.repository=thelearnloop/exploringkubernetes/traefik --set image.tag=v2.10.4

kubectl get ns

kubectl get pods -n traefik



3. Download WebLogic Server image from Oracle Container Registry (OCR)

kubectl create namespace sample-domain1-ns

kubectl get ns sample-domain1-ns --show-labels

kubectl label ns sample-domain1-ns weblogic-operator=enabled

kubectl get ns sample-domain1-ns --show-labels

helm upgrade traefik-operator traefik/traefik --namespace traefik --reuse-values --set "kubernetes.namespaces={traefik,sample-domain1-ns}"

kubectl get secrets -A

kubectl create secret docker-registry weblogic-repo-credentials --docker-server=[container-registry.oracle.com](http://container-registry.oracle.com/) --docker-username=xxxx@oracle.com --docker-password=xxxx --docker-email=xxxx@oracle.com -n sample-domain1-ns



4. Create and configure a WebLogic Server Domain.

kubectl create secret generic sample-domain1-weblogic-credentials --from-literal=username=weblogic --from-literal=password=Welcome1 -n sample-domain1-ns

kubectl -n sample-domain1-ns create secret generic sample-domain1-runtime-encryption-secret --from-literal=password=Welcome1

kubectl get secrets -A

kubectl apply -f https://raw.githubusercontent.com/oracle/weblogic-kubernetes-operator/release/4.1/kubernetes/samples/quick-start/domain-resource.yaml

kubectl describe domain sample-domain1 -n sample-domain1-ns

kubectl get domain sample-domain1 -n sample-domain1-ns -o json | jq .status

kubectl get pods -n sample-domain1-ns

kubectl get services -n sample-domain1-ns

kubectl apply -f https://raw.githubusercontent.com/oracle/weblogic-kubernetes-operator/release/4.1/kubernetes/samples/quick-start/ingress-route.yaml  --namespace sample-domain1-ns

kubectl get po -n sample-domain1-ns

kubectl port-forward pods/sample-domain1-admin-server -n sample-domain1-ns  30305:7001

kubectl get IngressRoute -A


========

Troubleshooting Introspect :

kubectl get po -A

kubectl logs sample-domain1-introspector-l8c7v -n sample-domain1-ns

kubectl describe po sample-domain1-introspector-l8c7v -n sample-domain1-ns

kubectl describe domain sample-domain1 -n sample-domain1-ns

kubectl get events -n sample-domain1-ns --sort-by='.lastTimestamp'

kubectl get jobs -A

kubectl describe job INTROSPECTJOBNAME -n MYDOMAINNAMESPACE 

kubectl logs weblogic-operator-7d5d977d-jcxgs -n sample-weblogic-operator-ns  // Operator logs

Search your Administration Server Pod’s kubectl log for the keyword situational, for example, kubectl logs MYADMINPOD | grep -i situational

kubectl exec -it domain1-admin-server /bin/bash
$ wlst.sh
> connect(MYADMINUSERNAME, MYADMINPASSWORD, 't3://domain1-admin-server:7001')
> domainConfig()
> get('/Servers/admin-server/MaxMessageSize')
> serverConfig()
> get('/Servers/admin-server/MaxMessageSize')
> exit()





