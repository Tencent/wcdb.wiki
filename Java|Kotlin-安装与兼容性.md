Android 项目接入 WCDB，可以选择通过 Maven 接入或通过 AAR 包接入。

## 通过 Maven 接入

对于大部分开发者，推荐使用 Maven 接入 WCDB，在 APP 模块的 `build.gradle` 下添加 WCDB 依赖即可

```gradle
dependencies {
    // 以下示例修改"2.1.0"为最新版本号
    implementation 'com.tencent.wcdb:main:2.1.0' // WCDB主模块，包含所有类和接口
    implementation 'com.tencent.wcdb:annotation:2.1.0' // 用于ORM配置的注解
    
    // 下面两个配置选择配置一个，apt和ksp选用一个，不能同时配置
    annotationProcessor 'com.tencent.wcdb:compiler:2.1.0'
    ksp 'com.tencent.wcdb:compiler:2.1.0'
    
    //如果要兼容使用WCDB1.0版本的接口，则配置下面这个依赖
    implementation 'com.tencent.wcdb:compat:2.1.0' 
}
```

## 通过 AAR和JAR包接入

你也可以从发布页面下载 AAR 包，然后导入到工程来接入 WCDB。

    1. 在 Android Studio 选择 `File -> New -> New Module... -> Import JAR/AAR Package`
    2. 在 `File -> Project Structure...` 或编辑 APP 模块的 `build.gradle` 将 WCDB 加入依赖项：

```gradle
dependencies {
    compile project(':wcdb')
}
```

## 
