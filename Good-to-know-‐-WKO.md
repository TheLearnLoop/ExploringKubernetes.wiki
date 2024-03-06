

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

> kubectl exec -it domain1-admin-server /bin/bash
> $ wlst.sh
> > connect(MYADMINUSERNAME, MYADMINPASSWORD, 't3://domain1-admin-server:7001')
> > domainConfig()
> > get('/Servers/admin-server/MaxMessageSize')
> > serverConfig()
> > get('/Servers/admin-server/MaxMessageSize')
> > exit()


kubectl -n sample-domain1-ns get pods -l weblogic.domainUID=sample-domain1


kubectl -n sample-domain1-ns describe job/sample-domain1-introspector

kubectl -n sample-domain1-ns describe pod/sample-domain1-introspector-v2l7k

kubectl -n sample-domain1-ns logs job/sample-domain1-introspector



====

Upgrade Operator

helm repo add weblogic-operator https://oracle.github.io/weblogic-kubernetes-operator/charts --force-update
helm upgrade sample-weblogic-operator \
  weblogic-operator/weblogic-operator \
  --reuse-values \
  --set image=ghcr.io/oracle/weblogic-kubernetes-operator:4.1.8
 \
  --namespace sample-weblogic-operator-ns \
  --wait


Delete Operator:

helm uninstall sample-weblogic-operator -n sample-weblogic-operator-ns

kubectl delete customresourcedefinition domains.weblogic.oracle
kubectl delete customresourcedefinition clusters.weblogic.oracle



=====

https://oracle.github.io/weblogic-kubernetes-operator/managing-operators/troubleshooting/#ensure-the-operator-crds-are-installed

=====

Operator Source code:

git clone https://github.com/oracle/weblogic-kubernetes-operator.git

Auxilary image:

https://oracle.github.io/weblogic-kubernetes-operator/samples/domains/model-in-image/initial/


https://oracle.github.io/weblogic-kubernetes-operator/managing-domains/choosing-a-model/


--follow

