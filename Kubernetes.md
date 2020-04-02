In addition to Vagrant pods described in the previous section, PadoGrid also includes Kubernetes support for running data grid in **minikube** and **GKE** containers. Instead of using Helm charts, PadoGrid provides *kustomization* support for easily patching and customizing your Kubernetes environment. It includes configuration files for deploying a data grid cluster, custom metrics API, Prometheus adapter, and HPA (Horizontal Pod Autoscaler).

[Go To Kubernetes](padogrid-deployment/src/main/resources/k8s/kustom)

---

**[◀️ Vagrant-Pods](Vagrant-Pods) :link: [Docker ▶️](Docker)**