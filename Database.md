**Author:** Lance Perdue

Overview

This section serves as a guide on how to spin up the Load.In relational database that stores all persistent application data.

**1. Initial setup**

   **1.1 Install Docker & Docker Compose**

   1. Update the apt package index, and install the latest version of Docker Engine and containerd, or go to the next step to install a specific version:

```
$ sudo apt-get update
$ sudo apt-get install docker-ce docker-ce-cli containerd.io
```
  2. Install a specific version using the version string from the second column:

```
sudo apt-get install docker-ce=<VERSION_STRING> docker-ce-cli=<VERSION_STRING> containerd.io
```

3. We need to have the updated ver of docker-compose. Run this command:
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.28.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose && sudo chmod +x /usr/local/bin/docker-compose
```

**1.2 Connect to the database.**
 1. Next, we need to fire up the database. navigate to the DB folder in the terminal, then run the following:
```
 docker-compose up -d
```
 2. Now run the following command to update the tables in the database. Only need to run this if you delete your container.
```
cat TableData.sql | docker exec -i db_db_1 /usr/bin/mysql -u root --password=password loadin
```
 3. Now connect the database with intellij and you are done!

# Helpful Commands

The docker exec command allows you to run commands inside a Docker container. The following command line will give you a bash shell inside your mysql container:
```
docker exec -it db_db_1 bash
```
# Connect to the mysql via command line while in bash.
```
mysql -u root -ppassword
```
# Backup database		
```
docker exec db_db_1 /usr/bin/mysqldump -u root --password=root loadin > backup.sql
```
# Restore the database
```
cat backup.sql | docker exec -i db_db_1 /usr/bin/mysql -u root --password=root loadin
```


| [User Manual](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/User-Manual) | [Back to Home](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/Home) |

