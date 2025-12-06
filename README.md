Installing instructions

go into terminal, in the folder where you want this to be installed.

type the following: 
```
  git clone https://github.com/CapsuleerCoder/Drupal-assignment-oli
  cd Drupal-assignment-oli/
  ddev start 
  ddev composer install
``````
download the files from the releases on the github, unzip them into web/sites/default/
go back to terminal and type:
```
  ddev import-db --file=db-backup.sql.gz
  ddev launch
