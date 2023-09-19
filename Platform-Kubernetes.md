**[◀️ Platform: Docker](Platform-Docker) :link: [Integrated Tools ▶️](Integrated-Tools)**

---

Bundles with the Kubernetes tag ![Docker](images/padogrid-kubernetes.drawio.svg) can be installed and run in Kubernetes. This section provides instructions for starting and running a PadoGrid pod.

## Starting PadoGrid Pod

### Kubernetes

```bash
kubectl apply -f https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/k8s/padogrid.yaml
```

Once the pod is started, from the browser, login to JupyerLab as follows.

- JupyterLab URL: <http://localhost:8888/lab/workspaces/myrwe>
- Password: `padogrid`

You can also login directly to the PadoGrid pod as follows.

```bash
kubectl exec -it padogrid -- bash
```

### OpenShift

PadoGrid runs as a non-root user (padogrid/1001). To run a non-root user container in OpenShift, we need to add the project's `default` user to the `nonroot` SSC (Security Context Constraints).

```bash
# Create project
oc new-project padogrid

# Add the nonroot SCC to the 'default' user in the 'padogrid' project
oc adm policy add-scc-to-user nonroot system:serviceaccount:padogrid:default
```

Apply the `padogrid.yaml` maintained in the PadoGrid repo.

```bash
oc apply -f https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/k8s/padogrid.yaml
```

To login to PadoGrid via JupyerLab:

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

JupyterLab URL: <http://padogrid-padogrid.apps-crc.testing>

To login directly to the PadoGrid pod, use the PadoGrid pod name:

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

## Running GUI Apps from Container

For intern bundles that are equipped with GUI apps, you can use X11 to display them on your host OS.

**X11 PadoGrid Docker Image:** 0.9.28+

*The PadoGrid container image versions previous to 0.9.28 do not include X11 client packages and hence, you must install them manually.*

### 1. From the host OS

First, install and run an X11 server on your host OS following the link that applies to your OS.

- macOS: [XQuartz](https://www.xquartz.org/)
- Windows: [Xming](http://www.straightrunning.com/XmingNotes/), [MobaXterm](https://mobaxterm.mobatek.net/)
- Linux: Use the package manager to install X11 packages. For example, on Ubuntu, `sudo apt install xorg openbox`.

Upon completion of installing and running X11, list the display authorization entries.

```bash
xauth list
```

Output:

```console
myhost.local:0  MIT-MAGIC-COOKIE-1  2a7842352bdc123b2cf92c01bf0e822b
```

Your output may contain more than one (1) entry. We need the one with the host name that the containers can access. For Docker Kubernetes and Minikube, you can use the entry as is. However, for CRC, you need to use the host OS IP address. For our example, we can replace the host name with its IP address (192.168.1.10) as follows.

```console
192.168.1.10:0  MIT-MAGIC-COOKIE-1  2a7842352bdc123b2cf92c01bf0e822b
```

### 2. From inside the container

Copy/paste the display authorization entry to the `xauth add` command and set the `DISPLAY`  environment variable as follows.

```
touch ~/.Xauthority
xauth add 192.168.1.10:0  MIT-MAGIC-COOKIE-1  2a7842352bdc123b2cf92c01bf0e822b
export DISPLAY=192.168.1.10:0
```

To test GUI apps, install and run Hazelcast Desktop.

```bash
install_padogrid -product hazelcast-desktop
update_products -product hazelcast-desktop
install_app -product hazelcast -app desktop
cd_app desktop/bin_sh
./desktop
```

The desktop app window should display on your primary screen.

## Teardown

Docker Kubernetes and Minikube:

```bash
kubectl delete deploy padogrid
```

CRC:

```bash
oc delete deploy padogrid
oc delete serviceaccounts myserviceaccount
```

---

**[◀️ Platform: Docker](Platform-Docker) :link: [Integrated Tools ▶️](Integrated-Tools)**
