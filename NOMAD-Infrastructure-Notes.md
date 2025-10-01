# NOMAD Infrastructure Notes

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
* An alert system connected to our Slack workspace, which will fire when the disk space reaches 85%.
* A [Doku](https://github.com/amerkurev/doku) dashboard is running [here](http://aichemy-nmr.ch.ic.ac.uk:9090/) (note http not https). It can be used to monitor disk usage of Docker volumes and bind mounts.

<img width="2925" height="700" alt="ICL NOMAD diagram" src="https://github.com/user-attachments/assets/9f25fdb4-70d4-482f-9684-b0693f72d798" />

See the dedicated pages below for more information on each component:

- [[NOMAD Client Service]]
- [[TIG Stack]]
- [[Doku Monitoring Dashboard]]
- [[TLS Certificates]]
- [[NOMAD Server Backups]]