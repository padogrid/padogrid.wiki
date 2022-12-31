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

Starting PadoGrid 0.9.22, JupyterLab is now a part of PadoGrid Docker images. The PadoGrid container exposes port `8888` with a self-signed certificate, allowing end users to access PadoGrid workspaces from their browsers.

To Use JupyterLab, start the PadoGrid container as follows. 

```bash
# docker
docker run --name padogrid -d --rm -p 8888:8888 padogrid/padogrid

# podman
podman run --name padogrid -d --rm -p 8888:8888 padogrid/padogrid
```

- PadoGrid URL: https://0.0.0.0:8888/lab/workspaces/myrwe
- Password: `padogrid`

---

**[◀️  Kubernetes](Kubernetes) :link: [Apps ▶️](Apps)**
