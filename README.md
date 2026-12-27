# DiskTree GUI

<a name="project-top"></a>

<p align="center"><img src=".github/readme-banner.svg" width="100%" alt="Desktop / Kotlin — Browse a disk snapshot"></p>

<p align="center"><a href="#guide-3">已实现功能</a> &nbsp; · &nbsp; <a href="#guide-2">支持的输入格式</a> &nbsp; · &nbsp; <a href="#guide-1">当前方案</a></p>

一个用于读取 `Tree.py` 导出文本的 Kotlin 跨平台 GUI。它不会重新扫描磁盘，而是直接解析已有的树形文本，然后像浏览本地文件一样展开/折叠目录层级。

`Tree.py` 不再保存在当前仓库中；构建时会从 `https://github.com/100pangci/MyTools.git` 拉取 `src/Python/4.扫描文件树/Tree.py`，并打包后随发布产物一起提供。

<a name="guide-1"></a>

## 当前方案

- **技术栈**：Kotlin Multiplatform + Compose Multiplatform
- **平台覆盖**：
  - Android（最低 API 24）
  - Desktop（JVM，CI 覆盖 Linux / Windows / macOS）
- **CI/CD**：全程通过 GitHub Actions 构建，不要求本地先建环境

<a name="guide-2"></a>

## 支持的输入格式

当前解析的是 `MyTools` 仓库中 `src/Python/4.扫描文件树/Tree.py` 生成的纯文本格式，例如：

```text
==================================================
 文件树扫描报告
 扫描时间: 2026-06-10 10:00:00
 扫描位置: D:\
 深度限制: 4 层
==================================================

磁盘/挂载点: D:\

D:\
├── Games/
│   ├── Saves/
│   ├── Steam/
│   └── config.ini
└── Media/
    ├── Videos/
    └── cover.jpg
```

<a name="guide-3"></a>

## 已实现功能

1. 在“文件”页点“选择文件”，导入 UTF-8 编码的扫描报告。桌面文件选择器提供 `.txt` 和 `.log` 筛选。
2. 展开或折叠目录浏览。目录排在文件前，同类节点按忽略大小写的名称排序。
3. 搜索名称或路径片段，双击结果可展开对应路径并退出搜索。需要换一份报告时点“更换文件”。

“设置”可切换深色和浅色主题。应用会保存上次打开的文件名，报告长度不超过 6,000 个 UTF-16 单元时还会保存文本。桌面版也会记住文件路径，启动时可尝试重新读取原文件。

### 导入后层级不对怎么办

保留 `磁盘/挂载点: ` 行，以及分支标记 `├── `、`└── ` 后的空格。解析器按每 4 个字符一组计算标记前的缩进。以 `/` 或 `\` 结尾的节点会被识别为目录，没有点号的名称也会当作目录，因此无扩展名文件可能显示为文件夹。

## 项目结构

```text
composeApp/
  src/commonMain/    # 共享解析器、状态、Compose UI
  src/androidMain/   # Android 入口
  src/desktopMain/   # Desktop 入口
.github/workflows/   # GitHub Actions
build-release.*      # 仅构建 GUI 发布产物的脚本
```

## GitHub Actions

[构建工作流](.github/workflows/build.yml) 包含 7 个平台构建任务，另有一个发布任务。

- `ubuntu-latest`：分别构建 Android APK 与 Linux Desktop 发行产物
- `macos-latest`：构建 macOS Desktop 发行产物
- `windows-latest`：构建 Windows Desktop 发行产物
- 另有独立的 Tree 构建任务：分别在 Linux / macOS / Windows 上单独拉取并打包 `Tree.py`

手动触发（`workflow_dispatch`）时，`version` 输入为必填，必须显式填写版本号（例如 `v1.0.1`）。

另外，手动触发只会执行各平台构建并上传 **Artifacts**，不会创建 GitHub Release，也不会向 **Releases** 页面上传文件。只有 `v*` tag push 时才会创建正式 Release。

### Tree.py 来源说明

- 来源仓库：`https://github.com/100pangci/MyTools.git`
- 来源路径：`src/Python/4.扫描文件树/Tree.py`
- 当前仓库会在 GitHub Actions 中单独拉取该文件进行构建
- 然后使用 `PyInstaller` 打包为单文件可执行程序
- `Tree` 不会混入 Desktop GUI 的压缩包/目录产物，而是作为单独构建产物和单独 Release 资源上传

### 本地构建 Android Debug

准备 JDK 17、Gradle 8.10 和 Android SDK 34。仓库没有预生成的 Gradle Wrapper，在仓库根目录按 CI 的顺序运行：

```bash
gradle -b wrapper.gradle.kts wrapper --no-daemon
./gradlew :composeApp:assembleDebug --no-daemon
```

Windows 上第二条命令使用 `.\gradlew.bat`。

## Android 签名（Release）

项目已经支持通过 **GitHub Secrets** 注入签名信息来构建签名版 APK。

### 1. 本地生成 keystore

Windows 可直接运行：

```bat
keytool -genkeypair -v -keystore android-release.jks -keyalg RSA -keysize 2048 -validity 36500 -alias disktree-key
```

生成过程中你需要输入：

- keystore 密码
- key 密码（可与 keystore 密码相同）
- 证书信息（姓名/组织等，可按需填写）

### 2. 转成 Base64

PowerShell：

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("android-release.jks")) | Set-Content android-release.base64.txt
```

把 `android-release.base64.txt` 里的整段内容复制出来。

### 3. 添加 GitHub Secrets

仓库页面：

`Settings` → `Secrets and variables` → `Actions` → `New repository secret`

新增以下 4 个 Secrets：

- `ANDROID_KEYSTORE_BASE64`：`android-release.jks` 的 Base64 内容
- `ANDROID_KEYSTORE_PASSWORD`：keystore 密码
- `ANDROID_KEY_ALIAS`：例如 `disktree-key`
- `ANDROID_KEY_PASSWORD`：key 密码

### 4. Actions 自动做的事情

推送 `v*` 标签或手动触发工作流时会运行 Android 任务。普通分支推送不会触发该工作流。

- CI 会先构建 debug APK
- 当 `ANDROID_KEYSTORE_BASE64` 非空时，CI 还会执行以下步骤。请同时配齐其余 3 项签名信息。
  - 解码 keystore
  - 注入签名环境变量
  - 执行 `:composeApp:assembleRelease`
  - 上传 APK 构建产物

### 5. 产物位置

GitHub Actions 运行完成后，在 workflow 的 **Artifacts** 中下载：

- `releases-android-*`
- `releases-linux-*`
- `releases-macos-*`
- `releases-windows-portable-*`
- `releases-tree-linux-*`
- `releases-tree-macos-*`
- `releases-tree-windows-*`

其中 GUI 桌面产物与 `Tree` 可执行文件是分开上传的；`Tree` 会以独立 artifact / Release 资源的形式提供，而不会放进 GUI 桌面压缩包里。

---

<p align="center"><a href="https://github.com/100pangci">100pangci</a> &nbsp; · &nbsp; <a href="#project-top">↑ DiskTree-GUI</a></p>
