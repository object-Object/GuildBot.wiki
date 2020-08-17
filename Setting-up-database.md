##  Linux
1. Paste the following into a `.sh` file or copy each line
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install postgresql postgresql-contrib
sudo service postgresql start
sudo -u postgres psql -c "CREATE USER guildbot WITH PASSWORD 'gu1ldb0t';" -c "CREATE DATABASE guildbot;"
```
2. (`chmod -X` file and execute)

***

## Windows
1. Install PostgreSQL
2. Run following command inside Windows Command Prompt
```
psql -U postgres -c "CREATE USER guildbot WITH PASSWORD 'gu1ldb0t';" -c "CREATE DATABASE guildbot;"
```
3. Type password