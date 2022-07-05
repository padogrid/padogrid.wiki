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

---

**[◀️  Kubernetes](Kubernetes) :link: [Apps ▶️](Apps)**
