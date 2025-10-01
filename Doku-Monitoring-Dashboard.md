# Doku Monitoring Dashboard 

[Doku](https://github.com/amerkurev/doku) is running at http://aichemy-nmr.ch.ic.ac.uk:9090/. It can be used to monitor disk usage of Docker volumes and bind mounts.

<img width="1278" height="600" alt="image" src="https://github.com/user-attachments/assets/5ea44310-46d4-4d8d-bca7-fbe4e7f31280" />


<img width="1278" height="450" alt="image" src="https://github.com/user-attachments/assets/6cf55d43-1f3f-4526-a361-63a800ad13be" />


The docker-compose.yaml file is on the server at /doku-dashboard/. 

Example docker-compose.yaml:

```docker
version: '3.8'

services:
  doku:
    image: amerkurev/doku
    container_name: doku
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /:/hostroot:ro
```