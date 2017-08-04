1) Import or upload first the files from github to server /var/www/html
2) Login to SQL

**mysql -u root -p**

3) Run the below.

**CREATE DATABASE db_inbite;**
**USE db_inbite;**
**mysql -u root -p db_inbite < /var/www/html/db_inbite.sql**

4) Exit then verify the status which DB is currently used.

**mysql -u root -p db_inbite**
**show databases;**
**status**

