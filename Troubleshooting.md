# # Troubleshooting:

//To get detailed information about Pod:

kubectl describe pod podname


//To get information about a particular node and see the events related to that node:

kubectl describe node node_name


//To get information about different components like deployments or replicasets:

kubectl describe deployment deployment_name

kubectl describe replicaset replicaset_name



***

//Get logs of a pod in default namespace:

kubectl logs podname

//Get logs of a pod in a particular namespace:

kubectl logs podname -n namespace

//Get logs of a particular container in a pod in a given namespace:

kubectl logs podname -n namespace -c container_name

//Get logs of all containers in a pod in a given namespace:

Kubectl logs podname -n namespace –all-containers=true

//Get logs of pods with the label “name=myLabel”:

kubectl logs -l name=myLabel

//Get last 10 lines:

kubectl logs <pod> --previous --tail 10           

//Get deployment logs:

kubectl logs -f deploy/ -n               

//Get recent 1000 lines 

kubectl logs podname -n namespace - -tail=1000

//Follow log stream (Similar to tail -f):

kubectl logs podname -n namespace -f

//Print timestamp of each log line:

kubectl logs podname --timestamps=true 

//Get previous logs. This is helpful when a pod went down due to OOM and was restarted:

kubectl logs podname -n namespace -p

//Get logs from last 1 hour:

kubectl logs podname -n namespace –since=1h

//Get logs after a particular time:

kubectl logs sample-domain1-admin-server -n sample-domain1-ns --since-time=2023-11-30T16:05:26.084682512Z


***

//Get all events your cluster is generating at this time:

kubectl get events                                

//Get api-server logs:

tail -f /var/log/kube-apiserver.log

//Get controller logs:

tail -f /var/log/kube-controller-manager.log

//Get scheduler logs:

tail -f /var/log/kube-scheduler.log

//Get kubelet logs:

tail -f /var/log/kubelet.log

//Get kube-proxy logs:

tail -f /var/log/kube-proxy.log
