In order to test WCDB's performance, we benchmark it against other well-established database implementations. We compare WCDB against FMDB with builtin SQLite3. 

Also, we push the code of benchmark to the repo of WCDB so that you can do your own benchmark.

Benchmark is based on the following principles:

1. All tests are performed on the same device, and the device does not perform other high-performance loss tasks at the same time.
2. The sample size of the test is "large enough".
3. All tests are performed in Release scheme and without xcode debugging.
4. Choose 5 result of the benchmark and the average result is in ± 5% of the each result.
5. The database is completely closed and then opened for testing to avoid the effects of cache .
6. ...

Unless otherwise noted, SQLite configuration are WAL mode, 2000 bytes cache size and 4 kb page size :

* `PRAGMA cache_size=-2000`
* `PRAGMA page_size=4096`
* `PRAGMA journal_mode=WAL`

The test table contains an integer and a binary data: `CREATE TABLE benchmark (key INTEGER, value BLOB)`, and the binary data length is 100 bytes.

The data in this document are the average of iOS benchmarks, and all data is rounded to take three significant digits. Raw data and macOS data please refer to [Benchmark raw result][Benchmark-Result].

## 1. Baseline

#### 1.1 Read

**Read Operation Performance Test**: This test takes all the data from the database and assembles it into object.

![](assets/benchmark/baseline_read.png)

#### 1.2 Write

**Write Operation Performance Test**: This test is to insert the objects' data into the database (without transaction).

![](assets/benchmark/baseline_write.png)

#### 1.3 Batch Write

**Batch Write Performance Test**: This test is to insert the objects' data into the database (with transaction).

![](assets/benchmark/baseline_batch_write.png)

The write and batch write performance of WCDB is  **28%** and **180%** better than FMDB, while the read peformance is **5%** inferior to FMDB.

For read operations, SQLite is so fast that the packaging layer will cost more. FMDB only do the simplest package, while WCDB contains ORM, WINQ and other operations. So the instructions of WCDB will be more than FMDB, then resulting in slightly worse performance than FMDB. But WCDB also through some optimization means to reduce this gap. For example, through the IMP call to call the function, part of the operation No-ARC and so on.

As for write operation, WCDB also do a lot of targeted optimization. For example, when the checkpoint operation is triggered in the WAL mode, it will not execute immediately. Instead, it will be done by a checkpoint thread, which reduces the time-consuming operation of a single operation.

## 2. Multithread

#### 2.1 Multithread Read-Read

**Multi-threaded Read-Read Performance Test **: This test will start two threads at the same time and both of them extract all the data from database into objects.

![](assets/benchmark/multithread_read_read.png)

#### 2.2 Multithread Read-Write

**Multi-threaded Read-Write Performance Test **: This test will start two threads at the same time. One of them extract all the data from database into objects and the other batch inserts the objects' data into database.

![](assets/benchmark/multithread_read_write.png)

#### 2.3 Multithread Write-Write

**Multi-threaded Write-Write Performance Test **: This test will start two threads at the same time and both of them batch inserts objects' data into database.

![](assets/benchmark/multithread_write_write.png)

WCDB multi-threaded read-read and multi-threaded read-write operation performance is **62%** better than FMDB.

FMDB return error SQLITE_BUSY in the multi-threaded write test. So it can't be compared. Based on SQLite, WCDB multi-threaded write-write operation is also a serial implementation, but no error caused by the operation.

## 3. Initialization

**Initialize Performance Test**: This test creates an SQLite connection and run the most basic configuration for it. SQLite initialization speed will increase according to the number of tables.

![](assets/benchmark/initialization.png)

With WCDB's optimization, the initialization performance is **107%** better than FMDB.

## 4. Different Configurations

#### 4.1 Cipher Read

**Encrypted Database Read Test**: This test is based on Baseline Read and the database is encrypted.

![](assets/benchmark/cipher_read.png)

#### 4.2 Cipher Write

**Encrypted Database Write Test**: This test is based on Baseline Write and the database is encrypted.![](assets/benchmark/cipher_write.png)

The encryption operation will increase the performance loss of **28%** and **26%** respectively for read and write.

#### 4.3 Sync Write

**Database Synchronization Write Test**: This test is based on Baseline Write and database is synchronized to write to disk every time it is written, that is, add the following configuration:

* `PRAGMA synchronous=FULL`
* `PRAGMA checkpoint_fullfsync=1`
* `PRAGMA fullfsync=1`

![](assets/benchmark/sync_write.png)

Synchronous write operations can significantly reduce the performance of write operations, but for data stability has a strong protective effect, can reduce the **50%** database damage rate. Recommended for important database open.

## Custom Build Specifications

We also provide benchmark code for developers to modify parameters or add other benchmarks to repeat verification performance.

The benchmark code is located in the source of the `apple/benchmark/` directory, run as follows:

1. Install [Carthage][Carthage]. Since the benchmark contains a test for FMDB, you need to install FMDB via carthage.
2. Open the`apple/benchmark/WCDB-benchmark.xcodeprj`. There is four targets: `Benchmark-WCDB-macOS`, `Benchmark-FMDB-macOS`, `Benchmark-WCDB-iOS`, `Benchmark-FMDB-iOS`. Run as you need.
3. Change the parameters in `apple/benchmark/supporting/iOS/Config.plist` or` apple/benchmark/supporting/macOS/Config.plist` to run different tests.

[Carthage]: https://github.com/Carthage/Carthage#installing-carthage
[Benchmark-Result]: https://github.com/Tencent/wcdb/tree/dev/apple/benchmark/result