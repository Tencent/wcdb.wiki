WCDB 的最基础的调用过程大致分为三个步骤：

1. 模型绑定
2. 创建数据库与表
3. 操作数据

# 模型绑定
在WCDB内，ORM（Object Relational Mapping）是指

- 将一个C++的类或结构体，映射到数据库的表和索引；
- 将类或结构体的成员变量，映射到数据库表的字段；

这一过程。通过ORM，可以达到直接通过C++对象或结构体进行数据库操作，省去拼装过程的目的。

对于已经存在的 `Sample` 类：

```c++
// Sample.hpp
class Sample {
// 只支持绑定 public 的成员变量
public:
    Sample();//必须要有默认构造函数
    Sample(int identifier, const std::string& content);//非必须实现的构造函数，只是为了演示方便
    int identifier;
    std::string content;
};
```

可通过 WCDB 的内建的宏将 `Sample` 类的 `identifier` 和 `description` 两个变量绑定到了表中同名字段：

```c++
// Sample.hpp
class Sample {
public:
    Sample();//必须要有默认构造函数
    Sample(int identifier, const std::string& content);//非必须实现的构造函数，只是为了演示方便
    int identifier;
    std::string content;
    WCDB_CPP_ORM_DECLARATION(Sample)
};

// Sample.cpp
WCDB_CPP_ORM_IMPLEMENTATION_BEGIN(Sample)
WCDB_CPP_SYNTHESIZE(identifier)
WCDB_CPP_SYNTHESIZE(content)
WCDB_CPP_ORM_IMPLEMENTATION_END
```

这部分代码基本都是固定模版，暂时不用理解其每一句的具体含义，我们会在[模型绑定][Cpp-Object-Relational-Mapping]一章中进行进一步介绍。

# 创建数据库与表
**One line of code** 是 WCDB 接口设计的一个基本原则，绝大部分的便捷接口都可以通过一行代码完成。

### 创建数据库对象

```c++
WCDB::Database database("~/Intermediate/Directories/Will/Be/Created/sample.db");
```

WCDB 会在创建数据库文件的同时，创建路径中所有未创建文件夹。

### 创建数据库表

```c++
// 以下代码等效于 SQL：CREATE TABLE IF NOT EXISTS sampleTable(identifier INTEGER, description TEXT)
bool ret = database.createTable<Sample>("sampleTable");
```

对于已进行模型绑定的类，同样只需一行代码完成。

# 操作数据
基本的增删查改同样是 **One line of code**

### 插入操作

```c++
//Prepare data
Sample object(1, "sample_insert");
//Insert
// 以下代码等效于 SQL：INSERT INTO sampleTable(identifier, content) VALUES(1, sample_insert)
ret &= database.insertObjects<Sample>(Sample(1, "sample_insert"), "sampleTable");
```

### 查找操作

```c++
// 以下代码等效于 SQL：SELECT identifier, content from sampleTable
WCDB::OptionalValueArray<Sample> objects = database.getAllObjects<Sample>("sampleTable");
```

### 更新操作

```c++
//Prepare data
Sample updateObject(0, "sample_update");
//Update
// 以下代码等效于 SQL：UPDATE sampleTable SET content = sample_update WHERE identifier > 0
ret &= database.updateObject(updateObject,
                             WCDB_FIELD(Sample::content),
                             "sampleTable",
                             WCDB_FIELD(Sample::identifier) > 0);
```

> 类似 `WCDB_FIELD(Sample::identifier) > 0` 的语法是 WCDB 的特性，它能通过 C++ 语法来进行 SQL 操作，我们将在[语言集成查询][C++-WCDB-Integrated-Language-Query]一章中进行进一步的介绍。

### 删除操作

```c++
// 以下代码等效于 SQL：DELETE FROM sampleTable
ret &= database.deleteObjects("sampleTable");
```

# 更多教程

本章简单介绍了 WCDB 进行操作的过程，并展示了基本的用法。
后续将对里面的逐个细节进行详细介绍。建议**按照顺序阅读基础教程部分**，而进阶教程则可以按照个人需求选择阅读。

[C++-WCDB-Integrated-Language-Query]: C++-%e8%af%ad%e8%a8%80%e9%9b%86%e6%88%90%e6%9f%a5%e8%af%a2
[C++-Object-Relational-Mapping]: C++-%e6%a8%a1%e5%9e%8b%e7%bb%91%e5%ae%9a
