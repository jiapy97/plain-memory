<div align="center">

<img src="assets/banner.svg" alt="plain-memory 项目横幅" width="100%" />

<br/>

<p>
  <a href="#项目背景">项目背景</a> ·
  <a href="#核心亮点">核心亮点</a> ·
  <a href="#技术架构">技术架构</a> ·
  <a href="#使用指南">使用指南</a> ·
  <a href="#评测结果">评测结果</a> ·
  <a href="docs/design/index.md">设计文档</a> ·
  <a href="CLAUDE.md">系统不变量</a> ·
  <a href="skills/plain-memory/SKILL.md">Agent Skill</a>
</p>

<p>
  <img src="https://img.shields.io/badge/version-0.1.0-369eff?labelColor=0f172a&style=flat-square" alt="version" />
  <img src="https://img.shields.io/badge/python-3.12+-ffcb47?labelColor=0f172a&style=flat-square" alt="python" />
  <img src="https://img.shields.io/badge/hosts-Claude%20Code%20%7C%20Codex%20%7C%20Muse%20%7C%20Hermes-818cf8?labelColor=0f172a&style=flat-square" alt="hosts" />
  <img src="https://img.shields.io/badge/core%20deps-0%20runtime%20deps-34d399?labelColor=0f172a&style=flat-square" alt="zero deps" />
  <img src="https://img.shields.io/badge/tests-1313%20passed%20%7C%2090%25+%20cov-22c55e?labelColor=0f172a&style=flat-square" alt="tests" />
  <img src="https://img.shields.io/badge/license-MIT-94a3b8?labelColor=0f172a&style=flat-square" alt="license" />
</p>

</div>

---

<a id="项目背景"></a>

## 一、项目背景

在使用 Claude Code、Codex CLI 等 AI Agent 协作开发时，存在三个普遍且棘手的长期记忆痛点：

1. **会话结束即失忆**：每次新开会话，团队架构决策、踩坑复盘、环境约定和个人偏好都要反复口述。
2. **多工具记忆割裂**：在 Claude Code 里沉淀的经验，切到 Codex CLI、Muse Code 或 Hermes Agent 后完全不可见，每个工具各自维护封闭上下文。
3. **现有记忆方案进退两难**：目前开源与商业方案基本分化为两条极端路线——

| 对比维度 | 路线 A：黑盒检索引擎（向量库 / 图数据库） | 路线 B：纯文件目录（Markdown + `ls`/`grep`） | **`plain-memory`（双轨合一）** |
| :--- | :--- | :--- | :--- |
| **透明与可迁移性** | 记忆被切碎塞进专有数据库，难以审计和迁移 | 纯文本可读、可 `git` 管理，用户掌握主权 | **Markdown 为唯一真实源**，零厂商锁定 |
| **检索质量与规模** | 支持相关性排序与语义召回 | 无法排序，文件一多上下文即爆炸 | **本地 SQLite FTS5 + 可选向量 RRF 融合** |
| **索引容灾能力** | 索引损坏或换模型成本高 | 无索引 | **`.index/` 随时可删，`mem rebuild` 零损重建** |
| **写入与演进维护** | 赌 Agent 主动写，或把整理逻辑硬塞进写入链路 | 全靠人肉维护，越积越脏 | **边界自动捕获 + 独立睡眠期 Manage 分权整理** |
| **部署与费用门槛** | 需要常驻服务与额外 API Key | 零依赖零费用 | **Core 零外部依赖、零内置 LLM Client、读路径全离线** |

**`plain-memory` 的核心思路**：把“检索引擎”与“纯文本文件系统”融进同一个本地 Store——底层是一棵人类与 Agent 都能直接浏览和 Git 管理的 Markdown 目录树，旁边挂载一份随时可丢弃重建的 SQLite 检索缓存，并配合边界自动捕获与独立睡眠期治理，让任意 Agent 共享同一份会沉淀、会演进、可审计的长期记忆。

---

<a id="核心亮点"></a>

## 二、核心亮点

- **Markdown 唯一真实源，索引 100% 可重建**
  每条记忆就是一个带 YAML Frontmatter 的 `.md` 文件。执行 `rm -rf .index/ && mem rebuild` 丢失零知识（由自动化测试强制验证），天然支持 `git` 版本控制、人工审阅与跨设备迁移。
- **L0 → L3 渐进式披露检索，极致节省 Token**
  检索不会把大段正文直接灌进上下文，而是先返回每条仅 ~10 Token 的 L0 路径摘要列表；Agent 可按需逐级深入至 L1 标题大纲、L2 完整记忆、L3 原始对话溯源（`mem trace`）。读操作全程离线、零模型调用、不修改任何真实文件。
- **三轨兜底读路径，单轨失灵也不丢记忆**
  `SessionStart` 常驻注入精简的 `MEMORY.md` 根索引 + 本地 FTS5 BM25（可选 FastEmbed 向量 RRF 与 `jieba` 中文分词）+ 原生文件系统 `ls`/`grep` 与 Frontmatter `links` 邻域关系。
- **边界自动捕获 + 持久化 Write Job 队列，拒绝静默丢数据**
  在 `Stop` / `SessionEnd` / `PreCompact` 等会话边界由 `mem-hook` 自动触发：**先脱敏并只追加（append-only）归档原始会话**，再通过带租约、心跳与指数退避重试的持久化任务队列异步蒸馏。失败时水位线绝不前进，崩溃后下次事件自动续跑。
- **业界少见的独立睡眠期 Manage 治理层（Dreaming）**
  将“记忆维护”从写入路径彻底解耦，按权限分级治理：
  - **T0 确定性规则层**：无模型调用，自动结算访问权重、维护日期/链接/目录与精确去重；
  - **T1 受限推理层**：按配额与内容哈希（source-hash）生成合并、取代（`supersede`）或过期提案；
  - **安全底线**：无人值守阶段**永不物理删除文件**，删除类操作必须生成提案并经 `mem decide --accept` 人工审批，每次睡眠产出完整的 `dream-reports/` 与决策账本。
- **Core 零运行时依赖、零内置 LLM Client，一套存储多宿主共享**
  核心包 `plain-memory-core` 零第三方运行时依赖，不绑定任何模型 SDK、不要求额外 API Key——默认通过受限三工具的隔离进程复用宿主 Agent 自身 CLI 推理（亦支持显式配置自有端点）。已验证 Claude Code、Codex CLI、Muse Code、Hermes 跨宿主互通。

---

<a id="技术架构"></a>

## 三、技术架构

### 1. 整体分层架构

<p align="center">
  <img src="assets/architecture.svg" alt="plain-memory 系统技术架构图" width="100%" />
</p>

项目使用 `uv` workspace 拆分为 6 个低耦合子包，清晰隔离真相存储、接口适配、推理借用与评测框架：

| 子包 | CLI 入口 | 职责说明 |
| :--- | :--- | :--- |
| [`packages/core`](packages/core) | — | 记忆存储真相层、单一写入管线（校验→哈希去重→原子落盘→重索引）、SQLite FTS5/向量检索、T0/T1 Manage 引擎（**零运行时外部依赖**） |
| [`packages/cli`](packages/cli) | `mem` | 统一命令行入口，覆盖初始化、读写检索、溯源、睡眠整理、提案审批、任务队列、宿主安装与诊断 |
| [`packages/adapters`](packages/adapters) | `mem-hook` | 宿主接入层：幂等配置合并（`setup`）、分层连通性诊断（`doctor`）、生命周期 Hook、Auto-Dream 与用户 `cron` 管理 |
| [`packages/mcp`](packages/mcp) | `mem-mcp` | 零外部依赖的 Stdio JSON-RPC MCP 服务端，暴露 9 个核心记忆工具，并支撑隔离的 Write / Manage 子会话 |
| [`packages/executor`](packages/executor) | — | 推理借用层：默认以隔离 MCP 工具集调用宿主 CLI 完成蒸馏与评审；支持显式配置 Vertex AI / OpenAI 兼容端点 |
| [`packages/harness`](packages/harness) | `mem-exp` | 评测与跨宿主互操作实验框架（会话回放、盲评裁判、消融对比报告、读路径暴露观测） |

---

### 2. 渐进式披露检索链路（L0 → L3）

<p align="center">
  <img src="assets/progressive-recall.svg" alt="渐进式披露检索链路" width="100%" />
</p>

- **不污染真相**：读取只写 `.index/` 访问日志，不触发 Markdown 修改和 Git 噪声；
- **时间点回溯**：每条记忆维护 `valid_from` 与可选 `invalid_at`，被取代或软删除的记忆保留在库中，支持 `mem recall --as-of <date>` 还原历史视角。

---

### 3. 自动写入与睡眠期整理生命周期

<p align="center">
  <img src="assets/write-manage-lifecycle.svg" alt="自动写入与睡眠期整理生命周期" width="100%" />
</p>

- **单一写入管线**：无论人工 CLI、MCP 工具、自动蒸馏还是 Manage 整理，所有变更都经过同一套 `Validate → Hash-Diff → File Lock → Reindex` 管线，避免真相文件与索引缓存静默分叉。
- **隔离安全边界**：蒸馏执行器仅可见 `recall` / `read` / `submit_operations` 三个受限工具；实验性原生 Manage 评审仅可见 `list_proposals` / `read_evidence` / `submit_verdicts`，无法越权执行 Shell、联网或直接删改文件。

---

### 4. Store 本地存储结构

```text
$PLAIN_MEMORY_STORE/
├── MEMORY.md              # 根索引（每条记忆一行），SessionStart 唯一常驻注入内容
├── config.toml            # 全局唯一配置入口（未知配置项加载时直接报错拒绝）
├── schemas/               # 记忆类型 Schema 定义（decision / fact / procedure / preference 等）
├── decision/              # 记忆正文，按 <type>/<group>/<name>.md 自动落位
│   └── plain-memory/
│       └── markdown-files-are-the-single-source-of-truth.md
├── archive/               # 只追加（append-only），默认不进入普通检索排序
│   ├── provenance/        # 蒸馏证据记录
│   └── sessions/          # 脱敏后的原始会话副本，供 mem trace 精准取证
├── dream-reports/         # 每次睡眠整理的审计报告、变更明细与提案依据
├── .index/                # 可随时删除重建：内容哈希清单、SQLite FTS5、向量索引、访问日志
└── .state/                # 运行时状态：蒸馏水位线、Write Jobs 队列、并发锁与日志
```

---

<a id="使用指南"></a>

## 四、使用指南

### 1. 环境准备与安装

环境要求：**Python 3.12+**、**[uv](https://docs.astral.sh/uv/)**。

```bash
git clone https://github.com/jiapy97/plain-memory.git
cd plain-memory
uv sync --all-packages

# 可选：将可执行命令加入当前 Shell PATH，直接调用 mem / mem-mcp / mem-hook
export PATH="$PWD/.venv/bin:$PATH"
```

### 2. 三分钟快速体验

默认记忆库路径为 `~/plain-memory-store`（可通过环境变量 `PLAIN_MEMORY_STORE` 自定义）：

```bash
# 1) 初始化本地记忆库
mem init

# 2) 记录一条架构决策记忆
mem record --type decision --field project=plain-memory \
  --abstract "Markdown files are the single source of truth" \
  --body "Indexes are rebuildable caches."

# 3) L0 检索与渐进阅读
mem --json recall "source of truth"
mem context "source of truth"

# 4) 验证“删库不丢记忆”：直接删掉整个 SQLite 索引并无损重建
rm -rf ~/plain-memory-store/.index && mem rebuild
mem --json recall "source of truth"
```

### 3. 一键接入常用 AI Agent

```bash
# 接入 Claude Code
mem setup --host claude-code

# 接入 Codex CLI（支持用 PLAIN_MEMORY_STORE 指定自定义库路径）
mem setup --host codex

# 接入 Muse Code（通过 OpenRouter 路由）
mem setup --host muse-code --provider openrouter

# 如需同时注册 stdio MCP 服务（提供 9 个核心记忆工具），追加 --mcp
mem setup --host claude-code --mcp
```

`mem setup` 采用幂等合并机制：保留宿主原有无关配置，遇到冲突时 fail-closed 拒绝覆写，安装完成后自动执行实时连通性验证并输出 `status: READY`。日常排查可使用分层诊断命令：

```bash
mem doctor --host claude-code
mem doctor --host codex
mem doctor --host muse-code --provider openrouter
```

### 4. 日常高频命令速查

| 场景 | 常用命令 | 说明 |
| :--- | :--- | :--- |
| **检索与阅读** | `mem recall "<query>"` / `mem read <name> --level outline` / `mem context "<query>"` | L0 候选 → L1 大纲 → L2 全文，或一步展开上下文 |
| **原始溯源** | `mem trace <name>` | 打开该记忆引用的原始对话轮次进行核验 |
| **写入与修订** | `mem record ...` / `mem correct <name>` / `mem supersede <old> <new>` / `mem merge ...` / `mem delete <name>` | 全链路走单一写入管线，软失效保留历史版本链 |
| **睡眠期整理** | `mem sleep` / `mem proposals` / `mem decide <id> --accept` / `mem --json dream-status` | 触发 T0/T1 整理、审批提案、查看自动睡眠状态 |
| **队列运维** | `mem jobs list` / `mem jobs show <id> --trace` / `mem jobs retry <id>` / `mem distill --drain` | 查看、排查脱敏执行轨迹或重试失败的蒸馏任务 |

### 5. 进阶配置（按需展开）

<details>
<summary><strong>独立配置 Write / Manage 推理器（Host CLI 与自有 Endpoint）</strong></summary>

可在 `$PLAIN_MEMORY_STORE/config.toml` 中分别为 Write 和 Manage 指定不同宿主或推理模式，也可通过 `--reason` / `--reason-host` / `--reason-model` 命令行临时覆盖：

```toml
[executor.write]
reasoner = "host"
host = "source"          # 支持 "source" / "claude-code" / "codex" / "hermes" / "muse-code"
tool_mode = "auto"       # 宿主原生 MCP 工具循环；"text" 为兼容文本模式

[executor.manage]
reasoner = "host"
host = "claude-code"
tool_mode = "text"       # 设为 "native" 启用受限三工具评审
timeout_seconds = 120

[manage]
auto_dream = true
review_raw_session_evidence = false  # 默认关闭；开启后仅允许读取该记忆已引用的原始会话指针
```

如需切换为用户自有的 Vertex AI 或 OpenAI 兼容端点（显式 opt-in，无默认凭据）：

```toml
[executor]
reasoner = "endpoint"
project = "your-google-cloud-project"
location = "global"
model = "google/gemini-3.7-flash"
```

可通过 `GOOGLE_CLOUD_PROJECT`、`VERTEX_LOCATION` 或 `GEMINI_API_KEY` 环境变量覆盖，切勿将凭据提交到仓库。

</details>

<details>
<summary><strong>开启可选向量检索（FastEmbed + RRF）与中文分词（CJK / jieba）</strong></summary>

默认零依赖 BM25 已具备毫秒级检索能力；如需语义召回或中文精准检索，按需安装对应 Extra：

```bash
uv sync --extra vector   # 安装 fastembed 向量插件
uv sync --extra cjk      # 安装 jieba 中文分词插件
```

在 `$PLAIN_MEMORY_STORE/config.toml` 中开启并重建索引：

```toml
[index]
tokenizer = "cjk"
vector_enabled = true
vector_model = "BAAI/bge-small-zh-v1.5"   # 英文默认 BAAI/bge-small-en-v1.5
```

```bash
export PLAIN_MEMORY_OFFLINE=1   # 离线环境强制仅使用本地缓存模型
mem rebuild
```

</details>

<details>
<summary><strong>安装用户级定时唤醒（Crontab）</strong></summary>

系统默认不运行后台常驻进程，仅在宿主边界事件后自动检查是否需要 Dream。如需按墙钟周期自动检查（与 Hook 共享租约锁，避免并发重复执行）：

```bash
# 安装每小时检查一次的 cron 任务
mem --store /absolute/path/to/store --json cron install --mem-path /absolute/path/to/mem

# 自定义每 15 分钟检查并引入 mode-600 私有环境变量文件
mem --store /absolute/path/to/store --json cron install \
  --interval-minutes 15 --mem-path /absolute/path/to/mem --env-file /absolute/path/to/reasoner.env

# 查看状态或仅移除当前 Store 的条目
mem --store /absolute/path/to/store --json cron status
mem --store /absolute/path/to/store --json cron remove
```

</details>

<details>
<summary><strong>Hermes Agent / Muse Code / Codex 沙箱专项说明</strong></summary>

- **Hermes Agent**（需 `0.22.2+`）：每个 Write / Manage 批次运行在临时 Profile 中，仅挂载 `plain-memory-write` / `plain-memory-manage` 受限 MCP 工具集；配合 OpenRouter 使用时导出 `OPENROUTER_API_KEY` 并在 `config.toml` 指定 `host_provider = "openrouter"` 与 `host_model`。
- **Muse Code**（原生 Write 需 `1.4.4+`）：`mem setup --host muse-code --provider openrouter` 自动配置本地 `pproxy` 桥接与 Hook，并在 `$XDG_STATE_HOME/plain-memory` 记录状态；可用内置探针验证沙箱与跨宿主互操作：

```bash
PLAIN_MEMORY_LIVE_MUSE=1 uv run python tools/muse_sandbox_probe.py
mem-exp interop --workspace /tmp/muse-memory-smoke \
  --pairs muse-code:muse-code,muse-code:codex,codex:muse-code
```

- **Codex CLI 沙箱提示**：当 Store 位于工作区外时，Hook 注入与边界写入仍可运行；如需 Agent 主动调用 CLI 写入访问日志，请将 Store 目录加入 `sandbox_workspace_write.writable_roots` 或启动时加 `--add-dir <store>`。

</details>

---

<a id="评测结果"></a>

## 五、评测结果与工程质量

### 1. LongMemEval-S 端到端记忆检索对比
评测配置：120 个 Episode（每组限定 12 轮历史会话）、`claude -p` (Haiku 4.5) 宿主、校准后的 Sonnet 5 盲评裁判、每组 2 次独立回放。

| 评测系统 | 汇总准确率 | 相对 `plain-memory` 配对显著性检验 |
| :--- | :--- | :--- |
| **`plain-memory` (W2)** | **127 / 240（52.9%）** | — |
| MemCore (W2) | 86 / 240（35.8%） | +37 / −17（`p = 0.009`）· +35 / −14（`p = 0.004`） |
| No Memory（无记忆基线） | 7 / 120（5.8%） | +61 / −4 · +60 / −4（`p < 0.001`） |

### 2. 跨宿主共享记忆互操作（3×3 全矩阵通过）
在 **Claude Code、Codex CLI、Hermes** 构成的 **9 组有序（写入方 → 读取方）组合**中全部通过：任一宿主写入的记忆均能被其他宿主准确检索并保留关键细节，相对无记忆基线净提升 `2/36 → 13/36`（`p = 0.0074`）。

### 3. 可选插件检索消融
- **向量 RRF 融合**：120 题检索验收集上 Recall@5 由 `79.0%` 提升至 `86.6%`（`+7.6pp`），中位延迟由 `5.1ms` 增至 `139.2ms`，故保留为按需开启插件。
- **中文检索（CJK）**：中文 10 题测试中，默认 ASCII 命中 `2/10`，开启 `cjk` 分词命中 `9/10`，叠加中文向量模型达到 `10/10`。

---

<a id="develop"></a>

## 六、开发与验证

```bash
uv sync --all-packages
uv run ruff check .                                        # 代码风格与 Import 检查
uv run mypy                                                # 严格静态类型检查（91 个源码文件）
uv run pytest -q --cov=plain_memory --cov-fail-under=85    # 1,313 个单测/系统/红队测试（覆盖率 90%+）
```

- 架构不变量与开发约束详见 [CLAUDE.md](CLAUDE.md)。
- 各模块详细设计文档见 [docs/design/index.md](docs/design/index.md)。

---

## License

[MIT](LICENSE)
