Kubernetes manages a cluster of Linux instances/machines. One each node k8s(Kubernetes) runs a number of Pods. In each Pods can have a number of containers.

Pod is the minimum management unit.

All containers inside one Pod shares the same network namespace, which means they have same network interface and can connect to each other by using _localhost_ .



Questions

1. How Kubernetes networking works?

  - Networking model - Overlay Network

