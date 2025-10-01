# Updating the NOAMD Client Software

To update the NOMAD client software, follow the instructions at https://www.nomad-nmr.uk/docs/getting-started/client-installation#update-client. 

After installation, stop, restart and view the status of the client running as a Linux service by running:

```bash
sudo systemctl stop nomad-client
sudo systemctl start nomad-client
sudo systemctl status nomad-client
```