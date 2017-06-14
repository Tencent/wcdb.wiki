本教程适用于正在使用FMDB，并期望迁移到WCDB的开发者。

关于WCDB的安装使用，请参考[安装教程][Installation-tutorial]。

在阅读本教程前，建议先阅读[WCDB的基础教程][iOS-tutorial]。

# WCDB的优势

WCDB依托于微信上亿用户的场景，解决了许多在开发和线上遇到的共性问题。

- 易用。WCDB在开发的易用性上做了许多优化，使得从拼接SQL、获取数据、拼装Object的整个过程，只需要一行代码即可完成。
  - WINQ（WCDB语言集成查询）。通过WINQ，开发者不需要通过大量的代码来拼接SQL的字符串。
  - ORM（类绑定）。通过ORM，开发者可以将Objective-C的类和属性，绑定到数据库的表和字段，从而节省拼装类的胶水代码。
- 高效。
  - 多线程高并发。WCDB内置连接池，支持多个线程并发操作数据库，且开发者不需要关注使用过程的线程安全问题。
  - ORM优化。WCDB通过objc-runtime缓存了类属性getter/setter的函数指针，从而减少在拼装过程产生的性能损耗。
  - 源码优化。WCDB深入SQLite源码，对数据库启动过程和并发控制等都做了针对性地优化。
- 完整。WCDB对统计分析、数据库损坏修复、反注入、加密等各种场景都提供了对应的方案。

本教程介绍顺序参考自[FMDB的教程][FMDB-tutorial]，可对比阅读。若有未尽之处或在迁移过程遇到其他问题，可以给我们[提 Issue][Issue]。

# 教程

WCDB内主要有三个类：`WCTDatabase`、`WCTTable`和`WCTTransaction`，分别用于数据库、表和事务操作，它们的接口类似。

对于同一个路径的数据库，不同的`WCTDatabase`、`WCTTable`和`WCTTransaction`共享同一个WCDB核心，因此你可以在任意线程调用它们的接口，WCDB内部会自动完成线程安全和并发的任务。

## 创建数据库

`WCTDatabase`通过路径创建，同时该接口会自动创建路径中未创建的目录。

```objective-c
WCTDatabase* db = [[WCTDatabase alloc] initWithPath:path];
```

临时数据库可以创建在iOS/macOS的临时目录上

```objective-c
NSString *path = [NSTemporaryDirectory() stringByAppendingPathComponent:@"tmp.db"];
WCTDatabase* db = [[WCTDatabase alloc] initWithPath:path];
```

WCDB暂不支持创建内存数据库。由于移动平台的磁盘介质大多为SSD，在`mmap`下其性能不会比纯内存操作差太多。同时内存数据库会会占用大量内存，从而导致FOOM。如果有这个需求，欢迎给我们[提 issue][Issue]讨论。

# 打开数据库

WCDB会在第一次访问数据库时，自动打开数据库，不需要开发者主动操作。

同时，`canOpen`接口可用于测试数据库能否正常打开，`isOpened`接口可用于测试数据库是否已打开。

```objective-c
if (![db canOpen]) {
  NSLog(@"open failed");
}
```

# 访问数据库

开发者可以通过ORM绑定类字段，无需使用类似`intForColumnIndex`的接口手动提取。关于ORM请参考：[ORM使用方法][iOS-tutorial-ORM]。

开发者可以通过WINQ完成SQL，无需开发者拼接字符串。关于WINQ请参考：[WINQ使用方法][iOS-tutorial-WINQ]。

# 关闭数据库

开发者一般情况下无需手动关闭数据库，WCDB会自动管理这个过程。

- 对于某一个数据库，当没有对象引用其时，WCDB会自动关闭这个对象，并回收资源。
- 对于iOS平台，当内存不足时，WCDB会自动关闭空闲的SQLite连接，以节省内存。开发者也可以手动调用`[db purgeFreeHandles]`对单个数据库进行清理，或调用`[WCTDatabase PurgeFreeHandlesInAllDatabases]`清理所有空闲SQLite连接。

### 手动关闭数据库

FMDB支持在不同线程创建不同的FMDatabase对象以完成数据库并发，其对应就是每个线程一个SQLite连接。WCDB则在内部自动完成这个过程，不需要手动管理。

无论是哪种方式，都存在多线程关闭数据库的问题。即当一个线程执行关闭数据库，另一个线程还在继续执行SQL。

某些特殊的操作需要确保数据库完全关闭，例如移动、重命名、删除数据库等文件层面的操作。否则会导致数据库损坏。

WCDB提供了`close:`接口确保完全关闭数据库，不存在其他访问。

```objective-c
 [db close:^(){
    //do something on this closed database
 }];
```

# 事务

开发者可以通过`runTransaction:`接口和`WCTTransaction`两种方式执行事务，请参考：[Transaction使用方法][iOS-tutorial-Transaction]

# 多重语句和批处理

WCDB不支持多重语句。如需支持，欢迎给我们[提 issue][Issue].

WCDB对于涉及批量操作的接口，都有内置的事务。如`createTableAndIndexesOfName:withClass:`和`insertObjects:into:`等，这类接口通常不止执行一条SQL，因此WCDB会自动嵌入事务，以提高性能。

# 数据清理

FMDB内的数据清理是指，不要在SQL内直接拼接数据，而是用`?`的绑定参数代替。这种方式可以减少SQL的解析时间，同时防止SQL注入。

WCDB在WINQ内置了SQL注入保护，并且会在ORM层面完成绑定参数，因此开发者不需要关心这个问题。

# 线程安全

`WCTDatabase`、`WCTTable`和`WCTTransaction`的所有接口都是线程安全，并且支持并发的。

WCDB的连接池会根据数据库访问所在的线程、是否处于事务、并发状态等，自动分发合适的SQLite连接进行操作，并在完成后回收以供下一次再利用。



更多相关文档，请参考[wiki][wcdb-wiki]。



[FMDB-tutorial]: https://github.com/ccgus/fmdb#usage
[iOS-tutorial]: iOS-macOS-Tutorial
[Issue]: https://github.com/Tencent/wcdb/issues
[Installation-tutorial]: Home.md#%e5%ae%89%e8%a3%85
[iOS-tutorial-ORM]: iOS+macOS%e4%bd%bf%e7%94%a8%e6%95%99%e7%a8%8b#%e7%b1%bb%e5%ad%97%e6%ae%b5%e7%bb%91%e5%ae%9a%ef%bc%88ORM%ef%bc%89
[iOS-tutorial-WINQ]: iOS+macOS%e4%bd%bf%e7%94%a8%e6%95%99%e7%a8%8b#WINQ%ef%bc%88WCDB%e8%af%ad%e8%a8%80%e9%9b%86%e6%88%90%e6%9f%a5%e8%af%a2%ef%bc%89
[iOS-tutorial-Transaction]: iOS+macOS%e4%bd%bf%e7%94%a8%e6%95%99%e7%a8%8b#%e4%ba%8b%e5%8a%a1%ef%bc%88Transaction%ef%bc%89
[wcdb-wiki]: https://github.com/Tencent/wcdb/wiki