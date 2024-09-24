WCDB 的最基础的调用过程大致分为三个步骤：

1. 模型绑定
2. 创建数据库与表
3. 操作数据

# 模型绑定
在WCDB内，ORM（Object Relational Mapping）是指

- 将一个Java/Kotlin的类，映射到数据库的表和索引；
- 将Java/Kotlin类的属性，映射到数据库表的字段；

这一过程。通过ORM，可以达到直接通过Java/Kotlin对象进行数据库操作，省去拼装过程的目的。

对于已经存在的 `Sample` 类：

```java
//Java
public class Sample {
    public int id;
    public String content;
}
```

```kotlin
//Kotlin
class Sample {
    var id: Int = 0
    var content: String? = null
}
```

可通过`WCDBField`注解将 `Sample` 类的 `id` 和 `content` 两个属性绑定到了表中同名字段：

```java
//Java
@WCDBTableCoding
public class Sample {
    @WCDBField
    public int id;
    @WCDBField
    public String content;
}
```

```kotlin
//Kotlin
@WCDBTableCoding
class Sample {
    @WCDBField
    var id: Int = 0
    @WCDBField
    var content: String? = null
}
```

这部分代码基本都是固定模版，暂时不用理解其每一句的具体含义，我们会在[模型绑定][Java|Kotlin-Object-Relational-Mapping]一章中进行进一步介绍。

上述配置用到了注解，代码写好之后先编译一下让注解生效，再进行下面的操作。

# 创建数据库与表
**One line of code** 是 WCDB 接口设计的一个基本原则，绝大部分的便捷接口都可以通过一行代码完成。

### 创建数据库对象

```java
//Java
Database database = new Database("~/Intermediate/Directories/Will/Be/Created/sample.db");
```

```kotlin
//Kotlin
val database = Database("~/Intermediate/Directories/Will/Be/Created/sample.db")
```

WCDB 会在创建数据库文件的同时，创建路径中所有未创建文件夹。

### 创建数据库表

```java
// 以下代码等效于 SQL：CREATE TABLE IF NOT EXISTS sampleTable(identifier INTEGER, description TEXT)
//Java
database.createTable("sampleTable", DBSample.INSTANCE);
//Kotlin
database.createTable("sampleTable", DBSample)
```

对于已进行模型绑定的类，同样只需一行代码完成。

> 这里的`DBSample`是APT/KSP为配置了`@WCDBTableCoding`注解的ORM类生成的对应的DB工具类，写好ORM类之后，编译一下就可以生成。

# 操作数据
基本的增删查改同样是 **One line of code**

### 插入操作

```java
//Java
//Prepare data
Sample sample = new Sample();
sample.id = 1;
sample.content = "sample_insert";
//Insert
database.insertObject(sample, DBSample.allFields(), "sampleTable");
```

```kotlin
//Kotlin
//Prepare data
val sample = Sample()
sample.id = 1
sample.content = "sample_insert"
//Insert
database.insertObject(sample, DBSample.allFields(), "sampleTable")
```

### 查找操作

```java
//Java
List<Sample> samples = database.getAllObjects(DBSample.allFields(), "sampleTable");
```

```kotlin
//Kotlin
val samples = database.getAllObjects(DBSample.allFields(), "sampleYTable")
```

### 更新操作

```java
//Java
//Prepare data
Sample sample = new Sample();
sample.content = "sample_update";
//Update
//等效于 SQL：UPDATE sampleTable SET content='sampleTable' where id > 0
database.updateObject(sample, DBSample.content, "sampleTable", DBSample.id.gt(0));
```

```kotlin
//Kotlin
//Prepare data
val sample = Sample()
sample.content = "sample_update"
//Update
//等效于 SQL：UPDATE sampleTable SET content='sampleTable' where id > 0
database.updateObject(sample, DBSample.content, "sampleTable", DBSample.id.gt(0))
```

> 类似 `DBSample.id.gt(0)` 的语法是 WCDB 的特性，它能通过 Java/Kotlin 代码来构建 SQL 表达式，我们将在[语言集成查询][Java|Kotlin-WCDB-Integrated-Language-Query]一章中进行进一步的介绍。

### 删除操作

```java
//Java
database.deleteObjects("sampleTable");
```

```kotlin
//Kotlin
database.deleteObjects(" sampleTable")
```

# 更多教程

本章简单介绍了 WCDB Java/Kotlin 进行操作的过程，并展示了基本的用法。
后续将对里面的逐个细节进行详细介绍。建议**按照顺序阅读基础教程部分**，而进阶教程则可以按照个人需求选择阅读。

[Java|Kotlin-WCDB-Integrated-Language-Query]: Java|Kotlin-%e8%af%ad%e8%a8%80%e9%9b%86%e6%88%90%e6%9f%a5%e8%af%a2
[Java|Kotlin-Object-Relational-Mapping]: Java|Kotlin-%e6%a8%a1%e5%9e%8b%e7%bb%91%e5%ae%9a
