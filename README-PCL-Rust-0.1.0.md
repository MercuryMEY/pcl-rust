# PCL-Rust 0.1.0

**PCL-Rust** 是一个面向 Minecraft Java Edition 的独立启动器，采用 **Rust + Tauri 2 + Vue 3 + TypeScript** 架构。项目以 clean-room 方式重新实现启动器功能，不依赖 PCL2 的 EXE、.NET 或 WPF。

> **项目关系与商标说明：** PCL-Rust 是独立项目，与 Plain Craft Launcher 2（PCL2）官方不存在隶属、授权或背书关系。Minecraft 及相关名称、标识归其各自权利人所有。

## 1. 当前版本

| 项目 | 信息 |
|---|---|
| 版本 | `0.1.0` |
| 当前提供的桌面构建 | Linux ARM64 / AArch64 |
| Debian 包架构 | `arm64` |
| 核心语言 | Rust |
| 桌面框架 | Tauri 2 |
| 前端 | Vue 3、TypeScript、Vite、Pinia |
| 游戏类型 | Minecraft Java Edition |
| 许可证 | MIT，见 `LICENSE` |

本次发布包含：

- `PCL-Rust_0.1.0_arm64.deb`：Debian/Ubuntu ARM64 安装包。
- `pcl-rust-linux-aarch64`：Linux AArch64 独立可执行文件。
- `SHA256SUMS.txt`：上述两个二进制产物的 SHA-256 校验值。
- `PCL-Rust-0.1.0-source.zip`：项目源码与构建配置。

## 2. 已实现功能

以下功能以源码、项目状态记录和随包测试报告为依据。需要真实账号、真实配置样本或图形桌面才能完成的部分，会在后文单独说明。

### Minecraft 原版版本管理

- 获取 Mojang 官方版本 Manifest。
- 解析 Release、Snapshot 和旧版本记录。
- 搜索、分类、刷新和缓存版本清单。
- 解析新旧版本 JSON 格式。
- 解析 OS、架构和 features 下载规则。
- 解析版本继承关系（核心解析模块已实现；当前安装/启动流程对 `inheritsFrom` 父版本有明确限制，见“已知限制”）。

### 下载、安装和完整性验证

- 下载 Minecraft 客户端、Libraries、Assets、Asset Index 和日志配置。
- Tokio 异步下载、并发控制、取消任务。
- 网络错误、HTTP 429 和 5xx 的有限重试。
- 支持 HTTP Range 断点续传。
- 使用临时文件下载，验证成功后原子提交。
- 对官方元数据提供 SHA-1 的文件执行 SHA-1 校验。
- 对提供文件大小的资源执行大小校验。
- 没有官方哈希时，不会把“仅大小检查”显示成哈希验证通过。
- 支持已安装版本验证，并重新下载缺失或损坏文件。
- JAR 文件额外执行 ZIP 结构检查。

### Java 与游戏启动

- 扫描 `JAVA_HOME`、`PATH` 和常见 Java 安装位置。
- 执行 `java -version` 识别 Java 版本。
- 根据版本元数据检查 Java 主版本要求。
- 生成 classpath、natives、游戏目录和 JVM/游戏参数。
- 使用参数数组启动进程，不拼接 shell 命令。
- 收集游戏 stdout/stderr 日志，并支持停止游戏进程。

### PCL2 配置迁移

- 支持选择 INI 文件、配置目录或 ZIP 配置包进行扫描。
- 预览可识别字段，并标记支持、部分支持、不支持和凭据跳过。
- 尽可能迁移游戏目录、内存、窗口尺寸、Java 路径、JVM 参数、版本选择和下载源等设置。
- 未识别字段保留在兼容数据区。
- 导入前备份 PCL-Rust 配置；保存失败时支持回滚。
- 导入过程只读原 PCL2 文件，不修改原配置。

**重要：** 当前 PCL2 映射规则主要依据 PCL2 2.99.0.0 EXE 的字符串线索设计，尚未使用真实 `Setup.ini` 或真实配置导出包完成兼容性验收。因此某些字段可能需要手动检查，不能保证所有 PCL2 设置都能无损迁移。

### Microsoft 账户登录

- 使用用户自己的 Microsoft Entra 应用 Client ID。
- OAuth 2.0 Authorization Code + PKCE。
- 通过系统浏览器登录，不要求启动器收集 Microsoft 密码。
- 实现 Microsoft Token、Xbox Live、XSTS、Minecraft Services 和 Profile 请求链路。
- 刷新令牌设计为保存在系统凭据存储中；普通设置文件只保存公开的 Client ID/Tenant。

**本项目不内置 PCL2 的 Client ID，也不保证 PCL2 的 Client ID 可供第三方应用使用。** 用户需要配置自己有权使用的 Entra 应用。真实 Microsoft 账户登录尚未在本次构建环境完成交互式端到端验证；自动化测试使用 mock 服务验证请求和响应处理。

## 3. 尚未实现 / 已知限制

当前版本不是 PCL2 的完整功能替代品。以下功能尚未实现：

- Fabric、Quilt、Forge、NeoForge、OptiFine 安装。
- 模组管理和整合包管理。
- Java 自动下载与管理。
- authlib-injector 实际注入（目前只保存自定义认证服务器地址）。
- 多账户管理和皮肤功能。
- 旧版 Assets 的 `virtual` / `map_to_resources` 复制逻辑。
- 自动更新、崩溃上报和遥测。

其他验证限制：

1. **继承版本安装：** 版本继承解析器已实现，但当前安装/启动命令对需要 `inheritsFrom` 父版本的版本会拒绝处理；请优先使用不依赖继承安装流程的版本。
2. **真实 PCL2 配置：** 尚未使用真实配置样本验收，字段值编码和格式可能因 PCL2 版本或配置来源而不同。
3. **真实 Microsoft 登录：** 需要用户自己的 Entra Client ID 和可交互浏览器；本次只完成代码和 mock 测试。
4. **真实游戏启动：** 已实现参数生成和进程管理，但本次没有完成从安装到进入游戏主菜单的端到端验证。
5. **图形界面：** 前端类型检查和生产构建已通过项目记录中的检查；本次打包环境没有图形桌面会话，未完成 GUI 人工交互验收。
6. **其他平台：** 本次实际提供的是 Linux ARM64 包。Windows、macOS 的 CI 工作流属于构建配置，不代表这些平台的产物已在本次发布中构建和测试。
7. **Linux keyring：** 某些容器、无桌面会话或无可用 Secret Service/keyring 的环境可能无法持久保存刷新令牌；应用应提示用户，而不是将令牌明文写入普通配置。

## 4. Linux ARM64 安装

### 方式 A：安装 Debian 包（推荐）

适用于 Debian、Ubuntu 及兼容的 ARM64 Linux 系统：

```bash
sudo apt install ./PCL-Rust_0.1.0_arm64.deb
```

如系统提示缺少依赖，可执行：

```bash
sudo apt --fix-broken install
```

安装后可从桌面应用菜单启动，或尝试：

```bash
pcl-rust
```

包元数据声明的主要运行时依赖：

- `libwebkit2gtk-4.1-0`
- `libgtk-3-0`

### 方式 B：运行独立二进制

```bash
chmod +x pcl-rust-linux-aarch64
./pcl-rust-linux-aarch64
```

上传/下载或解压工具可能不会保留可执行权限，因此需要执行 `chmod +x`。

该二进制是 **AArch64 Linux ELF**，不是 Android APK，也不是 x86_64 程序。它仍依赖系统 GTK/WebKitGTK 运行库；“独立二进制”不表示静态包含全部系统 GUI 依赖。

### 校验下载文件

把 `SHA256SUMS.txt` 与对应二进制文件放在同一目录，然后执行：

```bash
sha256sum -c SHA256SUMS.txt
```

校验值只能证明文件与发布者提供的校验清单一致；若校验清单本身来自不可信渠道，仍不能单独证明发布来源可信。

## 5. Microsoft 登录配置

1. 在 Microsoft Entra 管理中心创建你自己的应用注册。
2. 选择适合个人 Microsoft 帐户的受支持帐户类型。
3. 将平台配置为公共客户端/移动和桌面应用，并按应用实际使用的 loopback 回调方式配置重定向 URI。
4. 按项目 OAuth 实现所需的权限配置委托权限。当前代码使用 Xbox Live 登录及离线刷新所需的 OAuth 权限；如 Microsoft 后台提示权限或发布者验证要求，应以实际租户配置为准。
5. 不要创建或嵌入 Client Secret；桌面公共客户端使用 PKCE。
6. 在 PCL-Rust「账户」页面填写 Client ID 和 Tenant（个人 Microsoft 帐户场景通常使用 `consumers`）。
7. 保存后通过系统浏览器完成授权。

请勿将 Client Secret、Access Token 或 Refresh Token 提交到 Git 仓库、截图或普通配置文件中。PCL2 原有 OAuth Token 不会被迁移或复用。

## 6. PCL2 配置迁移

1. 启动 PCL-Rust，打开「PCL2 迁移」页面。
2. 选择原 PCL2 配置目录、INI 文件或配置 ZIP。
3. 查看扫描结果和字段状态。
4. 检查标记为“部分支持”的值，特别是 Java 路径、下载源和旧版本级配置。
5. 确认导入。PCL-Rust 会先备份自己的配置，再写入转换后的配置。

建议迁移前保留原 PCL2 配置目录的完整备份。迁移功能不会复制 PCL2 的 OAuth/账户令牌，也不会自动迁移 XAML 自定义主题。

## 7. 从源码构建

### 环境要求

- Rust stable 和 Cargo。
- Node.js 20 或更新版本。
- pnpm（建议使用与仓库 lockfile 兼容的版本）。
- Linux 桌面构建依赖：GTK 3、WebKitGTK 4.1、librsvg、pkg-config、C/C++ 构建工具。
- Java 运行时：根据要安装/启动的 Minecraft 版本选择合适主版本。

Android NDK 不参与当前 Linux/Windows/macOS 桌面版构建。

### Ubuntu/Debian ARM64 示例

```bash
sudo apt update
sudo apt install -y \
  build-essential curl wget file pkg-config \
  libgtk-3-dev libwebkit2gtk-4.1-dev librsvg2-dev

# 安装并启用 pnpm（若尚未安装）
corepack enable
corepack prepare pnpm@latest --activate

# 解压源码后进入项目根目录
pnpm install --frozen-lockfile

# 前端类型检查与构建
pnpm run type-check
pnpm run build

# Rust 格式、静态检查与测试
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace

# 开发模式
pnpm tauri dev

# 构建 Linux ARM64 deb 包
pnpm tauri build --bundles deb
```

构建产物通常位于：

```text
src-tauri/target/release/bundle/
```

具体路径以 Tauri CLI 输出为准。当前项目记录的 ARM64 本机构建命令为 `pnpm exec tauri build --bundles deb`。

### 平台构建说明

- Linux ARM64：本次有实际 `.deb` 构建产物。
- Linux x86_64、Windows、macOS：应在对应原生 runner 上构建和测试。
- macOS 签名/公证及 Windows 代码签名需要开发者自己的证书和 CI secrets。
- 不要把 ARM64 Linux 二进制重命名为 Windows/macOS 文件，也不要把模拟层运行视为原生平台构建。

## 8. 测试

项目状态文档记录的质量门禁命令：

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace
pnpm run type-check
pnpm run build
```

随源码包的 `docs/STATUS.md` 记录了 **117 项自动化测试通过**，并记录了真实 Mojang Manifest 与客户端 JAR 下载冒烟结果。该数字是项目构建记录中的结果；在你自己的环境重新运行上述命令，才是对当前源码和工具链的独立复核。

## 9. 项目目录

```text
crates/pcl-core/       Rust 核心：Minecraft、下载器、校验、Java、认证、配置迁移
src-tauri/             Tauri 桌面应用壳、命令和应用状态
src/                   Vue 3 前端页面、组件、状态管理
docs/                  架构、参考分析、构建环境、状态、限制、PCL2 兼容说明
.github/workflows/     多平台 CI 构建工作流
scripts/               校验和生成脚本
```

## 10. 文档

- `docs/ARCHITECTURE.md`：架构与模块边界。
- `docs/STATUS.md`：开发阶段、测试与构建记录。
- `docs/KNOWN_LIMITATIONS.md`：当前未实现功能和验证限制。
- `docs/PCL2_COMPATIBILITY.md`：PCL2 配置字段映射、迁移流程和 Microsoft OAuth 说明。
- `docs/BUILD_ENVIRONMENT.md`：ARM64 开发环境和构建信息。
- `docs/REFERENCE_ANALYSIS.md`：参考材料的证据、推断与未知项。

## 11. 许可证

本项目采用 MIT License，详见 `LICENSE`。
