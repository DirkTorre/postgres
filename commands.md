https://github.com/PacktPublishing/Learn-PostgreSQL-Second-Edition

# commands

## connect to postgres database via docker

```
bash run-pg-docker.sh <name of folder>
```

## initialize databases

The easier way to get the databasse running is by installing postgres locally and just run bash and sql scripts provided in the docker image folders.

standard database:
```bash
sudo -u postgres psql -f Learn-PostgreSQL-Second-Edition/setup/002-forum-database.sql
```

database based on chapter:
```bash
sudo -u postgres psql -f Learn-PostgreSQL-Second-Edition/docker-images/chapter_08/init/002-forum-database.sql 
```

sometimes it is needed to execute a second script

```bash
sudo -u postgres psql -f Learn-PostgreSQL-Second-Edition/docker-images/chapter_08/init/003-chapter8-add.sql
```

to make roles:

```bash
cd setup
sudo -u postgres psql
create role luca with login password  'LearnPostgreSQL' connection limit 1
create role enrico with login password 'LearnPostgreSQL'
\q
sudo -u postgres psql -f chapter_<chapter>/init/002-forum-database.sql
```

change the password for the postgresuser:

```
sudo -u postgres psql postgres
alter user postgres with password 'postgres';
\q
```


If you log in as postgres you need to specify the database with every query, which is annoying 
example: select * from forum.categories.
Toi counter this: log in as forum with password 'LearnPostgreSQL'.

## connect via terminal

```bash
sudo -u postgres psql
```

## conect via pgadmin

forum user (used in the book):

```
name/host: localhost
port: 5432
maintenance DB: postgres
username: forum
password: LearnPostgreSQL
```

postgres superuser (needs you to select tables like this: `<schema>.<table>`):

```
name/host: localhost
port: 5432
maintenance DB: postgres
username: postgres
password: postgres
```

### commands in pgadmin

Right click on a database and select query tool.

For every query you have to determine which query to use, like this:

```
`select * from forum.categories where pk > 2;`
```


listing things in psql:

- databases: `\l+`
- users: `\du`
- tables: `\dt`
- groups connected to users: `\drg`
