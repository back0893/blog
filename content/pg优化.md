---
title: pg优化
date: 2026-11-04
tags: [pg, db]
draft: false
---


# 索引理解
PostgreSQL 中建立索引，默认是针对指定的一个或多个索引键列/表达式，创建一棵 B-tree 数据结构；叶子节点存储索引键、指向表行的 TID，可能还有 INCLUDE 附加列。索引可以只覆盖部分行，也可以不是 B-tree 类型。

# 慢sql优化

## 一、原 SQL

```sql
SELECT
    count(user_id)
FROM
    task
WHERE
    is_deleted = 0
GROUP BY
    user_id
HAVING
    COUNT(*) FILTER (WHERE `status` = 2) > 0
    AND COUNT(*) FILTER (WHERE `status` = 1 OR `status` = 3 OR `status` = 4)<10
```


## 二、原 SQL 的语义（本次讨论最关键的一段）

**一句话：按用户切成组，`HAVING` 决定哪些组有资格输出，输出的是「该用户全部未删除任务的条数」。**

### 2.1 执行顺序

| 步骤 | 做什么 | 测试环境 EXPLAIN 对应 |
|---|---|---|
| ① `WHERE` | 只留 `is_deleted = 0` 的行 | `Seq Scan` → 831 行进来，`Rows Removed by Filter: 1287` |
| ② `GROUP BY` | 按 `user_id` 切组，**同时算好全部聚合值**：`count(user_id)`、两个 `FILTER count` | `HashAggregate / Group Key: user_id` → 15 个组 |
| ③ `HAVING` | 拿②算好的两个 `FILTER` 值做布尔判断，整组留 or 整组扔 | `Rows Removed by Filter: 14` |
| ④ `SELECT` | 把活下来的组的 `count(user_id)` 投影出来 | `actual rows=1` |


### 2.2 三个「过滤」完全不同

| 写法 | 作用对象 | 是否删输入行 | 是否影响 `count(user_id)` |
|---|---|---|---|
| `WHERE is_deleted = 0` | 表里的**行** | ✅ 真删 | ✅ 影响 |
| `COUNT(*) FILTER (WHERE status = 2)` | **该聚合自己的累加器** | ❌ 只决定「这行给这个 count 加 0 还是加 1」 | ❌ **完全不影响** |
| `HAVING ...` | **整个组** | ❌ 整组留或扔 | ❌ 不改已算好的值 |

`FILTER (WHERE ...)` 里那个 `WHERE` 是最大的障眼法：它是聚合函数内部的行级开关，不是表过滤。扫到一条 `status = 5` 时，它只给 `FILTER(2)` 累加器加 0，**这一行照样被 `count(f_user_id)` 加 1**。

`HAVING` 面对的是已经算完的**三个数字**，面前已经没有一行行数据，物理上不具备「把组内不合格的行剔掉」的能力。

### 2.3 结果信息放在两个地方

- **结果行数** = 命中用户数
- **列里的值** = 每个命中用户 `is_deleted=0` 的**全部任务条数**（含 status 1/5/7 等无关状态）

### 2.4 极端例子

用户 A：`1 条 status=2` + `10000 条 status=5`

| 累加器 | 值 |
|---|---|
| `count(user_id)` | **10001**（含那 10000 条） |
| `FILTER(status=2)` | 1 > 0 ✅ |
| `FILTER(1/3/4)` | 0 < 10 ✅ |

HAVING 保留整组 → 输出一行，列值 **10001**。那 10000 条 status=5 **没有被 HAVING 过滤掉**，它们所在的组被保留了，只是安静地被 count 计了 10000 次。

「被 HAVING 过滤」只在**整组都没有 status=2** 时成立 —— 那是整组消失，不是组内删行；且这种情况下两种写法都不输出，不产生差异。**差异只发生在组被保留、也就是唯一有人去读列值的时候。**

## 三、为什么最终没有改写 SQL
1. WHERE 中添加 `status in (1,2,3,4)`，但是会改变原本的sql含义，在极端情况下，会导致结果和源sql的结果不一致。
**最终决策：调用方依赖原 SQL 的列值语义，不能随便改 SQL → 放弃全部改写，走纯索引路线。**

## 四、最终索引方案

### 4.1 ❌ 先排除一个会算错结果的写法

```sql
-- 禁止用于原 SQL
CREATE INDEX ... ON task (user_id, status)
WHERE is_deleted = 0 AND status IN (1,2,3,4);
```

部分索引物理上决定哪些行进索引，PG 选中它就认为索引里已是全部合格数据，不会再回表补齐。原 SQL 的 `count(user_id)` 需要统计含 1/2/3/4 的全部行 → **列值直接算错**，正好踩中第二/三节的语义。

> **铁律：不改 SQL 时，部分索引谓词只能包含 SQL `WHERE` 已有的条件，一个都不能多。** 原 SQL 只有 `is_deleted = 0`，谓词就只能是它。

### 4.2 ✅ 最终采用（PG 11+）

```sql
CREATE INDEX CONCURRENTLY idx_task_active_user_status
ON task (user_id) INCLUDE (status)
WHERE is_deleted = 0;
```

| 部件 | 对应原 SQL | 作用 |
|---|---|---|
| `WHERE is_deleted = 0` | 唯一的 WHERE 条件 | 只装未删除行，软删行不进索引；**不限 status**，所有状态都在 → `count(user_id)` 输入行一条不少 ✅ |
| 键列 `user_id` | `GROUP BY user_id` + `count(user_id)` | 索引天然按 user 有序 → 直接喂 `GroupAggregate`，**免 Sort、免大 HashAggregate** |
| `INCLUDE (status)` | 两个 `FILTER` 判断 | 列值从索引叶子页读取，**不回堆**；不做索引条件，放 INCLUDE 比放键列更小、维护更便宜 |
| `is_deleted` 不入库 | — | 谓词已保证全是 0，查询也不投影它 |


