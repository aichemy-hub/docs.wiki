# NOMAD Troubleshooting

## NOMAD server is not accessible

The virtual machine running the NOMAD server will reboot from time to time for automatic updates.
The Docker containers running the NOMAD server should restart automatically when this happens.

To check that the Docker containers are running, SSH into the server `ssh <your-username>@aichemy-nmr.ch.ic.ac.uk` then run:

```bash
> sudo docker container ls

CONTAINER ID   IMAGE                    COMMAND                  CREATED        STATUS         PORTS                                         NAMES
01ce7d6b1728   nomadnmr/server:v3.5.5   "/docker-entrypoint.…"   2 months ago   Up 9 seconds   0.0.0.0:80->80/tcp, [::]:80->80/tcp           nomad-server-1
ad6d58835a13   nomadnmr/api:v3.5.5      "docker-entrypoint.s…"   2 months ago   Up 9 seconds   0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp   nomad-api-1
70d466e5f2bb   mongo                    "docker-entrypoint.s…"   7 months ago   Up 9 seconds   27017/tcp                                     nomad-mongodb-1
```

If you don't see three containers as listed above (the IDs will be different) navigate to `/nomad` and restart Docker and the containers:

```bash
sudo systemctl start docker
sudo docker compose up -d
```

You can check the status of the Docker daemon by running:

```bash
sudo systemctl status docker
```

## The storage monitor page is not available 

The doku storage and container monitoring page should be available at http://aichemy-nmr.ch.ic.ac.uk:9090/site/.

If it isn't, SSH to the server with `ssh <your-username>@aichemy-nmr.ch.ic.ac.uk` then run:

```bash
sudo docker container ls
```

There should be an entry for amerkurev/doku with status "Up _n_ days". To restart the container, navigate to `/doku-dashboard/` and run

```bash
sudo docker compose down
sudo docker compose up -d
```

## Problems submitting jobs to an NMR instrument

### Check that the server can see the client on the instrument machine

- First, check that the instrument is connected to the server by going to
  the NOMAD UI at https://aichemy-nmr.ch.ic.ac.uk and looking at the instrument list.
  It should say if the instrument is connected or not. If the instrument is connected,
  this is not the issue.
- If the instrument is not connected check if the nomad client is running on the computer.
  Run `sudo systemctl status nomad-client`. If the status is "Inactive (dead)" or similar,
  try starting the service again with `sudo systemctl start nomad-client`. 

# Checking client logs

Run `journalctl -u nomad-client -e` to view the whole log of the nomad-cleint service. To pull out (grep) errors only, run  `journalctl -u nomad-client -e | grep Error`.
