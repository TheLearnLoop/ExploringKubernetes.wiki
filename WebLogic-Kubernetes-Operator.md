WebLogic Server deployment on a Kubernetes cluster using WKO involves the following tasks:

1. Download, Install and Configure WebLogic Kubernetes Operator

- Create a namespace - "sample-weblogic-operator-ns"

kubectl create namespace sample-weblogic-operator-ns

- Create a Service Account - "sample-weblogic-operator-sa"

kubectl create serviceaccount -n sample-weblogic-operator-ns sample-weblogic-operator-sa

- Add a repo and install Operator using Helm - "sample-weblogic-operator"

helm install sample-weblogic-operator kubernetes/charts/weblogic-operator --set image=ghcr.io/thelearnloop/exploringkubernetes/weblogic-kubernetes-operator:4.1.6 --namespace sample-weblogic-operator-ns --set serviceAccount=sample-weblogic-operator-sa  --wait




2. Download, Install and Configure Traefik
3. Download WebLogic Server image from Oracle Container Registry (OCR)
4. Create and configure a WebLogic Server Domain.