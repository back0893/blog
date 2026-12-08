---
title: mysql和pg默认不同
date: 2026-12-07
tags: [mysql, pg]
draft: false
---

## pg的默认表现和mysql不同
1. order 没有时
- pg 没有就是不保证顺序，数据和索引是分离的，完全不保证顺序
- mysql 没有就是按照主键顺序，因为innodb是聚簇索引，数据本身就是按照主键顺序存储的

2. null 默认行为
- pg 对于null排序，asc是最后，但是pg可以 明确指定 nulls first 或者 nulls last
- mysql就是相反的 asc时在前

3. 字符串比较
- mysql不区分大小写，大小写不敏感
- pg区分大小写，大小写敏感

4. like/ESCAPE
- mysql使用 \` 转义字符 一般都不使用ESCAPE
- pg默认也是 \` ，但是推荐使用 `ESCAPE` 来显式指定转义字符

5. group by
- mysql 更加宽容，不在group by 中的字段也可以获得
- pg 严格要求在group by 中的字段，才能获得

6. 隐式类型转换
- mysql 会自动转换类型，有时候会索引失效
- pg 也会自动转换类型，但是严格

7. mvcc导致差异
- update更新时，mysql原地更新
- pg 会插入新版本的行，所以需要vacuum来清理旧版本的行

8. 注释差异
- mysql 注释是 跟随sql 语句的 使用 comment 跟随在ddl中
- pg 注释是需要单独使用comment 来添加，不能跟在ddl中