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
insert into forum.tags (tag,parent) values ('PostgreSQL',1);
select * from forum.tags order by pk;

with recursive tags_tree as (
	select tag, pk, 1 as level
	from forum.tags
	where parent is null
	union
	select tt.tag|| ' -> ' || ct.tag, ct.pk, tt.level + 1
	from forum.tags ct
	join tags_tree tt on tt.pk = ct.parent
)
select * from tags_tree order by level;
```

## tips

Create new empty table from existing table
```sql
create table new_catergories as select * from categories limit 0;
```

use all columns for a join:
```sql
select c.pk,c.title,p.pk,p.category,p.title from categories c,posts p where c.pk=p.category;
```

create a temp table
```sql
create temp table <query>
```

you can create a temp table based on another table with this:
```sql
create temp table t_categories as 
select * from forum.categories limit 0;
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
select c.pk, c.title, p.pk, p.category, p.title from categories c, posts p;
```

can also be done using `cross join`
```sql
select c.pk,c.title,p.pk,p.category,p.title from categories c CROSS JOIN posts p;
```

