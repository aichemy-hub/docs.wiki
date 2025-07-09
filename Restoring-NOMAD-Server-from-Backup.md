# Overview

There are now two layers of backup for the NOMAD server: 

1. A snapshot is taken of the whole VM every day. Snapshots from the past 30 days are recoverable by opening a ticket with ICT. 
2. A cronjob runs a backup script every day that copies the contents of the mongo database and the raw data files to the ephemeral space on the RDS. These files are automatically deleted after 30 days.

## Recovery of the whole VM

To restore the VM to a previous snapshot, open a ticket with ICT. They have a [specific form for this](https://servicemgt.imperial.ac.uk/ask?id=sc_cat_item&sys_id=230fd79c1b23b0101fd24043b24bcbc6&sysparm_category=ff38b10e1b2ea5501533a8a4bd4bcb69).

## Recovery of mongo DB and/or raw data files

Raw data files are backed up from `/nomad/datastore` to `rds/aichemyrds/ephemeral` as .tar.gz compressed files. To restore the data, you need to move the file from `/mnt/aichemyrds/ephemeral` to `nomad`, uncompress it then rename it to `datastore`. 

The mongodb is backed up to `rds/aichemyrds/ephemeral`. There are [instructions on the NOMAD docs](https://www.nomad-nmr.uk/docs/getting-started/server-installation#database-dumps) on restoring the mongodb from a database dump.

### Technical details of backup to RDS ephemeral

The aichemyrds RDS store is mounted at `/mnt/aichemyrds/`. It was mounted with the command:

```bash
sudo mount -t cifs //rds.imperial.ac.uk/rds/project/aichemyrds /mnt/aichemyrds -o username=dwd16,vers=3.0,uid=993309,gid=6608
```

This will need to be run again should the machine restart. This is less than ideal but in the absence of a role account where we can store a password somewhere it's the best we can do. 

A script `/nomad/backup_nomad.sh` is run by a cronjob at 2am every day.