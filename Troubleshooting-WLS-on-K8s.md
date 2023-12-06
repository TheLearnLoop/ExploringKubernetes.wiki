1) 

Get all information related to WebLogic Domain:

kubectl get domain sample-domain1 -n sample-domain1-ns -o yaml

2) 

Get all containers in a pod:

kubectl get pod sample-domain1-managed-server1 -n sample-domain1-ns -o 'jsonpath={.spec.containers[*].name}'

3)

Login to WebLogic container in a pod:

kubectl exec -it sample-domain1-managed-server1 -n sample-domain1-ns -c weblogic-server -- /bin/bash

OR just

kubectl exec -it sample-domain1-managed-server1 -n sample-domain1-ns -- /bin/bash

output: Defaulted container "weblogic-server" out of: weblogic-server, operator-aux-container1 (init)


4)

To get all java process inside a container without using ps command :

for prc in /proc/*/cmdline; { 
    (printf "$prc "; cat -A "$prc") | sed 's/\^@/ /g;s|/proc/||;s|/cmdline||' | grep java ; echo -n; 
}

OR just use 

jps

5) 

How to get a JFR on WebLogic kubernetes operator process:

https://blogbypuneeth.medium.com/collect-java-flight-recording-jfr-in-weblogic-kubernetes-operator-p-2719fef18a6a

6) 


