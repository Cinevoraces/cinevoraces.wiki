This is a memo of frequently used postgres commands

# Export specific data to an sql file
## pg_dump
Save data in .sql files using cmd  
*[official documentation](https://www.postgresql.org/docs/current/app-pgdump.html)*
```
pg_dump --table=<tableName> --data-only --column-inserts cinevoraces > bak.<tableName>.sql --username=<tableUserName>
```
Save a full backup from docker container
```
docker exec postgres pg_dump -U cinevoraces cinevoraces -F t -f /cinevoraces.tar && docker cp postgres:/cinevoraces.tar <host_location>
```

# Regular db backups : how to make then and export them to an external cloud solution

## 1 - PostgreSQL backups
### A - Create postgreSQL databases backups
```zsh
# Creating a backup
source cinevoraces/.env && cd cinevoraces/data/backups && today=`date +%Y-%m-%d.%H:%M:%S` &&  docker exec cinevoraces_postgres_1 pg_dump -U ${POSTGRES_USER} -F c ${POSTGRES_DB} -v -Z 9  > backup_$today
```
[Official documentation - pg_dump](https://docs.postgresql.fr/10/app-pgdump.html)
### B - Deleting the oldest backup
```zsh
# Deleting the oldest backup in folder
rm "$(ls -t | tail -1)"
```
## 2 - Upload toward Gdrive cloud
### A - Third party Library
[Prasmussen GDrive API](https://github.com/prasmussen/gdrive)
Get the last version
```zsh
wget latest_archive_url
```
At the time this documentation was written, the latest version was 2.1.1 (May 2021).
[2.1.1](https://github.com/prasmussen/gdrive/releases/download/2.1.1/gdrive_2.1.1_linux_386.tar)
Unzip it
```zsh
tar -xvf archive
```
Don't forget to move it into binaries (may need sudo) :
```zsh
mv gdrive /usr/local/bin/
```

Authentication step
```zsh
gdrive about
```
Just C/C the auth key shown at the URL pointed out.

Cherry picked documentation items :

- List files on dive
```
gdrive [global] list [options]

global:
  -c, --config <configDir>         Application path, default: /Users/<user>/.gdrive
  --refresh-token <refreshToken>   Oauth refresh token used to get access token (for advanced users)
  --access-token <accessToken>     Oauth access token, only recommended for short-lived requests because of short lifetime (for advanced users)
  --service-account <accountFile>  Oauth service account filename, used for server to server communication without user interaction (file is relative to config dir)

options:
  -m, --max <maxFiles>       Max files to list, default: 30
  -q, --query <query>        Default query: "trashed = false and 'me' in owners". See https://developers.google.com/drive/search-parameters
  --order <sortOrder>        Sort order. See https://godoc.org/google.golang.org/api/drive/v3#FilesListCall.OrderBy
  --name-width <nameWidth>   Width of name column, default: 40, minimum: 9, use 0 for full width
  --absolute                 Show absolute path to file (will only show path from first parent)
  --no-header                Dont print the header
  --bytes                    Size in bytes
```

- Specifically list files on a certain folder
```
./gdrive list --query " 'IdOfTheParentFolder' in parents"
```

- Upload file from directory
```
gdrive [global] upload [options] <path>

global:
  -c, --config <configDir>         Application path, default: /Users/<user>/.gdrive
  --refresh-token <refreshToken>   Oauth refresh token used to get access token (for advanced users)
  --access-token <accessToken>     Oauth access token, only recommended for short-lived requests because of short lifetime (for advanced users)
  --service-account <accountFile>  Oauth service account filename, used for server to server communication without user interaction (file is relative to config dir)
  
options:
  -r, --recursive               Upload directory recursively
  -p, --parent <parent>         Parent id, used to upload file to a specific directory, can be specified multiple times to give many parents
  --name <name>                 Filename
  --description <description>   File description
  --no-progress                 Hide progress
  --mime <mime>                 Force mime type
  --share                       Share file
  --delete                      Delete local file when upload is successful
  --timeout <timeout>           Set timeout in seconds, use 0 for no timeout. Timeout is reached when no data is transferred in set amount of seconds, default: 300
  --chunksize <chunksize>       Set chunk size in bytes, default: 8388608
```

- Sync local directory to drive
```
gdrive [global] sync upload [options] <path> <fileId>

global:
  -c, --config <configDir>         Application path, default: /Users/<user>/.gdrive
  --refresh-token <refreshToken>   Oauth refresh token used to get access token (for advanced users)
  --access-token <accessToken>     Oauth access token, only recommended for short-lived requests because of short lifetime (for advanced users)
  --service-account <accountFile>  Oauth service account filename, used for server to server communication without user interaction (file is relative to config dir)
  
options:
  --keep-remote             Keep remote file when a conflict is encountered
  --keep-local              Keep local file when a conflict is encountered
  --keep-largest            Keep largest file when a conflict is encountered
  --delete-extraneous       Delete extraneous remote files
  --dry-run                 Show what would have been transferred
  --no-progress             Hide progress
  --timeout <timeout>       Set timeout in seconds, use 0 for no timeout. Timeout is reached when no data is transferred in set amount of seconds, default: 300
  --chunksize <chunksize>   Set chunk size in bytes, default: 8388608
```

Syncing option may be ressource consumming and may not be recommended at this time.

In this example, gdrive is installed in debian directory. To use it, you must call it by :
```zsh
gdrive <command>
```
### B - Getting ID from the storage folder on Google drive

First recover Backups folder elements list ID :
```zsh
gdrive list
```
### C - Use it to upload backups in it :

```zsh
./gdrive upload -p 1hsYajdLcGhAHKx0qNb-2FGvAwD978Zzd cinevoraces/data/backups/backup_name
```
### D - Delete the oldest backup to get some room in drive folder
```zsh
# Save backups ids in a log file
gdrive list -q "'1hsYajdLcGhAHKx0qNb-2FGvAwD978Zzd' in parents" --order "createdTime asc" | sed -rn 's/([0-9A-Za-z_\-]+)\s.*/\1/p' > list.log
# Scrapping the oldest one
oldest_backup_id=$(sed -e '1d' -e '1p' list.log)
# Removing it
gdrive delete $oldest_backup_id
# Removing the list.log file
rm list.log
```
With the introduction of public files, backups need to save api/public folder as well as the database dump.
With the use of named volumes, an extra manipulation is needed with the command :
```zsh
docker cp container:/folder/folder_to_copy ./destination_folder/copied_folder
```

## 3 - TL:DR - Final script to perform the regular backups with 2 different saving locations
```zsh
#!/bin/bash
# -*- ENCODING: UTF-8 -*-

source .env && cd data/backups && today=`date +%Y-%m-%d.%H:%M:%S` \
&& mkdir backup_$today \
&& docker exec postgres pg_dump -U ${POSTGRES_USER} -F c ${POSTGRES_DB} -v -Z 9  > backup_$today/database_backup_$today \
&& docker cp api:/api/public ./backup_$today/public \
&& tar -cvf ./backup_$today.tar ./backup_$today \
&& rm -rf ./backup_$today
echo 'Backup done'
path=./backup_$today.tar
echo "The path for the backup is ${path}"
gdrive upload -p 1hsYajdLcGhAHKx0qNb-2FGvAwD978Zzd $path
echo 'Backup uploaded on Google Drive'
gdrive list --query " '1hsYajdLcGhAHKx0qNb-2FGvAwD978Zzd' in parents" > backups_list.txt
echo 'List of backups saved in backups_list.txt : '
echo 'Number of remote backups: '$(wc -l backups_list.txt | cut -d " " -f1)
if [ $(wc -l backups_list.txt | cut -d " " -f1) -lt 11 ]
  then
    echo 'Less than 10 backups saved, keeping previous backups.'
  else
    echo '10 backups already saved, deletion needed.'
    rm "./$(ls -t ./ | tail -1)"
    echo 'Oldest backup deleted locally'
    gdrive list -q "'1hsYajdLcGhAHKx0qNb-2FGvAwD978Zzd' in parents" --order "createdTime asc" | sed -rn 's/([0-9A-Za-z_\-]+)\s.*/\1/p' > list.log
    oldest_backup_id=$(sed -n '2p' list.log)
    echo $oldest_backup_id
    gdrive delete $oldest_backup_id
    rm list.log
    echo 'Oldest backup removed from drive'
fi
rm backups_list.txt
echo 'Backup procedure achieved.'
```

Create an executable file to launch all these commands just loading the file
Do not forget to make it executable with :
```zsh
chmod +x backup
```

## 4 - Automatization with crontab
Enter cron scheduled jobs :
```zsh
crontab -e
```
To launch a script each day at 3:00
```bash
00 3 * * * cd cinevoraces && ./backup
```
**Important** : Do not put extensions such as .sh. It prevents cron from executing the scripts !!

# Restore the db from an existing backup

## 1 - Using the restore command from pg
[Official documentation - pg_restore](https://docs.postgresql.fr/10/app-pgrestore.html)
Example :
```zsh
docker exec cinevoraces_postgres_1 pg_restore -c -U ${POSTGRES_USER} -d ${POSTGRES_DB} backups/backup_2022-09-27.09:32:22 -v
```

Specifically for a back done with a differrent owner the commande --no-owner allow to ignore the owner pointed at in the backup :
```zsh
docker exec cinevoraces_postgres_1 pg_restore -c --no-owner -U ${DB_USER} -d ${DB_NAME} backups/backup_file -v
```

## 2 - Copying api/public files content is also needed, with a similar process shown in the backup documentation part

```zsh
docker cp ./folder/folder_to_copy container:/destination_folder/copied_folder
```

## 3 - TLDR; Final script

This script needs user input to precise which backup needs to be restored.

```zsh
#!/bin/bash
# -*- ENCODING: UTF-8 -*-

echo 'Please enter a backup name, without the .tar extension. The tar archive must be placed inside data/backups folder, on host.'
read
source .env && cd data/backups
echo "Unzipping backup archive..."
tar -xvf ./$REPLY.tar 
echo "Copying api/public backup folder into container..."
docker cp .$REPLY/public api:/api
echo "Restoring backup database..."
docker exec postgres pg_restore -c --no-owner -v -U ${POSTGRES_USER} -d ${POSTGRES_DB} data/backups/$REPLY/database_$REPLY
echo "Deleting unzipped backup folder"
rm -rf $REPLY
echo 'Backup restore achieved.'
```

# Issue concerning the use of gdrive third party tool
Since December 2022, the authentication phase appears to be broken.
As the lib isn't maintained since May 2021, a community solution has been provided :
[GH Issue](https://github.com/prasmussen/gdrive/issues/663)

[Modified archives](https://github.com/BugCode1/gdrive/releases/tag/2.1.2)

Follow the normal instruction and as the developper says :
Fix 400 invalid request error - temporary

_just copy the verification code (****** - for example) from this url after redirecting_
_http://localhost:1/?state=state&code=******&scope=https://www.googleapis.com/auth/drive_


## (Old) - Restore Database backup for Heroku hosting specifically
### Import from Heroku db

First DL encrypted backups from Heroku.
Pass it into the container (facultative).
Be sure that the OWNER has the same name as the automatically generated owner of Heroku DB. In this particular case, the role is vrrvgmztjptfrg.
Use the command :
```
pg_restore -U vrrvgmztjptfrg -d cinevoraces /data/cinevoraces_backup
```

# à maj d'urgence

## Script de restauration

source .env && cd data/backups
tar -xvf ./backup_a_restaurer.tar
docker cp .backup_a_restaurer/public api:/api
docker exec postgres pg_restore -c --no-owner -U ${DB_USER} -d ${DB_NAME} data/backup_a_restaurer/database_backup_a_restaurer -v
rm -rf backup_a_restaurer