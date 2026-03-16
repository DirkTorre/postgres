## sql functions

- coalesce(<value>, <column>):
    gives the first value that isn't 0
- offset 1 limit 1:
    start at second record, only take the first line
- where exists (<query>):
    checks if values exists in the returned data from a subquery.
- left join:
    add records form right hand expression to the left hand expression.
- lateral join:
    basically a subquery that checks is a condition is true for every row
    ```sql
    select u.username, q.* 
    from forum.users u 
    join lateral (
        select author, title,likes from forum.posts p where u.pk=p.author and likes > 2 
        ) as q on true;
    ```
- except
- intersect
- upsert
- insert
- windows functions: https://www.geeksforgeeks.org/postgresql/postgre-window-functions/
- string_agg(<column>,'<seperator>')
	collapses grouped rows on the specified column with a specified seperator.
- row_to_json(table):
	transforms table to json/nosql formal

### create your own functions

```sql
CREATE FUNCTION function_name(p1 type, p2 type,p3 type, ....., pn type)
RETURNS type AS
BEGIN
-- function logic
END;
LANGUAGE language_name
```

example:

```sql
-- define function
CREATE OR REPLACE FUNCTION delete_posts(p_title text) RETURNS setof integer as
$$
DELETE FROM forum.posts
WHERE title=p_title
RETURNING pk;
$$
LANGUAGE SQL;

--execute fucntion
select delete_posts('A view of  Data types in C++');
```

It's also possible to let a fuction return a value/table like this

```sql
CREATE OR REPLACE FUNCTION delete_posts_table (p_title text)
RETURNS table (ret_key integer, ret_title text) AS
$$
	DELETE FROM forum.posts
	WHERE title=p_title
	RETURNING pk, title
$$
LANGUAGE SQL;

-- dummy insert
INSERT INTO forum.posts(title, author, category) values ('My new post', 1,1);

-- call function that returns a table of deleted values
select * from delete_posts_table('My new post');
```


#### multiple inputs

```sql
create or replace function my_sum_mul(in x integer,in y integer, out w integer, out z integer) as
$BODY$
BEGIN
	z := x+y;
	w := x*y;
END;
$BODY$
language 'plpgsql';

select * from my_sum_mul(2, 3);
```

### volatility of functions

fucntions can be made https://www.postgresql.org/docs/current/
xfunc-volatility.html

### windows functions

unbound preceiding is the first row (that's what the unbounded keyword does). so woth each step in the loop it takes al the ellements from the first till the current one in the loop.
preceiding takes a number before it's keyword to show what the frame is.

you can use preceiding to get every row before the current one, and following to get all rows after the current one.

```sql
WINDOW w as (order BY x ROWS between unbounded preceding and current row);
```

##  conditional statements

### if  and else if

```sql
create or replace function my_check(x integer default 0, y integer default 0)
returns text as
$body$
BEGIN
	if x > y THEN
		return 'first parameter is greater than second parameter';
	elsif x < y THEN
		return 'second parameter is greater than first parameter';
	else
		return 'the parameters are equal';
	end if;
END;
$body$
language 'plpgsql';

select my_check(1,2);
```

### case statement

#### simple case

```sql
create or replace function my_check_value(x integer default 0)
returns text as
$body$
BEGIN
	CASE x
	WHEN 1 THEN return 'value = 1';
	WHEN 2 THEN return 'value = 2';
	ELSE return 'value >= 3';
	END CASE;
END;
$body$
language 'plpgsql';

select my_check_value(6);
```

#### searched case statement

```sql
create or REPLACE function my_check_case(x integer default 0, y integer default 0) returns text as
$body$
begin
	case
		when x > y
			then return 'first higher';
		when x < y
			then return 'second higher';
	else
		return 'parameters are equal';
	end case;
end;
$body$
LANGUAGE 'plpgsql';

SELECT my_check_case(1,2);
```

## loops

### for loop

```sql
create type my_ret_type as (
	id integer,
	title text,
	record_data hstore
);

CREATE OR REPLACE FUNCTION my_first_fun (p_id integer) returns
setof my_ret_type as
$$
DECLARE
	rw forum.posts%ROWTYPE; -- declare a rowtype;
	ret my_ret_type;
BEGIN
	for rw in select * from forum.posts where pk=p_id loop
		ret.id := rw.pk;
		ret.title := rw.title;
		ret.record_data := hstore(ARRAY['title',rw.title,'Title and Content',format('%s %s',rw.title,rw.content)]);
		return next ret;
	end loop;
return;
END;
$$
language 'plpgsql';

select * from my_first_fun(3);
```

You can replace `rw forum.posts%ROWTYPE;` with `rw record;`. a record is a row in the table.

### exceptions

This exception does not work, i dont know why.

```sql
CREATE OR REPLACE FUNCTION my_second_except (x real, y real)
	returns real as
$$
DECLARE
	ret real;
BEGIN
	ret := x / y;
	return ret;
EXCEPTION
	WHEN division_by_zero THEN
		RAISE INFO 'DIVISION BY ZERO';
		RAISE INFO 'Error % %', SQLSTATE, SQLERRM;
		RETURN 0;
END;
$$
language 'plpgsql' ;

select my_second_except(4,0);
```

## insert data


this returns all the columns of the records that are effected.
```sql
insert into forum.j_posts_tags (tag_pk,post_pk) values(4,3) returning *;
```

### joins

full outer join: makes every combination of two tables.

## psql functions

get all info of a table (constraints and relations)
```bash
\d <schema>.<table>
```

## altering tables

alter table forum.posts add likes integer default 0;


## CTE: common table expressions

a way of saving a query for later use, very handy.
here is some code that uses a CTE:

```sql
drop table if exists t_posts;
drop table if exists delete_posts;
create temp table t_posts as select * from forum.posts;
create table delete_posts as select * from forum.posts limit 0;
-- select * from t_posts;
-- select * from delete_posts;

with del_posts as (
	delete from t_posts
	where category in (
		select pk 
		from forum.categories 
		where title ='Database Discussions'
	)
	returning *
)
insert into delete_posts select * from del_posts;
-- select * from t_posts;
-- select * from delete_posts;

drop table if exists t_posts;
create temp table t_posts as select * from forum.posts;

drop table if exists inserted_posts;
create table inserted_posts as select * from forum.posts limit 0;
with ins_posts as (
	insert into inserted_posts 
	select * from t_posts
	returning pk
)
delete from t_posts where pk in (select pk from ins_posts);

-- select * from t_posts;
select * from inserted_posts;
```

### recursion

you can use CTE's to do recursion, but watch out for infinite loops

```sql
INSERT INTO forum.tags (tag, parent)
VALUES ('PostgreSQL', 1);

SELECT *
FROM forum.tags
ORDER BY pk;

WITH recursive tags_tree
AS (
	SELECT tag, pk, 1 AS LEVEL
	FROM forum.tags
	WHERE parent IS NULL

	UNION

	SELECT tt.tag || ' -> ' || ct.tag, ct.pk, tt.LEVEL + 1
	FROM forum.tags ct
	JOIN tags_tree tt ON tt.pk = ct.parent
	)
SELECT *
FROM tags_tree
ORDER BY LEVEL;
```

## tips

Create new empty table from existing table

```sql
create table new_catergories as select * from categories limit 0;
```

use all columns for a join:

```sql
select c.pk,c.title,p.pk,p.category,p.title
from categories c,posts p
where c.pk=p.category;
```

create a temp table

```sql
create temp table <query>
```

you can create a temp table based on another table with this:

```sql
create temp table t_categories as 
select *
from forum.categories limit 0;
```

combine rows into one row: this removes duplicates, to keep duplicates use UNION ALL

```sql
select tag as datalist from forum.tags
union
select title as datalist from forum.categories
```

### Carthesian product

creating Carthesian product (combinations of all rows) of two tables

```sql
select c.pk, c.title, p.pk, p.category, p.title
from categories c, posts p;
```

can also be done using `cross join`

```sql
select c.pk,c.title,p.pk,p.category,p.title
from categories c
CROSS JOIN posts p;
```

## converting data

```sql
select 1.123456789::int4 as my_field;
```

## creating databases

### data types

#### numeric

- integer (4 byte)
- bigint (8 byte)
- real (4 byte precision (6 decimals))
- double (8 byte precision (15 decimals))
- numeric (custom precision and scale): no rounding issues, best for money and scientific calculations

#### character

- char(n): fixed length
- varchar(n): variable length with limit
- text/varchar: unlimited

#### hstore

Pretty much a dictonary in the SQL way.

```sql
select p.pk,p.title,hstore(array['username',u.username,'category',c.title]) as options
```

selecting form it goes like this:

```sql
SELECT *
FROM forum.posts_options
WHERE options->'category'='Database';
```

### creating tables

make sure to add the table to the right schema, like this:

```sql
create table forum.new_tags (
	pk integer not null primary key,
	tag char(10)
);
```


## Rules

Rules execute a command when the database get's altered in a defined way.
new and old data can be compared with the new and old keywords.


### Also option

This rule copies new tags that are inserted and that start with an o into the o_tags table.

```sql
create or replace rule r_tags1
as on INSERT to tags
where NEW.tag ilike 'O%' DO ALSO
insert into O_tags(pk,tag,parent) values (NEW.pk,NEW.tag,NEW.parent);
```

### Instead Of option

This rule executes an event instead of a occuring event.

```sql
create or replace rule r_tags2
as on INSERT to tags
where NEW.tag ilike 'f%'
DO INSTEAD insert into f_tags(pk,tag,parent)values (NEW.pk,NEW.tag,NEW.parent);
```

### Instead Do Nothing option

This rule nullifies a defined event.
In this example, tags that start with an r will never be added to the tags table.

```sql
create or replace rule r_tags3
as on INSERT to tags
where NEW.tag ilike 'r%'
DO INSTEAD NOTHING;
```

### insert rules

when a new record get's added, insert the same record somewhere else.

```sql
create table new_a_tags as select * from tags limit 0;
alter table new_a_tags alter pk set not null;
alter table new_a_tags add constraint new_a_tags_pk primary key (pk);

create or replace rule r_new_tags_insert_a
as on insert to new_tags
where new.tag ilike 'a%'
do also
insert into new_a_tags(pk,tag,parent)
values (new.pk,new.tag,new.parent);
```

### delete rules

when a record get's deleted, do something.

```sql
create or replace rule r_new_tags_delete_a as
on delete to new_tags
where old.tag like 'a%'
do also delete
from new_a_tags
where pk=old.pk;
```

### update rules

when something in new_tags get's updated,
the old record get's removed and the updated record get's added.
this triggers the insert and delete rules made earlier.

```sql
CREATE OR REPLACE FUNCTION MOVE_RECORD (
	P_PK INTEGER,
	P_TAG TEXT,
	P_PARENT INTEGER,
	P_OLD_PK INTEGER,
	P_OLD_TAG TEXT
) RETURNS VOID LANGUAGE PLPGSQL AS $$
BEGIN
if left(lower(p_tag),1) in ('a','b') THEN
delete from new_tags where pk = p_old_pk;
insert into new_tags values(p_pk,p_tag,p_parent);
end if;
END;
$$;

CREATE OR REPLACE RULE R_NEW_TAGS_UPDATE_A AS ON UPDATE TO NEW_TAGS DO ALSO
SELECT
	MOVE_RECORD (NEW.PK, NEW.TAG, NEW.PARENT, OLD.PK, OLD.TAG);

update new_tags set tag='alpine linux' where tag='linux';

update new_tags set tag='bsd unix' where tag='alpine linux';
```

### triggers

```sql
CREATE OR REPLACE FUNCTION function_name RETURNS trigger as
$$
DECLARE
....
BEGIN
	....
	RETURN
END;
$$
LANGUAGE 'plpgsql';
```

#### event triggers

when the structure of the table gets altered.

## partitioning

just like with classes, you can inherit a table.
```sql
create table table_b () inherits (table_a);
```

If table B inherrits table A, table A has access to the elements of table B.
whuuuuuuuuu
operations on records that are shared between the two tables, will have an effect in both tables.
(because it's pointing to the same data).

Deletion of linked tables can be done like this: `drop table table_a cascade;`

### list partitioning
If you create a list partition, you have to create the partitions for that table AND define which items the should take:

```sql
CREATE TABLE part_tags (
pk SERIAL NOT NULL ,
level INTEGER NOT NULL DEFAULT 0,
tag VARCHAR (255) NOT NULL,
primary key (pk,level) -- don't forget to add your partitioning column to the primary key.
)
PARTITION BY LIST (level); -- the important part

-- partition for records with level 0
CREATE TABLE part_tags_level_0 
PARTITION OF part_tags FOR VALUES IN (0);

-- partition for records with level 1
CREATE TABLE part_tags_level_1 
PARTITION OF part_tags FOR VALUES IN (1);
 
-- etc for more partitons
```

changes to the parent table will automatically refelct in the child partition tables.

### range partitioning

Mostly the same code as list partitioning, but you define a range.

```sql
-- creating the partitioned table
CREATE TABLE part_tags (
pk serial NOT NULL,
ins_date date not null default now()::date,
tag VARCHAR (255) NOT NULL,
level INTEGER NOT NULL DEFAULT 0,
primary key (pk,ins_date)
)
PARTITION BY RANGE (ins_date);

-- define the partitions, notice the FROM ... TO ...
CREATE TABLE part_tags_date_01_2023 PARTITION OF part_tags
FOR VALUES FROM ('2023-01-01') TO ('2023-01-31');
CREATE TABLE part_tags_date_02_2023 PARTITION OF part_tags
FOR VALUES FROM ('2023-02-01') TO ('2023-02-28');
```

Do you need to predefine this? 

you can also detach existing partitons
```sql
ALTER TABLE part_tags DETACH PARTITION part_tags_date_05_2023 ;
```

### hash partitioning

This is a nice way to create even partitions, when you don't have a good value to partition on.

```sql
CREATE TABLE measurements (
  id int8 PRIMARY KEY,
  value float8 NOT NULL,
  date timestamptz NOT NULL
) PARTITION BY HASH (id);

CREATE TABLE measurements_1 PARTITION OF measurements
FOR VALUES WITH (MODULUS 3, REMAINDER 0);

CREATE TABLE measurements_2 PARTITION OF measurements
FOR VALUES WITH (MODULUS 3, REMAINDER 1);

CREATE TABLE measurements_3 PARTITION OF measurements
FOR VALUES WITH (MODULUS 3, REMAINDER 2);
```

### default partitioning

If a new value does not belong in any of the partitions made, you can let it go to the default partition.

```sql
CREATE TABLE part_tags_default PARTITION OF part_tags default;
```

### partitioning and tablespaces

You can define where the partition will be stored.
You can use tablespaces to store data across different disks.

```sql
-- create tablespaces
create tablespace ts_a location '/data/tablespaces/ts_a';
create tablespace ts_b location '/data/tablespaces/ts_b';

-- assign ownership to postgres user
 alter tablespace ts_a owner to forum ;
 alter tablespace ts_b owner to forum ;

-- create the table (code not shown)
-- create partitions
CREATE TABLE tablespace_part_tags_date_2022 PARTITION OF
tablespace_part_tags FOR VALUES FROM ('2021-01-01') TO ('2022-12-31')
TABLESPACE ts_a;
```

in postgres verion 19 it is also possible to merge and split partitions.

partitions can be indexed by partitioning the normal table.


it's also possible to make subpartitions. This uses the same synthax as when making a partition.

## proceidures

a fucntion returns a result.
a proceidure does not, it just executes something.

# indexing

it's faster to first load all the data and then create an index.
speeding up indexing can be done with: `CREATE INDEX CONCURRENTLY`.


# roles

you can add multiple modifications of a user in one line: `ALTER ROLE luca CREATEROLE CREATEDB;`.

and remove permissions by adding no: `ALTER ROLE luca NOCREATEROLE NOCREATEDB;`

renaming roles: `ALTER ROLE luca RENAME TO fluca1978;`

## altering runtime paramters

`ALTER ROLE name IN DATABASE dbname SET parameter_name TO parameter_value`

## inherit roles

it's smart to first revoka all permissions of a user before setting the voter permissions.

```sql
-- create a grouping role
CREATE ROLE forum_admins WITH NOLOGIN; -- nologin is key here
-- remove all priviliges from forum_admins
REVOKE ALL ON forum.users FROM forum_admins;
-- give all privilages on schema forum to the group forum_admins
GRANT ALL ON SCHEMA forum TO forum_admins;
-- all users of forum_admins get all privileges (admin privilege)
GRANT ALL ON forum.users TO forum_admins;
-- enrico is now part of group forum admins
GRANT forum_admins TO enrico;

-- create group forum_stats
CREATE ROLE forum_stats WITH NOLOGIN;
-- remove everything from group
REVOKE ALL ON forum.users FROM forum_stats;
-- allow group forum_stats to create fucntions
GRANT USAGE ON SCHEMA forum TO forum_stats;
-- allow the forum_stats group to only look at the columns username and gecos of the table forum.users
GRANT SELECT (username, gecos) ON forum.users TO forum_stats;
-- give the grouprights of forum_stats to luca
GRANT forum_stats TO luca;
```

[explenation of all privilages](https://www.postgresql.org/docs/current/ddl-priv.html)

after assigning a group of rights to a user, you can finetune by adding or removing individual rights.



## specific access

only grant accesss to specific columns:

```sql
GRANT SELECT (username, gecos) ON forum.users TO forum_stats;
```

To view who gave which permissions to an user you can use `\dp categories`.

It's possible to do a lot of mocifications to a user or group in one go:

```sql
GRANT SELECT (username, gecos),
UPDATE (gecos)
ON forum.users TO forum_stats;
```

Only grant access to specific rows (RLS).
This is handy when users are only allowed to see/alter their own data.
first, you have to define a policy (or more than one), 
and then you have to enable the policy against the table. 

### policies

policies: set of rules that specifies which tuples are available for a user.
>> You must be the owner of the table in order to enable or disable RLS.

```sql
CREATE POLICY <name>
ON <table>
FOR <statement>
TO <role>
USING <filtering condition>
WITH CHECK <writing condition>
```

Policies are not active on creation, they must be enabled.
If RLS is active for a table, new policies for this table will automaticaly be active.

```sql
ALTER TABLE <table>
ENABLE ROW LEVEL SECURITY;
```

after doing this you still have to do:
```sql
GRANT SELECT <or more> ON <table> TO <user>;
```

# schemas

allow access to all tables/sequences/routines/functions in a schema.

```sql
REVOKE ALL
ON ALL TABLES IN SCHEMA configuration
FROM luca;

GRANT SELECT, INSERT, UPDATE
ON ALL TABLES IN SCHEMA configuration
TO luca;

GRANT SELECT, INSERT, UPDATE
ON ALL SEQUENCES IN SCHEMA configuration
TO luca;

GRANT SELECT, INSERT, UPDATE
ON ALL ROUTINES IN SCHEMA configuration
TO luca;

GRANT SELECT, INSERT, UPDATE
ON ALL FUCNTIONS IN SCHEMA configuration
TO luca;
```

keyword ROUTINES includes both fucntions and prodecures.

you can secure the connection with ssl.

# backups

## logical backups

1 op 1 kopie van de database. kan je met standaard tools in postgresql doen.
I think it makes a backup at a specific time.
uses SQL.

## physical backup

Copies the PGDATA files.
Allows point in time recovery.
Physical backups will only work between the very same major versions of PostgreSQL instances and operating system architecture.

author likes pgBackRest

make shure that in the configration file the variable `max_wal_senders` is bigger than 1.

pg_basebackup must connect to the cluster as a replication client.

when restoring data from the physical backup it's best to start a cloned cluster and copy the changes you want to retrieve to the original cluster.
This is because else there is a chance new data that is not in the backup get's wiped form the original culster.

PITR: point in time recovery. There are tools for this.

## making backups

```bash
pg_dump --column-insert forumdb > backup_forum.sql

# verbose option
pg_dump -f backup_forumdb.sql -v forumdb
```



## restore from backup

simpelest way to restore an entire database is to:

```bash
# create the database (no schema) with the right owner
psql -c 'CREATE DATABASE forumdb_restore WITH OWNER forum;'
# log in with the right owner
psql -U forum forumdb_restore
# restore the databse from the backupfile
\i backup_forumdb.sql
```

you can also create a file that creates the database and restores the data:
```sql
pg_dump --column-inserts --create -f backup_forumdb.sql forumdb
```

if you can't find your table with select statements, and must use `<schema>.<table>` to access the table, you can use the following command on your logegd in user to fix this.

```sql
 SELECT pg_catalog.set_config('search_path', 'public,
"$user"', false);
```

```bash
# only dump database schema
$ pg_dump -s -f database_structure.sql forumdb
# only dump database content
$ pg_dump -a -f database_content.sql forumdb
```

You can use the `-t` flag to only baskup specific tables.
Use `-T` to exclude a table.
use `-Z` to zip the backup.

Specify the number of paralel processes with `-j <number>`. 
It uses max 1 process per table.
So don't use 100 processes for a 6 table database.
works for creating backups and restoring from backups.

## using cron to automate backups

open te cron file: 
```bash
crontab -e
# add backup line to the file
30 23 * * * pg_dump -Fc -f /backup/forumdb.backup -U forum forumdb
```

It's possible to make backups for every day without overriding by creating
a bash script that makes a directory for every date.
Then execute the script with a cron job.

There are beter options available.