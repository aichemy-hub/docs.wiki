# NOMAD Server Infrastructure Notes

## General Setup

Each client computer has to be running the NOMAD client, found on
https://github.com/nomad-nmr/nomad-spect-client. The NOMAD client is
responsible for getting instructions from the server and writing input files
which iconNMR then executes.

When an NMR experiment is executed, the data will be copied onto the NOMAD
server and available to users on the college network via
http://aichemy-nmr.ch.ic.ac.uk.

<img width="2925" height="900" alt="ICL NOMAD diagram" src="https://github.com/user-attachments/assets/9f25fdb4-70d4-482f-9684-b0693f72d798" />


## Network Connectivity

The computers in the lab are disconnected from the college network but are
connected to each other through a local lab network. There is one computer in
the lab `serv-10` which is both on the lab network and on the college network
and internet.

The NOMAD system consists of the following components:

* A server (https://github.com/nomad-nmr/nomad-server) running in the college cloud
  available at http://aichemy-nmr.ch.ic.ac.uk.
* A client (https://github.com/nomad-nmr/nomad-spect-client) running on each lab computer
  connected to an NMR machine.

In order for NOMAD to work the client computers must be able to reach the
server via the college network. This is achieved by creating a HTTP proxy on
`serv-10`, via [caddy](https://caddyserver.com/docs). When the client needs
to talk to the NOMAD server, it talks sends an HTTP request to `serv-10`.
``serv-10`` has caddy running on it (on port 80) and it will send this
request to the server. It will then send the response back to the client. Check
the [[NOMAD Troubleshooting]] page for more information on how to
check the caddy proxy is working properly.

## nomad-client service

In /etc/systemd/system/nomad-client.service:

```
[Unit]
Description=Nomad Client

[Service]
ExecStart=/home/nmrsu/bin/nomad-client

[Install]
WantedBy=multi-user.target
```

Then in ~/bin/nomad-client:

```
#!/usr/bin/env bash

npm run verbose --prefix /opt/nomad-spect-client/
```

To start, stop, view status:

```bash
sudo systemctl start nomad-client
sudo systemctl stop nomad-client
sudo systemctl status nomad-client
```

To make sure it will run when the system reboots

```bash
sudo systemctl enable nomad-client
```

> [!IMPORTANT] 
> There is no need to manually run `nomad-client` from the command line. This is now all handled through the service set up above. 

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