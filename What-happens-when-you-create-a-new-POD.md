What happens when you create a new POD?


![image](https://github.com/TheLearnLoop/ExploringKubernetes/assets/112457645/f71c3373-b463-483b-bb36-fc4ede623160)


1) kubectl sends a Pod createRequest to API-Server

2) API-Server saves the Pod state in etcd

3) Request is ack

4) Scheduler sees an unassigned pod and tries to find a best-fit node where it can be created.

5) api-server saves this pod state in etcd

6) kubelet which is watching api-server - now finds a podSpec with pod and node info

7) api-server sends the podSpec with information on pod and container creation to kubelet

8) kubelet contacts the container-runtime - which in turn creates the container in pod

9) kubelet informs kube-api of the successful binding of pod to node

10) api-server saves this state in etcd


11) Control managers run in loop and they watch the Desired state and Actual State - they try to achieve "Desired State = Actual State"

12) kube-proxy maintains network rules on nodes. These network rules allow network communication to your pods from network sessions inside or outside of your cluster.