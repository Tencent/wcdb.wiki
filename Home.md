[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Tencent/wcdb/pulls)
[![Release Version](https://img.shields.io/badge/release-1.0.5-brightgreen.svg)](https://github.com/Tencent/wcdb/releases)
[![WeChat Approved iOS](https://img.shields.io/badge/Wechat_Approved_iOS-1.0.5-brightgreen.svg)](https://github.com/Tencent/wcdb/blob/master/README.md#wcdb-for-iosmacos)
[![WeChat Approved Android](https://img.shields.io/badge/Wechat_Approved_Android-1.0.5-brightgreen.svg)](https://github.com/Tencent/wcdb/blob/master/README.md#wcdb-for-android)
[![Platform](https://img.shields.io/badge/Platform-%20iOS%20%7C%20macOS%20%7C%20Android-brightgreen.svg)](https://github.com/Tencent/wcdb/wiki)

**WCDB 相关讨论可以加我们的QQ群**  
* WCDB 技术交流群： [190485752](https://jq.qq.com/?_wv=1027&k=4AwYhpm)  
* WCDB iOS/macOS 群： [708134978](https://jq.qq.com/?_wv=1027&k=5o1zqRI)  
* WCDB Android 群： [868268492](https://jq.qq.com/?_wv=1027&k=59TFKXE)  

# WCDB

WCDB是一个高效、完整、易用的移动数据库框架，基于[SQLCipher][sqlcipher]，支持iOS, macOS和Android。

# WCDB for iOS/macOS

## 基本特性

- **易用**，WCDB支持一句代码即可将数据取出并组合为object。

  - **WINQ**(WCDB语言集成查询)：通过WINQ，开发者无须为了拼接SQL的字符串而写一大坨胶水代码。

  - **ORM**(Object Relational Mapping)：WCDB支持灵活、易用的ORM。开发者可以很便捷地定义表、索引、约束，并进行增删改查操作。

    ```objective-c
    [database getObjectsOfClass:WCTSampleConvenient.class
                      fromTable:tableName
                          where:WCTSampleConvenient.intValue>=10
                          limit:20];
    ```

- **高效**，WCDB通过框架层和sqlcipher源码优化，使其更高效的表现。

  - **多线程高并发**：WCDB支持多线程读与读、读与写并发执行，写与写串行执行。
  - **批量写操作性能测试**：

    ![](https://raw.githubusercontent.com/wiki/Tencent/wcdb/assets/benchmark/baseline_batch_write.png)

    更多关于WCDB的性能数据，请参考[benchmark][Benchmark-iOS]。

- **完整**，WCDB覆盖了数据库相关各种场景的所需功能。

  - **加密**：WCDB提供基于[SQLCipher][sqlcipher]的数据库加密。
  - **损坏修复**：WCDB内建了Repair Kit用于修复损坏的数据库。
  - **反注入**：WCDB内建了对SQL注入的保护。


## 入门

### 基本要求

- WCDB支持iOS 7、macOS 10.9以上。
- WCDB需使用Xcode 8.0以上版本进行编译。
- 需使用Objective-C++。

### 安装

* **通过Carthage安装**：
  1. 先安装[Carthage](https://github.com/Carthage/Carthage#installing-carthage)；
  2. 在Cartfile中添加 `github "Tencent/WCDB"`，并执行`carthage update`；
  > 对于不需要 bitcode 的开发者，可以指定 `--configuration WithoutBitcode`，以降低二进制的包大小。
  3. 将 `Carthage/Build/`目录下iOS或Mac的 `WCDB.framework` 添加到你的项目工程配置的`Build Phases`->`Linked Binary and Libraries`中。
  4. 点击你的项目工程配置的`Build Phases`中的`+`选项，在弹出菜单中选择`New Run Script Phase`。在创建的脚本中添加 `carthage copy-frameworks` ，并在`Input Files`中添加对应平台的路径`$(SRCROOT)/Carthage/Build/iOS/WCDB.framework` 或 `$(SRCROOT)/Carthage/Build/Mac/WCDB.framework`。
  5. 在你的代码文件头引入头文件`#import <WCDB/WCDB.h>`。
  6. **由于WCDB是基于Objective-C++，因此需要将引用WCDB的源文件后缀`.m`改为`.mm`**。
* **通过cocoapods安装**：
  1. 先安装[Cocoapods](https://guides.cocoapods.org/using/getting-started.html)；
  2. 通过 `pod repo update` 更新WCDB的cocoapods版本。
  3. 在Podfile对应的target中，添加`pod 'WCDB'`，并执行`pod install --verbose`。
  4. 在项目中使用CocoaPods生成的`.xcworkspace`运行工程。
  5. 在你的代码文件头引入头文件`#import <WCDB/WCDB.h>`。
  6. **由于WCDB是基于Objective-C++，因此需要将引用WCDB的源文件后缀`.m`改为`.mm`**。
* **通过动态库安装**：
  **动态库与iOS 7不兼容，因此需支持iOS 7的需要通过静态库安装。**
  1. 获取WCDB源码，并更新sqlcipher的submodule。
     - `git clone https://github.com/Tencent/wcdb.git`
     - `cd wcdb`
     - `git submodule update --init sqlcipher ` 
  2. 将`WCDB.xcodeproj`添加到你的工程中.
  3. 在你的项目工程配置的`General`->`Enbedded Binaries`中添加`WCDB.framework`。**注意这里有两个WCDB.framework，要选择动态库那个。选完后可在`Build Phases`->`Target Dependencies`中确认，若为`WCDB`则正确，而`WCDB iOS Static`则是静态库使用的。**
  4. 在你的代码文件头引入头文件`#import <WCDB/WCDB.h>`。
  5. **由于WCDB是基于Objective-C++，因此需要将引用WCDB的源文件后缀`.m`改为`.mm`**。
* **通过静态库安装：**
  1. 获取WCDB源码，并更新sqlcipher的submodule。
     * `git clone https://github.com/Tencent/wcdb.git`
     * `cd wcdb`
     * `git submodule update --init sqlcipher ` 
  2. 将`WCDB.xcodeproj`添加到你的工程中.
  3. 在你的项目工程配置的`Build Phases`->`Target Dependencies`中添加`WCDB iOS Static.framework`。
  4. 在你的项目工程配置的`Build Phases`->`Linked Binary and Libraries`中添加`WCDB.framework`和`libz.tbd`。**注意，这里有两个`WCDB.framework`，需要添加`WCDB iOS Static`的`target`下的`WCDB.framework`**。
  5. 在你的项目工程配置的`Build Settings`->`Other Linker Flags`中添加`-all_load`和`-ObjC`。
  6. 在你的代码文件头引入头文件`#import <WCDB/WCDB.h>`。
  7. **由于WCDB是基于Objective-C++，因此需要将引用WCDB的源文件后缀`.m`改为`.mm`**。

### 使用教程

使用教程请参考[这里][iOS-tutorial]

### 相关文档

- 文档请参考[wiki][wcdb-wiki]. 
- 接口请参考[API reference][API-reference]
- 性能数据请参考[Benchmark][Benchmark-iOS]
- 示例代码请参考[Sample][Sample-code-iOS]
- 如果你熟悉FMDB，并期望迁移到WCDB，我们提供了一份专门的迁移教程。请参考[从FMDB迁移到WCDB][Porting-FMDB-to-WCDB]

# WCDB for Android

## 基本功能

* 基于[SQLCipher][sqlcipher]的数据库加密
* 使用连接池实现并发读写
* 内建 Repair Kit 可用于修复损坏数据库
* 针对占用空间大小优化的数据库备份/恢复功能
* 日志输出重定向以及性能跟踪接口
* 内建用于全文搜索的 `mmicu` FTS3/4 分词器

## 入门

### 接入与迁移

WCDB for Android 可通过 Maven 或 AAR 包引用，API 接口与 Android SDK 非常相近，
所以将已有的 App 迁移到 WCDB 是相当容易的。

详细请参看 [Android 接入与迁移][android-migrate] 与 `sample-encryptdb` 示例。

### 数据库修复

WCDB 可以使用 Repair Kit 或备份恢复来修复损坏的数据库，请参看 [Android 数据库修复][android-repair]
与 `sample-repairdb` 示例。

## 从源码编译

### 编译 WCDB

你可以使用预编译的依赖库（OpenSSL crypto 和 SQLCipher）来编译 WCDB for Android，
使用 Gradle 或 Android Studio 皆可。

```bash
cd android
./gradlew build
```

Android Studio 请导入 `android` 目录作为 Root Project。

编译 WCDB 需要安装 Android NDK r11c 或以上，并在 `android/local.properties` 上配置好
SDK 与 NDK 路径。Android Studio 一般会帮你配置好。

### 编译依赖项

如果你需要自己编译 OpenSSL 等依赖项，你需要一个 Bash 环境（Windows 可以安装 Cygwin 或
MSys）、target 为本机的 C 编译器（如 GCC）、Perl 5 以及 Tcl。之后执行下面命令即可编译依赖项。

```bash
export ANDROID_NDK_ROOT='/path/to/ndk'
./build-depends-android.sh
```

编译依赖项不是必要的，你完全可以使用预先编译好的库。

## 文档

API 文档请参看 [这里][wcdb-docs-android] （英文）。

## 隐私政策

隐私政策请参看 [这里][wcdb-privacy]。

[sqlcipher]: https://github.com/sqlcipher/sqlcipher
[android-migrate]: Android%E6%8E%A5%E5%85%A5%E4%B8%8E%E8%BF%81%E7%A7%BB
[android-repair]: Android%E6%95%B0%E6%8D%AE%E5%BA%93%E4%BF%AE%E5%A4%8D
[wcdb-docs-android]: https://tencent.github.io/wcdb/references/android/index.html
[iOS-tutorial]: iOS+macOS%e4%bd%bf%e7%94%a8%e6%95%99%e7%a8%8b
[wcdb-wiki]: https://github.com/Tencent/wcdb/wiki
[API-reference]: https://tencent.github.io/wcdb/references/apple_objc/
[Benchmark-iOS]: %e6%80%a7%e8%83%bd%e6%95%b0%e6%8d%ae%e4%b8%8eBenchmark
[Porting-FMDB-to-WCDB]: %e4%bb%8eFMDB%e8%bf%81%e7%a7%bb%e5%88%b0WCDB
[Sample-code-iOS]: https://github.com/Tencent/wcdb/tree/master/objc/sample
[wcdb-privacy]: https://support.weixin.qq.com/cgi-bin/mmsupportacctnodeweb-bin/pages/GepveGs4q4eAgpoh