WCDB Swift is an easy-to-use, efficient and complete mobile database framework developed on top of SQLite and SQLCipher.

# Easy-to-use

**One line of code** is one of the basic principles of WCDB Swift design. Through modern database development model, it can reduce the amount of code developers need to write. Most of the CRUD operation can be completed in only a single line of code:

```swift
let objects: [Sample] = try database.getObjects(fromTable: myTable, 
                                                where: Sample.Property.identifier > 10)
```

1. **Object-relational Mapping**. Based on `Codable` protocol of Swift 4.0, data is directly exposed as objects and queryable by code.
2. **Generics and Pattern Matching**. The smart Swift's syntax allows the complex database operation to be presented concisely. As a result, code is not just easier to write, but easier to read and maintain as well.
3. **Language Integrated Query**。Combined with Swift's syntax, SQLs can be expressed not as pure strings, but as codes. With code tips and error correction, the efficiency of development can be greatly improved.

# Efficient

As a SQLite-based database framework, WCDB Swift **goes deep into its source code for performance optimization** to adapt to mobile development. For the common and expensive performance operation, such as batch insertion, also made targeted optimization.
As for multithreading, WCDB Swift can be both **thread-safely** and **concurrency**, which can further improve performance.

# Complete

WCDB Swift sums up common problems in practice and provides a more complete and comprehensive experience for database development:

1. **Cipher**. SQLCipher-based encryption for data security protection.
2. **Full Text Search**. WCDB Swift provides an easy-to-use FTS interface and contains a multi-lingual tokenizer to make searches more accurate.
3. **Anti-SQL-injection**. Language Integrated Query contains builtin anti-injection to avoid unexpected operations through SQL injection, such as injecting SQL from the input box.
4. **Column Upgrading**. With object-relational mapping, the definition of table with be exactly the same as the definition of the class. Developers have no need to manage the version of it.
5. **Corruption recovery**. Repair kit can do its utmost to export the damanged data while system error or disk failure happens.
