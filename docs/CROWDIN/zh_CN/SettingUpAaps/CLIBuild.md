(build-instructions-for-the-command-line)=

# 命令行构建

```{admonition} For users familiar with the command-line and git
:class: note

构建 AAPS 最简单的方法是使用另一种方式：[浏览器构建](./BrowserBuild.md)。
```

已在 Fedora 和 Debian Linux 上测试，其他系统只需少量调整也应该可以使用。

## 要求

请在[此表](#Building-APK-recommended-specification-of-computer-for-building-apk-file)中查看所需的最低 Java 版本。使用系统的软件包管理器安装合适的 OpenJDK 软件包。例如在 Debian 中，软件包的名称类似 `openjdk-21-jdk`。它应该包含 `javac` 和 `keytool` 程序。

从 [Android Studio 页面](https://developer.android.com/studio#command-line-tools-only)下载 *Android Command line tools* 软件包。不需要安装 Android Studio 本身。关于安装此软件包的更多信息，请参见 [sdkmanager 文档](https://developer.android.com/tools/sdkmanager)。安装软件包后，您需要手动设置两个[环境变量](https://developer.android.com/tools/variables)：`ANDROID_HOME` 和 `PATH`。最后，运行 `sdkmanager --licenses` 完成安装。

## 使用 Gradle wrapper 构建 AAPS

### 1. 生成用于签名 AAPS 的 Java 密钥库（keystore）文件

如果您已经有用于签名 AAPS 的密钥库文件，请继续使用它。

```sh
keytool -genkeypair -v \
  -keystore aaps-keystore.jks \
  -alias aaps-key \
  -keyalg RSA \
  -keysize 4096 \
  -validity 20000
```

每次更新 AAPS 时，您都需要这个密钥库文件和密码。

### 2. 编译 AAPS APK 文件

如果还没有克隆 [git 仓库](https://github.com/nightscout/AndroidAPS)，请先克隆。 AAPS 使用 master 分支发布最新的稳定版本；请确保您位于要构建的分支/标签上。

在仓库中运行 `./gradlew :app:assembleFullRelease`。它会自动下载 Gradle 和依赖项，然后编译代码。构建成功后，您应该会在 `app/build/outputs/apk/full/release/app-full-release-unsigned.apk` 得到一个未签名的 APK。它应该还会把 `apksigner` 程序安装到 `$ANDROID_HOME`。再次更新您的 `PATH`。

### 3. 用未签名的 APK 文件创建已签名的 APK 文件

<!-- Suggest building outside the git repo, to minimize risk of accidental APK commits -->

切换到您的主目录，然后创建已签名的 APK 文件：

```sh
apksigner sign \
  --ks path/to/aaps-keystore.jks \
  --ks-key-alias aaps-key \
  --out app-full-release-signed.apk \
  ./AndroidAPS/app/build/outputs/apk/full/release/app-full-release-unsigned.apk
```

现在您得到了 `app-full-release-signed.apk`，可以用来安装或升级。
