## Installation

Installation can be found at [README][README]

## Object Relational Mapping(ORM)

In WCDB, ORM means

- Map a objc class to the table and the indexes;
- Map a class property to the column of table;

So that you can operate the database without the glue code.

Here is the same code:

```objective-c
//Message.h
@interface Message : NSObject <WCTTableCoding>

@property int localID;
@property(retain) NSString *content;
@property(retain) NSDate *createTime;
@property(retain) NSDate *modifiedTime;
@property(assign) int unused; //You can just define the properties you need

WCDB_PROPERTY(localID)
WCDB_PROPERTY(content)
WCDB_PROPERTY(createTime)
WCDB_PROPERTY(modifiedTime)

@end
```

```objective-c
//Message.mm
@implementation Message

WCDB_IMPLEMENTATION(Message)
WCDB_SYNTHESIZE(Message, localID)
WCDB_SYNTHESIZE(Message, content)
WCDB_SYNTHESIZE(Message, createTime)
WCDB_SYNTHESIZE(Message, modifiedTime)

WCDB_PRIMARY(Message, localID)

WCDB_INDEX(Message, "_index", createTime)

@end
```

The process of ORM binding for an existing ObjC class is as follows:

* Add `#import <WCDB/WCDB.h>` at the top of your source code and make the class confirm to `WCTTableCoding` protocol.
* Use `WCDB_PROPERTY` macro in your header file to declare the property that need to be bound to the database column.
* Use `WCDB_IMPLEMENTATION` macro in your source file to define the class that need to be bound to the database table.
* Use `WCDB_SYNTHESIZE` macro in your source file to define the property that need to be bound to the database column.

With this simple code, you are done from ORM. Both these macros are similar to the code to define an objc class, which makes it easy to rememeber.

In addition, WCDB also provides a number of optional macros for defining database indexes, constraints, etc:

- `WCDB_PRIMARY` is used to define the primary key.
- `WCDB_INDEX` is used to define the index.
- `WCDB_UNIQUE` is used to define the unique constraint.
- `WCDB_NOT_NULL` is used to define the not-null constraint.
- ...

Then, all you need to do is to call `createTableAndIndexesOfName:withClass:` to create the table and indexes.

```objective-c
WCTDatabase *database = [[WCTDatabase alloc] initWithPath:path];
/*
 CREATE TABLE messsage (localID INTEGER PRIMARY KEY,
						content TEXT,
						createTime BLOB,
						modifiedTime BLOB)
 */
BOOL result = [database createTableAndIndexesOfName:@"message"
                                          withClass:Message.class];
```

It will create the table and indexes according to your ORM definition.

**For more information about ORM definitions, please refer to: TODO**

## CRUD

Thanks to the definition of ORM, CRUD operation can be done through object directly by `WCTDatabase` and `WCTTable`.

```objective-c
//Create
Message *message = [[Message alloc] init];
message.localID = 1;
message.content = @"Hello, WCDB!";
message.createTime = [NSDate date];
message.modifiedTime = [NSDate date];
/*
 INSERT INTO message(localID, content, createTime, modifiedTime) 
 VALUES(1, "Hello, WCDB!", 1496396165, 1496396165);
 */
BOOL result = [database insertObject:message
                                into:@"message"];
```

```objective-c
//Delete
//DELETE FROM message WHERE localID>0;
BOOL result = [database deleteObjectsFromTable:@"message"
                                         where:Message.localID > 0];
```

```objective-c
//Update
//UPDATE message SET content="Hello, Wechat!";
Message *message = [[Message alloc] init];
message.content = @"Hello, Wechat!";
BOOL result = [database updateTable:@"message"
                       onProperties:Message.content
                         withObject:message];
```

```objective-c
//Retrieve
//SELECT * FROM message ORDER BY localID
NSArray<Message *> *message = [database getObjectsOfClass:Message.class
                                                fromTable:@"message"
                                                  orderBy:Message.localID.order()];
```

`WCTTable` is equivalent to `WCTDatabase` with table name and binding class. 

```objective-c
WCTTable *table = [database getTableOfName:@"message"
                                 withClass:Message.class];
//Retrieve
//SELECT * FROM message ORDER BY localID
NSArray<Message *> *message = [table getObjectsOrderBy:Message.localID.order()];
```

**For more information about CRUD, please refer to: TODO**

## Transaction

Transaction can be run by two different ways. One way is `runTransaction:`, as follows:

```objective-c
BOOL commited = [database runTransaction:^BOOL {
	[database insertObject:message into:@"message"];
	return YES; //return YES to commit transaction and return NO to rollback transaction.
}];
```

This simple way requires the database to be done in a BLOCK.

The other is to get the `WCTTransaction`, as follows:

```objective-c
WCTTransaction *transaction = [database getTransaction];
BOOL result = [transaction begin];
[transaction insertObject:message into:@"message"];
result = [transaction commit];
if (!result) {
    [transaction rollback];
    NSLog(@"%@", [transaction getError]);
}
```

`WCTTransaction` can be passed between classes or functions. So it's a more flexible way.

**For more information about Transaction, please refer to: TODO**

## WINQ

**W**CDB **In**tegrated **Q**uery(**WINQ**,  pronounced 'wink') is a native data querying capabilities within WCDB, which is implemented by C++.

In the tranditional way, developers usually stitch the sql string manually, which is cumbersome, error-prone, and hard to debug. In addition, there is danger of being injected.

Since query language is intgrated into WCDB as C++ funcation, developers can run SQL likes calling a funcation. With the code prompt of IDE and syntax check of compiler, this procedure can be much more easy.

### Mapping to column and operator

For a class with ORM binding, developers can get the mapping to column through `className.propertyName` . So that they can write the condition, order, filter SQL using this.

```objective-c
/*
 SELECT MAX(createTime), MIN(createTime)
 FROM message
 WHERE localID>0 AND content IS NOT NULL
 */
[database getObjectsOnResults:{Message.createTime.max(), Message.createTime.min()}
                    fromTable:@"message"
                        where:Message.localID > 0 && Message.content.isNotNull()];
```

```objective-c
/*
 SELECT DISTINCT localID
 FROM message
 ORDER BY modifiedTime ASC
 LIMIT 10
 */
[database getObjectsOnResults:Message.localID.distinct()
                    fromTable:@"message"
                      orderBy:Message.modifiedTime.order(WCTOrderedAscending)
                        limit:10];
```

```objective-c
/*
 DELETE FROM message
 WHERE localID BETWEEN 10 AND 20 OR content LIKE 'Hello%'
 */
[database deleteObjectsFromtable:@"message"
                           where:Message.local.between(10, 20) 
 								 || Message.content.like("Hello%")];
```

The syntax of WINQ include  include but are not limited to the following:

- Unary operator: +, -, !, etc
- Binary operator: ||, &&, +, -, *, /, |, &, <<, >>, <, <=, ==, !=, >, >=, etc
- Range comparison: IN, BETWEEN, etc
- String match: LIKE, GLOB, MATCH, REGEXP, etc
- Aggregate Functions: AVG, COUNT, MAX, MIN, SUM, etc
- ...

### Column combination

Multiple columns can be combined by curly braces`{}`。

```objective-c
/*
 SELECT localID, content
 FROM message
 */
[database getAllObjectsOnResults:{Message.localID, Message.content}
 					   fromTable:@"message"];
```

```objective-c
/*
 SELECT *
 FROM message
 ORDER BY createTime ASC, localID DESC
 */
[database getObjectsOfClass:Message.class 
				  fromTable:@"message" 
				    orderBy:{Message.createTime.order(WCTOrderedAscending),  Message.localID.order(WCTOrderedDescending)}];
```

### AllProperties

In the above combination, the syntax of curly braces `{}` is the implicit initialization of `std::list` in C ++. And `className.AllProperties` is used to get the list of all field mappings defined by the class.

```objective-c
/*
 SELECT localID, content, createTime, modifiedTime
 FROM message
*/
[database getAllObjectsOnResults:Message.AllProperties
 					   fromTable:@"message"];
```

### AnyProperty

`ClassName.AnyProperty` is the mapping of `*`  in SQL.

```objective-c
/*
 SELECT count(*)
 FROM message
 */
 [database getOneValueOnResult:Message.AnyProperty.count()
	  			  	 fromTable:@"message"];
```

WINQ contains almost all the SQL syntax of SQLite. Since the name of WINQ interface is simlilar to SQL syntax, **developers who are familiar with SQL can use WINQ without learning**.

**For more information about WINQ, please refer to: TODO**

## Advanced

### Encryption

WCDB provides sqlcipher-based database encryption

```objective-c
WCTDatabase *database = [[WCTDatabase alloc] initWithPath:path];
NSData *password = [@"MyPassword" dataUsingEncoding:NSASCIIStringEncoding];
[database setCipherKey:password];
```

### as Redirection

With the supportion of ORM, developers can extract an object from database directly. However, what we want is a combination instead of an exact column. For example:

```objective-c
NSNumber *maxModifiedTime = [database getOneValueOnResult:Message.modifiedTime.max()
                                                fromTable:@"message"];
Message *message = [[Message alloc] init];
message.createTime = [NSDate dateWithTimeIntervalSince1970:maxModifiedTime.doubleValue];
```

The code above get the newest modified time and create a new message based on it. In this case, you can use as redirect, which can redirect a result to a column.

```objective-c
Message *message = [database getOneObjectOnResults:Message.modifiedTime.max()
                    							   .as(Message.createTime)
                                         fromTable:@"message"];
```

With the syntax of `as(Message.createTime)`, you can finish the original task in one line of code.

### Chain call

WCDB provide the some class to achieve CRUD chain calls:

- `WCTInsert`
- `WCTDelete`
- `WCTUpdate`
- `WCTSelect`
- `WCTRowSelect`
- `WCTMultiSelect`

```objective-c
WCTSelect *select = [database prepareSelectObjectsOfClass:Message.class
                                                fromTable:@"message"];
NSArray<Message *> *objects = [[[select where:Message.localID > 0] 
                                	  orderBy:Message.createTime.order()] 
                               			limit:10].allObjects;
```

Since `where`, `orderBy`, `limit` return the `self` pointer, developers can write the query more flexibly.

With chain call interface, developers can get the cost of operation, get the error log and iterate the results.

```objective-c
//Error message
WCTError *error = select.error;
//Performance
int cost = select.cost;
//Iteration
Message *message;
while ((message = [select nextObject])) {
    //...
}
```

The tranditional interface is easy-to-use while the chaincall interface is flexible. Developers can make their own decision what to use.

**Note that the class of chain call is not thread-safe. For more informantion about Chain call, please refer to TODO**

### Cross-table query

Developers can use `WCTMultiSelect`  to extract objects from table with different class.

```objective-c
/*
 SELECT contact.nickname, contact_ext.headImg
 FROM contact, contact_ext
 WHERE contact.name==contact_ext.name
 */
WCTMultiSelect *multiSelect = [[database prepareSelectMultiObjectsOnResults:{
    Contact.nickname.inTable(@"contact"),
	ContactExt.nickname.inTable(@"contact_ext")
} fromTables:@[ @"contact", @"contact_ext" ]] where:Contact.name.inTable(@"contact") == ContactExt.name.inTable(@"contact_ext")];

while ((multiObject = [multiSelect nextMultiObject])) {
    Contact *contact = (Contact *) [multiObject objectForKey:@"contact"];
    ContactExt *contact = (ContactExt *) [multiObject objectForKey:@"contact_ext"];
    //...
}
```

### Global monitor

WCDB provides global monitoring of errors and performance that can be used to debug errors and performance.

```objective-c
//Error Monitor
[WCTStatistics SetGlobalErrorReport:^(WCTError *error) {
	NSLog(@"[WCDB]%@", error);
}];
```

```objective-c
//Performance Monitor
[WCTStatistics SetGlobalTrace:^(WCTTag tag, NSDictionary<NSString *, NSNumber *> *sqls, NSInteger cost) {
	NSLog(@"Database with tag:%d", tag);
	NSLog(@"Run :");
	[sqls enumerateKeysAndObjectsUsingBlock:^(NSString *sqls, NSNumber *count, BOOL *) {
		NSLog(@"SQL %@ %@ times", sqls, count);
	}];
	NSLog(@"Total cost %lld nanoseconds", cost);
}];
```

```objective-c
//SQL Execution Monitor
[WCTStatistics SetGlobalSQLTrace:^(NSString *sql) {
	NSLog(@"SQL: %@", sql);
}];
```

**For more about global monitor, please refer to TODO**

### Corruption recovery

WCDB contains a built-in recover kit to deal with the database corruption.

Developers need to backup the database meta information when the database is not corrupted as follows:

```objective-c
NSData *backupPassword = [@"MyBackupPassword" dataUsingEncoding:NSASCIIStringEncoding];
[database backupWithCipher:backupPassword];
```

Then call recover interface when the database corruption is detected:

```objective-c
//Since recovering is a long time operation, you'd better call it in sub-thread.
[view startLoading];
dispatch_async(DISPATCH_QUEUE_PRIORITY_BACKGROUND, ^{
	WCTDatabase *recover = [[WCTDatabase alloc] initWithPath:recoverPath];
	NSData *password = [@"MyPassword" dataUsingEncoding:NSASCIIStringEncoding];
	NSData *backupPassword = [@"MyBackupPassword" dataUsingEncoding:NSASCIIStringEncoding];
  	int pageSize = 4096;//Default to 4096 on iOS and 1024 on macOS.
	[database close:^{
		[recover recoverFromPath:path 
         			withPageSize:pageSize 
         			backupCipher:cipher 
         		  databaseCipher:password];
	}];
	[view stopLoading];
});
```

**For more information about the usage and theory of database recovery and repair kit 2.0, please refer toTODO**

[README]: https://github.com/Tencent/wcdb/blob/master/README.md