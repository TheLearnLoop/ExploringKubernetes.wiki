CrashLoopBackOff as the name suggests, means that there is some issue with the pod and it keeps crashing again and again like in a loop!

In other words, a pod fails to start due to an underlying container failure. Kubernetes tried to restart it multiple times but the pod crashed repeatedly.

The delay between restarts is exponential (10s, 20s, 40s ....) and is capped for 5min.

Now, this can be because of several reasons :
- a resource exhaustion like low memory or CPU overload etc..
- possible locking issue / port conflict / missing files / 3rd party service failures
- missing dependencies 
- Liveness probe failure 
- App deployed is taking a long time to become ACTIVE and maybe the Livenes period seconds or timeoutseconds is too small. 
etc...

Troubleshooting:
kubectl describe pod <name>
kubectl logs <pod> --previous --tail 10           // last 10 lines
kubectl logs -f deploy/ -n                        // to get deployment logs
kubectl get events                                // Get all events your cluster is generating at this time
tail -f /var/log/kube-apiserver.log.              // API server logs
API server logs: /var/log/kube-apiserver.log
Controller logs: /var/log/kube-controller-manager.log
Scheduler Logs: /var/log/kube-scheduler.log
kubectl logs podname -n namespace
kubectl logs podname -n namespace -c container_name
Kubectl logs podname -n namespace –all-containers=true
kubectl logs -l name=myLabel
With this kubectl command, you can view all the logs for pods with the label “name=myLabel.”

The following command shows the most recent 100 lines of logs from a given pod:

kubectl logs podname -n namespace - -tail=100

The kubectl logs command below will start following the log stream:

kubectl logs podname -n namespace -f

You can use a kubectl logs command to print the timestamp of each log line to know exactly at what time the log was printed:

kubectl logs —-timestamps=true -l app_name=nginx

Most of the time when there’s a problem, your container may restart due to a failed health check or OOM. This is when having logs of the previous containers helps a lot. Kubectl lets you do this:

kubectl logs podname -n namespace -p
It will show logs of the last container instance of the pod. Note, you have to specify the name of the container in case you have multiple containers in the pod.

kubectl logs podname -n namespace –since=1h
This kubectl logs command will show all the logs from the last hour:

kubectl logs pod_name –since-time=2022-04-30T10:00:00Z

This shows the logs from the time specified. So if you want to take a look at the logs from an exact timestamp, you can use this option.

kubectl describe pod podname


So, to describe a particular node and see the events related to that node use:

kubectl describe node node_name

Find kubelet logs at:

/var/log/kubelet.log
Use the Linux tail utility to look at them. Meanwhile, kube-proxy logs can be found at:

/var/log/kube-proxy.log



There can be multiple components you want to look at to debug deployments. First, you have to look at all the pod logs in the deployment, which we discussed before; then, apart from these, there are events of the different components of Kubernetes, which are involved during any deployment.

These components include the deployment controller, replicaset controller, and the corresponding pod. To look at these, use the describe command:

kubectl describe deployment deployment_name
kubectl describe replicaset replicaset_name
kubectl describe pod
The output will show you the status and events that the deployment produced in the last section. When you make any change in deployment, you’ll see there’s a new replicaset created. It increases the pods one by one while the old replicaset decreases the pods one by one. This is how the deployment is usually rolled out.

If you want to look at all the logs for a specific deployment, use the command:

kubectl logs deployment/deployment_name





