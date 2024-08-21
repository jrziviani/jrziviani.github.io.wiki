# Podman

## Create and inspect a new volume
```Shell
podman volume create pgdata
podman volume inspect pgdata
[
     {
          "Name": "pgdata",
          "Driver": "local",
          "Mountpoint": "/home/.../.local/share/containers/storage/volumes/pgdata/_data",
          ...
     }
]
```
## Create a Pod and Containers
### Creating a Pod
Exposes Pod's ports 80 and 5432 to host's 8080 and 5432 respectively
```Shell
podman pod create --name data-dev -p 5432:5432 -p 8080:80
```
### Creating containers - PostgreSQL, Latest version.
Create a container named `pgsql` in Pod `data-dev` (created above). Use `podman run --log-level=debug ...` for debugging.

PS: `:Z` modify SELinux to avoid permission errors - not sure how it can affect this case though.
```Shell
podman run --detach \
 --name pgsql \
 --pod data-dev \
 --env "POSTGRES_USER=user" --env "POSTGRES_PASSWORD=password" \
 --volume "pgdata:/var/lib/postgresql/data:Z" \
 docker.io/postgres:latest
```
### Creating containers - PGAdmin, Latest version.

```Shell
podman run --detach \
 --name pgadmin \
 --pod data-dev \
 --env 'PGADMIN_DEFAULT_EMAIL=user@mail.com' --env 'PGADMIN_DEFAULT_PASSWORD=password' \
 docker.io/dpage/pgadmin4:latest`
```

## General commands
- Get shell
```Shell
podman exec -it <container_name> bash
```
- Verify processes states
```Shell
podman ps -a
```
- Stop container
```Shell
podman stop <id or container_name>
```
- Start container
```Shell
podman start <id or container_name>
```
- List Pods installed
```Shell
podman pod list
```
- Delete Pod by id
```Shell
podman pod rm -f 65a8705161dd
```
- List images installed
```Shell
podman images
```
- Delete Pods by id
```Shell
podman rmi -f d1f28ebe2905
```