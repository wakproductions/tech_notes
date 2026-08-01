## [Install docker-compose on Linux](https://docs.docker.com/compose/install/)

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.23.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose
```
## How to exit `docker attach` without shutting down container

`Ctrl+P + Ctrl+Q`


## Clean up temporary shit
in particular the `/var/lib/docker/overlay2` folder

```
docker rm $(docker ps -a -q)
docker image prune --all
docker system prune -a

sudo du -h -d1 /var/lib/docker
4.0K    /var/lib/docker/tmp
14M     /var/lib/docker/buildkit
4.0K    /var/lib/docker/runtimes
16K     /var/lib/docker/plugins
95M     /var/lib/docker/volumes
9.9M    /var/lib/docker/image
12G     /var/lib/docker/overlay2
4.0K    /var/lib/docker/trust
4.0K    /var/lib/docker/swarm
25M     /var/lib/docker/containers
112K    /var/lib/docker/network
12G     /var/lib/docker
```


## Docker Volumes Locations

Linux:
```/var/lib/docker/volumes/```

Mac:
```~/Library/Containers/com.docker.docker/Data/vms/0/Docker.raw```

WSL:
```//$wsl//docker-desktop-data/version-pack-data/docker/volumes/```
```\\wsl.localhost\docker-desktop-data\data\docker\volumes```

https://stackoverflow.com/questions/19234831/where-are-docker-images-stored-on-the-host-machine/37642236#37642236


## See why a container failed                    

```docker logs --tail=50 <container id>```


## Reduce Docker VM Size in Windows WSL

`Optimize-VHD -Path C:\Users\winston.kotzan\AppData\Local\Docker\wsl\data\ext4.vhdx -Mode Full`


Path to Docker volume is `%LOCALAPPDATA%\Docker\wsl\data\ext4.vhdx`
Path to Docker volume is `C:\Users\winston.kotzan\AppData\Local\Docker\wsl\data`


https://dev.to/marzelin/how-to-reduce-size-of-docker-data-volume-in-docker-desktop-for-windows-v2-5d38


## Networking problem of 3/3/21

Docker suddenly couldn't connect to the database on the host machine anymore. It seems that the IP address 
of 192.168.1.185 that I using to access the host machine had changed within the Docker network. Found the new ip address
by going into the container and running:
```
# ip route
default via 192.168.0.1 dev eth0
192.168.0.0/20 dev eth0 proto kernel scope link src 192.168.0.3
```

# Docker volume size limit on WSL

`–storage-driver=devicemapper --storage-opt dm.basesize=20G`

https://forums.docker.com/t/increase-container-volume-disk-size/1652/12
https://docs.docker.com/engine/reference/commandline/dockerd/#storage-driver-options


Original Settings (Docker Desktop 4.16.3, Engine: Docker version 20.10.22, build 3a2c30b):

`C:\Users\Winston Kotzan\.docker\daemon.json`


```
{
  "builder": {
    "gc": {
      "defaultKeepStorage": "20GB",
      "enabled": true
    }
  },
  "experimental": false,
  "features": {
    "buildkit": true
  }
}
```

New Settings:
```
{
  "builder": {
    "gc": {
      "defaultKeepStorage": "20GB",
      "enabled": true
    }
  },
  "experimental": false,
  "features": {
    "buildkit": true
  },
  "storage-opt": [
    "size=50GB"
  ]
}
```


# Tagging and pushing to registry/ECR - using no-expiration keys


### Create tags for Docker repo

```
docker tag moser-inc/ai-chatbot-rails:latest aichatbotregistry.azurecr.io/moser-inc/ai-chatbot-rails:latest
docker tag moser-inc/ai-chatbot-rails:latest aichatbotregistry.azurecr.io/moser-inc/ai-chatbot-rails:v0.0.<datetimestamp>

docker push aichatbotregistry.azurecr.io/moser-inc/ai-chatbot-rails:latest
docker push aichatbotregistry.azurecr.io/moser-inc/ai-chatbot-rails:v.0.0.2
```

### Pull the Docker repo

```
docker pull aichatbotregistry.azurecr.io/moser-inc/ai-chatbot-rails:latest
```

### Run it

```
docker compose up
```


# Tagging and pushing to registry/ECR using rotating key

`aws ecr get-login-password --region [AWS_REGION] --profile [AWS_PROFILE] | docker login --username AWS --password-stdin [AWS_ACCOUNT_ID].dkr.ecr.[AWS_REGION].amazonaws.com`
`aws ecr get-login-password --region [FALCON_AWS_REGION] --profile [FALCON_AWS_PROFILE] | docker login --username AWS --password-stdin [FALCON_AWS_ACCOUNT_ID].dkr.ecr.[FALCON_AWS_REGION].amazonaws.com`


# Health checks on failing containers

```
docker inspect --format='{{json .State.Health}}' app_docker-frontend-1
{"Status":"unhealthy","FailingStreak":54,"Log":[{"Start":"2026-07-21T21:30:23.23383031Z","End":"2026-07-21T21:30:23.295447565Z","ExitCode":1,"Output":"wget: can't connect to remote host: Connection refused\n"},{"Start":"2026-07-21T21:30:38.29664358Z","End":"2026-07-21T21:30:38.348626452Z","ExitCode":1,"Output":"wget: can't connect to remote host: Connection refused\n"},{"Start":"2026-07-21T21:30:53.350087451Z","End":"2026-07-21T21:30:53.418184496Z","ExitCode":1,"Output":"wget: can't connect to remote host: Connection refused\n"},{"Start":"2026-07-21T21:31:08.421369204Z","End":"2026-07-21T21:31:08.491705126Z","ExitCode":1,"Output":"wget: can't connect to remote host: Connection refused\n"},{"Start":"2026-07-21T21:31:23.493161907Z","End":"2026-07-21T21:31:23.559414903Z","ExitCode":1,"Output":"wget: can't connect to remote host: Connection refused\n"}]}
```



# Docker log searching

To page back through Docker logs for historical activity, you can use built-in Docker CLI flags to filter by date or scroll page-by-page using Linux text utilities.
## Method 1: Filter by Time (Most Efficient)
Instead of scrolling through millions of lines, use the --since and --until flags. Docker parses timestamps automatically. [1]

* Find activity from exactly 3 days ago:
  docker logs --since 72h <container_id>
* Find activity between two specific dates:
  docker logs --since "2026-07-10" --until "2026-07-12" <container_id>
* Combine time filtering with keyword search (e.g., looking for "Error"):
  docker logs --since "2026-07-01" <container_id> | grep -i "error" [2, 3]

## Method 2: Page Through Logs Interactively
To read through logs at your own pace like a book, pipe the output into less. This prevents your terminal from freezing and lets you scroll up and down.
docker logs <container_id> 2>&1 | less [4]
Key commands inside less:

* Spacebar: Page down
* b: Page up
* g: Go to the very beginning of the logs
* G: Go to the very end of the logs
* /keyword: Search forward for a specific term (press n to find the next match)

Note: The 2>&1 is critical because it merges standard error (stderr) into standard output (stdout), ensuring you see all errors while paging. [5, 6]
## The "Months Ago" Catch: Did Your Logs Survive?
If you are looking for activity from months ago, whether you can find it depends completely on your log rotation policy:

* If you configured max-file: Docker only keeps the number of files you specified. Older logs are permanently deleted to save disk space.
* If you didn't configure log rotation: The data is likely still there in the massive raw JSON file on your host, but running docker logs on a multi-gigabyte file might temporarily freeze your terminal or crash your SSH session. In this scenario, parse the raw file directly via the host:
  sudo grep "2026-05" /var/lib/docker/containers/<id>/<id>-json.log | less [7, 8]

------------------------------
If you find that your logs are missing due to rotation, let me know if you want to:

* Set up an open-source tool like Grafana Loki or Logstash to store logs indefinitely outside the container.
* Learn how to write logs to a compressed, persistent archive directory on your host before Docker deletes them.


[1] [https://www.howtogeek.com](https://www.howtogeek.com/devops/how-to-monitor-docker-container-logs/)
[2] [https://techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/appsonazureblog/a-better-way-to-view-logs-in-kudu-for-azure-app-service-on-linux/4530934)
[3] [https://openobserve.ai](https://openobserve.ai/blog/log-searching-and-filtering/)
[4] [https://betterstack.com](https://betterstack.com/community/guides/logging/docker-logs/)
[5] [https://signoz.io](https://signoz.io/guides/docker-logs-grep/)
[6] [https://last9.io](https://last9.io/blog/crontab-logs/)
[7] [https://dev.to](https://dev.to/tejastn10/managing-docker-logs-and-preventing-log-overflows-on-servers-2o3p)
[8] [https://www.docker.com](https://www.docker.com/blog/capturing-logs-in-docker-desktop/)
