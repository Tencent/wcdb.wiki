本文介绍对性能数据、SQL执行、错误信息的监控，以及对错误处理信息的处理。

# 全局监控

开发者可以注册全局监控，获取性能数据、SQL的执行及报错信息。

### 性能监控

以下是性能监控的示例代码：

```swift
//全局监控
Database.globalTrace(ofPerformance: { (path, handleId, sql, cost) in
    print("The handle with id \(handleId) at path \(path) takes \(cost) seconds to execute sql \(sql)");
})
//监控单个数据库
database.trace(ofPerformance: { (path, handleId, sql, cost) in
    print("The handle with id \(handleId) at path \(path) takes \(cost) seconds to execute sql \(sql)");
})
```

性能数据会以 事务 为单位体现在监控中。对于没有手动启用事务的操作，单次操作就是一个事务。

> WCDB Swift 默认不开启性能监控。

### SQL 监控

以下是 SQL 监控的示例代码：

```swift
//全局监控
Database.globalTrace(ofSQL: { (path, handleId, sql) in
    print("The handle with id \(handleId) at path \(path) executed sql \(sql)");
})
//监控单个数据库
database.trace(ofSQL: { (path, handleId, sql) in
    print("The handle with id \(handleId) at path \(path) executed sql \(sql)");
})
```

每一条执行的 SQL 都会毫无遗漏的在监控中体现。**对于熟悉 SQLite 的开发者，可以通过该接口确认操作执行的 SQL 与期望是否一致**。

> WCDB Swift 默认不开启 SQL 监控。

### 错误监控

以下是错误监控的示例代码：

```swift
//全局监控
Database.globalTrace(ofError: { (error: WCDBError) in
    assert(error.level != .Fatal)
    print(error)
})
//监控单个数据库
database.trace(ofError: { (error: WCDBError) in
    assert(error.level != .Fatal)
    print(error)
})
```

每一个错误信息都会在监控中体现，并且在出错时同步回调到监控接口。开发者可以注册该接口将错误输出到日志，和上报到后台进行监控。

所有错误都是 `Error` 类型，它会包含了`error level`、`code`、`extended code`、`message`、 `tag`、`path` 、`SQL` 等相关信息，以便于调试、统计归类和发现问题，其中错误码主要是[SQLite的错误码][SQLite-Rescode]。

错误监控其实也作为 WCDB 的**日志输出接口**，输出一些数据库的内部关键状态，只不过传出的 `Error` 的 `level`为`Notice`、`Ignore`或`Debug`。

> WCDB 默认开启错误监控，以便于开发者发现错误。上述示例代码就是 WCDB  内错误监控的默认实现。

### 错误处理

除了上述的错误监控，错误还会从函数声明包含 `throws` 中产生。

```swift
do {
    try database.insert(objects: object, intoTable: "non-existent-table")
}catch let error as WCDB.WCDBError {
    print(error)
}
```

[SQLite-Rescode]: http://www.sqlite.org/rescode.html
