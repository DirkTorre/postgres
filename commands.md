https://github.com/PacktPublishing/Learn-PostgreSQL-Second-Edition

# commands

## connect to postgres database via docker

```
bash run-pg-docker.sh <name of folder>
```

## initialize databases

The easier way to get the databasse running is by installing postgres locally and just run bash and sql scripts provided in the docker image folders.

```bash
sudo -u postgres psql -f /chapter_06/init/002-forum-database.sql
// or
sudo -u postgres psql -f /chapter_06/init/002-forum-database.sql
```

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

Make sure to log in as forum.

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
- yables: `\dt`
- groups connected to users: `\drg`
