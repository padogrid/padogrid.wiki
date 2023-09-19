**[◀️ Platform: Host OS](Platform-Host-OS) :link: [Platform: Kubernetes ▶️](Platform-Kubernetes)**

---

Bundles with the Docker tag ![Docker](images/padogrid-docker.drawio.svg) can be installed and run in the PadoGrid container. This section provides instructions for starting and running the PadoGrid container.

## Starting PadoGrid Container

```bash
# Docker
docker run --name padogrid --hostname padogrid -d -p 8888:8888 padogrid/padogrid

# Podman
podman run --name padogrid --hostname padogrid -d -p 8888:8888 padogrid/padogrid
```

Depending on the bundle, additional port numbers may need to be exposed. Please see the bundle instructions for details.

Once the container is started, from the browser, login to JupyerLab as follows.

- JupyterLab URL: <http://localhost:8888/lab/workspaces/myrwe>
- Password: `padogrid`

You can also login to the container as follows.

```bash
# Docker
docker exec -it padogrid /bin/bash

# Podman
podman exec -it padogrid /bin/bash
```

## Running GUI Apps from Container

For bundles that are equipped with GUI apps, you can use X11 to display them on your host OS.

**X11 PadoGrid Docker Image:** 0.9.28+

*The PadoGrid container image versions previous to 0.9.28 do not include X11 client packages and hence, you must install them manually.*

### 1. From host OS

First, install and run an X11 server on you host OS following the link that applies to your OS.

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

Start PadoGrid pod.

#### Docker Kubernetes and Minikube:

```bash
kubectl run padogrid --image=docker.io/padogrid/padogrid
kubectl exec -it padogrid -- bash
```

#### CRC: Starting PadoGrid in CRC may require a service account.

```bash
# Create a service account with 'anyuid' for starting PadoGrid pods
oc create serviceaccount myserviceaccount
oc adm policy add-scc-to-user anyuid -z myserviceaccount

# Run and login to the padogrid pod
oc run padogrid --image=docker.io/padogrid/padogrid
oc exec -it padogrid -- bash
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

Stop and remove the container

```bash
# Docker
docker stop padogrid
docker rm padogrid

# Podman
podman stop padogrid
podman rm padogrid
```

---

**[◀️ Platform: Host OS](Platform-Host-OS) :link: [Platform: Kubernetes ▶️](Platform-Kubernetes)**
