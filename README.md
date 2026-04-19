# Lab 4: Deployment Strategies and Storage Troubleshooting

## Lab Summary
In this lab, we successfully deployed a stateful logging application in a Kubernetes cluster to explore storage behaviors and deployment strategies. We utilized an `emptyDir` volume to understand temporary storage lifecycles during pod and container restarts. Furthermore, we executed a Blue-Green deployment strategy to update the application from version 1 to version 2 using Kubernetes Services and label selectors, and successfully diagnosed and resolved an intentional volume mounting misconfiguration.

## Storage Behavior Explanation
Based on the tests performed during the lab:
* **When a container crashes and restarts:** The data stored in the `emptyDir` volume **persists**. The `emptyDir` volume's lifecycle is tied to the Pod itself, not the individual containers within it. Therefore, if the main process is killed and the container restarts within the same Pod, the log file remains intact.
* **When a pod is deleted and recreated:** The data is **permanently lost**. Because an `emptyDir` is created when a Pod is assigned to a node and exists only as long as that Pod is running on that node, deleting the Pod removes the `emptyDir` and all its contents. The new Pod created by the Deployment gets a completely new, empty directory.

## Blue-Green Deployment Steps
To perform the Blue-Green switch without downtime, the following steps were taken:
1. Deployed the initial version (`logger` v1) with the label `version: v1`.
2. Created a ClusterIP Service (`logger-service`) with the selector set to `version: v1` to route internal traffic to the v1 pods.
3. Deployed the new version (`logger-v2`) alongside v1, assigning it the label `version: v2`.
4. Modified the `logger-service` manifest to change the selector from `version: v1` to `version: v2`.
5. Applied the updated Service manifest. Kubernetes immediately updated the Service's endpoints to route all new traffic to the `logger-v2` pods, completing the switch.

## Troubleshooting Section
During the deployment of `logger-v2`, the pod failed to start properly.
* **What caused the `CrashLoopBackOff`:** The shell script in the container was instructed to write logs to `/log/output.txt`. However, the `emptyDir` volume was incorrectly mounted at `/var/log/app` instead of `/log`. Because the `/log` directory did not exist in the container's file system, the command failed, causing the container to repeatedly exit and enter a `CrashLoopBackOff` state.
* **How it was diagnosed:** 1. I checked the pod status using: `kubectl get pods -n staging` (which showed the `CrashLoopBackOff` status).
  2. I inspected the pod's logs using: `kubectl logs <logger-v2-pod-name> -n staging` to see the error message indicating the directory did not exist.
  3. I checked the pod's configuration and events using: `kubectl describe pod <logger-v2-pod-name> -n staging`, which revealed the mismatch between the command path and the volume `mountPath`.
* **How it was fixed:** I updated the `manifests/v2/logger-deployment.yaml` file, changing the `volumeMounts.mountPath` from `/var/log/app` back to `/log`. After reapplying the deployment (`kubectl apply -f manifests/v2/logger-deployment.yaml`), the pods started successfully.

## Commands Used
Here is the complete list of `kubectl` commands executed during this lab:

```bash
# Setup
kubectl create namespace staging

# Part 1: Initial Deployment
kubectl apply -f manifests/v1/logger-deployment.yaml

# Part 2: Testing Storage Behavior
kubectl get pods -n staging
kubectl exec -it <logger-pod-name> -n staging -- sh
# Inside pod: kill 1
# Inside pod: cat /log/output.txt
kubectl delete pod <logger-pod-name> -n staging

# Part 3 & 4: Blue-Green Deployment & Troubleshooting
kubectl apply -f manifests/service/logger-service.yaml
kubectl apply -f manifests/v2/logger-deployment.yaml
kubectl get pods -n staging
kubectl logs <logger-v2-pod-name> -n staging
kubectl describe pod <logger-v2-pod-name> -n staging

# Applying the fix and the service switch
kubectl apply -f manifests/v2/logger-deployment.yaml
kubectl apply -f manifests/service/logger-service.yaml

# Part 5: Verification
kubectl get pods -n staging
kubectl exec -it <logger-v2-pod-name> -n staging -- cat /log/output.txt
