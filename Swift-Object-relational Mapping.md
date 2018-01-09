Object-relational Mapping, referred to as ORM, form **a class or struct - table model** and **class or struct object - table** mapping by binding Swift class or struct to operate directly through the database object.

It can be divided into five parts:
* Column mapping
* Column constraints
* Index
* Table constraints
* Virtual table mapping

Since most of the code is a fixed template code, we will introduce file templates and code snippet templates at the end to simplify it.

# Column Mapping

It's implemented through `Codable` protocol of Swift 4.0. Here is an example code for column mapping:

```swift
class Sample: TableCodable {
    var identifier: Int? = nil
    var description: String? = nil
    var offset: Int = 0
    var debugDescription: String? = nil
        
    enum CodingKeys: String, CodingTableKey {
        typealias Root = Sample
        static let objectRelationalMapping = TableBinding(CodingKeys.self)
        case identifier = "id"
        case description
        case offset = "db_offset"
    }
}
```

1. Define an enum class named `CodingKeys` and make it conform to `String` and `CodingTableKey`.
2. Enum each property that needs to be bound.
  1. For the variable with different name from column name , you can alias it, such as `case identifier = "id"`.
  2. For the column that do not need to be bound, you can just skip them, such as `debugDescription`.
  3. For the variable name that is conflict with SQLite's reserved keyworks, you can alias it too, such as `offset`, which is one of the SQLite keywords.

> Even all properties need to bound, you must also enum each one of them, which is different from `Codable` in Swift. The `CodingKeys` will be used not only ORM, but also [WCDB language integrated query][Swift-WCDB-Integrated-Language-Query], which will be introduced in later chapter.

After column mapping, you should call `create(table:of:)` to create table based on this definition.

```swift
// The following code is equivalent to the SQL：CREATE TABLE IF NOT EXISTS sampleTable(id INTEGER, description TEXT, db_offset INTEGER)
try database.create(table: "sampleTable", of: Sample.self)
```

### The Column Type of Mapping

Not all types of variables support binding as column. WCDB Swift contains builtin support for common types, including:

| Type in Database     | Property Type                                  |
| :----- | :--------------------------------------- |
| 32-bit integer | `Bool`, `Int`, `Int8`, `Int16`, `Int32`, `UInt`, `UInt8`, `UInt16`, `UInt32` |
| 64-bit integer | `Int64`, `UInt64`, `Date`                |
| Float type    | `Float`, `Double`                        |
| String type  | `String`, `URL`                          |
| Binary type  | `Data`, `Array`, `Dictionary`, `Set`     |

> `Date` is stored as a timestamp and `Array` and `Dictionary` is stored as JSON.

For types that do not have builtin support, developers can define it manually. We'll go further in [Custom-ORM-Column-Type][Swift-Custom-ORM-Column-Type] chapter.

# Column Constraints

Column constraints are **optional funtion of `TableCodable`**, which can be optionally implemented or not. It's used to set up the constraints for a single column, such as primary key constraints, non-null constraints, unique constriants, default values and so on.

Here's an example code for column constraints:

```swift
class Sample: TableCodable {
    var identifier: Int? = nil
    var description: String? = nil
        
    enum CodingKeys: String, CodingTableKey {
        typealias Root = Sample
        static let objectRelationalMapping = TableBinding(CodingKeys.self)
        case identifier
        case description

        static var columnConstraintBindings: [CodingKeys: ColumnConstraintBinding]? {
            return [
                identifier: ColumnConstraintBinding(isPrimary: true),
                description: ColumnConstraintBinding(isNotNull: true, defaultTo: "defaultDescription"),
            ]
        }
    }

    var isAutoIncrement: Bool = false // Whether insert auto-incremently
    var lastInsertedRowID: Int64 = 0 // The auto-increment inserted value of primary key
}
```

The column constraints are implemented as mappings from column to constraints inside `CodingKeys`

The declaration of the `ColumnConstraintBinding`'s initialization function is as follows:

```swift
ColumnConstraintBinding(
    isPrimary: Bool = false, // Whether this column is the primary key. Only one primary key can exist in the column constraints.
    orderBy term: OrderTerm? = nil, // Whether this column is stored as ascending or descending, when it is the primary key, 
    isAutoIncrement: Bool = false, // Whether this column supports auto-increment When it is the primary key. Only integer can be defined as auto increment. 
    onConflict conflict: Conflict? = nil, // When this column is the primary key, what should database do on conflict?
    isNotNull: Bool = false, // Whether this column can be null. 该字段是否可以为空
    isUnique: Bool = false, // Whether this column is unique.
    defaultTo defaultValue: ColumnDef.DefaultType? = nil // What's the default value should be for this column?
)
```

The above constraints can be defined on demand or not defined.
After defined, you can also call `create(table:of:)` to create table based on this definition.

```swift
// The following code is equivalent to the SQL: CREATE TABLE IF NOT EXISTS sampleTable(identifier INTEGER PRIMARY KEY, description TEXT NOT NULL DEFAULT 'defaultDescription')
try database.create(table: "sampleTable", of: Sample.self)
```

### Auto Increment

For a column with `isPrimary:`, it can be inserted incrementally, while it can still be inserted non-incrementally.

When it need to be inserted incrementally, you should set `isAutoIncrement` of object to `true`. Then the largest value of the existing data + 1 will be used for the primary key.

```swift
let autoIncrementObject = Sample()
autoIncrementObject.isAutoIncrement = true

// Insert incrementally
try database.insert(objects: autoIncrementObject, intoTable: "sampleTable")
print(autoIncrementObject.lastInsertedRowID) // print 1

// Insert incrementally again
try database.insert(objects: autoIncrementObject, intoTable: "sampleTable")
print(autoIncrementObject.lastInsertedRowID) // print 2

// Insert non-incrementally
let specificObject = Sample()
specificObject.identifier = 10
try database.insert(objects: specificObject, intoTable: "sampleTable")
```

You can define `lastInsertedRowID` in your class to get the inserted value of primary key for auto-increment insertion.

> For a class that will be only inserted incrementally, without the need for specific insertion, you can set `isAutoIncrement` to `true` at definition. As an example: `var isAutoIncrement: Bool { return true }`

# Index

Indexes are **optional funtion of `TableCodable`**, which can be optionally implemented or not. It's used to define indexes for single or multiple columns. The indexed data will gain a better performance while selecting.

Here's an example code for index:

```swift
class Sample: TableCodable {
    var identifier: Int? = nil
    var description: String? = nil
    var multiIndexPart1: Int = 0
    var multiIndexPart2: Int = 0
        
    enum CodingKeys: String, CodingTableKey {
        typealias Root = Sample
        static let objectRelationalMapping = TableBinding(CodingKeys.self)
        case identifier
        case description
        case multiIndexPart1
        case multiIndexPart2

        static var indexBindings: [IndexBinding.Subfix: IndexBinding]? {
            return [
                "_uniqueIndex": IndexBinding(isUnique: true, indexesBy: identifier),
                "_descendingIndex": IndexBinding(indexesBy: description.asIndex(orderBy: .descending)),
                "_multiIndex": IndexBinding(indexesBy: multiIndexPart1, multiIndexPart2.asIndex(orderBy: .ascending))
            ]
        }
    }
}
```

The indexes are implemented as mappings from the subfix name of index to its index.
1. For an ordered indexed column, you can use `asIndex(orderBy:)` to specify it, such as `description.asIndex(orderBy: .descending)`.
2. For an unique index, you can use `isUnique:` specify it, such as `IndexBinding(isUnique: true, indexesBy: identifier)`.
3. For an index with multiple columns united, you can use `indexesBy:` specify them, such as `(indexesBy: multiIndexPart1, multiIndexPart2.asIndex(orderBy: .ascending))`.

> A full index name is the table name combined with the index subfix. As an example, the indexes of `sampleTable` are named "sampleTable_uniqueIndex", "sampleTable_descendingIndex" and "sampleTable_multiIndex".

After defined, you can also call `create(table:of:)` to create table based on this definition.

```swift
// The following code is equivalent to the SQL:
// CREATE TABLE IF NOT EXISTS sampleTable(identifier INTEGER, description TEXT, multiIndexPart1 INTEGER, multiIndexPart2 INTEGER)
// CREATE UNIQUE INDEX IF NOT EXISTS sampleTable_uniqueIndex on sampleTable(identifier)
// CREATE INDEX IF NOT EXISTS sampleTable_descendingIndex on sampleTable(description DESC)
// CREATE INDEX IF NOT EXISTS sampleTable_multiIndex on sampleTable(multiIndexPart1, multiIndexPart2 ASC)
try database.create(table: "sampleTable", of: Sample.self)
```

# Table Constraints

Table constraints are **optional funtion of `TableCodable`**, which can be optionally implemented or not. It's used to set up the constraints for multiple columns or table itself.

Here's an example for table constaints:

```swift
class Sample: TableCodable {
    var identifier: Int? = nil
    var multiPrimaryKeyPart1: Int = 0
    var multiPrimaryKeyPart2: Int = 0
    var multiUniquePart1: Int = 0
    var multiUniquePart2: Int = 0
        
    enum CodingKeys: String, CodingTableKey {
        typealias Root = Sample
        static let objectRelationalMapping = TableBinding(CodingKeys.self)
        case identifier
        case multiPrimaryKeyPart1
        case multiPrimaryKeyPart2
        case multiUniquePart1
        case multiUniquePart2

        static var tableConstraintBindings: [TableConstraintBinding.Name: TableConstraintBinding]? {
            let multiPrimaryBinding =
                MultiPrimaryBinding(indexesBy: multiPrimaryKeyPart1.asIndex(orderBy: .descending), multiPrimaryKeyPart2)
            let multiUniqueBinding =
                MultiUniqueBinding(indexesBy: multiUniquePart1, multiUniquePart2.asIndex(orderBy: .ascending))
            return [
                "MultiPrimaryConstraint": multiPrimaryBinding,
                "MultiUniqueConstraint": multiUniqueBinding
            ]
        }
    }
}
```

Table constrains are implemented as mapping from constraint names to constraints, including:
1. `MultiPrimaryBinding`: constraints for united primary key
2. `MultiUniqueBinding`: constraints for united unique column
3. `CheckBinding`: constraints for checking检查约束
4. `ForeignKeyBinding`: constraints for foreign key

Table constraints are defined in the same way as indexes. After defined, you can also call `create(table:of:)` to create table based on this definition.

```swift
// The following code is equivalent to the SQL:
//  CREATE TABLE IF NOT EXISTS sampleTable(
//      identifier INTEGER, 
//      multiPrimaryKeyPart1 INTEGER, 
//      multiPrimaryKeyPart2 INTEGER, 
//      multiUniquePart1 INTEGER, 
//      multiUniquePart1 INTEGER,
//      CONSTRAINT MultiPrimaryConstraint PRIMARY KEY(multiPrimaryKeyPart1 DESC, multiPrimaryKeyPart2),
//      CONSTRAINT MultiUniqueConstraint UNIQUE(multiUniquePart1, multiUniquePart2 ASC)
//  )
try database.create(table: "sampleTable", of: Sample.self)
```

# Virtual Table Mapping

Virtual table mapping is an **optional funtion of `TableCodable`**, which can be optionally implemented or not. It is used to set up the virtual table for full-text search and other features.

It's not need for ordinary table to do a virtual table mapping. Thus, we'll not talk about it until [Full-text Search][Swift-Full-Text-Search] chapter.

# Database Upgrade

While developing, columns may need to be upgraded after iterations, such as adding new columns, deleteing existing columns, adding new indexes and so on.
As for SQLite itself, it does not support to delete or rename columns. Also, adding new column should be considered for upgrading from different versions. However, both of these problems can be solve by ORM.

Thoughout the above four part, including column mapping, column constraints, index and table constraints, it's effective by calling `create(table:of:)`.
In fact, this interface will connect the ORM definition to table structure and up it to date.

As for column mapping:
1. For a column that exists in table but not in ORM, it will be ignored, which can be used to delete the columns.
2. For a column that exists in ORM but not in table, it will be added to table, which can be used to add new columns. 
3. For a column that need to be renamed, it can be remaped through alias.

> Ignoreing the column is actually different from deleting the column. The existing content in this column still persists in the table which will not results in a smaller file. In fact, as a continuous growth binary file, the only way to reclaim the space that database occupied is to export it to another database. But for the new inserted data, the ignored column will be null, which will not take visible impact on performance.

As for indexes, the unexisting indexes will be added to database.

> For the indexes that already exists in database but not in ORM, they will not be deleted by calling `create(table:of:)`. Developers should manually call `drop(index:)` interface to do so.

Here's an example for database upgrade:

In the first version, we define `Sample` as follows and create a `sampleTable` table according to it.

```swift
class Sample: TableCodable {
    var identifier: Int? = nil
    var description: String? = nil
    var createDate: Date? = nil
    
    enum CodingKeys: String, CodingTableKey {
        typealias Root = Sample
        static let objectRelationalMapping = TableBinding(CodingKeys.self)
        case identifier
        case description
        case createDate
    }
}

try database.create(table: "sampleTable", of: Sample.self)
```

The second version, `sampleTable` has been upgraded.

```swift
class Sample: TableCodable {
    var identifier: Int? = nil
    var content: String? = nil
    var title: String? = nil
    
    enum CodingKeys: String, CodingTableKey {
        typealias Root = Sample
        static let objectRelationalMapping = TableBinding(CodingKeys.self)
        case identifier
        case content = "description"
        case title
    }
    static var indexBindings: [IndexBinding.Subfix: IndexBinding]? {
        return [
            "_index": IndexBinding(indexesBy: title)
        ]
    }
}

try database.create(table: "sampleTable", of: Sample.self)
```

As you can see, by modifying the ORM and **calling `create(table:of:)` again**
1. `description` is renamed to `content` by the feature of alias.
2. The deleted `createDate` is ignored.
3. The new-added `title` is added to table.

# File Templates and Code Snippets

Since most of the code in ORM is a fixed template code, we provide file templates and code snippets to simplify this process.

File templates and code snippets is in the `tools/templates` of source code, which will be installed automatically while linking WCDB Swift.

### File Templates

After installed, in the menu of Xcode, developers can choose `File` -> `New` -> `File...` -> `TableCodable` to create a template file.
In the pop-up menu, type the file name, and select "Swift".
![TableCodableXctemplate][TableCodableXctemplate]

### Code Snippets

Type `TableCodableClass` in the source code and choose a code snippet.
![TableCodableSnippet][TableCodableSnippet]

> Although file templates and code snippets show the examples of `class`, actually, `struct` even `enum` can be bound.

[Codable]: https://developer.apple.com/documentation/foundation/archives_and_serialization/encoding_and_decoding_custom_types
[Swift-Custom-ORM-Column-Type]: Swift-Custom+ORM+Column+Type
[Swift-Full-Text-Search]: Swift-Full+Text+Search
[TableCodableXctemplate]: assets/swift/table_codable_xctemplate.gif
[TableCodableSnippet]: assets/swift/table_codable_snippet.gif
[Swift-WCDB-Integrated-Language-Query]: Swift-Language+Integrated+Query
