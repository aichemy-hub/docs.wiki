# Updating the NOMAD Client Software

To update the NOMAD client software, which has been installed through git, follow the instructions at https://www.nomad-nmr.uk/docs/getting-started/client-installation#update-client. 

If you need to verify the client has been installed through git:

```git status```

if this shows there are changes ahead of main, you can view these with:

```git diff <file_name>```

:warning: **Only run the command below if you understand what you are doing and if in doubt make a backup**  
if there are local changes before pulling you *may* want to discard them. To do so you can run:

```git restore <file_name>``` 
or for the whole folder:
```git restore```

----

After installation, stop, restart and view the status of the client running as a Linux service by running:

```bash
sudo systemctl stop nomad-client
sudo systemctl start nomad-client
sudo systemctl status nomad-client
```