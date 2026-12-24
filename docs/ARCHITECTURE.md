# TensorHub-Harness 架构说明与演进规划

> **体系名称**：`TensorHub-Harness`（简称 `TH-Harness`）  
> **所属组织**：[TensorHub-ORG](https://github.com/TensorHub-ORG)  
> **文档状态**：公开架构基线（区分“已有事实”与“后续规划”）

---

## 一、背景与设计原则

我们希望把已经分头生长出来的多个开源项目（桌面端、命令行、Android 端侧节点、能力注册表、多 Agent 协作协议）收拢到同一套清晰的工程心智下，同时不破坏每个子项目原本的独立发版节奏。围绕这一目标，整个体系遵循四条基本原则：

1. **开源优先**：核心协议、运行时和客户端全部开源，优先打通真实使用体验、跨端协同和社区贡献路径。
2. **工具中立（Tool-Neutral）**：`Coomi` 系列是体系内第一方内核与客户端，但协同网络层 `Harness-Deck` 不绑定单一 Agent；外部开发者可以直接纳管 `Claude Code`、`Codex`、`Antigravity (agy)`、`DeepSeek Harness (dsh)`、`Pi`、`ZCode`、`Coomi` 或自定义 CLI。
3. **协议归一、物理分仓**：`TensorHub-Harness` 作为总入口元仓，通过 Git Submodule 挂载 5 个独立子仓；各子仓保留独立仓库、独立 CI 和各自协议（`Coomi-*` 为 Apache-2.0，`Harness-Deck` 为 MIT），避免巨石仓库带来的构建耦合。
4. **顺应设备物理条件**：手机屏幕小、输入带宽有限，且系统对后台进程约束严格，不适合长期承载重型代码构建任务。因此移动端拆分为两条边界清楚的路线：一端是已经发布的端侧本地全栈节点 `Coomi-Android`（内嵌 PRoot Ubuntu，适合离线或极客场景）；另一端是规划中的轻量网络控制终端 `Harness-Mobile`（不内嵌本地 Linux，专门负责远程查看任务、审批和文件投喂）。

---

## 二、四层架构与数据流

整套体系拆成四层，每一层解决一类问题：

```mermaid
flowchart TB
    subgraph L1["Layer 1: 交互与边缘接入层 (Human & Edge Surfaces)"]
        DESKTOP["Coomi-Desktop (Tauri 2 + React 19 · 图形化多 Agent 工作台)"]
        ANDROID["Coomi-Android (已发布 v1.5.0-fix.1 · 端侧 PRoot Ubuntu 全栈节点)"]
        CLI["Coomi-CLI (v2.0.1 · Rust TUI/CLI 终端入口)"]
        IM["可选 IM 边缘通道 (QQ / NapCat · O1 秘书 & K1 社群前线)"]
        M_LITE["Harness-Mobile (规划中 · <20MB · T0 随身审批与边缘投喂)"]
    end

    subgraph L2["Layer 2: 协同协议与安全网络层 (Harness-Deck · HDP v1)"]
        PROTO["HDP v1 协议层 (T0>T1>T2>T3 信任分级 · L1/L2/L3 审批 · Secret Scrubber · trace_id)"]
        MAIL["Mailroom & deck-relay (同机 SQLite / 跨网出站中继 · Artifact Relay)"]
        DISP["DeckDispatcher (Git Worktree 隔离 · 进程树监护 · 驱动适配)"]
    end

    subgraph L3["Layer 3: 执行内核与托管运行时层 (Execution Kernels)"]
        COOMIRS["coomi-rs Rust 内核 (多协议 Provider · 上下文压缩 · 记忆 · 任务状态机)"]
        MANAGED["结构化协议桥运行时 (Codex app-server · Pi RPC JSONL · ZCode app-server)"]
        EXTCLI["外部异构 CLI 工程师 (claude · codex · agy · dsh · zcode · coomi)"]
    end

    subgraph L4["Layer 4: 开源能力供给层 (Coomi-Registry)"]
        REG["Coomi-Registry (123 Skills · 109 MCPs · Workflows 待建设)"]
        STATS["匿名热度统计 (Cloudflare Worker)"]
    end

    M_LITE -.->|"规划中: 扫码配对 / 推送审批 / 语音与文件投喂"| MAIL
    DESKTOP -.->|"规划中: HDP v1 工站接入"| MAIL
    DESKTOP --> COOMIRS
    DESKTOP --> MANAGED
    ANDROID --> COOMIRS
    CLI --> COOMIRS
    IM --> MAIL

    PROTO --- MAIL
    MAIL --> DISP
    DISP --> EXTCLI
    DISP --> COOMIRS

    REG -.-> DESKTOP
    REG -.-> CLI
    REG -.-> ANDROID
    STATS -.-> REG
```

这里涉及两个核心概念：

- **HDP v1（Harness-Deck Protocol v1）**：一套面向多 Agent 分层协作的轻量信封协议，定义了消息来源信任等级（`T0` 到 `T3`）、动作风险级别（`L1` 到 `L3`）、审批凭证、防循环跳数上限（`max_hops`）以及出口密钥脱敏规则。
- **Mailroom / `deck-relay`**：负责投递协议信封和中转附件的收发室。同机部署时直接用本地 SQLite 文件，不需要额外后台服务；跨机器使用时通过轻量 HTTP/WebSocket 中继，桌面工站主动出站连接，不需要公网 IP。

---

## 三、子仓库现状与职责边界

### 1. 已有事实（当前已挂载的 5 个仓库）

| 仓库 | 协议 | 当前核验状态 | 核心职责 | 明确边界（不做什么） |
| --- | :---: | --- | --- | --- |
| **[Harness-Deck](https://github.com/TensorHub-ORG/Harness-Deck)** | MIT | TypeScript + `node:sqlite`；已实现 HDP v1、双语知识库检索与导入、`K1` 社群前线及 `O1`/`K1` 审批链路 | 协同协议与调度网络底座：RBAC、`L1–L3` 审批、收发室与中继、`DeckDispatcher`、MCP 套件及角色 Skills | 不做成重型微服务中台；保持无 C++ 原生编译依赖、同机与跨网双模极简架构 |
| **[Coomi-Desktop](https://github.com/TensorHub-ORG/Coomi-Desktop)** | Apache-2.0 | `desktop-v1.0.0-test.3`；Tauri 2 + React 19 + `coomi-rs` + Codex/Pi/ZCode 结构化协议桥 | 桌面图形化多 Agent 工作台，未来兼作零环境配置的图形化 `T2` 工站 | 不要求用户手工配置复杂 CLI 路径；不靠脆弱的伪终端屏抓替代结构化协议 |
| **[Coomi-Android](https://github.com/TensorHub-ORG/Coomi-Android)** | Apache-2.0 | 已发布 `v1.5.0-fix.1`；Vue 3 + `coomi-rs` + PRoot Ubuntu | 端侧离线全栈 Android 节点，满足手机本地直接运行 Linux 工具链与 Agent 的需求 | 不再独自承担全生态的日常高频跨端留存；不强行全量追平桌面端重型改造 |
| **[Coomi-CLI](https://github.com/TensorHub-ORG/Coomi-CLI)** | Apache-2.0 | `v2.0.1`；Rust `coomi-rs` + Ratatui TUI + Python 封装 | 纯净终端入口与独立 Rust 内核实现 | 不引入重型 GUI 或桌面特有交互逻辑 |
| **[Coomi-Registry](https://github.com/TensorHub-ORG/Coomi-Registry)** | Apache-2.0 | 含 123 个 Skills、109 个 MCPs、0 个 Workflows；附带 Cloudflare Worker 统计服务 | 全生态开源能力元数据索引与低门槛社区 PR 入口 | 只维护元数据索引与统计，不直接托管大体积第三方源码 |

### 2. 规划中的扩展仓库

- **`Harness-Mobile`（尚未建仓）**：计划定位为 `<20MB`、遵循最新 Android/跨端规范的开源 `T0` 随身控制端，重点覆盖扫码直连、实时任务流、原生 `L3` 审批卡片、HTML/Diff 成果预览以及系统分享菜单投喂；严禁内嵌重型 PRoot/Termux 环境。

---

## 四、四项后续工程合流计划（Planning）

以下四项属于当前识别出的结构性瓶颈与后续建设计划，尚未全部实施：

### 1. 打通 `Coomi-Desktop` 与 `Harness-Deck`
当前 `Coomi-Desktop` 的本机协议桥与 `Harness-Deck` 的跨端 `HDP v1` 网络各自独立。后续计划在 `Harness-Deck` 提炼精简的节点接入子协议，并在 `Coomi-Desktop` 内增加可选的远程工站连接器：开启后将桌面端内置的 `Coomi / Codex / Pi / ZCode` 能力以 `T2` 工站身份暴露给受控网络，同时复用目录白名单、Git Worktree 隔离、`L3` 审批和密钥脱敏规则。纯终端或服务器用户仍可直接使用 `Harness-Deck` CLI。

### 2. 建设 `Harness-Mobile` 替代高门槛 IM 接入
目前通过 QQ / NapCat 接入移动侧虽然可用，但部署和防风控门槛高，且受限于纯文本展示。计划推出轻量开源移动客户端 `Harness-Mobile`，通过扫码导入 `deck-relay` 或局域网配对连接，把高危审批、附件投喂和报告预览做成原生界面。

### 3. 收束 `coomi-rs` 的跨仓分叉
目前 `Coomi-Desktop`、`Coomi-CLI` 和 `Coomi-Android` 各自携带不同演进阶段的 `coomi-rs` 代码，跨仓修复通用缺陷成本较高。计划分两步收敛：
- `Coomi-Android` 在 `v1.5.0-fix.1` 发布后保持稳定维护，仅按需同步高优先级修复，不做大规模内核重写；
- 中期将 `Coomi-Desktop` 与 `Coomi-CLI` 的通用 Rust 内核收束为单一上游来源，减少重复同步。

### 4. 补齐 `Coomi-Registry` 的 Workflows 与协作预设
目前注册表已有 123 个 Skills 和 109 个 MCPs，但 `workflows` 为空。计划定义简洁的声明式 Workflow 结构，补充首批高频示范流程与多角色协作预设，降低社区参与门槛。

---

## 五、全生态工程与安全红线

无论是现有代码维护还是后续 PR，以下边界默认长期生效（如需调整必须先经维护者明确讨论）：

### 1. 协同协议与权限安全（`Harness-Deck`）
- **单调信任层级**：严格维持 `T0 (boss) > T1 (secretary) > T2 (worker) > T3 (frontline)`；外部公域消息无内部信任级别。
- **隔离规则**：禁止 `T2` 与 `T3` 直接通信，禁止 `T3` 越级直连 `T0`；所有来自 `T3` 的入站内容必须由收发室标记 `untrusted_origin = true` 并做数据围栏包装，防止提示词注入（Prompt Injection）。
- **`L3` 高危操作审批**：凡涉及 `git push`、合并主分支、发版、修改更新源配置、操作线上服务器、对外群发正式公告或变更签名凭据的操作，必须经 `T0` 显式批准并核验审批引用。
- **防失控与脱敏**：保留 `max_hops` 跳数熔断、幂等去重、过期丢弃、出口 `Secret Scrubber` 脱敏及 `trace_id` 审计记录。

### 2. 端侧与发布兼容（`Coomi-Android`）
- 端侧 PRoot/Termux 形态必须保持 `targetSdkVersion = 28`（避免高版本 SELinux 阻断本地可执行环境）与 `minSdkVersion = 24`（兼容 Android 7.0+）。
- 正式版 `versionCode` 必须严格单调递增，确保覆盖安装不丢失本地数据。
- 禁止把私钥、`*.jks`、`local.properties`、`.env`、API Key 或内部服务器地址提交到任何公开仓库。

---

## 六、未决设计问题（Open Decisions）

以下决策尚未最终定案，将在启动对应阶段开发前确认：

1. **`Harness-Mobile` 命名与技术栈**：在 React + TypeScript + Capacitor、Tauri 2 Mobile、Flutter / React Native 之间确定最终选型（需权衡与 `Coomi-Desktop` 共享前端代码的收益及系统分享/推送权限支持）。
2. **`Coomi-Desktop` 接入 `HDP v1` 的初始深度**：第一步是仅作为 `T2` 工站出站连接 `deck-relay`，还是同步内置轻量 `Mailroom` 以支持局域网无中继直连。
3. **`coomi-rs` 上游归属**：中期是以 `Coomi-CLI` 作为共享 Rust 内核上游，还是单独拆出独立 `coomi-core` 仓库。
