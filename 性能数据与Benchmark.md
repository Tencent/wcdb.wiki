# 性能数据与benchmark

为了测试WCDB的性能数据，我们提供了benchmark，用于横向比较FMDB、纵向比较不同的参数配置，并可用于验证后续更多性能优化的效果。

我们同时将benchmark的代码上传到了WCDB的仓库，开发者也可自行修改参数或加入更多的benchmark。

Benchmark基于以下原则进行：

1. 所有测试都在同一个设备上进行，并且设备不同时进行其他高性能损耗的任务。
2. 测试的样本量“足够大”，以避免误差导致结果相差较大。
3. 所有测试均在Release且不连接Xcode调试的状态下进行。
4. 每个benchmark取5次与平均值的误差不超过±5%的结果。
5. 数据库完全关闭后再打开进行测试，以避免缓存影响结果。
6. ...

如无特殊说明，SQLite配置均为WAL模式、缓存大小2000字节、页大小4 kb：

* `PRAGMA cache_size=-2000`
* `PRAGMA page_size=4096`
* `PRAGMA journal_mode=WAL`

测试数据均为含有一个整型和一个二进制数据的表：`CREATE TABLE benchmark(key INTEGER, value BLOB)`，二进制数据长度为100字节。

本文档的数据均为iOS benchmark的平均值，所有数据四舍五入取三位有效数字。原始数据和macOS的数据请参考：[Benchmark原始数据][Benchmark-Result]

## 1. Baseline

#### 1.1 Read

**读操作性能测试**：该测试为从数据库中取出所有数据，并拼装为object。

<div style="float:left; width:150px; font-weight:bold">WCDB</div><div style="float:left; width:200px; text-align:right; padding:4px">1,160,000 ops/sec</div><div style="float:left; width:383px; background-color:#42A938"> </div><div style="float:none"> </div>

<div style="float:left; width:150px; font-weight:bold">FMDB</div><div style="float:left; width:200px; text-align:right; padding:4px">1,210,000 ops/sec</div><div style="float:left; width:400px; background-color:#E3C623"> </div><div style="float:none"> </div>

#### 1.2 Write

**写操作性能测试**：该测试为将object的数据不断插入到数据库中（不使用事务）。

<div style="float:left; width:150px; font-weight:bold">WCDB</div><div style="float:left; width:200px; text-align:right; padding:4px">17,800 ops/sec</div><div style="float:left; width:400px; background-color:#42A938"> </div><div style="float:none"> </div>

<div style="float:left; width:150px; font-weight:bold">FMDB</div><div style="float:left; width:200px; text-align:right; padding:4px">13,900 ops/sec</div><div style="float:left; width:312px; background-color:#E3C623"> </div><div style="float:none"> </div>

#### 1.3 Batch Write

**批量写操作性能测试**：该测试为将object的数据批量插入数据库（使用事务）。

<div style="float:left; width:150px; font-weight:bold">WCDB</div><div style="float:left; width:200px; text-align:right; padding:4px">458,000 ops/sec</div><div style="float:left; width:400px; background-color:#42A938"> </div><div style="float:none"> </div>

<div style="float:left; width:150px; font-weight:bold">FMDB</div><div style="float:left; width:200px; text-align:right; padding:4px">161,000 ops/sec</div><div style="float:left; width:141px; background-color:#E3C623"> </div><div style="float:none"> </div>

WCDB写操作和批量写操作的性能分别优于FMDB **28%**和 **180%**，而读操作则劣于FMDB **5%**。

对于读操作，SQLite速度很快，因此封装层的消耗会占比较多。FMDB只做了最简单的封装， 而WCDB还包括ORM、WINQ等操作，因此执行的指令会比FMDB多，从而导致性能稍差于FMDB。但WCDB也通过一些优化手段减少这种差距。例如，通过IMP指针调用函数、部分操作No-ARC等等。

而写操作，WCDB也做了许多针对性的优化。例如，WAL模式下写入操作触发checkpoint时，不立即执行checkpoint，而是由一个checkpoint线程来完成，从而减少单次操作的耗时等等。



## 2. Multithread

#### 2.1 Multithread Read-Read

**多线程读操作性能测试**：该测试同时启动两个线程，分别从数据库中取出所有数据，并拼装为object。

<div style="float:left; width:150px; font-weight:bold">WCDB</div><div style="float:left; width:200px; text-align:right; padding:4px">1,830,000 ops/sec</div><div style="float:left; width:400px; background-color:#42A938"> </div><div style="float:none"> </div>

<div style="float:left; width:150px; font-weight:bold">FMDB</div><div style="float:left; width:200px; text-align:right; padding:4px">1,800,000 ops/sec</div><div style="float:left; width:393px; background-color:#E3C623"> </div><div style="float:none"> </div>

#### 2.2 Multithread Read-Write

**多线程读写操作性能测试**：该测试同时启动两个线程，一个线程从数据库中取出所有数据，并拼装为object；另一个将object的数据批量插入到数据库中。

<div style="float:left; width:150px; font-weight:bold">WCDB</div><div style="float:left; width:200px; text-align:right; padding:4px">759,000 ops/sec</div><div style="float:left; width:400px; background-color:#42A938"> </div><div style="float:none"> </div>

<div style="float:left; width:150px; font-weight:bold">FMDB</div><div style="float:left; width:200px; text-align:right; padding:4px">469,000 ops/sec</div><div style="float:left; width:247px; background-color:#E3C623"> </div><div style="float:none"> </div>

#### 2.3 Multithread Write-Write

**多线程写操作性能测试**：该测试同时启动两个线程，分别将object的数据批量插入数据库。

<div style="float:left; width:150px; font-weight:bold">WCDB</div><div style="float:left; width:200px; text-align:right; padding:4px">417,000 ops/sec</div><div style="float:left; width:400px; background-color:#42A938"> </div><div style="float:none"> </div>

WCDB的多线程读写操作性能优于FMDB **62%**，而多线程读操作基本与FMDB持平。

FMDB在多线程写测试中，直接返回错误SQLITE_BUSY，因此无法比较。而基于SQLite的机制，WCDB的多线程写操作实质也是串行执行，但不会出错导致操作中断。



## 3. Initialization

**初始化性能测试**：该测试针对创建SQLite连接的初始化过程，即创建SQLite连接，并设置最基本的配置。SQLite的初始化速度会根据表的数量而增加。

<div style="float:left; width:150px; font-weight:bold">WCDB</div><div style="float:left; width:200px; text-align:right; padding:4px">90,200 ops/sec</div><div style="float:left; width:400px; background-color:#42A938"> </div><div style="float:none"> </div>

<div style="float:left; width:150px; font-weight:bold">FMDB</div><div style="float:left; width:200px; text-align:right; padding:4px">43,500 ops/sec</div><div style="float:left; width:192px; background-color:#E3C623"> </div><div style="float:none"> </div>

WCDB通过针对性的优化，使得初始化性能优于FMDB **107%。**



## 4. Different Configurations

#### 4.1 Cipher Read

**加密数据库读操作测试**：该测试基于Baseline Read，并将数据库改为加密数据库。

<div style="float:left; width:150px; font-weight:bold">Cipher Read</div><div style="float:left; width:200px; text-align:right; padding:4px">832,000 ops/sec</div><div style="float:left; width:287px; background-color:#E3C623"> </div>(0.72x baseline)<div style="float:none"> </div>

<div style="float:left; width:150px; font-weight:bold">Baseline Read</div><div style="float:left; width:200px; text-align:right; padding:4px">1,160,000 ops/sec</div><div style="float:left; width:400px; background-color:#42A938"> </div><div style="float:none"> </div>

#### 4.2 Cipher Write

**加密数据库写操作测试**：该测试基于Baseline Write，并将数据库改为加密数据库。

<div style="float:left; width:130px; font-weight:bold">Cipher Write</div><div style="float:left; width:200px; text-align:right; padding:4px">340,000 ops/sec</div><div style="float:left; width:297px; background-color:#E3C623"> </div>(0.74x baseline)<div style="float:none"> </div>

<div style="float:left; width:130px; font-weight:bold">Baseline Write</div><div style="float:left; width:200px; text-align:right; padding:4px">458,000 ops/sec</div><div style="float:left; width:400px; background-color:#42A938"> </div><div style="float:none"> </div>

加密操作分别会对读和写增加 **28%**和**26%**的性能损耗。

#### 4.3 Sync Write

**数据库同步写操作测试**：该测试基于Baseline Write，并在每次写入都同步等待完全写入到磁盘，即增加以下配置：

* `PRAGMA synchronous=FULL`
* `PRAGMA checkpoint_fullfsync=1`
* `PRAGMA fullfsync=1`

<div style="float:left; width:130px; font-weight:bold">Sync Write</div><div style="float:left; width:200px; text-align:right; padding:4px">215 ops/sec</div><div style="float:left; width:1px; background-color:#E3C623"> </div>(0.05x baseline)<div style="float:none"> </div>

<div style="float:left; width:130px; font-weight:bold">Baseline Write</div><div style="float:left; width:200px; text-align:right; padding:4px">458,000 ops/sec</div><div style="float:left; width:400px; background-color:#42A938"> </div><div style="float:none"> </div>

同步写操作会大幅降低写操作的性能，但对于数据稳定有很强的保护作用，能够降低50%的数据库损坏率。推荐对重要的数据库开启。

# 自定义benchmark

我们也提供benchmark的代码，以供开发者修改参数或新增其他benchmark，重复验证性能。

benchmark的代码位于源码的`apple/benchmark/`目录下，运行方式为：

1. 安装[Carthage][Carthage]。因为benchmark包含对FMDB的测试，因此需要通过carthage安装FMDB。
2. 打开`apple/benchmark/WCDB-benchmark.xcodeprj`工程，分别有Benchmark-WCDB-macOS、Benchmark-FMDB-macOS、Benchmark-WCDB-iOS、Benchmark-FMDB-iOS四个target，按照需求运行测试。
3. 修改`apple/benchmark/supporting/iOS/Config.plist`或`apple/benchmark/supporting/macOS/Config.plist`中的参数，切换不同测试或不同参数测试。

[Carthage]: https://github.com/Carthage/Carthage#installing-carthage
[Benchmark-Result]: https://github.com/Tencent/wcdb/tree/dev/apple/benchmark/result