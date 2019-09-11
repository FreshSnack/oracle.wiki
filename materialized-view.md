fast刷新的限制：
* 所有类型的快速刷新物化视图都必须满足的条件：
1. 物化视图不能包含对不重复表达式的引用，如SYSDATE和ROWNUM；
2. 物化视图不能包含对LONG和LONG RAW数据类型的引用。
* 只包含连接的物化视图：
1. 必须满足所有快速刷新物化视图都满足的条件；
2. 不能包括GROUP BY语句或聚集操作；
3. 如果在WHERE语句中包含外连接，那么唯一约束必须存在于连接中内表的连接列上；
4. 如果不包含外连接，那么WHERE语句没有限制，如果包含外连接，那么WHERE语句中只能使用AND连接，并且只能使用“＝”操作。
5. FROM语句列表中所有表的ROWID必须出现在SELECT语句的列表中。

```SQL
create materialized view MV_USER_COM
refresh fast on commit
as
select u.id,
       u.user_name,
       u.login_name,
       u.login_pwd,
       o.organ_code,
       o.organ_name,
       u.rowid      user_rowid,
       o.rowid      organ_rowid
  from sys_user u, sys_organ o
 where u.default_organ_id = o.id(+);
```
```SQL
drop materialized view MV_USER_COM
drop materialized view log on sys_organ
drop materialized view log on sys_user
create materialized view log on sys_user with rowid
create materialized view log on sys_organ with rowid
```

http://www.blogjava.net/allan-oy/articles/57769.html