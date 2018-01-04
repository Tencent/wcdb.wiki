The basic calling process of WCDB can be roughly divided into three steps:

1. Object-relational Mapping
2. Database and Table Creation
3. Data Operation

# Object-relational Mapping

It's implemented through `Codable` protocol of Swift 4.0.

As for an existing `Sample` class:

```swift
class Sample {
    var identifier: Int? = nil
    var description: String? = nil
}
```

The following code will bind the `identifier` and `description` of `Sample` to the same name column in the table:

```swift
class Sample: TableCodable {
    var identifier: Int? = nil
    var description: String? = nil
    
    enum CodingKeys: String, CodingTableKey {
        typealias Root = Sample
        static let objectRelationalMapping = TableBinding(CodingKeys.self)
        case identifier
        case description
    }
}
```

It's basically a fixed template code that developers do not have to understand it at this time. We'll take a closer look at the [Object-relational Mapping][Swift-Object-Relational-Mapping] chapter.

# Database and Table Creation

** One line of code ** is a basic principle of WCDB interface design. Most of the convenient interface can be done by one line of code.

### Create A Database Object

```swift
let database = Database(withPath: "~/Intermediate/Directories/Will/Be/Created/sample.db")
```

WCDB will also creates all the unexisting folders in the path while creating the database file.

### Create A Table

```swift
// The following code is equivalent to th SQL：CREATE TABLE IF NOT EXISTS sampleTable(identifier INTEGER, description TEXT)
try database.create(table: "sampleTable", of: Sample.self)
```

For a bound class, table creation can also be done by one line of code.

# Data Operation

The basic CRUD is also **One line of code**.

### Insert

```swift
//Prepare data
let object = Sample()
object.identifier = 1
object.description = "sample_insert"
//Insert
try database.insert(objects: object, intoTable: "sampleTable")
```

### Select

```swift
let objects: [Sample] = try database.getObjects(fromTable: "sampleTable")
```

### Update

```swift
//Prepare data
let object = Sample()
object.description = "sample_update"
//Update
try database.update(table: "sampleTable",
                    on: Sample.Properties.description,
                    where: Sample.Properties.identifier > 0
                    with: object)
```

<!-- A syntax similar to `Sample.Properties.identifier> 0 'is a feature of WCDB that can be SQL-manipulated through Swift syntax as we will see in the chapter [Swift-WCDB-Integrated-Language-Query] Further introduction. -->

> A symtax similar to `Sample.Properties.identifier > 0` is a feature of WCDB called WINQ, which can manipulate the SQL through Swift syntax. We'll take a closer look at the [WCDB Integrated Language Query][Swift-WCDB-Integrated-Language-Query] chapter.

### Delete

```swift
try database.delete(fromTable: "sampleTable")
```

# More Tutorials

This chapter gives a brief introduction to WCDB Swift and shows the basic usage.

We will introduced the details at the following chapters. It is recommended to **read the basic tutorial section in order**, while advanced tutorials can choose to read based on your individual needs.

[Swift-WCDB-Integrated-Language-Query]: Swift-Language+Integrated+Query
[Swift-Object-Relational-Mapping]: Swift-Object-relational+Mapping
