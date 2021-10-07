**[◀️ PadoGrid-Pods](Padogrid-Pods) :link: [Docker ▶️](Docker)**

---

In addition to PadoGrid Vagrant VM pods described in the previous section, PadoGrid also includes Kubernetes support for running data grids in containers on **minikube**, **GKE**, **minishift**, **CRC**, and **OpenShift**. Instead of using Helm charts, PadoGrid provides *kustomization* support for dynamically patching and customizing your Kubernetes environment. It includes configuration files for deploying a data grid cluster, custom metrics API, Prometheus adapter, and HPA (Horizontal Pod Autoscaler).

- [Go To Geode Kubernetes](Geode-Kubernetes)

- [Go To Hazelcast Kubernetes](Hazelcast-Kubernetes)

## Running PadoGrid in Kubernetes

PadoGrid also maintains containers at **docker.io**. You can run PadoGrid in Kubernetes as shown below. The PadoGird container stores workspaces in the `/opt/padogrid/workspaces` directory, which you can mount to a persistent volume as needed.

```bash
# kubctl
kubectl run padogrid --image=docker.io/padogrid/padogrid

# oc
oc run padogrid --image=docker.io/padogrid/padogrid
```

To login to the PadoGrid pod, make sure to specify the command, `bash`, as follows.

```bash
# kubctl
kubectl exec -it padogrid -- bash

# oc
oc exec -it padogrid -- bash
```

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

To delete the PadoGrid pod:

```bash
# kubctl
kubectl delete pod paodgrid

# oc
oc delete pod padogrid
```

## Deploying PadoGrid in OpenShift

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

---

**[◀️ PadoGrid-Pods](Padogrid-Pods) :link: [Docker ▶️](Docker)**
