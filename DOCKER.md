### remove all stopped containers
```
docker container prune
```

### setting an alternative location for docker persistent data:

edit the file /etc/docker/daemon.json
exiting non is via CTRL+x , y and then hitting ENTER
```
sudo systemctl stop docker
sudo nano /etc/docker/daemon.json

{
    "runtimes": {
     "data-root": "/media/nvidia/docker_data",
     "nvidia": {
            "args": [],
            "path": "nvidia-container-runtime"
        }
    }
}
sudo systemctl restart docker
sudo systemctl status docker
```

restart docker
```
sudo systemctl restart docker
```

verify the config is active
```
docker info | grep "Docker Root Dir"
```
```
dockerd --data-root=/media/nvidia/workspace/docker_data
```