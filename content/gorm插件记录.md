---
title: GORM插件记录
date: 2026-11-26
tags: [Go, GORM]
draft: false
---

因为需要双写等操作,需要使用到gorm的插件-callback,用来在操作数据库时触发一些操作.

## 前置知识

### session
gorm的session是gorm的一个重要概念,不和数据库的session的概念相同,gorm的session更多是工厂方法,用来决定生成新的会话,包含的Statement或者其他配置应该生成,比如继承或者创建新的

### Statement
Statement是具体存放sql语句组成,比如查询,插入,更新等操作的值,和需要扫描等一个组织结构

### sql.Tx / sql.Conn 
真实的执行sql语句的对象,会执行从Statement获得sql语句,还会将扫描的结果扫描到Statement的Dest字段中


最后gorm的执行过程其实也就是在依据一定顺序执行statement的callbacks
以下就是一点典型的执行顺序
```
gorm:begin_transaction          ← BeginTransaction(db)
gorm:before_create              ← 你的 before hook
gorm:save_before_associations
gorm:create                     ← 真正 ExecContext 的地方
gorm:save_after_associations
gorm:after_create               ← 你的 after hook
gorm:commit_or_rollback_transaction
```

比如配置了`SkipDefaultTransaction=false`
```
func BeginTransaction(db *gorm.DB) {
    if !db.Config.SkipDefaultTransaction {
        if tx := db.Begin(); tx.Error == nil {
            db.Statement.ConnPool = tx.Statement.ConnPool // ★ 换的是 Statement
            db.InstanceSet("gorm:started_transaction", true) // 存进 Statement.Settings
        } else {
            db.AddError(tx.Error)
        }
    }
}
```
会在在执行过程中,替换掉执行sql的db链接,这样在同一个callback 链上传递的是db链接都是sql.Tx

### 编写自定义callback
依据上面的示例,可以编写自定义的callback,用来在操作数据库时触发一些操作.比如
    1. 读写分离
    ```
    db.Callback().Create().Before("gorm:query").Register("my:read", func(tx *gorm.DB) {
        // 读写分离 只换本次执行器，不污染根 DB
        tx.Statement.ConnPool = pickReadPool(tx.Statement.Context)
    })
    ```
    只需要在查询之前,将Statement的ConnPool设置为读取的db链接,就可以实现读写分离了.

    2. 双写
    ```
    db.Callback().Create().after("gorm:create").Register("my:write", func(tx *gorm.DB) {
        // 双写 在主表写入后 再写入影子表
        shadow := tx.Session(&gorm.Session{NewDB: true, SkipHooks: true})
        shadowTable:=tx.Statement.Table + "_shadow"
        shadow.Table(shadowTable).Create(tx.Statement.Dest)
    })
    只需要在写入主表后,将影子表的表名设置为影表名,就可以实现双写了.


## 结论
1. 理解session, Statement, sql.Tx / sql.Conn 的关系,就理解callback的执行逻辑
2. 使用callback可以实现一些自定义的操作,然后可以在callback中实现一些通用的全局操作
3. 如果只是想要对某个表或者model进行操作,可以使用表过滤或者在model上添加hook实现
