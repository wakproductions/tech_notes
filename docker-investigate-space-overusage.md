Yes—**buildup** from old Docker images, stopped containers, build cache, or host-side container logs could cause this, even if your application does not retain logs between deploys. Docker does not automatically remove every unused object, and its default `json-file` logging driver has no rotation unless configured. [docs.docker](https://docs.docker.com/engine/manage-resources/pruning/)

Your output does not yet identify the main culprit. I would inspect the disk before running broad cleanup commands.

## What your output tells us

Your root filesystem is full: `/dev/nvme0n1p1` has 0 available space. The useful places to investigate are:

| Location | Reported size | What to investigate |
|---|---:|---|
| `/var/lib` | 5.1 GB | Docker storage, along with other system/application data |
| `/var/deploy` | 3.1 GB | Old release directories, archives, dependencies, or repository data |
| `/var/log` | 1.5 GB | Host logs and system journal |
| `/home` | 2.7 GB | Downloads, caches, old application files |
| `/snap` | 13 GB | Mounted Snap filesystems—do not assume this represents 13 GB of additional root-disk usage |

Your original `du` command also ran without `sudo` and suppressed permission errors, so it may have missed important files. And unlike `df`, it traversed mounted filesystems, which can make its total misleading. `du` measures files it traverses; `df` reports filesystem allocation. [unix.stackexchange](https://unix.stackexchange.com/questions/17510/du-sh-reports-different-used-size-than-df-h)

## 1. Get an accurate breakdown

Start with these read-only commands:

```bash
# Stay on the root filesystem and include root-owned files.
sudo du -xhd1 / | sort -h

# Drill into the likely locations.
sudo du -xhd1 /var/lib /var/deploy /var/log /home | sort -h

# See Docker's storage location and object usage.
sudo docker info --format 'Docker root: {{.DockerRootDir}}'
sudo docker system df -v

# Include stopped containers, not just the running app.
sudo docker ps -a --size
```

The `-x` option prevents `du` from descending into other filesystems. In particular, it avoids counting mounted Snap contents as though they were ordinary directories on your root filesystem.

For `/var/deploy`, inspect rather than deleting it wholesale:

```bash
sudo du -xhd2 /var/deploy | sort -h | tail -30
```

The deployment script would be useful here: does it retain old releases, download image archives, or leave a new directory after each deploy?

## 2. Clean up Docker selectively

If Docker reports reclaimable space, start with the least broad cleanup:

```bash
sudo docker image prune
```

This removes dangling images—untagged images not referenced by any container. It prompts before removing anything. [docs.docker](https://docs.docker.com/engine/manage-resources/pruning/)

If that is insufficient, inspect your image list, then consider:

```bash
sudo docker image ls
sudo docker image prune -a
```

The `-a` version removes all images not referenced by an existing container, including tagged images you might want for rollback. It does not remove images referenced by running or stopped containers. Expect to pull removed images again if needed. [docs.docker](https://docs.docker.com/engine/manage-resources/pruning/)

Other targeted options are:

```bash
# Removes stopped containers: inspect docker ps -a first.
sudo docker container prune

# Removes unused build cache, useful if builds happen on this server.
sudo docker builder prune
```

Stopped containers can hold data in their writable layers, so inspect them before pruning. Docker also offers `docker system prune`, but it combines several cleanup categories; targeted commands make it clearer what you are removing. [docs.docker](https://docs.docker.com/engine/manage-resources/pruning/)

Do not start with `docker system prune -a --volumes`, and do not manually delete files under Docker’s storage directory. Volumes may hold application or database data even when you believe the server is stateless.

## 3. Check logs independently of application persistence

“Logs are not persisted between deploys” does not necessarily mean Docker is not writing logs to the host. Docker can capture the application’s standard output and standard error in host-side log files. With the default `json-file` configuration, those files can grow without a size limit. [docs.docker](https://docs.docker.com/engine/logging/configure/)

Inspect each container’s actual configuration:

```bash
sudo docker ps -aq | while read -r id; do
  sudo docker inspect \
    --format '{{.Name}} logging={{json .HostConfig.LogConfig}} path={{.LogPath}}' \
    "$id"
done
```

For future containers, add log rotation. For example, in your Compose service:

```yaml
services:
  app:
    # Keep your existing image and other settings.
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

This configures up to three log files of approximately 10 MB each per container. Recreate the container to apply the change; existing containers do not automatically pick up new logging defaults. Docker also recommends the `local` driver for general use because it rotates logs by default. [docs.docker](https://docs.docker.com/engine/logging/configure/)

Your `/var/log` usage is separate and also worth inspecting:

```bash
sudo du -xhd1 /var/log | sort -h
sudo journalctl --disk-usage
```

## 4. Prevent the next failed deploy

Once you identify the growth source:

- Add a deliberate image-retention policy to deployment maintenance, preserving whatever rollback images you need. Docker’s prune commands support age filters, but an image’s age is not the same as the last time you deployed it. [docs.docker](https://docs.docker.com/engine/manage-resources/pruning/)
- Configure container log rotation rather than relying on deployments to clear logs. [docs.docker](https://docs.docker.com/engine/logging/configure/)
- Remove old deployment artifacts only after identifying the current release and any rollback requirements.
- Keep enough free space for the next image pull, rather than cleaning only enough to make the current error disappear.

The most informative next results are `sudo docker system df -v` and the root-only `sudo du -xhd1 / | sort -h`. Your current numbers suggest investigating both Docker storage and `/var/deploy`; they do not justify blaming Docker alone.



**No.** If your `deploy` user can run Docker without `sudo`, you can use that user’s crontab. Cron runs those jobs as the crontab’s owner, so root’s crontab is unnecessary. [docs.docker](https://docs.docker.com/engine/install/ubuntu/)

While logged in as `deploy`, run:

```bash
crontab -e
```

Add the same entry:

```cron
0 3 * * * /usr/bin/docker container prune -f && /usr/bin/docker image prune -af
```

Or, from your `ubuntu` account, edit the deploy user’s crontab directly:

```bash
sudo crontab -u deploy -e
```

That still schedules the job as `deploy`, not root. [serverfault](https://serverfault.com/questions/352835/crontab-running-as-a-specific-user)

Keep the absolute Docker path—confirm it with `command -v docker`—because cron’s environment can differ from your interactive shell. If your Docker access relies on shell-defined variables such as `DOCKER_HOST`, rather than normal Docker socket permissions, those must also be configured for the cron job. [stackoverflow](https://stackoverflow.com/questions/10129381/crontab-path-and-user)