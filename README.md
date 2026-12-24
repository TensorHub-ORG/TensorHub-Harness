# TensorHub-Harness

> **TensorHub-Harness (`TH-Harness`)** 是 [TensorHub-ORG](https://github.com/TensorHub-ORG) 的开源 Agent Harness 总入口仓库（Meta-Repo），用于统一组织跨端 Agent 运行时、协作协议与扩展索引。

这里要解决的问题很直接：桌面、终端、手机和社群渠道里各自都有不同的 AI Agent 运行方式，如果把所有端的代码强行合进同一个巨石仓库，各端的构建链（Rust、Android Gradle、Tauri、Node.js）和发布节奏会互相拖累；但若完全分散在几个独立仓库里，外部开发者又很难看清它们之间如何协同。考虑到这两边各自的约束，我们采用**协议归一、物理分仓**的做法：`TensorHub-Harness` 本身只保存架构文档和 Git Submodule（子模块指针），用来把 5 个独立维护的子仓库挂到同一目录树下，各子仓继续保留独立的 Git 历史、发版节奏和开源协议。

---

## 一、体系分层结构

在整套结构里，**Harness（驾驭框架）**指的是把大模型和外部工具、权限审批、工作区隔离以及人机交互连接起来的工程外壳。`TensorHub-Harness` 按职责分为四层：

```mermaid
flowchart TB
    subgraph L1["Layer 1: 交互与边缘入口 (Human & Edge Surfaces)"]
        DESKTOP["Coomi-Desktop (Tauri 2 + React 19 桌面工作台)"]
        ANDROID["Coomi-Android (Android 端侧 PRoot Ubuntu 全栈节点)"]
        CLI["Coomi-CLI (Rust CLI / TUI 终端入口)"]
        IM["可选 IM 边缘通道 (QQ / NapCat · O1 与 K1)"]
        MOBILE["Harness-Mobile (规划中 · 轻量 T0 移动端)"]
    end

    subgraph L2["Layer 2: 协同协议与权限网络 (Harness-Deck · HDP v1)"]
        PROTO["HDP v1 协议 (T0>T1>T2>T3 信任分级 · L1-L3 审批 · 密钥脱敏)"]
        MAIL["Mailroom & deck-relay (同机 SQLite / 跨网中继 · 附件中转)"]
        DISP["DeckDispatcher (Git Worktree 隔离 · 进程树监护 · 多 CLI 驱动)"]
    end

    subgraph L3["Layer 3: 执行内核与运行时 (Execution Kernels)"]
        COOMIRS["coomi-rs Rust 内核 (多协议 Provider · 压缩 · 记忆 · 任务状态机)"]
        MANAGED["托管协议桥 (Codex / Pi / ZCode 结构化协议接入)"]
        EXTCLI["外部异构 CLI (claude / codex / agy / dsh / zcode / coomi)"]
    end

    subgraph L4["Layer 4: 开源能力索引 (Coomi-Registry)"]
        REG["Coomi-Registry (Skills / MCPs 索引 · 计划补齐 Workflows)"]
    end

    DESKTOP --> COOMIRS
    DESKTOP --> MANAGED
    ANDROID --> COOMIRS
    CLI --> COOMIRS
    IM --> MAIL
    MOBILE -.->|"规划中"| MAIL

    PROTO --- MAIL
    MAIL --> DISP
    DISP --> EXTCLI
    DISP --> COOMIRS

    REG -.-> DESKTOP
    REG -.-> CLI
    REG -.-> ANDROID
```

> 说明：实线表示当前已实现的连接关系，虚线表示规划中或索引消费关系。完整设计与演进计划见 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)。

---

## 二、仓库矩阵

本仓库通过 `.gitmodules` 挂载以下 5 个已公开的独立子仓（均使用公开 HTTPS 地址，免 SSH 密钥即可递归克隆）：

| 子目录 / 仓库 | 开源协议 | 当前状态（已核验） | 职责定位 |
| --- | :---: | --- | --- |
| [`Harness-Deck`](https://github.com/TensorHub-ORG/Harness-Deck) | MIT | 已跑通实网；含 `HDP v1`、双语知识库、`K1` 社群前线与 CLI 工具链 | 多 Agent 协同协议与安全底座：`T0–T3` 信任分级、`L1–L3` 审批、本地 SQLite / 跨网中继收发室、`DeckDispatcher` 桌面工站调度与 MCP 套件 |
| [`Coomi-Desktop`](https://github.com/TensorHub-ORG/Coomi-Desktop) | Apache-2.0 | `desktop-v1.0.0-test.3`（Tauri 2 + React 19 + `coomi-rs`） | 桌面图形化工作台，通过结构化协议接入 `coomi-rs` 及 Codex / Pi / ZCode 等运行时 |
| [`Coomi-Android`](https://github.com/TensorHub-ORG/Coomi-Android) | Apache-2.0 | 已发布 `v1.5.0-fix.1`（Vue 3 + `coomi-rs` + PRoot Ubuntu） | Android 端侧本地自治节点，可在手机本地离线运行完整 Linux Agent 环境 |
| [`Coomi-CLI`](https://github.com/TensorHub-ORG/Coomi-CLI) | Apache-2.0 | `v2.0.1`（Rust `coomi-rs` + Ratatui TUI + Python 封装） | 纯净命令行与 TUI 入口，也是 `coomi-rs` 内核的独立 CLI 形态 |
| [`Coomi-Registry`](https://github.com/TensorHub-ORG/Coomi-Registry) | Apache-2.0 | 活跃更新（含 123 个 Skills、109 个 MCPs；Workflows 尚为 0） | 开源能力元数据注册表与 Cloudflare Worker 统计服务，用于发现和安装 Skills / MCPs |

除以上 5 个已有仓库外，体系规划中还包含一个尚未建仓的轻量移动终端 **`Harness-Mobile`**（计划体积 `<20MB`、面向标准新版本 Android/跨端商店，只做 `T0` 随身审批与文件投喂，不内嵌 PRoot Linux 环境），相关方案和待定项记录在 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)。

---

## 三、拉取与同步方式

### 1. 一次拉取完整工作区

如果希望一次获取元仓和全部 5 个子仓（检出元仓当前锁定的提交版本）：

```bash
git clone --recursive https://github.com/TensorHub-ORG/TensorHub-Harness.git
cd TensorHub-Harness
```

如果已经克隆了主仓库但还没有初始化子模块，可以补执行：

```bash
git submodule update --init --recursive
```

### 2. 按需拉取部分子仓

考虑到 `Coomi-Android` 包含较多端侧构建资源，如果只关注协议或桌面端，可以先克隆元仓本体，再按目录名初始化需要的子仓：

```bash
git clone https://github.com/TensorHub-ORG/TensorHub-Harness.git
cd TensorHub-Harness

# 例如仅拉取 Harness-Deck 与 Coomi-Desktop
git submodule update --init Harness-Deck Coomi-Desktop
```

### 3. 在各子仓独立开发与更新指针

各子仓都保留完整的独立 Git 工作流。进入任意子仓目录开发时，请先切换到对应分支（`git submodule update` 默认检出游离 HEAD）：

```bash
cd Harness-Deck
git checkout main
git pull --ff-only
```

当子仓推进了新提交、需要同步更新本元仓记录的版本指针时，在元仓根目录执行：

```bash
git submodule update --remote
git status
# 确认各子仓目标版本无误后再提交指针更新
```

---

## 四、核心边界与安全约定

跨仓协作和社区 PR 需要遵守以下基本约束：

1. **分级信任与审批边界（`Harness-Deck`）**：信任等级固定为 `T0 (人类维护者) > T1 (秘书主管) > T2 (工站执行者) > T3 (公域前线)`。禁止 `T3` 直接联系 `T0` 或 `T2`，所有公域入站信息均标记为不可信来源并加数据围栏隔离；涉及 `git push`、合并主分支、发版、改动线上更新源或对外群发公告等 `L3` 高危操作，必须经由人类 `T0` 显式批准。
2. **Android 本地兼容约束（`Coomi-Android`）**：端侧 PRoot/Termux 环境要求 `targetSdkVersion` 保持在 `28`、`minSdkVersion` 保持在 `24`，且版本迭代时 `versionCode` 必须递增，保证存量设备可覆盖升级。
3. **敏感信息隔离**：任何仓库均不得提交 `.env`、API Key、签名密钥（`*.jks` / `*.pem` / `*.key`）、`local.properties` 或私人服务器连接信息。

---

## 五、相关链接

- 架构说明与路线图：[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- Coomi 官网与安装包下载：[https://coomi.septemc.com/](https://coomi.septemc.com/)
- GitHub 组织主页：[https://github.com/TensorHub-ORG](https://github.com/TensorHub-ORG)
- 开源协议：本元仓文档与配置采用 [`Apache-2.0`](LICENSE) 协议；各子仓分别遵循各自仓库内的 `LICENSE` 文件（`Coomi-*` 为 Apache-2.0，`Harness-Deck` 为 MIT）。
