# NOMAD Server Infrastructure Notes

## General Setup

Each client computer has to be running the NOMAD client, found on
https://github.com/nomad-nmr/nomad-spect-client. The NOMAD client is
responsible for getting instructions from the server and writing input files
which iconNMR then executes.

When an NMR experiment is executed, the data will be copied onto the NOMAD
server and available to users on the college network via
http://aichemy-nmr.ch.ic.ac.uk.

See https://www.nomad-nmr.uk/ for full NOMAD documentation.

## Detailed setup

The NOMAD system consists of the following core components:

* A server (https://github.com/nomad-nmr/nomad-server) running in the college cloud
  available at http://aichemy-nmr.ch.ic.ac.uk.
* A client (https://github.com/nomad-nmr/nomad-spect-client) running on each lab computer
  connected to an NMR machine.

We have additional components in place for improved system resilience in production:

* A [TIG Stack](https://github.com/alekece/tig-stack) to monitor CPU, memory and disk usage. The public dashboard is running [here](http://aichemy-nmr.ch.ic.ac.uk:3000/public-dashboards/b9a717b6fa6e439aba8bd6a383b2d10c) (note http not https).
* Cron jobs to perform daily backups to the Research Data Store ephemeral space.
* An alert set up connected to our Slack workspace, which will fire when the disk space reaches 85%. 

<img width="2925" height="700" alt="ICL NOMAD diagram" src="https://github.com/user-attachments/assets/9f25fdb4-70d4-482f-9684-b0693f72d798" />

## nomad-client service

We run the nomad client as a Linux service so it starts automatically at startup. 

In /etc/systemd/system/nomad-client.service:

```
[Unit]
Description=Nomad Spect Client task
After=network.target

[Service]
Type=simple
User=nmrsu
WorkingDirectory=/opt/nomad-spect-client

# Set PATH to the exact nvm version's bin (simplest/robust):
Environment=PATH=/home/nmrsu/.nvm/versions/node/v20.12.2/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin

# Run bash file (see below) directly:
ExecStart=/home/nmrsu/bin/nomad-client

# Get the service to attempt a restart on failure
Restart=on-failure
RestartSec=2s

[Install]
WantedBy=multi-user.target
```

Then in ~/bin/nomad-client:

```
#!/usr/bin/env bash

/home/nmrsu/.nvm/versions/node/v20.12.2/bin/npm run verbose --prefix /opt/nomad-spect-client
```

Ensure the above file is executable e.g. `chmod +x ~/bin/nomad-client`.

To start, stop, view status:

```bash
sudo systemctl start nomad-client
sudo systemctl stop nomad-client
sudo systemctl status nomad-client
```

To make sure it runs when the system reboots:

```bash
sudo systemctl enable nomad-client
```

To view the logs, run:

```bash
sudo journalctl -u nomad-client
```

## unofficial node builds

We're running CentOS7 on instrument machines, which isn't compatible with official recent builds of node (>v18) and npm. In order to install later version of nomad-client (>3.4.0) we had to use an unofficial build of node. See this issue for details: https://github.com/aichemy-hub/docs/issues/30

## Doku disk monitoring 

[Doku](https://github.com/amerkurev/doku) is running at http://aichemy-nmr.ch.ic.ac.uk:9090/. It can be used to monitor disk usage of Docker volumes and bind mounts.

The Dockerfile is on the server at /doku-dashboard/. 

## TIG (Telegraf/InfluxDB/Grafana) stack

A TIG stack has been set up to monitor disk usage over time. There is a [public Grafana dashboard](http://aichemy-nmr.ch.ic.ac.uk:3000/public-dashboards/b9a717b6fa6e439aba8bd6a383b2d10c) (internal to Imperial) showing disk usage, RAM and CPU over time. 

Disk usage of over 85% should trigger a Slack message in the #alerts channel of the aichemy Slack workspace. 

The Dockerfile and other config files are on the server at /tig-stack/.

## HTTPS Access

HTTPS access has been set up as adapted from the RSE steps outlined below: 

Procure a TLS certificate to enable https connections to your app.
- Suggest running the following commands in a directory such as `tls/something_rcs_ic_ac_uk/request`.
- Run `openssl req -nodes -out CSR.csr -new -newkey rsa:2048 -keyout privatekey.key` and when prompted:
  - Country Name - GB
  - State or Province - London
  - Locality - LONDON
  - Organisation name - Imperial College of Science, Technology and Medicine
  - Organisational unit name - ICT
  - Common name - [something.rcs.ic.ac.uk](http://something.rcs.ic.ac.uk/)
  - Email - blank
  - Password - blank
  - Company name - blank
- Submit a [security certificate request](https://servicemgt.imperial.ac.uk/ask?id=sc_cat_item&sys_id=badb40661bf6f4101fd24043b24bcb28) via ASK and a certificate will be generated for you. (Note: The same form can be used when it comes to renewing the certificate).
- You'll get an email with a number of download options, choose "Certificate with (w/ issuer after)" and save into the folder `tls/something_rcs_ic_ac_uk/response`.
- Make sure your certificate and private key are being mounted correctly within the Docker Compose file.
- If https still isn't working check `docker-compose logs proxy` for some hints. From another computer using `openssl s_client -connect [something.rcs.ic.ac.uk:443](http://something.rcs.ic.ac.uk:443/)` or just `curl -v https://something.rcs.ic.ac.uk`/ can be helpful for debugging as well.