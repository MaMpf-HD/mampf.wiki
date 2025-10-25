> [!warning]
> This page is outdated since we now use Dev Containers. Please refer to the respective [Setup](setup) & [Development](development) guide.

We use Docker as virtualization engine. It allows us to share the same environments across multiple PCs and to easily scale our production system (add more workers). Docker compose is used to manage our multi-container application.

## Useful commands

> [!tip]
> **You probably don't need most of the commands here. Instead run `just docker` and you're good to go.**
> <br>Also see [the installation section](https://github.com/MaMpf-HD/mampf/wiki/Installation-&-Setup#installation-of-just-command-line-runner).

```sh
docker ps  # See containers
docker volume ls  # See volumes
```

Stop and remove all containers including volumes.
```sh
docker compose down --volumes  # or -v as shorthand
```

Recreate one service (stop container, delete volume and start it again). From [here](https://stackoverflow.com/a/69422736):
```sh
docker compose rm -svf <service> && docker-compose up -d <service>
```

Volume still not removed? You might have to delete it manually as described [here](https://stackoverflow.com/a/58423521/):
```sh
docker compose rm -sf <service>
docker volume ls
docker volume rm <volume>
```

Get a shell to the running mampf container in local development:
```sh
docker exec -it $(docker ps -qf "name=development-mampf") bash
```

Repopulate the `public` volume without rebuilding any images.
```sh
docker compose rm -s nginx
docker compose rm -s mampf
docker compose rm -s webpacker
docker volume remove development_public
docker compose up -d
```

Rebuild the services `mampf` and `webpacker` which are frequently altered (compared to other services).
```sh
docker compose rm -s mampf
docker compose rm -s webpacker
docker compose build mampf webpacker
docker compose up -d
```

Remove literally everything. On Windows, you will have to use the `Clean/Purge data` button in Docker Desktop as this command will not give you the memory back immediately.
```sh
docker-compose down --rmi all -v --remove-orphans  # ⚠ dangerous
```

Copy a file from a Docker container to the host system.
```sh
docker cp <container-name>:/path/in/container.json /path/on/host
```
