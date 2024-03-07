本文主要介绍如何对 WCDB Swift 特定的数据库进行基本的配置，而加密也是配置的其中较常用的一项。

配置主要用控制数据库操作的行为。WCDB Swift 对 SQLite 的数据库做了基本的配置，如 [`journal_mode`][SQLite-Pragma-Journal-Mode]、[`fullfsync`][SQLite-Pragma-Fullfsync] 等，以满足 WCDB Swift 的需求。同时，开发者也可以根据自己的需求，自定义配置项。

# 默认配置

WCDB Swift 提供的默认配置为：

1. `PRAGMA locking_mode="NORMAL"`
2. `PRAGMA synchronous="NORMAL"`
3. `PRAGMA journal_mode="WAL"`
4. `PRAGMA checkpoint_fullfsync=1`
5. `PRAGMA temp_store=1`
6. `SQLITE_DEFAULT_PAGE_SIZE=4096`
7. `SQLITE_DEFAULT_WAL_SYNCHRONOUS=1`
8. `SQLITE_DEFAULT_WAL_AUTOCHECKPOINT=0`
9. `SQLITE_DEFAULT_SYNCHRONOUS=1`
10. `SQLITE_DEFAULT_JOURNAL_SIZE_LIMIT=4194304`

# 加密

加密功能可通过 `setCipher(key:pageSize:)` 接口开启，其函数原型为：

```swift
// 该接口等同于配置 PRAGMA cipher="YourPassword"，PRAGMA cipher_page_size=4096
func setCipher(key optionalKey: Data?, // 密码
               pageSize: Int = 4096,   // 加密页大小
               cipherVersion: CipherVersion = .defaultVerion) // 创建数据库的SQLCipher的主版本
```

其中，`pageSize` 是加密的页大小参数，SQLCipher 在 iOS 上默认使用 4096，macOS 上默认使用 1024。而 WCDB Swift 则在所有平台上都适用 4096，以获得更好的性能。开发者一般不需要做特别的修改。对于在 macOS 上通过**其他方式创建的加密数据库**，在 WCDB Swift 使用时，可手动设置为 1024 以确保解密成功。更多关于 cipher_page_size 的信息，可以参考其[官方文档][SQLCipher-Pragma-Cipher-Page-Size]。

`cipherVersion`是创建数据库的 SQLCipher 的主版本，现在 SQLCipher 的主版本到 4 了，也是WCDB现在使用的默认版本。之前WCDB 1.x 版本使用的 SQLCipher 主版本是 3。不同的主版本使用的加密配置也是不一样的，要根据数据库创建时所用的SQLCipher版本来配置，才能打开数据库。更多关于 cipher_compatibility 的信息，可以参考其[官方文档][SQLCipher-Pragma-Cipher-Compatibility]。

> 如果开发者也不清楚实际的配置，可以通过`canOpen`接口来尝试多种配置。

```swift
let database = Database(at: filePath)
let password = "password".data(using: .ascii)

// 设置加密接口应在其他所有调用之前进行，否则会因无法解密而出错
database.setCipher(key: password)

assert(database.canOpen(), "Failed to decrypt database")
try database.insert(objects: object, intoTable: "sampleTable")
```

开启加密会有部分性能损耗，详情请参考 [Benchmark 与性能][Swift-Benchmark-And-Performance]一章。

>  值得注意的是，设置密码是一件很慎重的事情。对于已经创建且存在数据的数据库，无论是原本未加密想要改为加密，还是已经加密想要修改密码，都是成本非常高的操作，因此不要轻易使用。更多相关信息可以参考[官方文档][SQLCipher-Pragma-Rekey]。

# 自定义配置

除了上述配置，开发者还可以根据自己的需求，通过 `setConfig(named:with:orderBy:` 接口设置其他配置。详细的配置列表可以参考 [SQLite 的官方文档][SQLite-Pragma] 和 [SQLCipher 的官方文档][SQLCipher-Pragma]。

设置配置的接口函数原型如下：

```swift
func setConfig(named name: String, // 配置名称，同名的配置会互相覆盖
               withInvocation invocation: @escaping Config, // 数据库连接打开时的配置回调
               withUninvocation uninvocation: Config? = nil,//数据库连接关闭时的配置函数
               withPriority priority: ConfigPriority = ConfigPriority.default)
```

以下是设置配置的一个例子：

```swift
database.setConfig(named: "secure_delete", with: { (handle: Handle) throws in 
    let statementPragmaSecureDelete = StatementPragma().pragma(.secureDelete, to: true)
    try handle.exec(statementPragmaSecureDelete)
}, withUninvocation: nil withPriority: .low)
```

 


[SQLite-Pragma]: http://www.sqlite.org/pragma.html
[SQLite-Pragma-Journal-Mode]: http://www.sqlite.org/pragma.html#pragma_journal_mode
[SQLite-Pragma-Fullfsync]: http://www.sqlite.org/pragma.html#pragma_fullfsync
[SQLCipher-Pragma-Cipher-Page-Size]: https://www.zetetic.net/sqlcipher/sqlcipher-api/#cipher_page_size
[Swift-Benchmark-And-Performance]: Swift-Benchmark%e4%b8%8e%e6%80%a7%e8%83%bd
[SQLCipher-Pragma-Rekey]: https://www.zetetic.net/sqlcipher/sqlcipher-api/#rekey
[SQLCipher-Pragma]: https://www.zetetic.net/sqlcipher/sqlcipher-api/