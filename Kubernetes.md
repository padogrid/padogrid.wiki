**[◀️ PadoGrid-Pods](Padogrid-Pods) :link: [Docker ▶️](Docker)**

---

In addition to PadoGrid Vagrant VM pods described in the previous section, PadoGrid also includes Kubernetes support for running data grids in containers on **minikube**, **GKE**, **minishift**, **CRC**, and **OpenShift**. Instead of using Helm charts, PadoGrid provides *kustomization* support for dynamically patching and customizing your Kubernetes environment. It includes configuration files for deploying a data grid cluster, custom metrics API, Prometheus adapter, and HPA (Horizontal Pod Autoscaler).

- [Go To Geode Kubernetes](Geode-Kubernetes)

- [Go To Hazelcast Kubernetes](Hazelcast-Kubernetes)

PadoGrid maintains containers at **docker.io**. The PadoGrid container stores workspaces in the `/opt/padogrid/workspaces` directory, which you can mount to a persistent volume as needed.

## 1. Running PadoGrid in Kubernetes

### 1.1. Run PadoGrid

You can run PadoGrid in Kubernetes using one of the following options.

1. Using `padogrid.yaml`:

```bash
kubectl apply -f https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/k8s/padogrid.yaml
```

2. Using container image:

```bash
# kubctl
kubectl run padogrid --image=docker.io/padogrid/padogrid
```

### 1.2. Login to PadoGrid

You can login to PadoGrid using one of the following options.

1. To login to PadoGrid via JupyerLab:

```bash
kubectl port-forward svc/padogrid 8888:8888
```

- JupyterLab URL: <http://localhost:8888>
- Password: padogrid

2. To login directly to the PadoGrid pod:

```bash
# kubctl
kubectl exec -it padogrid -- bash
```

### 1.3. Delete PadoGrid

You can delete PadoGrid using one of the following options.

1. To delete the PadoGrid deployment via `padogrid.yaml`:

```bash
kubectl apply -f https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/k8s/padogrid.yaml
```

2. To delete the PadoGrid pod:

```bash
# kubctl
kubectl delete pod paodgrid
```

## 2. Running PadoGrid in OpenShift

PadoGrid runs as a non-root user (padogrid/1001). To run a non-root user container in OpenShift, we need to add the project's `default` user to the `nonroot` SSC (Security Context Constraints).

```bash
# Create project
oc new-project padogrid

# Add the nonroot SCC to the 'default' user in the 'padogrid' project
oc adm policy add-scc-to-user nonroot system:serviceaccount:padogrid:default
```

### 2.1. Run PadoGrid

You can run PadoGrid in OpenShift using one of the following options.

1. Using `padogrid.yaml`:

```bash
oc apply -f https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/k8s/padogrid.yaml
```

2. Using container image:

```bash
# oc
oc run padogrid --image=docker.io/padogrid/padogrid
```

### 2.2. Login to PadoGrid

You can login to PadoGrid using one of the following options.

1. To login to PadoGrid via JupyerLab:

```bash
oc expose svc padogrid --port 8888
```

View the exposed route:

```bash
oc get route
```

Output:

```console
NAME       HOST/PORT                            PATH   SERVICES   PORT   TERMINATION   WILDCARD
padogrid   padogrid-padogrid.apps-crc.testing          padogrid   8888                 None
```

The `HOST/PORT` column shows the JupyterLab address.

- JupyterLab URL: <http://padogrid-padogrid.apps-crc.testing>
- Password: padogrid

2. To login directly to the PadoGrid pod:

```bash
oc get pods
```

Output:

```console
NAME                        READY   STATUS    RESTARTS   AGE
padogrid-556797b799-57cg4   1/1     Running   0          4m4s
```

Login:

```bash
# Login to padogrid pod
oc exec -it padogrid-556797b799-57cg4 -- bash
```

### 2.3. Delete PadoGrid

You can delete PadoGrid using one of the following options.

1. To delete the PadoGrid deployment via `padogrid.yaml`:

```bash
kubectl apply -f https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/k8s/padogrid.yaml
```

2. To delete the PadoGrid pod:

```bash
# kubctl
kubectl delete pod paodgrid

# oc
oc delete pod padogrid
```

## 3. Deploying PadoGrid in OpenShift

PadoGrid runs using the fixed user, **padogrid**. If you deploy PadoGrid using `oc new-app`, then you would need to create a service account to allow the container to use the fixed userid as shown in the example below. 

1. Deploy Padogrid:

```bash
oc new-app padogrid/padogrid
oc get deployment
```

**Output:**

```console
NAME       READY   UP-TO-DATE   AVAILABLE   AGE
padogrid   1/1     1            1           36m
```

2. Add a service account:

```bash
# Create a new service account:
oc create serviceaccount myserviceaccount

# Modify the deployment configuration for the application to use the new service account.
oc patch deployment/padogrid --patch \
   '{"spec":{"template":{"spec":{"serviceAccountName": "myserviceaccount"}}}}'

# Add the myserviceacount service account to the anyuid SCC to run using
#    a fixed userid in the container.
oc adm policy add-scc-to-user anyuid -z myserviceaccount
```

3. Redeploy PadoGrid:

```bash
oc rollout restart deployment/padogrid
oc get pods
```

**Output:**

```console
NAME                        READY   STATUS    RESTARTS   AGE
padogrid-766755f547-cl24k   1/1     Running   0          29m
```

4. With the service account added, when you login to the PadoGrid pod, your userid will be **padogrid**.

```bash
oc exec -it padogrid-766755f547-cl24k -- bash

# From the padogrid pod:
whami
```

**Output:**

```console
padogrid
```

## 4. Ingesting Data

If you have a Hazelcast cluster running in the same namespace (project) as PadoGrid, then you can run the `perf_test` app as follows.

```bash
export NAMESPACE=<Kubernetes namespace/project>
export HAZELCAST_SERVICE=<Hazelcast Kubernetes service>
# Default cluster name is "dev".
export HAZELCAST_CLUSTER_NAME=<cluster name>
create_app
cd_app perf_test; cd bin_sh
./test_ingestion -run
```


---

**[◀️ PadoGrid-Pods](Padogrid-Pods) :link: [Docker ▶️](Docker)**
