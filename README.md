# TensorHub-Harness

`TensorHub-Harness` 是 [TensorHub-ORG](https://github.com/TensorHub-ORG) 发起的一套完全开源的跨端 Agent 协作体系与网络。

---

## 一、目前想解决什么问题，为什么需要做

现在使用 AI Agent（能够自主调用工具执行任务的模型程序）时，常见有两个很现实的困难。

第一，工具之间互相割裂。很多开发者在电脑上会同时使用 Claude Code、Codex、DeepSeek Harness (`dsh`)、Antigravity (`agy`)、Pi、ZCode 或 Coomi 等多种命令行和桌面工具，但它们各自为政，缺乏一套统一、可审计的协作协议把它们连起来，也很难在多台设备之间分工配合。

第二，手机和电脑的物理条件完全不同。手机屏幕小、输入效率低，操作系统还会频繁限制后台进程，并不适合长期在手机本地直接跑重型代码构建和长耗时任务；反过来，当人离开电脑时，又经常需要随时随地交代一件任务、转发一份文档或截图、查看电脑上的执行进度，以及在遇到高风险操作时及时点一下同意或拒绝。

考虑到这两个原因，我们希望做的不是再写一个封闭的单机聊天客户端，而是一套**完全开源、工具中立、由人掌管关键决策权限的 Agent Harness 体系与协作网络**。这里提到的 **Harness**，指的是套在大模型外面的工程外壳：它负责把大模型与本地工具、文件读写、权限审批、工作区隔离以及跨设备通信连接起来，让模型在明确边界内可靠地干活。

在这套体系里，我们遵循四条基本原则：

1. **全面开源优先**：整套协议、运行时、客户端和能力索引全部开源，优先把跨端使用体验、协议通用性和社区贡献跑通，而不是先做闭源收费墙。
2. **工具中立**：`Coomi` 系列是我们自己维护的第一方执行内核和客户端，但整个协作网络并不绑定某一家工具。外部开发者可以继续使用自己习惯的 Claude Code、Codex、Pi、ZCode 或任意命令行 Agent，按统一协议接进网络即可协作。
3. **顺应设备物理形态**：重型编码、测试和构建任务交给电脑或服务器执行；手机端则按实际需求拆成两种开源形态——一种是已经发布的 `Coomi-Android`，在手机本地直接运行完整的 Linux 环境，满足离线和命令行深度使用需求；另一种是规划中的轻量移动端，不内嵌本地 Linux，只负责远程查看任务、确认高风险操作、接收结果和随时发送文件。
4. **协议统一、仓库独立**：各端的技术栈（Rust、Android、Tauri、TypeScript）和发布周期差异很大，强行合并成一个大仓库会让构建和发版互相拖累。因此我们保留 5 个独立子仓库，同时用当前仓库作为总入口，通过 Git Submodule（Git 子模块，只记录子仓库地址和具体提交版本，不重复复制源码）把它们组织在同一目录树下。

---

## 二、这套体系跑起来之后是什么样子

为了让跨设备、多 Agent 协作真正落地，我们按下面这套日常工作方式来设计整个网络（其中**跨端协议与命令行调度、桌面端多协议接入、端侧 Android 版和能力索引已经实现**，**桌面端直接连入网络与轻量移动端处于规划建设阶段**）：

1. **电脑或服务器承担实际执行**：用户在电脑上运行 `Coomi-Desktop`（内置 Coomi、Codex、Pi、ZCode 的结构化协议接入，免去手工配置环境），或者在电脑和服务器上运行 `Harness-Deck` 调度进程（拉起本机已安装的各类命令行 Agent）。Agent 修改代码时会在独立的 **Git Worktree**（在同一个仓库下临时检出的隔离目录）中运行，不直接改动用户正在编辑的主工作区。
2. **手机随时交代任务与查看结果**：离开电脑时，用户通过轻量移动端（目前已有版本可先通过 QQ 桥接方式体验，后续由独立开源轻量移动端替代）把语音、拍照或手机系统分享菜单里的 PDF、表格、截图直接发给后方执行节点；后台通过中继服务转发消息，电脑端主动向外建立连接，因此不需要给家里电脑配置公网 IP。
3. **角色按权限分层，公开社群与内网执行严格隔离**：网络中的角色按权限从高到低分为四层——最高层是人本身，握有最终拍板和高风险操作批准权；第二层是负责拆解任务、汇总信息和转发指令的协调助手；第三层是运行在电脑或服务器上的执行节点，只在白名单目录内工作；最外层是面向公开社群（例如开源项目交流群）的答疑与反馈收集助手。最外层的公开节点既不能越级直接联系或控制人这边的敏感权限，也不能直接触发内网执行节点，所有来自公开群聊的输入都会加上不可信标记和数据边界，防止**提示词注入**（外部用户在消息里夹带伪装成系统指令的文本，诱导模型越权）。
4. **高风险操作必须人工确认，结果按文件回传**：执行节点在运行长任务期间会定期汇报进度；一旦涉及推送代码到远端、合并主分支、发布版本、修改线上更新配置或向社群发送正式公告，系统会暂停执行并向人发出结构化的确认请求，经人工明确批准后才会继续。任务完成后，生成的交互式 HTML 报告、代码差异或输出文件会通过中转通道传回给用户验收。
5. **日常自用验证**：TensorHub 团队自身使用这套体系来维护旗下的开源项目，把实际使用中发现的问题和跑通的配置沉淀为公开文档与模板。

---

## 三、四层结构与 5 个现有子仓库

整套体系按职责划分为四层，现有 5 个开源仓库分别对应其中不同位置：

```mermaid
flowchart TB
    subgraph L1["第一层：交互与外部接入"]
        DESKTOP["Coomi-Desktop (桌面图形工作台)"]
        ANDROID["Coomi-Android (手机端本地完整 Linux 节点)"]
        CLI["Coomi-CLI (终端命令行入口)"]
        IM["可选即时通讯接入 (QQ / NapCat)"]
        MOBILE["规划中的轻量移动端 (<20MB · 仅作远程查看、确认与传文件)"]
    end

    subgraph L2["第二层：跨端协作协议与安全边界 (Harness-Deck)"]
        PROTO["统一协作协议 (四层权限隔离 · 高风险人工确认 · 出口密钥脱敏 · 审计追踪)"]
        RELAY["消息与文件中转 (同机本地 SQLite / 跨机器轻量中继)"]
        DISP["本机调度进程 (Git Worktree 目录隔离 · 进程超时清理 · 多 CLI 驱动)"]
    end

    subgraph L3["第三层：执行内核与运行时"]
        COOMIRS["coomi-rs (Rust 执行内核：多模型协议、上下文压缩、持久记忆、任务状态机)"]
        BRIDGES["结构化协议桥 (Codex / Pi / ZCode)"]
        EXTCLI["外部命令行 Agent (claude / codex / agy / dsh / zcode / coomi)"]
    end

    subgraph L4["第四层：开源能力索引 (Coomi-Registry)"]
        REG["Coomi-Registry (Skills 与 MCP 工具索引 · 计划补充工作流与角色预设)"]
    end

    DESKTOP --> COOMIRS
    DESKTOP --> BRIDGES
    ANDROID --> COOMIRS
    CLI --> COOMIRS
    IM --> RELAY
    MOBILE -.->|"规划中"| RELAY
    DESKTOP -.->|"规划中"| RELAY

    PROTO --- RELAY
    RELAY --> DISP
    DISP --> EXTCLI
    DISP --> COOMIRS

    REG -.-> DESKTOP
    REG -.-> CLI
    REG -.-> ANDROID
```

> 说明：图中实线表示目前已经实现并跑通的连接关系，虚线表示规划中或索引读取关系。更详细的设计、边界与待定项见 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)。

当前本仓库通过 `.gitmodules` 挂载了以下 5 个已公开的子仓库：

| 子仓库 | 开源协议 | 当前核验状态 | 负责什么 | 明确不做什么 |
| --- | :---: | --- | --- | --- |
| [`Harness-Deck`](https://github.com/TensorHub-ORG/Harness-Deck) | MIT | 已跑通实网；包含跨端协作协议、四层权限隔离、双语知识库检索与导入、社群答疑与 CLI 管理工具 | 跨端协作协议与安全网络核心：消息信封校验、权限拦截、高风险操作确认、同机 SQLite / 跨网中继、多 CLI 调度与 MCP（Model Context Protocol，让模型按统一格式调用外部工具的接口协议）套件 | 不做成依赖复杂数据库的重型服务端系统，保持无 C++ 原生编译依赖、同机零服务和跨网轻量中继两种模式 |
| [`Coomi-Desktop`](https://github.com/TensorHub-ORG/Coomi-Desktop) | Apache-2.0 | `desktop-v1.0.0-test.3`（Tauri 2 + React 19 + `coomi-rs`） | 桌面图形化多 Agent 工作台，通过结构化协议桥（程序间直接交换 JSON 状态与审批事件，而不是截取终端文字）管理 `coomi-rs`、Codex、Pi 与 ZCode；后续将接入跨端协议作为桌面执行节点 | 不要求普通用户手动配置复杂命令行路径，不靠容易出错的终端文字解析来控制外部 Agent |
| [`Coomi-Android`](https://github.com/TensorHub-ORG/Coomi-Android) | Apache-2.0 | 已发布 `v1.5.0-fix.1`（Vue 3 + `coomi-rs` + PRoot Ubuntu） | 手机端离线本地节点，借助 **PRoot**（在无 root 权限手机上通过用户态路径映射运行完整 Linux 环境的方案）在端侧直接运行 Linux 工具链与 Agent | 已完成主要版本整理并转入稳定维护，不再要求这个带本地 Linux 的大安装包独自承担日常高频远程协作 |
| [`Coomi-CLI`](https://github.com/TensorHub-ORG/Coomi-CLI) | Apache-2.0 | `v2.0.1`（Rust `coomi-rs` + 终端界面 + Python 封装） | 纯净命令行和终端界面入口，也是 `coomi-rs` 执行内核的独立命令行实现 | 不加入图形桌面特有逻辑 |
| [`Coomi-Registry`](https://github.com/TensorHub-ORG/Coomi-Registry) | Apache-2.0 | 活跃更新；已收录 123 个 Skills 与 109 个 MCPs，工作流目前为 0 | 开源能力元数据注册表与 Cloudflare Worker 统计服务，供各端发现和安装扩展能力 | 只托管索引元数据和匿名统计，不直接托管大体积第三方源码 |

---

## 四、接下来的四项整合工作（计划阶段）

目前的 5 个仓库各自都已经能独立运行，但要真正连成前面描述的跨端协作网络，下一步计划推进四项具体工作：

- **工作 1：让 `Coomi-Desktop` 接入 `Harness-Deck` 协作协议**。在 `Harness-Deck` 中整理出精简稳定的节点接入子协议，在 `Coomi-Desktop` 中增加可选的远程节点开关与配对二维码。开启后，桌面端内置的 Coomi、Codex、Pi、ZCode 可直接作为受控执行节点接入网络，并复用同样的目录白名单、Git Worktree 隔离、高风险确认和出口脱敏机制。
- **工作 2：开发独立的轻量开源移动端**。新建一个不含本地 Linux 环境、安装包控制在 20MB 以内、符合最新 Android 与跨端应用商店规范的轻量客户端。用户扫码导入中继地址或局域网配对后，即可在手机上实时看任务进度、处理高风险操作确认、预览 HTML 报告和代码差异，并通过系统分享菜单转发文件给电脑端，替代目前配置成本较高的 QQ 接入方式。
- **工作 3：统一 `coomi-rs` 执行内核**。目前 `Coomi-Desktop`、`Coomi-CLI` 和 `Coomi-Android` 各自保存了不同阶段的 `coomi-rs` 代码，跨仓库修同类问题开销偏高。后续计划在 `Coomi-Android` 保持稳定维护的基础上，把 `Coomi-Desktop` 和 `Coomi-CLI` 的通用 Rust 执行内核收拢为单一上游来源。
- **工作 4：补齐 `Coomi-Registry` 的工作流与协作模板**。目前注册表已有 123 个 Skills 和 109 个 MCPs，但工作流目录为空。计划确定简洁的声明式工作流格式，先补充一批高频示范流程（例如仓库巡检、文档转交互报告、社群反馈汇总）和多角色协作配置模板，让社区贡献者不必修改底层引擎也能直接参与共建。

长期来看，在这四项工作稳定之后，体系计划从“个人跨设备协作”继续向“不同个人或小团队自建节点之间的**联邦化网络**（各节点自主部署，在授权前提下按统一协议互联，不依赖单一中心平台）”演进。

---

## 五、如何获取和同步代码

本仓库 `.gitmodules` 全部使用公开 HTTPS 地址，拉取代码无需提前配置 SSH 密钥。

### 1. 拉取完整工作区

处理对象为当前总仓库及全部 5 个子仓库，执行后会检出总仓库锁定的各子仓版本：

```bash
git clone --recursive https://github.com/TensorHub-ORG/TensorHub-Harness.git
cd TensorHub-Harness
```

如果已经克隆了主仓库但子目录为空，可补执行初始化：

```bash
git submodule update --init --recursive
```

### 2. 按需拉取部分子仓库

考虑到 `Coomi-Android` 体积相对较大，如果只需要看协议或桌面端代码，或者遇到大仓库网络拉取中断，可以先拉主仓库再按目录名单独初始化需要的子仓库：

```bash
git clone https://github.com/TensorHub-ORG/TensorHub-Harness.git
cd TensorHub-Harness

# 例如仅拉取 Harness-Deck 与 Coomi-Desktop
git submodule update --init Harness-Deck Coomi-Desktop
```

### 3. 在子仓库内开发与更新主仓库指针

子模块初始化后默认处于游离 HEAD（未挂在具体分支上）状态，直接提交容易丢失分支引用。因此进入某个子仓库准备改动代码前，先切回主分支并同步远端：

```bash
cd Harness-Deck
git checkout main
git pull --ff-only
```

当任意子仓库推送了新提交、需要更新总仓库记录的版本指针时，回到总仓库根目录核对后再提交：

```bash
git submodule update --remote
git status
```

---

## 六、安全与工程约定

以下约定默认适用于当前所有子仓库和社区 PR；如果后续确需调整某项边界，需先经过维护者确认并同步说明影响范围：

1. **权限隔离与人工确认**：在跨端协作网络中，严禁最外层的公开社群节点直接与内网执行节点通信，也严禁其越级触发高权限操作；凡涉及推送代码、合并主分支、发版、修改线上更新源、操作服务器或对外群发正式公告，必须经过人工明确确认并记录审计编号。
2. **敏感信息保护**：所有对外输出和日志需经过密钥脱敏过滤；任何仓库都不得提交 `.env`、API 密钥、签名证书（`*.jks` / `*.pem` / `*.key`）、`local.properties` 或私人服务器连接地址。
3. **Android 端侧兼容约束**：`Coomi-Android` 因为需要运行本地 PRoot Linux 环境，必须保持 `targetSdkVersion = 28`（更高版本会触发系统 SELinux 限制导致本地可执行文件被拦截）与 `minSdkVersion = 24`（兼容 Android 7.0 及以上设备），且每次发布时 `versionCode` 必须递增，保证旧版本用户可以直接覆盖升级而不丢失数据。

---

## 七、相关链接与开源协议

- 完整架构与演进说明：[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- Coomi 官网与发布下载：[https://coomi.septemc.com/](https://coomi.septemc.com/)
- GitHub 组织主页：[https://github.com/TensorHub-ORG](https://github.com/TensorHub-ORG)
- 开源协议：本入口仓库的文档与配置采用 [`Apache-2.0`](LICENSE) 协议；各个子仓库分别遵循其目录下的 `LICENSE` 文件（`Coomi-*` 为 Apache-2.0，`Harness-Deck` 为 MIT）。
