# Debug Operations in Kubernetes

## Overview

Kubernetes provides a set of `kubectl` commands that help you debug workloads running in a cluster. `kubectl` is the Command Line Interface (CLI) you use to interact with Kubernetes. It communicates with the Kubernetes Application Programming Interface (API) server to inspect resources, retrieve logs, and execute commands in containers.

These commands work the same way regardless of where you host your cluster.

## Commands

### `kubectl get pods`: 

Lists all pods in a namespace along with their current status.

Example: `Running`, `Pending`, or `CrashLoopBackOff`

```
kubectl get pods --namespace <namespace>
```

__Command Output__


|NAME |READY |STATUS |RESTARTS |AGE|
|--|--|--|--|-----|
|web-app-6d4b7f9c8-2xk9p    |    1/1    |    Running    |    0    |    4m 12s|
|web-app-6d4b7f9c8-9jz3q    |    1/1    |    Running    |    0    |    4m 12s|

>NOTE: If you don't provide the `--namespace` flag, the command defaults to the `default` namespace. Specify the correct namespace if the pod resides elsewhere.

### `kubectl logs`:

Retrieves the logs of a specific pod or a specific container within a pod.
```
kubectl logs <pod-name> --namespace <namespace>
```
### `kubectl exec`:

Executes a command inside a running container. You commonly use this to open an interactive shell.
```
kubectl exec -it <pod-name> --namespace <namespace> -- /bin/sh
```
### `kubectl debug`:

Creates an ephemeral or cloned copy of a pod for debugging. Use this when the original container terminates on error and you can't get standard `exec` access.
```
kubectl debug <pod-name> --namespace <namespace> -it --copy-to=<debug-pod-name> --container=<container-name>
```

## Recommended Debug Workflow
1. __`kubectl get pods`__ &mdash; Confirm the pod exists and check its status.
2. __`kubectl logs`__ &mdash; Review the logs for errors or abnormal behavior.
3. __`kubectl exec`__ &mdash; Access the container directly to inspect files, processes or configurations.
4. __`kubectl debug`__ &mdash; Use this when the container terminates too quickly for `exec` to be useful.

## References
- [What is Kubernetes](https://kubernetes.io/docs/concepts/overview/)
- [kubectl commands](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-strong-getting-started-strong-)
