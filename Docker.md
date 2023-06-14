**[◀️  Kubernetes](Kubernetes) :link: [Apps ▶️](Apps)**

---

With PadoGrid's built-in support for Docker, you can create and launch a Docker cluster on the fly. The following example creates a docker cluster with three (3) data grid servers (members) and launches them using Docker Compose.

```console
create_docker -cluster mydocker -count 3
cd_docker mydocker
docker-compose up
```

- [Geode Docker Compose](Geode-Docker-Compose)
- [Hazelcast Docker Compose](Hazelcast-Docker-Compose)
- [SnappyData Docker Compose](SnappyData-Docker-Compose)


## Running PadoGrid using Docker and Podman

PadoGrid Docker images are available at the following link in Docker Hub:

- https://hub.docker.com/repository/docker/padogrid/padogrid

You can run it using `docker` or `podman` as folllows.

```bash
# docker
docker run -it --rm padogrid/padogrid bash

# podman
podman run -it --rm padogrid/padogrid bash
```

PadoGrid creates workspaces in the container's `/opt/padogrid/workspaces`. If you want to keep your workspaces contents, then you can create a volumen as follows.

```bash
# docker
docker run -it --rm --mount type=volume,source=padogrid,target=/opt/padogrid/workspaces padogrid/padogrid bash

# podman
docker run -it --rm --mount type=volume,source=padogrid,target=/opt/padogrid/workspaces padogrid/padogrid bash
```

Starting PadoGrid 0.9.22, JupyterLab is a part of PadoGrid Docker images. The PadoGrid container exposes port `8888`, allowing end users to access PadoGrid workspaces from their browsers.

To Use JupyterLab, start the PadoGrid container as follows. 

```bash
# docker
docker run --name padogrid -d --rm -p 8888:8888 padogrid/padogrid
docker run --name padogrid -d --rm --mount type=volume,source=padogrid,target=/opt/padogrid/workspaces -p 8888:8888 padogrid/padogrid

# podman
podman run --name padogrid -d --rm -p 8888:8888 padogrid/padogrid
podman run --name padogrid -d --rm --mount type=volume,source=padogrid,target=/opt/padogrid/workspaces -p 8888:8888 padogrid/padogrid
```

- PadoGrid URL: http://0.0.0.0:8888
- Password: `padogrid`

To start the PadoGrid container with HTTPS enabled:

```bash
# docker
docker run --name padogrid -d --rm -p 8888:8888 -e PADOGRID_HTTPS_ENABLED=true padogrid/padogrid
docker run --name padogrid -d --rm --mount type=volume,source=padogrid,target=/opt/padogrid/workspaces -p 8888:8888 -e PADOGRID_HTTPS_ENABLED=true padogrid/padogrid

# podman
podman run --name padogrid -d --rm -p 8888:8888 -e PADOGRID_HTTPS_ENABLED=true padogrid/padogrid
podman run --name padogrid -d --rm --mount type=volume,source=padogrid,target=/opt/padogrid/workspaces -p 8888:8888 -e PADOGRID_HTTPS_ENABLED=true padogrid/padogrid
```

- PadoGrid URL: https://0.0.0.0:8888
- Password: `padogrid`

To create a workspaces volume and expose JupyterLab, Hazelcast, Prometheus, and Grafana ports:

```bash
# docker
docker run --name padogrid -h padogrid -d --rm \
   --mount type=volume,source=padogrid,target=/opt/padogrid/workspaces \
   -p 8888:8888 -p 5701:5701 -p 5702:5702 -p 5703:5703 -p 8080:8080 \
   -p 9401:9401 -p 9402:9402 -p 9403:9403 -p 3000:3000 -p 9090:9090 \
   -e PADOGRID_HTTPS_ENABLED=true padogrid/padogrid

# podman
podman run --name padogrid -h padogrid -d --rm \
   --mount type=volume,source=padogrid,target=/opt/padogrid/workspaces \
   -p 8888:8888 -p 5701:5701 -p 5702:5702 -p 5703:5703 -p 8080:8080 \
   -p 9401:9401 -p 9402:9402 -p 9403:9403 -p 3000:3000 -p 9090:9090 \
   -e PADOGRID_HTTPS_ENABLED=true padogrid/padogrid
```

| Port | For                         |
| ---- | --------------------------- |
| 3000 | Grafana                     |
| 5701 | Hazelcast Member 1          |
| 5702 | Hazelcast Member 2          |
| 5703 | Hazelcast Member 3          |
| 8080 | Hazelcast Management Center |
| 8888 | JupyterLab                  |
| 9090 | Prometheus                  |
| 9401 | Hazelcast Member 1 Debug    |
| 9402 | Hazelcast Member 2 Debug    |
| 9403 | Hazelcast Member 3 Debug    |

For a complete list of port numbers, see [Default Port Numbers](Default-Port-Numbers) .

---

**[◀️  Kubernetes](Kubernetes) :link: [Apps ▶️](Apps)**
