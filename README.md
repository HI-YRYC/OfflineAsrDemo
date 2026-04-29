# OfflineAsrDemo（Vosk 纯离线普通话 ASR Demo）

一个 Android 示例 App：点击按钮 **toggle** 开始/停止识别；支持：
- **自由听写模式**（普通离线识别）
- **热词模式（grammar 语法约束）**：通过本地固定热词提升命中率（适合口令/命令/专有名词场景）

## 环境要求
- Android Studio（推荐）
- **JDK 11（推荐）或 JDK 8/14**
- Android SDK（建议 API 30+）

## Gradle 版本要求
本项目已配置 Gradle Wrapper：`gradle-6.5.1-bin.zip`，并使用华为云镜像：

`https://mirrors.huaweicloud.com/gradle/gradle-6.5.1-bin.zip`

## 重要：国内依赖镜像（解决 “下载依赖失败 / 卡在下载”）
如果你在 Sync 时遇到依赖拉取失败（常见于 `dl.google.com` / `repo1.maven.org` 访问不稳定），本项目已在根目录 `build.gradle` 中加入 **阿里云 Maven 镜像**（优先使用），包含：
- `https://maven.aliyun.com/repository/google`
- `https://maven.aliyun.com/repository/central`
- `https://maven.aliyun.com/repository/gradle-plugin`

如你的网络环境不允许访问阿里云，也可以把上述地址替换为你公司内网 Nexus/Artifactory 或其他国内镜像源。

## 重要：解决 “明明装了 Build-Tools 34.0.0，但构建仍提示找不到/还想下载”
这种情况 99% 是因为 **Gradle 实际使用的 Android SDK 路径** 不是你在 Android Studio 里看到的那个（机器上有多套 SDK，或 `local.properties` 指到了旧路径）。

请确认项目根目录存在 `local.properties`，并且 `sdk.dir` 指向包含以下目录的那套 SDK：
```
build-tools/34.0.0
platforms/android-34
```

我在项目里提供了模板文件：`local.properties.example`  
你只需要复制一份为 `local.properties`，然后把 `sdk.dir` 改成你的 Android SDK 真实路径即可。

## 重要：解决 “Build Tools 版本找不到/一直尝试下载” 的构建失败
你遇到的典型报错包括：
- `Failed to find Build Tools revision xx.x.x`
- `Failed to install the following SDK components: build-tools;xx.x.x`

本项目已在 `app/build.gradle` 中显式指定：
- `compileSdkVersion 34`
- `buildToolsVersion 30.0.2`（与 AGP 4.1.3 兼容；用于避开部分环境下 29.0.2 “找不到版本”的识别问题）

因此你需要确保本机已安装对应的 Build-Tools（或把 `buildToolsVersion` 改成你已安装的版本）：
1) Android Studio → **SDK Manager** → **SDK Tools** → 勾选 **Show Package Details**
2) 安装 **Android SDK Build-Tools 30.0.2**（或你要使用的版本）

如果 SDK Manager 一直 “waiting for package manifests”，请先按上文把 **SDK Update Sites** 切到国内镜像（如腾讯 AndroidSDK 镜像），再安装。

## 重要：解决 “Failed to download any source lists / Connection refused”
你贴的日志里有：
`java.net.ConnectException: Connection refused`

这通常表示 **Android Studio / SDK Manager 配置了 HTTP 代理，但代理地址不可用**（例如 127.0.0.1:xxxx 没有代理程序在监听）。

处理方式（择一）：
1) Android Studio → Settings/Preferences → **HTTP Proxy** → 选择 **No proxy**（如果你不需要代理）
2) 或者把代理改成你真实可用的代理地址/端口，并勾选 “Check connection” 通过后再下载
3) 如果你在公司网络必须走代理，优先让公司提供可用的 HTTP(S) 代理或内网 SDK 镜像源（Nexus/Artifactory）

另外，本项目已在 `gradle.properties` 增加：
`android.builder.sdkDownload=false`
用于 **禁止 AGP 自动下载缺失 SDK 组件**（你的环境下载清单会 Connection refused）。

## 重要：解决 “Java 21 与 Gradle 6.5.1 不兼容” 的同步错误
你遇到的报错是因为 **Gradle 6.5.1 最高只支持 Java 14 作为运行 JVM**，而你的 Android Studio 正在用 **Java 21** 来运行 Gradle，同步就会失败。

解决思路：**保持 Gradle=6.5.1 不变**，把 “Gradle JVM / Gradle JDK” 切换为 **JDK 11（推荐）**（或 8/14）。

### 方案 A（推荐）：在 Android Studio 里切换 Gradle JDK
1) 安装一个 JDK 11（例如 Temurin 11 / Zulu 11 等）  
2) Android Studio → `Settings/Preferences` → `Build, Execution, Deployment` → `Build Tools` → `Gradle`  
3) 将 **Gradle JDK** 选择为你安装的 **JDK 11**  
4) 重新 Sync

### 方案 B：为 Gradle 指定 JAVA_HOME / org.gradle.java.home
如果你用命令行或想强制指定 JVM：
- 方式 1：设置环境变量 `JAVA_HOME` 指向 JDK 11，再执行 `./gradlew tasks`
- 方式 2：在 `gradle.properties` 增加（把路径改成你机器上的 JDK 11 路径）：

```properties
org.gradle.java.home=/你的/JDK11/路径
```

## 1. 放置模型（必做）
请将 **整个模型文件夹** `vosk-model-small-cn-0.22` 放到：

`app/src/main/assets/vosk-model-small-cn-0.22`

最终目录结构类似：

```
app/src/main/assets/
  vosk-model-small-cn-0.22/
    am/
    conf/
    graph/
    ivector/
    uuid
```

> 注意：模型会被打进 APK，体积会明显变大。
>
> 如果你下载到的模型目录里 **缺少 `uuid` 文件**（有些来源会漏掉），Vosk 在加载时会直接失败。
> 解决：在模型根目录手动创建一个文本文件 `uuid`，内容可以是任意 UUID 字符串（例如 `00000000-0000-0000-0000-000000000000`）。

## 2. 热词配置
热词配置文件：

`app/src/main/assets/hotwords/hotwords.json`

格式必须是 JSON 数组，例如：

```json
["签收","上架","库位A01"]
```

## 3. 运行
1) 用 Android Studio 打开项目根目录 `OfflineAsrDemo/`  
2) Sync Gradle  
3) 连接真机（推荐）或使用支持对应 ABI 的模拟器  
4) 运行 `app`

首次启动会从 assets 解压模型到 `filesDir`，请耐心等待“状态：就绪”。

## 已知限制/说明
- **热词模式（grammar）** 会限制识别输出的词集合：热词命中率更高，但不适合自由长句听写。
- 由于包含 native 库与大模型资源，建议优先真机运行。
- 如果运行时报 `UnsatisfiedLinkError: ... libjnidispatch.so not found`，说明 JNA 的 Android native 未被打包。本项目在 `app/build.gradle` 中强制引入 `net.java.dev.jna:jna:5.13.0@aar`（Android 的 `libjnidispatch.so` 在 AAR 里）来解决该问题。
# OfflineAsrDemo
