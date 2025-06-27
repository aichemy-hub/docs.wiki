# Updating the NOAMD Client Software

To update the NOMAD client software, we need to download the new `.zip` file from GitHub, replace the existing code with it, then restart the client.

## Download the zip file

This process is multi-step while the instrument machines don't have internet access.

**First, on a computer that has internet access,** go to https://github.com/nomad-nmr/nomad-spect-client/releases and download "Source code (zip)" of the latest version or version you want. Then copy this file to serv-10, e.g.:

```bash
scp nomad-spect-client-3.6.0.zip <your_username>@ch-nmrserv10.ch.ic.ac.uk:
```

The file will appear in your home directory on serv-10.

**From the instrument computer that you want to run the client on,**, navigate to the directory that you want to copy the zip file to (e.g. Documents) and copy the file from your home directory on serv-10:

```bash
scp  <your_username>@ch-nmrserv10.ch.ic.ac.uk:nomad-spect-client-3.6.0.zip .
```

## Remove the old version of the code

Next, we need to stop the existing client with `sudo systemctl stop nomad-client`. 

Then we can remove the existing (old) version of the code.
**Double check the next command before pressing enter. Typing "sudo rm -rf" the wrong directory can be catastrophic.**
The ``rm -rf`` flag means "recursively and forcibly remove a directory" (No recycle bin or second chances!) 
Go to /opt/ in the terminal and CAREFULLY type ``sudo rm -rf nomad-spect-client`` to remove the directory entirely.

## Replace with new code

Go to the folder you saved the zip file in and extract it `unzip nomad-spect-client-3.5.5.zip`.

Move the extracted folder `sudo mv nomad-spect-client-3.5.0 /opt/nomad-spect-client`.

## Install the new code

We need use port forwarding to access the internet for the `npm install` command below to work.

**In a new Konsole window,** create an internet connection by creating an SSH tunnel to `serv-10` through which we can gain temporary internet access.

```bash
ssh -D 8080 <your_username>@serv10
```

At this point you should be logged into `serv10`. While logged into `serv10` you will be able to use its internet traffic. Keep this
terminal open while you want to use the internet. 

**Back in your original Konsole window,** in the new directory you've just created in `/opt/nomad-spect-client` run `npm install` to update the node dependencies.

Next, we need to recreate the status_files and submit_files directories:

```bash
  mkdir status_files
  mkdir submit_files
```

Now we can reconfigure the updated version of the client:

```bash
npm run config
```

Follow the prompts as described at https://www.nomad-nmr.uk/docs/getting-started/client-installation/#config. Ensure you enter the correct instrument ID from http://aichemy-nmr.ch.ic.ac.uk/admin/instruments.

Finally, we need to reconfigure IcoNMR to use the folders we've status_files and submit_files we've created. Follow the [IconNMR Configuration ](https://www.nomad-nmr.uk/docs/getting-started/IconNMR-configuration) instructions. The fields should be pre-filled and it should be enough to click on each one as if to change it, then re-save. IcoNMR then needs to be restarted. 

## Restart the client service

You can now run `sudo systemctl start nomad-client` to start the new service. 

Run `sudo systemctl status nomad-client` to ensure that the service is "Active (running)" **and** that there are no error messages in the logs. If there are, see the [[NOMAD Troubleshooting]] page.                                              